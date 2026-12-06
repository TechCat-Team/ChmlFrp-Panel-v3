# HTTPS 隧道 HTTP 回源（节点终止 TLS）实现计划

## Context

**需求**：面板支持用户手动导入 SSL 证书（证书 + 私钥存数据库）；HTTPS 隧道支持“HTTP 回源”——访客用 HTTPS 访问 frps，frps 用该证书终止 TLS，再通过隧道把**明文 HTTP** 转发到用户本地 HTTP 服务。

**当前限制**：frp 的 `https` 隧道是 TLS 透传（按 SNI 分流原始 TCP），TLS 必须在用户本地服务终止，无法直接回源到本地 HTTP 服务。

**已确认的产品决策**：
1. 私钥不出服务端：不改 frpc 配置，frps 在 `checkproxy` 时从商业 API 拉取证书。
2. 复用现有 `ssl_certificates` 表，新增“手动导入”（`provider=manual`、`status=issued`）。
3. 隧道表单增加“HTTP 回源”开关 + 证书下拉（默认按域名自动匹配，可手动改）。

**目标链路**：
```
访客 --HTTPS--> frps:443（用户证书终止 TLS）--明文 HTTP over frp work conn--> 用户本地 http://localip:port
```

---

## 总体改动

| 层 | 改动 |
| --- | --- |
| 数据库 | `tunnel` 增加 `https_terminate`、`ssl_certificate_id` |
| API | 证书导入接口、隧道字段与校验、`checkproxy` 返回证书、证书删除保护 |
| frps | 新增 `TLSMaterial` 传递链路；`HTTPSProxy` 终止 TLS 并复用 HTTP 反向代理回源 |
| Panel | 免费SSL 增加“导入证书”；HTTPS 隧道表单增加“HTTP 回源”开关与证书选择 |

---

## Phase 1：API（先部署，保持向后兼容）

### 1.1 数据库迁移

新增 `src/main/resources/db/migration/20261205_tunnel_https_terminate.sql`（按仓库约定手动执行）：

```sql
ALTER TABLE tunnel
  ADD COLUMN https_terminate VARCHAR(10) NOT NULL DEFAULT 'false',
  ADD COLUMN ssl_certificate_id INT NULL,
  ADD INDEX idx_tunnel_ssl_cert (ssl_certificate_id);
```

### 1.2 隧道字段贯通

- `entity/Tunnel.java`：新增 `httpsTerminate`、`sslCertificateId` 及 getter/setter。
- `mapper/TunnelMapper.java`：
  - `@Results(id="tunnelResult")` 增加两列映射；
  - `insertTunnel`、`updateTunnel` 显式列补两列；
  - 显式 SELECT 列表（`inquireTunnelByUserIdAndNames`、`inquireTunnelByUserIdAndNode`）补两列。**不能漏**，否则 ResultMap 报列不存在。
- `controller/TunnelController.java`（创建/更新）：
  - 读取 `httpsTerminate`（复用 `getStringValue`）与 `sslCertificateId`；
  - 仅 `porttype=https` 才允许回源；开启时必须选证书；
  - 校验：证书归属当前用户、`status=issued`、未过期、证书域名覆盖 `banddomain`；
  - 非 https 或关闭时强制写 `false` / `NULL`；
  - 需注入 `SslCertificateService`。

### 1.3 手动导入证书

- 新增 `utils/CertificateUtil.java`（JDK `CertificateFactory` + BouncyCastle，pom 已含）：
  - 解析 PEM：leaf 证书 / 中间链 / 私钥；
  - 用 `Signature` 签验校验公私钥配对（RSA / EC / Ed25519）；
  - 提取 SAN DNS + CN、`notBefore` / `notAfter`；
  - `coversDomain(String certDomains, String domain)`：支持 `*.example.com` 仅匹配一级子域。
- `controller/SslCertificateController.java` 新增 `POST /ssl/import`：
  - body：`certificate`（可含整链）、`privateKey`、`domains`（可选，缺省从证书解析）；
  - 校验、规范化域名、`isOfficialDomain` 拦截、`checkCertificatePermission` 配额；
  - 入库：`provider=manual`、`status=issued`、`certificate`=leaf、`chain`=中间链、`issuedAt/expiresAt` 取证书时间；
  - 响应不回传私钥。
- `service/dns/SslCertificateService.java`：
  - 新增 `importCertificate(...)`；
  - `deleteCertificate`：`manual` 证书不扣 1000 积分；删除前检查是否被隧道引用，被引用则拒绝；
  - 新增引用计数查询（在 `TunnelMapper` 加 `countBySslCertificateId`）。

### 1.4 `checkproxy` 下发证书

`controller/CfgV2Controller.java`：
- `SQL_TUNNEL_BY_ID` / `SQL_TUNNELS_BY_USER_NODE`、`TunnelRowMapper`、内部 `Tunnel` 构造器补 `https_terminate`、`ssl_certificate_id`；
- `checkProxy`（约 L174-214）在匹配到隧道后：
  - 仅当 `type=https && https_terminate=true`；
  - 按 `ssl_certificate_id + userid` 查 `ssl_certificates`，要求 `status=issued`、未过期、证书域名覆盖 `tunnel.dorp`；
  - 返回 `resp.put("tls", Map.of("cert", leaf + "\n" + chain, "key", privateKey))`；
  - 证书不可用直接抛业务错误，让隧道启动失败可见，避免静默退化成 TLS 透传。

> `buildConfig` / `TunnelConfigService` **不输出**任何证书字段，frpc 配置保持原样。

---

## Phase 2：frps 终止 TLS + HTTP 回源

### 2.1 证书传递（不走 annotations，避免泄漏到 frps dashboard / 插件上下文）

- `server/commercial_api.go`：
  - `commercialAPIResponse` 增加 `TLS *struct{ Cert, Key string }`；
  - `CheckProxyAndApplyLimit` 返回值增加 `*proxy.TLSMaterial`。
- `server/control.go`：
  - `handleNewProxy` 接收 `tlsMaterial`，传给 `RegisterProxy` / `registerProxy`；
  - `proxy.Options` 增加 `TLSMaterial`，`BaseProxy` 保存。
- `server/proxy/proxy.go`：定义 `TLSMaterial{Certificate, PrivateKey string}`。

### 2.2 复用后端连接获取

- 将 `HTTPProxy.GetRealConn` 与 `updateStatsAfterClosedConn` 上移到 `BaseProxy`（`Transport` 改从 `GetConfigurer().GetBaseConfig().Transport` 取），HTTPProxy 保留行为，HTTPSProxy 直接复用。

### 2.3 `HTTPSProxy` 终止分支（server/proxy/https.go）

- `Run()`：若 `pxy.tlsMaterial != nil`，走新分支：
  1. `tls.X509KeyPair(cert, key)`，失败则返回错误；
  2. 每代理独立 `vhost.NewRouters()` + `vhost.NewHTTPReverseProxy`（避免污染明文 HTTP 路由）；
  3. 每个 domain 注册路由：`CreateConnFn = pxy.GetRealConn`、`AccessFilter = TunnelAccessRules().Check`、`RequestFilter = rc.DomainWhitelist.FilterHTTP`（防 SNI/Host 不一致）；
  4. `listenForDomain()` 后 `tls.NewListener(l, tlsCfg)`，`http.Server{Handler: rp, ReadHeaderTimeout: 60s}.Serve(...)`；
  5. `tlsCfg.NextProtos = []string{"http/1.1"}`（首版不支持 h2，避免 WebSocket 受影响）；
  6. **不调用** `startCommonTCPListenersHandler()`；
  7. `closeFuncs` 中 `srv.Close()` + 路由注销。
- `Close()`：先关闭 `http.Server`（释放 TLS 连接），再 `BaseProxy.Close()`。
- group 模式与终止模式互斥（面板不产生 group，返回错误即可）。

---

## Phase 3：Panel

### 3.1 导入证书

- `src/api/v2/ssl/ssl.ts`：`SSLProvider` 增加 `'manual'`；新增 `importCertificate(params)`；`CertificateListItem` 同步。
- `src/pages/Expand/FreeSSL/`：
  - `index.vue` 头部增加“导入证书”按钮；
  - 新增 `components/ImportCertificateModal.vue`：证书 PEM、私钥 PEM、域名（可留空自动解析）；
  - `constants.ts` 的 `PROVIDER_NAMES` 增加 `manual: '手动导入'`；
  - 列表/卡片保持现有展示与删除逻辑（删除时后端会拦截被引用证书）。

### 3.2 隧道表单

- `types.ts`：`TunnelFormData` 增加 `httpsTerminate: boolean`、`sslCertificateId: number | null`；`TunnelCard` 增加对应可选字段。
- `composables/useTunnelForm.ts`：默认 `false / null`。
- `components/TunnelFormModal.vue`（HTTPS 区）：新增“HTTP 回源（节点终止 TLS）”开关；开启后展示证书下拉（拉取 `/ssl/list`，过滤 `issued` 且未过期；按当前域名自动匹配默认值）。
- `useTunnelCreate.ts` / `useTunnelEdit.ts`：payload 增加 `httpsTerminate`、`sslCertificateId`（仅 HTTPS）。
- `index.vue` 编辑回填：`httpsTerminate === 'true'`、`sslCertificateId`；`checkFormData` 增加“开启回源必须选择证书”。
- `api/v2/tunnel/tunnel.ts`：创建/更新参数与列表类型补字段。

---

## 关键规则与边界

- **证书顺序**：`tls.X509KeyPair` 需要 leaf 优先，`checkproxy` 返回 `leaf + chain`。
- **安全**：证书走服务端 API→frps，不进入 frpc 配置；终止分支使用独立 Router + `FilterHTTP`，避免 domain fronting。
- **兼容**：`apiEnable=false`、旧 frps 或旧 API 下该功能不可用；先升级 API/frps，再放开面板开关。
- **生效时机**：证书/隧道保存在建连时拉取；更换证书后需重启 frpc（或触发隧道重连）。
- **配额/费用**：手动导入计入已签发证书配额；手动导入证书删除不扣积分；被隧道引用时禁止删除。
- **首版限制**：仅 HTTP/1.1（含 WebSocket），不做 h2；不做证书热更新/自动续期。
- 不修改 `conf/frps.toml`、`conf/frpc.toml`。

---

## 验证

**frp**
- `go build -tags "frps,noweb" ./cmd/frps`、`go vet`、`go test ./server/proxy/... ./pkg/util/vhost/...`。
- 单测：`CheckProxyAndApplyLimit` 解析 `tls` 并返回 `TLSMaterial`。
- e2e（仿 `test/e2e/v1/basic/domain_whitelist.go`，mock `/cfg` 返回证书）：HTTPS 访问返回本地 HTTP 内容、`X-Forwarded-Proto=https`、Host 正确、WebSocket 可升级、证书错误时启动失败。

**API**
- `mvn -o -q -DskipTests compile`。
- 单测：PEM 解析/公私钥配对/通配域名覆盖/过期拒绝；`checkProxy` 返回 `tls`；删除被引用证书被拒。

**Panel**
- `npx vite build`。
- 手测：导入自签证书 → 建 HTTPS 隧道选“HTTP 回源” → 启动 frpc → `curl --resolve 域名:443:节点IP https://域名` 命中本地 HTTP 服务；关闭回源恢复原有 TLS 透传行为。

---

## 不在本次范围

- TLS 证书热更新（不重连生效）、自动续期/自动匹配证书。
- HTTP/2 回源、非 `https` 类型的回源。
- 为旧版非 `/v2` 节点 API（CfgController）补证书下发。
