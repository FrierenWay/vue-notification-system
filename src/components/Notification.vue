<template>
  <div v-if="isVisible" :class="['ui', type, 'message']">
    <i class="close icon" @click="close"></i>
    <div class="header">
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
import { ref, defineProps, defineExpose } from 'vue';

// 1. Определение входных параметров (Props)
const props = defineProps({
  type: {
    type: String,
    required: true,
    validator: (value) => {
      return ['info', 'error', 'success'].includes(value);
    }
  }
});

// 2. Локальное состояние для управления видимостью
const isVisible = ref(true);

// 3. Функция закрытия уведомления
const close = () => {
  isVisible.value = false;
};

defineExpose({
  close
});
</script>
