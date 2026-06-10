<template>
  <nav class="main-nav" aria-label="地图视图切换">
    <button
      v-for="label in buttons"
      :key="label"
      class="nav-btn"
      :class="{ active: activeBtn === label }"
      :aria-label="label"
      :aria-pressed="activeBtn === label"
      @click="handleClick(label)"
    >
      <svg width="16" height="12" viewBox="0 0 16 12" fill="none">
        <path d="M10.5,12.034 L5.25,10.53 L5.25,0.002 L10.5,1.506 L10.5,12.034 Z M11.375,12.006 L11.375,1.424 L14.848,0.057 C15.085,-0.034 15.285,-0.016 15.449,0.112 C15.632,0.239 15.732,0.422 15.75,0.659 L15.75,9.819 C15.732,10.092 15.595,10.293 15.34,10.42 L11.375,12.006 Z M0.41,1.616 L4.375,0.03 L4.375,10.612 L0.902,12.006 C0.665,12.079 0.465,12.052 0.301,11.924 C0.118,11.797 0.018,11.614 0,11.377 L0,2.217 C0.018,1.944 0.155,1.743 0.41,1.616 Z" :fill="activeBtn === label ? activeColor : inactiveColor"/>
      </svg>
      <span class="nav-btn-text">{{ label }}</span>
    </button>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const activeBtn = ref('地图')
const buttons = ['地图', '卫星', 'OSM', '3D', 'Bing', '等高线']

function handleClick(label) {
  activeBtn.value = label
  console.log('[MainNav] clicked:', label)
}

const activeColor = '#38BDF8'
const inactiveColor = '#94A3B8'
</script>

<style scoped>
.main-nav {
  position: absolute;
  top: 80px;
  left: 224px;
  z-index: 100;
  display: flex;
  align-items: center;
  height: 50px;
  padding: 6px 8px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-lg);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  gap: 0;
}

.nav-btn {
  display: flex;
  align-items: center;
  height: 36px;
  padding: 8px 16px;
  border-radius: var(--radius-md);
  gap: 8px;
  transition: all 0.2s;
}

.nav-btn {
  cursor: pointer;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.nav-btn:hover {
  background: rgba(30, 41, 59, 0.5);
}

.nav-btn:active {
  transform: scale(0.94);
  background: rgba(14, 165, 233, 0.25);
}

.nav-btn.active {
  background: rgba(14, 165, 233, 0.15);
  border: 1px solid rgba(56, 189, 248, 0.6);
  box-shadow: inset 0px 0px 15px 1px rgba(14, 165, 233, 0.3),
              0px 0px 10px 0px rgba(14, 165, 233, 0.2);
}

.nav-btn.disabled {
  opacity: 0.4;
  cursor: not-allowed;
  pointer-events: none;
}

.nav-btn-text {
  font-size: var(--font-ui-md);
  font-weight: 500;
  line-height: 20px;
  color: var(--color-text-secondary);
  transition: color 0.2s;
}

.nav-btn.active .nav-btn-text {
  color: var(--color-primary);
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .main-nav {
    position: fixed;
    top: auto;
    bottom: 0;
    left: 0;
    right: 0;
    width: 100%;
    height: auto;
    min-height: 56px;
    padding: 4px 8px calc(4px + env(safe-area-inset-bottom));
    justify-content: space-around;
    gap: 2px;
    border-radius: 12px 12px 0 0;
    border: 1px solid rgba(56, 189, 248, 0.2);
    border-bottom: none;
    background: rgba(2, 6, 23, 0.92);
  }

  .nav-btn {
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: auto;
    min-height: 48px;
    padding: 4px 2px;
    flex: 1;
    gap: 2px;
    border-radius: 8px;
    max-width: 80px;
  }

  .nav-btn-text {
    font-size: 10px;
    line-height: 14px;
    font-weight: 400;
  }

  .nav-btn svg {
    width: 20px !important;
    height: 20px !important;
  }
}
</style>
