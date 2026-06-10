<template>
  <header class="top-header">
    <!-- Logo & 标题 -->
    <div class="logo-section">
      <!-- Logo 图标 -->
      <div class="logo-icon">
        <svg width="16" height="11" viewBox="0 0 16 11" fill="none">
          <path d="M7.38,0.165 C7.708,-0.054 8.045,-0.054 8.392,0.165 C9.03,0.621 9.732,0.858 10.497,0.876 C11.263,0.84 11.965,0.603 12.603,0.165 C12.985,-0.072 13.35,-0.054 13.696,0.22 C14.098,0.548 14.553,0.776 15.064,0.903 C15.301,0.958 15.483,1.086 15.611,1.286 C15.738,1.487 15.775,1.705 15.72,1.942 C15.665,2.179 15.538,2.362 15.337,2.489 C15.137,2.617 14.918,2.653 14.681,2.599 C13.988,2.416 13.46,2.188 13.095,1.915 C12.275,2.371 11.409,2.608 10.497,2.626 C9.604,2.571 8.875,2.398 8.31,2.106 C8.146,2.034 8,1.961 7.872,1.888 C7.745,1.961 7.599,2.034 7.435,2.106 C6.87,2.398 6.14,2.571 5.247,2.626 C4.336,2.608 3.479,2.371 2.677,1.915 C2.294,2.188 1.756,2.416 1.064,2.599 C0.827,2.653 0.608,2.617 0.407,2.489 C0.207,2.362 0.079,2.179 0.025,1.942 C-0.03,1.705 0.006,1.487 0.134,1.286 C0.262,1.086 0.444,0.958 0.681,0.903 C1.191,0.776 1.647,0.548 2.048,0.22 C2.394,-0.054 2.759,-0.072 3.142,0.165 C3.78,0.603 4.482,0.84 5.247,0.876 C6.031,0.858 6.742,0.621 7.38,0.165 Z" :fill="iconColor" transform="translate(0,4.125) scale(0.9)"/>
          <path d="M7.38,0.165 C7.708,-0.054 8.045,-0.054 8.392,0.165 C9.03,0.621 9.732,0.858 10.497,0.876 C11.263,0.84 11.965,0.603 12.603,0.165 C12.985,-0.072 13.35,-0.054 13.696,0.22 C14.098,0.548 14.553,0.776 15.064,0.903 C15.301,0.958 15.483,1.086 15.611,1.286 C15.738,1.487 15.775,1.705 15.72,1.942 C15.665,2.179 15.538,2.362 15.337,2.489 C15.137,2.617 14.918,2.653 14.681,2.599 C13.988,2.416 13.46,2.188 13.095,1.915 C12.275,2.371 11.409,2.608 10.497,2.626 C9.604,2.571 8.875,2.398 8.31,2.106 C8.146,2.034 8,1.961 7.872,1.888 C7.745,1.961 7.599,2.034 7.435,2.106 C6.87,2.398 6.14,2.571 5.247,2.626 C4.336,2.608 3.479,2.371 2.677,1.915 C2.294,2.188 1.756,2.416 1.064,2.599 C0.827,2.653 0.608,2.617 0.407,2.489 C0.207,2.362 0.079,2.179 0.025,1.942 C-0.03,1.705 0.006,1.487 0.134,1.286 C0.262,1.086 0.444,0.958 0.681,0.903 C1.191,0.776 1.647,0.548 2.048,0.22 C2.394,-0.054 2.759,-0.072 3.142,0.165 C3.78,0.603 4.482,0.84 5.247,0.876 C6.031,0.858 6.742,0.621 7.38,0.165 Z" :fill="iconColor"/>
          <path d="M7.38,0.165 C7.708,-0.054 8.045,-0.054 8.392,0.165 C9.03,0.621 9.732,0.858 10.497,0.876 C11.263,0.84 11.965,0.603 12.603,0.165 C12.985,-0.072 13.35,-0.054 13.696,0.22 C14.098,0.548 14.553,0.776 15.064,0.903 C15.301,0.958 15.483,1.086 15.611,1.286 C15.738,1.487 15.775,1.705 15.72,1.942 C15.665,2.179 15.538,2.362 15.337,2.489 C15.137,2.617 14.918,2.653 14.681,2.599 C13.988,2.416 13.46,2.188 13.095,1.915 C12.275,2.371 11.409,2.608 10.497,2.626 C9.604,2.571 8.875,2.398 8.31,2.106 C8.146,2.034 8,1.961 7.872,1.888 C7.745,1.961 7.599,2.034 7.435,2.106 C6.87,2.398 6.14,2.571 5.247,2.626 C4.336,2.608 3.479,2.371 2.677,1.915 C2.294,2.188 1.756,2.416 1.064,2.599 C0.827,2.653 0.608,2.617 0.407,2.489 C0.207,2.362 0.079,2.179 0.025,1.942 C-0.03,1.705 0.006,1.487 0.134,1.286 C0.262,1.086 0.444,0.958 0.681,0.903 C1.191,0.776 1.647,0.548 2.048,0.22 C2.394,-0.054 2.759,-0.072 3.142,0.165 C3.78,0.603 4.482,0.84 5.247,0.876 C6.031,0.858 6.742,0.621 7.38,0.165 Z" :fill="iconColor" transform="translate(0,-4.125) scale(0.9)"/>
        </svg>
      </div>
      <!-- 标题 -->
      <h1 class="app-title">AI防火塔智能布点</h1>
    </div>

    <!-- 右侧控件区域 -->
    <div class="right-controls">
      <!-- 搜索栏 -->
      <div class="search-input">
        <svg class="search-icon" width="14" height="14" viewBox="0 0 14 14" fill="none">
          <path d="M3.5,1.75 C3.518,1.258 3.691,0.848 4.02,0.52 C4.348,0.191 4.758,0.018 5.25,0 L9.625,0 L9.625,3.5 C9.625,3.755 9.707,3.965 9.871,4.129 C10.035,4.293 10.245,4.375 10.5,4.375 L14,4.375 L14,12.25 C13.982,12.742 13.808,13.152 13.48,13.48 C13.152,13.809 12.742,13.982 12.25,14 L5.25,14 C4.758,13.982 4.348,13.809 4.02,13.48 C3.691,13.152 3.518,12.742 3.5,12.25 L3.5,9.188 L8.258,9.188 L7.191,10.254 C6.936,10.564 6.936,10.874 7.191,11.184 C7.501,11.439 7.811,11.439 8.121,11.184 L10.309,8.996 C10.564,8.686 10.564,8.376 10.309,8.066 L8.121,5.879 C7.811,5.624 7.501,5.624 7.191,5.879 C6.936,6.189 6.936,6.499 7.191,6.809 L8.258,7.875 L3.5,7.875 L3.5,1.75 Z" fill="white"/>
        </svg>
        <span class="search-placeholder">加载演示数据</span>
      </div>

      <!-- 位置下拉 -->
      <div class="location-dropdown">
        <span class="location-text">湖北十堰市郧西国家自然保护区02 (4图层)</span>
        <svg width="11" height="6" viewBox="0 0 11 6" fill="none">
          <path d="M4.711,5.789 C4.867,5.93 5.047,6 5.25,6 C5.453,6 5.633,5.93 5.789,5.789 L10.289,1.289 C10.43,1.133 10.5,0.953 10.5,0.75 C10.5,0.547 10.43,0.367 10.289,0.211 C10.133,0.07 9.953,0 9.75,0 C9.547,0 9.367,0.07 9.211,0.211 L5.25,4.195 L1.289,0.211 C1.133,0.07 0.953,0 0.75,0 C0.547,0 0.367,0.07 0.211,0.211 C0.07,0.367 0,0.547 0,0.75 C0,0.953 0.07,1.133 0.211,1.289 L4.711,5.789 Z" :fill="textSecondary"/>
        </svg>
      </div>

      <!-- 通知按钮 -->
      <button class="icon-btn" aria-label="通知">
        <svg width="13" height="14" viewBox="0 0 13 14" fill="none">
          <path d="M6.136,0 C5.881,0 5.671,0.082 5.507,0.246 C5.343,0.41 5.261,0.62 5.261,0.875 L5.261,1.367 C4.24,1.549 3.411,2.014 2.773,2.762 C2.116,3.509 1.779,4.411 1.761,5.469 L1.761,6.371 C1.743,7.647 1.342,8.786 0.558,9.789 L0.148,10.309 C-0.016,10.527 -0.044,10.755 0.066,10.992 C0.193,11.229 0.394,11.357 0.667,11.375 L11.605,11.375 C11.878,11.357 12.079,11.229 12.206,10.992 C12.297,10.755 12.27,10.527 12.124,10.309 L11.714,9.789 C10.93,8.786 10.529,7.647 10.511,6.371 L10.511,5.469 C10.493,4.411 10.155,3.509 9.499,2.762 C8.861,2.014 8.032,1.549 7.011,1.367 L7.011,0.875 C7.011,0.62 6.929,0.41 6.765,0.246 C6.601,0.082 6.391,0 6.136,0 Z M6.136,2.625 L6.355,2.625 C7.157,2.643 7.831,2.917 8.378,3.445 C8.907,3.992 9.18,4.667 9.198,5.469 L9.198,6.371 C9.198,7.72 9.563,8.951 10.292,10.063 L1.98,10.063 C2.691,8.951 3.055,7.72 3.073,6.371 L3.073,5.469 C3.092,4.667 3.365,3.992 3.894,3.445 C4.441,2.917 5.115,2.643 5.917,2.625 L6.136,2.625 Z M7.886,12.25 L6.136,12.25 L4.386,12.25 C4.386,12.724 4.559,13.134 4.905,13.48 C5.252,13.827 5.662,14 6.136,14 C6.61,14 7.02,13.827 7.366,13.48 C7.713,13.134 7.886,12.724 7.886,12.25 Z" :fill="textSecondary"/>
        </svg>
      </button>

      <!-- 用户按钮 -->
      <button class="icon-btn profile-btn" aria-label="个人中心">
        <svg width="13" height="14" viewBox="0 0 13 14" fill="none">
          <path d="M6.125,7 C6.763,7 7.346,6.845 7.875,6.535 C8.404,6.225 8.832,5.797 9.16,5.25 C9.47,4.703 9.625,4.12 9.625,3.5 C9.625,2.88 9.47,2.297 9.16,1.75 C8.832,1.203 8.404,0.775 7.875,0.465 C7.346,0.155 6.763,0 6.125,0 C5.487,0 4.904,0.155 4.375,0.465 C3.846,0.775 3.418,1.203 3.09,1.75 C2.78,2.297 2.625,2.88 2.625,3.5 C2.625,4.12 2.78,4.703 3.09,5.25 C3.418,5.797 3.846,6.225 4.375,6.535 C4.904,6.845 5.487,7 6.125,7 Z M4.867,8.313 C3.5,8.349 2.352,8.823 1.422,9.734 C0.51,10.664 0.036,11.813 0,13.18 C0,13.417 0.082,13.608 0.246,13.754 C0.392,13.918 0.583,14 0.82,14 L11.43,14 C11.667,14 11.858,13.918 12.004,13.754 C12.168,13.608 12.25,13.417 12.25,13.18 C12.214,11.813 11.74,10.664 10.828,9.734 C9.898,8.823 8.75,8.349 7.383,8.313 L4.867,8.313 Z" :fill="textSecondary"/>
        </svg>
      </button>
    </div>
  </header>
</template>

<script setup>
const iconColor = '#60A5FA'
const textSecondary = '#94A3B8'
</script>

<style scoped>
.top-header {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 64px;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  background: rgba(2, 6, 23, 0.8);
  border-bottom: 1px solid #1E293B;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

/* Logo & 标题 */
.logo-section {
  display: flex;
  align-items: center;
  gap: 0;
  min-width: 256px;
}

.logo-icon {
  width: 32px;
  height: 32px;
  border-radius: 9999px;
  background: rgba(59, 130, 246, 0.2);
  border: 1px solid #60A5FA;
  box-shadow: 0px 0px 10px 0px rgba(59, 130, 246, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.app-title {
  margin-left: 16px;
  font-family: var(--font-family-title);
  font-size: var(--font-title-lg);
  font-weight: 500;
  line-height: var(--font-title-lg-line);
  letter-spacing: 1px;
  background: linear-gradient(90deg, #60A5FA 0%, #67E8F9 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  white-space: nowrap;
}

/* 右侧控件 */
.right-controls {
  display: flex;
  align-items: center;
  gap: 0;
}

.search-input {
  display: flex;
  align-items: center;
  width: 148px;
  height: 39px;
  background: #409EFF;
  border-radius: var(--radius-sm);
  padding: 9px 12px;
  gap: 8px;
  margin-right: 16px;
}

.search-icon {
  flex-shrink: 0;
  width: 14px;
  height: 14px;
}

.search-placeholder {
  font-size: var(--font-ui-md);
  font-weight: 500;
  color: var(--color-white);
  line-height: 20px;
  white-space: nowrap;
}

.location-dropdown {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 38px;
  padding: 8px 12px;
  background: #0F172A;
  border: 1px solid #334155;
  border-radius: var(--radius-sm);
  margin-right: 16px;
}

.location-text {
  font-size: var(--font-ui-md);
  font-weight: 500;
  color: var(--color-text-primary);
  line-height: 20px;
  max-width: 200px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.icon-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: var(--radius-full);
  background: #1E293B;
  transition: background 0.2s;
}

.icon-btn:hover {
  background: #334155;
}

.profile-btn {
  background: #334155;
  border: 1px solid #475569;
  margin-left: 16px;
}

.profile-btn:hover {
  background: #475569;
}

/* ========== 移动端竖屏适配 ========== */
@media (max-width: 768px) and (orientation: portrait) {
  .top-header {
    height: 48px;
    padding: 0 12px;
  }

  .logo-icon {
    width: 28px;
    height: 28px;
  }

  .app-title {
    margin-left: 8px;
    font-size: 16px;
    line-height: 22px;
    letter-spacing: 0.5px;
  }

  .search-input {
    width: auto;
    height: 32px;
    padding: 6px 10px;
    margin-right: 8px;
  }

  .search-placeholder {
    font-size: 12px;
  }

  .location-dropdown {
    height: 32px;
    padding: 6px 8px;
    margin-right: 8px;
    max-width: 120px;
  }

  .location-text {
    font-size: 12px;
    max-width: 100px;
  }

  .icon-btn {
    width: 28px;
    height: 28px;
  }

  .profile-btn {
    margin-left: 8px;
  }
}

@media (max-width: 480px) and (orientation: portrait) {
  .app-title {
    font-size: 14px;
  }

  .search-input {
    display: none;
  }

  .location-dropdown {
    display: none;
  }
}
</style>
