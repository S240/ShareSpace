<script setup lang="ts">
const timeline = [
  {
    date: '2026-03-28',
    type: '视频',
    title: '新视频：如何用 3 步完成个人品牌定位',
    summary: '从受众、差异化到价值承诺，拆解最常见定位误区。',
    cta: '观看视频',
  },
  {
    date: '2026-03-16',
    type: '播客',
    title: '播客第 48 期：长期主义不是慢，而是更稳',
    summary: '与创业者对谈如何在高压增长里保持品牌一致性。',
    cta: '播放播客',
  },
  {
    date: '2026-03-05',
    type: '专栏',
    title: '专栏文章：内容资产化的四个关键指标',
    summary: '给团队一个可以周度复盘的指标框架。',
    cta: '阅读全文',
  },
  {
    date: '2026-02-18',
    type: '博客',
    title: '博客：做内容前，先把问题定义清楚',
    summary: '内容失败多数不是执行问题，而是命题错误。',
    cta: '打开博客',
  },
  {
    date: '2026-02-01',
    type: '视频',
    title: '案例拆解：从 0 到 1 打造高信任主页',
    summary: '完整演示主页信息架构设计和转化优化。',
    cta: '观看案例',
  },
]
</script>

<template>
  <div class="page content-page container">
    <header class="section-heading">
      <span class="eyebrow">内容创作</span>
      <h1 class="title">播客 / 专栏 / 博客 / 视频合集</h1>
      <p class="subtitle">按时间倒序持续更新，帮助老访客快速追踪新内容，也方便搜索引擎收录。</p>
    </header>

    <section class="timeline-list stagger">
      <article v-for="item in timeline" :key="item.date + item.title" class="card timeline-item">
        <div class="meta-row">
          <span class="type-badge">{{ item.type }}</span>
          <time>{{ item.date }}</time>
        </div>
        <h2>{{ item.title }}</h2>
        <p>{{ item.summary }}</p>
        <a href="/" class="btn btn-secondary">{{ item.cta }}</a>
      </article>
    </section>
  </div>
</template>

<style scoped>
.timeline-list {
  display: grid;
  gap: 0.95rem;
}

.timeline-item {
  display: grid;
  gap: 0.6rem;
}

.meta-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.8rem;
}

.type-badge {
  border-radius: 999px;
  padding: 0.2rem 0.65rem;
  font-size: 0.76rem;
  font-weight: 700;
  background: rgba(15, 118, 110, 0.15);
  color: var(--color-primary);
}

time {
  font-size: 0.82rem;
  color: rgba(17, 24, 39, 0.65);
}

.timeline-item h2 {
  margin: 0;
  font-size: 1.1rem;
}

.timeline-item p {
  margin: 0;
}

@media (min-width: 900px) {
  .timeline-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
