<template>
  <div class="search-bar">
    <svg class="search-icon" width="14" height="14" viewBox="0 0 14 14" fill="none">
      <path d="M11.375,5.688 C11.357,6.964 10.992,8.085 10.281,9.051 L13.754,12.496 C13.918,12.678 14,12.888 14,13.125 C14,13.362 13.918,13.572 13.754,13.754 C13.572,13.918 13.362,14 13.125,14 C12.888,14 12.678,13.918 12.496,13.754 L9.051,10.281 C8.085,10.992 6.964,11.357 5.688,11.375 C4.083,11.339 2.743,10.783 1.668,9.707 C0.592,8.632 0.036,7.292 0,5.688 C0.036,4.083 0.592,2.743 1.668,1.668 C2.743,0.592 4.083,0.036 5.688,0 C7.292,0.036 8.632,0.592 9.707,1.668 C10.783,2.743 11.339,4.083 11.375,5.688 Z M5.688,9.625 C6.398,9.625 7.055,9.452 7.656,9.105 C8.258,8.759 8.741,8.276 9.105,7.656 C9.452,7.036 9.625,6.38 9.625,5.688 C9.625,4.995 9.452,4.339 9.105,3.719 C8.741,3.099 8.258,2.616 7.656,2.27 C7.055,1.923 6.398,1.75 5.688,1.75 C4.977,1.75 4.32,1.923 3.719,2.27 C3.117,2.616 2.634,3.099 2.27,3.719 C1.923,4.339 1.75,4.995 1.75,5.688 C1.75,6.38 1.923,7.036 2.27,7.656 C2.634,8.276 3.117,8.759 3.719,9.105 C4.32,9.452 4.977,9.625 5.688,9.625 Z" fill="#64748B"/>
    </svg>
    <span class="search-placeholder">搜索地点、坐标、图层...</span>
  </div>
</template>

<script setup>
</script>

<style scoped>
.search-bar {
  position: absolute;
  top: 80px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  display: flex;
  align-items: center;
  width: 256px;
  height: 50px;
  padding: 8px 8px 9px 40px;
  background: #0F172A;
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-lg);
}

.search-icon {
  position: absolute;
  left: 12px;
  width: 14px;
  height: 14px;
  flex-shrink: 0;
}

.search-placeholder {
  font-size: var(--font-ui-md);
  font-weight: 500;
  color: var(--color-text-muted);
  line-height: 20px;
  white-space: nowrap;
  cursor: text;
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .search-bar {
    top: 56px;
    width: calc(100% - 96px);
    max-width: 320px;
    height: 40px;
    padding: 6px 8px 6px 36px;
  }

  .search-icon {
    left: 10px;
    width: 14px;
    height: 14px;
  }
}

@media (max-width: 480px) and (orientation: portrait) {
  .search-bar {
    width: calc(100% - 80px);
  }
}
</style>
