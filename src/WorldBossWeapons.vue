<template>
  <section class="worldboss-guide">
    <h3>월드보스 무기 옵션</h3>
    <p>일반 월보의 베놈·다크니스와 영웅 월보의 글레이셜·블레이즈 옵션을 비교합니다.</p>
    <p class="note">제공된 공략 ver25.12.26 기준 · <a href="https://cafe.naver.com/evilhuntertycoon/50345" target="_blank" rel="noopener noreferrer">원문 보기</a></p>
    <nav class="weapon-shortcuts" aria-label="월보 무기 목차"><a href="#weapon-common">공통 옵션</a><a href="#weapon-normal">일반 월보</a><a href="#weapon-hero">영웅 월보</a></nav>
    <h4 id="weapon-common">공통 옵션</h4>
    <div class="table-scroll"><table>
      <caption>무기별 발동 옵션은 아래 표에서 확인하세요.</caption>
      <thead><tr><th scope="col">옵션</th><th scope="col">일반 월보 · 한계돌파 전</th><th scope="col">일반 월보 · 한계돌파 후 / 영웅 월보</th></tr></thead>
      <tbody><tr v-for="row in commonOptions" :key="row[0]"><th scope="row">{{ row[0] }}</th><td>{{ row[1] }}</td><td>{{ row[2] }}</td></tr></tbody>
    </table></div>
    <h4 id="weapon-normal">일반 월드보스 — 베놈 / 다크니스</h4>
    <p>베놈은 포이즌히드라, 다크니스는 리치로드 무기입니다. 아래 발동 확률과 스킬 효과는 한계돌파 전후 동일합니다.</p>
    <div class="table-scroll desktop-weapons"><table class="weapon-table">
      <thead><tr><th scope="col">계열</th><th scope="col">무기</th><th scope="col">몬스터 공격 시</th><th scope="col">발동 효과</th></tr></thead>
      <tbody><tr v-for="row in normalWeapons" :key="row[1]"><td>{{ row[0] }}</td><th scope="row">{{ row[1] }}</th><td>{{ row[2] }}<br>{{ row[3] }}</td><td>{{ row[4] }}</td></tr></tbody>
    </table></div>
    <div class="mobile-weapons">
      <article v-for="row in normalWeapons" :key="row[1]">
        <p class="note">{{ row[0] }}</p><h5>{{ row[1] }}</h5>
        <p class="proc-chance">몬스터 공격 시 <strong>{{ row[2] }}</strong></p>
        <p><b>{{ row[3] }}</b></p><p>{{ row[4] }}</p>
      </article>
    </div>
    <h4 id="weapon-hero">영웅 월드보스 — 글레이셜 / 블레이즈</h4>
    <p>공략에 나온 초월한 무기 기준입니다. 몬스터 공격 시 아래 확률로 발동하며, 각 버프는 <strong>10초간</strong> 적용됩니다.</p>
    <div class="hero-grid">
      <article v-for="weapon in heroWeapons" :key="weapon.name">
        <h5>{{ weapon.name }}</h5>
        <p class="note">{{ weapon.job }} · {{ weapon.boss }}</p>
        <p><strong>{{ weapon.skill }}</strong> · 발동 {{ weapon.chance }} · 10초</p>
        <details><summary>상세 버프 7개 보기</summary><ul><li v-for="effect in weapon.effects" :key="effect">{{ effect }}</li></ul></details>
      </article>
    </div>
    <p class="note">수치는 첨부 공략에 표시된 옵션 범위입니다. 증가·증폭 표현은 원문의 스킬 설명을 따릅니다.</p>
  </section>
</template>
<script>
import { commonOptions, normalWeapons, heroWeapons } from './worldBossWeaponData';
export default {
  name: 'WorldBossWeapons',
  data() { return { commonOptions, normalWeapons, heroWeapons }; },
};
</script>
<style scoped>
.worldboss-guide { max-width: 1200px; box-sizing: border-box; margin: 24px auto; padding: 0 16px; text-align: left; color: #243447; line-height: 1.65; }
h3 { text-align: center; } h4 { margin: 28px 0 10px; font-size: 1.1rem; } h5 { margin: 0; font-size: 1.05rem; }
.note { color: #586779; font-size: .9rem; } a { color: #245ca6; }
.table-scroll { overflow-x: auto; } table { table-layout: auto; width: 100%; border-collapse: collapse; margin: 12px 0; min-width: 530px; }
.weapon-table { min-width: 700px; table-layout: fixed; }
.weapon-table th:nth-child(1) { width: 13%; }
.weapon-table th:nth-child(2) { width: 19%; }
.weapon-table th:nth-child(3) { width: 21%; }
.weapon-table tbody th { background: transparent; } caption { text-align: left; color: #586779; font-size: .9rem; padding-bottom: 8px; }
th, td { border: 1px solid #d8e1eb; padding: 12px; text-align: left; word-break: keep-all; white-space: normal; }
thead th { background: #edf3fa; } tbody th { font-weight: 600; background: transparent; } tbody tr:nth-child(even) { background: #f8fafc; }
.hero-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
article { border: 1px solid #d8e1eb; border-radius: 10px; padding: 18px; background: #f8fafc; } article p { margin: 8px 0; } ul { padding-left: 22px; margin-bottom: 0; } li { margin: 6px 0; }
@media (max-width: 640px) { .hero-grid { grid-template-columns: 1fr; } .worldboss-guide { padding: 0 10px; } }
.mobile-weapons { display: none; }
.weapon-shortcuts { display: flex; gap: 8px; flex-wrap: wrap; margin: 20px 0; }
.weapon-shortcuts a { padding: 10px 14px; background: #eaf4f1; color: #07645e; border-radius: 8px; text-decoration: none; font-size: 14px; }
summary { cursor: pointer; padding: 10px 0; color: #087f78; min-height: 44px; box-sizing: border-box; }
.proc-chance { color: #087f78; }
@media (max-width: 600px) {
  .desktop-weapons { display: none; }
  .mobile-weapons { display: grid; gap: 12px; }
  table { min-width: 0; font-size: 13px; table-layout: fixed; }
  th, td { padding: 8px 6px; overflow-wrap: anywhere; }
  article { background: #fff; border-color: #dce7e7; border-radius: 14px; }
  h3 { text-align: left; }
}
</style>
