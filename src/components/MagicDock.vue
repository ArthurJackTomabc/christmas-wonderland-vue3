<template>
    <!-- 弹出式 12 种手势与魔法指挥面板（全定制几何星轨图标，无 Emoji） -->
    <aside id="magic-dock" class="gesture-guide glass" aria-label="12 种手势与魔法互动" hidden>
      <div class="dock-header">
        <div class="dock-tabs" role="tablist">
          <button id="tab-basic" type="button" role="tab" aria-selected="true" class="active">基础魔法 · 01–06</button>
          <button id="tab-advanced" type="button" role="tab" aria-selected="false">进阶手势 · 07–12</button>
        </div>
        <button id="dock-collapse" class="close-button" type="button" aria-label="关闭魔法面板">×</button>
      </div>
      <div id="dock-body" class="dock-body">
        <div id="gesture-panel-basic" class="gesture-list">
          <button type="button" data-magic="scatter">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="2.2"/><path d="M12 3.5c4.7 0 8.5 3.8 8.5 8.5M12 20.5c-4.7 0-8.5-3.8-8.5-8.5M6.2 6.2c3.2-1.8 7.5-.7 9.4 2.5M17.8 17.8c-3.2 1.8-7.5.7-9.4-2.5"/></svg></span>
            <span class="gesture-copy"><strong>星河旋涡 · 张掌</strong><small>树体化作三臂旋转银河</small></span>
            <span class="gesture-key">1</span>
          </button>
          <button type="button" data-magic="gather">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 3 6.5 11.5h3.2L5.5 18h13l-4.2-6.5h3.2L12 3Z"/><path d="M12 18v3"/></svg></span>
            <span class="gesture-copy"><strong>万星归树 · 握拳</strong><small>星辰回漩重塑圣诞树</small></span>
            <span class="gesture-key">2</span>
          </button>
          <button type="button" data-magic="pinch">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 3 16.5 12 12 21 7.5 12 12 3Z"/><path d="M7.5 12h9"/></svg></span>
            <span class="gesture-copy"><strong>摘星入掌 · 捏合</strong><small>捏合摘取并牵引浮空水晶</small></span>
            <span class="gesture-key">3</span>
          </button>
          <button type="button" data-magic="wind">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M3 9h11.5a2.5 2.5 0 1 0-2.2-3.7M3 13h15a2.5 2.5 0 1 1-2.2 3.7M3 17h7.5"/></svg></span>
            <span class="gesture-copy"><strong>风之指挥 · 移掌</strong><small>指挥雪浪、丝带与极光</small></span>
            <span class="gesture-key">4</span>
          </button>
          <button type="button" data-magic="fireworks">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 3v5M12 16v5M3 12h5M16 12h5M5.6 5.6l3.5 3.5M14.9 14.9l3.5 3.5M18.4 5.6l-3.5 3.5M9.1 14.9l-3.5 3.5"/><circle cx="12" cy="12" r="1.5"/></svg></span>
            <span class="gesture-copy"><strong>圣诞终章 · 双掌</strong><small>点亮五彩礼花与极光盛典</small></span>
            <span class="gesture-key">5</span>
          </button>
          <button type="button" data-magic="snow">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 3v18M4.2 7.5l15.6 9M19.8 7.5 4.2 16.5M9.5 4.5 12 7l2.5-2.5M9.5 19.5 12 17l2.5 2.5"/></svg></span>
            <span class="gesture-copy"><strong>月光雪舞 · 双击</strong><small>长按张掌或双击唤醒雪舞</small></span>
            <span class="gesture-key">6</span>
          </button>
        </div>
        <div id="gesture-panel-advanced" class="gesture-list" hidden>
          <button type="button" data-magic="rotate">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M20 12a8 8 0 1 1-2.4-5.7"/><path d="M20 4v5h-5"/></svg></span>
            <span class="gesture-copy"><strong>单指环绕 · 食指</strong><small>移动食指自由环绕全景视角</small></span>
            <span class="gesture-key">7</span>
          </button>
          <button type="button" data-magic="photos">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="3.5" y="5" width="17" height="14" rx="1.5"/><path d="M8 15.5 11.2 12l2.5 2.5 2.3-2 4 3.5"/><circle cx="8.5" cy="9.5" r="1.2"/></svg></span>
            <span class="gesture-copy"><strong>悬浮画廊 · 剪刀手</strong><small>展开 3D 弧形相框 · 挥手翻页</small></span>
            <span class="gesture-key">8</span>
          </button>
          <button type="button" data-magic="wish">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M7.5 4c4.5 3.5 4.5 12.5 9 16M16.5 4c-4.5 3.5-4.5 12.5-9 16M8.5 8h7M8.5 16h7"/></svg></span>
            <span class="gesture-copy"><strong>双螺旋塔 · 三指</strong><small>编织极光双螺旋并放飞天灯</small></span>
            <span class="gesture-key">9</span>
          </button>
          <button type="button" data-magic="party">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M4 15 12 4l8 11-8 5-8-5Z"/><path d="M12 4v16"/></svg></span>
            <span class="gesture-copy"><strong>极光派对 · 摇滚</strong><small>树灯流光律动 · 列车鸣笛加速</small></span>
            <span class="gesture-key">0</span>
          </button>
          <button type="button" data-magic="mood">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M18.5 14.5A7 7 0 0 1 9.5 5.5a7.5 7.5 0 1 0 9 9Z"/></svg></span>
            <span class="gesture-copy"><strong>时辰流转 · OK</strong><small>循环切换四大极夜光影氛围</small></span>
            <span class="gesture-key">M</span>
          </button>
          <button type="button" data-magic="prayer">
            <span class="gesture-glyph" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 20s-7-4.6-8.6-8.8A4.8 4.8 0 0 1 12 6.8a4.8 4.8 0 0 1 8.6 4.4C19 15.4 12 20 12 20Z"/></svg></span>
            <span class="gesture-copy"><strong>星辰爱心 · 合十</strong><small>3600 星辰化作跳动立体爱心</small></span>
            <span class="gesture-key">P</span>
          </button>
        </div>
        <p class="mouse-hint">点击城堡、摩天轮、列车、旋转木马、小雪狐、相框、礼盒与镜面冰湖皆有实时回应 · 长按画布可蓄力星尘</p>
      </div>
    </aside>
</template>
