<script setup lang="ts">
const projects = [
  {
    name: '青少年心理支持计划',
    intro: '联合学校与心理咨询师提供低门槛心理支持资源，建立线上线下协同机制。',
    result: '累计服务 4,800+ 家庭，危机个案转介 260 例。',
  },
  {
    name: '公益传播训练营',
    intro: '帮助公益组织提升叙事能力与项目传播效率。',
    result: '共训练 60 个组织，平均传播触达提升 2.7 倍。',
  },
  {
    name: '城市友好倡议',
    intro: '推动无障碍内容标准与友好空间实践，连接企业与社区资源。',
    result: '落地 21 个友好场景，形成公开实践手册。',
  },
]

const dataPoints = [
  { value: '11', label: '覆盖城市' },
  { value: '39', label: '合作学校 / 机构' },
  { value: '4,800+', label: '直接受益家庭' },
  { value: '96%', label: '项目满意度' },
]

const partners = [
  '壹基金',
  '腾讯公益',
  '字节跳动公益平台',
  '中国青年报',
  '本地心理中心',
  '高校志愿者联盟',
]
</script>

<template>
  <div class="page impact-page container">
    <header class="section-heading">
      <span class="eyebrow">公益 / 社会价值</span>
      <h1 class="title">让个人 IP 不止于曝光，而是创造真实社会影响</h1>
      <p class="subtitle">
        参考成熟公益 IP 实践，以“倡议 + 落地 + 数据反馈”形成可持续社会价值闭环。
      </p>
    </header>

    <section class="grid cols-3 stagger">
      <article v-for="item in projects" :key="item.name" class="card project-card">
        <h2>{{ item.name }}</h2>
        <p><strong>项目说明：</strong>{{ item.intro }}</p>
        <p><strong>落地成果：</strong>{{ item.result }}</p>
      </article>
    </section>

    <section class="section-block">
      <div class="section-heading">
        <span class="eyebrow">数据化反馈</span>
        <h2 class="title">用公开数据持续验证项目价值</h2>
      </div>
      <div class="grid cols-2 stagger">
        <article v-for="item in dataPoints" :key="item.label" class="card data-card">
          <strong>{{ item.value }}</strong>
          <span>{{ item.label }}</span>
        </article>
      </div>
    </section>

    <section class="section-block">
      <div class="section-heading">
        <span class="eyebrow">相关合作</span>
        <h2 class="title">与专业组织协作共建</h2>
      </div>
      <div class="partner-grid stagger">
        <div v-for="partner in partners" :key="partner" class="partner-item">{{ partner }}</div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.project-card {
  display: grid;
  gap: 0.5rem;
}

.project-card h2 {
  margin: 0;
  font-size: 1.05rem;
}

.project-card p {
  margin: 0;
}

.data-card {
  text-align: center;
}

.data-card strong {
  display: block;
  font-family: var(--font-slogan);
  font-size: 2rem;
  color: var(--color-primary);
}

.partner-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.8rem;
}

.partner-item {
  text-align: center;
  border: 1px solid rgba(17, 24, 39, 0.15);
  border-radius: var(--radius-sm);
  padding: 0.78rem;
  background: #fff;
  font-weight: 700;
}

@media (min-width: 900px) {
  .partner-grid {
    grid-template-columns: repeat(6, minmax(0, 1fr));
  }
}
</style>
