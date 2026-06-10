<template>
  <footer class="footer-bar" aria-label="状态栏">
    <!-- 左侧信息 -->
    <div class="footer-left">
      <div class="cesium-info">
        <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
          <path d="M8.25,6.001 C8.25,6.517 8.227,7.017 8.18,7.501 L3.82,7.501 C3.773,7.017 3.75,6.517 3.75,6.001 C3.75,5.486 3.773,4.986 3.82,4.501 L8.18,4.501 C8.227,4.986 8.25,5.486 8.25,6.001 Z M8.93,4.501 L11.813,4.501 C11.938,4.986 12,5.486 12,6.001 C12,6.517 11.938,7.017 11.813,7.501 L8.93,7.501 C8.977,7.017 9,6.517 9,6.001 C9,5.486 8.977,4.986 8.93,4.501 Z M11.555,3.751 L8.836,3.751 C8.586,2.22 8.148,1.033 7.523,0.189 C8.461,0.455 9.281,0.892 9.984,1.501 C10.672,2.126 11.195,2.876 11.555,3.751 Z M8.063,3.751 L3.938,3.751 C4.078,2.892 4.289,2.15 4.57,1.525 C4.82,0.978 5.078,0.58 5.344,0.33 C5.609,0.095 5.828,-0.014 6,0.001 C6.172,-0.014 6.391,0.095 6.656,0.33 C6.922,0.58 7.18,0.978 7.43,1.525 C7.711,2.15 7.922,2.892 8.063,3.751 Z M3.164,3.751 L0.445,3.751 C0.805,2.876 1.328,2.126 2.016,1.501 C2.719,0.892 3.539,0.455 4.477,0.189 C3.852,1.033 3.414,2.22 3.164,3.751 Z M0.188,4.501 L3.07,4.501 C3.023,4.986 3,5.486 3,6.001 C3,6.517 3.023,7.017 3.07,7.501 L0.188,7.501 C0.063,7.017 0,6.517 0,6.001 C0,5.486 0.063,4.986 0.188,4.501 Z M4.57,10.478 C4.289,9.853 4.078,9.111 3.938,8.251 L8.063,8.251 C7.922,9.111 7.711,9.853 7.43,10.478 C7.18,11.025 6.922,11.423 6.656,11.673 C6.391,11.908 6.172,12.017 6,12.001 C5.828,12.017 5.609,11.908 5.344,11.673 C5.078,11.423 4.82,11.025 4.57,10.478 Z M3.164,8.251 C3.414,9.783 3.852,10.97 4.477,11.814 C3.539,11.548 2.719,11.111 2.016,10.501 C1.328,9.876 0.805,9.126 0.445,8.251 L3.164,8.251 Z M11.555,8.251 C11.195,9.126 10.672,9.876 9.984,10.501 C9.281,11.111 8.469,11.548 7.547,11.814 C8.156,10.97 8.586,9.783 8.836,8.251 L11.555,8.251 Z" fill="#64748B"/>
        </svg>
        <span class="cesium-text">CESIUM ion</span>
        <span class="cesium-sub">Upgrade for commercial use. <a href="#" class="cesium-link">Data attribution</a></span>
      </div>
    </div>

    <!-- 右侧坐标信息 -->
    <div class="footer-right">
      <div class="coord-info">
        <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
          <path d="M6,0 C6.219,0 6.398,0.07 6.539,0.211 C6.68,0.352 6.75,0.531 6.75,0.75 L6.75,0.984 C7.875,1.172 8.82,1.648 9.586,2.414 C10.352,3.195 10.828,4.141 11.016,5.25 L11.25,5.25 C11.469,5.25 11.648,5.32 11.789,5.461 C11.93,5.602 12,5.781 12,6 C12,6.219 11.93,6.398 11.789,6.539 C11.648,6.68 11.469,6.75 11.25,6.75 L11.016,6.75 C10.828,7.875 10.352,8.82 9.586,9.586 C8.805,10.352 7.859,10.828 6.75,11.016 L6.75,11.25 C6.75,11.469 6.68,11.648 6.539,11.789 C6.398,11.93 6.219,12 6,12 C5.781,12 5.602,11.93 5.461,11.789 C5.32,11.648 5.25,11.469 5.25,11.25 L5.25,11.016 C4.125,10.828 3.18,10.352 2.414,9.586 C1.648,8.82 1.172,7.875 0.984,6.75 L0.75,6.75 C0.531,6.75 0.352,6.68 0.211,6.539 C0.07,6.398 0,6.219 0,6 C0,5.781 0.07,5.602 0.211,5.461 C0.352,5.32 0.531,5.25 0.75,5.25 L0.984,5.25 C1.172,4.125 1.648,3.18 2.414,2.414 C3.18,1.648 4.125,1.172 5.25,0.984 L5.25,0.75 C5.25,0.531 5.32,0.352 5.461,0.211 C5.602,0.07 5.781,0 6,0 Z M6,5.25 C6.219,5.25 6.398,5.32 6.539,5.461 C6.68,5.602 6.75,5.781 6.75,6 C6.75,6.219 6.68,6.398 6.539,6.539 C6.398,6.68 6.219,6.75 6,6.75 C5.781,6.75 5.602,6.68 5.461,6.539 C5.32,6.398 5.25,6.219 5.25,6 C5.25,5.781 5.32,5.602 5.461,5.461 C5.602,5.32 5.781,5.25 6,5.25 Z" fill="#0EA5E9"/>
        </svg>
        <span class="coord-label">经度: </span><span class="coord-value">109.999739</span>
      </div>
      <div class="coord-item">
        <span class="coord-label">纬度: </span><span class="coord-value">31.912244</span>
      </div>
      <div class="coord-item">
        <span class="coord-label">海拔: </span><span class="coord-value">632.4 m</span>
      </div>
      <div class="coord-item">
        <span class="coord-label">视角: </span><span class="coord-value">35°</span>
      </div>
      <div class="coord-item">
        <span class="coord-label">比例尺: </span><span class="coord-value">1 : 50,000</span>
      </div>
      <button class="fullscreen-btn" aria-label="全屏">
        <svg width="11" height="11" viewBox="0 0 11 11" fill="none">
          <path d="M0.75,0 C0.531,0 0.352,0.07 0.211,0.211 C0.07,0.352 0,0.531 0,0.75 L0,3 C0,3.219 0.07,3.398 0.211,3.539 C0.352,3.68 0.531,3.75 0.75,3.75 C0.969,3.75 1.148,3.68 1.289,3.539 C1.43,3.398 1.5,3.219 1.5,3 L1.5,1.5 L3,1.5 C3.219,1.5 3.398,1.43 3.539,1.289 C3.68,1.148 3.75,0.969 3.75,0.75 C3.75,0.531 3.68,0.352 3.539,0.211 C3.398,0.07 3.219,0 3,0 L0.75,0 Z M1.5,7.5 C1.5,7.281 1.43,7.102 1.289,6.961 C1.148,6.82 0.969,6.75 0.75,6.75 C0.531,6.75 0.352,6.82 0.211,6.961 C0.07,7.102 0,7.281 0,7.5 L0,9.75 C0,9.969 0.07,10.148 0.211,10.289 C0.352,10.43 0.531,10.5 0.75,10.5 L3,10.5 C3.219,10.5 3.398,10.43 3.539,10.289 C3.68,10.148 3.75,9.969 3.75,9.75 C3.75,9.531 3.68,9.352 3.539,9.211 C3.398,9.07 3.219,9 3,9 L1.5,9 L1.5,7.5 Z M7.5,0 C7.281,0 7.102,0.07 6.961,0.211 C6.82,0.352 6.75,0.531 6.75,0.75 C6.75,0.969 6.82,1.148 6.961,1.289 C7.102,1.43 7.281,1.5 7.5,1.5 L9,1.5 L9,3 C9,3.219 9.07,3.398 9.211,3.539 C9.352,3.68 9.531,3.75 9.75,3.75 C9.969,3.75 10.148,3.68 10.289,3.539 C10.43,3.398 10.5,3.219 10.5,3 L10.5,0.75 C10.5,0.531 10.43,0.352 10.289,0.211 C10.148,0.07 9.969,0 9.75,0 L7.5,0 Z M10.5,7.5 C10.5,7.281 10.43,7.102 10.289,6.961 C10.148,6.82 9.969,6.75 9.75,6.75 C9.531,6.75 9.352,6.82 9.211,6.961 C9.07,7.102 9,7.281 9,7.5 L9,9 L7.5,9 C7.281,9 7.102,9.07 6.961,9.211 C6.82,9.352 6.75,9.531 6.75,9.75 C6.75,9.969 6.82,10.148 6.961,10.289 C7.102,10.43 7.281,10.5 7.5,10.5 L9.75,10.5 C9.969,10.5 10.148,10.43 10.289,10.289 C10.43,10.148 10.5,9.969 10.5,9.75 L10.5,7.5 Z" fill="#94A3B8"/>
        </svg>
      </button>
    </div>
  </footer>
</template>

<script setup>
</script>

<style scoped>
.footer-bar {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 40px;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  background: rgba(2, 6, 23, 0.8);
  border-top: 1px solid #1E293B;
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
}

.footer-left {
  display: flex;
  align-items: center;
}

.cesium-info {
  display: flex;
  align-items: center;
  gap: 4px;
}

.cesium-text {
  font-size: var(--font-status);
  line-height: 16px;
  color: var(--color-text-secondary);
  margin: 0 4px;
}

.cesium-sub {
  font-size: var(--font-xs);
  line-height: 16px;
  color: var(--color-text-muted);
}

.cesium-link {
  font-size: var(--font-xs);
  color: var(--color-text-muted);
  text-decoration: underline;
}

.cesium-link:hover {
  color: var(--color-text-secondary);
}

.footer-right {
  display: flex;
  align-items: center;
  height: 26px;
  padding: 4px 16px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-full);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  gap: 0;
}

.coord-info {
  display: flex;
  align-items: center;
  gap: 8px;
}

.coord-item {
  margin-left: 24px;
  white-space: nowrap;
}

.coord-label {
  font-size: var(--font-ui-sm);
  font-weight: 500;
  color: var(--color-text-secondary);
}

.coord-value {
  font-size: var(--font-status);
  color: var(--color-text-bright);
}

.fullscreen-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 11px;
  height: 11px;
  margin-left: 24px;
  transition: opacity 0.2s;
}

.fullscreen-btn:hover {
  opacity: 0.7;
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .footer-bar {
    bottom: calc(56px + env(safe-area-inset-bottom));
    height: 28px;
    padding: 0 8px;
    background: rgba(2, 6, 23, 0.7);
  }

  .cesium-info {
    display: none;
  }

  .footer-right {
    width: 100%;
    justify-content: center;
    height: 22px;
    padding: 2px 8px;
    gap: 4px;
  }

  .coord-info {
    gap: 4px;
  }

  .coord-item {
    margin-left: 8px;
  }

  .coord-label,
  .coord-value {
    font-size: 10px;
  }

  .fullscreen-btn {
    display: none;
  }
}

@media (max-width: 480px) and (orientation: portrait) {
  .coord-item:nth-child(n+3) {
    display: none;
  }
}
</style>
