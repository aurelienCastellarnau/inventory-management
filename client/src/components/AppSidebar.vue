<template>
  <aside id="app-sidebar" class="sidebar" :class="{ collapsed, open }">
    <div class="brand">
      <span class="brand-mark" aria-hidden="true">{{ t('nav.companyName').charAt(0) }}</span>
      <div v-if="!collapsed" class="brand-text">
        <h1>{{ t('nav.companyName') }}</h1>
        <span>{{ t('nav.subtitle') }}</span>
      </div>
    </div>

    <nav class="nav" :aria-label="t('nav.mainNavigation')">
      <router-link
        v-for="item in navItems"
        :key="item.to"
        :to="item.to"
        class="nav-link"
        active-class="active"
        :title="collapsed ? t(item.label) : undefined"
        :aria-label="collapsed ? t(item.label) : undefined"
        @click="$emit('navigate')"
      >
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path :d="item.icon" />
        </svg>
        <span v-if="!collapsed">{{ t(item.label) }}</span>
      </router-link>
    </nav>

    <button
      type="button"
      class="collapse-toggle"
      :aria-label="toggleLabel"
      :aria-expanded="!collapsed"
      :title="collapsed ? toggleLabel : undefined"
      @click="$emit('toggle-collapse')"
    >
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path :d="collapsed ? 'M9 6l6 6-6 6' : 'M15 6l-6 6 6 6'" />
      </svg>
      <span v-if="!collapsed">{{ toggleLabel }}</span>
    </button>

    <div class="sidebar-footer">
      <LanguageSwitcher :collapsed="collapsed" />
      <ProfileMenu
        :collapsed="collapsed"
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<script setup>
import { computed } from 'vue'
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

const props = defineProps({
  collapsed: { type: Boolean, default: false },
  open: { type: Boolean, default: false }
})
defineEmits(['navigate', 'toggle-collapse', 'show-profile-details', 'show-tasks'])

const { t } = useI18n()

const toggleLabel = computed(() => t(props.collapsed ? 'nav.expandSidebar' : 'nav.collapseSidebar'))

const navItems = [
  { to: '/', label: 'nav.overview', icon: 'M4 4h7v7H4zM13 4h7v7h-7zM4 13h7v7H4zM13 13h7v7h-7z' },
  { to: '/inventory', label: 'nav.inventory', icon: 'M21 8l-9-5-9 5v8l9 5 9-5zM3 8l9 5 9-5M12 13v8' },
  { to: '/orders', label: 'nav.orders', icon: 'M9 4H6v17h12V4h-3M9 3h6v3H9zM9 11h6M9 15h6' },
  { to: '/restocking', label: 'nav.restocking', icon: 'M20 11a8 8 0 0 0-14-5L4 8M4 3v5h5M4 13a8 8 0 0 0 14 5l2-2M20 21v-5h-5' },
  { to: '/spending', label: 'nav.finance', icon: 'M12 3v18M17 7c-1-1.500-3-2-5-2-3 0-5 1.500-5 3.500s2 3 5 3.500 5 1.500 5 3.500-2 3.500-5 3.500c-2 0-4-.500-5-2' },
  { to: '/demand', label: 'nav.demandForecast', icon: 'M3 17l6-6 4 4 8-8M15 7h6v6' },
  { to: '/reports', label: 'nav.reports', icon: 'M4 21h16M7 17v-6M12 17V5M17 17v-9' }
]
</script>

<style scoped>
.sidebar {
  position: fixed;
  inset: 0 auto 0 0;
  width: var(--sidebar-width);
  display: flex;
  flex-direction: column;
  background: var(--surface);
  border-right: 1px solid var(--line);
  z-index: 200;
}

.sidebar.collapsed { width: var(--rail-width); }

.brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-5) var(--space-4);
}

.collapsed .brand { justify-content: center; }

.brand-mark {
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  display: grid;
  place-items: center;
  border-radius: 6px;
  background: var(--accent);
  color: var(--ink);
  font-weight: 600;
  font-size: 18px;
}

.brand h1 { font-size: 14px; font-weight: 600; line-height: 1.3; }
.brand-text span { display: block; font-size: 12px; line-height: 1.3; color: var(--ink-2); }

.nav {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-2) var(--space-3);
}

.nav-link,
.collapse-toggle {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  min-height: 40px;
  flex-shrink: 0;
  padding: 0 var(--space-3);
  border-radius: 6px;
  color: var(--ink-2);
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
}

.nav-link:hover,
.collapse-toggle:hover { background: var(--surface-2); color: var(--ink); }

.nav-link.active {
  background: var(--accent-tint);
  color: var(--ink);
  font-weight: 600;
}

.nav-link.active::before {
  content: '';
  position: absolute;
  inset: 0 auto 0 0;
  width: 4px;
  border-radius: 6px 0 0 6px;
  background: var(--accent);
}

svg { width: 20px; height: 20px; flex-shrink: 0; }

.collapse-toggle {
  margin: 0 var(--space-3) var(--space-2);
  background: none;
  border: none;
  font-family: inherit;
  cursor: pointer;
}

.collapsed .nav-link,
.collapsed .collapse-toggle { justify-content: center; padding: 0; }

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--line);
}

@media (max-width: 1023px) {
  .sidebar {
    transform: translateX(-100%);
    visibility: hidden;
    transition: transform 0.2s ease, visibility 0.2s;
  }

  .sidebar.open { transform: none; visibility: visible; box-shadow: var(--shadow-float); }

  .collapse-toggle { display: none; }
}
</style>
