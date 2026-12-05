<template>
    <!-- 首屏：高定天鹅绒火漆 · 北极圣诞典藏邀请函 -->
    <section id="letter-overlay" class="letter-overlay" role="dialog" aria-modal="true" aria-labelledby="letter-heading">
      <div class="letter-ambient-veil" aria-hidden="true"></div>
      <div class="letter-sparkles" aria-hidden="true">
        <span>✦</span><span>✧</span><span>·</span><span>✦</span><span>✧</span><span>·</span><span>✧</span><span>✦</span><span>·</span><span>✧</span><span>✦</span><span>·</span>
      </div>
      <div id="envelope-sparks" class="envelope-sparks" aria-hidden="true"></div>
      <div class="letter-stage">
        <div id="letter-envelope" class="letter-envelope" role="button" tabindex="0" aria-label="轻触火漆印，拆开圣诞祝福信">
          <div class="envelope-shadow" aria-hidden="true"></div>
          <div class="envelope-back"></div>
          <div class="envelope-paper-peek">
            <span class="peek-ornament">✦</span>
            <span>NOËL · ATELIER DU PÔLE NORD · MMXXVI</span>
            <span class="peek-ornament">✦</span>
          </div>
          <div class="envelope-pocket" aria-hidden="true"></div>
          <div class="envelope-flap">
            <div class="flap-v-shape"></div>
            <div class="flap-gold-line"></div>
            <div class="envelope-flap-meta">
              <p class="envelope-postmark">90°N · 北极星邮局典藏特递 · DEC 25</p>
            </div>
          </div>
          <div class="envelope-front">
            <div class="envelope-sheen" aria-hidden="true"></div>
            <div class="envelope-inner-border"></div>
            <div class="envelope-corner tl" aria-hidden="true"></div>
            <div class="envelope-corner tr" aria-hidden="true"></div>
            <div class="envelope-corner bl" aria-hidden="true"></div>
            <div class="envelope-corner br" aria-hidden="true"></div>
            <div class="envelope-address">
              <strong>致 · 今夜屏幕前的你</strong>
              <span>轻触火漆印 · 拆封冬夜星河来信</span>
            </div>
          </div>
          <div class="wax-seal" aria-hidden="true">
            <svg class="wax-blob" viewBox="0 0 120 120">
              <defs>
                <radialGradient id="waxGrad" cx="35%" cy="30%" r="72%">
                  <stop offset="0%" stop-color="#e04358"/>
                  <stop offset="52%" stop-color="#961528"/>
                  <stop offset="100%" stop-color="#4e0814"/>
                </radialGradient>
              </defs>
              <path fill="url(#waxGrad)" d="M60 4C73 4 82 11 91 17C101 24 112 34 114 48C116 61 110 73 105 84C99 96 89 109 75 113C62 117 48 113 36 107C23 101 11 91 7 77C3 63 9 49 14 36C19 23 28 11 41 7C47 5 54 4 60 4Z"/>
              <circle cx="60" cy="60" r="42" fill="none" stroke="rgba(246,218,158,0.58)" stroke-width="1.5"/>
              <circle cx="60" cy="60" r="37" fill="none" stroke="rgba(68,8,16,0.55)" stroke-width="1.6"/>
              <path d="M60 32 L64.5 52.5 L84 60 L64.5 67.5 L60 88 L55.5 67.5 L36 60 L55.5 52.5 Z" fill="#fae2ad"/>
              <path d="M60 42 L62.5 55 L74 60 L62.5 65 L60 78 L57.5 65 L46 60 L57.5 55 Z" fill="#fff6de" opacity="0.9"/>
            </svg>
          </div>
        </div>

        <article id="letter-card" class="letter-card" aria-hidden="true">
          <div class="letter-frame">
            <svg class="letter-corner-svg tl" viewBox="0 0 36 36" aria-hidden="true"><path d="M2 34V6a4 4 0 0 1 4-4h28M2 14h10V2M12 12l7 7"/></svg>
            <svg class="letter-corner-svg tr" viewBox="0 0 36 36" aria-hidden="true"><path d="M2 34V6a4 4 0 0 1 4-4h28M2 14h10V2M12 12l7 7"/></svg>
            <svg class="letter-corner-svg bl" viewBox="0 0 36 36" aria-hidden="true"><path d="M2 34V6a4 4 0 0 1 4-4h28M2 14h10V2M12 12l7 7"/></svg>
            <svg class="letter-corner-svg br" viewBox="0 0 36 36" aria-hidden="true"><path d="M2 34V6a4 4 0 0 1 4-4h28M2 14h10V2M12 12l7 7"/></svg>
            <div class="letter-crest" aria-hidden="true"><i></i><span>✦</span><i></i></div>
            <p class="letter-kicker">NORTH POLE EDITION · MMXXVI</p>
            <h2 id="letter-heading">圣诞快乐</h2>
            <p class="letter-salutation">亲爱的你：</p>
            <div class="letter-body">
              <p>愿这个冬夜的每一片落雪，都替你接住这一年的奔波与疲惫。</p>
              <p>愿炉火常暖，星光满怀，所有安静许下的心愿，终会在不经意间发光。</p>
              <p>此刻，极光幕帘已在镜面冰湖上空流转，水晶城堡、极地列车与悬浮画廊皆已点亮——留下一句今夜心愿，或直接推开夜色，步入这场为你准备的冬日电影吧。</p>
            </div>
            <div class="letter-wish-box">
              <label for="letter-wish-input">✦ 留下一句今夜心愿（步入时化作天灯升空）</label>
              <input id="letter-wish-input" type="text" maxlength="36" placeholder="写下你的圣诞心愿，或轻点下方灵感…" autocomplete="off">
              <div class="wish-chips" data-target="letter-wish-input" aria-label="快捷心愿灵感">
                <button type="button" data-wish="愿新的一年平安顺遂，所爱皆在身边">平安顺遂</button>
                <button type="button" data-wish="愿万事胜意，星河长明">星河长明</button>
                <button type="button" data-wish="愿岁岁常欢愉，冬夜总有暖光">岁岁欢愉</button>
                <button type="button" data-wish="愿所有奔赴，终有温柔回响">温柔回响</button>
              </div>
            </div>
            <div class="letter-sign">
              <span>北极守信人 · 敬上</span>
              <small>冬夜星河 · 平安喜乐</small>
            </div>
            <div class="letter-actions">
              <button id="letter-enter" class="letter-enter" type="button">
                <span>启幕冬夜奇境</span>
                <b aria-hidden="true">✦</b>
              </button>
            </div>
          </div>
        </article>
      </div>
    </section>
</template>
