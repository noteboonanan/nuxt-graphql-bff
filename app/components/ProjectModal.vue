<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center"
    @click.self="close"
  >
    <!-- Backdrop -->
    <div class="absolute inset-0 bg-black bg-opacity-50 backdrop-blur-sm"></div>
    
    <!-- Modal -->
    <div class="relative bg-white dark:bg-gray-800 rounded-xl p-6 w-full max-w-md mx-4 shadow-2xl animate-fade-in">
      <!-- Header -->
      <div class="flex items-center justify-between mb-6">
        <h2 class="text-xl font-bold text-gray-900 dark:text-white">
          {{ isEdit ? 'แก้ไขโปรเจค' : 'เพิ่มโปรเจคใหม่' }}
        </h2>
        <button
          @click="close"
          class="text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 transition-colors"
        >
          <X class="w-6 h-6" />
        </button>
      </div>

      <!-- Form -->
      <form @submit.prevent="save" class="space-y-4">
        <!-- Project Name -->
        <div>
          <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
            ชื่อโปรเจค <span class="text-red-500">*</span>
          </label>
          <input
            v-model="form.name"
            type="text"
            required
            class="form-input"
            placeholder="ระบุชื่อโปรเจค"
          >
        </div>

        <!-- Project Description -->
        <div>
          <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
            คำอธิบาย
          </label>
          <textarea
            v-model="form.description"
            rows="3"
            class="form-input"
            placeholder="คำอธิบายเกี่ยวกับโปรเจค"
          ></textarea>
        </div>

        <!-- Project Color -->
        <div>
          <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
            สีประจำโปรเจค
          </label>
          <div class="flex items-center space-x-3">
            <div
              v-for="color in colorOptions"
              :key="color"
              @click="form.color = color"
              class="w-8 h-8 rounded-full cursor-pointer border-2 transition-all duration-200"
              :style="{ backgroundColor: color }"
              :class="form.color === color ? 'border-gray-900 dark:border-white scale-110' : 'border-gray-300 dark:border-gray-600'"
            ></div>
            <!-- Custom Color Picker -->
            <div class="relative">
              <input
                v-model="form.color"
                type="color"
                class="w-8 h-8 rounded-full border-2 border-gray-300 dark:border-gray-600 cursor-pointer"
              >
            </div>
          </div>
        </div>

        <!-- Due Date -->
        <div>
          <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
            วันที่ครบกำหนด
          </label>
          <input
            v-model="form.dueDate"
            type="date"
            class="form-input"
          >
        </div>

        <!-- Priority -->
        <div>
          <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">
            ความสำคัญ
          </label>
          <select v-model="form.priority" class="form-input">
            <option value="low">ต่ำ</option>
            <option value="medium">กลาง</option>
            <option value="high">สูง</option>
          </select>
        </div>

        <!-- Action Buttons -->
        <div class="flex items-center space-x-3 pt-4">
          <button
            type="submit"
            class="btn-primary flex-1"
            :disabled="!form.name.trim()"
          >
            <Save class="w-4 h-4 mr-2" />
            {{ isEdit ? 'บันทึกการแก้ไข' : 'สร้างโปรเจค' }}
          </button>
          <button
            type="button"
            @click="close"
            class="btn-secondary"
          >
            ยกเลิก
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { X, Save } from 'lucide-vue-next'

const props = defineProps({
  project: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close', 'save'])

// State
const isOpen = ref(true)
const isEdit = computed(() => !!props.project)

// Form data
const form = reactive({
  name: '',
  description: '',
  color: '#3B82F6',
  dueDate: '',
  priority: 'medium'
})

// Color options
const colorOptions = [
  '#3B82F6', // Blue
  '#10B981', // Green
  '#F59E0B', // Yellow
  '#EF4444', // Red
  '#8B5CF6', // Purple
  '#06B6D4', // Cyan
  '#84CC16', // Lime
  '#F97316', // Orange
  '#EC4899', // Pink
  '#6B7280'  // Gray
]

// Initialize form if editing
onMounted(() => {
  if (props.project) {
    Object.assign(form, {
      name: props.project.name,
      description: props.project.description || '',
      color: props.project.color || '#3B82F6',
      dueDate: props.project.dueDate || '',
      priority: props.project.priority || 'medium'
    })
  }
})

// Methods
const close = () => {
  isOpen.value = false
  setTimeout(() => emit('close'), 150)
}

const save = () => {
  if (!form.name.trim()) return
  
  emit('save', { ...form })
  close()
}

// Handle ESC key
onMounted(() => {
  const handleEsc = (e) => {
    if (e.key === 'Escape') close()
  }
  document.addEventListener('keydown', handleEsc)
  onUnmounted(() => document.removeEventListener('keydown', handleEsc))
})
</script>

<style scoped>
.form-input {
  @apply w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors;
}

.btn-primary {
  @apply bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-4 py-2 rounded-lg font-medium transition-all duration-200 flex items-center justify-center disabled:opacity-50 disabled:cursor-not-allowed;
}

.btn-secondary {
  @apply bg-gray-200 dark:bg-gray-700 text-gray-800 dark:text-gray-200 px-4 py-2 rounded-lg font-medium hover:bg-gray-300 dark:hover:bg-gray-600 transition-colors;
}

.animate-fade-in {
  animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
</style>