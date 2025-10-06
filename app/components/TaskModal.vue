<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center"
    @click.self="close"
  >
    <!-- Backdrop -->
    <div class="absolute inset-0 bg-black bg-opacity-50 backdrop-blur-sm"></div>
    
    <!-- Modal -->
    <div class="relative bg-white dark:bg-gray-800 rounded-xl p-6 w-full max-w-lg mx-4 shadow-2xl animate-fade-in max-h-[90vh] overflow-y-auto">
      <!-- Header -->
      <div class="flex items-center justify-between mb-6">
        <div class="flex items-center space-x-3">
          <div class="p-2 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg">
            <Plus class="w-5 h-5 text-white" />
          </div>
          <h2 class="text-xl font-bold text-gray-900 dark:text-white">
            สร้าง Task ใหม่
          </h2>
        </div>
        <button
          @click="close"
          class="text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 transition-colors p-2 hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg"
        >
          <X class="w-5 h-5" />
        </button>
      </div>

      <!-- Form -->
      <form @submit.prevent="save" class="space-y-5">
        <!-- Task Title -->
        <div>
          <label class="form-label">
            หัวข้องาน <span class="text-red-500">*</span>
          </label>
          <input
            v-model="form.title"
            type="text"
            required
            class="form-input"
            placeholder="ระบุหัวข้องาน เช่น ออกแบบ UI หน้าแรก"
            maxlength="100"
          >
          <p class="text-xs text-gray-500 mt-1">{{ form.title.length }}/100 ตัวอักษร</p>
        </div>

        <!-- Task Description -->
        <div>
          <label class="form-label">รายละเอียด</label>
          <textarea
            v-model="form.description"
            rows="4"
            class="form-input"
            placeholder="รายละเอียดของงาน เช่น สร้าง wireframe และ mockup สำหรับหน้าแรก"
            maxlength="500"
          ></textarea>
          <p class="text-xs text-gray-500 mt-1">{{ form.description.length }}/500 ตัวอักษร</p>
        </div>

        <!-- Project and Assignee Row -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Project Selection -->
          <div>
            <label class="form-label">
              โปรเจค <span class="text-red-500">*</span>
            </label>
            <select v-model="form.projectId" required class="form-input">
              <option value="">เลือกโปรเจค</option>
              <option
                v-for="project in projects"
                :key="project.id"
                :value="project.id"
              >
                {{ project.name }}
              </option>
            </select>
          </div>

          <!-- Assignee Selection -->
          <div>
            <label class="form-label">ผู้รับผิดชอบ</label>
            <select v-model="form.assigneeId" class="form-input">
              <option value="">เลือกผู้รับผิดชอบ</option>
              <option
                v-for="member in members"
                :key="member.id"
                :value="member.id"
              >
                {{ member.name }}
              </option>
            </select>
          </div>
        </div>

        <!-- Priority -->
        <div>
          <label class="form-label">ความสำคัญ</label>
          <div class="grid grid-cols-3 gap-2">
            <button
              v-for="priority in priorityOptions"
              :key="priority.value"
              type="button"
              @click="form.priority = priority.value"
              class="priority-btn"
              :class="[
                form.priority === priority.value ? 'priority-btn-active' : 'priority-btn-inactive',
                priority.class
              ]"
            >
              <component :is="priority.icon" class="w-4 h-4" />
              <span class="text-xs">{{ priority.label }}</span>
            </button>
          </div>
        </div>

        <!-- Status and Due Date Row -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Status -->
          <div>
            <label class="form-label">สถานะเริ่มต้น</label>
            <select v-model="form.status" class="form-input">
              <option value="todo">รอดำเนินการ</option>
              <option value="in-progress">กำลังทำ</option>
              <option value="done">เสร็จสิ้น</option>
            </select>
          </div>

          <!-- Due Date -->
          <div>
            <label class="form-label">วันที่ครบกำหนด</label>
            <input
              v-model="form.dueDate"
              type="date"
              class="form-input"
              :min="today"
            >
          </div>
        </div>

        <!-- Tags -->
        <div>
          <label class="form-label">แท็ก</label>
          <div class="flex items-center space-x-2 mb-3">
            <input
              v-model="newTag"
              type="text"
              class="form-input flex-1"
              placeholder="เพิ่มแท็ก เช่น UI, Frontend, Urgent"
              @keydown.enter.prevent="addTag"
              @keydown.comma.prevent="addTag"
              maxlength="20"
            >
            <button
              type="button"
              @click="addTag"
              class="btn-secondary px-3 py-2"
              :disabled="!newTag.trim()"
            >
              <Plus class="w-4 h-4" />
            </button>
          </div>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="(tag, index) in form.tags"
              :key="index"
              class="tag"
            >
              {{ tag }}
              <button
                type="button"
                @click="removeTag(index)"
                class="ml-1 text-red-500 hover:text-red-700 transition-colors"
              >
                <X class="w-3 h-3" />
              </button>
            </span>
          </div>
          <p class="text-xs text-gray-500 mt-1">กด Enter หรือ Comma เพื่อเพิ่มแท็ก (สูงสุด 5 แท็ก)</p>
        </div>

        <!-- Action Buttons -->
        <div class="flex items-center space-x-3 pt-6 border-t border-gray-200 dark:border-gray-700">
          <button
            type="submit"
            class="btn-primary flex-1"
            :disabled="!form.title.trim() || !form.projectId || isSubmitting"
          >
            <Save class="w-4 h-4 mr-2" />
            <span v-if="isSubmitting">กำลังสร้าง...</span>
            <span v-else>สร้าง Task</span>
          </button>
          <button
            type="button"
            @click="close"
            class="btn-secondary px-6"
          >
            ยกเลิก
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { X, Save, Plus, AlertCircle, TrendingUp, Zap } from 'lucide-vue-next'

const emit = defineEmits(['close', 'save'])

// State
const isOpen = ref(true)
const newTag = ref('')
const isSubmitting = ref(false)

// Get today's date for minimum date validation
const today = computed(() => {
  return new Date().toISOString().split('T')[0]
})

// Sample data - In real app, these would come from props or stores
const projects = ref([
  { id: 1, name: 'โปรเจค A - Website Redesign' },
  { id: 2, name: 'โปรเจค B - Mobile App' },
  { id: 3, name: 'โปรเจค C - Dashboard Analytics' }
])

const members = ref([
  { id: 1, name: 'สมชาย ใจดี' },
  { id: 2, name: 'สุชาดา มีความสุข' },
  { id: 3, name: 'วิชัย สมใจ' },
  { id: 4, name: 'นิรันดร์ ยิ้มแย้ม' }
])

const priorityOptions = [
  {
    value: 'low',
    label: 'ต่ำ',
    icon: TrendingUp,
    class: 'priority-low'
  },
  {
    value: 'medium',
    label: 'กลาง',
    icon: AlertCircle,
    class: 'priority-medium'
  },
  {
    value: 'high',
    label: 'สูง',
    icon: Zap,
    class: 'priority-high'
  }
]

// Form data
const form = reactive({
  title: '',
  description: '',
  projectId: '',
  assigneeId: '',
  priority: 'medium',
  status: 'todo',
  dueDate: '',
  tags: []
})

// Methods
const addTag = () => {
  const tag = newTag.value.trim().replace(',', '')
  if (tag && !form.tags.includes(tag) && form.tags.length < 5) {
    form.tags.push(tag)
    newTag.value = ''
  }
}

const removeTag = (index) => {
  form.tags.splice(index, 1)
}

const close = () => {
  isOpen.value = false
  setTimeout(() => emit('close'), 150)
}

const save = async () => {
  if (!form.title.trim() || !form.projectId) return
  
  isSubmitting.value = true
  
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    const taskData = {
      ...form,
      id: Date.now(),
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    }
    
    emit('save', taskData)
    close()
    
  } catch (error) {
    console.error('Error creating task:', error)
    alert('เกิดข้อผิดพลาดในการสร้าง Task')
  } finally {
    isSubmitting.value = false
  }
}

// Handle ESC key
onMounted(() => {
  const handleEsc = (e) => {
    if (e.key === 'Escape') close()
  }
  document.addEventListener('keydown', handleEsc)
  onUnmounted(() => document.removeEventListener('keydown', handleEsc))
  
  // Auto-focus on title input
  nextTick(() => {
    const titleInput = document.querySelector('input[type="text"]')
    if (titleInput) titleInput.focus()
  })
})
</script>

<style scoped>
.form-label {
  display: block;
  font-size: 0.875rem;
  font-weight: 500;
  color: rgb(55 65 81);
  margin-bottom: 0.5rem;
}

.dark .form-label {
  color: rgb(209 213 219);
}

.form-input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid rgb(209 213 219);
  border-radius: 0.5rem;
  background-color: white;
  color: rgb(17 24 39);
  transition: all 0.2s ease-in-out;
}

.form-input:focus {
  outline: none;
  box-shadow: 0 0 0 2px rgb(59 130 246);
  border-color: transparent;
}

.dark .form-input {
  border-color: rgb(75 85 99);
  background-color: rgb(55 65 81);
  color: white;
}

.btn-primary {
  background: linear-gradient(to right, rgb(59 130 246), rgb(147 51 234));
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  font-weight: 500;
  transition: all 0.2s ease-in-out;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  cursor: pointer;
}

.btn-primary:hover:not(:disabled) {
  background: linear-gradient(to right, rgb(37 99 235), rgb(126 34 206));
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  background-color: rgb(229 231 235);
  color: rgb(31 41 55);
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  font-weight: 500;
  transition: all 0.2s ease-in-out;
  display: flex;
  align-items: center;
  border: none;
  cursor: pointer;
}

.btn-secondary:hover:not(:disabled) {
  background-color: rgb(209 213 219);
}

.btn-secondary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.dark .btn-secondary {
  background-color: rgb(55 65 81);
  color: rgb(229 231 235);
}

.dark .btn-secondary:hover:not(:disabled) {
  background-color: rgb(75 85 99);
}

.priority-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 0.75rem 0.5rem;
  border-radius: 0.5rem;
  font-weight: 500;
  font-size: 0.75rem;
  transition: all 0.2s ease-in-out;
  border: 1px solid;
  gap: 0.25rem;
  cursor: pointer;
  background: white;
}

.dark .priority-btn {
  background: rgb(31 41 55);
}

.priority-btn-active {
  box-shadow: 0 0 0 2px;
}

.priority-btn-inactive {
  border-color: rgb(209 213 219);
  color: rgb(55 65 81);
}

.priority-btn-inactive:hover {
  background-color: rgb(249 250 251);
}

.dark .priority-btn-inactive {
  border-color: rgb(75 85 99);
  color: rgb(209 213 219);
}

.dark .priority-btn-inactive:hover {
  background-color: rgb(55 65 81);
}

.priority-low.priority-btn-active {
  background-color: rgb(220 252 231);
  color: rgb(22 101 52);
  border-color: rgb(187 247 208);
  box-shadow: 0 0 0 2px rgb(34 197 94);
}

.priority-medium.priority-btn-active {
  background-color: rgb(254 249 195);
  color: rgb(146 64 14);
  border-color: rgb(254 240 138);
  box-shadow: 0 0 0 2px rgb(245 158 11);
}

.priority-high.priority-btn-active {
  background-color: rgb(254 226 226);
  color: rgb(153 27 27);
  border-color: rgb(252 165 165);
  box-shadow: 0 0 0 2px rgb(239 68 68);
}

.tag {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.5rem;
  font-size: 0.75rem;
  font-weight: 500;
  background-color: rgb(219 234 254);
  color: rgb(30 64 175);
  border-radius: 9999px;
}

.dark .tag {
  background-color: rgb(30 58 138);
  color: rgb(191 219 254);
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