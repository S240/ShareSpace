<script setup lang="ts">
import { computed, ref } from 'vue'
import { RouterLink } from 'vue-router'

const spotlightWorks = [
  {
    title: 'Growth Retrospective Playbook',
    desc: 'Helped 30+ creators build a repeatable growth system, lifting conversion by 2.4x on average in 3 months.',
    tag: 'Method Product',
  },
  {
    title: 'Brand Podcast: Sustainable Influence',
    desc: '48 deep interviews with 850K+ total listens, building a highly engaged niche audience.',
    tag: 'Content IP',
  },
  {
    title: 'Youth Public Good Co-Creation Program',
    desc: 'Co-launched a youth mental health support initiative with 12 organizations across 11 cities.',
    tag: 'Social Impact',
  },
]

const coreServices = [
  'Brand Positioning Consulting',
  'Content Commercialization Strategy',
  'Personal IP Narrative Design',
  'Course and Bootcamp Co-Creation',
  'Media Partnership',
]

const endorsements = [
  'The Paper',
  '36Kr',
  'Growth Black Box',
  'Ocean Engine',
  'Tencent News',
  'Startup Yeast',
]

const latestNews = [
  {
    date: '2026.03',
    title: 'Launched a new column, Real Questions, to break down one real business case every week',
  },
  {
    date: '2026.02',
    title: 'Invited as a keynote speaker at the New Solo Brand Summit main forum',
  },
  {
    date: '2026.01',
    title: 'Released Personal Knowledge Base 2.0 with AI search and case tracking',
  },
]

const impactStats = [
  { value: '120+', label: 'Annual Projects' },
  { value: '3.2M', label: 'Content Reach' },
  { value: '11', label: 'Impact Cities' },
]

type HeroStat = {
  kind: 'Achievement' | 'Award'
  value: string
  label: string
}

const randomInt = (min: number, max: number) => Math.floor(Math.random() * (max - min + 1)) + min

const pickRandomItems = <T,>(items: T[], count: number): T[] =>
  [...items].sort(() => Math.random() - 0.5).slice(0, count)

const achievementPool = [
  { label: 'Published Works', value: () => `${randomInt(120, 360)}+` },
  { label: 'Cross-Platform Reach', value: () => `${(randomInt(12, 95) / 10).toFixed(1)}M` },
  { label: 'Brand Collaborations', value: () => `${randomInt(20, 90)} Proj.` },
  { label: 'Editorial Features', value: () => `${randomInt(18, 70)} Ep.` },
]

const awardPool = [
  { label: 'Industry Awards', value: () => `${randomInt(3, 12)} Hon.` },
  { label: 'Media Features', value: () => `${randomInt(8, 30)} Feat.` },
  { label: 'Impact Commendations', value: () => `${randomInt(2, 9)} Comm.` },
  { label: 'Top Creator Lists', value: () => `${randomInt(4, 16)} Sel.` },
]

const buildOpeningStats = (): HeroStat[] => {
  const achievements = pickRandomItems(achievementPool, 2).map((item) => ({
    kind: 'Achievement' as const,
    value: item.value(),
    label: item.label,
  }))
  const awards = pickRandomItems(awardPool, 1).map((item) => ({
    kind: 'Award' as const,
    value: item.value(),
    label: item.label,
  }))

  return [...achievements, ...awards]
}

const openingStats = buildOpeningStats()

const heroBackgrounds = [
  'https://images.unsplash.com/photo-1494790108377-be9c29b29330?auto=format&fit=crop&w=2000&q=80',
  'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=2000&q=80',
  'https://images.unsplash.com/photo-1488426862026-3ee34a7d66df?auto=format&fit=crop&w=2000&q=80',
  'https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=2000&q=80',
  'https://images.unsplash.com/photo-1524504388940-b1c1722653e1?auto=format&fit=crop&w=2000&q=80',
]

const sectionGuide = [
  {
    key: 'ABOUT',
    title: 'About Me',
    desc: 'Learn about my background, creative philosophy, and core values to understand why I build for the long term.',
    highlights: ['Story, Values, Identity', 'Who I am and why I create'],
    to: '/about',
  },
  {
    key: 'WORKS',
    title: 'Works',
    desc: 'Explore selected projects with strategy, execution details, and outcome reviews to quickly assess fit for collaboration.',
    highlights: ['Selected Projects', 'Process and measurable outcomes'],
    to: '/works',
  },
  {
    key: 'CONTENT',
    title: 'Content',
    desc: 'Find articles, videos, and editorial series focused on branding, growth, and communication with practical weekly insights.',
    highlights: ['Articles, Videos, Columns', 'Actionable insights every week'],
    to: '/content',
  },
  {
    key: 'IMPACT',
    title: 'Impact',
    desc: 'See social initiatives and public-good work that focus on real change and long-term value beyond short-term traffic.',
    highlights: ['Public Initiatives', 'Meaningful long-term impact'],
    to: '/impact',
  },
  {
    key: 'MEDIA',
    title: 'Media',
    desc: 'Browse talks, press features, and collaboration events to view my full track of public communication and industry participation.',
    highlights: ['Press, Talks, Events', 'Public presence and collaborations'],
    to: '/media',
  },
]

const activeHeroIndex = ref(0)

const heroSurfaceStyle = computed(() => ({
  backgroundImage: `linear-gradient(90deg, rgba(248, 248, 248, 0.88) 0%, rgba(248, 248, 248, 0.74) 38%, rgba(248, 248, 248, 0.3) 65%, rgba(248, 248, 248, 0.06) 100%), url("${heroBackgrounds[activeHeroIndex.value]}")`,
}))

const prevHeroBackground = () => {
  activeHeroIndex.value =
    (activeHeroIndex.value - 1 + heroBackgrounds.length) % heroBackgrounds.length
}

const nextHeroBackground = () => {
  activeHeroIndex.value = (activeHeroIndex.value + 1) % heroBackgrounds.length
}
</script>

<template>
  <div class="page home-page">
    <section class="hero-start">
      <div class="hero-start-surface stagger" :style="heroSurfaceStyle">
        <div class="container hero-start-shell">
          <div class="hero-start-content">
            <span class="eyebrow">The New Opening</span>
            <h1 class="hero-start-title">The World<span>In My Eyes</span>And Words</h1>
            <p class="hero-start-subtitle">
              This is my personal space, where I keep my creations, my thoughts, and every step of
              my growth. Glad to have you here.
            </p>
            <div class="hero-start-actions">
              <RouterLink to="/works" class="hero-btn hero-btn-primary">
                <span class="hero-btn-en">EXPLORE MY WORKS</span>
                <span class="hero-btn-zh">Explore my selected portfolio</span>
              </RouterLink>
              <RouterLink to="/about" class="hero-btn hero-btn-secondary">
                <span class="hero-btn-en">KNOW MORE ABOUT ME</span>
                <span class="hero-btn-zh">Read my story and values</span>
              </RouterLink>
            </div>
            <div class="hero-start-stats">
              <article v-for="item in openingStats" :key="item.label">
                <em class="stat-kind">{{ item.kind }}</em>
                <strong>{{ item.value }}</strong>
                <span>{{ item.label }}</span>
              </article>
            </div>
          </div>
        </div>

        <button
          type="button"
          class="hero-switch-btn hero-switch-prev"
          aria-label="Previous background"
          @click="prevHeroBackground"
        >
          ‹
        </button>
        <button
          type="button"
          class="hero-switch-btn hero-switch-next"
          aria-label="Next background"
          @click="nextHeroBackground"
        >
          ›
        </button>
      </div>
    </section>

    <section class="section-block container section-guide-wrap">
      <div class="section-heading">
        <span class="eyebrow">Section Guide</span>
        <h2 class="title">A quick guide to the five core sections</h2>
      </div>

      <div class="section-strip" aria-label="Section quick links">
        <span v-for="item in sectionGuide" :key="`strip-${item.key}`">{{ item.key }}</span>
      </div>

      <div class="guide-grid stagger">
        <article v-for="item in sectionGuide" :key="item.key" class="guide-card">
          <p class="guide-key">{{ item.key }}</p>
          <h3>{{ item.title }}</h3>
          <p>{{ item.desc }}</p>
          <ul class="guide-points">
            <li v-for="point in item.highlights" :key="point">{{ point }}</li>
          </ul>
          <RouterLink :to="item.to" class="guide-more">More</RouterLink>
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home-page {
  --home-accent: #f15a00;
  --home-body: #8d9399;
  --home-ink: #4a4f55;
  padding-top: 0;
  padding-bottom: clamp(0.4rem, 1.2vw, 0.9rem);
  color: var(--home-body);
}

.hero-start {
  position: relative;
}

.hero-start-surface {
  min-height: clamp(560px, calc(100vh - var(--nav-height)), 860px);
  overflow: hidden;
  display: grid;
  align-items: center;
  position: relative;
  background-size: cover;
  background-position: center 38%;
}

.hero-start-shell {
  padding-top: clamp(1.4rem, 4vw, 2.6rem);
  padding-bottom: clamp(1.4rem, 4vw, 2.6rem);
}

.hero-switch-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 2;
  width: 44px;
  height: 44px;
  border-radius: 999px;
  border: 1px solid rgba(17, 24, 39, 0.3);
  background: rgba(255, 255, 255, 0.66);
  color: rgba(17, 24, 39, 0.9);
  font-size: 1.4rem;
  line-height: 1;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition:
    transform 0.2s ease,
    background-color 0.2s ease;
}

.hero-switch-prev {
  left: clamp(0.8rem, 2.2vw, 1.5rem);
}

.hero-switch-next {
  right: clamp(0.8rem, 2.2vw, 1.5rem);
}

.hero-switch-btn:hover {
  transform: translateY(calc(-50% - 1px));
  background: rgba(255, 255, 255, 0.86);
}

.hero-start-content {
  width: min(100%, 640px);
  display: grid;
  gap: clamp(0.8rem, 2vw, 1.3rem);
}

.hero-start-title {
  margin: 0;
  font-family: 'Playfair Display', 'Times New Roman', serif;
  font-size: clamp(2.3rem, 8vw, 5.2rem);
  line-height: 0.95;
  font-weight: 500;
  color: var(--home-accent);
}

.hero-start-title span {
  display: block;
  font-style: italic;
}

.hero-start-subtitle {
  margin: 0;
  max-width: 38ch;
  font-size: clamp(1rem, 2vw, 1.2rem);
  color: var(--home-body);
}

.hero-start-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.9rem;
  align-items: stretch;
}

.hero-btn {
  display: inline-grid;
  align-items: center;
  justify-content: center;
  gap: 0.15rem;
  min-height: 64px;
  min-width: 240px;
  padding: 0.72rem 1.2rem;
  border-radius: 12px;
  text-decoration: none;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    background-color 0.2s ease;
}

.hero-btn-primary {
  color: #fff;
  background: #0b101c;
  box-shadow: 0 10px 24px rgba(11, 16, 28, 0.2);
}

.hero-btn-secondary {
  color: #0b101c;
  border: 1px solid rgba(11, 16, 28, 0.45);
  background: rgb(255, 255, 255);
}

.hero-btn-en {
  font-size: 0.84rem;
  font-weight: 800;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  line-height: 1.1;
}

.hero-btn-zh {
  font-size: 0.78rem;
  font-weight: 600;
  line-height: 1.2;
  opacity: 0.88;
}

.hero-btn:hover {
  transform: translateY(-1px);
}

.hero-start-stats {
  margin-top: 0.4rem;
  padding-top: 1.2rem;
  border-top: 1px solid rgba(17, 24, 39, 0.22);
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.9rem;
  align-items: stretch;
}

.hero-start-stats article {
  display: grid;
  grid-template-rows: auto auto 1fr;
  min-height: 0;
  padding: 0.2rem 0.1rem 0.3rem;
}

.stat-kind {
  display: inline-block;
  font-style: normal;
  font-size: 0.68rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: rgba(17, 24, 39, 0.58);
  margin-bottom: 0.42rem;
}

.hero-start-stats strong {
  display: block;
  font-family: 'Montserrat', 'Noto Sans SC', sans-serif;
  font-size: clamp(1.45rem, 2.2vw, 2.35rem);
  font-weight: 800;
  line-height: 1;
  white-space: nowrap;
  background-image: linear-gradient(90deg, #2b3f84 0%, #0f766e 50%, #b28a45 100%);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-start-stats article:nth-child(2) strong {
  background-image: linear-gradient(90deg, #3c2f9e 0%, #2b7f9c 50%, #2f5f3a 100%);
}

.hero-start-stats article:nth-child(3) strong {
  background-image: linear-gradient(90deg, #86412f 0%, #935f2d 45%, #346a91 100%);
}

.hero-start-stats span {
  display: block;
  margin-top: 0.48rem;
  max-width: 17ch;
  font-size: 0.8rem;
  font-weight: 600;
  line-height: 1.25;
  text-transform: none;
  letter-spacing: 0.03em;
  color: rgba(17, 24, 39, 0.72);
}

.section-guide-wrap {
  margin-top: clamp(2rem, 4vw, 3.4rem);
}

.section-strip {
  display: flex;
  flex-wrap: wrap;
  gap: 1.2rem;
  padding: 0.1rem 0 1rem;
  border-bottom: 1px solid rgba(17, 24, 39, 0.16);
  margin-bottom: 1rem;
}

.section-strip span {
  font-size: 0.84rem;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--home-body);
}

.section-heading .eyebrow {
  color: var(--home-body);
}

.section-heading .title {
  color: var(--home-accent);
}

.guide-grid {
  display: grid;
  gap: 0.9rem;
}

.guide-card {
  border-radius: 12px;
  padding: 1rem 1rem 0.95rem;
  border: 1px solid rgba(17, 24, 39, 0.12);
  background: rgba(255, 255, 255, 0.92);
  box-shadow: 0 8px 18px rgba(17, 24, 39, 0.06);
  display: grid;
  gap: 0.45rem;
}

.guide-key {
  margin: 0;
  font-size: 0.72rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--home-body);
  font-weight: 700;
}

.guide-card h3 {
  margin: 0;
  font-family: 'Playfair Display', 'Times New Roman', serif;
  font-size: 1.16rem;
  line-height: 1.15;
  color: var(--home-accent);
}

.guide-card p {
  margin: 0;
  color: var(--home-body);
  font-size: 0.9rem;
}

.guide-points {
  margin: 0.2rem 0 0;
  padding: 0;
  list-style: none;
  display: grid;
  gap: 0.24rem;
}

.guide-points li {
  font-size: 0.8rem;
  color: var(--home-body);
}

.guide-more {
  justify-self: start;
  margin-top: 0.36rem;
  padding: 0.34rem 0.78rem;
  border-radius: 8px;
  font-size: 0.76rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--home-accent);
  border: 1px solid rgba(241, 90, 0, 0.35);
  background: rgba(255, 255, 255, 0.88);
  text-decoration: none;
  transition:
    transform 0.2s ease,
    background-color 0.2s ease;
}

.guide-more:hover {
  transform: translateY(-1px);
  background: rgba(241, 90, 0, 0.08);
}

.trust-ribbon-wrap {
  margin-top: 1.2rem;
}

.trust-ribbon {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.62rem;
}

.trust-ribbon span {
  display: block;
  text-align: center;
  border-radius: 10px;
  padding: 0.56rem 0.45rem;
  font-size: 0.82rem;
  font-weight: 700;
  color: rgba(17, 24, 39, 0.84);
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid rgba(17, 24, 39, 0.1);
}

.work-tag {
  display: inline-block;
  margin: 0;
  border-radius: 999px;
  padding: 0.2rem 0.7rem;
  font-size: 0.75rem;
  font-weight: 700;
  color: var(--color-support);
  background: rgba(37, 99, 235, 0.12);
}

.spotlight-card {
  position: relative;
  overflow: hidden;
}

.spotlight-card::after {
  content: '';
  position: absolute;
  width: 120px;
  height: 120px;
  top: -55px;
  right: -50px;
  border-radius: 50%;
  background: rgba(15, 118, 110, 0.12);
}

.card h3 {
  margin: 0.65rem 0 0.4rem;
  font-size: 1.05rem;
  line-height: var(--line-height-title);
}

.card p {
  margin: 0;
}

.service-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
}

.service-chip {
  border-radius: 999px;
  padding: 0.48rem 0.92rem;
  font-size: 0.88rem;
  font-weight: 700;
  color: var(--color-ink);
  border: 1px solid rgba(17, 24, 39, 0.18);
  background: #fff;
}

.endorse-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.8rem;
}

.endorse-item {
  border-radius: var(--radius-sm);
  padding: 0.85rem;
  text-align: center;
  font-weight: 700;
  color: rgba(17, 24, 39, 0.9);
  border: 1px solid rgba(17, 24, 39, 0.14);
  background: #fff;
  transition:
    transform 0.22s ease,
    box-shadow 0.22s ease;
}

.endorse-item:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-soft);
}

.latest-item {
  display: grid;
  gap: 0.5rem;
}

.latest-item span {
  color: var(--color-primary);
  font-size: 0.84rem;
  font-weight: 700;
}

@media (min-width: 900px) {
  .guide-grid {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }

  .trust-ribbon {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }

  .endorse-grid {
    grid-template-columns: repeat(6, minmax(0, 1fr));
  }
}

@media (max-width: 900px) {
  .hero-start-surface {
    min-height: 620px;
    align-items: flex-start;
    background-position: 62% center;
  }

  .hero-start-shell {
    padding-top: 2rem;
    padding-bottom: 1.8rem;
  }

  .hero-start-actions {
    display: grid;
    grid-template-columns: 1fr;
  }

  .hero-switch-btn {
    width: 40px;
    height: 40px;
  }

  .hero-switch-prev {
    left: 0.45rem;
  }

  .hero-switch-next {
    right: 0.45rem;
  }

  .hero-btn {
    width: 100%;
  }

  .hero-start-stats {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0.55rem;
  }

  .hero-start-stats article {
    min-height: 156px;
  }

  .hero-start-stats article:last-child {
    grid-column: 1 / -1;
  }

  .guide-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .section-strip {
    gap: 0.85rem;
  }

  .section-strip span {
    font-size: 0.76rem;
  }

  .guide-card:last-child {
    grid-column: 1 / -1;
  }
}
</style>
