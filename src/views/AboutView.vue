<script setup lang="ts">
import AboutPretextStage from '@/components/AboutPretextStage.vue'
import PretextParagraph from '@/components/PretextParagraph.vue'

const introParagraphs = [
  `Hi there! Welcome to my little corner of the internet～`,
  `I’m the kind of person who wears multiple hats without ever feeling confused—creator, storyteller, voice behind the mic, occasional on-screen face, and a full-time dreamer with a serious coffee addiction.`,
  `I turn random sparks of inspiration into stories, ideas into projects, and busy daily life into fun, meaningful moments. When I’m not writing scripts, filming clips, brainstorming new content, or buried in creative work, you’ll probably find me chasing sunlight, reading way too many books, testing new playlist vibes, or quietly supporting causes that matter to my heart.`,
  `I believe kindness matters, creativity heals, and small warm things can always make the world softer. I don’t take myself too seriously, but I always take my work, my dreams, and every sincere connection with people very seriously.`,
  `This website is where I put down all my creations, my journey, my silly little thoughts and my bigger life goals. Glad you stopped by—let’s keep exploring, creating, and enjoying life together.✨`,
]

const timeline = [
  {
    year: '2025 - 至今',
    title: '独立顾问与内容主理人',
    desc: '专注个人品牌与内容商业化，服务创作者、教育公司与社会组织。',
  },
  {
    year: '2021 - 2025',
    title: '品牌增长负责人',
    desc: '搭建内容中台与增长模型，实现年度营收连续 3 年增长。',
  },
  {
    year: '2018 - 2021',
    title: '媒体策划与栏目编辑',
    desc: '负责深度人物与商业观察栏目，建立系统化叙事框架。',
  },
]

const achievements = [
  { value: '120+', label: '策略项目交付' },
  { value: '3.2M+', label: '年度内容触达' },
  { value: '300+', label: '学员与团队培训' },
  { value: '11', label: '公益覆盖城市' },
]

const values = [
  {
    title: '长期主义',
    detail: '不追逐短期爆款，所有动作都服务于可复利的品牌资产。',
  },
  {
    title: '真实表达',
    detail: '以真实经验连接真实问题，把复杂概念翻译成可行动路径。',
  },
  {
    title: '向善影响力',
    detail: '把商业成功与社会价值结合，做对个体和社会都有益的项目。',
  },
]
</script>

<template>
  <div class="page about-page">
    <section class="container">
      <AboutPretextStage :paragraphs="introParagraphs" />
    </section>

    <section class="section-block container">
      <div class="section-heading">
        <span class="eyebrow">核心履历</span>
        <h2 class="title">从内容人到增长负责人，再到独立顾问</h2>
      </div>
      <div class="timeline stagger">
        <article v-for="item in timeline" :key="item.year + item.title" class="card timeline-item">
          <p class="year">{{ item.year }}</p>
          <h3>{{ item.title }}</h3>
          <PretextParagraph class="about-pretext" :text="item.desc" />
        </article>
      </div>
    </section>

    <section class="section-block container">
      <div class="section-heading">
        <span class="eyebrow">数据化成果</span>
        <h2 class="title">用结果建立可信度</h2>
      </div>
      <div class="grid cols-2 stagger">
        <article v-for="item in achievements" :key="item.label" class="card metric-card">
          <strong>{{ item.value }}</strong>
          <span>{{ item.label }}</span>
        </article>
      </div>
    </section>

    <section class="section-block container">
      <div class="section-heading">
        <span class="eyebrow">价值观与使命</span>
        <h2 class="title">帮助更多人建立有温度、有结果的个人品牌</h2>
      </div>
      <div class="grid cols-3 stagger">
        <article v-for="item in values" :key="item.title" class="card">
          <h3>{{ item.title }}</h3>
          <PretextParagraph class="about-pretext" :text="item.detail" />
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped>
.about-pretext {
  margin-top: 0.8rem;
}

.timeline {
  display: grid;
  gap: 0.9rem;
}

.year {
  margin: 0;
  display: inline-block;
  border-radius: 999px;
  padding: 0.18rem 0.72rem;
  background: rgba(37, 99, 235, 0.14);
  color: var(--color-support);
  font-size: 0.8rem;
  font-weight: 700;
}

.timeline-item h3 {
  margin: 0.7rem 0 0.3rem;
}

.timeline-item .about-pretext {
  margin-top: 0;
}

.metric-card {
  display: grid;
  gap: 0.25rem;
}

.metric-card strong {
  font-family: var(--font-slogan);
  font-size: 2rem;
  line-height: 1;
  color: var(--color-primary);
}

.metric-card span {
  font-size: 0.92rem;
}

.card h3 {
  margin: 0 0 0.42rem;
}
</style>
