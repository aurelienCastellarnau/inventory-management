<template>
  <div class="app" :class="{ 'is-railed': railed }">
    <AppSidebar
      :collapsed="railed"
      :open="menuOpen"
      @navigate="menuOpen = false"
      @toggle-collapse="toggleCollapsed"
      @show-profile-details="openProfileDetails"
      @show-tasks="openTasks"
    />
    <div v-if="menuOpen" class="sidebar-backdrop" @click="menuOpen = false"></div>

    <div class="app-content">
      <div class="mobile-bar">
        <button
          type="button"
          class="menu-button"
          :aria-label="t('nav.openMenu')"
          :aria-expanded="menuOpen"
          aria-controls="app-sidebar"
          @click="menuOpen = true"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" aria-hidden="true">
            <path d="M4 7h16M4 12h16M4 17h16" />
          </svg>
        </button>
        <strong>{{ t('nav.companyName') }}</strong>
      </div>
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import AppSidebar from './components/AppSidebar.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    AppSidebar,
    ProfileDetailsModal,
    TasksModal
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Sidebar: the icon rail applies on desktop only, below 1024px it is an overlay
    const COLLAPSE_KEY = 'app-sidebar-collapsed'
    const desktopQuery = window.matchMedia('(min-width: 1024px)')
    const isDesktop = ref(desktopQuery.matches)
    const collapsed = ref(localStorage.getItem(COLLAPSE_KEY) === 'true')
    const menuOpen = ref(false)
    const railed = computed(() => collapsed.value && isDesktop.value)

    const toggleCollapsed = () => {
      collapsed.value = !collapsed.value
      localStorage.setItem(COLLAPSE_KEY, String(collapsed.value))
    }

    const openProfileDetails = () => {
      menuOpen.value = false
      showProfileDetails.value = true
    }

    const openTasks = () => {
      menuOpen.value = false
      showTasks.value = true
    }

    const handleViewportChange = (event) => {
      isDesktop.value = event.matches
      menuOpen.value = false
    }

    const handleKeydown = (event) => {
      if (event.key === 'Escape') menuOpen.value = false
    }

    onMounted(() => {
      desktopQuery.addEventListener('change', handleViewportChange)
      window.addEventListener('keydown', handleKeydown)
    })

    onUnmounted(() => {
      desktopQuery.removeEventListener('change', handleViewportChange)
      window.removeEventListener('keydown', handleKeydown)
    })

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      railed,
      menuOpen,
      toggleCollapsed,
      openProfileDetails,
      openTasks,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
:root {
  --ink: #151f27;
  --ink-2: #586674;
  --ink-3: #8d99a5;
  --line: #e4e8ec;
  --line-strong: #c5ccd3;
  --surface: #ffffff;
  --surface-2: #f5f7f8;
  --accent: #00d54b;
  --accent-tint: rgb(0 213 75 / 0.12);
  --overlay: rgb(21 31 39 / 0.5);
  --success: #047857;
  --success-tint: #d1fae5;
  --info: #2563eb;
  --info-tint: #dbeafe;
  --warning: #b45309;
  --warning-tint: #fef3c7;
  --danger: #dc2626;
  --danger-tint: #fee2e2;
  --chart-extra: #7c3aed;
  --shadow-float: 0 16px 32px rgb(0 0 0 / 0.12);
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --sidebar-width: 248px;
  --rail-width: 72px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  background: var(--surface);
  color: var(--ink);
  font-size: 14px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

:focus-visible {
  outline: 2px solid var(--ink);
  outline-offset: 2px;
}

.app { min-height: 100vh; }

.app-content {
  margin-left: var(--sidebar-width);
  min-width: 0;
}

.is-railed .app-content { margin-left: var(--rail-width); }

.main-content {
  max-width: 1600px;
  margin: 0 auto;
  padding: var(--space-6);
}

.mobile-bar { display: none; }

.sidebar-backdrop {
  position: fixed;
  inset: 0;
  background: var(--overlay);
  z-index: 150;
}

@media (max-width: 1023px) {
  .app-content { margin-left: 0; }
  .main-content { padding: var(--space-4); }

  .mobile-bar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    height: 56px;
    padding: 0 var(--space-4);
    background: var(--surface);
    border-bottom: 1px solid var(--line);
    position: sticky;
    top: 0;
    z-index: 95;
  }

  .menu-button {
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 6px;
    color: var(--ink);
    cursor: pointer;
  }

  .menu-button svg { width: 20px; height: 20px; }
}

.page-header { margin-bottom: var(--space-5); }

.page-header h2 {
  font-size: 32px;
  font-weight: 600;
  line-height: 1.2;
  letter-spacing: -0.01em;
}

.page-header h2::before {
  content: '';
  display: block;
  width: 48px;
  height: 6px;
  margin-bottom: var(--space-3);
  background: var(--accent);
}

.page-header p {
  margin-top: var(--space-1);
  color: var(--ink-2);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--space-5);
  margin-bottom: var(--space-5);
}

@media (max-width: 1365px) {
  .stats-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

.stat-card {
  background: var(--surface);
  padding: var(--space-5);
  border-radius: 6px;
  border: 1px solid var(--line);
}

/* Accent tick marks neutral tiles; status tiles use their status color instead */
.stat-card::before,
.kpi-card::before {
  content: '';
  display: block;
  width: 24px;
  height: 4px;
  margin-bottom: var(--space-3);
  background: var(--accent);
}

.stat-card.success::before { background: var(--success); }
.stat-card.info::before { background: var(--info); }
.stat-card.warning::before { background: var(--warning); }
.stat-card.danger::before { background: var(--danger); }

.stat-label {
  color: var(--ink-2);
  font-size: 11px;
  font-weight: 600;
  line-height: 1.3;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: 30px;
  font-weight: 600;
  line-height: 1.2;
  font-variant-numeric: tabular-nums;
}

.card {
  background: var(--surface);
  border-radius: 6px;
  padding: var(--space-5);
  border: 1px solid var(--line);
  margin-bottom: var(--space-5);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-3);
  border-bottom: 1px solid var(--line);
}

.card-title {
  font-size: 18px;
  font-weight: 600;
}

.table-container { overflow-x: auto; }

table {
  width: 100%;
  border-collapse: collapse;
}

thead { background: var(--surface-2); }

th {
  text-align: left;
  padding: var(--space-3);
  font-weight: 600;
  color: var(--ink-2);
  font-size: 11px;
  line-height: 1.3;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

td {
  padding: var(--space-3);
  border-top: 1px solid var(--line);
  font-size: 14px;
}

th.num,
td.num {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

td.num,
td.nowrap { white-space: nowrap; }

tbody tr:hover { background: var(--surface-2); }

.badge {
  display: inline-block;
  padding: var(--space-1) var(--space-2);
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  white-space: nowrap;
}

.badge.success,
.badge.increasing { background: var(--success-tint); color: #065f46; }
.badge.warning,
.badge.medium { background: var(--warning-tint); color: #92400e; }
.badge.danger,
.badge.high,
.badge.decreasing { background: var(--danger-tint); color: #991b1b; }
.badge.info,
.badge.low,
.badge.stable { background: var(--info-tint); color: #1e40af; }

.loading {
  text-align: center;
  padding: var(--space-7);
  color: var(--ink-2);
}

.error {
  background: var(--danger-tint);
  border: 1px solid var(--danger);
  color: #991b1b;
  padding: var(--space-4);
  border-radius: 6px;
  margin: var(--space-4) 0;
}
</style>
