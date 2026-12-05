<template>
    <!-- 顶部高定杂志感悬浮栏 -->
    <header class="top-spatial-bar ui-reveal">
      <div class="brand-pill">
        <div class="brand-text">
          <p class="brand-eyebrow">NORTH POLE ATELIER · MMXXVI</p>
          <h1>圣诞<em>奇境</em></h1>
          <span class="scene-state-row">
            <i class="state-pulse" aria-hidden="true"></i>
            <span id="scene-state">极光深冬 · 实时渲染</span>
            <button id="quality-pill" class="quality-pill" type="button" aria-label="切换画面品质">
              <em id="quality-pill-tier">电影超清</em>
              <b id="quality-pill-fps">60 FPS</b>
            </button>
          </span>
        </div>
        <div class="mood-bar glass" role="group" aria-label="一键切换光影氛围">
          <button type="button" data-mood="aurora" class="active"><i class="mood-orb orb-aurora"></i>极光</button>
          <button type="button" data-mood="bluehour"><i class="mood-orb orb-rose"></i>玫瑰蓝调</button>
          <button type="button" data-mood="moonlit"><i class="mood-orb orb-ice"></i>银月</button>
          <button type="button" data-mood="hearth"><i class="mood-orb orb-hearth"></i>炉火</button>
        </div>
      </div>

      <div class="top-right-cluster">
        <nav class="top-controls glass" aria-label="奇境核心控制">
          <button id="music-toggle" class="icon-button" type="button" aria-label="开启圣诞音乐" aria-pressed="false" data-tooltip="圣诞音乐 · B">
            <svg class="icon-music-note" viewBox="0 0 24 24" aria-hidden="true"><path d="M9 18V6l10-2v12M9 10l10-2"/><circle cx="6.5" cy="18" r="2.5"/><circle cx="16.5" cy="16" r="2.5"/></svg>
            <span class="music-eq" aria-hidden="true"><i></i><i></i><i></i></span>
          </button>
          <button id="wish-modal-toggle" class="icon-button" type="button" aria-label="写下圣诞心愿" data-tooltip="许愿放灯 · W">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3v2.5M6 6l1.8 1.8M18 6l-1.8 1.8M8 10h8l-1.2 8.2a2 2 0 0 1-2 1.8h-1.6a2 2 0 0 1-2-1.8L8 10Z"/></svg>
          </button>
          <button id="gallery-toggle" class="icon-button" type="button" aria-label="打开冬日摄影集" data-tooltip="冬日摄影集 · G">
            <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="4.5" width="18" height="15" rx="1.5"/><circle cx="9" cy="10" r="1.8"/><path d="m4 17 5-4 4 3 3-2 5 3.5"/></svg>
          </button>
          <span class="control-divider" aria-hidden="true"></span>
          <button id="cinema-toggle" class="icon-button tooltip-end" type="button" aria-label="沉浸观影模式" aria-pressed="false" data-tooltip="沉浸观影 · H">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M2 12s3.5-6.2 10-6.2S22 12 22 12s-3.5 6.2-10 6.2S2 12 2 12Z"/><circle cx="12" cy="12" r="2.6"/></svg>
          </button>
          <button id="settings-toggle" class="icon-button tooltip-end" type="button" aria-label="更多工具与场景设置" aria-expanded="false" aria-controls="settings-panel" data-tooltip="工具与设置">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h10M18 7h2M4 17h3M11 17h9M14 4.5v5M7 14.5v5"/></svg>
          </button>
        </nav>

        <!-- 鎏金礼盒进度胶囊 -->
        <section class="gift-quest glass" aria-label="五份心愿礼物任务">
          <div class="quest-info">
            <span class="quest-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24"><rect x="3.5" y="9" width="17" height="11.5" rx="2"/><path d="M2.5 9h19v3h-19zM12 9v11.5M12 9c-1.8 0-4.2-1-4.2-2.7 0-1.3 1.1-2.3 2.4-2.3 1.4 0 1.8 1.5 1.8 5zm0 0c1.8 0 4.2-1 4.2-2.7 0-1.3-1.1-2.3-2.4-2.3-1.4 0-1.8 1.5-1.8 5z"/></svg>
            </span>
            <strong id="gift-count">0 / 5</strong>
            <div class="quest-pips" id="gift-pips" aria-hidden="true">
              <i></i><i></i><i></i><i></i><i></i>
            </div>
            <div class="quest-progress" aria-hidden="true" hidden><span id="gift-progress"></span></div>
          </div>
          <button id="gift-locate" type="button"><span>寻礼</span></button>
        </section>

        <!-- GTA 开放世界行动状态条（仅在开放探索模式显示，零重叠） -->
        <section id="gta-action-hud" class="gta-action-hud glass" aria-label="开放世界行动状态" hidden>
          <div class="gta-hud-top">
            <div id="gta-stars" class="gta-stars" aria-label="圣诞传奇星级">
              <i>★</i><i>★</i><i>★</i><i>★</i><i>★</i>
            </div>
            <div class="gta-score-wrap">
              <strong id="gta-score">0</strong>
              <span id="gta-combo" hidden>×1</span>
            </div>
          </div>
          <div class="gta-hud-mid">
            <span id="gta-weapon-name">极光霜刃</span>
            <small id="gta-weapon-tag">近战连斩</small>
          </div>
          <div class="gta-stamina-track" aria-label="体能星槽">
            <span id="gta-stamina-fill"></span>
          </div>
        </section>
      </div>
    </header>
</template>
