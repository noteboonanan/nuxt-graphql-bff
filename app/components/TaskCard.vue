<template>
  <div
    class="kanban-card group cursor-pointer"
    :style="{ borderLeft: `4px solid ${projectColor}` }"
    @click="$emit('view-detail', task)"
  >
    <!-- Header -->
    <div class="flex items-start justify-between mb-3">
      <span
        class="priority-badge"
        :class="priorityClass"
      >
        <component :is="priorityIcon" class="w-3 h-3 mr-1" />
        {{ priorityText }}
      </span>
      
      <!-- Task ID -->
      <span class="text-xs text-gray-400 dark:text-gray-500">
        #{{ task.id }}
      </span>
    </div>

    <!-- Task Title -->
    <h4 class="font-semibold text-gray-900 dark:text-white mb-2 line-clamp-2 text-sm">
      {{ task.title }}
    </h4>

    <!-- Task Description -->
    <p class="text-gray-600 dark:text-gray-400 text-xs mb-3 line-clamp-3">
      {{ task.description }}
    </p>

    <!-- Tags -->
    <div v-if="task.tags && task.tags.length > 0" class="flex flex-wrap gap-1 mb-3">
      <span
        v-for="tag in task.tags.slice(0, 3)"
        :key="tag"
        class="tag"
      >
        {{ tag }}
      </span>
      <span v-if="task.tags.length > 3" class="tag-more">
        +{{ task.tags.length - 3 }}
      </span>
    </div>

    <!-- Project Info -->
    <div class="flex items-center space-x-2 mb-3">
      <div
        class="w-3 h-3 rounded-full"
        :style="{ backgroundColor: projectColor }"
      ></div>
      <span class="text-xs text-gray-500 dark:text-gray-400 truncate">
        {{ projectName }}
      </span>
    </div>

    <!-- Footer -->
    <div class="flex items-center justify-between pt-3 border-t border-gray-200 dark:border-gray-700">
      <!-- Assignee -->
      <div class="flex items-center space-x-2 min-w-0 flex-1">
        <div class="w-6 h-6 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center flex-shrink-0">
          <span class="text-xs text-white font-medium">
            {{ assigneeInitials }}
          </span>
        </div>
        <span class="text-xs text-gray-500 dark:text-gray-400 truncate">
          {{ assigneeName }}
        </span>
      </div>

      <!-- Due Date -->
      <div class="flex items-center space-x-1 flex-shrink-0">
        <Calendar class="w-3 h-3 text-gray-400" />
        <span
          class="text-xs"
          :class="dueDateClass"
        >
          {{ formattedDueDate }}
        </span>
      </div>
    </div>

    <!-- Quick Actions (appears on hover) -->
    <div class="quick-actions opacity-0 group-hover:opacity-100 transition-opacity">
      <TaskQuickActions
        :current-status="task.status"
        :current-priority="task.priority"
        :task-id="task.id"
        @update-status="(taskId, status) => $emit('update-status', taskId, status)"
        @update-priority="(taskId, priority) => $emit('update-priority', taskId, priority)"
        @duplicate="$emit('duplicate', task)"
        @edit="$emit('edit', task)"
        @archive="$emit('archive', task)"
        @delete="$emit('delete', task.id)"
      />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { Calendar, AlertTriangle, AlertCircle, Clock } from 'lucide-vue-next'
import TaskQuickActions from './TaskQuickActions.vue'

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

defineEmits([
  'view-detail',
  'update-status',
  'update-priority',
  'duplicate',
  'edit',
  'archive',
  'delete'
])

// Sample project data - ในอนาคตจะมาจาก props หรือ store
const projects = {
  1: { name: 'Website Redesign', color: '#3B82F6' },
  2: { name: 'Mobile App', color: '#10B981' },
  3: { name: 'API Development', color: '#F59E0B' },
  4: { name: 'Documentation', color: '#8B5CF6' }
}

const members = {
  1: 'Phisit Boonmak',
  2: 'John Doe',
  3: 'Jane Smith',
  4: 'Bob Wilson'
}

// Computed properties
const projectName = computed(() => {
  return projects[props.task.projectId]?.name || props.task.project || 'ไม่ระบุโปรเจกต์'
})

const projectColor = computed(() => {
  return projects[props.task.projectId]?.color || '#6B7280'
})

const assigneeName = computed(() => {
  return members[props.task.assigneeId] || props.task.assignee || 'ไม่ระบุ'
})

const assigneeInitials = computed(() => {
  const name = assigneeName.value
  return name.split(' ').map(n => n.charAt(0)).join('').substring(0, 2).toUpperCase()
})

const priorityText = computed(() => {
  const priorities = {
    high: 'สูง',
    medium: 'ปานกลาง',
    low: 'ต่ำ'
  }
  return priorities[props.task.priority] || 'ไม่ระบุ'
})

const priorityIcon = computed(() => {
  const icons = {
    high: AlertTriangle,
    medium: AlertCircle,
    low: Clock
  }
  return icons[props.task.priority] || Clock
})

const priorityClass = computed(() => {
  const classes = {
    high: 'bg-red-100 text-red-700 dark:bg-red-900/30 dark:text-red-400',
    medium: 'bg-yellow-100 text-yellow-700 dark:bg-yellow-900/30 dark:text-yellow-400',
    low: 'bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-400'
  }
  return classes[props.task.priority] || 'bg-gray-100 text-gray-700 dark:bg-gray-900/30 dark:text-gray-400'
})

const formattedDueDate = computed(() => {
  if (!props.task.dueDate) return 'ไม่มีกำหนด'
  
  const date = new Date(props.task.dueDate)
  const now = new Date()
  const today = new Date(now.getFullYear(), now.getMonth(), now.getDate())
  const taskDate = new Date(date.getFullYear(), date.getMonth(), date.getDate())
  
  if (taskDate.getTime() === today.getTime()) {
    return 'วันนี้'
  } else if (taskDate.getTime() === today.getTime() + 24 * 60 * 60 * 1000) {
    return 'พรุ่งนี้'
  } else if (taskDate.getTime() === today.getTime() - 24 * 60 * 60 * 1000) {
    return 'เมื่อวาน'
  } else {
    return date.toLocaleDateString('th-TH', {
      day: 'numeric',
      month: 'short'
    })
  }
})

const dueDateClass = computed(() => {
  if (!props.task.dueDate) return 'text-gray-400 dark:text-gray-500'
  
  const date = new Date(props.task.dueDate)
  const now = new Date()
  const diffTime = date.getTime() - now.getTime()
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))
  
  if (diffDays < 0) {
    return 'text-red-600 dark:text-red-400'
  } else if (diffDays <= 1) {
    return 'text-orange-600 dark:text-orange-400'
  } else if (diffDays <= 3) {
    return 'text-yellow-600 dark:text-yellow-400'
  } else {
    return 'text-gray-600 dark:text-gray-400'
  }
})
</script>

<style scoped>
.kanban-card {
  position: relative;
  background: white;
  border-radius: 0.75rem;
  padding: 1rem;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
  transition: all 0.2s;
  border: 1px solid rgb(229, 231, 235);
}

.kanban-card:hover {
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  transform: translateY(-2px);
}

.dark .kanban-card {
  background: rgb(31, 41, 55);
  border-color: rgb(75, 85, 99);
}

.priority-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.5rem;
  border-radius: 0.375rem;
  font-size: 0.75rem;
  font-weight: 500;
}

.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.tag {
  display: inline-flex;
  align-items: center;
  padding: 0.125rem 0.375rem;
  background-color: rgb(243, 244, 246);
  color: rgb(55, 65, 81);
  border-radius: 0.25rem;
  font-size: 0.625rem;
  font-weight: 500;
}

.dark .tag {
  background-color: rgb(55, 65, 81);
  color: rgb(209, 213, 219);
}

.tag-more {
  display: inline-flex;
  align-items: center;
  padding: 0.125rem 0.375rem;
  background-color: rgb(229, 231, 235);
  color: rgb(107, 114, 128);
  border-radius: 0.25rem;
  font-size: 0.625rem;
  font-weight: 500;
}

.dark .tag-more {
  background-color: rgb(75, 85, 99);
  color: rgb(156, 163, 175);
}

.quick-actions {
  position: absolute;
  top: 0.5rem;
  right: 0.5rem;
  z-index: 10;
}
</style>