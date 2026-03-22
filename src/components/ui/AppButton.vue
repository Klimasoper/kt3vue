<template>
  <button
    :class="[
      'inline-flex items-center justify-center gap-2 font-semibold transition-all duration-150 cursor-pointer select-none',
      sizeClasses,
      variantClasses,
    ]"
    v-bind="$attrs"
    @click="$emit('click', $event)"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  variant?: 'primary' | 'danger' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
}>(), {
  variant: 'primary',
  size: 'md',
})

defineEmits<{ click: [e: MouseEvent] }>()

const sizeClasses = computed(() => ({
  sm: 'px-3 py-1.5 text-xs rounded-lg',
  md: 'px-5 py-2 text-sm rounded-xl',
  lg: 'px-6 py-2.5 text-sm rounded-xl',
}[props.size]))

const variantClasses = computed(() => ({
  primary: 'bg-[#5B6CF9] hover:bg-[#4a5ce8] text-white shadow-sm',
  danger:  'bg-[#E05A5A] hover:bg-[#cc4a4a] text-white shadow-sm',
  ghost:   'bg-white hover:bg-[#f0f4ff] text-[#5B6CF9] border border-[#D6DEFF] shadow-sm',
}[props.variant]))
</script>
