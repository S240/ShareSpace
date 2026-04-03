<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import SiteHeader from './components/SiteHeader.vue'
</script>

<template>
  <div class="app-shell">
    <SiteHeader />
    <main class="site-main">
      <RouterView />
    </main>

    <footer class="site-footer">
      <section class="section-block cta-wrap">
        <div class="container cta-panel">
          <div>
            <p class="eyebrow">Call To Action</p>
            <h1 class="title">Let's talk.</h1>
          </div>
          <RouterLink to="/contact" class="btn btn-primary">Contact Me</RouterLink>
        </div>
        <div class="container footer-wrap">
          <p>© 2026 ShareSpace. 用作品说话，用价值被记住。</p>
        </div>
      </section>
    </footer>
  </div>
</template>

<style scoped>
.site-footer {
  padding: 0;
  border-top: 1px solid rgba(34, 197, 94, 0.18);
  background: #020a08;
}

.footer-wrap {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  /* padding: 0.6rem 0 0.8rem; */
  font-size: 0.88rem;
  color: rgba(226, 232, 240, 0.72);
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
}

.footer-links a {
  font-weight: 700;
}

.cta-wrap {
  margin-top: 0;
  padding-top: clamp(0.45rem, 1.2vw, 0.9rem);
  border-top: 0;
  background:
    radial-gradient(circle at 50% 95%, rgba(16, 185, 129, 0.2) 0%, rgba(3, 22, 20, 0) 42%),
    linear-gradient(180deg, #030a08 0%, #03110d 55%, #041915 100%);
  position: relative;
  overflow: hidden;
}

.cta-wrap::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(to right, rgba(45, 212, 191, 0.2) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(45, 212, 191, 0.2) 1px, transparent 1px);
  background-size: 54px 54px;
  opacity: 0.72;
  pointer-events: none;
}

.cta-wrap::after {
  content: '';
  position: absolute;
  inset: -18% -10% -30%;
  background:
    radial-gradient(circle at 20% 80%, rgba(16, 185, 129, 0.24) 0%, rgba(16, 185, 129, 0) 46%),
    radial-gradient(circle at 50% 83%, rgba(16, 185, 129, 0.22) 0%, rgba(16, 185, 129, 0) 48%),
    radial-gradient(circle at 80% 80%, rgba(16, 185, 129, 0.24) 0%, rgba(16, 185, 129, 0) 46%);
  filter: blur(12px);
  opacity: 0.86;
  pointer-events: none;
}

.cta-panel {
  display: grid;
  gap: 0.95rem;
  align-items: center;
  position: relative;
  z-index: 1;
}

.cta-wrap .eyebrow {
  margin-top: 0.32rem;
  margin-bottom: 0.68rem;
  font-size: 0.72rem;
  letter-spacing: 0.12em;
  color: rgba(226, 232, 240, 0.76);
  background: transparent;
}

.cta-wrap .title {
  margin: 0 auto;
  max-width: 22ch;
  font-size: clamp(1.4rem, 3.6vw, 2.05rem);
  line-height: 1.22;
  font-weight: 800;
  text-align: center;
  color: #f8fafc;
  text-shadow: 0 6px 24px rgba(20, 184, 166, 0.16);
}

.cta-wrap .btn-primary {
  justify-self: start;
  /* margin-top: 10rem; */
  min-height: 42px;
  padding: 0.5rem 1.08rem;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.28);
  color: #0f172a;
  background: linear-gradient(180deg, #ffffff 0%, #edf2f7 100%);
  box-shadow: 0 9px 22px rgba(2, 6, 23, 0.28);
  font-size: 0.86rem;
  font-weight: 800;
}

.cta-wrap .btn-primary:hover {
  background: linear-gradient(180deg, #ffffff 0%, #e6edf5 100%);
}

@media (min-width: 780px) {
  .cta-panel {
    grid-template-columns: auto 1fr auto;
    column-gap: clamp(0.75rem, 2vw, 1.8rem);
    align-items: center;
  }

  .cta-panel > div {
    display: contents;
  }

  .cta-wrap .eyebrow {
    margin: 0;
    align-self: center;
    white-space: nowrap;
  }

  .cta-wrap .title {
    margin: 0;
    max-width: none;
    justify-self: center;
  }

  .cta-wrap .btn-primary {
    justify-self: end;
    margin-top: 0;
  }

  .footer-wrap {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
}

@media (max-width: 900px) {
  .cta-wrap .title {
    max-width: 100%;
  }
}
</style>
