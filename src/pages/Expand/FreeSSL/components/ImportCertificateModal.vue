<template>
    <n-modal :show="show" @update:show="$emit('update:show', $event)">
        <n-card class="modal-card" size="large" :bordered="false">
            <div class="header">
                <div class="title">导入 SSL 证书</div>
                <div class="subtitle">粘贴 PEM 格式的证书与私钥，导入后可用于 HTTPS 隧道的 HTTP 回源</div>
            </div>

            <n-form ref="formRef" :model="form" :rules="rules" label-placement="top">
                <n-form-item label="域名（可选）" path="domains">
                    <n-input
                        v-model:value="form.domains"
                        placeholder="例如 example.com, *.example.com；留空则从证书自动识别"
                    />
                </n-form-item>
                <n-form-item label="证书（PEM）" path="certificate">
                    <n-input
                        v-model:value="form.certificate"
                        type="textarea"
                        :rows="7"
                        placeholder="-----BEGIN CERTIFICATE-----"
                        :input-props="{ autocomplete: 'off', spellcheck: false }"
                    />
                </n-form-item>
                <n-form-item label="私钥（PEM）" path="privateKey">
                    <n-input
                        v-model:value="form.privateKey"
                        type="textarea"
                        :rows="6"
                        placeholder="-----BEGIN PRIVATE KEY-----"
                        :input-props="{ autocomplete: 'off', spellcheck: false }"
                    />
                </n-form-item>
                <n-alert type="warning">
                    私钥仅保存在服务端数据库中，不会写入用户的 frpc 配置。请确认使用自己的证书。
                </n-alert>
                <div class="footer">
                    <n-button quaternary :disabled="loading" @click="$emit('update:show', false)">取消</n-button>
                    <n-button type="primary" round :loading="loading" @click="submit">导入证书</n-button>
                </div>
            </n-form>
        </n-card>
    </n-modal>
</template>

<script lang="ts" setup>
import { reactive, ref, watch } from 'vue';
import type { FormInst } from 'naive-ui';

interface Props {
    show: boolean;
    loading: boolean;
}

const props = defineProps<Props>();
const emit = defineEmits<{
    'update:show': [boolean];
    submit: [{ certificate: string; privateKey: string; domains?: string }];
}>();

const formRef = ref<FormInst | null>(null);
const form = reactive({
    domains: '',
    certificate: '',
    privateKey: '',
});

const rules = {
    certificate: { required: true, message: '请粘贴证书内容' },
    privateKey: { required: true, message: '请粘贴私钥内容' },
};

watch(
    () => props.show,
    (show) => {
        if (!show) {
            form.domains = '';
            form.certificate = '';
            form.privateKey = '';
            formRef.value?.restoreValidation();
        }
    }
);

const submit = async () => {
    await formRef.value?.validate();
    const domains = form.domains.trim();
    emit('submit', {
        certificate: form.certificate.trim(),
        privateKey: form.privateKey.trim(),
        domains: domains || undefined,
    });
};
</script>

<style scoped>
.modal-card {
    width: 100%;
    max-width: 640px;
    margin: 0 auto;
}

.header {
    margin-bottom: 16px;
}

.title {
    font-size: 20px;
    font-weight: 600;
}

.subtitle {
    margin-top: 4px;
    font-size: 13px;
    color: var(--n-text-color-3);
}

.footer {
    display: flex;
    justify-content: flex-end;
    gap: 12px;
    margin-top: 20px;
}

@media (max-width: 640px) {
    .modal-card {
        max-width: 100%;
        margin: 16px;
    }

    .footer {
        flex-direction: column-reverse;
    }

    .footer .n-button {
        width: 100%;
    }
}
</style>
