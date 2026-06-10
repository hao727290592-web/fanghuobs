<template>
  <aside class="left-sidebar" aria-label="左侧导航">
    <nav class="sidebar-nav">
      <button
        v-for="item in items"
        :key="item.key"
        class="sidebar-item"
        :class="{ active: activeItem === item.key }"
        :aria-label="item.key"
        :aria-pressed="activeItem === item.key"
        @click="handleClick(item.key)"
      >
        <span class="sidebar-icon">
          <svg width="16" height="14" viewBox="0 0 16 14" fill="none">
            <path d="M3.875,0 C3.383,0.018 2.973,0.191 2.645,0.52 C2.316,0.848 2.143,1.258 2.125,1.75 L2.125,9.625 C2.143,10.117 2.316,10.527 2.645,10.855 C2.973,11.184 3.383,11.357 3.875,11.375 L8.688,11.375 L8.387,12.25 L6.5,12.25 C6.245,12.25 6.035,12.332 5.871,12.496 C5.707,12.66 5.625,12.87 5.625,13.125 C5.625,13.38 5.707,13.59 5.871,13.754 C6.035,13.918 6.245,14 6.5,14 L13.5,14 C13.755,14 13.965,13.918 14.129,13.754 C14.293,13.59 14.375,13.38 14.375,13.125 C14.375,12.87 14.293,12.66 14.129,12.496 C13.965,12.332 13.755,12.25 13.5,12.25 L11.613,12.25 L11.313,11.375 L16.125,11.375 C16.617,11.357 17.027,11.184 17.355,10.855 C17.684,10.527 17.857,10.117 17.875,9.625 L17.875,1.75 C17.857,1.258 17.684,0.848 17.355,0.52 C17.027,0.191 16.617,0.018 16.125,0 L3.875,0 Z M16.125,1.75 L16.125,7.875 L3.875,7.875 L3.875,1.75 L16.125,1.75 Z" :fill="activeItem === item.key ? activeColor : inactiveColor"/>
          </svg>
        </span>
        <span class="sidebar-text">{{ item.key }}</span>
        <svg v-if="item.key === '地图视图'" class="sidebar-arrow" width="6" height="11" viewBox="0 0 6 11" fill="none">
          <path d="M5.789,4.711 C5.93,4.867 6,5.047 6,5.25 C6,5.453 5.93,5.633 5.789,5.789 L1.289,10.289 C1.133,10.43 0.953,10.5 0.75,10.5 C0.547,10.5 0.367,10.43 0.211,10.289 C0.07,10.133 0,9.953 0,9.75 C0,9.547 0.07,9.367 0.211,9.211 L4.195,5.25 L0.211,1.289 C0.07,1.133 0,0.953 0,0.75 C0,0.547 0.07,0.367 0.211,0.211 C0.367,0.07 0.547,0 0.75,0 C0.953,0 1.133,0.07 1.289,0.211 L5.789,4.711 Z" :fill="activeItem === item.key ? activeColor : inactiveColor"/>
        </svg>
      </button>
    </nav>
  </aside>
</template>

<script setup>
import { ref } from 'vue'

const activeItem = ref('地图视图')
const items = [
  { key: '地图视图', icon: 'map' },
  { key: '项目列表', icon: 'list' },
  { key: '数据导入', icon: 'import' },
  { key: '选址点位', icon: 'location' },
  { key: '卡口布点', icon: 'setting' },
]

function handleClick(key) {
  activeItem.value = key
  console.log('[LeftSidebar] clicked:', key)
}

const activeColor = '#38BDF8'
const inactiveColor = '#94A3B8'
</script>

<style scoped>
.left-sidebar {
  position: absolute;
  top: 80px;
  left: 16px;
  z-index: 100;
  width: 192px;
  min-height: 904px;
}

.sidebar-nav {
  width: 100%;
  height: 100%;
  padding: 16px 0;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-xl);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  display: flex;
  flex-direction: column;
  gap: 0;
}

.sidebar-item {
  display: flex;
  align-items: center;
  width: 174px;
  height: 44px;
  margin: 4px 8px;
  padding: 12px 16px;
  border-radius: var(--radius-lg);
  gap: 0;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

.sidebar-item:hover {
  background: rgba(30, 41, 59, 0.5);
}

.sidebar-item:active {
  transform: scale(0.97);
  background: rgba(14, 165, 233, 0.25);
}

.sidebar-item.active {
  background: rgba(14, 165, 233, 0.15);
  border: 1px solid rgba(56, 189, 248, 0.6);
  box-shadow: inset 0px 0px 15px 1px rgba(14, 165, 233, 0.3),
              0px 0px 10px 0px rgba(14, 165, 233, 0.2);
}

.sidebar-item.disabled {
  opacity: 0.4;
  cursor: not-allowed;
  pointer-events: none;
}

.sidebar-icon {
  width: 20px;
  height: 14px;
  flex-shrink: 0;
  margin-right: 12px;
}

.sidebar-text {
  font-size: var(--font-ui-md);
  font-weight: 500;
  line-height: 20px;
  color: var(--color-text-secondary);
  transition: color 0.2s;
}

.sidebar-item.active .sidebar-text {
  color: var(--color-primary);
}

.sidebar-arrow {
  margin-left: auto;
  width: 6px;
  height: 11px;
}

.sidebar-item:first-child {
  height: 46px;
  margin-top: 0;
  padding: 13px 16px;
  margin-bottom: 0;
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .left-sidebar {
    display: none;
  }
}
</style>
