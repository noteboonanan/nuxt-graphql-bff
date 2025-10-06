<template>
  <div class="min-h-screen bg-gray-50 dark:bg-gray-900">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <!-- Welcome Section -->
      <div class="mb-8">
        <div class="flex items-center justify-between">
          <div>
            <h1 class="text-3xl font-bold text-gray-900 dark:text-white mb-2">
              สวัสดี, Phisit! 👋
            </h1>
            <p class="text-gray-600 dark:text-gray-400">
              ยินดีต้อนรับสู่ระบบจัดการ Task & Ticket Management System
            </p>
          </div>
          <div class="hidden md:block">
            <div class="flex items-center space-x-4">
              <div class="text-center">
                <div class="text-2xl font-bold text-gray-900 dark:text-white">
                  {{ currentTime }}
                </div>
                <div class="text-sm text-gray-500 dark:text-gray-400">
                  {{ currentDate }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Quick Stats -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
        <div class="stats-card bg-gradient-to-r from-blue-500 to-blue-600">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-blue-100 text-sm font-medium">งานทั้งหมด</p>
              <p class="text-white text-3xl font-bold">{{ totalTasks }}</p>
              <p class="text-blue-100 text-xs mt-1">+{{ newTasksThisWeek }} งานใหม่สัปดาห์นี้</p>
            </div>
            <div class="bg-white bg-opacity-20 p-3 rounded-lg">
              <CheckSquare class="w-8 h-8 text-white" />
            </div>
          </div>
        </div>

        <div class="stats-card bg-gradient-to-r from-yellow-500 to-yellow-600">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-yellow-100 text-sm font-medium">รอดำเนินการ</p>
              <p class="text-white text-3xl font-bold">{{ todoTasks }}</p>
              <p class="text-yellow-100 text-xs mt-1">{{ overdueTasksCount }} งานเกินกำหนด</p>
            </div>
            <div class="bg-white bg-opacity-20 p-3 rounded-lg">
              <Clock class="w-8 h-8 text-white" />
            </div>
          </div>
        </div>

        <div class="stats-card bg-gradient-to-r from-purple-500 to-purple-600">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-purple-100 text-sm font-medium">กำลังทำ</p>
              <p class="text-white text-3xl font-bold">{{ inProgressTasks }}</p>
              <p class="text-purple-100 text-xs mt-1">{{ myActiveTasksCount }} งานของคุณ</p>
            </div>
            <div class="bg-white bg-opacity-20 p-3 rounded-lg">
              <Play class="w-8 h-8 text-white" />
            </div>
          </div>
        </div>

        <div class="stats-card bg-gradient-to-r from-green-500 to-green-600">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-green-100 text-sm font-medium">เสร็จสิ้น</p>
              <p class="text-white text-3xl font-bold">{{ doneTasks }}</p>
              <p class="text-green-100 text-xs mt-1">{{ completedThisWeek }} งานสัปดาห์นี้</p>
            </div>
            <div class="bg-white bg-opacity-20 p-3 rounded-lg">
              <CheckCircle class="w-8 h-8 text-white" />
            </div>
          </div>
        </div>
      </div>

      <!-- Main Content Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <!-- Task Progress (Full Width on Large Screens) -->
        <div class="lg:col-span-3 mb-8">
          <TaskProgress :tasks="tasks" />
        </div>

        <!-- Recent Activities -->
        <div class="lg:col-span-2">
          <div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 p-6">
            <div class="flex items-center justify-between mb-6">
              <h2 class="text-lg font-semibold text-gray-900 dark:text-white">
                กิจกรรมล่าสุด
              </h2>
              <Activity class="w-5 h-5 text-gray-500 dark:text-gray-400" />
            </div>
            
            <div class="space-y-4">
              <div
                v-for="activity in recentActivities"
                :key="activity.id"
                class="activity-item"
              >
                <div class="activity-icon" :class="activity.iconClass">
                  <component :is="activity.icon" class="w-4 h-4" />
                </div>
                <div class="flex-1 min-w-0">
                  <p class="text-sm text-gray-900 dark:text-white">{{ activity.message }}</p>
                  <div class="flex items-center mt-1 space-x-2">
                    <p class="text-xs text-gray-500 dark:text-gray-400">{{ activity.time }}</p>
                    <span v-if="activity.project" class="text-xs text-blue-600 dark:text-blue-400">
                      • {{ activity.project }}
                    </span>
                  </div>
                </div>
              </div>
              
              <div class="text-center pt-4">
                <NuxtLink
                  to="/activities"
                  class="text-sm text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300"
                >
                  ดูกิจกรรมทั้งหมด →
                </NuxtLink>
              </div>
            </div>
          </div>
        </div>

        <!-- Sidebar -->
        <div class="space-y-6">
          <!-- Quick Actions -->
          <div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 p-6">
            <div class="flex items-center justify-between mb-4">
              <h3 class="text-lg font-semibold text-gray-900 dark:text-white">
                การดำเนินการด่วน
              </h3>
              <Zap class="w-5 h-5 text-yellow-500" />
            </div>
            
            <div class="space-y-3">
              <CreateTaskButton 
                @create-task="openTaskModal"
                text="สร้าง Task ใหม่"
                variant="outline"
                class="w-full"
              />
              
              <NuxtLink to="/projects" class="quick-action-btn">
                <FolderPlus class="w-4 h-4" />
                <span>เพิ่มโปรเจกต์</span>
              </NuxtLink>
              
              <NuxtLink to="/members" class="quick-action-btn">
                <UserPlus class="w-4 h-4" />
                <span>เชิญสมาชิกใหม่</span>
              </NuxtLink>
              
              <NuxtLink to="/settings" class="quick-action-btn">
                <Settings class="w-4 h-4" />
                <span>ตั้งค่าระบบ</span>
              </NuxtLink>
            </div>
          </div>

          <!-- My Tasks Today -->
          <div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 p-6">
            <div class="flex items-center justify-between mb-4">
              <h3 class="text-lg font-semibold text-gray-900 dark:text-white">
                งานของฉันวันนี้
              </h3>
              <Calendar class="w-5 h-5 text-blue-500" />
            </div>
            
            <div class="space-y-3">
              <div
                v-for="task in myTasksToday"
                :key="task.id"
                class="my-task-item"
                @click="viewTask(task)"
              >
                <div class="flex items-center space-x-3">
                  <div
                    class="w-3 h-3 rounded-full"
                    :class="getTaskStatusColor(task.status)"
                  ></div>
                  <div class="flex-1 min-w-0">
                    <p class="text-sm font-medium text-gray-900 dark:text-white truncate">
                      {{ task.title }}
                    </p>
                    <p class="text-xs text-gray-500 dark:text-gray-400">
                      {{ task.project }} • {{ task.dueTime }}
                    </p>
                  </div>
                  <div
                    class="px-2 py-1 text-xs rounded-full"
                    :class="getPriorityBadgeClass(task.priority)"
                  >
                    {{ getPriorityLabel(task.priority) }}
                  </div>
                </div>
              </div>
              
              <div v-if="myTasksToday.length === 0" class="text-center py-4">
                <CheckCircle class="w-8 h-8 text-green-500 mx-auto mb-2" />
                <p class="text-sm text-gray-500 dark:text-gray-400">
                  ยังไม่มีงานสำหรับวันนี้
                </p>
              </div>
            </div>
          </div>

          <!-- Upcoming Deadlines -->
          <div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 p-6">
            <div class="flex items-center justify-between mb-4">
              <h3 class="text-lg font-semibold text-gray-900 dark:text-white">
                กำหนดส่งที่ใกล้มา
              </h3>
              <AlertTriangle class="w-5 h-5 text-orange-500" />
            </div>
            
            <div class="space-y-3">
              <div
                v-for="deadline in upcomingDeadlines"
                :key="deadline.id"
                class="deadline-item"
                :class="getDeadlineUrgencyClass(deadline.daysLeft)"
              >
                <div class="flex items-center justify-between">
                  <div class="flex-1 min-w-0">
                    <p class="text-sm font-medium text-gray-900 dark:text-white truncate">
                      {{ deadline.title }}
                    </p>
                    <p class="text-xs text-gray-500 dark:text-gray-400">
                      {{ deadline.project }}
                    </p>
                  </div>
                  <div class="text-right">
                    <p class="text-xs font-medium" :class="getDeadlineTextColor(deadline.daysLeft)">
                      {{ deadline.daysLeft === 0 ? 'วันนี้' : `${deadline.daysLeft} วัน` }}
                    </p>
                    <p class="text-xs text-gray-500 dark:text-gray-400">
                      {{ deadline.dueDate }}
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Task Modal -->
    <TaskModal
      v-if="showTaskModal"
      @close="closeTaskModal"
      @save="saveTask"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import {
  CheckSquare, Clock, Play, CheckCircle, Activity, Zap,
  Plus, FolderPlus, UserPlus, Settings, Calendar, AlertTriangle,
  MessageSquare, FileText
} from 'lucide-vue-next'

import TaskProgress from '~/components/TaskProgress.vue'
import CreateTaskButton from '~/components/CreateTaskButton.vue'
import TaskModal from '~/components/TaskModal.vue'

// Reactive data
const currentTime = ref('')
const currentDate = ref('')
const showTaskModal = ref(false)

// Sample data
const tasks = ref([
  {
    id: 1,
    title: 'ออกแบบ UI หน้า Login',
    description: 'สร้างดีไซน์หน้า Login ที่สวยงามและใช้งานง่าย',
    status: 'todo',
    priority: 'high',
    project: 'Website Redesign',
    assignee: 'Phisit Boonmak',
    dueDate: '2024-02-15',
    dueTime: '14:00'
  },
  {
    id: 2,
    title: 'พัฒนา API Authentication',
    description: 'สร้างระบบ Authentication สำหรับ API',
    status: 'in-progress',
    priority: 'high',
    project: 'API Development',
    assignee: 'John Doe',
    dueDate: '2024-02-20',
    dueTime: '16:00'
  },
  {
    id: 3,
    title: 'เขียน Unit Tests',
    description: 'เขียน Unit Tests สำหรับฟีเจอร์ใหม่',
    status: 'done',
    priority: 'medium',
    project: 'Mobile App',
    assignee: 'Jane Smith',
    dueDate: '2024-02-10',
    dueTime: '10:00'
  }
])

const recentActivities = ref([
  {
    id: 1,
    message: 'Phisit Boonmak ทำ "ออกแบบ UI หน้า Login" เสร็จแล้ว',
    time: '5 นาทีที่แล้ว',
    project: 'Website Redesign',
    icon: CheckCircle,
    iconClass: 'bg-green-100 text-green-600 dark:bg-green-900/20 dark:text-green-400'
  },
  {
    id: 2,
    message: 'John Doe แสดงความคิดเห็นใน "พัฒนา API Authentication"',
    time: '15 นาทีที่แล้ว',
    project: 'API Development',
    icon: MessageSquare,
    iconClass: 'bg-blue-100 text-blue-600 dark:bg-blue-900/20 dark:text-blue-400'
  },
  {
    id: 3,
    message: 'Task ใหม่ "เขียน Unit Tests" ถูกสร้างขึ้น',
    time: '1 ชั่วโมงที่แล้ว',
    project: 'Mobile App',
    icon: Plus,
    iconClass: 'bg-purple-100 text-purple-600 dark:bg-purple-900/20 dark:text-purple-400'
  },
  {
    id: 4,
    message: 'Jane Smith เข้าร่วมโปรเจกต์ "Mobile App"',
    time: '2 ชั่วโมงที่แล้ว',
    project: 'Mobile App',
    icon: UserPlus,
    iconClass: 'bg-indigo-100 text-indigo-600 dark:bg-indigo-900/20 dark:text-indigo-400'
  },
  {
    id: 5,
    message: 'Bob Wilson อัปเดต "Documentation" ให้เป็นเวอร์ชันล่าสุด',
    time: '3 ชั่วโมงที่แล้ว',
    project: 'Documentation',
    icon: FileText,
    iconClass: 'bg-gray-100 text-gray-600 dark:bg-gray-900/20 dark:text-gray-400'
  }
])

const myTasksToday = ref([
  {
    id: 1,
    title: 'ออกแบบ UI หน้า Login',
    project: 'Website Redesign',
    status: 'in-progress',
    priority: 'high',
    dueTime: '14:00'
  },
  {
    id: 2,
    title: 'Review Pull Request',
    project: 'API Development',
    status: 'todo',
    priority: 'medium',
    dueTime: '16:00'
  },
  {
    id: 3,
    title: 'Daily Standup Meeting',
    project: 'General',
    status: 'todo',
    priority: 'low',
    dueTime: '09:00'
  }
])

const upcomingDeadlines = ref([
  {
    id: 1,
    title: 'ออกแบบ UI หน้า Login',
    project: 'Website Redesign',
    dueDate: '15 ก.พ.',
    daysLeft: 0
  },
  {
    id: 2,
    title: 'พัฒนา API Authentication',
    project: 'API Development',
    dueDate: '20 ก.พ.',
    daysLeft: 2
  },
  {
    id: 3,
    title: 'อัปเดต Documentation',
    project: 'Documentation',
    dueDate: '25 ก.พ.',
    daysLeft: 5
  }
])

// Computed properties
const totalTasks = computed(() => tasks.value.length)
const todoTasks = computed(() => tasks.value.filter(task => task.status === 'todo').length)
const inProgressTasks = computed(() => tasks.value.filter(task => task.status === 'in-progress').length)
const doneTasks = computed(() => tasks.value.filter(task => task.status === 'done').length)

const newTasksThisWeek = computed(() => 5)
const overdueTasksCount = computed(() => 2)
const myActiveTasksCount = computed(() => 3)
const completedThisWeek = computed(() => 8)

// Methods
const updateTime = () => {
  const now = new Date()
  currentTime.value = now.toLocaleTimeString('th-TH', {
    hour: '2-digit',
    minute: '2-digit'
  })
  currentDate.value = now.toLocaleDateString('th-TH', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}

const openTaskModal = () => {
  showTaskModal.value = true
}

const closeTaskModal = () => {
  showTaskModal.value = false
}

const saveTask = (taskData) => {
  // Add new task logic here
  console.log('New task:', taskData)
  closeTaskModal()
}

const viewTask = (task) => {
  // Navigate to task detail
  console.log('View task:', task)
}

const getTaskStatusColor = (status) => {
  const colors = {
    todo: 'bg-yellow-400',
    'in-progress': 'bg-blue-400',
    done: 'bg-green-400'
  }
  return colors[status] || 'bg-gray-400'
}

const getPriorityBadgeClass = (priority) => {
  const classes = {
    high: 'bg-red-100 text-red-800 dark:bg-red-900/20 dark:text-red-400',
    medium: 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900/20 dark:text-yellow-400',
    low: 'bg-blue-100 text-blue-800 dark:bg-blue-900/20 dark:text-blue-400'
  }
  return classes[priority] || 'bg-gray-100 text-gray-800 dark:bg-gray-900/20 dark:text-gray-400'
}

const getPriorityLabel = (priority) => {
  const labels = {
    high: 'สูง',
    medium: 'ปานกลาง',
    low: 'ต่ำ'
  }
  return labels[priority] || 'ไม่ระบุ'
}

const getDeadlineUrgencyClass = (daysLeft) => {
  if (daysLeft === 0) return 'border-l-4 border-red-500 bg-red-50 dark:bg-red-900/10'
  if (daysLeft <= 2) return 'border-l-4 border-orange-500 bg-orange-50 dark:bg-orange-900/10'
  return 'border-l-4 border-blue-500 bg-blue-50 dark:bg-blue-900/10'
}

const getDeadlineTextColor = (daysLeft) => {
  if (daysLeft === 0) return 'text-red-600 dark:text-red-400'
  if (daysLeft <= 2) return 'text-orange-600 dark:text-orange-400'
  return 'text-blue-600 dark:text-blue-400'
}

// Lifecycle
let timeInterval
onMounted(() => {
  updateTime()
  timeInterval = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  if (timeInterval) {
    clearInterval(timeInterval)
  }
})
</script>

<style scoped>
.stats-card {
  padding: 1.5rem;
  border-radius: 0.75rem;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  transition: transform 0.2s;
}

.stats-card:hover {
  transform: translateY(-2px);
}

.activity-item {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  padding: 0.75rem;
  border-radius: 0.5rem;
  transition: all 0.2s;
}

.activity-item:hover {
  background-color: rgb(249, 250, 251);
}

.dark .activity-item:hover {
  background-color: rgb(55, 65, 81);
}

.activity-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2rem;
  height: 2rem;
  border-radius: 0.5rem;
  flex-shrink: 0;
}

.quick-action-btn {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  width: 100%;
  padding: 0.75rem 1rem;
  text-align: left;
  color: rgb(55, 65, 81);
  background: rgb(249, 250, 251);
  border: 1px solid rgb(229, 231, 235);
  border-radius: 0.5rem;
  transition: all 0.2s;
  text-decoration: none;
}

.quick-action-btn:hover {
  background: white;
  border-color: rgb(209, 213, 219);
  color: rgb(59, 130, 246);
  transform: translateY(-1px);
}

.dark .quick-action-btn {
  color: rgb(209, 213, 219);
  background: rgb(55, 65, 81);
  border-color: rgb(75, 85, 99);
}

.dark .quick-action-btn:hover {
  background: rgb(31, 41, 55);
  border-color: rgb(107, 114, 128);
  color: rgb(96, 165, 250);
}

.my-task-item {
  padding: 0.75rem;
  border-radius: 0.5rem;
  border: 1px solid rgb(229, 231, 235);
  cursor: pointer;
  transition: all 0.2s;
}

.my-task-item:hover {
  border-color: rgb(59, 130, 246);
  background-color: rgb(239, 246, 255);
}

.dark .my-task-item {
  border-color: rgb(75, 85, 99);
}

.dark .my-task-item:hover {
  border-color: rgb(96, 165, 250);
  background-color: rgba(59, 130, 246, 0.1);
}

.deadline-item {
  padding: 0.75rem;
  border-radius: 0.5rem;
  transition: all 0.2s;
}

.deadline-item:hover {
  transform: translateX(4px);
}
</style>