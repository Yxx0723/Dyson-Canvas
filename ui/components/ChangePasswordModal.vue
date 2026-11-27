<template>
  <UModal v-model:open="open" :title="tr('Change password')">
    <template #header>
      <div class="flex items-center gap-2">
        <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-brand-100 dark:bg-brand-900/40">
          <UIcon name="i-lucide-key-round" class="h-4 w-4 text-brand-600 dark:text-brand-400" />
        </div>
        <span class="font-semibold">{{ tr('Change password') }}</span>
      </div>
    </template>
    <template #body>
      <div v-if="success" class="space-y-4">
        <UAlert
          color="success"
          variant="subtle"
          :title="tr('Password updated')"
          :description="tr('Other sessions have been signed out.')"
          class="animate-fade-in"
        />
        <div class="flex justify-end pt-2">
          <UButton @click="open = false">
            {{ tr('Close') }}
          </UButton>
        </div>
      </div>
      <UForm v-else :state="form" class="space-y-4" @submit="onSubmit">
        <UFormField :label="tr('Current password')" name="currentPassword" required>
          <UInput
            v-model="form.currentPassword"
            type="password"
            autocomplete="current-password"
          />
        </UFormField>

        <UFormField :label="tr('New password')" name="password" required>
          <UInput
            v-model="form.password"
            type="password"
            autocomplete="new-password"
          />
        </UFormField>

        <UFormField :label="tr('Confirm new password')" name="confirmPassword" required>
          <UInput
            v-model="form.confirmPassword"
            type="password"
            autocomplete="new-password"
          />
        </UFormField>

        <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

        <div class="flex justify-end gap-2 pt-2">
          <UButton color="neutral" variant="outline" @click="open = false">
            {{ tr('Cancel') }}
          </UButton>
          <UButton type="submit" :loading="loading">
            {{ tr('Update password') }}
          </UButton>
        </div>
      </UForm>
    </template>
  </UModal>
</template>

<script setup lang="ts">
const { tr } = useAppLocale()

const open = defineModel<boolean>('open', { required: true })

const { changeOwnPassword } = useApi()
const { success: toastSuccess } = useAppToast()

const form = reactive({
  currentPassword: '',
  password: '',
  confirmPassword: ''
})

const loading = ref(false)
const error = ref('')
const success = ref(false)

watch(open, (value) => {
  if (!value) {
    return
  }
  form.currentPassword = ''
  form.password = ''
  form.confirmPassword = ''
  error.value = ''
  success.value = false
})

const onSubmit = async () => {
  if (!form.currentPassword) {
    error.value = tr('Current password is required')
    return
  }
  if (!form.password) {
    error.value = tr('New password is required')
    return
  }
  if (form.password.length < 8) {
    error.value = tr('New password must be at least 8 characters')
    return
  }
  if (form.password !== form.confirmPassword) {
    error.value = tr('Passwords do not match')
    return
  }

  loading.value = true
  error.value = ''

  try {
    await changeOwnPassword(form.currentPassword, form.password)
    toastSuccess(tr('Password updated'), tr('Other sessions have been signed out.'))
    success.value = true
  } catch (err: unknown) {
    error.value = getApiErrorMessage(err, tr('Failed to change password'))
  } finally {
    loading.value = false
  }
}
</script>
