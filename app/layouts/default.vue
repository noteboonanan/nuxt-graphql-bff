<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-purple-50 dark:from-gray-900 dark:via-gray-800 dark:to-gray-900">
    <TheHeader @create-task="handleCreateTask" />
    <main class="container mx-auto px-4 py-8">
      <slot />
    </main>
    
    <!-- Global Task Creation Modal -->
    <TaskModal
      v-if="showGlobalTaskModal"
      @close="showGlobalTaskModal = false"
      @save="handleTaskSave"
    />
  </div>
</template>

<script setup>
// State for global task modal
const showGlobalTaskModal = ref(false)

// Handle create task from header
const handleCreateTask = () => {
  showGlobalTaskModal.value = true
}

// Handle task save
const handleTaskSave = (taskData) => {
  // In a real app, this would save to a store or API
  console.log('New task created:', taskData)
  
  // You could emit an event here to notify other components
  // or use a global state management solution like Pinia
  
  showGlobalTaskModal.value = false
  
  // Optional: Show success notification
  // navigateTo('/tasks') // Navigate to tasks page if not already there
}

// กำหนด layout เป็น default
definePageMeta({
  layout: false
})
</script>