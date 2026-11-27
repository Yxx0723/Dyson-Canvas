<template>
  <UContainer class="py-6 pb-20 lg:pb-6 space-y-6">
    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between animate-fade-in-up">
      <div>
        <h2 class="text-2xl font-medium tracking-brand text-highlighted">{{ tr('Users') }}</h2>
        <p class="text-sm text-muted mt-0.5">{{ tr('Manage admin accounts and roles') }}</p>
      </div>
      <UButton
        color="primary"
        icon="i-lucide-plus"
        size="md"
        class="transition-app shrink-0"
        @click="openCreate"
      >
        {{ tr('Create user') }}
      </UButton>
    </div>

    <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

    <UCard class="shadow-app border-0 ring-1 ring-default overflow-hidden">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center border-b border-default pb-4 mb-4">
        <UInput
          :model-value="search"
          icon="i-lucide-search"
          :placeholder="tr('Search by name or email...')"
          class="sm:flex-1"
          @update:model-value="setSearch"
        />
      </div>

      <div v-if="loading" class="space-y-3">
        <div v-for="i in 4" :key="i" class="h-12 rounded-lg animate-shimmer" />
      </div>

      <div
        v-else-if="items.length === 0"
        class="flex flex-col items-center justify-center py-16 px-4 text-center"
      >
        <h3 class="text-lg font-medium tracking-brand text-highlighted mb-1">
          {{ total === 0 && !search ? tr('No users yet') : tr('No matching users') }}
        </h3>
        <p class="text-sm text-muted mb-6">
          {{ tr('Create users to grant access to the admin console.') }}
        </p>
        <UButton v-if="total === 0 && !search" color="primary" icon="i-lucide-plus" @click="openCreate">
          {{ tr('Create user') }}
        </UButton>
      </div>

      <template v-else>
        <UTable
          v-model:sorting="sorting"
          :columns="columns"
          :data="items"
          :sorting-options="{ manualSorting: true }"
          class="[&_tbody_tr]:transition-app [&_tbody_tr:hover]:bg-muted [&_tbody_tr]:cursor-pointer"
          @select="(_e, row) => openDetails(row.original)"
        >
          <template #name-cell="{ row }">
            <span class="font-medium text-highlighted">{{ row.original.name }}</span>
          </template>

          <template #email-cell="{ row }">
            <span class="text-toned">{{ row.original.email }}</span>
          </template>

          <template #role-cell="{ row }">
            <UBadge color="neutral" variant="subtle" size="sm">{{ roleLabel(row.original.role) }}</UBadge>
          </template>

          <template #auth_provider-cell="{ row }">
            <UBadge color="neutral" variant="outline" size="sm" class="capitalize">
              {{ providerLabel(row.original.auth_provider) }}
            </UBadge>
          </template>

          <template #status-cell="{ row }">
            <UBadge
              :color="row.original.disabled_at ? 'error' : 'success'"
              variant="subtle"
              size="sm"
            >
              {{ row.original.disabled_at ? tr('Disabled') : tr('Active') }}
            </UBadge>
          </template>

          <template #last_login_at-cell="{ row }">
            <span>{{ row.original.last_login_at ? formatDate(row.original.last_login_at) : '—' }}</span>
          </template>

          <template #actions-cell="{ row }">
            <UDropdownMenu :items="getActionItems(row.original)">
              <UButton
                color="neutral"
                variant="ghost"
                icon="i-lucide-ellipsis-vertical"
                size="sm"
                :loading="actionId === row.original.id"
              />
            </UDropdownMenu>
          </template>
        </UTable>

        <div v-if="totalPages > 1" class="flex justify-end pt-4 border-t border-default mt-4">
          <UPagination
            :page="page"
            :items-per-page="pageSize"
            :total="total"
            @update:page="setPage"
          />
        </div>
      </template>
    </UCard>

    <UserFormModal v-model:open="showForm" :user="editingUser" @saved="refresh" />

    <ResetUserPasswordModal v-model:open="showReset" :user="resetTarget" />

    <DetailsModal
      v-model:open="showDetails"
      :title="detailsUser?.name ?? tr('User details')"
      icon="i-lucide-user"
      icon-bg-class="bg-brand-100 dark:bg-brand-900/40"
      icon-class="text-brand-600 dark:text-brand-400"
      :items="detailsItems"
    />

    <ConfirmModal
      v-model:open="showDeleteConfirm"
      :title="tr('Delete user')"
      :description="deleteConfirmDescription"
      :confirm-label="tr('Delete')"
      confirm-color="error"
      :loading="deleting"
      :error="deleteConfirmError"
      @confirm="confirmDelete"
    />

    <ConfirmModal
      v-model:open="showDisableConfirm"
      :title="tr('Disable user')"
      :description="disableConfirmDescription"
      :confirm-label="tr('Disable')"
      confirm-color="error"
      :loading="disabling"
      :error="disableConfirmError"
      @confirm="confirmDisable"
    />
  </UContainer>
</template>

<script setup lang="ts">
import type { DropdownMenuItem } from '@nuxt/ui'
import type { DetailItem, User } from '~/types'

const { tr, locale, roleLabel, providerLabel } = useAppLocale()
definePageMeta({
  middleware: ['auth', 'admin']
})

const { listUsers, deleteUser, disableUser, enableUser } = useApi()
const { user: currentUser } = useAuth()
const { success: toastSuccess } = useAppToast()

const {
  page,
  pageSize,
  search,
  items,
  total,
  totalPages,
  loading,
  error,
  sorting,
  refresh,
  setSearch,
  setPage
} = usePaginatedList<User>({
  fetcher: (params) => listUsers(params)
})

const showForm = ref(false)
const showDetails = ref(false)
const showReset = ref(false)
const editingUser = ref<User | null>(null)
const detailsUser = ref<User | null>(null)
const resetTarget = ref<User | null>(null)
const showDeleteConfirm = ref(false)
const showDisableConfirm = ref(false)
const deleteTarget = ref<User | null>(null)
const disableTarget = ref<User | null>(null)
const deleteConfirmError = ref('')
const disableConfirmError = ref('')
const actionId = ref<string | null>(null)
const deleting = ref(false)
const disabling = ref(false)

const columns = computed(() => [
  { accessorKey: 'name', header: tr('Name'), enableSorting: true },
  { accessorKey: 'email', header: tr('Email'), enableSorting: true },
  { accessorKey: 'role', header: tr('Role'), enableSorting: true },
  { accessorKey: 'auth_provider', header: tr('Provider') },
  { accessorKey: 'status', header: tr('Status') },
  { accessorKey: 'last_login_at', header: tr('Last login'), enableSorting: true },
  { id: 'actions', header: '' }

])

const formatDate = (value: string) => new Date(value).toLocaleString(locale.value === 'zh-CN' ? 'zh-CN' : 'en-US')

const detailsItems = computed((): DetailItem[] => {
  const user = detailsUser.value
  if (!user) {
    return []
  }
  return [
    { label: tr('Name'), value: user.name },
    { label: tr('Email'), value: user.email },
    { label: tr('Role'), value: roleLabel(user.role) },
    { label: tr('Status'), value: user.disabled_at ? tr('Disabled') : tr('Active') },
    { label: tr('Auth provider'), value: providerLabel(user.auth_provider) },
    { label: tr('Last login'), value: user.last_login_at ? formatDate(user.last_login_at) : '—' },
    { label: tr('Created'), value: formatDate(user.created_at) }
  ]
})

const deleteConfirmDescription = computed(() => {
  const name = deleteTarget.value?.name ?? tr('this user')
  return tr('Are you sure you want to delete "{name}"? This cannot be undone.', { name })
})

const disableConfirmDescription = computed(() => {
  const name = disableTarget.value?.name ?? tr('this user')
  return tr('Are you sure you want to disable "{name}"? They will no longer be able to sign in.', { name })
})

const openCreate = () => {
  editingUser.value = null
  showForm.value = true
}

const openEdit = (user: User) => {
  editingUser.value = user
  showForm.value = true
}

const openDetails = (user: User) => {
  detailsUser.value = user
  showDetails.value = true
}

const openDelete = (user: User) => {
  deleteTarget.value = user
  deleteConfirmError.value = ''
  showDeleteConfirm.value = true
}

const openDisable = (user: User) => {
  disableTarget.value = user
  disableConfirmError.value = ''
  showDisableConfirm.value = true
}

const openReset = (user: User) => {
  resetTarget.value = user
  showReset.value = true
}

const isSelf = (user: User) => currentUser.value?.id === user.id

const getActionItems = (user: User): DropdownMenuItem[][] => {
  const menuItems: DropdownMenuItem[] = [
    { label: tr('View details'), icon: 'i-lucide-info', onSelect: () => openDetails(user) },
    { label: tr('Edit'), icon: 'i-lucide-pencil', onSelect: () => openEdit(user) },
    { label: tr('Reset password'), icon: 'i-lucide-key-round', onSelect: () => openReset(user) }
  ]

  if (!isSelf(user)) {
    if (user.disabled_at) {
      menuItems.push({
        label: tr('Enable'),
        icon: 'i-lucide-user-check',
        onSelect: () => toggleDisabled(user)
      })
    } else {
      menuItems.push({
        label: tr('Disable'),
        icon: 'i-lucide-user-x',
        color: 'warning',
        onSelect: () => openDisable(user)
      })
    }
  }

  const destructive: DropdownMenuItem[] = []
  if (!isSelf(user)) {
    destructive.push({
      label: tr('Delete'),
      icon: 'i-lucide-trash-2',
      color: 'error',
      onSelect: () => openDelete(user)
    })
  }

  return destructive.length > 0 ? [menuItems, destructive] : [menuItems]
}

const toggleDisabled = async (user: User) => {
  actionId.value = user.id
  try {
    await enableUser(user.id)
    toastSuccess(tr('User enabled'))
    await refresh()
  } catch (err) {
    error.value = getApiErrorMessage(err, tr('Failed to enable user'))
  } finally {
    actionId.value = null
  }
}

const confirmDisable = async () => {
  if (!disableTarget.value) {
    return
  }

  actionId.value = disableTarget.value.id
  disabling.value = true
  try {
    await disableUser(disableTarget.value.id)
    showDisableConfirm.value = false
    disableTarget.value = null
    disableConfirmError.value = ''
    toastSuccess(tr('User disabled'))
    await refresh()
  } catch (err) {
    disableConfirmError.value = getApiErrorMessage(err, tr('Failed to disable user'))
  } finally {
    actionId.value = null
    disabling.value = false
  }
}

const confirmDelete = async () => {
  if (!deleteTarget.value) {
    return
  }
  actionId.value = deleteTarget.value.id
  deleting.value = true
  try {
    await deleteUser(deleteTarget.value.id)
    showDeleteConfirm.value = false
    deleteTarget.value = null
    deleteConfirmError.value = ''
    toastSuccess(tr('User deleted'))
    await refresh()
  } catch (err) {
    deleteConfirmError.value = getApiErrorMessage(err, tr('Failed to delete user'))
  } finally {
    actionId.value = null
    deleting.value = false
  }
}
</script>
