<template>
  <Teleport to="body">
    <Mask v-show="show" class="Modal-container" :style="{ zIndex }">
      <div
        v-if="maskClosable" class="absolute inset-0 z-[-1]"
        @click="onClose"
      />

      <Transition
        appear
        enter-active-class="transition duration-300"
        enter-from-class="opacity-0 scale-50"
        enter-to-class="opacity-100 scale-100"
        leave-active-class="transition duration-300"
        leave-from-class="opacity-100 scale-100"
        leave-to-class="opacity-0 scale-50"
      >
        <div
          v-show="show"
          class="box-border max-h-[calc(100dvh-1.5rem)] max-w-full flex flex-col overflow-hidden overscroll-contain rounded-xl bg-white shadow-black/10 shadow-xl sm:max-h-[90dvh] dark:text-slate-200"
          :class="[variantStyles[variant].bg]"
          :style="modalStyle"
        >
          <div class="min-h-0 flex flex-1 flex-col gap-3 p-4 sm:gap-5 sm:p-6">
            <!-- 头部 -->
            <slot name="header">
              <div
                class="flex shrink-0 items-start justify-between rounded-t"
                :style="headerStyle"
              >
                <div class="min-w-0 flex flex-1 items-center gap-2 sm:gap-3">
                  <div
                    class="shrink-0 rounded-lg p-1 sm:p-1.5"
                    :class="[variantStyles[variant].iconBg]"
                  >
                    <component
                      :is="variantStyles[variant].icon"
                      class="h-3.5 w-3.5 sm:h-4 sm:w-4"
                      :class="[variantStyles[variant].accent]"
                    />
                  </div>
                  <h2 class="min-w-0 truncate text-base font-medium sm:text-lg">
                    {{ title ?? t('common.title') }}
                  </h2>
                </div>
              </div>
            </slot>

            <!-- 内容区域 -->
            <div
              class="min-h-0 flex-1 overflow-y-auto overscroll-contain"
              :style="bodyStyle"
            >
              <slot>
                <p>{{ content ?? t('common.content') }}</p>
              </slot>
            </div>

            <!-- 底部 -->
            <div class="shrink-0">
              <slot name="footer">
                <div
                  class="mt-auto flex flex-wrap items-center justify-end gap-2 sm:gap-4"
                  :style="footerStyle"
                >
                  <Button
                    @click="onClose"
                  >
                    {{ cancelText ?? t('common.cancel') }}
                  </Button>

                  <Button
                    variant="primary"
                    @click="onConfirm"
                  >
                    {{ okText ?? t('common.confirm') }}
                  </Button>
                </div>
              </slot>
            </div>
          </div>
        </div>
      </Transition>
    </Mask>
  </Teleport>
</template>

<script setup lang="ts">
import type { CompProps } from './types'
import { useI18n } from 'vue-i18n'
import { handleCssUnit } from '@jl-org/tool'
import Button from '@/components/Button/index.vue'
import Mask from '@/components/Mask.vue'
import { variantStyles } from './constants'
import { defaultProps } from './types'

defineOptions({ name: 'Modal' })

const { t } = useI18n()

const props = withDefaults(
  defineProps<CompProps>(),
  {
    ...defaultProps,
  },
)
const emit = defineEmits<{
  (e: 'close'): void
  (e: 'confirm'): void
}>()

const show = defineModel<boolean>({ default: false })

const modalStyle = computed(() => ({
  width: handleCssUnit(props.width),
  height: handleCssUnit(props.height),
}))

/** =========================== 事件 ================================ */

function onClose() {
  emit('close')
  show.value = false
}

function onConfirm() {
  emit('confirm')
  show.value = false
}

function onEscape(e: KeyboardEvent) {
  if (e.code === 'Escape' && show.value)
    onClose()
}

onMounted(() => {
  window.addEventListener('keydown', onEscape)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onEscape)
})

defineExpose({
  close: onClose,
  confirm: onConfirm,
  duration: 300,
})
</script>
