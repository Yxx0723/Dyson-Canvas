<template>
  <UContainer class="py-6 pb-20 lg:pb-6 space-y-6">
    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between animate-fade-in-up">
      <div>
        <h2 class="text-2xl font-medium tracking-brand text-highlighted">{{ tr('Products') }}</h2>
        <p class="text-sm text-muted mt-0.5">{{ tr('Manage the products your licenses belong to') }}</p>
      </div>
      <UButton
        v-if="canWrite"
        color="primary"
        icon="i-lucide-plus"
        size="md"
        class="transition-app shrink-0"
        @click="openCreate"
      >
        {{ tr('Create product') }}
      </UButton>
    </div>

    <UAlert v-if="error" color="error" variant="subtle" :title="error" class="animate-fade-in" />

    <UCard class="shadow-app border-0 ring-1 ring-default overflow-hidden">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center border-b border-default pb-4 mb-4">
        <UInput
          :model-value="search"
          icon="i-lucide-search"
          :placeholder="tr('Search by name or code...')"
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
          {{ total === 0 && !search ? tr('No products yet') : tr('No matching products') }}
        </h3>
        <p class="text-sm text-muted mb-6">
          {{ tr('Create a product before issuing licenses.') }}
        </p>
        <UButton v-if="total === 0 && !search && canWrite" color="primary" icon="i-lucide-plus" @click="openCreate">
          {{ tr('Create product') }}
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

          <template #code-cell="{ row }">
            <code class="text-xs font-mono bg-elevated px-2 py-0.5 rounded">
              {{ row.original.code }}
            </code>
          </template>

          <template #description-cell="{ row }">
            <UTooltip
              v-if="row.original.description"
              :text="row.original.description"
            >
              <span class="block max-w-md truncate text-toned">
                {{ row.original.description }}
              </span>
            </UTooltip>
            <span v-else class="text-muted">—</span>
          </template>

          <template #created_at-cell="{ row }">
            <span>{{ formatDate(row.original.created_at) }}</span>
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

    <ProductFormModal v-model:open="showForm" :product="editingProduct" @saved="refresh" />

    <DetailsModal
      v-model:open="showDetails"
      :title="detailsProduct?.name ?? tr('Product details')"
      icon="i-lucide-package"
      icon-bg-class="bg-brand-100 dark:bg-brand-900/40"
      icon-class="text-brand-600 dark:text-brand-400"
      :items="detailsItems"
    />

    <ConfirmModal
      v-model:open="showDeleteConfirm"
      :title="tr('Delete product')"
      :description="deleteConfirmDescription"
      :confirm-label="tr('Delete')"
      confirm-color="error"
      :loading="deleting"
      :error="deleteConfirmError"
      @confirm="confirmDelete"
    />
  </UContainer>
</template>

<script setup lang="ts">
import type { DropdownMenuItem } from '@nuxt/ui'
import type { DetailItem, Product } from '~/types'

const { tr, locale } = useAppLocale()
definePageMeta({
  middleware: 'auth'
})

const { listProducts, deleteProduct } = useApi()
const { canWrite } = useAuth()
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
} = usePaginatedList<Product>({
  fetcher: (params) => listProducts(params)
})

const showForm = ref(false)
const showDetails = ref(false)
const editingProduct = ref<Product | null>(null)
const detailsProduct = ref<Product | null>(null)
const showDeleteConfirm = ref(false)
const deleteTarget = ref<Product | null>(null)
const deleteConfirmError = ref('')
const actionId = ref<string | null>(null)
const deleting = ref(false)

const columns = computed(() => [
  { accessorKey: 'name', header: tr('Name'), enableSorting: true },
  { accessorKey: 'code', header: tr('Code'), enableSorting: true },
  { accessorKey: 'description', header: tr('Description') },
  { accessorKey: 'created_at', header: tr('Created'), enableSorting: true },
  { id: 'actions', header: '' }

])

const formatDate = (value: string) => new Date(value).toLocaleString(locale.value === 'zh-CN' ? 'zh-CN' : 'en-US')

const detailsItems = computed((): DetailItem[] => {
  const product = detailsProduct.value
  if (!product) {
    return []
  }
  return [
    { label: tr('Name'), value: product.name },
    { label: tr('Code'), value: product.code, mono: true },
    { label: tr('Description'), value: product.description || '—', multiline: true },
    { label: tr('Created'), value: formatDate(product.created_at) },
    { label: tr('Updated'), value: formatDate(product.updated_at) }
  ]
})

const deleteConfirmDescription = computed(() => {
  const name = deleteTarget.value?.name ?? tr('this product')
  return tr('Are you sure you want to delete "{name}"? Products with policies or licenses cannot be deleted.', { name })
})

const openCreate = () => {
  editingProduct.value = null
  showForm.value = true
}

const openEdit = (product: Product) => {
  editingProduct.value = product
  showForm.value = true
}

const openDetails = (product: Product) => {
  detailsProduct.value = product
  showDetails.value = true
}

const openDelete = (product: Product) => {
  deleteTarget.value = product
  deleteConfirmError.value = ''
  showDeleteConfirm.value = true
}

const getActionItems = (product: Product): DropdownMenuItem[][] => {
  const items: DropdownMenuItem[] = [
    { label: tr('View details'), icon: 'i-lucide-info', onSelect: () => openDetails(product) }
  ]
  if (canWrite.value) {
    items.push({ label: tr('Edit'), icon: 'i-lucide-pencil', onSelect: () => openEdit(product) })
    return [
      items,
      [{ label: tr('Delete'), icon: 'i-lucide-trash-2', color: 'error', onSelect: () => openDelete(product) }]
    ]
  }
  return [items]
}

const confirmDelete = async () => {
  if (!deleteTarget.value) {
    return
  }
  actionId.value = deleteTarget.value.id
  deleting.value = true
  try {
    await deleteProduct(deleteTarget.value.id)
    showDeleteConfirm.value = false
    deleteTarget.value = null
    deleteConfirmError.value = ''
    toastSuccess(tr('Product deleted'))
    await refresh()
  } catch (err) {
    deleteConfirmError.value = getApiErrorMessage(err, tr('Failed to delete product. It may still have policies or licenses.'))
  } finally {
    actionId.value = null
    deleting.value = false
  }
}
</script>
