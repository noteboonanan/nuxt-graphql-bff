<template>
  <div class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 p-6">
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-lg font-semibold text-gray-900 dark:text-white">
        ความคืบหน้า Tasks
      </h2>
      <div class="flex items-center space-x-2">
        <button
          @click="refreshData"
          class="p-2 text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 transition-colors"
          title="รีเฟรชข้อมูล"
        >
          <RefreshCw class="w-4 h-4" />
        </button>
        <div class="text-sm text-gray-500 dark:text-gray-400">
          อัปเดตล่าสุด: {{ lastUpdated }}
        </div>
      </div>
    </div>

    <!-- Overall Progress -->
    <div class="mb-8">
      <div class="flex items-center justify-between mb-3">
        <h3 class="text-sm font-medium text-gray-900 dark:text-white">
          ความคืบหน้ารวม
        </h3>
        <span class="text-sm font-semibold text-blue-600 dark:text-blue-400">
          {{ completedTasks }}/{{ totalTasks }} Tasks ({{ overallProgress }}%)
        </span>
      </div>
      
      <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-3 overflow-hidden">
        <div
          class="bg-gradient-to-r from-blue-500 to-purple-600 h-full rounded-full transition-all duration-500 ease-out relative"
          :style="{ width: `${overallProgress}%` }"
        >
          <div class="absolute inset-0 bg-white/20 animate-pulse"></div>
        </div>
      </div>
    </div>

    <!-- Project Progress -->
    <div class="space-y-6">
      <h3 class="text-sm font-medium text-gray-900 dark:text-white">
        ความคืบหน้าตามโปรเจกต์
      </h3>
      
      <div class="space-y-4">
        <div
          v-for="project in projectProgress"
          :key="project.id"
          class="project-progress-item"
        >
          <div class="flex items-center justify-between mb-2">
            <div class="flex items-center space-x-3">
              <div
                class="w-4 h-4 rounded-full"
                :style="{ backgroundColor: project.color }"
              ></div>
              <span class="font-medium text-gray-900 dark:text-white">
                {{ project.name }}
              </span>
            </div>
            <div class="flex items-center space-x-3">
              <span class="text-sm text-gray-500 dark:text-gray-400">
                {{ project.completed }}/{{ project.total }}
              </span>
              <span class="text-sm font-semibold" :class="getProgressColor(project.progress)">
                {{ project.progress }}%
              </span>
            </div>
          </div>
          
          <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2 overflow-hidden">
            <div
              class="h-full rounded-full transition-all duration-500 ease-out"
              :style="{
                width: `${project.progress}%`,
                backgroundColor: project.color
              }"
            ></div>
          </div>
          
          <!-- Project Stats -->
          <div class="flex items-center justify-between mt-3 text-xs">
            <div class="flex space-x-4">
              <span class="flex items-center text-yellow-600 dark:text-yellow-400">
                <Clock class="w-3 h-3 mr-1" />
                {{ project.pending }} รอ
              </span>
              <span class="flex items-center text-blue-600 dark:text-blue-400">
                <Play class="w-3 h-3 mr-1" />
                {{ project.inProgress }} กำลังทำ
              </span>
              <span class="flex items-center text-green-600 dark:text-green-400">
                <CheckCircle class="w-3 h-3 mr-1" />
                {{ project.completed }} เสร็จ
              </span>
            </div>
            <div class="flex items-center text-gray-500 dark:text-gray-400">
              <Calendar class="w-3 h-3 mr-1" />
              {{ project.daysLeft }} วันเหลือ
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Team Performance -->
    <div class="mt-8 pt-6 border-t border-gray-200 dark:border-gray-700">
      <h3 class="text-sm font-medium text-gray-900 dark:text-white mb-4">
        ประสิทธิภาพทีม
      </h3>
      
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div
          v-for="member in teamPerformance"
          :key="member.id"
          class="team-member-card"
        >
          <div class="flex items-center space-x-3 mb-3">
            <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white text-sm font-semibold">
              {{ member.initials }}
            </div>
            <div class="flex-1 min-w-0">
              <div class="font-medium text-gray-900 dark:text-white text-sm truncate">
                {{ member.name }}
              </div>
              <div class="text-xs text-gray-500 dark:text-gray-400">
                {{ member.role }}
              </div>
            </div>
          </div>
          
          <div class="space-y-2">
            <div class="flex justify-between text-xs">
              <span class="text-gray-600 dark:text-gray-400">Tasks</span>
              <span class="font-medium">{{ member.completed }}/{{ member.total }}</span>
            </div>
            <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-1.5">
              <div
                class="bg-gradient-to-r from-green-400 to-blue-500 h-full rounded-full transition-all duration-300"
                :style="{ width: `${member.completionRate}%` }"
              ></div>
            </div>
            <div class="flex justify-between text-xs">
              <span class="text-gray-500 dark:text-gray-400">ประสิทธิภาพ</span>
              <span class="font-medium" :class="getPerformanceColor(member.efficiency)">
                {{ member.efficiency }}%
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Sprint Progress (if applicable) -->
    <div v-if="sprintData" class="mt-8 pt-6 border-t border-gray-200 dark:border-gray-700">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-sm font-medium text-gray-900 dark:text-white">
          Sprint ปัจจุบัน
        </h3>
        <span class="text-xs px-2 py-1 bg-blue-100 text-blue-800 dark:bg-blue-900/20 dark:text-blue-400 rounded-full">
          {{ sprintData.name }}
        </span>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="sprint-metric">
          <div class="text-2xl font-bold text-gray-900 dark:text-white">
            {{ sprintData.daysRemaining }}
          </div>
          <div class="text-sm text-gray-600 dark:text-gray-400">
            วันเหลือ
          </div>
        </div>
        <div class="sprint-metric">
          <div class="text-2xl font-bold text-blue-600 dark:text-blue-400">
            {{ sprintData.velocity }}
          </div>
          <div class="text-sm text-gray-600 dark:text-gray-400">
            Story Points/วัน
          </div>
        </div>
        <div class="sprint-metric">
          <div class="text-2xl font-bold text-green-600 dark:text-green-400">
            {{ sprintData.burndownRate }}%
          </div>
          <div class="text-sm text-gray-600 dark:text-gray-400">
            Burndown Rate
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import {
  RefreshCw, Clock, Play, CheckCircle, Calendar,
  TrendingUp, TrendingDown
} from 'lucide-vue-next'

// Props
const props = defineProps({
  tasks: {
    type: Array,
    default: () => []
  }
})

// Reactive data
const lastUpdated = ref('')
const isLoading = ref(false)

// Sample data
const projectProgress = ref([
  {
    id: 1,
    name: 'Website Redesign',
    color: '#3B82F6',
    total: 8,
    completed: 3,
    pending: 2,
    inProgress: 3,
    progress: 38,
    daysLeft: 12
  },
  {
    id: 2,
    name: 'Mobile App',
    color: '#10B981',
    total: 12,
    completed: 8,
    pending: 1,
    inProgress: 3,
    progress: 67,
    daysLeft: 8
  },
  {
    id: 3,
    name: 'API Development',
    color: '#F59E0B',
    total: 6,
    completed: 4,
    pending: 0,
    inProgress: 2,
    progress: 67,
    daysLeft: 5
  },
  {
    id: 4,
    name: 'Documentation',
    color: '#8B5CF6',
    total: 4,
    completed: 2,
    pending: 1,
    inProgress: 1,
    progress: 50,
    daysLeft: 15
  }
])

const teamPerformance = ref([
  {
    id: 1,
    name: 'Phisit Boonmak',
    initials: 'PB',
    role: 'Frontend Developer',
    total: 8,
    completed: 6,
    completionRate: 75,
    efficiency: 92
  },
  {
    id: 2,
    name: 'John Doe',
    initials: 'JD',
    role: 'Backend Developer',
    total: 10,
    completed: 7,
    completionRate: 70,
    efficiency: 88
  },
  {
    id: 3,
    name: 'Jane Smith',
    initials: 'JS',
    role: 'QA Engineer',
    total: 6,
    completed: 5,
    completionRate: 83,
    efficiency: 95
  },
  {
    id: 4,
    name: 'Bob Wilson',
    initials: 'BW',
    role: 'DevOps Engineer',
    total: 5,
    completed: 3,
    completionRate: 60,
    efficiency: 78
  }
])

const sprintData = ref({
  name: 'Sprint 2024-02',
  daysRemaining: 7,
  velocity: 2.4,
  burndownRate: 85
})

// Computed properties
const totalTasks = computed(() => {
  return projectProgress.value.reduce((sum, project) => sum + project.total, 0)
})

const completedTasks = computed(() => {
  return projectProgress.value.reduce((sum, project) => sum + project.completed, 0)
})

const overallProgress = computed(() => {
  if (totalTasks.value === 0) return 0
  return Math.round((completedTasks.value / totalTasks.value) * 100)
})

// Methods
const refreshData = () => {
  isLoading.value = true
  // Simulate API call
  setTimeout(() => {
    updateLastUpdated()
    isLoading.value = false
  }, 1000)
}

const updateLastUpdated = () => {
  const now = new Date()
  lastUpdated.value = now.toLocaleTimeString('th-TH', {
    hour: '2-digit',
    minute: '2-digit'
  })
}

const getProgressColor = (progress) => {
  if (progress >= 80) return 'text-green-600 dark:text-green-400'
  if (progress >= 60) return 'text-blue-600 dark:text-blue-400'
  if (progress >= 40) return 'text-yellow-600 dark:text-yellow-400'
  return 'text-red-600 dark:text-red-400'
}

const getPerformanceColor = (efficiency) => {
  if (efficiency >= 90) return 'text-green-600 dark:text-green-400'
  if (efficiency >= 80) return 'text-blue-600 dark:text-blue-400'
  if (efficiency >= 70) return 'text-yellow-600 dark:text-yellow-400'
  return 'text-red-600 dark:text-red-400'
}

// Lifecycle
onMounted(() => {
  updateLastUpdated()
})
</script>

<style scoped>
.project-progress-item {
  padding: 1rem;
  border: 1px solid rgb(229, 231, 235);
  border-radius: 0.5rem;
  background: rgb(249, 250, 251);
  transition: all 0.2s;
}

.project-progress-item:hover {
  border-color: rgb(209, 213, 219);
  background: white;
}

.dark .project-progress-item {
  border-color: rgb(75, 85, 99);
  background: rgb(55, 65, 81);
}

.dark .project-progress-item:hover {
  border-color: rgb(107, 114, 128);
  background: rgb(31, 41, 55);
}

.team-member-card {
  padding: 1rem;
  border: 1px solid rgb(229, 231, 235);
  border-radius: 0.5rem;
  background: rgb(249, 250, 251);
  transition: all 0.2s;
}

.team-member-card:hover {
  border-color: rgb(209, 213, 219);
  background: white;
  transform: translateY(-1px);
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.dark .team-member-card {
  border-color: rgb(75, 85, 99);
  background: rgb(55, 65, 81);
}

.dark .team-member-card:hover {
  border-color: rgb(107, 114, 128);
  background: rgb(31, 41, 55);
}

.sprint-metric {
  text-align: center;
  padding: 1rem;
  border: 1px solid rgb(229, 231, 235);
  border-radius: 0.5rem;
  background: rgb(249, 250, 251);
}

.dark .sprint-metric {
  border-color: rgb(75, 85, 99);
  background: rgb(55, 65, 81);
}
</style>