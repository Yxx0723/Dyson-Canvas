<template>
  <UModal v-model:open="open" :title="tr('Create license')">
    <template #header>
      <div class="flex items-center gap-2">
        <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-brand-100 dark:bg-brand-900/40">
          <UIcon name="i-lucide-plus" class="h-4 w-4 text-brand-600 dark:text-brand-400" />
        </div>
        <span class="font-semibold">{{ tr('Create license') }}</span>
      </div>
    </template>
    <template #body>
      <UForm :state="form" class="space-y-4" @submit="onSubmit">
        <UFormField :label="tr('Label')" name="label" required>
          <UInput v-model="form.label" :placeholder="tr('e.g. Acme Corp production')" />
        </UFormField>

        <ProductPolicySelect
          v-model:product-id="form.productId"
          v-model:policy-id="form.policyId"
        />

        <UFormField name="usePolicyExpiration">
          <UCheckbox v-model="form.usePolicyExpiration" :label="tr('Use policy expiration')" />
        </UFormField>

        <p v-if="form.usePolicyExpiration && policyExpirationHint" class="text-sm text-muted">
          {{ policyExpirationHint }}
        </p>

        <UFormField v-if="!form.usePolicyExpiration" :label="tr('Expiration date')" name="expiresAt">
          <UInput v-model="form.expiresAt" type="datetime-local" />
        </UFormField>

        <UFormField name="usePolicyActivations">
          <UCheckbox v-model="form.usePolicyActivations" :label="tr('Use policy activation limit')" />
        </UFormField>

        <p v-if="form.usePolicyActivations && policyActivationsHint" class="text-sm text-muted">
          {{ policyActivationsHint }}
        </p>

        <UFormField v-if="!form.usePolicyActivations" :label="tr('Max activations')" name="maxActivations" required>
          <UInput v-model.number="form.maxActivations" type="number" min="1" />
        </UFormField>

        <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

        <div class="flex justify-end gap-2 pt-2">
          <UButton color="neutral" variant="outline" @click="open = false">
            {{ tr('Cancel') }}
          </UButton>
          <UButton type="submit" :loading="loading">
            {{ tr('Create') }}
          </UButton>
        </div>
      </UForm>
    </template>
  </UModal>
</template>

<script setup lang="ts">
import type { CreateLicenseInput, License, Policy } from '~/types'

const { tr } = useAppLocale()
const open = defineModel<boolean>('open', { required: true })
const emit = defineEmits<{
  created: [license: License]
}>()

const { createLicense, listPolicies } = useApi()

const form = reactive({
  label: '',
  productId: null as string | null,
  policyId: null as string | null,
  usePolicyExpiration: true,
  expiresAt: '',
  usePolicyActivations: true,
  maxActivations: 3
})

const loading = ref(false)
const error = ref('')
const selectedPolicy = ref<Policy | null>(null)

const policyExpirationHint = computed(() => {
  if (!selectedPolicy.value) {
    return ''
  }
  if (selectedPolicy.value.duration_days == null) {
    return tr('This policy never expires.')
  }
  if (selectedPolicy.value.expiration_basis === 'on_first_validation') {
    return `Expires ${selectedPolicy.value.duration_days} days after first validation.`
  }
  return `Expires ${selectedPolicy.value.duration_days} days from creation.`
})

watch(() => form.policyId, async (policyId) => {
  selectedPolicy.value = null
  if (!policyId || !form.productId) {
    return
  }
  const policies = await listPolicies({ product_id: form.productId, page_size: 100 })
  selectedPolicy.value = policies.items.find((policy) => policy.id === policyId) ?? null
})

const policyActivationsHint = computed(() => {
  if (!selectedPolicy.value) {
    return ''
  }
  if (selectedPolicy.value.max_activations == null) {
    return tr('This policy allows unlimited machine activations.')
  }
  return `This policy allows up to ${selectedPolicy.value.max_activations} machine activations.`
})

watch(open, (value) => {
  if (value) {
    form.label = ''
    form.productId = null
    form.policyId = null
    form.usePolicyExpiration = true
    form.expiresAt = ''
    form.usePolicyActivations = true
    form.maxActivations = 3
    selectedPolicy.value = null
    error.value = ''
  }
})

const onSubmit = async () => {
  if (!form.label.trim()) {
    error.value = tr('Label is required')
    return
  }
  if (!form.productId) {
    error.value = tr('Product is required')
    return
  }
  if (!form.policyId) {
    error.value = tr('Policy is required')
    return
  }
  if (!form.usePolicyExpiration && !form.expiresAt) {
    error.value = tr('Expiration date is required when not using policy expiration')
    return
  }
  if (!form.usePolicyActivations && (!form.maxActivations || form.maxActivations < 1)) {
    error.value = tr('Max activations must be at least 1')
    return
  }

  loading.value = true
  error.value = ''

  try {
    const body: CreateLicenseInput = {
      label: form.label.trim(),
      product_id: form.productId,
      policy_id: form.policyId
    }

    if (!form.usePolicyExpiration) {
      body.expires_at = new Date(form.expiresAt).toISOString()
    }
    if (!form.usePolicyActivations) {
      body.max_activations = form.maxActivations
    }

    const license = await createLicense(body)
    open.value = false
    emit('created', license)
  } catch (err) {
    error.value = getApiErrorMessage(err, tr('Failed to create license'))
  } finally {
    loading.value = false
  }
}
</script>
