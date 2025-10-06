<template>
  <button
    @click="openTaskModal"
    class="btn-create-task"
    :class="[size === 'sm' ? 'btn-sm' : 'btn-md', variant === 'outline' ? 'btn-outline' : 'btn-solid']"
  >
    <Plus class="w-4 h-4" />
    <span v-if="!hideText">{{ text }}</span>
  </button>
</template>

<script setup>
import { Plus } from 'lucide-vue-next'

const props = defineProps({
  text: {
    type: String,
    default: 'สร้าง Task ใหม่'
  },
  size: {
    type: String,
    default: 'md',
    validator: (value) => ['sm', 'md'].includes(value)
  },
  variant: {
    type: String,
    default: 'solid',
    validator: (value) => ['solid', 'outline'].includes(value)
  },
  hideText: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['create-task'])

const openTaskModal = () => {
  emit('create-task')
}
</script>

<style scoped>
.btn-create-task {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 500;
  border-radius: 0.5rem;
  transition: all 0.2s;
  outline: none;
  cursor: pointer;
  border: none;
}

.btn-create-task:focus {
  outline: 2px solid rgb(59, 130, 246);
  outline-offset: 2px;
}

.btn-md {
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
}

.btn-sm {
  padding: 0.375rem 0.75rem;
  font-size: 0.75rem;
}

.btn-solid {
  background: linear-gradient(to right, rgb(59, 130, 246), rgb(147, 51, 234));
  color: white;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.btn-solid:hover {
  background: linear-gradient(to right, rgb(37, 99, 235), rgb(126, 34, 206));
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
  transform: scale(1.05);
}

.btn-outline {
  border: 2px solid rgb(59, 130, 246);
  color: rgb(59, 130, 246);
  background: transparent;
}

.btn-outline:hover {
  background: rgb(59, 130, 246);
  color: white;
}
</style>