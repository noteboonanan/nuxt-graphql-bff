<template>
  <div class="flex items-center space-x-2">
    <!-- Status Change Buttons -->
    <div class="flex bg-gray-100 dark:bg-gray-700 rounded-lg p-1">
      <button
        v-for="status in statuses"
        :key="status.value"
        @click="updateStatus(status.value)"
        class="status-button"
        :class="[
          currentStatus === status.value ? 'status-button-active' : '',
          status.color
        ]"
        :title="`เปลี่ยนเป็น ${status.label}`"
      >
        <component :is="status.icon" class="w-4 h-4" />
        <span class="hidden sm:inline ml-1">{{ status.label }}</span>
      </button>
    </div>

    <!-- Priority Change -->
    <div class="relative">
      <button
        @click="showPriorityMenu = !showPriorityMenu"
        class="action-button"
        :class="getPriorityButtonClass(currentPriority)"
        :title="'ความสำคัญ: ' + getPriorityLabel(currentPriority)"
      >
        <component :is="getPriorityIcon(currentPriority)" class="w-4 h-4" />
        <ChevronDown class="w-3 h-3 ml-1" />
      </button>
      
      <!-- Priority Dropdown -->
      <div
        v-if="showPriorityMenu"
        v-click-outside="() => showPriorityMenu = false"
        class="dropdown-menu"
      >
        <button
          v-for="priority in priorities"
          :key="priority.value"
          @click="updatePriority(priority.value)"
          class="dropdown-item"
          :class="{ 'dropdown-item-active': currentPriority === priority.value }"
        >
          <component :is="priority.icon" class="w-4 h-4" :class="priority.color" />
          <span>{{ priority.label }}</span>
          <Check v-if="currentPriority === priority.value" class="w-4 h-4 ml-auto text-blue-600" />
        </button>
      </div>
    </div>

    <!-- More Actions -->
    <div class="relative">
      <button
        @click="showMoreMenu = !showMoreMenu"
        class="action-button"
        title="การกระทำเพิ่มเติม"
      >
        <MoreHorizontal class="w-4 h-4" />
      </button>
      
      <!-- More Actions Dropdown -->
      <div
        v-if="showMoreMenu"
        v-click-outside="() => showMoreMenu = false"
        class="dropdown-menu"
      >
        <button @click="$emit('duplicate')" class="dropdown-item">
          <Copy class="w-4 h-4 text-gray-500" />
          <span>ทำสำเนา</span>
        </button>
        <button @click="$emit('edit')" class="dropdown-item">
          <Edit class="w-4 h-4 text-gray-500" />
          <span>แก้ไข</span>
        </button>
        <button @click="$emit('archive')" class="dropdown-item">
          <Archive class="w-4 h-4 text-gray-500" />
          <span>เก็บถาวร</span>
        </button>
        <div class="border-t border-gray-200 dark:border-gray-600 my-1"></div>
        <button @click="confirmDelete" class="dropdown-item text-red-600 dark:text-red-400">
          <Trash2 class="w-4 h-4" />
          <span>ลบ</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import {
  Clock, Play, CheckCircle, ChevronDown, MoreHorizontal,
  AlertTriangle, AlertCircle, Check, Copy, Edit, Archive, Trash2
} from 'lucide-vue-next'

const props = defineProps({
  currentStatus: {
    type: String,
    required: true
  },
  currentPriority: {
    type: String,
    required: true
  },
  taskId: {
    type: [String, Number],
    required: true
  }
})

const emit = defineEmits([
  'update-status',
  'update-priority',
  'duplicate',
  'edit',
  'archive',
  'delete'
])

const showPriorityMenu = ref(false)
const showMoreMenu = ref(false)

const statuses = [
  {
    value: 'todo',
    label: 'รอ',
    icon: Clock,
    color: 'text-blue-600 hover:bg-blue-50 dark:hover:bg-blue-900/20'
  },
  {
    value: 'in-progress',
    label: 'ทำ',
    icon: Play,
    color: 'text-yellow-600 hover:bg-yellow-50 dark:hover:bg-yellow-900/20'
  },
  {
    value: 'done',
    label: 'เสร็จ',
    icon: CheckCircle,
    color: 'text-green-600 hover:bg-green-50 dark:hover:bg-green-900/20'
  }
]

const priorities = [
  {
    value: 'high',
    label: 'สูง',
    icon: AlertTriangle,
    color: 'text-red-500'
  },
  {
    value: 'medium',
    label: 'ปานกลาง',
    icon: AlertCircle,
    color: 'text-yellow-500'
  },
  {
    value: 'low',
    label: 'ต่ำ',
    icon: Clock,
    color: 'text-blue-500'
  }
]

const updateStatus = (newStatus) => {
  if (newStatus !== props.currentStatus) {
    emit('update-status', props.taskId, newStatus)
  }
}

const updatePriority = (newPriority) => {
  if (newPriority !== props.currentPriority) {
    emit('update-priority', props.taskId, newPriority)
  }
  showPriorityMenu.value = false
}

const confirmDelete = () => {
  if (confirm('คุณแน่ใจหรือไม่ที่จะลบ Task นี้?')) {
    emit('delete', props.taskId)
  }
  showMoreMenu.value = false
}

const getPriorityLabel = (priority) => {
  const labels = {
    high: 'สูง',
    medium: 'ปานกลาง',
    low: 'ต่ำ'
  }
  return labels[priority] || 'ไม่ระบุ'
}

const getPriorityIcon = (priority) => {
  const icons = {
    high: AlertTriangle,
    medium: AlertCircle,
    low: Clock
  }
  return icons[priority] || Clock
}

const getPriorityButtonClass = (priority) => {
  const classes = {
    high: 'border-red-200 text-red-600 hover:bg-red-50 dark:border-red-800 dark:text-red-400 dark:hover:bg-red-900/20',
    medium: 'border-yellow-200 text-yellow-600 hover:bg-yellow-50 dark:border-yellow-800 dark:text-yellow-400 dark:hover:bg-yellow-900/20',
    low: 'border-blue-200 text-blue-600 hover:bg-blue-50 dark:border-blue-800 dark:text-blue-400 dark:hover:bg-blue-900/20'
  }
  return classes[priority] || 'border-gray-200 text-gray-600 hover:bg-gray-50 dark:border-gray-600 dark:text-gray-400 dark:hover:bg-gray-700'
}

// Click outside directive
const vClickOutside = {
  mounted(el, binding) {
    el.__clickOutsideHandler__ = (event) => {
      if (!(el === event.target || el.contains(event.target))) {
        binding.value()
      }
    }
    document.addEventListener('click', el.__clickOutsideHandler__)
  },
  unmounted(el) {
    document.removeEventListener('click', el.__clickOutsideHandler__)
  }
}
</script>

<style scoped>
.status-button {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem;
  border-radius: 0.375rem;
  font-size: 0.75rem;
  font-weight: 500;
  transition: all 0.2s;
  cursor: pointer;
  border: none;
  background: transparent;
}

.status-button-active {
  background-color: white;
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}

.dark .status-button-active {
  background-color: rgb(55, 65, 81);
}

.action-button {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem;
  border: 1px solid;
  border-radius: 0.375rem;
  font-size: 0.75rem;
  font-weight: 500;
  transition: all 0.2s;
  cursor: pointer;
  background: white;
}

.dark .action-button {
  background: rgb(31, 41, 55);
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  right: 0;
  z-index: 50;
  margin-top: 0.5rem;
  min-width: 12rem;
  background: white;
  border: 1px solid rgb(229, 231, 235);
  border-radius: 0.5rem;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  padding: 0.5rem 0;
}

.dark .dropdown-menu {
  background: rgb(31, 41, 55);
  border-color: rgb(75, 85, 99);
}

.dropdown-item {
  display: flex;
  align-items: center;
  width: 100%;
  padding: 0.5rem 0.75rem;
  text-align: left;
  font-size: 0.875rem;
  color: rgb(55, 65, 81);
  background: transparent;
  border: none;
  cursor: pointer;
  transition: all 0.2s;
  gap: 0.5rem;
}

.dropdown-item:hover {
  background-color: rgb(243, 244, 246);
}

.dark .dropdown-item {
  color: rgb(209, 213, 219);
}

.dark .dropdown-item:hover {
  background-color: rgb(55, 65, 81);
}

.dropdown-item-active {
  background-color: rgb(239, 246, 255);
  color: rgb(59, 130, 246);
}

.dark .dropdown-item-active {
  background-color: rgba(59, 130, 246, 0.1);
  color: rgb(96, 165, 250);
}
</style>