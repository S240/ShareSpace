<script setup lang="ts">
const logos = ['新华社', '36Kr', '第一财经', '澎湃新闻', '创业邦', '腾讯新闻']

const reports = [
  {
    title: '人物专访：如何用长期主义打造个人品牌护城河',
    date: '2026-03-12',
    media: '澎湃新闻',
  },
  {
    title: '深度报道：内容创业的第二增长曲线',
    date: '2026-02-22',
    media: '36Kr',
  },
  {
    title: '论坛观点：商业价值与公益价值如何同频',
    date: '2026-01-19',
    media: '第一财经',
  },
  {
    title: '年度观察：新个体时代的品牌表达范式',
    date: '2025-12-30',
    media: '腾讯新闻',
  },
]
</script>

<template>
  <div class="page media-page container">
    <header class="section-heading">
      <span class="eyebrow">新闻 / 媒体报道</span>
      <h1 class="title">权威报道强化行业影响力</h1>
      <p class="subtitle">展示媒体 logo、报道标题、发布时间与相关物料入口，形成可信传播证据链。</p>
    </header>

    <section class="logo-grid stagger">
      <div v-for="logo in logos" :key="logo" class="logo-item">{{ logo }}</div>
    </section>

    <section class="section-block">
      <div class="section-heading">
        <span class="eyebrow">报道列表</span>
        <h2 class="title">近期媒体发布</h2>
      </div>
      <div class="grid stagger">
        <article v-for="item in reports" :key="item.title" class="card report-card">
          <p class="report-meta">{{ item.media }} · {{ item.date }}</p>
          <h2>{{ item.title }}</h2>
          <div class="report-actions">
            <a href="/" class="btn btn-secondary">查看报道</a>
            <a href="/" class="btn btn-secondary">下载物料</a>
          </div>
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped>
.logo-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.8rem;
}

.logo-item {
  border: 1px solid rgba(17, 24, 39, 0.14);
  border-radius: var(--radius-sm);
  text-align: center;
  padding: 1rem 0.8rem;
  background: #fff;
  font-weight: 800;
}

.report-card {
  display: grid;
  gap: 0.6rem;
}

.report-meta {
  margin: 0;
  font-size: 0.82rem;
  color: rgba(17, 24, 39, 0.66);
}

.report-card h2 {
  margin: 0;
  font-size: 1.1rem;
}

.report-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
}

@media (min-width: 900px) {
  .logo-grid {
    grid-template-columns: repeat(6, minmax(0, 1fr));
  }
}
</style>
