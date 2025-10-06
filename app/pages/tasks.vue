<template>
  <div class="min-h-screen bg-gray-50 dark:bg-gray-900">
    <div class="flex h-[calc(100vh-4rem)]">
      <!-- Sidebar -->
      <TaskSidebar
        :stats="taskStats"
        :selected-project="selectedProject"
        :selected-priority="selectedPriority"
        :selected-assignee="selectedAssignee"
        @filter-project="filterByProject"
        @filter-priority="filterByPriority"
        @filter-assignee="filterByAssignee"
        class="flex-shrink-0"
      />
      
      <!-- Main Content -->
      <div class="flex-1 overflow-auto">
        <div class="p-6">
          <!-- Header Section -->
          <div class="flex items-center justify-between mb-6">
            <div>
              <h1 class="text-2xl font-bold text-gray-900 dark:text-white">
                การจัดการ Tasks
              </h1>
              <p class="text-gray-600 dark:text-gray-400 mt-1">
                จัดการและติดตาม Tasks ทั้งหมดในรูปแบบ Kanban Board
              </p>
            </div>
            <div class="flex items-center space-x-3">
              <!-- Search -->
              <div class="relative">
                <Search class="absolute left-3 top-1/2 transform -translate-y-1/2 w-4 h-4 text-gray-400" />
                <input
                  v-model="searchQuery"
                  type="text"
                  placeholder="ค้นหา Tasks..."
                  class="pl-10 pr-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              
              <!-- View Toggle -->
              <div class="flex bg-gray-100 dark:bg-gray-700 rounded-lg p-1">
                <button
                  @click="viewMode = 'kanban'"
                  class="view-toggle"
                  :class="{ 'view-toggle-active': viewMode === 'kanban' }"
                >
                  <LayoutGrid class="w-4 h-4" />
                  <span class="hidden sm:inline ml-1">Kanban</span>
                </button>
                <button
                  @click="viewMode = 'list'"
                  class="view-toggle"
                  :class="{ 'view-toggle-active': viewMode === 'list' }"
                >
                  <List class="w-4 h-4" />
                  <span class="hidden sm:inline ml-1">List</span>
                </button>
              </div>
              
              <!-- Create Task Button -->
              <CreateTaskButton @create-task="openTaskModal" />
            </div>
          </div>

          <!-- Filters Bar -->
          <div v-if="hasActiveFilters" class="mb-6 flex items-center space-x-2">
            <span class="text-sm text-gray-600 dark:text-gray-400">กรองผลลัพธ์:</span>
            <div class="flex flex-wrap gap-2">
              <span v-if="selectedProject" class="filter-badge">
                โปรเจกต์: {{ getProjectName(selectedProject) }}
                <button @click="filterByProject(null)" class="ml-1 hover:text-red-600">
                  <X class="w-3 h-3" />
                </button>
              </span>
              <span v-if="selectedPriority" class="filter-badge">
                ความสำคัญ: {{ getPriorityLabel(selectedPriority) }}
                <button @click="filterByPriority(null)" class="ml-1 hover:text-red-600">
                  <X class="w-3 h-3" />
                </button>
              </span>
              <span v-if="selectedAssignee" class="filter-badge">
                ผู้รับผิดชอบ: {{ getMemberName(selectedAssignee) }}
                <button @click="filterByAssignee(null)" class="ml-1 hover:text-red-600">
                  <X class="w-3 h-3" />
                </button>
              </span>
              <button
                @click="clearAllFilters"
                class="text-xs text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300"
              >
                ล้างทั้งหมด
              </button>
            </div>
          </div>

          <!-- Kanban Board -->
          <div v-if="viewMode === 'kanban'" class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <!-- Todo Column -->
            <div class="kanban-column">
              <div class="kanban-header bg-blue-50 dark:bg-blue-900/20 border-blue-200 dark:border-blue-800">
                <div class="flex items-center space-x-2">
                  <div class="w-3 h-3 bg-blue-500 rounded-full"></div>
                  <h3 class="font-semibold text-blue-700 dark:text-blue-300">รอดำเนินการ</h3>
                </div>
                <span class="kanban-count bg-blue-100 dark:bg-blue-800 text-blue-700 dark:text-blue-300">
                  {{ filteredTasks.filter(task => task.status === 'todo').length }}
                </span>
              </div>
              <div class="kanban-content">
                <TaskCard
                  v-for="task in filteredTasks.filter(task => task.status === 'todo')"
                  :key="task.id"
                  :task="task"
                  @update-status="updateTaskStatus"
                  @view-detail="viewTaskDetail"
                />
                <button
                  @click="openTaskModal"
                  class="add-task-card"
                >
                  <Plus class="w-5 h-5 mb-2" />
                  <span>เพิ่ม Task ใหม่</span>
                </button>
              </div>
            </div>

            <!-- In Progress Column -->
            <div class="kanban-column">
              <div class="kanban-header bg-yellow-50 dark:bg-yellow-900/20 border-yellow-200 dark:border-yellow-800">
                <div class="flex items-center space-x-2">
                  <div class="w-3 h-3 bg-yellow-500 rounded-full"></div>
                  <h3 class="font-semibold text-yellow-700 dark:text-yellow-300">กำลังดำเนินการ</h3>
                </div>
                <span class="kanban-count bg-yellow-100 dark:bg-yellow-800 text-yellow-700 dark:text-yellow-300">
                  {{ filteredTasks.filter(task => task.status === 'in-progress').length }}
                </span>
              </div>
              <div class="kanban-content">
                <TaskCard
                  v-for="task in filteredTasks.filter(task => task.status === 'in-progress')"
                  :key="task.id"
                  :task="task"
                  @update-status="updateTaskStatus"
                  @view-detail="viewTaskDetail"
                />
              </div>
            </div>

            <!-- Done Column -->
            <div class="kanban-column">
              <div class="kanban-header bg-green-50 dark:bg-green-900/20 border-green-200 dark:border-green-800">
                <div class="flex items-center space-x-2">
                  <div class="w-3 h-3 bg-green-500 rounded-full"></div>
                  <h3 class="font-semibold text-green-700 dark:text-green-300">เสร็จสิ้น</h3>
                </div>
                <span class="kanban-count bg-green-100 dark:bg-green-800 text-green-700 dark:text-green-300">
                  {{ filteredTasks.filter(task => task.status === 'done').length }}
                </span>
              </div>
              <div class="kanban-content">
                <TaskCard
                  v-for="task in filteredTasks.filter(task => task.status === 'done')"
                  :key="task.id"
                  :task="task"
                  @update-status="updateTaskStatus"
                  @view-detail="viewTaskDetail"
                />
              </div>
            </div>
          </div>

          <!-- List View -->
          <div v-else class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700">
            <div class="overflow-x-auto">
              <table class="w-full">
                <thead class="bg-gray-50 dark:bg-gray-700">
                  <tr>
                    <th class="table-header">Task</th>
                    <th class="table-header">โปรเจกต์</th>
                    <th class="table-header">ผู้รับผิดชอบ</th>
                    <th class="table-header">ความสำคัญ</th>
                    <th class="table-header">สถานะ</th>
                    <th class="table-header">กำหนดส่ง</th>
                    <th class="table-header">การกระทำ</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-gray-200 dark:divide-gray-700">
                  <tr v-for="task in filteredTasks" :key="task.id" class="hover:bg-gray-50 dark:hover:bg-gray-700/50">
                    <td class="table-cell">
                      <div>
                        <div class="font-medium text-gray-900 dark:text-white">{{ task.title }}</div>
                        <div class="text-sm text-gray-500 dark:text-gray-400">{{ task.description }}</div>
                      </div>
                    </td>
                    <td class="table-cell">
                      <span class="project-badge">{{ task.project }}</span>
                    </td>
                    <td class="table-cell">
                      <div class="flex items-center space-x-2">
                        <div class="w-6 h-6 rounded-full bg-gradient-to-r from-blue-500 to-purple-600 flex items-center justify-center text-white text-xs font-semibold">
                          {{ task.assignee?.charAt(0) }}
                        </div>
                        <span class="text-sm">{{ task.assignee }}</span>
                      </div>
                    </td>
                    <td class="table-cell">
                      <span :class="getPriorityClass(task.priority)" class="priority-badge">
                        {{ getPriorityLabel(task.priority) }}
                      </span>
                    </td>
                    <td class="table-cell">
                      <span :class="getStatusClass(task.status)" class="status-badge">
                        {{ getStatusLabel(task.status) }}
                      </span>
                    </td>
                    <td class="table-cell">
                      <span class="text-sm text-gray-600 dark:text-gray-400">{{ task.dueDate }}</span>
                    </td>
                    <td class="table-cell">
                      <button
                        @click="viewTaskDetail(task)"
                        class="text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300"
                      >
                        ดูรายละเอียด
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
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

    <!-- Task Detail Modal -->
    <TaskDetailModal
      v-if="showTaskDetailModal"
      :task="selectedTask"
      @close="closeTaskDetailModal"
      @update="updateTask"
      @delete="deleteTask"
    />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { Search, LayoutGrid, List, Plus, X } from 'lucide-vue-next'
import TaskSidebar from '~/components/TaskSidebar.vue'
import TaskCard from '~/components/TaskCard.vue'
import TaskModal from '~/components/TaskModal.vue'
import TaskDetailModal from '~/components/TaskDetailModal.vue'
import CreateTaskButton from '~/components/CreateTaskButton.vue'

// Reactive data
const searchQuery = ref('')
const viewMode = ref('kanban')
const selectedProject = ref(null)
const selectedPriority = ref(null)
const selectedAssignee = ref(null)
const showTaskModal = ref(false)
const showTaskDetailModal = ref(false)
const selectedTask = ref(null)

// Sample data
const tasks = ref([
  {
    id: 1,
    title: 'ออกแบบ UI หน้า Login',
    description: 'สร้างดีไซน์หน้า Login ที่สวยงามและใช้งานง่าย',
    status: 'todo',
    priority: 'high',
    project: 'Website Redesign',
    projectId: 1,
    assignee: 'Phisit Boonmak',
    assigneeId: 1,
    dueDate: '2024-02-15',
    tags: ['UI/UX', 'Frontend'],
    createdAt: '2024-01-15'
  },
  {
    id: 2,
    title: 'พัฒนา API Authentication',
    description: 'สร้างระบบ Authentication สำหรับ API',
    status: 'in-progress',
    priority: 'high',
    project: 'API Development',
    projectId: 3,
    assignee: 'John Doe',
    assigneeId: 2,
    dueDate: '2024-02-20',
    tags: ['Backend', 'Security'],
    createdAt: '2024-01-10'
  },
  {
    id: 3,
    title: 'เขียน Unit Tests',
    description: 'เขียน Unit Tests สำหรับฟีเจอร์ใหม่',
    status: 'done',
    priority: 'medium',
    project: 'Mobile App',
    projectId: 2,
    assignee: 'Jane Smith',
    assigneeId: 3,
    dueDate: '2024-02-10',
    tags: ['Testing', 'Quality'],
    createdAt: '2024-01-05'
  },
  {
    id: 4,
    title: 'อัปเดต Documentation',
    description: 'อัปเดตเอกสารการใช้งาน API',
    status: 'todo',
    priority: 'low',
    project: 'Documentation',
    projectId: 4,
    assignee: 'Bob Wilson',
    assigneeId: 4,
    dueDate: '2024-02-25',
    tags: ['Documentation'],
    createdAt: '2024-01-12'
  },
  {
    id: 5,
    title: 'Responsive Design',
    description: 'ทำให้เว็บไซต์รองรับ Mobile',
    status: 'in-progress',
    priority: 'medium',
    project: 'Website Redesign',
    projectId: 1,
    assignee: 'Phisit Boonmak',
    assigneeId: 1,
    dueDate: '2024-02-18',
    tags: ['Frontend', 'Mobile'],
    createdAt: '2024-01-08'
  }
])

// Computed properties
const filteredTasks = computed(() => {
  let filtered = tasks.value

  // Filter by search query
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(task =>
      task.title.toLowerCase().includes(query) ||
      task.description.toLowerCase().includes(query) ||
      task.project.toLowerCase().includes(query) ||
      task.assignee.toLowerCase().includes(query)
    )
  }

  // Filter by project
  if (selectedProject.value) {
    filtered = filtered.filter(task => task.projectId === selectedProject.value)
  }

  // Filter by priority
  if (selectedPriority.value) {
    filtered = filtered.filter(task => task.priority === selectedPriority.value)
  }

  // Filter by assignee
  if (selectedAssignee.value) {
    filtered = filtered.filter(task => task.assigneeId === selectedAssignee.value)
  }

  return filtered
})

const taskStats = computed(() => {
  const filtered = filteredTasks.value
  return {
    total: filtered.length,
    todo: filtered.filter(task => task.status === 'todo').length,
    inProgress: filtered.filter(task => task.status === 'in-progress').length,
    done: filtered.filter(task => task.status === 'done').length
  }
})

const hasActiveFilters = computed(() => {
  return selectedProject.value || selectedPriority.value || selectedAssignee.value
})

// Methods
const filterByProject = (projectId) => {
  selectedProject.value = projectId
}

const filterByPriority = (priority) => {
  selectedPriority.value = priority
}

const filterByAssignee = (assigneeId) => {
  selectedAssignee.value = assigneeId
}

const clearAllFilters = () => {
  selectedProject.value = null
  selectedPriority.value = null
  selectedAssignee.value = null
}

const openTaskModal = () => {
  showTaskModal.value = true
}

const closeTaskModal = () => {
  showTaskModal.value = false
}

const saveTask = (taskData) => {
  const newTask = {
    id: Date.now(),
    ...taskData,
    status: 'todo',
    createdAt: new Date().toISOString().split('T')[0]
  }
  tasks.value.push(newTask)
  closeTaskModal()
}

const viewTaskDetail = (task) => {
  selectedTask.value = task
  showTaskDetailModal.value = true
}

const closeTaskDetailModal = () => {
  showTaskDetailModal.value = false
  selectedTask.value = null
}

const updateTask = (updatedTask) => {
  const index = tasks.value.findIndex(task => task.id === updatedTask.id)
  if (index !== -1) {
    tasks.value[index] = { ...tasks.value[index], ...updatedTask }
  }
  closeTaskDetailModal()
}

const deleteTask = (taskId) => {
  tasks.value = tasks.value.filter(task => task.id !== taskId)
  closeTaskDetailModal()
}

const updateTaskStatus = (taskId, newStatus) => {
  const task = tasks.value.find(task => task.id === taskId)
  if (task) {
    task.status = newStatus
  }
}

// Utility functions
const getProjectName = (projectId) => {
  const projects = {
    1: 'Website Redesign',
    2: 'Mobile App',
    3: 'API Development',
    4: 'Documentation'
  }
  return projects[projectId] || 'ไม่ระบุ'
}

const getPriorityLabel = (priority) => {
  const labels = {
    high: 'สูง',
    medium: 'ปานกลาง',
    low: 'ต่ำ'
  }
  return labels[priority] || 'ไม่ระบุ'
}

const getMemberName = (memberId) => {
  const members = {
    1: 'Phisit Boonmak',
    2: 'John Doe',
    3: 'Jane Smith',
    4: 'Bob Wilson'
  }
  return members[memberId] || 'ไม่ระบุ'
}

const getPriorityClass = (priority) => {
  const classes = {
    high: 'bg-red-100 text-red-800 dark:bg-red-900/20 dark:text-red-400',
    medium: 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900/20 dark:text-yellow-400',
    low: 'bg-blue-100 text-blue-800 dark:bg-blue-900/20 dark:text-blue-400'
  }
  return classes[priority] || 'bg-gray-100 text-gray-800 dark:bg-gray-900/20 dark:text-gray-400'
}

const getStatusClass = (status) => {
  const classes = {
    todo: 'bg-blue-100 text-blue-800 dark:bg-blue-900/20 dark:text-blue-400',
    'in-progress': 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900/20 dark:text-yellow-400',
    done: 'bg-green-100 text-green-800 dark:bg-green-900/20 dark:text-green-400'
  }
  return classes[status] || 'bg-gray-100 text-gray-800 dark:bg-gray-900/20 dark:text-gray-400'
}

const getStatusLabel = (status) => {
  const labels = {
    todo: 'รอดำเนินการ',
    'in-progress': 'กำลังทำ',
    done: 'เสร็จสิ้น'
  }
  return labels[status] || 'ไม่ระบุ'
}
</script>

<style scoped>
.kanban-column {
  background-color: rgb(248, 250, 252);
  border-radius: 0.75rem;
  padding: 1rem;
  height: fit-content;
  min-height: 500px;
}

.dark .kanban-column {
  background-color: rgb(31, 41, 55);
}

.kanban-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem;
  border-radius: 0.5rem;
  border: 1px solid;
  margin-bottom: 1rem;
}

.kanban-count {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.25rem 0.5rem;
  border-radius: 9999px;
}

.kanban-content {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.add-task-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  border: 2px dashed rgb(209, 213, 219);
  border-radius: 0.5rem;
  color: rgb(107, 114, 128);
  background: transparent;
  cursor: pointer;
  transition: all 0.2s;
  min-height: 100px;
}

.add-task-card:hover {
  border-color: rgb(59, 130, 246);
  color: rgb(59, 130, 246);
  background-color: rgb(239, 246, 255);
}

.dark .add-task-card {
  border-color: rgb(75, 85, 99);
  color: rgb(156, 163, 175);
}

.dark .add-task-card:hover {
  border-color: rgb(96, 165, 250);
  color: rgb(96, 165, 250);
  background-color: rgba(59, 130, 246, 0.1);
}

.view-toggle {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem 0.75rem;
  border-radius: 0.375rem;
  font-size: 0.875rem;
  font-weight: 500;
  color: rgb(107, 114, 128);
  background: transparent;
  border: none;
  cursor: pointer;
  transition: all 0.2s;
}

.view-toggle-active {
  background-color: white;
  color: rgb(59, 130, 246);
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}

.dark .view-toggle {
  color: rgb(156, 163, 175);
}

.dark .view-toggle-active {
  background-color: rgb(55, 65, 81);
  color: rgb(96, 165, 250);
}

.filter-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.5rem;
  background-color: rgb(219, 234, 254);
  color: rgb(30, 64, 175);
  border-radius: 0.375rem;
  font-size: 0.75rem;
  font-weight: 500;
}

.dark .filter-badge {
  background-color: rgba(59, 130, 246, 0.1);
  color: rgb(96, 165, 250);
}

.table-header {
  padding: 0.75rem 1.5rem;
  text-align: left;
  font-size: 0.75rem;
  font-weight: 500;
  color: rgb(107, 114, 128);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.dark .table-header {
  color: rgb(156, 163, 175);
}

.table-cell {
  padding: 1rem 1.5rem;
  white-space: nowrap;
}

.project-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.5rem;
  background-color: rgb(243, 244, 246);
  color: rgb(55, 65, 81);
  border-radius: 0.25rem;
  font-size: 0.75rem;
  font-weight: 500;
}

.dark .project-badge {
  background-color: rgb(55, 65, 81);
  color: rgb(209, 213, 219);
}

.priority-badge, .status-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.5rem;
  border-radius: 0.25rem;
  font-size: 0.75rem;
  font-weight: 500;
}
</style>