<template>
  <div class="relative">
    <!-- Notification Button -->
    <button
      @click="showDropdown = !showDropdown"
      class="notification-button"
      :class="{ 'notification-button-active': hasUnread }"
    >
      <Bell class="w-5 h-5" />
      
      <!-- Unread Badge -->
      <span
        v-if="unreadCount > 0"
        class="notification-badge"
      >
        {{ unreadCount > 99 ? '99+' : unreadCount }}
      </span>
    </button>

    <!-- Dropdown -->
    <div
      v-if="showDropdown"
      v-click-outside="() => showDropdown = false"
      class="notification-dropdown"
    >
      <!-- Header -->
      <div class="notification-header">
        <h3 class="font-semibold text-gray-900 dark:text-white">การแจ้งเตือน</h3>
        <button
          v-if="hasUnread"
          @click="markAllAsRead"
          class="text-sm text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300"
        >
          อ่านทั้งหมด
        </button>
      </div>

      <!-- Tabs -->
      <div class="notification-tabs">
        <button
          @click="activeTab = 'all'"
          class="notification-tab"
          :class="{ 'notification-tab-active': activeTab === 'all' }"
        >
          ทั้งหมด ({{ notifications.length }})
        </button>
        <button
          @click="activeTab = 'unread'"
          class="notification-tab"
          :class="{ 'notification-tab-active': activeTab === 'unread' }"
        >
          ยังไม่อ่าน ({{ unreadCount }})
        </button>
      </div>

      <!-- Notifications List -->
      <div class="notification-list">
        <div v-if="filteredNotifications.length === 0" class="notification-empty">
          <Bell class="w-8 h-8 text-gray-400 mx-auto mb-2" />
          <p class="text-gray-500 dark:text-gray-400 text-sm text-center">
            {{ activeTab === 'unread' ? 'ไม่มีการแจ้งเตือนใหม่' : 'ไม่มีการแจ้งเตือน' }}
          </p>
        </div>

        <div
          v-for="notification in filteredNotifications"
          :key="notification.id"
          class="notification-item"
          :class="{ 'notification-item-unread': !notification.read }"
          @click="markAsRead(notification.id)"
        >
          <!-- Icon -->
          <div class="notification-icon" :class="getIconClass(notification.type)">
            <component :is="getIcon(notification.type)" class="w-4 h-4" />
          </div>

          <!-- Content -->
          <div class="notification-content">
            <h4 class="notification-title">{{ notification.title }}</h4>
            <p class="notification-message">{{ notification.message }}</p>
            <div class="notification-meta">
              <span class="notification-time">{{ formatTime(notification.createdAt) }}</span>
              <span v-if="notification.actionUrl" class="notification-action">
                • ดูรายละเอียด
              </span>
            </div>
          </div>

          <!-- Unread Dot -->
          <div v-if="!notification.read" class="notification-dot"></div>
        </div>
      </div>

      <!-- Footer -->
      <div class="notification-footer">
        <button
          @click="viewAllNotifications"
          class="w-full text-center text-sm text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-300 py-2"
        >
          ดูการแจ้งเตือนทั้งหมด
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import {
  Bell, CheckCircle, AlertTriangle, MessageSquare, UserPlus,
  Calendar, Clock, FileText, Settings
} from 'lucide-vue-next'

const showDropdown = ref(false)
const activeTab = ref('all')

// Sample notifications data
const notifications = ref([
  {
    id: 1,
    type: 'task_completed',
    title: 'Task เสร็จสิ้น',
    message: 'Phisit Boonmak ทำ "ออกแบบ UI หน้า Login" เสร็จแล้ว',
    read: false,
    createdAt: new Date(Date.now() - 5 * 60 * 1000), // 5 minutes ago
    actionUrl: '/tasks/1'
  },
  {
    id: 2,
    type: 'comment',
    title: 'Comment ใหม่',
    message: 'John Doe แสดงความคิดเห็นใน "พัฒนา API Authentication"',
    read: false,
    createdAt: new Date(Date.now() - 15 * 60 * 1000), // 15 minutes ago
    actionUrl: '/tasks/2'
  },
  {
    id: 3,
    type: 'assignment',
    title: 'Task ใหม่ที่ได้รับมอบหมาย',
    message: 'คุณได้รับมอบหมาย Task "เขียน Unit Tests" ใหม่',
    read: false,
    createdAt: new Date(Date.now() - 1 * 60 * 60 * 1000), // 1 hour ago
    actionUrl: '/tasks/3'
  },
  {
    id: 4,
    type: 'due_date',
    title: 'Task ใกล้ครบกำหนด',
    message: '"อัปเดต Documentation" จะครบกำหนดในอีก 2 วัน',
    read: true,
    createdAt: new Date(Date.now() - 2 * 60 * 60 * 1000), // 2 hours ago
    actionUrl: '/tasks/4'
  },
  {
    id: 5,
    type: 'member_joined',
    title: 'สมาชิกใหม่',
    message: 'Jane Smith เข้าร่วมโปรเจกต์ "Mobile App"',
    read: true,
    createdAt: new Date(Date.now() - 1 * 24 * 60 * 60 * 1000), // 1 day ago
    actionUrl: '/projects/2'
  },
  {
    id: 6,
    type: 'system',
    title: 'อัปเดตระบบ',
    message: 'ระบบได้รับการอัปเดตเป็นเวอร์ชัน 2.1.0 แล้ว',
    read: true,
    createdAt: new Date(Date.now() - 2 * 24 * 60 * 60 * 1000), // 2 days ago
    actionUrl: '/settings'
  }
])

// Computed properties
const unreadCount = computed(() => {
  return notifications.value.filter(n => !n.read).length
})

const hasUnread = computed(() => {
  return unreadCount.value > 0
})

const filteredNotifications = computed(() => {
  if (activeTab.value === 'unread') {
    return notifications.value.filter(n => !n.read)
  }
  return notifications.value
})

// Methods
const markAsRead = (notificationId) => {
  const notification = notifications.value.find(n => n.id === notificationId)
  if (notification && !notification.read) {
    notification.read = true
  }
  
  // ถ้ามี actionUrl ให้นำทางไปยังหน้านั้น
  if (notification?.actionUrl) {
    // router.push(notification.actionUrl)
    showDropdown.value = false
  }
}

const markAllAsRead = () => {
  notifications.value.forEach(notification => {
    notification.read = true
  })
}

const viewAllNotifications = () => {
  // router.push('/notifications')
  showDropdown.value = false
}

const getIcon = (type) => {
  const icons = {
    task_completed: CheckCircle,
    task_assigned: Calendar,
    comment: MessageSquare,
    assignment: Calendar,
    due_date: AlertTriangle,
    member_joined: UserPlus,
    system: Settings,
    reminder: Clock,
    document: FileText
  }
  return icons[type] || Bell
}

const getIconClass = (type) => {
  const classes = {
    task_completed: 'bg-green-100 text-green-600 dark:bg-green-900/20 dark:text-green-400',
    task_assigned: 'bg-blue-100 text-blue-600 dark:bg-blue-900/20 dark:text-blue-400',
    comment: 'bg-purple-100 text-purple-600 dark:bg-purple-900/20 dark:text-purple-400',
    assignment: 'bg-blue-100 text-blue-600 dark:bg-blue-900/20 dark:text-blue-400',
    due_date: 'bg-yellow-100 text-yellow-600 dark:bg-yellow-900/20 dark:text-yellow-400',
    member_joined: 'bg-indigo-100 text-indigo-600 dark:bg-indigo-900/20 dark:text-indigo-400',
    system: 'bg-gray-100 text-gray-600 dark:bg-gray-900/20 dark:text-gray-400',
    reminder: 'bg-orange-100 text-orange-600 dark:bg-orange-900/20 dark:text-orange-400',
    document: 'bg-teal-100 text-teal-600 dark:bg-teal-900/20 dark:text-teal-400'
  }
  return classes[type] || 'bg-gray-100 text-gray-600 dark:bg-gray-900/20 dark:text-gray-400'
}

const formatTime = (date) => {
  const now = new Date()
  const diff = now.getTime() - date.getTime()
  const minutes = Math.floor(diff / (1000 * 60))
  const hours = Math.floor(diff / (1000 * 60 * 60))
  const days = Math.floor(diff / (1000 * 60 * 60 * 24))

  if (minutes < 1) {
    return 'เมื่อสักครู่'
  } else if (minutes < 60) {
    return `${minutes} นาทีที่แล้ว`
  } else if (hours < 24) {
    return `${hours} ชั่วโมงที่แล้ว`
  } else if (days < 7) {
    return `${days} วันที่แล้ว`
  } else {
    return date.toLocaleDateString('th-TH', {
      day: 'numeric',
      month: 'short',
      year: 'numeric'
    })
  }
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
.notification-button {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: 0.5rem;
  background-color: rgb(243, 244, 246);
  color: rgb(107, 114, 128);
  transition: all 0.2s;
  cursor: pointer;
  border: none;
}

.notification-button:hover {
  background-color: rgb(229, 231, 235);
  color: rgb(55, 65, 81);
}

.dark .notification-button {
  background-color: rgb(55, 65, 81);
  color: rgb(156, 163, 175);
}

.dark .notification-button:hover {
  background-color: rgb(75, 85, 99);
  color: rgb(243, 244, 246);
}

.notification-button-active {
  background-color: rgb(239, 246, 255);
  color: rgb(59, 130, 246);
}

.dark .notification-button-active {
  background-color: rgba(59, 130, 246, 0.1);
  color: rgb(96, 165, 250);
}

.notification-badge {
  position: absolute;
  top: -0.25rem;
  right: -0.25rem;
  min-width: 1.25rem;
  height: 1.25rem;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: rgb(239, 68, 68);
  color: white;
  border-radius: 9999px;
  font-size: 0.625rem;
  font-weight: 600;
  line-height: 1;
  padding: 0 0.25rem;
}

.notification-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  z-index: 50;
  margin-top: 0.5rem;
  width: 24rem;
  max-height: 32rem;
  background: white;
  border: 1px solid rgb(229, 231, 235);
  border-radius: 0.75rem;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
  overflow: hidden;
}

.dark .notification-dropdown {
  background: rgb(31, 41, 55);
  border-color: rgb(75, 85, 99);
}

.notification-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid rgb(229, 231, 235);
}

.dark .notification-header {
  border-bottom-color: rgb(75, 85, 99);
}

.notification-tabs {
  display: flex;
  border-bottom: 1px solid rgb(229, 231, 235);
}

.dark .notification-tabs {
  border-bottom-color: rgb(75, 85, 99);
}

.notification-tab {
  flex: 1;
  padding: 0.75rem 1rem;
  text-align: center;
  font-size: 0.875rem;
  color: rgb(107, 114, 128);
  background: transparent;
  border: none;
  cursor: pointer;
  transition: all 0.2s;
}

.notification-tab:hover {
  background-color: rgb(249, 250, 251);
  color: rgb(55, 65, 81);
}

.dark .notification-tab {
  color: rgb(156, 163, 175);
}

.dark .notification-tab:hover {
  background-color: rgb(55, 65, 81);
  color: rgb(243, 244, 246);
}

.notification-tab-active {
  color: rgb(59, 130, 246);
  background-color: rgb(239, 246, 255);
  border-bottom: 2px solid rgb(59, 130, 246);
}

.dark .notification-tab-active {
  color: rgb(96, 165, 250);
  background-color: rgba(59, 130, 246, 0.1);
  border-bottom-color: rgb(96, 165, 250);
}

.notification-list {
  max-height: 20rem;
  overflow-y: auto;
}

.notification-empty {
  padding: 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.notification-item {
  position: relative;
  display: flex;
  align-items: flex-start;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid rgb(243, 244, 246);
  cursor: pointer;
  transition: all 0.2s;
  gap: 0.75rem;
}

.notification-item:hover {
  background-color: rgb(249, 250, 251);
}

.dark .notification-item {
  border-bottom-color: rgb(55, 65, 81);
}

.dark .notification-item:hover {
  background-color: rgb(55, 65, 81);
}

.notification-item-unread {
  background-color: rgb(239, 246, 255);
}

.dark .notification-item-unread {
  background-color: rgba(59, 130, 246, 0.05);
}

.notification-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2rem;
  height: 2rem;
  border-radius: 0.5rem;
  flex-shrink: 0;
}

.notification-content {
  flex: 1;
  min-width: 0;
}

.notification-title {
  font-weight: 600;
  color: rgb(31, 41, 55);
  font-size: 0.875rem;
  margin-bottom: 0.25rem;
}

.dark .notification-title {
  color: rgb(243, 244, 246);
}

.notification-message {
  color: rgb(107, 114, 128);
  font-size: 0.75rem;
  line-height: 1.4;
  margin-bottom: 0.5rem;
}

.dark .notification-message {
  color: rgb(156, 163, 175);
}

.notification-meta {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 0.625rem;
  color: rgb(156, 163, 175);
}

.dark .notification-meta {
  color: rgb(107, 114, 128);
}

.notification-time {
  color: inherit;
}

.notification-action {
  color: rgb(59, 130, 246);
}

.dark .notification-action {
  color: rgb(96, 165, 250);
}

.notification-dot {
  position: absolute;
  top: 1.25rem;
  right: 1rem;
  width: 0.5rem;
  height: 0.5rem;
  background-color: rgb(59, 130, 246);
  border-radius: 9999px;
  flex-shrink: 0;
}

.notification-footer {
  border-top: 1px solid rgb(229, 231, 235);
}

.dark .notification-footer {
  border-top-color: rgb(75, 85, 99);
}
</style>