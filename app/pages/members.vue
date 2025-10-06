<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="flex items-center justify-between">
      <div>
        <h1 class="text-3xl font-bold text-gray-900 dark:text-white">จัดการสมาชิก</h1>
        <p class="text-gray-600 dark:text-gray-400 mt-1">เพิ่ม แก้ไข และจัดการสมาชิกในทีม</p>
      </div>
      <button
        @click="showCreateModal = true"
        class="btn-primary flex items-center space-x-2"
      >
        <UserPlus class="w-4 h-4" />
        <span>เพิ่มสมาชิกใหม่</span>
      </button>
    </div>

    <!-- Search and Filter -->
    <div class="flex flex-col sm:flex-row gap-4">
      <div class="flex-1 relative">
        <Search class="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 w-4 h-4" />
        <input
          v-model="searchQuery"
          type="text"
          placeholder="ค้นหาสมาชิก..."
          class="pl-10 pr-4 py-2 w-full border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        >
      </div>
      <select
        v-model="selectedRole"
        class="px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-blue-500 focus:border-transparent"
      >
        <option value="">ทุกบทบาท</option>
        <option value="admin">ผู้ดูแลระบบ</option>
        <option value="manager">ผู้จัดการ</option>
        <option value="developer">นักพัฒนา</option>
        <option value="designer">นักออกแบบ</option>
        <option value="tester">นักทดสอบ</option>
      </select>
    </div>

    <!-- Members Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div
        v-for="member in filteredMembers"
        :key="member.id"
        class="member-card group"
      >
        <!-- Member Avatar and Status -->
        <div class="flex items-center space-x-4 mb-4">
          <div class="relative">
            <div
              v-if="member.avatar"
              class="w-12 h-12 rounded-full bg-cover bg-center"
              :style="{ backgroundImage: `url(${member.avatar})` }"
            ></div>
            <div
              v-else
              class="w-12 h-12 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white font-bold text-lg"
            >
              {{ getInitials(member.name) }}
            </div>
            <!-- Online Status -->
            <div
              class="absolute -bottom-0.5 -right-0.5 w-4 h-4 rounded-full border-2 border-white dark:border-gray-800"
              :class="member.isOnline ? 'bg-green-500' : 'bg-gray-400'"
            ></div>
          </div>
          
          <div class="flex-1">
            <h3 class="font-semibold text-gray-900 dark:text-white">{{ member.name }}</h3>
            <p class="text-sm text-gray-500 dark:text-gray-400">{{ member.email }}</p>
          </div>

          <!-- Actions -->
          <div class="flex items-center space-x-1 opacity-0 group-hover:opacity-100 transition-opacity">
            <button
              @click="editMember(member)"
              class="action-btn text-blue-600"
              title="แก้ไข"
            >
              <Edit2 class="w-4 h-4" />
            </button>
            <button
              @click="deleteMember(member.id)"
              class="action-btn text-red-600"
              title="ลบ"
            >
              <Trash2 class="w-4 h-4" />
            </button>
          </div>
        </div>

        <!-- Role and Department -->
        <div class="flex items-center justify-between mb-3">
          <span
            class="role-badge"
            :class="getRoleClass(member.role)"
          >
            {{ getRoleText(member.role) }}
          </span>
          <span class="text-xs text-gray-500 dark:text-gray-400">
            {{ member.department || 'ไม่ระบุแผนก' }}
          </span>
        </div>

        <!-- Contact Info -->
        <div class="space-y-2 mb-4">
          <div v-if="member.phone" class="flex items-center space-x-2 text-sm text-gray-600 dark:text-gray-400">
            <Phone class="w-4 h-4" />
            <span>{{ member.phone }}</span>
          </div>
          <div v-if="member.telegramId" class="flex items-center space-x-2 text-sm text-gray-600 dark:text-gray-400">
            <MessageCircle class="w-4 h-4" />
            <span>{{ member.telegramId }}</span>
          </div>
        </div>

        <!-- Skills -->
        <div class="mb-4">
          <div class="flex flex-wrap gap-1">
            <span
              v-for="skill in member.skills?.slice(0, 3)"
              :key="skill"
              class="skill-tag"
            >
              {{ skill }}
            </span>
            <span
              v-if="member.skills?.length > 3"
              class="skill-tag-more"
            >
              +{{ member.skills.length - 3 }}
            </span>
          </div>
        </div>

        <!-- Tasks Stats -->
        <div class="grid grid-cols-3 gap-2 text-center pt-3 border-t border-gray-200 dark:border-gray-700">
          <div>
            <div class="text-lg font-bold text-gray-900 dark:text-white">{{ member.activeTasks || 0 }}</div>
            <div class="text-xs text-gray-500 dark:text-gray-400">งานที่ทำ</div>
          </div>
          <div>
            <div class="text-lg font-bold text-green-600">{{ member.completedTasks || 0 }}</div>
            <div class="text-xs text-gray-500 dark:text-gray-400">เสร็จสิ้น</div>
          </div>
          <div>
            <div class="text-lg font-bold text-blue-600">{{ member.projectsCount || 0 }}</div>
            <div class="text-xs text-gray-500 dark:text-gray-400">โปรเจค</div>
          </div>
        </div>

        <!-- Join Date -->
        <div class="mt-3 pt-3 border-t border-gray-200 dark:border-gray-700">
          <div class="flex items-center justify-between text-xs text-gray-500 dark:text-gray-400">
            <span>เข้าร่วมเมื่อ: {{ formatDate(member.joinedAt) }}</span>
            <div class="flex items-center space-x-1">
              <Calendar class="w-3 h-3" />
              <span>{{ member.lastActive ? formatDate(member.lastActive) : 'ไม่ทราบ' }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-if="filteredMembers.length === 0" class="col-span-full">
        <div class="text-center py-12">
          <Users class="w-16 h-16 text-gray-300 dark:text-gray-600 mx-auto mb-4" />
          <h3 class="text-lg font-medium text-gray-900 dark:text-white mb-2">
            {{ members.length === 0 ? 'ยังไม่มีสมาชิก' : 'ไม่พบสมาชิกที่ค้นหา' }}
          </h3>
          <p class="text-gray-500 dark:text-gray-400 mb-4">
            {{ members.length === 0 ? 'เริ่มต้นเพิ่มสมาชิกคนแรกในทีม' : 'ลองเปลี่ยนคำค้นหาหรือตัวกรอง' }}
          </p>
          <button
            v-if="members.length === 0"
            @click="showCreateModal = true"
            class="btn-primary"
          >
            เพิ่มสมาชิกใหม่
          </button>
        </div>
      </div>
    </div>

    <!-- Create/Edit Member Modal -->
    <MemberModal
      v-if="showCreateModal"
      :member="editingMember"
      @close="closeModal"
      @save="saveMember"
    />
  </div>
</template>

<script setup>
import { UserPlus, Search, Edit2, Trash2, Phone, MessageCircle, Calendar, Users } from 'lucide-vue-next'

// State
const showCreateModal = ref(false)
const editingMember = ref(null)
const searchQuery = ref('')
const selectedRole = ref('')

// Sample members data
const members = ref([
  {
    id: 1,
    name: 'สมชาย ใจดี',
    email: 'somchai@example.com',
    phone: '081-234-5678',
    telegramId: '@somchai_dev',
    role: 'admin',
    department: 'IT',
    isOnline: true,
    skills: ['Vue.js', 'Node.js', 'MongoDB', 'Docker'],
    activeTasks: 5,
    completedTasks: 23,
    projectsCount: 3,
    joinedAt: '2025-01-15',
    lastActive: '2025-10-06'
  },
  {
    id: 2,
    name: 'สุชาดา มีความสุข',
    email: 'suchada@example.com',
    phone: '081-345-6789',
    telegramId: '@suchada_designer',
    role: 'designer',
    department: 'Design',
    isOnline: false,
    skills: ['Figma', 'Photoshop', 'Illustrator'],
    activeTasks: 3,
    completedTasks: 18,
    projectsCount: 2,
    joinedAt: '2025-02-01',
    lastActive: '2025-10-05'
  },
  {
    id: 3,
    name: 'วิชัย สมใจ',
    email: 'wichai@example.com',
    phone: '081-456-7890',
    telegramId: '@wichai_dev',
    role: 'developer',
    department: 'IT',
    isOnline: true,
    skills: ['React', 'Python', 'PostgreSQL'],
    activeTasks: 4,
    completedTasks: 15,
    projectsCount: 2,
    joinedAt: '2025-03-10',
    lastActive: '2025-10-06'
  },
  {
    id: 4,
    name: 'นิรันดร์ ยิ้มแย้ม',
    email: 'niran@example.com',
    phone: '081-567-8901',
    telegramId: '@niran_manager',
    role: 'manager',
    department: 'Operations',
    isOnline: false,
    skills: ['Project Management', 'Agile', 'Scrum'],
    activeTasks: 2,
    completedTasks: 31,
    projectsCount: 4,
    joinedAt: '2024-12-01',
    lastActive: '2025-10-04'
  }
])

// Computed properties
const filteredMembers = computed(() => {
  return members.value.filter(member => {
    const matchesSearch = !searchQuery.value || 
      member.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      member.email.toLowerCase().includes(searchQuery.value.toLowerCase())
    
    const matchesRole = !selectedRole.value || member.role === selectedRole.value
    
    return matchesSearch && matchesRole
  })
})

// Methods
const getInitials = (name) => {
  return name.split(' ').map(n => n[0]).join('').toUpperCase()
}

const getRoleText = (role) => {
  const roleMap = {
    admin: 'ผู้ดูแลระบบ',
    manager: 'ผู้จัดการ',
    developer: 'นักพัฒนา',
    designer: 'นักออกแบบ',
    tester: 'นักทดสอบ'
  }
  return roleMap[role] || role
}

const getRoleClass = (role) => {
  const classMap = {
    admin: 'bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200',
    manager: 'bg-purple-100 text-purple-800 dark:bg-purple-900 dark:text-purple-200',
    developer: 'bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200',
    designer: 'bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200',
    tester: 'bg-yellow-100 text-yellow-800 dark:bg-yellow-900 dark:text-yellow-200'
  }
  return classMap[role] || 'bg-gray-100 text-gray-800 dark:bg-gray-900 dark:text-gray-200'
}

const formatDate = (dateString) => {
  const date = new Date(dateString)
  return date.toLocaleDateString('th-TH', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const editMember = (member) => {
  editingMember.value = { ...member }
  showCreateModal.value = true
}

const deleteMember = (memberId) => {
  if (confirm('คุณต้องการลบสมาชิกคนนี้หรือไม่?')) {
    const index = members.value.findIndex(m => m.id === memberId)
    if (index !== -1) {
      members.value.splice(index, 1)
    }
  }
}

const closeModal = () => {
  showCreateModal.value = false
  editingMember.value = null
}

const saveMember = (memberData) => {
  if (editingMember.value) {
    // Edit existing member
    const index = members.value.findIndex(m => m.id === editingMember.value.id)
    if (index !== -1) {
      members.value[index] = { ...memberData, id: editingMember.value.id }
    }
  } else {
    // Create new member
    const newMember = {
      ...memberData,
      id: Date.now(),
      isOnline: false,
      activeTasks: 0,
      completedTasks: 0,
      projectsCount: 0,
      joinedAt: new Date().toISOString().split('T')[0],
      lastActive: null
    }
    members.value.push(newMember)
  }
  closeModal()
}

// Page meta
definePageMeta({
  layout: 'default'
})
</script>

<style scoped>
.member-card {
  @apply bg-white dark:bg-gray-800 rounded-xl p-6 shadow-sm border border-gray-200 dark:border-gray-700 hover:shadow-md transition-all duration-200;
}

.action-btn {
  @apply p-1.5 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors;
}

.role-badge {
  @apply px-2 py-1 text-xs font-medium rounded-full;
}

.skill-tag {
  @apply px-2 py-1 text-xs bg-blue-100 text-blue-800 rounded-full dark:bg-blue-900 dark:text-blue-200;
}

.skill-tag-more {
  @apply px-2 py-1 text-xs bg-gray-100 text-gray-600 rounded-full dark:bg-gray-700 dark:text-gray-400;
}

.btn-primary {
  @apply bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-4 py-2 rounded-lg font-medium transition-all duration-200 transform hover:scale-105 shadow-md hover:shadow-lg;
}
</style>