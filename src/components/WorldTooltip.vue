<template>
    <!-- 3D 世界坐标空间标注（支持智能左右翻转防溢出） -->
    <div id="world-tooltip" class="world-tooltip" aria-hidden="true" hidden>
      <span class="wt-dot"></span>
      <span class="wt-line"></span>
      <div class="wt-card">
        <div class="wt-head">
          <em id="wt-tag" class="wt-tag">地标</em>
          <strong id="wt-title">水晶星尖</strong>
        </div>
        <small id="wt-hint">点击召唤北极流星雨</small>
      </div>
    </div>
</template>
