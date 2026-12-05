<script setup>
import { onMounted } from 'vue';
import { bootScene } from './engine/scene.js';

import SceneLayer from './components/SceneLayer.vue';
import LetterOverlay from './components/LetterOverlay.vue';
import WishModal from './components/WishModal.vue';
import WorldTooltip from './components/WorldTooltip.vue';
import CinemaExit from './components/CinemaExit.vue';
import TopBar from './components/TopBar.vue';
import SettingsPanel from './components/SettingsPanel.vue';
import MagicDock from './components/MagicDock.vue';
import ShowStageBar from './components/ShowStageBar.vue';
import QuickHintBar from './components/QuickHintBar.vue';
import BottomRail from './components/BottomRail.vue';
import PhotoBrowse from './components/PhotoBrowse.vue';
import Gallery from './components/Gallery.vue';
import GtaOverlays from './components/GtaOverlays.vue';
import SystemOverlays from './components/SystemOverlays.vue';

// DOM 由 Vue 挂载完成后再启动 Three.js 引擎，保证所有 id 节点都已存在。
onMounted(() => {
  bootScene();
});
</script>

<template>
  <div class="fallback-scene" aria-hidden="true">
    <div class="fallback-aurora"></div>
    <div class="fallback-tree"></div>
  </div>
  <main id="experience" aria-label="可交互的中文 3D 圣诞奇境">
    <SceneLayer />
    <LetterOverlay />
    <WishModal />
    <WorldTooltip />
    <CinemaExit />
    <TopBar />
    <SettingsPanel />
    <MagicDock />
    <ShowStageBar />
    <QuickHintBar />
    <BottomRail />
    <PhotoBrowse />
    <Gallery />
    <GtaOverlays />
    <SystemOverlays />
  </main>
</template>
