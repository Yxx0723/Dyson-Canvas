<template>
  <UModal v-model:open="open" :title="user ? tr('Edit user') : tr('Create user')">
    <template #header>
      <div class="flex items-center gap-2">
        <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-brand-100 dark:bg-brand-900/40">
          <UIcon :name="user ? 'i-lucide-pencil' : 'i-lucide-plus'" class="h-4 w-4 text-brand-600 dark:text-brand-400" />
        </div>
        <span class="font-semibold">{{ user ? tr('Edit user') : tr('Create user') }}</span>
      </div>
    </template>
    <template #body>
      <UForm :state="form" class="space-y-4" @submit="onSubmit">
        <UFormField :label="tr('Name')" name="name" required>
          <UInput v-model="form.name" :placeholder="tr('e.g. Jane Smith')" />
        </UFormField>

        <UFormField :label="tr('Email')" name="email" required>
          <UInput v-model="form.email" type="email" :placeholder="tr('e.g. jane@example.com')" />
        </UFormField>

        <UFormField v-if="!user" :label="tr('Password')" name="password" required>
          <UInput v-model="form.password" type="password" autocomplete="new-password" />
        </UFormField>

        <UFormField :label="tr('Role')" name="role" required>
          <USelectMenu
            v-model="form.role"
            :items="roleOptions"
            value-key="value"
            label-key="label"
          />
        </UFormField>

        <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

        <div class="flex justify-end gap-2 pt-2">
          <UButton color="neutral" variant="outline" @click="open = false">
            {{ tr('Cancel') }}
          </UButton>
          <UButton type="submit" :loading="loading">
            {{ user ? tr('Save') : tr('Create') }}
          </UButton>
        </div>
      </UForm>
    </template>
  </UModal>
</template>

<script setup lang="ts">
import type { User, UserRole } from '~/types'

const { tr } = useAppLocale()
const props = defineProps<{
  user: User | null
}>()

const open = defineModel<boolean>('open', { required: true })
const emit = defineEmits<{
  saved: []
}>()

const { createUser, updateUser } = useApi()
const { success: toastSuccess } = useAppToast()

const roleOptions = computed(() => [
  { label: tr('Admin'), value: 'admin' as UserRole },
  { label: tr('Operator'), value: 'operator' as UserRole },
  { label: tr('Viewer'), value: 'viewer' as UserRole }

])

const form = reactive({
  name: '',
  email: '',
  password: '',
  role: 'viewer' as UserRole
})

const loading = ref(false)
const error = ref('')

watch(open, (value) => {
  if (!value) {
    return
  }
  if (props.user) {
    form.name = props.user.name
    form.email = props.user.email
    form.password = ''
    form.role = props.user.role
  } else {
    form.name = ''
    form.email = ''
    form.password = ''
    form.role = 'viewer'
  }
  error.value = ''
})

const onSubmit = async () => {
  if (!form.name.trim()) {
    error.value = tr('Name is required')
    return
  }
  if (!form.email.trim()) {
    error.value = tr('Email is required')
    return
  }
  if (!props.user && !form.password) {
    error.value = tr('Password is required')
    return
  }
  if (!props.user && form.password.length < 8) {
    error.value = tr('Password must be at least 8 characters')
    return
  }

  loading.value = true
  error.value = ''

  try {
    if (props.user) {
      await updateUser(props.user.id, {
        name: form.name.trim(),
        email: form.email.trim(),
        role: form.role
      })
    } else {
      await createUser({
        name: form.name.trim(),
        email: form.email.trim(),
        password: form.password,
        role: form.role
      })
    }
    open.value = false
    toastSuccess(props.user ? tr('User updated') : tr('User created'))
    emit('saved')
  } catch (err) {
    error.value = getApiErrorMessage(err, props.user ? tr('Failed to update user') : tr('Failed to create user'))
  } finally {
    loading.value = false
  }
}
</script>
