<script setup lang="ts">
const works = [
  {
    id: '01',
    category: '品牌战略',
    title: '知识创作者品牌升级计划',
    background: '客户从单点课程销售转向品牌化运营，缺少统一叙事与产品路径。',
    highlight: '90 天内完成定位重构，训练营转化率提升 46%。',
  },
  {
    id: '02',
    category: '内容产品',
    title: '《增长复盘手册》方法论产品',
    background: '团队案例分散、经验难复用，交付成本持续上升。',
    highlight: '产品化后交付效率提升 35%，新增企业版客户 18 家。',
  },
  {
    id: '03',
    category: '播客节目',
    title: '《可持续影响力》48 期访谈',
    background: '需要建立稳定内容阵地和行业连接入口。',
    highlight: '累计 85 万+ 收听，单期最高完播率 62%。',
  },
  {
    id: '04',
    category: '训练营',
    title: '个人 IP 叙事训练营',
    background: '学员表达能力参差，品牌表达缺少结构。',
    highlight: '8 周课程完课率 91%，学员 60% 在 30 天内产出爆款内容。',
  },
  {
    id: '05',
    category: '公益项目',
    title: '青少年心理支持行动',
    background: '地方资源碎片化，心理支持项目落地难。',
    highlight: '联动 11 城 39 所学校，建立可复制执行模板。',
  },
  {
    id: '06',
    category: '品牌内容',
    title: '企业家人物纪录短片',
    background: '品牌缺少真实人物故事来承载价值理念。',
    highlight: '系列播放 120 万+，品牌搜索量提升 2.1 倍。',
  },
  {
    id: '07',
    category: '社群运营',
    title: '高净值社群内容体系重建',
    background: '社群互动低，内容发布节奏不稳定。',
    highlight: '3 个月互动率提升 3.4 倍，月留存提升至 87%。',
  },
  {
    id: '08',
    category: '专栏写作',
    title: '行业专栏《做长期的人》',
    background: '希望沉淀可持续品牌观点并拉动咨询线索。',
    highlight: '连续更新 52 周，带来咨询线索 220+。',
  },
  {
    id: '09',
    category: '增长项目',
    title: '知识品牌年度增长顾问',
    background: '内容流量增长但商业闭环薄弱。',
    highlight: '构建漏斗后年营收同比增长 68%。',
  },
  {
    id: '10',
    category: '跨界共创',
    title: '公益 x 商业跨界倡议发布',
    background: '需要兼顾社会议题传播和品牌合作转化。',
    highlight: '活动曝光 300 万+，落地合作 7 个。',
  },
]
</script>

<template>
  <div class="page works-page container">
    <header class="section-heading">
      <span class="eyebrow">TOP10 代表作</span>
      <h1 class="title">只展示最能代表我方法与结果的 10 个项目</h1>
      <p class="subtitle">每个作品都聚焦真实业务背景、关键动作与可验证成果，避免作品堆砌。</p>
    </header>

    <section class="works-grid stagger">
      <article v-for="work in works" :key="work.id" class="work-card card">
        <div class="cover">
          <span>{{ work.id }}</span>
          <p>{{ work.category }}</p>
        </div>
        <h2>{{ work.title }}</h2>
        <p><strong>创作背景：</strong>{{ work.background }}</p>
        <p><strong>核心亮点：</strong>{{ work.highlight }}</p>
        <a href="/contact" class="btn btn-secondary">查看详情 / 对接合作</a>
      </article>
    </section>
  </div>
</template>

<style scoped>
.works-grid {
  display: grid;
  gap: 1rem;
}

.work-card {
  display: grid;
  gap: 0.75rem;
}

.cover {
  min-height: 120px;
  border-radius: var(--radius-sm);
  padding: 0.95rem;
  color: #fff;
  background:
    radial-gradient(circle at 76% 18%, rgba(245, 158, 11, 0.6), transparent 38%),
    linear-gradient(130deg, var(--color-primary), var(--color-support));
}

.cover span {
  font-family: var(--font-slogan);
  font-size: 1.8rem;
  font-weight: 800;
  line-height: 1;
}

.cover p {
  margin: 0.45rem 0 0;
  font-weight: 700;
}

.work-card h2 {
  margin: 0;
  font-size: 1.15rem;
  line-height: var(--line-height-title);
}

.work-card p {
  margin: 0;
}

@media (min-width: 900px) {
  .works-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
