<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center"
    @click.self="close"
  >
    <!-- Backdrop -->
    <div class="absolute inset-0 bg-black bg-opacity-50 backdrop-blur-sm"></div>
    
    <!-- Modal -->
    <div class="relative bg-white dark:bg-gray-800 rounded-xl p-6 w-full max-w-2xl mx-4 shadow-2xl animate-fade-in max-h-[90vh] overflow-y-auto">
      <!-- Header -->
      <div class="flex items-center justify-between mb-6">
        <h2 class="text-xl font-bold text-gray-900 dark:text-white">
          {{ isEdit ? 'แก้ไขข้อมูลสมาชิก' : 'เพิ่มสมาชิกใหม่' }}
        </h2>
        <button
          @click="close"
          class="text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 transition-colors"
        >
          <X class="w-6 h-6" />
        </button>
      </div>

      <!-- Form -->
      <form @submit.prevent="save" class="space-y-6">
        <!-- Basic Information -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Name -->
          <div>
            <label class="form-label">
              ชื่อ-นามสกุล <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.name"
              type="text"
              required
              class="form-input"
              placeholder="ระบุชื่อ-นามสกุล"
            >
          </div>

          <!-- Email -->
          <div>
            <label class="form-label">
              อีเมล <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.email"
              type="email"
              required
              class="form-input"
              placeholder="example@company.com"
            >
          </div>
        </div>

        <!-- Contact Information -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Phone -->
          <div>
            <label class="form-label">เบอร์โทรศัพท์</label>
            <input
              v-model="form.phone"
              type="tel"
              class="form-input"
              placeholder="081-234-5678"
            >
          </div>

          <!-- Telegram ID -->
          <div>
            <label class="form-label">Telegram ID</label>
            <div class="relative">
              <span class="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-500">@</span>
              <input
                v-model="form.telegramId"
                type="text"
                class="form-input pl-8"
                placeholder="username"
              >
            </div>
          </div>
        </div>

        <!-- Role and Department -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Role -->
          <div>
            <label class="form-label">
              บทบาท <span class="text-red-500">*</span>
            </label>
            <select v-model="form.role" required class="form-input">
              <option value="">เลือกบทบาท</option>
              <option value="admin">ผู้ดูแลระบบ</option>
              <option value="manager">ผู้จัดการ</option>
              <option value="developer">นักพัฒนา</option>
              <option value="designer">นักออกแบบ</option>
              <option value="tester">นักทดสอบ</option>
            </select>
          </div>

          <!-- Department -->
          <div>
            <label class="form-label">แผนก</label>
            <input
              v-model="form.department"
              type="text"
              class="form-input"
              placeholder="เช่น IT, Design, Marketing"
            >
          </div>
        </div>

        <!-- Skills -->
        <div>
          <label class="form-label">ทักษะ</label>
          <div class="flex items-center space-x-2 mb-3">
            <input
              v-model="newSkill"
              type="text"
              class="form-input flex-1"
              placeholder="เพิ่มทักษะ เช่น Vue.js, Figma"
              @keydown.enter.prevent="addSkill"
            >
            <button
              type="button"
              @click="addSkill"
              class="btn-secondary px-3 py-2"
            >
              <Plus class="w-4 h-4" />
            </button>
          </div>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="(skill, index) in form.skills"
              :key="index"
              class="skill-tag"
            >
              {{ skill }}
              <button
                type="button"
                @click="removeSkill(index)"
                class="ml-1 text-red-500 hover:text-red-700"
              >
                <X class="w-3 h-3" />
              </button>
            </span>
          </div>
        </div>

        <!-- Profile Image -->
        <div>
          <label class="form-label">รูปโปรไฟล์</label>
          <div class="flex items-center space-x-4">
            <!-- Preview -->
            <div class="flex-shrink-0">
              <div
                v-if="form.avatar"
                class="w-16 h-16 rounded-full bg-cover bg-center border-2 border-gray-200 dark:border-gray-600"
                :style="{ backgroundImage: `url(${form.avatar})` }"
              ></div>
              <div
                v-else
                class="w-16 h-16 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white font-bold text-xl border-2 border-gray-200 dark:border-gray-600"
              >
                {{ getInitials(form.name) }}
              </div>
            </div>
            
            <!-- Upload Button -->
            <div class="flex-1">
              <input
                v-model="form.avatar"
                type="url"
                class="form-input"
                placeholder="URL ของรูปภาพ"
              >
              <p class="text-xs text-gray-500 mt-1">
                วาง URL ของรูปภาพหรืออัพโหลดไฟล์
              </p>
            </div>
          </div>
        </div>

        <!-- Notification Settings -->
        <div>
          <label class="form-label">การแจ้งเตือน</label>
          <div class="space-y-3">
            <label class="flex items-center">
              <input
                v-model="form.notifications.email"
                type="checkbox"
                class="rounded border-gray-300 text-blue-600 focus:ring-blue-500"
              >
              <span class="ml-2 text-sm text-gray-700 dark:text-gray-300">แจ้งเตือนทางอีเมล</span>
            </label>
            <label class="flex items-center">
              <input
                v-model="form.notifications.telegram"
                type="checkbox"
                class="rounded border-gray-300 text-blue-600 focus:ring-blue-500"
              >
              <span class="ml-2 text-sm text-gray-700 dark:text-gray-300">แจ้งเตือนทาง Telegram</span>
            </label>
            <label class="flex items-center">
              <input
                v-model="form.notifications.taskAssigned"
                type="checkbox"
                class="rounded border-gray-300 text-blue-600 focus:ring-blue-500"
              >
              <span class="ml-2 text-sm text-gray-700 dark:text-gray-300">แจ้งเตือนเมื่อได้รับมอบหมายงาน</span>
            </label>
            <label class="flex items-center">
              <input
                v-model="form.notifications.taskCompleted"
                type="checkbox"
                class="rounded border-gray-300 text-blue-600 focus:ring-blue-500"
              >
              <span class="ml-2 text-sm text-gray-700 dark:text-gray-300">แจ้งเตือนเมื่องานเสร็จสิ้น</span>
            </label>
          </div>
        </div>

        <!-- Action Buttons -->
        <div class="flex items-center space-x-3 pt-4">
          <button
            type="submit"
            class="btn-primary flex-1"
            :disabled="!form.name.trim() || !form.email.trim() || !form.role"
          >
            <Save class="w-4 h-4 mr-2" />
            {{ isEdit ? 'บันทึกการแก้ไข' : 'เพิ่มสมาชิก' }}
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
import { X, Save, Plus } from 'lucide-vue-next'

const props = defineProps({
  member: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close', 'save'])

// State
const isOpen = ref(true)
const isEdit = computed(() => !!props.member)
const newSkill = ref('')

// Form data
const form = reactive({
  name: '',
  email: '',
  phone: '',
  telegramId: '',
  role: '',
  department: '',
  avatar: '',
  skills: [],
  notifications: {
    email: true,
    telegram: false,
    taskAssigned: true,
    taskCompleted: false
  }
})

// Initialize form if editing
onMounted(() => {
  if (props.member) {
    Object.assign(form, {
      name: props.member.name,
      email: props.member.email,
      phone: props.member.phone || '',
      telegramId: props.member.telegramId || '',
      role: props.member.role,
      department: props.member.department || '',
      avatar: props.member.avatar || '',
      skills: props.member.skills ? [...props.member.skills] : [],
      notifications: props.member.notifications || {
        email: true,
        telegram: false,
        taskAssigned: true,
        taskCompleted: false
      }
    })
  }
})

// Methods
const getInitials = (name) => {
  if (!name.trim()) return '?'
  return name.split(' ').map(n => n[0]).join('').toUpperCase()
}

const addSkill = () => {
  if (newSkill.value.trim() && !form.skills.includes(newSkill.value.trim())) {
    form.skills.push(newSkill.value.trim())
    newSkill.value = ''
  }
}

const removeSkill = (index) => {
  form.skills.splice(index, 1)
}

const close = () => {
  isOpen.value = false
  setTimeout(() => emit('close'), 150)
}

const save = () => {
  if (!form.name.trim() || !form.email.trim() || !form.role) return
  
  // Clean telegram ID
  if (form.telegramId && !form.telegramId.startsWith('@')) {
    form.telegramId = '@' + form.telegramId
  }
  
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
.form-label {
  @apply block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2;
}

.form-input {
  @apply w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors;
}

.btn-primary {
  @apply bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-4 py-2 rounded-lg font-medium transition-all duration-200 flex items-center justify-center disabled:opacity-50 disabled:cursor-not-allowed;
}

.btn-secondary {
  @apply bg-gray-200 dark:bg-gray-700 text-gray-800 dark:text-gray-200 px-4 py-2 rounded-lg font-medium hover:bg-gray-300 dark:hover:bg-gray-600 transition-colors flex items-center;
}

.skill-tag {
  @apply inline-flex items-center px-2 py-1 text-xs font-medium bg-blue-100 text-blue-800 rounded-full dark:bg-blue-900 dark:text-blue-200;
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