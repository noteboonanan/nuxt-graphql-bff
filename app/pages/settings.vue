<template>
  <div class="space-y-8">
    <!-- Header -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900 dark:text-white">ตั้งค่าระบบ</h1>
      <p class="text-gray-600 dark:text-gray-400 mt-1">จัดการการตั้งค่าระบบและ Telegram Bot</p>
    </div>

    <!-- Settings Sections -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <!-- Telegram Bot Settings -->
      <div class="settings-card">
        <div class="settings-header">
          <div class="flex items-center space-x-3">
            <div class="p-2 bg-blue-100 dark:bg-blue-900 rounded-lg">
              <MessageSquare class="w-6 h-6 text-blue-600 dark:text-blue-400" />
            </div>
            <div>
              <h2 class="text-xl font-semibold text-gray-900 dark:text-white">Telegram Bot</h2>
              <p class="text-sm text-gray-500 dark:text-gray-400">ตั้งค่าการแจ้งเตือนผ่าน Telegram</p>
            </div>
          </div>
          <div class="flex items-center">
            <span class="text-sm text-gray-500 mr-2">สถานะ:</span>
            <span
              class="status-badge"
              :class="telegramSettings.enabled ? 'status-active' : 'status-inactive'"
            >
              {{ telegramSettings.enabled ? 'เปิดใช้งาน' : 'ปิดใช้งาน' }}
            </span>
          </div>
        </div>

        <div class="space-y-4">
          <!-- Enable/Disable Toggle -->
          <div class="flex items-center justify-between">
            <label class="setting-label">เปิดใช้งาน Telegram Bot</label>
            <button
              @click="telegramSettings.enabled = !telegramSettings.enabled"
              class="toggle-switch"
              :class="telegramSettings.enabled ? 'toggle-on' : 'toggle-off'"
            >
              <span
                class="toggle-button"
                :class="telegramSettings.enabled ? 'translate-x-6' : 'translate-x-1'"
              ></span>
            </button>
          </div>

          <!-- Bot Token -->
          <div>
            <label class="form-label">Bot Token</label>
            <div class="relative">
              <input
                v-model="telegramSettings.botToken"
                :type="showBotToken ? 'text' : 'password'"
                class="form-input pr-10"
                placeholder="ใส่ Bot Token ที่ได้จาก @BotFather"
                :disabled="!telegramSettings.enabled"
              >
              <button
                type="button"
                @click="showBotToken = !showBotToken"
                class="absolute right-3 top-1/2 transform -translate-y-1/2"
                :disabled="!telegramSettings.enabled"
              >
                <Eye v-if="!showBotToken" class="w-4 h-4 text-gray-400" />
                <EyeOff v-else class="w-4 h-4 text-gray-400" />
              </button>
            </div>
          </div>

          <!-- Chat ID -->
          <div>
            <label class="form-label">Default Chat ID</label>
            <input
              v-model="telegramSettings.defaultChatId"
              type="text"
              class="form-input"
              placeholder="เช่น -1001234567890"
              :disabled="!telegramSettings.enabled"
            >
            <p class="text-xs text-gray-500 mt-1">
              Chat ID ของกลุ่มที่จะส่งการแจ้งเตือน (เว้นว่างหากจะส่งให้แต่ละคน)
            </p>
          </div>

          <!-- Notification Events -->
          <div>
            <label class="form-label">เหตุการณ์ที่แจ้งเตือน</label>
            <div class="space-y-2">
              <label
                v-for="event in notificationEvents"
                :key="event.key"
                class="flex items-center justify-between"
              >
                <div class="flex items-center space-x-3">
                  <component :is="event.icon" class="w-4 h-4 text-gray-500" />
                  <span class="text-sm text-gray-700 dark:text-gray-300">{{ event.label }}</span>
                </div>
                <input
                  v-model="telegramSettings.notifications[event.key]"
                  type="checkbox"
                  class="rounded border-gray-300 text-blue-600 focus:ring-blue-500"
                  :disabled="!telegramSettings.enabled"
                >
              </label>
            </div>
          </div>

          <!-- Test Button -->
          <div class="pt-4 border-t border-gray-200 dark:border-gray-700">
            <button
              @click="testTelegramBot"
              :disabled="!telegramSettings.enabled || !telegramSettings.botToken"
              class="btn-secondary w-full"
            >
              <Send class="w-4 h-4 mr-2" />
              ทดสอบการส่งข้อความ
            </button>
          </div>
        </div>
      </div>

      <!-- System Settings -->
      <div class="settings-card">
        <div class="settings-header">
          <div class="flex items-center space-x-3">
            <div class="p-2 bg-purple-100 dark:bg-purple-900 rounded-lg">
              <Settings class="w-6 h-6 text-purple-600 dark:text-purple-400" />
            </div>
            <div>
              <h2 class="text-xl font-semibold text-gray-900 dark:text-white">ตั้งค่าระบบ</h2>
              <p class="text-sm text-gray-500 dark:text-gray-400">ตั้งค่าทั่วไปของระบบ</p>
            </div>
          </div>
        </div>

        <div class="space-y-4">
          <!-- Company Name -->
          <div>
            <label class="form-label">ชื่อบริษัท/องค์กร</label>
            <input
              v-model="systemSettings.companyName"
              type="text"
              class="form-input"
              placeholder="ชื่อบริษัทหรือองค์กร"
            >
          </div>

          <!-- Timezone -->
          <div>
            <label class="form-label">เขตเวลา</label>
            <select v-model="systemSettings.timezone" class="form-input">
              <option value="Asia/Bangkok">เอเชีย/กรุงเทพฯ (GMT+7)</option>
              <option value="Asia/Tokyo">เอเชีย/โตเกียว (GMT+9)</option>
              <option value="America/New_York">อเมริกา/นิวยอร์ก (GMT-5)</option>
              <option value="Europe/London">ยุโรป/ลอนดอน (GMT+0)</option>
            </select>
          </div>

          <!-- Language -->
          <div>
            <label class="form-label">ภาษา</label>
            <select v-model="systemSettings.language" class="form-input">
              <option value="th">ไทย</option>
              <option value="en">English</option>
            </select>
          </div>

          <!-- Date Format -->
          <div>
            <label class="form-label">รูปแบบวันที่</label>
            <select v-model="systemSettings.dateFormat" class="form-input">
              <option value="DD/MM/YYYY">วัน/เดือน/ปี (31/12/2025)</option>
              <option value="MM/DD/YYYY">เดือน/วัน/ปี (12/31/2025)</option>
              <option value="YYYY-MM-DD">ปี-เดือน-วัน (2025-12-31)</option>
            </select>
          </div>

          <!-- Auto Archive -->
          <div class="flex items-center justify-between">
            <div>
              <label class="setting-label">เก็บถาวรอัตโนมัติ</label>
              <p class="text-xs text-gray-500">เก็บงานที่เสร็จสิ้นแล้วอัตโนมัติ</p>
            </div>
            <button
              @click="systemSettings.autoArchive = !systemSettings.autoArchive"
              class="toggle-switch"
              :class="systemSettings.autoArchive ? 'toggle-on' : 'toggle-off'"
            >
              <span
                class="toggle-button"
                :class="systemSettings.autoArchive ? 'translate-x-6' : 'translate-x-1'"
              ></span>
            </button>
          </div>

          <!-- Archive Days -->
          <div v-if="systemSettings.autoArchive">
            <label class="form-label">เก็บถาวรหลังจาก (วัน)</label>
            <input
              v-model.number="systemSettings.archiveDays"
              type="number"
              min="1"
              max="365"
              class="form-input"
              placeholder="30"
            >
          </div>
        </div>
      </div>

      <!-- Email Settings -->
      <div class="settings-card">
        <div class="settings-header">
          <div class="flex items-center space-x-3">
            <div class="p-2 bg-green-100 dark:bg-green-900 rounded-lg">
              <Mail class="w-6 h-6 text-green-600 dark:text-green-400" />
            </div>
            <div>
              <h2 class="text-xl font-semibold text-gray-900 dark:text-white">การตั้งค่าอีเมล</h2>
              <p class="text-sm text-gray-500 dark:text-gray-400">ตั้งค่าการส่งอีเมลแจ้งเตือน</p>
            </div>
          </div>
          <div class="flex items-center">
            <span class="text-sm text-gray-500 mr-2">สถานะ:</span>
            <span
              class="status-badge"
              :class="emailSettings.enabled ? 'status-active' : 'status-inactive'"
            >
              {{ emailSettings.enabled ? 'เปิดใช้งาน' : 'ปิดใช้งาน' }}
            </span>
          </div>
        </div>

        <div class="space-y-4">
          <!-- Enable/Disable Toggle -->
          <div class="flex items-center justify-between">
            <label class="setting-label">เปิดใช้งานการส่งอีเมล</label>
            <button
              @click="emailSettings.enabled = !emailSettings.enabled"
              class="toggle-switch"
              :class="emailSettings.enabled ? 'toggle-on' : 'toggle-off'"
            >
              <span
                class="toggle-button"
                :class="emailSettings.enabled ? 'translate-x-6' : 'translate-x-1'"
              ></span>
            </button>
          </div>

          <!-- SMTP Settings -->
          <div class="grid grid-cols-1 gap-4">
            <div>
              <label class="form-label">SMTP Server</label>
              <input
                v-model="emailSettings.smtpHost"
                type="text"
                class="form-input"
                placeholder="smtp.gmail.com"
                :disabled="!emailSettings.enabled"
              >
            </div>

            <div>
              <label class="form-label">SMTP Port</label>
              <input
                v-model.number="emailSettings.smtpPort"
                type="number"
                class="form-input"
                placeholder="587"
                :disabled="!emailSettings.enabled"
              >
            </div>

            <div>
              <label class="form-label">อีเมลผู้ส่ง</label>
              <input
                v-model="emailSettings.fromEmail"
                type="email"
                class="form-input"
                placeholder="noreply@company.com"
                :disabled="!emailSettings.enabled"
              >
            </div>

            <div>
              <label class="form-label">รหัสผ่าน</label>
              <input
                v-model="emailSettings.password"
                type="password"
                class="form-input"
                placeholder="รหัสผ่านหรือ App Password"
                :disabled="!emailSettings.enabled"
              >
            </div>
          </div>

          <!-- Test Email -->
          <div class="pt-4 border-t border-gray-200 dark:border-gray-700">
            <button
              @click="testEmail"
              :disabled="!emailSettings.enabled || !emailSettings.fromEmail"
              class="btn-secondary w-full"
            >
              <Mail class="w-4 h-4 mr-2" />
              ทดสอบการส่งอีเมล
            </button>
          </div>
        </div>
      </div>

      <!-- Backup & Data -->
      <div class="settings-card">
        <div class="settings-header">
          <div class="flex items-center space-x-3">
            <div class="p-2 bg-orange-100 dark:bg-orange-900 rounded-lg">
              <Database class="w-6 h-6 text-orange-600 dark:text-orange-400" />
            </div>
            <div>
              <h2 class="text-xl font-semibold text-gray-900 dark:text-white">ข้อมูลและการสำรองข้อมูล</h2>
              <p class="text-sm text-gray-500 dark:text-gray-400">จัดการข้อมูลและการสำรองข้อมูล</p>
            </div>
          </div>
        </div>

        <div class="space-y-4">
          <!-- Auto Backup -->
          <div class="flex items-center justify-between">
            <div>
              <label class="setting-label">สำรองข้อมูลอัตโนมัติ</label>
              <p class="text-xs text-gray-500">สำรองข้อมูลทุกสัปดาห์</p>
            </div>
            <button
              @click="backupSettings.autoBackup = !backupSettings.autoBackup"
              class="toggle-switch"
              :class="backupSettings.autoBackup ? 'toggle-on' : 'toggle-off'"
            >
              <span
                class="toggle-button"
                :class="backupSettings.autoBackup ? 'translate-x-6' : 'translate-x-1'"
              ></span>
            </button>
          </div>

          <!-- Last Backup -->
          <div class="flex items-center justify-between text-sm">
            <span class="text-gray-600 dark:text-gray-400">การสำรองครั้งล่าสุด:</span>
            <span class="font-medium">{{ backupSettings.lastBackup || 'ไม่เคยสำรอง' }}</span>
          </div>

          <!-- Manual Actions -->
          <div class="grid grid-cols-1 gap-2 pt-4 border-t border-gray-200 dark:border-gray-700">
            <button @click="exportData" class="btn-secondary">
              <Download class="w-4 h-4 mr-2" />
              ส่งออกข้อมูล
            </button>
            <button @click="backupNow" class="btn-secondary">
              <Shield class="w-4 h-4 mr-2" />
              สำรองข้อมูลเดี๋ยวนี้
            </button>
            <button @click="clearOldData" class="btn-danger">
              <Trash2 class="w-4 h-4 mr-2" />
              ลบข้อมูลเก่า
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Save Button -->
    <div class="flex justify-end space-x-3">
      <button @click="resetSettings" class="btn-secondary">
        รีเซ็ตการตั้งค่า
      </button>
      <button @click="saveSettings" class="btn-primary">
        <Save class="w-4 h-4 mr-2" />
        บันทึกการตั้งค่า
      </button>
    </div>
  </div>
</template>

<script setup>
import { 
  MessageSquare, 
  Settings, 
  Mail, 
  Database, 
  Eye, 
  EyeOff, 
  Send, 
  Save, 
  Download, 
  Shield, 
  Trash2,
  Plus,
  UserCheck,
  CheckCircle,
  AlertTriangle
} from 'lucide-vue-next'

// State
const showBotToken = ref(false)

// Telegram Settings
const telegramSettings = reactive({
  enabled: false,
  botToken: '',
  defaultChatId: '',
  notifications: {
    taskCreated: true,
    taskAssigned: true,
    taskCompleted: false,
    taskOverdue: true,
    projectCreated: false,
    memberAdded: false
  }
})

// System Settings
const systemSettings = reactive({
  companyName: 'TaskFlow Inc.',
  timezone: 'Asia/Bangkok',
  language: 'th',
  dateFormat: 'DD/MM/YYYY',
  autoArchive: true,
  archiveDays: 30
})

// Email Settings
const emailSettings = reactive({
  enabled: false,
  smtpHost: '',
  smtpPort: 587,
  fromEmail: '',
  password: ''
})

// Backup Settings
const backupSettings = reactive({
  autoBackup: true,
  lastBackup: '6 ต.ค. 2025 14:30'
})

// Notification Events
const notificationEvents = [
  { key: 'taskCreated', label: 'เมื่อสร้างงานใหม่', icon: Plus },
  { key: 'taskAssigned', label: 'เมื่อมอบหมายงาน', icon: UserCheck },
  { key: 'taskCompleted', label: 'เมื่องานเสร็จสิ้น', icon: CheckCircle },
  { key: 'taskOverdue', label: 'เมื่องานเกินกำหนด', icon: AlertTriangle },
  { key: 'projectCreated', label: 'เมื่อสร้างโปรเจคใหม่', icon: Plus },
  { key: 'memberAdded', label: 'เมื่อเพิ่มสมาชิกใหม่', icon: UserCheck }
]

// Methods
const testTelegramBot = async () => {
  if (!telegramSettings.botToken) return
  
  try {
    // Simulate API call to test Telegram bot
    await new Promise(resolve => setTimeout(resolve, 1000))
    alert('ทดสอบส่งข้อความสำเร็จ! ✅')
  } catch (error) {
    alert('ไม่สามารถส่งข้อความได้ ❌')
  }
}

const testEmail = async () => {
  if (!emailSettings.fromEmail) return
  
  try {
    // Simulate API call to test email
    await new Promise(resolve => setTimeout(resolve, 1000))
    alert('ทดสอบส่งอีเมลสำเร็จ! ✅')
  } catch (error) {
    alert('ไม่สามารถส่งอีเมลได้ ❌')
  }
}

const exportData = () => {
  // Simulate data export
  alert('กำลังส่งออกข้อมูล...')
}

const backupNow = () => {
  // Simulate backup
  backupSettings.lastBackup = new Date().toLocaleString('th-TH')
  alert('สำรองข้อมูลเสร็จสิ้น! ✅')
}

const clearOldData = () => {
  if (confirm('คุณต้องการลบข้อมูลเก่าหรือไม่? การดำเนินการนี้ไม่สามารถยกเลิกได้')) {
    alert('ลบข้อมูลเก่าเสร็จสิ้น!')
  }
}

const saveSettings = () => {
  // Simulate saving settings
  alert('บันทึกการตั้งค่าเสร็จสิ้น! ✅')
}

const resetSettings = () => {
  if (confirm('คุณต้องการรีเซ็ตการตั้งค่าทั้งหมดหรือไม่?')) {
    // Reset to default values
    Object.assign(telegramSettings, {
      enabled: false,
      botToken: '',
      defaultChatId: '',
      notifications: {
        taskCreated: true,
        taskAssigned: true,
        taskCompleted: false,
        taskOverdue: true,
        projectCreated: false,
        memberAdded: false
      }
    })
    
    Object.assign(systemSettings, {
      companyName: 'TaskFlow Inc.',
      timezone: 'Asia/Bangkok',
      language: 'th',
      dateFormat: 'DD/MM/YYYY',
      autoArchive: true,
      archiveDays: 30
    })
    
    Object.assign(emailSettings, {
      enabled: false,
      smtpHost: '',
      smtpPort: 587,
      fromEmail: '',
      password: ''
    })
    
    alert('รีเซ็ตการตั้งค่าเสร็จสิ้น!')
  }
}

// Page meta
definePageMeta({
  layout: 'default'
})
</script>

<style scoped>
.settings-card {
  @apply bg-white dark:bg-gray-800 rounded-xl p-6 shadow-sm border border-gray-200 dark:border-gray-700;
}

.settings-header {
  @apply flex items-center justify-between mb-6 pb-4 border-b border-gray-200 dark:border-gray-700;
}

.form-label {
  @apply block text-sm font-medium text-gray-700 dark:text-gray-300 mb-2;
}

.form-input {
  @apply w-full px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors disabled:opacity-50 disabled:cursor-not-allowed;
}

.setting-label {
  @apply text-sm font-medium text-gray-700 dark:text-gray-300;
}

.toggle-switch {
  @apply relative inline-flex w-11 h-6 rounded-full transition-colors ease-in-out duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2;
}

.toggle-on {
  @apply bg-blue-600;
}

.toggle-off {
  @apply bg-gray-200 dark:bg-gray-600;
}

.toggle-button {
  @apply inline-block w-4 h-4 rounded-full bg-white transform transition ease-in-out duration-200;
}

.status-badge {
  @apply px-2 py-1 text-xs font-medium rounded-full;
}

.status-active {
  @apply bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200;
}

.status-inactive {
  @apply bg-gray-100 text-gray-800 dark:bg-gray-700 dark:text-gray-200;
}

.btn-primary {
  @apply bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-4 py-2 rounded-lg font-medium transition-all duration-200 flex items-center justify-center;
}

.btn-secondary {
  @apply bg-gray-200 dark:bg-gray-700 text-gray-800 dark:text-gray-200 px-4 py-2 rounded-lg font-medium hover:bg-gray-300 dark:hover:bg-gray-600 transition-colors flex items-center justify-center;
}

.btn-danger {
  @apply bg-red-100 dark:bg-red-900 text-red-800 dark:text-red-200 px-4 py-2 rounded-lg font-medium hover:bg-red-200 dark:hover:bg-red-800 transition-colors flex items-center justify-center;
}
</style>