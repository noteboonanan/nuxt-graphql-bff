<template>
  <header class="bg-white dark:bg-gray-800 shadow-sm border-b border-gray-200 dark:border-gray-700 sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo และชื่อแอป -->
        <div class="flex items-center space-x-3">
          <div class="w-10 h-10 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg flex items-center justify-center">
            <CheckSquare class="w-6 h-6 text-white" />
          </div>
          <h1 class="text-xl font-bold text-gray-900 dark:text-white">
            TaskFlow Pro
          </h1>
        </div>

        <!-- Navigation Tabs -->
        <nav class="hidden md:flex space-x-1">
          <button
            v-for="tab in tabs"
            :key="tab.name"
            @click="navigateTo(tab.path)"
            class="nav-tab"
            :class="{ 'nav-tab-active': isActiveTab(tab.path) }"
          >
            <component :is="tab.icon" class="w-5 h-5" />
            <span class="ml-2">{{ tab.name }}</span>
          </button>
        </nav>

        <!-- Actions -->
        <div class="flex items-center space-x-3">
          <CreateTaskButton @create-task="handleCreateTask" />
          
          <NotificationDropdown />
          
          <button
            @click="toggleDarkMode"
            class="p-2 rounded-lg bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition-colors"
          >
            <Sun v-if="isDark" class="w-5 h-5" />
            <Moon v-else class="w-5 h-5" />
          </button>
          
          <div class="w-8 h-8 rounded-full bg-gradient-to-r from-blue-500 to-purple-600 flex items-center justify-center text-white font-semibold text-sm">
            P
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { Plus, Home, CheckSquare, FolderOpen, Users, Settings, Sun, Moon } from 'lucide-vue-next'
import CreateTaskButton from './CreateTaskButton.vue'
import NotificationDropdown from './NotificationDropdown.vue'

const router = useRouter()
const route = useRoute()
const colorMode = useColorMode()

const isDark = computed(() => colorMode.value === 'dark')

const tabs = [
  { name: 'Dashboard', icon: Home, path: '/' },
  { name: 'Tasks', icon: CheckSquare, path: '/tasks' },
  { name: 'Projects', icon: FolderOpen, path: '/projects' },
  { name: 'Members', icon: Users, path: '/members' },
  { name: 'Settings', icon: Settings, path: '/settings' },
]

const emit = defineEmits(['create-task'])

const handleCreateTask = () => {
  emit('create-task')
}

const navigateTo = (path) => {
  router.push(path)
}

const toggleDarkMode = () => {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
}

const isActiveTab = (path) => {
  if (path === '/') {
    return route.path === '/'
  }
  return route.path.startsWith(path)
}
</script>

<style scoped>
.nav-tab {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  font-size: 0.875rem;
  font-weight: 500;
  color: rgb(107, 114, 128);
  transition: all 0.2s;
  cursor: pointer;
  border: none;
  background: transparent;
}

.nav-tab:hover {
  background-color: rgb(243, 244, 246);
  color: rgb(31, 41, 55);
}

.dark .nav-tab {
  color: rgb(156, 163, 175);
}

.dark .nav-tab:hover {
  background-color: rgb(55, 65, 81);
  color: rgb(243, 244, 246);
}

.nav-tab-active {
  color: rgb(59, 130, 246);
  background-color: rgb(239, 246, 255);
}

.dark .nav-tab-active {
  color: rgb(96, 165, 250);
  background-color: rgba(59, 130, 246, 0.1);
}
</style>