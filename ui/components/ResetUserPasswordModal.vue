<template>
  <UModal v-model:open="open" :title="modalTitle">
    <template #header>
      <div class="flex items-center gap-2">
        <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-brand-100 dark:bg-brand-900/40">
          <UIcon name="i-lucide-key-round" class="h-4 w-4 text-brand-600 dark:text-brand-400" />
        </div>
        <span class="font-semibold">{{ tr('Reset password') }}</span>
      </div>
    </template>
    <template #body>
      <div v-if="success" class="space-y-4">
        <UAlert
          color="success"
          variant="subtle"
          :title="tr('Password updated')"
          class="animate-fade-in"
        />
        <div class="flex justify-end pt-2">
          <UButton @click="open = false">
            {{ tr('Close') }}
          </UButton>
        </div>
      </div>
      <UForm v-else :state="form" class="space-y-4" @submit="onSubmit">
        <p v-if="user" class="text-sm text-muted">
          {{ tr('Set a new password for') }} <span class="font-medium text-highlighted">{{ user.name }}</span>.
        </p>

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
            {{ tr('Reset password') }}
          </UButton>
        </div>
      </UForm>
    </template>
  </UModal>
</template>

<script setup lang="ts">
import type { User } from '~/types'

const { tr } = useAppLocale()
const props = defineProps<{
  user: User | null
}>()

const open = defineModel<boolean>('open', { required: true })

const { setUserPassword } = useApi()
const { success: toastSuccess } = useAppToast()

const form = reactive({
  password: '',
  confirmPassword: ''
})

const loading = ref(false)
const error = ref('')
const success = ref(false)

const modalTitle = computed(() => {
  if (!props.user) {
    return tr('Reset password')
  }
  return tr('Reset password for {name}', { name: props.user.name })
})

watch(open, (value) => {
  if (!value) {
    return
  }
  form.password = ''
  form.confirmPassword = ''
  error.value = ''
  success.value = false
})

const onSubmit = async () => {
  if (!props.user) {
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
    await setUserPassword(props.user.id, form.password)
    toastSuccess(tr('Password updated'))
    success.value = true
  } catch (err: unknown) {
    error.value = getApiErrorMessage(err, tr('Failed to reset password'))
  } finally {
    loading.value = false
  }
}
</script>
