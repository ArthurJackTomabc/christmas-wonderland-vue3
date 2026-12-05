<template>
    <section id="gallery" class="gallery-overlay" role="dialog" aria-modal="true" aria-labelledby="gallery-title" hidden>
      <header class="gallery-header">
        <div><p>NORTH POLE ARCHIVE · VOL. I</p><h2 id="gallery-title">冬日 <em>摄影集</em></h2></div>
        <button id="gallery-close" class="gallery-close" type="button" aria-label="关闭摄影集">×</button>
      </header>
      <div class="gallery-toolbar">
        <p>收藏光、落雪，以及每一个圣诞心愿。</p>
        <div class="gallery-filters" aria-label="筛选照片">
          <button type="button" data-filter="all" class="active" aria-pressed="true">全部</button>
          <button type="button" data-filter="christmas" aria-pressed="false">圣诞</button>
          <button type="button" data-filter="nature" aria-pressed="false">冬景</button>
          <button type="button" data-filter="captures" aria-pressed="false">我的收藏 <span id="capture-count">0</span></button>
        </div>
        <input id="gallery-upload-input" type="file" accept="image/*" multiple hidden>
        <button id="gallery-upload-btn" class="gallery-action" type="button"><span>上传照片挂上树</span><b>↑</b></button>
        <button id="gallery-capture" class="gallery-action" type="button"><span>收藏当前场景</span><b>＋</b></button>
      </div>
      <div class="gallery-scroll"><div id="gallery-grid" class="gallery-grid" aria-live="polite"></div></div>
      <footer class="gallery-footer"><span>照片来源 · 私人珍藏 · 场景收藏仅保留在当前标签页</span><span>3D 悬浮画廊中的相框可直接滚轮切换与点击放大</span></footer>
      <div id="photo-viewer" class="photo-viewer" hidden>
        <button id="viewer-close" class="gallery-close" type="button" aria-label="关闭放大照片">×</button>
        <button id="photo-prev" class="viewer-arrow prev" type="button" aria-label="上一张照片">←</button>
        <figure class="viewer-figure">
          <div class="viewer-image-wrap"><img id="photo-full" alt=""></div>
          <figcaption><div><p id="photo-kicker"></p><h3 id="photo-title"></h3><span id="photo-description"></span></div><div class="viewer-actions"><button id="viewer-slideshow" class="viewer-slideshow" type="button">自动放映 ▶</button><a id="photo-source" href="#" target="_blank" rel="noopener noreferrer" hidden>照片来源 ↗</a><a id="photo-download" href="/photos/new/memory-01.webp" download>下载明信片 ↓</a></div></figcaption>
          <div id="viewer-filmstrip" class="viewer-filmstrip" aria-label="照片缩略图胶片条"></div>
        </figure>
        <button id="photo-next" class="viewer-arrow next" type="button" aria-label="下一张照片">→</button>
      </div>
    </section>
</template>
