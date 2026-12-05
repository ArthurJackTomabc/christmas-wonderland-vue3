<template>
    <div id="hand-cursor" class="hand-cursor" aria-hidden="true" hidden><span></span><strong>识别到手部</strong></div>
    <div id="photo-gesture-guide" class="photo-gesture-guide" role="status" hidden>
      <span>3D 悬浮画廊手势</span><strong>左右挥手切换 · 滚轮翻页 · 移动手掌选定</strong><small>点击或捏合放大 · 握拳返回 · 单指环绕</small>
    </div>
    <nav id="photo-browse-controls" class="photo-browse-controls glass" aria-label="3D 悬浮画廊浏览控制" hidden>
      <div class="photo-wall-meta">
        <span id="photo-wall-index">01 / 08</span>
        <strong id="photo-wall-title">炉火旁的圣诞</strong>
        <small id="photo-wall-desc">千万盏微小的灯，照亮同一个叫做家的地方。</small>
      </div>
      <div id="photo-wall-dots" class="photo-wall-dots" aria-label="快速切换悬浮照片"></div>
      <div class="photo-wall-actions">
        <button id="photo-prev-frame" type="button" aria-label="上一张照片">← <span>上一张</span></button>
        <button id="photo-open-frame" class="photo-open-frame" type="button">高清大图 ✦</button>
        <button id="photo-next-frame" type="button" aria-label="下一张照片"><span>下一张</span> →</button>
        <button id="photo-back-panorama" type="button" aria-label="返回奇境全景">返回全景</button>
      </div>
    </nav>
</template>
