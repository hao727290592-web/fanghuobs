<template>
  <div class="map-toolbar-area">
    <div class="toolbar-group small-left">
      <div class="vertical-divider"></div>
      <button
        class="tool-btn"
        :class="{ active: activeTool === '编辑' }"
        aria-label="编辑"
        :aria-pressed="activeTool === '编辑'"
        @click="handleClick('编辑')"
      >
        <svg width="15" height="12" viewBox="0 0 15 12" fill="none">
          <path d="M13.172,5.8 C13.828,5.097 14.156,4.292 14.156,3.386 C14.156,2.495 13.828,1.698 13.172,0.995 C12.563,0.417 11.852,0.089 11.039,0.011 C10.242,-0.052 9.5,0.159 8.813,0.644 L8.766,0.667 C8.594,0.792 8.492,0.956 8.461,1.159 C8.43,1.347 8.477,1.534 8.602,1.722 C8.727,1.878 8.883,1.972 9.07,2.003 C9.273,2.05 9.461,2.011 9.633,1.886 L9.68,1.862 C10.07,1.597 10.484,1.479 10.922,1.511 C11.375,1.542 11.773,1.722 12.117,2.05 C12.477,2.44 12.656,2.886 12.656,3.386 C12.656,3.901 12.477,4.347 12.117,4.722 L9.469,7.37 C9.078,7.729 8.633,7.909 8.133,7.909 C7.633,7.909 7.188,7.729 6.797,7.37 C6.469,7.026 6.289,6.628 6.258,6.175 C6.227,5.737 6.344,5.323 6.609,4.933 L6.633,4.886 C6.742,4.714 6.781,4.534 6.75,4.347 C6.719,4.144 6.617,3.979 6.445,3.854 C6.273,3.729 6.094,3.683 5.906,3.714 C5.703,3.745 5.539,3.847 5.414,4.019 L5.391,4.065 C4.906,4.753 4.695,5.503 4.758,6.315 C4.82,7.112 5.148,7.815 5.742,8.425 C6.445,9.081 7.242,9.409 8.133,9.409 C9.039,9.409 9.844,9.081 10.547,8.425 L13.172,5.8 Z" :fill="activeTool === '编辑' ? '#38BDF8' : '#CBD5E1'"/>
        </svg>
        <span class="tool-text" :class="{ 'active-text': activeTool === '编辑' }">编辑</span>
      </button>
    </div>

    <div class="toolbar-group main-toolbar">
      <button
        v-for="tool in tools.filter(t => t.group === 'main')"
        :key="tool.key"
        class="tool-btn"
        :class="{ active: activeTool === tool.key, disabled: disabledTools.includes(tool.key) }"
        :aria-label="tool.key"
        :aria-pressed="activeTool === tool.key"
        :disabled="disabledTools.includes(tool.key)"
        @click="handleClick(tool.key)"
      >
        <svg width="9" height="12" viewBox="0 0 9 12" fill="none">
          <path d="M5.063,11.695 C5.484,11.18 6,10.484 6.609,9.609 C7.219,8.75 7.766,7.859 8.25,6.938 C8.719,6.016 8.969,5.203 9,4.5 C8.969,3.219 8.531,2.156 7.688,1.313 C6.844,0.469 5.781,0.031 4.5,0 C3.219,0.031 2.156,0.469 1.313,1.313 C0.469,2.156 0.031,3.219 0,4.5 C0.031,5.203 0.281,6.016 0.75,6.938 C1.234,7.859 1.781,8.75 2.391,9.609 C3,10.484 3.516,11.18 3.938,11.695 C4.094,11.883 4.281,11.977 4.5,11.977 C4.719,11.977 4.906,11.883 5.063,11.695 Z M4.5,3 C5.063,3.016 5.492,3.266 5.789,3.75 C6.07,4.25 6.07,4.75 5.789,5.25 C5.492,5.734 5.063,5.984 4.5,6 C3.938,5.984 3.508,5.734 3.211,5.25 C2.93,4.75 2.93,4.25 3.211,3.75 C3.508,3.266 3.938,3.016 4.5,3 Z" :fill="activeTool === tool.key ? '#38BDF8' : (tool.danger ? '#F66055' : '#CBD5E1')"/>
        </svg>
        <span class="tool-text" :class="{ 'active-text': activeTool === tool.key, 'text-danger': tool.danger }">{{ tool.key }}</span>
      </button>
    </div>

    <div class="toolbar-group small-right">
      <div class="vertical-divider"></div>
      <button
        v-for="tool in tools.filter(t => t.group === 'right')"
        :key="tool.key"
        class="tool-btn"
        :class="{ active: activeTool === tool.key }"
        :aria-label="tool.key"
        :aria-pressed="activeTool === tool.key"
        @click="handleClick(tool.key)"
      >
        <svg width="15" height="6" viewBox="0 0 15 6" fill="none">
          <path d="M0,4.875 C0.016,5.188 0.125,5.453 0.328,5.672 C0.547,5.875 0.813,5.984 1.125,6 L13.875,6 C14.188,5.984 14.453,5.875 14.672,5.672 C14.875,5.453 14.984,5.188 15,4.875 L15,1.125 C14.984,0.813 14.875,0.547 14.672,0.328 C14.453,0.125 14.188,0.016 13.875,0 L12.375,0 L12.375,1.875 C12.359,2.109 12.234,2.234 12,2.25 C11.766,2.234 11.641,2.109 11.625,1.875 L11.625,0 L10.125,0 L10.125,1.875 C10.109,2.109 9.984,2.234 9.75,2.25 C9.516,2.234 9.391,2.109 9.375,1.875 L9.375,0 L7.875,0 L7.875,1.875 C7.859,2.109 7.734,2.234 7.5,2.25 C7.266,2.234 7.141,2.109 7.125,1.875 L7.125,0 L5.625,0 L5.625,1.875 C5.609,2.109 5.484,2.234 5.25,2.25 C5.016,2.234 4.891,2.109 4.875,1.875 L4.875,0 L3.375,0 L3.375,1.875 C3.359,2.109 3.234,2.234 3,2.25 C2.766,2.234 2.641,2.109 2.625,1.875 L2.625,0 L1.125,0 C0.813,0.016 0.547,0.125 0.328,0.328 C0.125,0.547 0.016,0.813 0,1.125 L0,4.875 Z" :fill="activeTool === tool.key ? '#38BDF8' : '#CBD5E1'"/>
        </svg>
        <span class="tool-text" :class="{ 'active-text': activeTool === tool.key }">{{ tool.key }}</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const activeTool = ref('加点')
const disabledTools = ref([])

const tools = [
  { key: '编辑', group: 'left' },
  { key: '加点', group: 'main' },
  { key: '绘线', group: 'main' },
  { key: '画面', group: 'main' },
  { key: '清除', group: 'main', danger: true },
  { key: '撤销', group: 'main' },
  { key: '重做', group: 'main' },
  { key: '保存', group: 'main' },
  { key: '测量', group: 'right' },
  { key: '属性', group: 'right' },
]

function handleClick(key) {
  if (disabledTools.value.includes(key)) return
  if (key === '清除') {
    if (!confirm('确定要清除所有绘制内容吗？')) return
  }
  activeTool.value = key
  console.log('[MapToolbar] clicked:', key)
}
</script>

<style scoped>
.map-toolbar-area {
  position: absolute;
  top: 139px;
  left: 224px;
  z-index: 100;
  display: flex;
  align-items: center;
  gap: 0;
}

.toolbar-group {
  display: flex;
  align-items: center;
  height: 42px;
  padding: 6px 8px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.small-left {
  border-radius: var(--radius-lg);
  margin-right: 4px;
}

.main-toolbar {
  border-radius: var(--radius-lg);
  margin-right: 4px;
}

.small-right {
  border-radius: var(--radius-lg);
}

.vertical-divider {
  width: 1px;
  height: 16px;
  background: #334155;
  margin: 0 4px;
  flex-shrink: 0;
}

.tool-btn {
  display: flex;
  align-items: center;
  height: 28px;
  padding: 6px 12px;
  border-radius: var(--radius-sm);
  gap: 6px;
  transition: all 0.2s;
  white-space: nowrap;
}

.tool-btn {
  cursor: pointer;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.tool-btn:hover {
  background: rgba(30, 41, 59, 0.5);
}

.tool-btn:active {
  transform: scale(0.94);
  background: rgba(14, 165, 233, 0.25);
}

.tool-btn.active {
  background: transparent;
}

.tool-btn.disabled {
  opacity: 0.4;
  cursor: not-allowed;
  pointer-events: none;
}

.tool-text {
  font-size: var(--font-ui-sm);
  font-weight: 500;
  line-height: 16px;
  color: var(--color-text-primary);
  transition: color 0.2s;
}

.tool-text.active-text {
  color: var(--color-primary);
}

.text-danger {
  color: #F66055;
}

.small-left .tool-btn,
.small-right .tool-btn {
  min-width: 64px;
}

.main-toolbar .tool-btn {
  min-width: 60px;
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .map-toolbar-area {
    display: none;
  }
}
</style>
