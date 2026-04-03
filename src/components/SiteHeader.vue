<script setup lang="ts">
import { ref, watch } from 'vue'
import { RouterLink, useRoute } from 'vue-router'

const route = useRoute()
const isMenuOpen = ref(false)

const links = [
  { name: 'Home', to: '/' },
  { name: 'About', to: '/about' },
  { name: 'Works', to: '/works' },
  { name: 'Content', to: '/content' },
  { name: 'Impact', to: '/impact' },
  { name: 'Media', to: '/media' },
  { name: 'Contact', to: '/contact' },
]

watch(
  () => route.fullPath,
  () => {
    isMenuOpen.value = false
  },
)
</script>

<template>
  <header class="site-header">
    <div class="container nav-wrap">
      <RouterLink to="/" class="brand" aria-label="Back to home">
        <!-- <img src="/brand-mark.svg" alt="个人品牌标识" class="brand-mark" /> -->
        <div>
          <strong class="brand-title">
            <span class="word-share">Share</span>
            <span class="word-space">Space</span>
          </strong>
          <p class="brand-sub">创作 x 价值</p>
        </div>
      </RouterLink>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="isMenuOpen"
        aria-label="Toggle navigation menu"
        @click="isMenuOpen = !isMenuOpen"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <nav class="nav-links" :class="{ open: isMenuOpen }">
        <RouterLink v-for="item in links" :key="item.to" :to="item.to" class="nav-link">
          {{ item.name }}
        </RouterLink>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 40;
  backdrop-filter: blur(10px);
  background: rgba(248, 250, 252, 0.92);
  border-bottom: 1px solid rgba(17, 24, 39, 0.12);
}

.nav-wrap {
  min-height: var(--nav-height);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.72rem;
}

.brand-mark {
  width: 40px;
  height: 40px;
  border-radius: 12px;
}

.brand-title {
  display: inline-flex;
  align-items: baseline;
  gap: 0.34em;
  font-family: var(--font-brand);
  font-size: 1.55rem;
  font-weight: 600;
  line-height: 1;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  white-space: nowrap;
}

.word-share {
  color: #0abab5;
  background-image: linear-gradient(90deg, #62dfda 0%, #0abab5 48%, #009fa5 100%);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.word-space {
  color: #8a6347;
}

.brand-sub {
  margin: 0.22rem 0 0;
  font-size: 0.66rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(17, 24, 39, 0.72);
}

.menu-toggle {
  width: 40px;
  height: 40px;
  border-radius: 999px;
  border: 1px solid rgba(17, 24, 39, 0.2);
  background: #fff;
  display: inline-flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 4px;
}

.menu-toggle span {
  width: 18px;
  height: 2px;
  background: var(--color-ink);
}

.nav-links {
  position: absolute;
  top: calc(var(--nav-height) - 2px);
  left: 0;
  right: 0;
  display: grid;
  gap: 0.3rem;
  padding: 0.8rem 1.2rem 1rem;
  background: rgba(248, 250, 252, 0.98);
  border-bottom: 1px solid rgba(17, 24, 39, 0.12);
  transform-origin: top;
  transform: scaleY(0);
  opacity: 0;
  pointer-events: none;
  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}

.nav-links.open {
  transform: scaleY(1);
  opacity: 1;
  pointer-events: auto;
}

.nav-link {
  border-radius: 10px;
  padding: 0.52rem 0.7rem;
  text-align: center;
  font-family: var(--font-slogan);
  font-size: 0.76rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: transparent;
  background-image: linear-gradient(90deg, #4f7890 0%, #a36f48 100%);
  background-clip: text;
  -webkit-background-clip: text;
  transition:
    background-color 0.2s ease,
    transform 0.2s ease;
}

.nav-link:hover {
  background-color: rgba(15, 118, 110, 0.08);
  transform: translateY(-1px);
}

.nav-link.router-link-active {
  font-weight: 700;
  color: #111827;
  background-image: none;
  -webkit-text-fill-color: #111827;
}

.nav-link.router-link-active:hover {
  background-color: transparent;
  transform: translateY(0);
}

@media (min-width: 1024px) {
  .menu-toggle {
    display: none;
  }

  .nav-links {
    position: static;
    display: flex;
    align-items: center;
    gap: 0.42rem;
    padding: 0;
    border: 0;
    transform: none;
    opacity: 1;
    pointer-events: auto;
    background: transparent;
  }

  .nav-link {
    padding: 0.5rem 0.68rem;
    letter-spacing: 0.16em;
  }
}
</style>
