<template>
  <aside class="right-sidebar" aria-label="图层控制">
    <!-- Panel Header -->
    <div class="panel-header">
      <div class="header-left">
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
          <path d="M6.371,0.137 C6.79,-0.046 7.219,-0.046 7.656,0.137 L13.617,2.898 C13.854,3.026 13.982,3.227 14,3.5 C13.982,3.773 13.854,3.974 13.617,4.102 L7.629,6.863 C7.21,7.046 6.781,7.046 6.344,6.863 L0.383,4.102 C0.146,3.974 0.018,3.773 0,3.5 C0.018,3.227 0.146,3.026 0.383,2.898 L6.371,0.137 Z M12.168,5.742 L13.617,6.398 C13.854,6.526 13.982,6.727 14,7 C13.982,7.273 13.854,7.474 13.617,7.602 L7.629,10.363 C7.21,10.546 6.781,10.546 6.344,10.363 L0.383,7.602 C0.146,7.474 0.018,7.273 0,7 C0.018,6.727 0.146,6.526 0.383,6.398 L1.832,5.742 L5.988,7.656 C6.663,7.948 7.337,7.948 8.012,7.656 L12.168,5.742 Z M8.012,11.156 L12.168,9.242 L13.617,9.898 C13.854,10.026 13.982,10.227 14,10.5 C13.982,10.773 13.854,10.974 13.617,11.102 L7.629,13.863 C7.21,14.046 6.781,14.046 6.344,13.863 L0.383,11.102 C0.146,10.974 0.018,10.773 0,10.5 C0.018,10.227 0.146,10.026 0.383,9.898 L1.832,9.242 L5.988,11.156 C6.663,11.448 7.337,11.448 8.012,11.156 Z" fill="#38BDF8"/>
        </svg>
        <span class="header-title">图层控制</span>
      </div>
      <div class="header-right">
        <button class="minimize-btn" aria-label="最小化">
          <svg width="12" height="2" viewBox="0 0 12 2" fill="none">
            <path d="M11.375,0.875 C11.375,1.13 11.293,1.34 11.129,1.504 C10.965,1.668 10.755,1.75 10.5,1.75 L0.875,1.75 C0.62,1.75 0.41,1.668 0.246,1.504 C0.082,1.34 0,1.13 0,0.875 C0,0.62 0.082,0.41 0.246,0.246 C0.41,0.082 0.62,0 0.875,0 L10.5,0 C10.755,0 10.965,0.082 11.129,0.246 C11.293,0.41 11.375,0.62 11.375,0.875 Z" fill="#94A3B8"/>
          </svg>
        </button>
        <button class="close-btn" aria-label="关闭">
          <svg width="9" height="9" viewBox="0 0 9 9" fill="none">
            <path d="M8.504,1.504 C8.668,1.322 8.75,1.112 8.75,0.875 C8.75,0.638 8.668,0.428 8.504,0.246 C8.322,0.082 8.112,0 7.875,0 C7.638,0 7.428,0.082 7.246,0.246 L4.375,3.145 L1.504,0.246 C1.322,0.082 1.112,0 0.875,0 C0.638,0 0.428,0.082 0.246,0.246 C0.082,0.428 0,0.638 0,0.875 C0,1.112 0.082,1.322 0.246,1.504 L3.145,4.375 L0.246,7.246 C0.082,7.428 0,7.638 0,7.875 C0,8.112 0.082,8.322 0.246,8.504 C0.428,8.668 0.638,8.75 0.875,8.75 C1.112,8.75 1.322,8.668 1.504,8.504 L4.375,5.605 L7.246,8.504 C7.428,8.668 7.638,8.75 7.875,8.75 C8.112,8.75 8.322,8.668 8.504,8.504 C8.668,8.322 8.75,8.112 8.75,7.875 C8.75,7.638 8.668,7.428 8.504,7.246 L5.605,4.375 L8.504,1.504 Z" fill="#94A3B8"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Panel Content -->
    <div class="panel-content">
      <!-- 基础图层 -->
      <div class="layer-section">
        <h3 class="section-title">项目:湖北十堰堵河源国家自然保护区02(4图层)</h3>
        <button class="new-layer-btn">
          <svg width="16" height="12" viewBox="0 0 16 12" fill="none">
            <path d="M10.5,12.034 L5.25,10.53 L5.25,0.002 L10.5,1.506 L10.5,12.034 Z M11.375,12.006 L11.375,1.424 L14.848,0.057 C15.085,-0.034 15.285,-0.016 15.449,0.112 C15.632,0.239 15.732,0.422 15.75,0.659 L15.75,9.819 C15.732,10.092 15.595,10.293 15.34,10.42 L11.375,12.006 Z M0.41,1.616 L4.375,0.03 L4.375,10.612 L0.902,12.006 C0.665,12.079 0.465,12.052 0.301,11.924 C0.118,11.797 0.018,11.614 0,11.377 L0,2.217 C0.018,1.944 0.155,1.743 0.41,1.616 Z" fill="#38BDF8"/>
          </svg>
          <span>新建图层</span>
        </button>
      </div>

      <!-- 影像图层 -->
      <div class="layer-section">
        <h3 class="section-title">影像图层</h3>
        <div class="layer-row">
          <button class="action-btn primary-action">
            <svg width="16" height="12" viewBox="0 0 16 12" fill="none">
              <path d="M10.5,12.034 L5.25,10.53 L5.25,0.002 L10.5,1.506 L10.5,12.034 Z M11.375,12.006 L11.375,1.424 L14.848,0.057 C15.085,-0.034 15.285,-0.016 15.449,0.112 C15.632,0.239 15.732,0.422 15.75,0.659 L15.75,9.819 C15.732,10.092 15.595,10.293 15.34,10.42 L11.375,12.006 Z M0.41,1.616 L4.375,0.03 L4.375,10.612 L0.902,12.006 C0.665,12.079 0.465,12.052 0.301,11.924 C0.118,11.797 0.018,11.614 0,11.377 L0,2.217 C0.018,1.944 0.155,1.743 0.41,1.616 Z" fill="#38BDF8"/>
            </svg>
            <span>属性表</span>
          </button>
          <button class="action-btn secondary-action">
            <svg width="14" height="13" viewBox="0 0 14 13" fill="none">
              <path d="M7,0 C7.365,0.018 7.647,0.173 7.848,0.465 L13.754,9.898 C13.918,10.154 14,10.427 14,10.719 C13.982,11.156 13.836,11.521 13.563,11.813 C13.271,12.086 12.906,12.232 12.469,12.25 L1.531,12.25 C1.094,12.232 0.729,12.086 0.438,11.813 C0.164,11.521 0.018,11.156 0,10.719 C0,10.427 0.082,10.154 0.246,9.898 L6.152,0.465 C6.353,0.173 6.635,0.018 7,0 Z M8.777,5.25 L7,2.406 L4.84,5.879 L5.332,6.535 C5.569,6.772 5.806,6.772 6.043,6.535 L6.727,5.605 C6.909,5.368 7.146,5.25 7.438,5.25 L8.777,5.25 Z" fill="#CBD5E1"/>
            </svg>
            <span>导出项目</span>
          </button>
        </div>
      </div>

      <!-- 业务图层 -->
      <div class="layer-section">
        <h3 class="section-title">业务图层</h3>
        <div class="layer-list">
          <div
            v-for="layer in layers"
            :key="layer.key"
            class="layer-item"
            @click="toggleLayer(layer.key)"
          >
            <div class="layer-label">
              <div class="checkbox-label">
                <span class="checkbox" :class="{ checked: layer.checked }">
                  <svg
                    v-show="layer.checked"
                    width="9"
                    height="7"
                    viewBox="0 0 9 7"
                    fill="none"
                    class="check-icon"
                  >
                    <path d="M12.207,4.793 C12.597,5.183 12.597,5.817 12.207,6.207 L7.207,11.207 C6.817,11.597 6.183,11.597 5.793,11.207 L3.793,9.207 C3.414,8.815 3.419,8.191 3.805,7.805 C4.191,7.419 4.815,7.414 5.207,7.793 L6.5,9.086 L10.793,4.793 C11.183,4.403 11.816,4.403 12.207,4.793 Z" fill="white"/>
                  </svg>
                </span>
                <span class="layer-color" :class="layer.colorClass"></span>
                <span class="layer-name">{{ layer.key }}</span>
              </div>
            </div>
            <span class="layer-count">{{ layer.count }}</span>
          </div>
        </div>
      </div>
    </div>
  </aside>
</template>

<script setup>
import { reactive } from 'vue'

const layers = reactive([
  { key: '保护区边界', colorClass: 'green-rect', count: 1, checked: true },
  { key: '防洪监测点', colorClass: 'magenta-circle', count: 7, checked: true },
  { key: '巡查路线', colorClass: 'orange-line', count: 1, checked: true },
  { key: '信号塔', colorClass: 'blue-circle', count: 1, checked: true },
])

function toggleLayer(key) {
  const layer = layers.find(l => l.key === key)
  if (layer) {
    layer.checked = !layer.checked
    console.log('[RightSidebar] layer toggled:', key, layer.checked)
  }
}
</script>

<style scoped>
.right-sidebar {
  position: absolute;
  top: 80px;
  right: 16px;
  z-index: 100;
  width: 288px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-xl);
  box-shadow: inset 7px 11px 17px -5px rgba(64, 158, 255, 0.3),
              -8px -5px 10px 0px rgba(64, 158, 255, 0.2);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  overflow: hidden;
}

/* Panel Header */
.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 45px;
  padding: 12px 16px;
  background: rgba(15, 23, 42, 0.4);
  border-bottom: 1px solid transparent;
  border-image: linear-gradient(101deg, rgba(166, 224, 252, 0.5) 1%, rgba(40, 59, 79, 0.5) 98%) 0 0 1 0;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 8px;
}

.header-title {
  font-size: var(--font-ui-md);
  font-weight: 500;
  line-height: 20px;
  color: var(--color-primary);
}

.header-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.minimize-btn, .close-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 12px;
  height: 9px;
  cursor: pointer;
  transition: opacity 0.2s;
}

.minimize-btn:hover, .close-btn:hover {
  opacity: 0.7;
}

/* Panel Content */
.panel-content {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 0;
}

/* Sections */
.layer-section {
  padding: 12px 0;
}

.layer-section + .layer-section {
  border-top: none;
}

.section-title {
  font-size: var(--font-ui-sm);
  font-weight: 500;
  line-height: 16px;
  color: var(--color-text-secondary);
  margin-bottom: 12px;
}

/* New Layer Button */
.new-layer-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 50px;
  gap: 4px;
  background: rgba(14, 165, 233, 0.15);
  border: 1px solid rgba(14, 165, 233, 0.5);
  border-radius: var(--radius-sm);
  box-shadow: inset 0px 0px 15px 1px rgba(14, 165, 233, 0.3),
              0px 0px 10px 0px rgba(14, 165, 233, 0.2);
  transition: all 0.2s;
}

.new-layer-btn:hover {
  background: rgba(14, 165, 233, 0.25);
}

.new-layer-btn span {
  font-size: var(--font-ui-sm);
  font-weight: 500;
  line-height: 16px;
  color: var(--color-primary);
}

/* Layer Actions */
.layer-row {
  display: flex;
  gap: 12px;
}

.action-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 34px;
  padding: 8px 25px;
  border-radius: var(--radius-sm);
  gap: 8px;
  font-size: var(--font-ui-sm);
  font-weight: 500;
  line-height: 16px;
  transition: all 0.2s;
}

.primary-action {
  background: rgba(14, 165, 233, 0.15);
  border: 1px solid rgba(14, 165, 233, 0.5);
  box-shadow: inset 0px 0px 15px 1px rgba(14, 165, 233, 0.3),
              0px 0px 10px 0px rgba(14, 165, 233, 0.2);
  color: var(--color-primary);
}

.primary-action:hover {
  background: rgba(14, 165, 233, 0.25);
}

.secondary-action {
  background: rgba(30, 41, 59, 0.5);
  border: 1px solid #334155;
  color: var(--color-text-primary);
}

.secondary-action:hover {
  background: rgba(30, 41, 59, 0.8);
}

/* Layer List */
.layer-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.layer-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 20px;
  cursor: pointer;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
  transition: opacity 0.2s;
}

.layer-item:hover {
  opacity: 0.85;
}

.layer-item:active {
  opacity: 0.65;
}

.layer-label {
  display: flex;
  align-items: center;
  flex: 1;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0;
  flex: 1;
}

.checkbox {
  width: 18px;
  height: 18px;
  border-radius: 2px;
  background: transparent;
  border: 1px solid rgba(148, 163, 184, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.checkbox.checked {
  background: #2563EB;
  border-color: transparent;
}

.check-icon {
  animation: checkPop 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

@keyframes checkPop {
  0% { transform: scale(0); }
  70% { transform: scale(1.15); }
  100% { transform: scale(1); }
}

.layer-color {
  display: inline-block;
  width: 16px;
  height: 14px;
  border-radius: 2px;
  margin-left: 12px;
}

.green-rect {
  background: #A5D7A7;
  border-radius: 2px;
}

.magenta-circle {
  background: #E91E63;
  border-radius: 50%;
  width: 15px;
  height: 15px;
}

.orange-line {
  background: #F97316;
  height: 3px;
  width: 16px;
  border-radius: 1px;
}

.blue-circle {
  background: #2196F3;
  border-radius: 50%;
  width: 14px;
  height: 14px;
}

.layer-name {
  margin-left: 12px;
  font-size: var(--font-ui-md);
  font-weight: 500;
  line-height: 20px;
  color: var(--color-text-bright);
}

.layer-count {
  font-family: var(--font-family-title);
  font-size: var(--font-number);
  font-weight: 700;
  line-height: 16px;
  color: var(--color-white);
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .right-sidebar {
    top: 56px;
    right: 8px;
    width: 240px;
    max-height: calc(50vh - 56px);
    overflow-y: auto;
  }

  .panel-header {
    height: 40px;
    padding: 10px 12px;
  }

  .panel-content {
    padding: 12px;
  }

  .layer-section {
    padding: 8px 0;
  }

  .section-title {
    font-size: 11px;
    margin-bottom: 8px;
  }

  .new-layer-btn {
    height: 40px;
  }

  .action-btn {
    height: 30px;
    padding: 6px 16px;
    font-size: 12px;
  }

  .layer-list {
    gap: 8px;
  }

  .layer-name {
    font-size: 12px;
    margin-left: 8px;
  }

  .layer-count {
    font-size: 13px;
  }
}

@media (max-width: 480px) and (orientation: portrait) {
  .right-sidebar {
    width: calc(100% - 16px);
    left: 8px;
    right: 8px;
  }
}
</style>
