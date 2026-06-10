<template>
  <div class="app-container">
    <!-- Cesium 3D 地球/地图 -->
    <CesiumMap ref="cesiumMapRef" />

    <!-- 顶部 Header -->
    <TopHeader />

    <!-- 主导航 -->
    <MainNav />

    <!-- 中间搜索栏 -->
    <SearchBar />

    <!-- 左侧边栏 -->
    <LeftSidebar />

    <!-- 地图工具栏 -->
    <MapToolbar />

    <!-- 吸附按钮 -->
    <SnapButton />

    <!-- 右侧图层控制面板 -->
    <RightSidebar />

    <!-- 图例面板 -->
    <LegendPanel />

    <!-- 底部状态栏 -->
    <FooterBar />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CesiumMap from './components/CesiumMap.vue'
import TopHeader from './components/TopHeader.vue'
import MainNav from './components/MainNav.vue'
import SearchBar from './components/SearchBar.vue'
import LeftSidebar from './components/LeftSidebar.vue'
import RightSidebar from './components/RightSidebar.vue'
import LegendPanel from './components/LegendPanel.vue'
import MapToolbar from './components/MapToolbar.vue'
import SnapButton from './components/SnapButton.vue'
import FooterBar from './components/FooterBar.vue'

const cesiumMapRef = ref(null)
</script>

<style scoped>
.app-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: #0f172a;
}
</style>
