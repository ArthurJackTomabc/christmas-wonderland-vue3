<template>
    <!-- 底部零碰撞安全区总控轨（居中电影浮岛 + 右侧摄像头手势自适应共处） -->
    <div class="bottom-hud-rail ui-reveal">
      <div class="bottom-rail-spacer" aria-hidden="true"></div>

      <nav class="cinema-dock glass" aria-label="电影镜头与魔法总控">
        <div class="chapter-rail">
          <button type="button" data-camera="panorama" class="active"><span>01</span>全景</button>
          <button type="button" data-camera="photos"><span>02</span>画廊</button>
          <button type="button" data-camera="heartwall"><span>♥</span>爱心墙</button>
          <button type="button" data-camera="train"><span>03</span>列车</button>
          <button type="button" data-camera="ferris"><span>04</span>摩天轮</button>
          <button type="button" data-camera="carousel"><span>05</span>木马</button>
          <button type="button" data-camera="star"><span>06</span>星尖</button>
        </div>
        <span class="dock-sep" aria-hidden="true"></span>
        <button id="explore-toggle" class="tour-btn explore-mode-btn" type="button" aria-pressed="false" aria-label="进入开放世界自由探索与战斗">
          <svg class="btn-glyph" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="5.5" r="2.4"/><path d="M9.5 11.2 12 9.5l2.5 1.7 3.2-.6M12 9.5v5.2l-3.4 4.8M12 14.7l3.2 4.8M8.8 11.8 6.5 14.2"/></svg>
          <strong>开放探索</strong>
        </button>
        <button id="grand-show-toggle" class="tour-btn grand-show-btn" type="button" aria-pressed="false" aria-label="播放 36 秒圣诞奇境盛典大秀（大拇指点赞手势也可直接开启）" title="点击或比出大拇指点赞手势开启盛典大秀">
          <svg class="btn-glyph" viewBox="0 0 24 24" aria-hidden="true"><path d="m12 2.5 2.1 6.4 6.4 2.1-6.4 2.1-2.1 6.4-2.1-6.4-6.4-2.1 6.4-2.1L12 2.5Z"/></svg>
          <strong>盛典大秀</strong>
        </button>
        <button id="tour-toggle" class="tour-btn" type="button" aria-pressed="false" aria-label="一键电影镜头巡礼">
          <svg class="btn-glyph" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="8.5"/><path d="M10 8.8 15.5 12 10 15.2V8.8Z"/></svg>
          <strong>漫游</strong>
        </button>
        <button id="magic-drawer-toggle" class="magic-drawer-btn" type="button" aria-expanded="false" aria-controls="magic-dock">
          <svg class="btn-glyph" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3v4M12 17v4M3 12h4M17 12h4M5.8 5.8l2.8 2.8M15.4 15.4l2.8 2.8M18.2 5.8l-2.8 2.8M8.6 15.4l-2.8 2.8"/></svg>
          <strong>魔法手势</strong>
        </button>
      </nav>

      <!-- GTA 开放世界底部装备快切与操作栏（仅在开放探索模式显示） -->
      <nav id="gta-weapon-bar" class="gta-weapon-bar glass" aria-label="开放世界装备与攻击快捷栏" hidden>
        <button type="button" class="gw-slot active" data-weapon="0">
          <em>1</em>
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19 5 9 15M6 12l6 6M5 19l3-3"/></svg>
          <span>霜刃</span>
        </button>
        <button type="button" class="gw-slot" data-weapon="1">
          <em>2</em>
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 11h14l3 2-1 2h-6l-2 4H8l1-4H4zM17 11V9h2"/></svg>
          <span>雪炮</span>
        </button>
        <button type="button" class="gw-slot" data-weapon="2">
          <em>3</em>
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 19 15 9M16 4l1.2 2.8L20 8l-2.8 1.2L16 12l-1.2-2.8L12 8l2.8-1.2z"/></svg>
          <span>星杖</span>
        </button>
        <button type="button" class="gw-slot" data-weapon="3">
          <em>4</em>
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 14 15 6l3 4-11 8-3-4Zm11-8 4-1-1 4"/></svg>
          <span>礼花炮</span>
        </button>
        <span class="dock-sep" aria-hidden="true"></span>
        <button id="gta-wheel-btn" type="button" class="gw-action"><span>装备轮盘</span><kbd>Q</kbd></button>
        <button id="gta-attack-btn" type="button" class="gw-action gw-fire"><span>攻击</span><kbd>左键</kbd></button>
        <button id="gta-exit-btn" type="button" class="gw-action gw-exit"><span>返回全景</span><kbd>F</kbd></button>
      </nav>

      <div class="bottom-rail-right">
        <section id="camera-panel" class="camera-panel glass" aria-label="摄像头手势控制">
          <div class="camera-heading">
            <div><span class="camera-status-dot" id="camera-dot"></span><span id="camera-status">12 种手势</span></div>
            <button id="camera-close" class="close-button" type="button" aria-label="关闭摄像头" hidden>×</button>
          </div>
          <div id="camera-stage" class="camera-stage">
            <canvas id="hand-canvas" width="320" height="180" aria-label="本地摄像头与手部关键点预览"></canvas>
            <div id="camera-placeholder" class="camera-placeholder">
              <svg viewBox="0 0 48 48" aria-hidden="true"><path d="M24 22v-9a3 3 0 0 1 6 0v8-12a3 3 0 0 1 6 0v13-10a3 3 0 0 1 6 0v15c0 9-6 15-15 15h-2c-5 0-8-2-11-6L7 26a3 3 0 0 1 5-4l6 6V10a3 3 0 0 1 6 0v12Z"/></svg>
              <p>纯本地识别 · 视频不上传</p>
            </div>
            <div id="gesture-badge" class="gesture-badge" hidden><span></span><strong>张开手掌</strong></div>
          </div>
          <button id="camera-enable" class="camera-enable" type="button">
            <svg class="btn-glyph" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="6.5" width="13.5" height="11" rx="2"/><path d="m16.5 10.5 4.5-2.5v8l-4.5-2.5"/></svg>
            <span>手势摄像头</span>
          </button>
          <p id="camera-message" class="camera-message" role="status">12 种单/双手手势 · 纯本地运行</p>
        </section>
      </div>
    </div>
</template>
