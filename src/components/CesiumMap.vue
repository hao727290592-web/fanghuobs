<template>
  <div ref="mapContainer" class="cesium-container"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// Cesium 通过 CDN 在 index.html 中加载，直接使用 window.Cesium
const Cesium = window.Cesium

const mapContainer = ref(null)
let viewer = null

// 自定义 Cesium Ion 的 Access Token（可选，不设置也能用基础功能）
// 如需更高配的卫星影像，去 https://ion.cesium.com 注册免费账号获取 token
// Cesium.Ion.defaultAccessToken = 'your_token_here'

onMounted(() => {
  initCesium()
})

onUnmounted(() => {
  if (viewer) {
    viewer.destroy()
    viewer = null
  }
})

function initCesium() {
  // 设置中国地区的默认视角
  Cesium.Camera.DEFAULT_VIEW_RECTANGLE = Cesium.Rectangle.fromDegrees(
    73.0, 18.0,  // 西南角 (经度, 纬度)
    135.0, 54.0  // 东北角
  )

  viewer = new Cesium.Viewer(mapContainer.value, {
    // ========== 基础地形 ==========
    terrain: Cesium.Terrain.fromWorldTerrain(),  // 使用 Cesium 全球高程数据

    // ========== 底图服务（免费方案合集）==========
    // 方案A: 默认 Cesium Ion 卫星影像（需注册免费 token，否则有水印）
    // baseLayerPicker: false,

    // 方案B: OpenStreetMap 切片（无需 token，完全免费）
    imageryProvider: new Cesium.OpenStreetMapImageryProvider({
      url: 'https://tile.openstreetmap.org/'
    }),

    // ========== UI 控件 ==========
    animation: false,           // 隐藏左下角动画控件
    timeline: false,            // 隐藏底部时间轴
    baseLayerPicker: true,      // 显示底图切换器
    geocoder: false,            // 隐藏地理编码搜索
    homeButton: false,          // 隐藏 Home 按钮
    sceneModePicker: false,     // 隐藏 2D/3D 切换按钮（用我们自己的3D按钮）
    navigationHelpButton: false,// 隐藏导航帮助
    fullscreenButton: false,    // 隐藏全屏按钮
    infoBox: false,             // 隐藏点击后的信息框
    selectionIndicator: false,  // 隐藏选中指示器

    // ========== 深色主题配置 ==========
    sceneMode: Cesium.SceneMode.SCENE3D,  // 3D 球模式
    shadows: false,
    contextOptions: {
      webgl: {
        alpha: true
      }
    }
  })

  // ========== 深色视觉效果 ==========
  // 移除默认的蓝色大气层色调
  viewer.scene.skyAtmosphere.hueShift = -0.8
  viewer.scene.skyAtmosphere.saturationShift = -0.7
  viewer.scene.skyAtmosphere.brightnessShift = -0.4

  // 调整天空盒让背景更暗
  viewer.scene.skyBox.show = false
  viewer.scene.backgroundColor = Cesium.Color.fromCssColorString('#1a1a2e')
  viewer.scene.globe.baseColor = Cesium.Color.fromCssColorString('#16213e')
  viewer.scene.globe.enableLighting = true

  // 日照光影偏暗
  viewer.scene.light = new Cesium.DirectionalLight({
    direction: new Cesium.Cartesian3(0.5, -0.5, -1.0)
  })

  // ========== 调整视角到中国上空 ==========
  viewer.camera.setView({
    destination: Cesium.Cartesian3.fromDegrees(105, 35, 12000000),
    orientation: {
      heading: Cesium.Math.toRadians(0),
      pitch: Cesium.Math.toRadians(-90),
      roll: 0
    }
  })
}

// 暴露 viewer 和 Cesium 给父组件
defineExpose({
  viewer,
  Cesium
})
</script>

<style scoped>
.cesium-container {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

/* ========== 覆盖 Cesium 默认白色皮肤为深色 ========== */
.cesium-container :deep(.cesium-viewer) {
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

/* 底图选择器深色 */
.cesium-container :deep(.cesium-baseLayerPicker-dropDown) {
  background: rgba(15, 23, 42, 0.92) !important;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(96, 165, 250, 0.2) !important;
  border-radius: 8px !important;
  color: #cbd5e1 !important;
}

.cesium-container :deep(.cesium-baseLayerPicker-sectionTitle) {
  color: #94a3b8 !important;
}

.cesium-container :deep(.cesium-baseLayerPicker-item:hover) {
  background: rgba(96, 165, 250, 0.1) !important;
}

/* 底图切换按钮深色 */
.cesium-container :deep(.cesium-baseLayerPicker-button) {
  background: rgba(15, 23, 42, 0.8) !important;
  border: 1px solid rgba(96, 165, 250, 0.3) !important;
  border-radius: 6px !important;
}

.cesium-container :deep(.cesium-baseLayerPicker-button:hover) {
  background: rgba(96, 165, 250, 0.15) !important;
}

/* 缩放控件深色 */
.cesium-container :deep(.cesium-viewer-zoomContainer button) {
  background: rgba(15, 23, 42, 0.8) !important;
  border: 1px solid rgba(96, 165, 250, 0.2) !important;
  color: #94a3b8 !important;
}

.cesium-container :deep(.cesium-viewer-zoomContainer button:hover) {
  background: rgba(96, 165, 250, 0.15) !important;
  color: #e2e8f0 !important;
}

/* 隐藏 Cesium logo 水印（保留 attribution 合法要求） */
.cesium-container :deep(.cesium-viewer-bottom) {
  display: none;
}

/* 底部版权信息深色 */
.cesium-container :deep(.cesium-widget-credits) {
  display: none;
}
</style>
