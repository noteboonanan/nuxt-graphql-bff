<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="flex items-center justify-between">
      <div>
        <h1 class="text-3xl font-bold text-gray-900 dark:text-white">จัดการโปรเจค</h1>
        <p class="text-gray-600 dark:text-gray-400 mt-1">เพิ่ม แก้ไข และจัดการโปรเจคทั้งหมด</p>
      </div>
      <button
        @click="showCreateModal = true"
        class="btn-primary flex items-center space-x-2"
      >
        <Plus class="w-4 h-4" />
        <span>เพิ่มโปรเจคใหม่</span>
      </button>
    </div>

    <!-- Projects Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div
        v-for="project in projects"
        :key="project.id"
        class="project-card group"
      >
        <!-- Project Header -->
        <div class="flex items-center justify-between mb-4">
          <div class="flex items-center space-x-3">
            <div
              class="w-4 h-4 rounded-full"
              :style="{ backgroundColor: project.color }"
            ></div>
            <h3 class="font-semibold text-gray-900 dark:text-white">{{ project.name }}</h3>
          </div>
          
          <!-- Actions -->
          <div class="flex items-center space-x-2 opacity-0 group-hover:opacity-100 transition-opacity">
            <button
              @click="editProject(project)"
              class="action-btn text-blue-600"
              title="แก้ไข"
            >
              <Edit2 class="w-4 h-4" />
            </button>
            <button
              @click="deleteProject(project.id)"
              class="action-btn text-red-600"
              title="ลบ"
            >
              <Trash2 class="w-4 h-4" />
            </button>
          </div>
        </div>

        <!-- Project Description -->
        <p class="text-gray-600 dark:text-gray-400 text-sm mb-4 line-clamp-2">
          {{ project.description || 'ไม่มีคำอธิบาย' }}
        </p>

        <!-- Project Stats -->
        <div class="grid grid-cols-3 gap-4 mb-4">
          <div class="text-center">
            <div class="text-2xl font-bold text-gray-900 dark:text-white">{{ project.taskCount || 0 }}</div>
            <div class="text-xs text-gray-500 dark:text-gray-400">งานทั้งหมด</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-green-600">{{ project.completedTasks || 0 }}</div>
            <div class="text-xs text-gray-500 dark:text-gray-400">เสร็จสิ้น</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-blue-600">{{ project.members?.length || 0 }}</div>
            <div class="text-xs text-gray-500 dark:text-gray-400">สมาชิก</div>
          </div>
        </div>

        <!-- Progress Bar -->
        <div class="mb-4">
          <div class="flex items-center justify-between text-sm mb-2">
            <span class="text-gray-600 dark:text-gray-400">ความคืบหน้า</span>
            <span class="font-medium">{{ Math.round((project.completedTasks || 0) / (project.taskCount || 1) * 100) }}%</span>
          </div>
          <div class="progress-bar">
            <div
              class="progress-fill"
              :style="{ 
                width: Math.round((project.completedTasks || 0) / (project.taskCount || 1) * 100) + '%',
                backgroundColor: project.color 
              }"
            ></div>
          </div>
        </div>

        <!-- Team Members -->
        <div class="flex items-center space-x-2">
          <span class="text-sm text-gray-500 dark:text-gray-400">ทีม:</span>
          <div class="flex -space-x-2">
            <div
              v-for="(member, index) in project.members?.slice(0, 3)"
              :key="member.id"
              class="w-8 h-8 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-xs text-white font-medium border-2 border-white dark:border-gray-800"
              :title="member.name"
            >
              {{ getInitials(member.name) }}
            </div>
            <div
              v-if="project.members?.length > 3"
              class="w-8 h-8 bg-gray-300 dark:bg-gray-600 rounded-full flex items-center justify-center text-xs text-gray-600 dark:text-gray-300 font-medium border-2 border-white dark:border-gray-800"
            >
              +{{ project.members.length - 3 }}
            </div>
          </div>
        </div>

        <!-- Created Date -->
        <div class="mt-4 pt-4 border-t border-gray-200 dark:border-gray-700">
          <div class="flex items-center justify-between text-xs text-gray-500 dark:text-gray-400">
            <span>สร้างเมื่อ: {{ formatDate(project.createdAt) }}</span>
            <div class="flex items-center space-x-1">
              <Calendar class="w-3 h-3" />
              <span>{{ project.dueDate ? formatDate(project.dueDate) : 'ไม่กำหนด' }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-if="projects.length === 0" class="col-span-full">
        <div class="text-center py-12">
          <FolderOpen class="w-16 h-16 text-gray-300 dark:text-gray-600 mx-auto mb-4" />
          <h3 class="text-lg font-medium text-gray-900 dark:text-white mb-2">ยังไม่มีโปรเจค</h3>
          <p class="text-gray-500 dark:text-gray-400 mb-4">เริ่มต้นสร้างโปรเจคแรกของคุณ</p>
          <button
            @click="showCreateModal = true"
            class="btn-primary"
          >
            สร้างโปรเจคใหม่
          </button>
        </div>
      </div>
    </div>

    <!-- Create/Edit Project Modal -->
    <ProjectModal
      v-if="showCreateModal"
      :project="editingProject"
      @close="closeModal"
      @save="saveProject"
    />
  </div>
</template>

<script setup>
import { Plus, Edit2, Trash2, Calendar, FolderOpen } from 'lucide-vue-next'

// State
const showCreateModal = ref(false)
const editingProject = ref(null)

// Sample projects data
const projects = ref([
  {
    id: 1,
    name: 'โปรเจค A',
    description: 'พัฒนาเว็บไซต์องค์กรใหม่ด้วยเทคโนโลยีล่าสุด',
    color: '#3B82F6',
    taskCount: 12,
    completedTasks: 8,
    createdAt: '2025-09-15',
    dueDate: '2025-12-31',
    members: [
      { id: 1, name: 'สมชาย ใจดี' },
      { id: 2, name: 'สุชาดา มีความสุข' },
      { id: 3, name: 'วิชัย สมใจ' }
    ]
  },
  {
    id: 2,
    name: 'โปรเจค B',
    description: 'ระบบจัดการลูกค้าสัมพันธ์ (CRM)',
    color: '#10B981',
    taskCount: 8,
    completedTasks: 5,
    createdAt: '2025-09-20',
    dueDate: '2025-11-30',
    members: [
      { id: 2, name: 'สุชาดา มีความสุข' },
      { id: 4, name: 'นิรันดร์ ยิ้มแย้ม' }
    ]
  },
  {
    id: 3,
    name: 'โปรเจค C',
    description: 'แอปมือถือสำหรับการขายออนไลน์',
    color: '#F59E0B',
    taskCount: 15,
    completedTasks: 3,
    createdAt: '2025-10-01',
    dueDate: '2025-12-15',
    members: [
      { id: 1, name: 'สมชาย ใจดี' },
      { id: 3, name: 'วิชัย สมใจ' },
      { id: 4, name: 'นิรันดร์ ยิ้มแย้ม' },
      { id: 5, name: 'ปรียา สุขใส' }
    ]
  }
])

// Methods
const getInitials = (name) => {
  return name.split(' ').map(n => n[0]).join('').toUpperCase()
}

const formatDate = (dateString) => {
  const date = new Date(dateString)
  return date.toLocaleDateString('th-TH', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const editProject = (project) => {
  editingProject.value = { ...project }
  showCreateModal.value = true
}

const deleteProject = (projectId) => {
  if (confirm('คุณต้องการลบโปรเจคนี้หรือไม่?')) {
    const index = projects.value.findIndex(p => p.id === projectId)
    if (index !== -1) {
      projects.value.splice(index, 1)
    }
  }
}

const closeModal = () => {
  showCreateModal.value = false
  editingProject.value = null
}

const saveProject = (projectData) => {
  if (editingProject.value) {
    // Edit existing project
    const index = projects.value.findIndex(p => p.id === editingProject.value.id)
    if (index !== -1) {
      projects.value[index] = { ...projectData, id: editingProject.value.id }
    }
  } else {
    // Create new project
    const newProject = {
      ...projectData,
      id: Date.now(),
      taskCount: 0,
      completedTasks: 0,
      createdAt: new Date().toISOString().split('T')[0],
      members: []
    }
    projects.value.push(newProject)
  }
  closeModal()
}

// Page meta
definePageMeta({
  layout: 'default'
})
</script>

<style scoped>
.project-card {
  @apply bg-white dark:bg-gray-800 rounded-xl p-6 shadow-sm border border-gray-200 dark:border-gray-700 hover:shadow-md transition-all duration-200;
}

.action-btn {
  @apply p-1.5 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors;
}

.progress-bar {
  @apply w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2;
}

.progress-fill {
  @apply h-2 rounded-full transition-all duration-300;
}

.btn-primary {
  @apply bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-4 py-2 rounded-lg font-medium transition-all duration-200 transform hover:scale-105 shadow-md hover:shadow-lg;
}

.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>