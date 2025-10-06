<template>
  <div class="w-64 bg-white dark:bg-gray-800 border-r border-gray-200 dark:border-gray-700 h-full overflow-y-auto">
    <div class="p-4 space-y-6">
      <!-- Quick Stats -->
      <div class="space-y-3">
        <h3 class="text-sm font-semibold text-gray-900 dark:text-white uppercase tracking-wider">
          สถิติ Task
        </h3>
        <div class="grid grid-cols-1 gap-3">
          <div class="bg-blue-50 dark:bg-blue-900/20 p-3 rounded-lg">
            <div class="flex items-center justify-between">
              <span class="text-sm text-blue-600 dark:text-blue-400">ทั้งหมด</span>
              <span class="font-semibold text-blue-700 dark:text-blue-300">{{ stats.total }}</span>
            </div>
          </div>
          <div class="bg-yellow-50 dark:bg-yellow-900/20 p-3 rounded-lg">
            <div class="flex items-center justify-between">
              <span class="text-sm text-yellow-600 dark:text-yellow-400">รอดำเนินการ</span>
              <span class="font-semibold text-yellow-700 dark:text-yellow-300">{{ stats.todo }}</span>
            </div>
          </div>
          <div class="bg-purple-50 dark:bg-purple-900/20 p-3 rounded-lg">
            <div class="flex items-center justify-between">
              <span class="text-sm text-purple-600 dark:text-purple-400">กำลังทำ</span>
              <span class="font-semibold text-purple-700 dark:text-purple-300">{{ stats.inProgress }}</span>
            </div>
          </div>
          <div class="bg-green-50 dark:bg-green-900/20 p-3 rounded-lg">
            <div class="flex items-center justify-between">
              <span class="text-sm text-green-600 dark:text-green-400">เสร็จสิ้น</span>
              <span class="font-semibold text-green-700 dark:text-green-300">{{ stats.done }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Filter by Project -->
      <div class="space-y-3">
        <h3 class="text-sm font-semibold text-gray-900 dark:text-white uppercase tracking-wider">
          โปรเจกต์
        </h3>
        <div class="space-y-2">
          <button
            @click="$emit('filter-project', null)"
            class="filter-item w-full"
            :class="{ 'filter-item-active': !selectedProject }"
          >
            <FolderOpen class="w-4 h-4" />
            <span>ทั้งหมด</span>
            <span class="ml-auto text-xs bg-gray-100 dark:bg-gray-700 px-2 py-1 rounded-full">{{ stats.total }}</span>
          </button>
          <button
            v-for="project in projects"
            :key="project.id"
            @click="$emit('filter-project', project.id)"
            class="filter-item w-full"
            :class="{ 'filter-item-active': selectedProject === project.id }"
          >
            <div class="w-3 h-3 rounded-full" :style="{ backgroundColor: project.color }"></div>
            <span>{{ project.name }}</span>
            <span class="ml-auto text-xs bg-gray-100 dark:bg-gray-700 px-2 py-1 rounded-full">{{ project.taskCount || 0 }}</span>
          </button>
        </div>
      </div>

      <!-- Filter by Priority -->
      <div class="space-y-3">
        <h3 class="text-sm font-semibold text-gray-900 dark:text-white uppercase tracking-wider">
          ความสำคัญ
        </h3>
        <div class="space-y-2">
          <button
            @click="$emit('filter-priority', null)"
            class="filter-item w-full"
            :class="{ 'filter-item-active': !selectedPriority }"
          >
            <Filter class="w-4 h-4" />
            <span>ทั้งหมด</span>
          </button>
          <button
            v-for="priority in priorities"
            :key="priority.value"
            @click="$emit('filter-priority', priority.value)"
            class="filter-item w-full"
            :class="{ 'filter-item-active': selectedPriority === priority.value }"
          >
            <component :is="priority.icon" class="w-4 h-4" :class="priority.color" />
            <span>{{ priority.label }}</span>
          </button>
        </div>
      </div>

      <!-- Filter by Assignee -->
      <div class="space-y-3">
        <h3 class="text-sm font-semibold text-gray-900 dark:text-white uppercase tracking-wider">
          ผู้รับผิดชอบ
        </h3>
        <div class="space-y-2">
          <button
            @click="$emit('filter-assignee', null)"
            class="filter-item w-full"
            :class="{ 'filter-item-active': !selectedAssignee }"
          >
            <Users class="w-4 h-4" />
            <span>ทั้งหมด</span>
          </button>
          <button
            v-for="member in members"
            :key="member.id"
            @click="$emit('filter-assignee', member.id)"
            class="filter-item w-full"
            :class="{ 'filter-item-active': selectedAssignee === member.id }"
          >
            <div class="w-6 h-6 rounded-full bg-gradient-to-r from-blue-500 to-purple-600 flex items-center justify-center text-white text-xs font-semibold">
              {{ member.name.charAt(0) }}
            </div>
            <span>{{ member.name }}</span>
          </button>
        </div>
      </div>

      <!-- Recent Activity -->
      <div class="space-y-3">
        <h3 class="text-sm font-semibold text-gray-900 dark:text-white uppercase tracking-wider">
          กิจกรรมล่าสุด
        </h3>
        <div class="space-y-3 text-sm">
          <div v-for="activity in recentActivities" :key="activity.id" class="flex items-start space-x-2">
            <div class="w-2 h-2 bg-blue-500 rounded-full mt-2 flex-shrink-0"></div>
            <div class="flex-1 min-w-0">
              <p class="text-gray-900 dark:text-white">{{ activity.description }}</p>
              <p class="text-gray-500 dark:text-gray-400 text-xs">{{ activity.time }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { FolderOpen, Filter, Users, AlertTriangle, AlertCircle, Clock } from 'lucide-vue-next'

const props = defineProps({
  stats: {
    type: Object,
    default: () => ({
      total: 0,
      todo: 0,
      inProgress: 0,
      done: 0
    })
  },
  selectedProject: {
    type: [String, Number],
    default: null
  },
  selectedPriority: {
    type: String,
    default: null
  },
  selectedAssignee: {
    type: [String, Number],
    default: null
  }
})

defineEmits(['filter-project', 'filter-priority', 'filter-assignee'])

const projects = ref([
  { id: 1, name: 'Website Redesign', color: '#3B82F6', taskCount: 8 },
  { id: 2, name: 'Mobile App', color: '#10B981', taskCount: 12 },
  { id: 3, name: 'API Development', color: '#F59E0B', taskCount: 6 },
  { id: 4, name: 'Documentation', color: '#8B5CF6', taskCount: 4 }
])

const priorities = ref([
  { value: 'high', label: 'สูง', icon: AlertTriangle, color: 'text-red-500' },
  { value: 'medium', label: 'ปานกลาง', icon: AlertCircle, color: 'text-yellow-500' },
  { value: 'low', label: 'ต่ำ', icon: Clock, color: 'text-blue-500' }
])

const members = ref([
  { id: 1, name: 'Phisit Boonmak' },
  { id: 2, name: 'John Doe' },
  { id: 3, name: 'Jane Smith' },
  { id: 4, name: 'Bob Wilson' }
])

const recentActivities = ref([
  {
    id: 1,
    description: 'สร้าง Task "ออกแบบ UI หน้า Login"',
    time: '5 นาทีที่แล้ว'
  },
  {
    id: 2,
    description: 'อัปเดตสถานะ Task "API Authentication"',
    time: '15 นาทีที่แล้ว'
  },
  {
    id: 3,
    description: 'เพิ่ม Comment ใน Task "Database Migration"',
    time: '1 ชั่วโมงที่แล้ว'
  },
  {
    id: 4,
    description: 'เสร็จสิ้น Task "Setup Development Environment"',
    time: '2 ชั่วโมงที่แล้ว'
  }
])
</script>

<style scoped>
.filter-item {
  display: flex;
  align-items: center;
  padding: 0.5rem 0.75rem;
  border-radius: 0.375rem;
  text-align: left;
  font-size: 0.875rem;
  color: rgb(107, 114, 128);
  background: transparent;
  border: none;
  cursor: pointer;
  transition: all 0.2s;
  gap: 0.5rem;
}

.filter-item:hover {
  background-color: rgb(243, 244, 246);
  color: rgb(31, 41, 55);
}

.dark .filter-item {
  color: rgb(156, 163, 175);
}

.dark .filter-item:hover {
  background-color: rgb(55, 65, 81);
  color: rgb(243, 244, 246);
}

.filter-item-active {
  background-color: rgb(239, 246, 255);
  color: rgb(59, 130, 246);
  font-weight: 500;
}

.dark .filter-item-active {
  background-color: rgba(59, 130, 246, 0.1);
  color: rgb(96, 165, 250);
}
</style>