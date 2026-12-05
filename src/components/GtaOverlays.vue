<template>
    <!-- GTA 开放世界小地图雷达 + 屏幕准星 + 近距地标互动提示 + 环形武器轮盘 -->
    <aside id="gta-radar-wrap" class="gta-radar-wrap" aria-label="开放世界实时雷达" hidden>
      <div class="gta-radar-frame">
        <canvas id="gta-radar" width="144" height="144"></canvas>
      </div>
      <div class="gta-controls-legend">
        <span><kbd>WASD</kbd>移动</span>
        <span><kbd>Shift</kbd>冲刺</span>
        <span><kbd>Space</kbd>跳跃</span>
        <span><kbd>右键</kbd>瞄准</span>
      </div>
    </aside>

    <div id="aim-reticle" class="aim-reticle" aria-hidden="true" hidden>
      <i class="ar-top"></i><i class="ar-right"></i><i class="ar-bottom"></i><i class="ar-left"></i>
      <span class="ar-dot"></span>
    </div>

    <div id="interact-prompt" class="interact-prompt glass" role="status" aria-live="polite" hidden>
      <kbd>E</kbd>
      <strong id="interact-name">极光水晶城堡</strong>
      <span id="interact-action">释放城堡皇家礼花</span>
    </div>

    <section id="weapon-wheel" class="weapon-wheel" role="dialog" aria-label="装备武器轮盘" hidden>
      <div class="ww-backdrop"></div>
      <div class="ww-dial">
        <div class="ww-ring"></div>
        <button type="button" class="ww-sector ww-n active" data-wheel-slot="0">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19 5 9 15M6 12l6 6M5 19l3-3"/></svg>
          <strong>极光霜刃</strong>
          <small>1 · 近战三连斩</small>
        </button>
        <button type="button" class="ww-sector ww-e" data-wheel-slot="1">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 11h14l3 2-1 2h-6l-2 4H8l1-4H4zM17 11V9h2"/></svg>
          <strong>皇家雪炮</strong>
          <small>2 · 高速冰霜弹</small>
        </button>
        <button type="button" class="ww-sector ww-s" data-wheel-slot="2">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 19 15 9M16 4l1.2 2.8L20 8l-2.8 1.2L16 12l-1.2-2.8L12 8l2.8-1.2z"/></svg>
          <strong>极光星杖</strong>
          <small>3 · 追踪星法球</small>
        </button>
        <button type="button" class="ww-sector ww-w" data-wheel-slot="3">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 14 15 6l3 4-11 8-3-4Zm11-8 4-1-1 4"/></svg>
          <strong>盛典礼花炮</strong>
          <small>4 · 烟花重爆破</small>
        </button>
        <div class="ww-center">
          <span id="ww-tag">近战连斩</span>
          <h3 id="ww-title">极光霜刃</h3>
          <p id="ww-desc">三段冰刃连斩 · 终结旋风击飞</p>
          <div class="ww-stats">
            <div><label>威力</label><i><b id="ww-stat-power" style="width:84%"></b></i></div>
            <div><label>射速</label><i><b id="ww-stat-speed" style="width:92%"></b></i></div>
            <div><label>射程</label><i><b id="ww-stat-range" style="width:38%"></b></i></div>
          </div>
          <small class="ww-tip">点击或按 1–4 装备 · 再次按 Q 关闭</small>
        </div>
      </div>
    </section>
</template>
