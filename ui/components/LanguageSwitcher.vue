<template>
  <UButton
    color="neutral"
    variant="ghost"
    size="sm"
    icon="i-lucide-languages"
    :aria-label="locale === 'en' ? tr('Switch to Chinese') : tr('Switch to English')"
    :title="locale === 'en' ? tr('Switch to Chinese') : tr('Switch to English')"
    :class="[
      compact ? 'px-2' : '',
      onDark ? 'text-navy-300 hover:bg-white/10 hover:text-white' : 'text-toned'
    ]"
    @click="toggleLocale"
  >
    <span v-if="compact">{{ locale === 'en' ? '中' : 'EN' }}</span>
    <span v-else>{{ locale === 'en' ? tr('简体中文') : tr('English') }}</span>
  </UButton>
</template>

<script setup lang="ts">
withDefaults(defineProps<{
  compact?: boolean
  onDark?: boolean
}>(), {
  compact: false,
  onDark: false
})

const { locale, tr, setLocale } = useAppLocale()

const toggleLocale = () => {
  setLocale(locale.value === 'en' ? 'zh-CN' : 'en')
}
</script>
