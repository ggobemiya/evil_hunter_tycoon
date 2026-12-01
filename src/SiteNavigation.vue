<template>
  <aside class="site-navigation">
    <button class="mobile-menu-toggle" :aria-expanded="open" aria-controls="guide-menu" @click="open = !open">
      <span><small>현재 메뉴</small>{{ currentLabel }}</span><span>{{ open ? '닫기 ×' : '전체 메뉴 ☰' }}</span>
    </button>
    <nav id="guide-menu" :class="{ expanded: open }" aria-label="가이드 메뉴">
      <div class="nav-heading">GUIDE BOOK</div>
      <section v-for="group in groups" :key="group.name">
        <h2>{{ group.name }}</h2>
        <button v-for="item in group.items" :key="item[0]" :class="{ selected: activeTab === item[0] }" :aria-current="activeTab === item[0] ? 'page' : undefined" @click="select(item[0])">{{ item[1] }}<span aria-hidden="true">›</span></button>
      </section>
    </nav>
  </aside>
</template>
<script>
const groups = [
  { name: '계산기', items: [['attack', '공속 계산기'], ['move', '이속 계산기'], ['kills', '킬수 계산기'], ['relic', '유물 / 성장 계산']] },
  { name: '장비 · 성장', items: [['worldBossWeapons', '월보 무기'], ['tempering', '담금질 옵션'], ['equipGrade', '장비 옵션 등급표'], ['unique', '유니크'], ['pet', '펫 장비'], ['rune', '룬 획득 정보']] },
  { name: '헌터 · 콘텐츠', items: [['jobSkills', '직업 / 스킬'], ['personalities', '성격'], ['dogam', '도감 / 확률'], ['formation', '승전 진형 편집기'], ['league', '챌린저스 리그']] },
];
export default {
  name: 'SiteNavigation',
  props: { activeTab: { type: String, required: true } },
  emits: ['select'],
  data() { return { open: false, groups }; },
  computed: { currentLabel() { return groups.flatMap(g => g.items).find(i => i[0] === this.activeTab)?.[1] || '가이드'; } },
  methods: { select(tab) { this.$emit('select', tab); this.open = false; } },
};
</script>
