<template>
  <Modal
    v-model="show"
    class="AcceptTextModal-container"
    :title="t('acceptTextModal.title')"
    height="auto"
  >

    <div class="pt-1">
      <div
        class="max-h-48 min-h-28 w-full overflow-y-auto whitespace-pre-wrap break-words border rounded-lg bg-gray-50 p-3 text-sm sm:max-h-56 dark:border-gray-600 dark:bg-gray-700/50 dark:text-gray-200 focus:outline-none focus:ring-2 focus:ring-emerald-500 dark:focus:ring-emerald-400"
      >
        {{ props.text }}
      </div>
    </div>

    <template #footer>
      <div class="flex flex-shrink-0 gap-4">
        <Button
          design-style="ghost"
          variant="default"
          class="flex-1"
          size="md"
          @click="emit('close')"
        >
          {{ t('acceptTextModal.close') }}
        </Button>
        <Button
          variant="primary"
          class="flex-1"
          size="md"
          @click="emit('copy')"
        >
          {{ t('common.copy') }}
        </Button>
      </div>
    </template>

  </Modal>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import Button from '@/components/Button/index.vue'
import Modal from '@/components/Modal/index.vue'

defineOptions({ name: 'AcceptTextModal' })

const props = withDefaults(
  defineProps<{
    text: string
  }>(),
  {
  },
)

const emit = defineEmits<{
  (e: 'close'): void
  (e: 'copy'): void
}>()

const { t } = useI18n()

const show = defineModel<boolean>()
</script>

<style lang="scss" scoped></style>
