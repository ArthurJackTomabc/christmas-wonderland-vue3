<template>
    <!-- 写下专属圣诞心愿弹窗 -->
    <section id="wish-modal" class="wish-modal glass" role="dialog" aria-modal="true" aria-labelledby="wish-modal-title" hidden>
      <div class="panel-heading">
        <div><p>NORTH POLE LANTERN · 放飞专属天灯</p><h2 id="wish-modal-title">写下圣诞心愿</h2></div>
        <button id="wish-close" class="close-button" type="button" aria-label="关闭许愿窗">×</button>
      </div>
      <form id="wish-form">
        <label class="setting-label" for="wish-input">你的冬日心愿</label>
        <input id="wish-input" class="wish-input" type="text" maxlength="42" placeholder="例如：愿新的一年平安顺遂，所爱皆在身边" autocomplete="off">
        <div class="wish-chips wish-chips-dark" data-target="wish-input" aria-label="快捷心愿灵感">
          <button type="button" data-wish="愿新的一年平安顺遂，所爱皆在身边">平安顺遂</button>
          <button type="button" data-wish="愿星河常伴，所有期待如约而至">星河常伴</button>
          <button type="button" data-wish="愿炉火常暖，凛冬散尽星河长明">炉火常暖</button>
          <button type="button" data-wish="愿所念之人平安喜乐，万事胜意">平安喜乐</button>
        </div>
        <button class="wish-submit" type="submit">放飞心愿天灯 ✦</button>
      </form>
    </section>
</template>
