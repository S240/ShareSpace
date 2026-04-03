<script setup lang="ts">
import { ref } from 'vue'

const submitted = ref(false)

const submitForm = () => {
  submitted.value = true
}

const channels = [
  {
    title: '商务合作',
    detail: '品牌共创、咨询服务、课程合作',
    reply: '预计 1-2 个工作日回复',
  },
  {
    title: '媒体采访',
    detail: '人物专访、圆桌论坛、观点供稿',
    reply: '预计 24 小时内回复',
  },
  {
    title: '粉丝来信',
    detail: '内容反馈、成长问题、读者交流',
    reply: '每周集中回复',
  },
]
</script>

<template>
  <div class="page contact-page container">
    <header class="section-heading">
      <span class="eyebrow">联系与合作</span>
      <h1 class="title">按场景沟通，降低门槛，提高转化效率</h1>
      <p class="subtitle">通过公开渠道承接合作，减少私人信息暴露，保持沟通专业与高效。</p>
    </header>

    <section class="grid cols-3 stagger">
      <article v-for="item in channels" :key="item.title" class="card channel-card">
        <h2>{{ item.title }}</h2>
        <p>{{ item.detail }}</p>
        <small>{{ item.reply }}</small>
      </article>
    </section>

    <section class="section-block form-section">
      <div class="card form-card">
        <h2>在线提交表单</h2>
        <form class="contact-form" @submit.prevent="submitForm">
          <label>
            姓名 / 团队名称
            <input type="text" required placeholder="请输入你的姓名或团队" />
          </label>

          <label>
            联系邮箱
            <input type="email" required placeholder="name@example.com" />
          </label>

          <label>
            合作类型
            <select required>
              <option value="">请选择</option>
              <option>商务合作</option>
              <option>媒体采访</option>
              <option>活动邀约</option>
              <option>其他</option>
            </select>
          </label>

          <label>
            需求说明
            <textarea rows="5" required placeholder="请描述你的目标、时间与预算范围"></textarea>
          </label>

          <button type="submit" class="btn btn-primary">提交需求</button>
        </form>

        <p v-if="submitted" class="success-message">已收到你的信息，我会通过邮箱尽快联系你。</p>
      </div>
    </section>

    <section class="section-block">
      <div class="section-heading">
        <span class="eyebrow">社交媒体</span>
        <h2 class="title">全平台统一形象入口</h2>
      </div>
      <div class="social-row stagger">
        <a href="/" class="social-link">微信公众号</a>
        <a href="/" class="social-link">小红书</a>
        <a href="/" class="social-link">Bilibili</a>
        <a href="/" class="social-link">即刻</a>
        <a href="/" class="social-link">LinkedIn</a>
      </div>
    </section>
  </div>
</template>

<style scoped>
.channel-card h2 {
  margin: 0;
  font-size: 1.02rem;
}

.channel-card p {
  margin: 0.5rem 0;
}

.channel-card small {
  color: rgba(17, 24, 39, 0.65);
}

.form-card h2 {
  margin: 0 0 1rem;
}

.contact-form {
  display: grid;
  gap: 0.8rem;
}

.contact-form label {
  display: grid;
  gap: 0.35rem;
  font-weight: 600;
  font-size: 0.92rem;
}

.contact-form input,
.contact-form select,
.contact-form textarea {
  width: 100%;
  border-radius: 10px;
  border: 1px solid rgba(17, 24, 39, 0.22);
  font: inherit;
  color: inherit;
  background: #fff;
  padding: 0.7rem 0.8rem;
}

.contact-form input:focus,
.contact-form select:focus,
.contact-form textarea:focus {
  outline: 2px solid rgba(37, 99, 235, 0.3);
  border-color: var(--color-support);
}

.success-message {
  margin-top: 0.9rem;
  color: var(--color-primary);
  font-weight: 700;
}

.social-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
}

.social-link {
  border-radius: 999px;
  border: 1px solid rgba(17, 24, 39, 0.18);
  padding: 0.45rem 0.86rem;
  background: #fff;
  font-weight: 700;
}
</style>
