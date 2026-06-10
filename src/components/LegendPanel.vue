<template>
  <div class="legend-panel" aria-label="图例">
    <!-- 图例标题 -->
    <div class="legend-header">
      <svg width="16" height="14" viewBox="0 0 16 14" fill="none">
        <path d="M11.156,3.281 C11.138,3.792 10.956,4.384 10.609,5.059 C10.263,5.733 9.862,6.389 9.406,7.027 C8.969,7.647 8.595,8.148 8.285,8.531 C8.176,8.659 8.039,8.723 7.875,8.723 C7.711,8.723 7.574,8.659 7.465,8.531 C7.155,8.148 6.781,7.647 6.344,7.027 C5.888,6.389 5.487,5.733 5.141,5.059 C4.794,4.384 4.612,3.792 4.594,3.281 C4.612,2.352 4.931,1.577 5.551,0.957 C6.171,0.337 6.945,0.018 7.875,0 C8.805,0.018 9.579,0.337 10.199,0.957 C10.819,1.577 11.138,2.352 11.156,3.281 Z M8.969,9.078 C9.388,8.568 9.898,7.866 10.5,6.973 L10.5,13.781 L5.25,12.277 L5.25,6.973 C5.852,7.866 6.362,8.568 6.781,9.078 C7.091,9.424 7.456,9.598 7.875,9.598 C8.294,9.598 8.659,9.424 8.969,9.078 Z M7.875,4.156 C8.294,4.138 8.613,3.956 8.832,3.609 C9.014,3.245 9.014,2.88 8.832,2.516 C8.613,2.169 8.294,1.987 7.875,1.969 C7.456,1.987 7.137,2.169 6.918,2.516 C6.736,2.88 6.736,3.245 6.918,3.609 C7.137,3.956 7.456,4.138 7.875,4.156 Z" fill="#38BDF8"/>
      </svg>
      <span class="legend-title">图例</span>
    </div>

    <!-- 图例列表 -->
    <div class="legend-list">
      <!-- 森林边界 -->
      <div class="legend-item">
        <span class="legend-dot green-dot"></span>
        <span class="legend-text">森林边界</span>
      </div>

      <!-- 道路网络 -->
      <div class="legend-item">
        <span class="legend-line orange-line"></span>
        <span class="legend-text">道路网络</span>
      </div>

      <!-- 通讯铁塔 -->
      <div class="legend-item">
        <span class="legend-dot blue-dot"></span>
        <span class="legend-text">通讯铁塔</span>
      </div>

      <!-- 卡口/控制点 -->
      <div class="legend-item">
        <span class="legend-dot warning-dot"></span>
        <span class="legend-text">卡口/控制点</span>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.legend-panel {
  position: absolute;
  bottom: 56px;
  right: 16px;
  z-index: 100;
  width: 192px;
  padding: 16px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-xl);
  box-shadow: inset 7px 11px 17px -5px rgba(64, 158, 255, 0.3),
              -8px -5px 10px 0px rgba(64, 158, 255, 0.2);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

.legend-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
}

.legend-title {
  font-size: var(--font-ui-md);
  font-weight: 500;
  line-height: 20px;
  color: var(--color-primary);
}

.legend-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.legend-item {
  display: flex;
  align-items: center;
  height: 16px;
}

.legend-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
}

.green-dot {
  background: #9DD19F;
  box-shadow: 0px 0px 8px 0px rgba(56, 189, 248, 0.8);
}

.blue-dot {
  background: #2196F3;
  box-shadow: 0px 0px 8px 0px rgba(168, 85, 247, 0.8);
}

.warning-dot {
  background: #FF5722;
  box-shadow: 0px 0px 8px 0px rgba(168, 85, 247, 0.8);
}

.legend-line {
  width: 16px;
  height: 2px;
  background: #F97316;
  box-shadow: 0px 0px 5px 0px rgba(249, 115, 22, 0.8);
  flex-shrink: 0;
}

.legend-text {
  margin-left: 12px;
  font-size: var(--font-ui-sm);
  font-weight: 500;
  line-height: 16px;
  color: var(--color-text-primary);
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .legend-panel {
    bottom: calc(56px + env(safe-area-inset-bottom));
    right: 8px;
    width: 160px;
    padding: 12px;
    border-radius: var(--radius-lg);
  }

  .legend-header {
    margin-bottom: 10px;
  }

  .legend-title {
    font-size: 12px;
  }

  .legend-list {
    gap: 8px;
  }

  .legend-text {
    font-size: 11px;
    margin-left: 8px;
  }

  .legend-dot {
    width: 10px;
    height: 10px;
  }

  .legend-line {
    width: 12px;
  }
}
</style>
