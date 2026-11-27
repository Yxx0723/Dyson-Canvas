<template>
  <UModal v-model:open="open" :title="product ? tr('Edit product') : tr('Create product')">
    <template #header>
      <div class="flex items-center gap-2">
        <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-brand-100 dark:bg-brand-900/40">
          <UIcon :name="product ? 'i-lucide-pencil' : 'i-lucide-plus'" class="h-4 w-4 text-brand-600 dark:text-brand-400" />
        </div>
        <span class="font-semibold">{{ product ? tr('Edit product') : tr('Create product') }}</span>
      </div>
    </template>
    <template #body>
      <UForm :state="form" class="space-y-4" @submit="onSubmit">
        <UFormField :label="tr('Name')" name="name" required>
          <UInput v-model="form.name" :placeholder="tr('e.g. Acme Widget Pro')" />
        </UFormField>

        <UFormField :label="tr('Code')" name="code" required>
          <UInput v-model="form.code" :placeholder="tr('e.g. acme-widget')" />
        </UFormField>

        <UFormField :label="tr('Description')" name="description">
          <UTextarea v-model="form.description" :placeholder="tr('Optional description')" :rows="3" />
        </UFormField>

        <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

        <div class="flex justify-end gap-2 pt-2">
          <UButton color="neutral" variant="outline" @click="open = false">
            {{ tr('Cancel') }}
          </UButton>
          <UButton type="submit" :loading="loading">
            {{ product ? tr('Save') : tr('Create') }}
          </UButton>
        </div>
      </UForm>
    </template>
  </UModal>
</template>

<script setup lang="ts">
import type { Product } from '~/types'

const { tr } = useAppLocale()
const props = defineProps<{
  product: Product | null
}>()

const open = defineModel<boolean>('open', { required: true })
const emit = defineEmits<{
  saved: []
}>()

const { createProduct, updateProduct } = useApi()
const { success: toastSuccess } = useAppToast()

const form = reactive({
  name: '',
  code: '',
  description: ''
})

const loading = ref(false)
const error = ref('')

watch(open, (value) => {
  if (!value) {
    return
  }
  if (props.product) {
    form.name = props.product.name
    form.code = props.product.code
    form.description = props.product.description ?? ''
  } else {
    form.name = ''
    form.code = ''
    form.description = ''
  }
  error.value = ''
})

const onSubmit = async () => {
  if (!form.name.trim()) {
    error.value = tr('Name is required')
    return
  }
  if (!form.code.trim()) {
    error.value = tr('Code is required')
    return
  }

  loading.value = true
  error.value = ''

  const payload = {
    name: form.name.trim(),
    code: form.code.trim(),
    description: form.description.trim() || null
  }

  try {
    if (props.product) {
      await updateProduct(props.product.id, payload)
    } else {
      await createProduct(payload)
    }
    open.value = false
    toastSuccess(props.product ? tr('Product updated') : tr('Product created'))
    emit('saved')
  } catch (err) {
    error.value = getApiErrorMessage(err, props.product ? tr('Failed to update product') : tr('Failed to create product'))
  } finally {
    loading.value = false
  }
}
</script>
