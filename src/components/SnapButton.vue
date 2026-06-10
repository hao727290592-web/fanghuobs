<template>
  <button class="snap-btn" aria-label="吸附">
    <svg width="8" height="8" viewBox="0 0 8 8" fill="none">
      <rect width="8" height="8" fill="#D8D8D8"/>
    </svg>
    <span class="snap-text">吸附</span>
  </button>
</template>

<script setup>
</script>

<style scoped>
.snap-btn {
  position: absolute;
  top: 139px;
  left: 1024px;
  z-index: 100;
  display: flex;
  align-items: center;
  height: 42px;
  padding: 6px 8px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-radius: var(--radius-lg);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  gap: 6px;
  transition: all 0.2s;
}

.snap-btn:hover {
  background: rgba(30, 41, 59, 0.6);
}

.snap-text {
  font-size: var(--font-ui-sm);
  font-weight: 500;
  line-height: 16px;
  color: var(--color-text-primary);
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .snap-btn {
    display: none;
  }
}
</style>
