<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center"
    @click.self="close"
  >
    <!-- Backdrop -->
    <div class="absolute inset-0 bg-black bg-opacity-50 backdrop-blur-sm"></div>
    
    <!-- Modal -->
    <div class="relative bg-white dark:bg-gray-800 rounded-xl p-6 w-full max-w-3xl mx-4 shadow-2xl animate-fade-in max-h-[90vh] overflow-y-auto">
      <!-- Header -->
      <div class="flex items-center justify-between mb-6">
        <div class="flex items-center space-x-3">
          <div
            class="w-3 h-3 rounded-full"
            :style="{ backgroundColor: projectColor }"
          ></div>
          <h2 class="text-xl font-bold text-gray-900 dark:text-white">
            รายละเอียดงาน
          </h2>
        </div>
        <div class="flex items-center space-x-2">
          <!-- Edit Button -->
          <button
            @click="editMode = !editMode"
            class="action-btn text-blue-600"
            :title="editMode ? 'ยกเลิกการแก้ไข' : 'แก้ไข'"
          >
            <Edit2 v-if="!editMode" class="w-5 h-5" />
            <X v-else class="w-5 h-5" />
          </button>
          
          <!-- Delete Button -->
          <button
            @click="deleteTask"
            class="action-btn text-red-600"
            title="ลบงาน"
          >
            <Trash2 class="w-5 h-5" />
          </button>
          
          <!-- Close Button -->
          <button
            @click="close"
            class="action-btn text-gray-600"
          >
            <XIcon class="w-5 h-5" />
          </button>
        </div>
      </div>

      <!-- Content -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <!-- Main Content -->
        <div class="lg:col-span-2 space-y-6">
          <!-- Title -->
          <div>
            <label class="form-label">หัวข้องาน</label>
            <input
              v-if="editMode"
              v-model="editForm.title"
              type="text"
              class="form-input text-lg font-semibold"
            >
            <h3 v-else class="text-2xl font-bold text-gray-900 dark:text-white">
              {{ task.title }}
            </h3>
          </div>

          <!-- Description -->
          <div>
            <label class="form-label">รายละเอียด</label>
            <textarea
              v-if="editMode"
              v-model="editForm.description"
              rows="4"
              class="form-input"
            ></textarea>
            <div v-else class="prose dark:prose-invert max-w-none">
              <p class="text-gray-700 dark:text-gray-300 whitespace-pre-wrap">
                {{ task.description || 'ไม่มีรายละเอียด' }}
              </p>
            </div>
          </div>

          <!-- Status Change -->
          <div v-if="!editMode">
            <label class="form-label">เปลี่ยนสถานะ</label>
            <div class="flex gap-2">
              <button
                @click="updateStatus('todo')"
                class="status-btn"
                :class="task.status === 'todo' ? 'status-btn-active bg-yellow-500' : 'status-btn-inactive'"
              >
                <Clock class="w-4 h-4" />
                รอดำเนินการ
              </button>
              <button
                @click="updateStatus('in-progress')"
                class="status-btn"
                :class="task.status === 'in-progress' ? 'status-btn-active bg-blue-500' : 'status-btn-inactive'"
              >
                <Play class="w-4 h-4" />
                กำลังทำ
              </button>
              <button
                @click="updateStatus('done')"
                class="status-btn"
                :class="task.status === 'done' ? 'status-btn-active bg-green-500' : 'status-btn-inactive'"
              >
                <CheckCircle class="w-4 h-4" />
                เสร็จสิ้น
              </button>
            </div>
          </div>

          <!-- Comments Section -->
          <div>
            <h4 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">ความคิดเห็น</h4>
            
            <!-- Add Comment -->
            <div class="mb-4">
              <div class="flex space-x-3">
                <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white text-sm font-medium">
                  U
                </div>
                <div class="flex-1">
                  <textarea
                    v-model="newComment"
                    rows="3"
                    class="form-input"
                    placeholder="เพิ่มความคิดเห็น..."
                  ></textarea>
                  <div class="flex justify-end mt-2">
                    <button
                      @click="addComment"
                      :disabled="!newComment.trim()"
                      class="btn-primary px-4 py-2"
                    >
                      <MessageCircle class="w-4 h-4 mr-2" />
                      ส่งความคิดเห็น
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Comments List -->
            <div class="space-y-4">
              <div
                v-for="comment in comments"
                :key="comment.id"
                class="flex space-x-3"
              >
                <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white text-sm font-medium">
                  {{ getInitials(comment.author) }}
                </div>
                <div class="flex-1">
                  <div class="bg-gray-50 dark:bg-gray-700 rounded-lg p-3">
                    <div class="flex items-center justify-between mb-2">
                      <span class="font-medium text-gray-900 dark:text-white">{{ comment.author }}</span>
                      <span class="text-xs text-gray-500">{{ formatDate(comment.createdAt) }}</span>
                    </div>
                    <p class="text-gray-700 dark:text-gray-300">{{ comment.content }}</p>
                  </div>
                </div>
              </div>
              
              <div v-if="comments.length === 0" class="text-center py-8">
                <MessageCircle class="w-12 h-12 text-gray-300 dark:text-gray-600 mx-auto mb-2" />
                <p class="text-gray-500 dark:text-gray-400">ยังไม่มีความคิดเห็น</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Sidebar -->
        <div class="space-y-6">
          <!-- Project Info -->
          <div class="info-card">
            <h4 class="info-title">โปรเจค</h4>
            <div class="flex items-center space-x-2">
              <div
                class="w-3 h-3 rounded-full"
                :style="{ backgroundColor: projectColor }"
              ></div>
              <span class="font-medium">{{ projectName }}</span>
            </div>
          </div>

          <!-- Assignee -->
          <div class="info-card">
            <h4 class="info-title">ผู้รับผิดชอบ</h4>
            <div v-if="editMode">
              <select v-model="editForm.assigneeId" class="form-input">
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
            <div v-else class="flex items-center space-x-2">
              <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white text-sm font-medium">
                {{ assigneeInitials }}
              </div>
              <span class="font-medium">{{ assigneeName }}</span>
            </div>
          </div>

          <!-- Priority -->
          <div class="info-card">
            <h4 class="info-title">ความสำคัญ</h4>
            <div v-if="editMode">
              <select v-model="editForm.priority" class="form-input">
                <option value="low">ต่ำ</option>
                <option value="medium">กลาง</option>
                <option value="high">สูง</option>
              </select>
            </div>
            <span
              v-else
              class="priority-badge"
              :class="priorityClass"
            >
              {{ priorityText }}
            </span>
          </div>

          <!-- Due Date -->
          <div class="info-card">
            <h4 class="info-title">วันที่ครบกำหนด</h4>
            <div v-if="editMode">
              <input
                v-model="editForm.dueDate"
                type="date"
                class="form-input"
              >
            </div>
            <div v-else class="flex items-center space-x-2">
              <Calendar class="w-4 h-4 text-gray-400" />
              <span
                class="font-medium"
                :class="dueDateClass"
              >
                {{ formattedDueDate }}
              </span>
            </div>
          </div>

          <!-- Status -->
          <div class="info-card">
            <h4 class="info-title">สถานะ</h4>
            <span
              class="status-badge"
              :class="statusClass"
            >
              {{ statusText }}
            </span>
          </div>

          <!-- Created Date -->
          <div class="info-card">
            <h4 class="info-title">สร้างเมื่อ</h4>
            <span class="text-sm text-gray-600 dark:text-gray-400">
              {{ formatDate(task.createdAt) }}
            </span>
          </div>

          <!-- Tags -->
          <div v-if="task.tags?.length" class="info-card">
            <h4 class="info-title">แท็ก</h4>
            <div class="flex flex-wrap gap-2">
              <span
                v-for="tag in task.tags"
                :key="tag"
                class="tag"
              >
                {{ tag }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Action Buttons -->
      <div v-if="editMode" class="flex justify-end space-x-3 mt-8 pt-6 border-t border-gray-200 dark:border-gray-700">
        <button
          @click="editMode = false"
          class="btn-secondary"
        >
          ยกเลิก
        </button>
        <button
          @click="saveChanges"
          class="btn-primary"
        >
          <Save class="w-4 h-4 mr-2" />
          บันทึกการแก้ไข
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { 
  Edit2, 
  Trash2, 
  X as XIcon, 
  Clock, 
  Play, 
  CheckCircle, 
  Calendar, 
  MessageCircle,
  Save
} from 'lucide-vue-next'

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['close', 'update', 'delete'])

// State
const isOpen = ref(true)
const editMode = ref(false)
const newComment = ref('')

// Sample data
const members = {
  1: { name: 'สมชาย ใจดี' },
  2: { name: 'สุชาดา มีความสุข' }
}

const projects = {
  1: { name: 'โปรเจค A', color: '#3B82F6' },
  2: { name: 'โปรเจค B', color: '#10B981' }
}

const comments = ref([
  {
    id: 1,
    author: 'สมชาย ใจดี',
    content: 'งานนี้ต้องให้ความสำคัญกับ UX Design เป็นหลัก',
    createdAt: '2025-10-05T10:30:00'
  },
  {
    id: 2,
    author: 'สุชาดา มีความสุข',
    content: 'ได้ครับ จะเริ่มทำ wireframe ก่อน',
    createdAt: '2025-10-05T14:20:00'
  }
])

// Edit form
const editForm = reactive({
  title: props.task.title,
  description: props.task.description,
  assigneeId: props.task.assigneeId,
  priority: props.task.priority,
  dueDate: props.task.dueDate
})

// Computed properties
const projectColor = computed(() => projects[props.task.projectId]?.color || '#6B7280')
const projectName = computed(() => projects[props.task.projectId]?.name || 'ไม่ระบุโปรเจค')
const assigneeName = computed(() => members[props.task.assigneeId]?.name || 'ไม่ระบุผู้รับผิดชอบ')
const assigneeInitials = computed(() => {
  const name = assigneeName.value
  if (name === 'ไม่ระบุผู้รับผิดชอบ') return '?'
  return name.split(' ').map(n => n[0]).join('').toUpperCase()
})

const priorityText = computed(() => {
  switch (props.task.priority) {
    case 'high': return 'สูง'
    case 'medium': return 'กลาง'
    case 'low': return 'ต่ำ'
    default: return 'ปกติ'
  }
})

const priorityClass = computed(() => {
  switch (props.task.priority) {
    case 'high': return 'priority-high'
    case 'medium': return 'priority-medium'
    case 'low': return 'priority-low'
    default: return 'priority-medium'
  }
})

const statusText = computed(() => {
  switch (props.task.status) {
    case 'todo': return 'รอดำเนินการ'
    case 'in-progress': return 'กำลังทำ'
    case 'done': return 'เสร็จสิ้น'
    default: return 'ไม่ระบุ'
  }
})

const statusClass = computed(() => {
  switch (props.task.status) {
    case 'todo': return 'status-todo'
    case 'in-progress': return 'status-progress'
    case 'done': return 'status-done'
    default: return 'status-todo'
  }
})

const formattedDueDate = computed(() => {
  const date = new Date(props.task.dueDate)
  return date.toLocaleDateString('th-TH', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
})

const dueDateClass = computed(() => {
  const today = new Date()
  const dueDate = new Date(props.task.dueDate)
  const diffDays = Math.ceil((dueDate - today) / (1000 * 60 * 60 * 24))
  
  if (diffDays < 0) return 'text-red-600 dark:text-red-400'
  if (diffDays <= 3) return 'text-orange-600 dark:text-orange-400'
  return 'text-gray-900 dark:text-white'
})

// Methods
const getInitials = (name) => {
  return name.split(' ').map(n => n[0]).join('').toUpperCase()
}

const formatDate = (dateString) => {
  const date = new Date(dateString)
  return date.toLocaleDateString('th-TH', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const updateStatus = (newStatus) => {
  emit('update', { ...props.task, status: newStatus })
}

const addComment = () => {
  if (!newComment.value.trim()) return
  
  const comment = {
    id: Date.now(),
    author: 'ผู้ใช้ปัจจุบัน',
    content: newComment.value,
    createdAt: new Date().toISOString()
  }
  
  comments.value.push(comment)
  newComment.value = ''
}

const saveChanges = () => {
  emit('update', { ...props.task, ...editForm })
  editMode.value = false
}

const deleteTask = () => {
  if (confirm('คุณต้องการลบงานนี้หรือไม่?')) {
    emit('delete', props.task.id)
  }
}

const close = () => {
  isOpen.value = false
  setTimeout(() => emit('close'), 150)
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

.action-btn {
  @apply p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors;
}

.info-card {
  @apply bg-gray-50 dark:bg-gray-700 rounded-lg p-4;
}

.info-title {
  @apply text-sm font-medium text-gray-500 dark:text-gray-400 mb-2;
}

.status-btn {
  @apply flex items-center space-x-2 px-3 py-2 rounded-lg font-medium text-sm transition-all duration-200;
}

.status-btn-active {
  @apply text-white shadow-md;
}

.status-btn-inactive {
  @apply bg-gray-200 dark:bg-gray-700 text-gray-700 dark:text-gray-300 hover:bg-gray-300 dark:hover:bg-gray-600;
}

.priority-badge {
  @apply px-2 py-1 text-xs font-medium rounded-full;
}

.priority-low {
  @apply bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200;
}

.priority-medium {
  @apply bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-200;
}

.priority-high {
  @apply bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200;
}

.status-badge {
  @apply px-2 py-1 text-xs font-medium rounded-full;
}

.status-todo {
  @apply bg-gray-100 text-gray-800 dark:bg-gray-700 dark:text-gray-200;
}

.status-progress {
  @apply bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200;
}

.status-done {
  @apply bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200;
}

.tag {
  @apply px-2 py-1 text-xs bg-blue-100 text-blue-800 rounded-full dark:bg-blue-900 dark:text-blue-200;
}

.btn-primary {
  @apply bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-4 py-2 rounded-lg font-medium transition-all duration-200 flex items-center justify-center;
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