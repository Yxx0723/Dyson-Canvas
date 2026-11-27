<template>
  <UContainer class="py-6 pb-20 lg:pb-6 space-y-6">
    <div class="animate-fade-in-up">
      <h2 class="text-2xl font-medium tracking-brand text-highlighted">{{ tr('Device management') }}</h2>
      <p class="text-sm text-muted mt-0.5">{{ tr('View and manage devices activated by your licenses.') }}</p>
    </div>

    <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

    <UCard class="shadow-app border-0 ring-1 ring-default overflow-hidden">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center border-b border-default pb-4 mb-4">
        <UInput
          :model-value="search"
          icon="i-lucide-search"
          :placeholder="tr('Search devices, hosts, licenses, or products...')"
          class="sm:flex-1"
          @update:model-value="setSearch"
        />
        <USelect
          v-model="statusFilter"
          :items="statusFilterOptions"
          :placeholder="tr('All devices')"
          class="sm:w-44"
        />
      </div>

      <div v-if="loading" class="space-y-3">
        <div v-for="i in 5" :key="i" class="h-12 rounded-lg animate-shimmer" />
      </div>

      <div
        v-else-if="items.length === 0"
        class="flex flex-col items-center justify-center py-16 px-4 text-center"
      >
        <UIcon name="i-lucide-monitor-off" class="h-8 w-8 text-dimmed mb-3" />
        <h3 class="text-lg font-medium tracking-brand text-highlighted mb-1">
          {{ total === 0 && !search && statusFilter === 'all' ? tr('No device activations yet') : tr('No matching devices') }}
        </h3>
        <p class="text-sm text-muted">{{ tr('Devices will appear here after a license is activated on a machine.') }}</p>
      </div>

      <template v-else>
        <UTable
          v-model:sorting="sorting"
          :columns="columns"
          :data="items"
          :sorting-options="{ manualSorting: true }"
        >
          <template #display_name-cell="{ row }">
            <div class="max-w-56 space-y-1">
              <div class="truncate font-medium text-highlighted">{{ row.original.display_name }}</div>
              <div v-if="row.original.hostname" class="truncate text-xs text-muted">{{ row.original.hostname }}</div>
              <code class="block truncate font-mono text-xs text-dimmed">{{ row.original.fingerprint }}</code>
            </div>
          </template>

          <template #license_label-cell="{ row }">
            <div class="max-w-48 space-y-1">
              <div class="truncate font-medium text-highlighted">{{ row.original.license_label }}</div>
              <code class="font-mono text-xs text-muted">{{ row.original.license_key_prefix }}</code>
            </div>
          </template>

          <template #last_seen_at-cell="{ row }">
            <div class="text-toned">{{ formatDate(row.original.last_seen_at) }}</div>
            <div v-if="row.original.last_seen_ip" class="text-xs text-muted">{{ row.original.last_seen_ip }}</div>
          </template>

          <template #deactivated_at-cell="{ row }">
            <UBadge :color="row.original.deactivated_at ? 'neutral' : 'success'" variant="subtle" size="sm">
              {{ row.original.deactivated_at ? tr('Released') : tr('Active') }}
            </UBadge>
          </template>

          <template #actions-cell="{ row }">
            <div v-if="canWrite && !row.original.deactivated_at" class="flex justify-end gap-1">
              <UTooltip :text="tr('Rename')">
                <UButton
                  color="neutral"
                  variant="ghost"
                  size="xs"
                  icon="i-lucide-pencil"
                  @click="openRename(row.original)"
                />
              </UTooltip>
              <UTooltip :text="tr('Release')">
                <UButton
                  color="error"
                  variant="ghost"
                  size="xs"
                  icon="i-lucide-unlink"
                  :loading="actionId === row.original.id"
                  @click="openReleaseConfirm(row.original)"
                />
              </UTooltip>
            </div>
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

    <UModal v-model:open="showRename" :title="tr('Rename device')">
      <template #body>
        <UForm class="space-y-4" @submit="confirmRename">
          <UFormField :label="tr('Device name')" name="name">
            <UInput v-model="renameValue" :placeholder="tr('e.g. Work laptop')" />
          </UFormField>
          <UAlert v-if="renameError" color="error" variant="subtle" :title="renameError" />
          <div class="flex justify-end gap-2">
            <UButton color="neutral" variant="outline" @click="showRename = false">
              {{ tr('Cancel') }}
            </UButton>
            <UButton type="submit" :loading="renaming">
              {{ tr('Save') }}
            </UButton>
          </div>
        </UForm>
      </template>
    </UModal>

    <ConfirmModal
      v-model:open="showReleaseConfirm"
      :title="tr('Release device')"
      :description="releaseConfirmDescription"
      :confirm-label="tr('Release')"
      confirm-color="error"
      :loading="releasing"
      :error="releaseError"
      @confirm="confirmRelease"
    />
  </UContainer>
</template>

<script setup lang="ts">
import type { ManagedMachine, MachineListQueryParams } from '~/types'

const { tr, locale } = useAppLocale()
definePageMeta({
  middleware: 'auth'
})

const { listMachines, updateLicenseMachine, releaseLicenseMachine } = useApi()
const { canWrite } = useAuth()
const { success: toastSuccess } = useAppToast()

const statusFilter = ref<'all' | 'active' | 'released'>('all')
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
  setFilter,
  setPage
} = usePaginatedList<ManagedMachine, MachineListQueryParams>({
  fetcher: (params) => listMachines(params),
  defaultSort: 'last_seen_at',
  fallbackErrorMessage: () => tr('Failed to load devices')
})

const showRename = ref(false)
const renameTarget = ref<ManagedMachine | null>(null)
const renameValue = ref('')
const renameError = ref('')
const renaming = ref(false)

const showReleaseConfirm = ref(false)
const releaseTarget = ref<ManagedMachine | null>(null)
const releaseError = ref('')
const releasing = ref(false)
const actionId = ref<string | null>(null)

const columns = computed(() => [
  { accessorKey: 'display_name', header: tr('Device'), enableSorting: true },
  { accessorKey: 'license_label', header: tr('License label'), enableSorting: true },
  { accessorKey: 'product_name', header: tr('Product'), enableSorting: true },
  { accessorKey: 'first_seen_at', header: tr('First seen'), enableSorting: true },
  { accessorKey: 'last_seen_at', header: tr('Last validated'), enableSorting: true },
  { accessorKey: 'validation_count', header: tr('Validations'), enableSorting: true },
  { accessorKey: 'deactivated_at', header: tr('Status') },
  { id: 'actions', header: '' }
])

const statusFilterOptions = computed(() => [
  { label: tr('All devices'), value: 'all' },
  { label: tr('Active'), value: 'active' },
  { label: tr('Released'), value: 'released' }
])

const formatDate = (value: string) => new Date(value).toLocaleString(locale.value === 'zh-CN' ? 'zh-CN' : 'en-US')

const releaseConfirmDescription = computed(() => {
  const name = releaseTarget.value?.display_name ?? tr('Device')
  return tr('Release "{name}"? This frees one activation slot for another device.', { name })
})

watch(statusFilter, (value) => {
  setFilter('status', value === 'all' ? undefined : value)
})

const openRename = (machine: ManagedMachine) => {
  renameTarget.value = machine
  renameValue.value = machine.name ?? machine.display_name
  renameError.value = ''
  showRename.value = true
}

const confirmRename = async () => {
  const machine = renameTarget.value
  if (!machine) {
    return
  }

  renaming.value = true
  renameError.value = ''
  try {
    await updateLicenseMachine(machine.license_id, machine.id, renameValue.value.trim() || null)
    showRename.value = false
    renameTarget.value = null
    toastSuccess(tr('Device renamed'))
    await refresh()
  } catch (err) {
    renameError.value = getApiErrorMessage(err, tr('Failed to rename device'))
  } finally {
    renaming.value = false
  }
}

const openReleaseConfirm = (machine: ManagedMachine) => {
  releaseTarget.value = machine
  releaseError.value = ''
  showReleaseConfirm.value = true
}

const confirmRelease = async () => {
  const machine = releaseTarget.value
  if (!machine) {
    return
  }

  actionId.value = machine.id
  releasing.value = true
  releaseError.value = ''
  try {
    await releaseLicenseMachine(machine.license_id, machine.id)
    showReleaseConfirm.value = false
    releaseTarget.value = null
    toastSuccess(tr('Device released'))
    await refresh()
  } catch (err) {
    releaseError.value = getApiErrorMessage(err, tr('Failed to release device'))
  } finally {
    actionId.value = null
    releasing.value = false
  }
}
</script>
