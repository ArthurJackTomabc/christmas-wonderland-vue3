<template>
    <!-- 盛典大秀实时幕次进度条 -->
    <div id="show-stage-bar" class="show-stage-bar glass ui-reveal" role="status" aria-live="polite" hidden>
      <div class="show-stage-meta">
        <span class="show-live-dot" aria-hidden="true"></span>
        <strong id="show-stage-act">第一幕 · 极光城堡与圣诞雪橇启幕</strong>
        <span id="show-stage-time">00:00 / 00:36</span>
        <button id="show-stage-stop" class="show-stage-stop" type="button">结束大秀</button>
      </div>
      <div class="show-stage-track"><span id="show-stage-fill"></span></div>
    </div>
</template>
