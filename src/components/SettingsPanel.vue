<template>
    <!-- 右侧工具与场景设置浮窗 -->
    <section id="settings-panel" class="settings-panel glass" aria-label="场景设置" hidden>
      <div class="panel-heading"><div><p>ATELIER CONTROLS</p><h2>奇境工具与设置</h2></div><button id="settings-close" class="close-button" type="button" aria-label="关闭设置">×</button></div>
      <div class="toolbox-grid" aria-label="快捷工具">
        <button id="letter-toggle" class="tool-tile" type="button"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="1.5"/><path d="m3.5 6.5 8.5 6.5 8.5-6.5"/></svg><span>圣诞来信</span></button>
        <button id="sound-toggle" class="tool-tile" type="button" aria-pressed="false"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 9v6h4l5 4V5L9 9H5Z"/><path class="sound-waves" d="M17 9c1.4 1.6 1.4 4.4 0 6"/></svg><span>场景音效</span></button>
        <button id="capture-toggle" class="tool-tile" type="button"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h4l2-3h4l2 3h4v13H4V7Z"/><circle cx="12" cy="13" r="4"/></svg><span>拍明信片</span></button>
        <button id="reset-camera" class="tool-tile" type="button"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 11a8 8 0 1 1 2.3 6M4 5v6h6"/></svg><span>重置全景</span></button>
        <button id="wand-toggle" class="tool-tile" type="button" aria-pressed="true"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m5 19 12-12M14 4l1-2M19 8l2-1M17 14l2 1"/></svg><span>指针魔法</span></button>
        <button id="fullscreen-toggle" class="tool-tile" type="button"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M8 3H3v5M16 3h5v5M8 21H3v-5M16 21h5v-5"/></svg><span>全屏奇境</span></button>
      </div>
      <div class="settings-row-pair">
        <div class="settings-field">
          <label class="setting-label" for="quality-select">画面品质</label>
          <select id="quality-select">
            <option value="auto">智能自适应</option>
            <option value="ultra">电影超清 (Ultra)</option>
            <option value="high">高画质 (High)</option>
            <option value="medium">均衡流畅 (Medium)</option>
            <option value="low">极速节能 (Low)</option>
          </select>
        </div>
        <div class="settings-field">
          <label class="setting-label" for="volume-control">总音量 <output id="volume-value">60%</output></label>
          <input id="volume-control" type="range" min="0" max="100" value="60" aria-label="总音量">
        </div>
      </div>
      <label class="toggle-row"><span>减少动态效果</span><input id="motion-toggle" type="checkbox"><span class="toggle-track" aria-hidden="true"></span></label>
      <div class="asset-import-box">
        <input id="asset-import-input" type="file" accept=".glb,.gltf,.hdr" multiple hidden>
        <button id="asset-import-btn" class="asset-import-btn" type="button">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3 4 7.5v9L12 21l8-4.5v-9L12 3Zm0 0v9m0 0 8-4.5M12 12 4 7.5"/></svg>
          <span>导入 3D 模型 (.glb) / HDRI (.hdr)</span>
        </button>
        <small>支持将本地 .glb 或 .hdr 文件直接拖入画面实时替换</small>
      </div>
      <div class="camera-presets" aria-label="电影镜头章节">
        <p class="setting-label">镜头章节</p>
        <button type="button" data-camera="panorama" class="active">01 · 奇境全景</button>
        <button type="button" data-camera="photos">02 · 悬浮画廊</button>
        <button type="button" data-camera="train">03 · 极地列车</button>
        <button type="button" data-camera="ferris">04 · 极光摩天轮</button>
        <button type="button" data-camera="carousel">05 · 旋转木马</button>
        <button type="button" data-camera="star">06 · 水晶星尖</button>
      </div>
    </section>
</template>
