<script setup>
import { ref, onMounted } from 'vue'
import logoUrl from './assets/logo.png'

const templates = [
  {
    id: 'highlight-mix',
    index: '01',
    name: '高光混剪',
    summary: '把长素材里的高能瞬间提炼成短平快的传播资产。',
    description: '从素材中自动识别高能片段，提取情绪爆点、冲突转折和视觉记忆点，剪成节奏紧凑的 60 秒左右短片。它适合用来快速展示一部剧最有吸引力的部分，让客户在很短时间内看到故事张力和内容卖点。',
    scene: ['短视频投放预告', '剧集招商开场', '社媒种草', '信息流广告素材', '客户会议快速暖场'],
    samples: [
      { title: '高光样片', url: 'https://video-cat.oss-cn-shanghai.aliyuncs.com/demo/3.mp4' },
    ],
  },
  {
    id: 'multi-narration',
    index: '02',
    name: '精选片段',
    summary: '按剧情节点拆分内容，形成可连续发布的系列解说。',
    description: '按照剧情结构自动拆分不同事件、冲突节点和情绪段落，为每一段生成相对独立的解说内容。它能把长剧内容整理成多个清晰片段，让观众按顺序理解人物关系、剧情推进和关键转折，适合做连续更新型内容。',
    scene: ['剧集分集解说', '账号连续发布', '长内容拆条', '客户分阶段看点汇报', '系列化短视频运营'],
    samples: [
      { title: '精选片段样片 1', url: 'https://video-cat.oss-cn-shanghai.aliyuncs.com/demo/1.mp4' },
      { title: '精选片段样片 2', url: 'https://video-cat.oss-cn-shanghai.aliyuncs.com/demo/11.mp4' },
    ],
  },
  {
    id: 'story-summary',
    index: '03',
    name: '剧情概要',
    summary: '用一段完整叙事帮助客户快速理解故事主线。',
    description: '先判断人物、关系和主要矛盾，再用简洁语言概括完整剧情脉络。它不追求逐镜头复述，而是帮助客户快速掌握故事背景、主线冲突、人物动机和结局走向，适合在正式看片前建立完整认知。',
    scene: ['客户看片前 briefing', '商务内部材料', '片方沟通', '项目初筛', '快速判断内容是否适配渠道'],
    samples: [
      { title: '剧情概要样片 1', url: 'https://video-cat.oss-cn-shanghai.aliyuncs.com/demo/2.mp4' },
      { title: '剧情概要样片 2', url: 'https://video-cat.oss-cn-shanghai.aliyuncs.com/demo/22.mp4' },
    ],
  },
  {
    id: 'easy-narration',
    index: '04',
    name: '懒人解说',
    summary: '用轻松口吻降低理解门槛，让普通观众快速入戏。',
    description: '面向不想完整看片的观众，用轻松直接的语言讲清楚剧情发生了什么、人物为什么这么做，以及最后产生什么结果。内容节奏更平顺，理解门槛低，适合让普通观众快速进入剧情并产生继续观看兴趣。',
    scene: ['泛娱乐账号', '轻量剧情科普', '快速拉新', '站外导流', '低门槛内容说明'],
    samples: [
      { title: '懒人解说样片', url: 'https://video-cat.oss-cn-shanghai.aliyuncs.com/demo/5.mp4' },
    ],
  },
]

const activeSampleIndex = ref({})

function currentSample(template) {
  return template.samples[activeSampleIndex.value[template.id] || 0]
}

function setSample(template, index) {
  activeSampleIndex.value[template.id] = index
}

function scrollTo(id) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.1 }
  )
  document.querySelectorAll('.fade-in').forEach((el) => observer.observe(el))
})
</script>

<template>
  <header class="nav">
    <div class="nav-inner">
      <button class="nav-logo" type="button" @click="scrollTo('top')">
        <img class="nav-logo-mark" :src="logoUrl" alt="DramaFlow" />
        <span class="nav-logo-text">DramaFlow</span>
      </button>
      <nav class="nav-links">
        <button
          v-for="t in templates"
          :key="t.id"
          class="nav-link"
          type="button"
          @click="scrollTo(t.id)"
        >
          <span class="nav-link-index">{{ t.index }}</span>
          <span class="nav-link-name">{{ t.name }}</span>
        </button>
      </nav>
    </div>
  </header>

  <section id="top" class="hero">
    <div class="hero-inner">
      <div class="hero-copy">
        <p class="hero-kicker">DramaFlow Showcase</p>
        <h1 class="hero-title">
          <span>核心模板</span>
          <span>能力展示</span>
        </h1>
        <p class="hero-subtitle">一页讲清四种已配样片的视频生产模板，帮助客户快速理解从素材高光、精选片段到剧情概要的核心能力。</p>
        <div class="hero-actions">
          <button class="primary-action" type="button" @click="scrollTo('highlight-mix')">查看模板</button>
          <button class="secondary-action" type="button" @click="scrollTo('easy-narration')">查看懒人解说</button>
        </div>
      </div>
      <div class="hero-board" aria-label="模板总览">
        <button
          v-for="t in templates"
          :key="t.id"
          class="hero-template"
          type="button"
          @click="scrollTo(t.id)"
        >
          <span class="hero-template-index">{{ t.index }}</span>
          <span class="hero-template-name">{{ t.name }}</span>
          <span class="hero-template-summary">{{ t.summary }}</span>
        </button>
      </div>
    </div>
    <div class="hero-scroll-hint">
      <span>下滑查看模板详情</span>
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
        <path d="M8 3v10M4 9l4 4 4-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </div>
  </section>

  <main class="main">
    <section
      v-for="(t, i) in templates"
      :key="t.id"
      :id="t.id"
      class="template-section"
      :class="{ 'template-section--alt': i % 2 === 1 }"
    >
      <div class="template-inner fade-in">
        <div class="template-info">
          <div class="template-header">
            <span class="template-index">{{ t.index }}</span>
            <div>
              <h2 class="template-name">{{ t.name }}</h2>
              <p class="template-summary">{{ t.summary }}</p>
            </div>
          </div>
          <div class="template-description-card">
            <span class="content-label">模板描述</span>
            <p class="template-description">{{ t.description }}</p>
          </div>
          <div class="template-scene">
            <span class="scene-label">应用场景</span>
            <div class="scene-tags">
              <span v-for="s in t.scene" :key="s" class="scene-tag">{{ s }}</span>
            </div>
          </div>
        </div>

        <div class="sample-card">
          <div class="sample-topline">
            <span class="sample-label">{{ currentSample(t).title }}</span>
            <span class="sample-status">{{ t.samples.length > 1 ? `${t.samples.length} 个样片` : '可播放' }}</span>
          </div>
          <div class="sample-media">
            <video
              :key="`${t.id}-${activeSampleIndex[t.id] || 0}`"
              :src="currentSample(t).url"
              controls
              preload="metadata"
              class="sample-video"
            />
          </div>
          <div v-if="t.samples.length > 1" class="sample-switcher" :aria-label="`${t.name} 样片切换`">
            <button
              v-for="(sample, sampleIndex) in t.samples"
              :key="sample.url"
              class="sample-switch"
              :class="{ 'sample-switch--active': (activeSampleIndex[t.id] || 0) === sampleIndex }"
              type="button"
              @click="setSample(t, sampleIndex)"
            >
              {{ sampleIndex + 1 }}
            </button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <span class="footer-brand">DramaFlow</span>
    <span class="footer-sep"></span>
    <span class="footer-text">核心模板能力展示</span>
  </footer>
</template>

<style scoped>
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: var(--nav-height);
  background: rgba(255, 255, 255, 0.9);
  border-bottom: 1px solid rgba(220, 229, 238, 0.9);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  z-index: 100;
}

.nav-inner {
  max-width: 1240px;
  height: 100%;
  margin: 0 auto;
  padding: 0 28px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 28px;
}

.nav-logo {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  border: 0;
  background: transparent;
  color: var(--color-text-primary);
  cursor: pointer;
}

.nav-logo-mark {
  width: 30px;
  height: 30px;
  object-fit: contain;
}

.nav-logo-text {
  font-size: 15px;
  font-weight: 760;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 4px;
  overflow-x: auto;
  scrollbar-width: none;
}

.nav-links::-webkit-scrollbar {
  display: none;
}

.nav-link {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  min-height: 34px;
  padding: 0 11px;
  border: 1px solid transparent;
  border-radius: 999px;
  background: transparent;
  color: var(--color-text-secondary);
  cursor: pointer;
  white-space: nowrap;
  transition: border-color 0.2s ease, background 0.2s ease, color 0.2s ease;
}

.nav-link:hover {
  background: var(--color-accent-soft);
  border-color: var(--color-border);
  color: var(--color-accent-strong);
}

.nav-link-index {
  color: var(--color-accent);
  font-size: 10px;
  font-weight: 760;
  font-variant-numeric: tabular-nums;
}

.nav-link-name {
  font-size: 13px;
  font-weight: 620;
}

.hero {
  min-height: 100vh;
  padding: calc(var(--nav-height) + 68px) 24px 74px;
  position: relative;
  display: flex;
  align-items: center;
}

.hero-inner {
  width: min(1240px, 100%);
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(320px, 0.88fr) minmax(440px, 1.12fr);
  gap: 56px;
  align-items: center;
}

.hero-copy {
  max-width: 520px;
}

.hero-kicker {
  margin-bottom: 14px;
  color: var(--color-accent-strong);
  font-size: 13px;
  font-weight: 760;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.hero-title {
  display: flex;
  flex-direction: column;
  gap: 4px;
  max-width: 620px;
  font-size: clamp(40px, 5vw, 64px);
  font-weight: 820;
  line-height: 1.04;
  color: var(--color-text-primary);
}

.hero-subtitle {
  margin-top: 24px;
  max-width: 500px;
  color: var(--color-text-secondary);
  font-size: 17px;
  line-height: 1.9;
}

.hero-actions {
  margin-top: 34px;
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.primary-action,
.secondary-action {
  min-height: 44px;
  padding: 0 18px;
  border-radius: var(--radius);
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.primary-action {
  border: 1px solid var(--color-accent-strong);
  background: var(--color-accent);
  color: #fff;
  box-shadow: 0 12px 28px rgba(47, 161, 213, 0.22);
}

.secondary-action {
  border: 1px solid var(--color-border-strong);
  background: rgba(255, 255, 255, 0.76);
  color: var(--color-accent-strong);
}

.primary-action:hover,
.secondary-action:hover {
  transform: translateY(-1px);
}

.hero-board {
  display: grid;
  grid-template-columns: 1fr;
  gap: 12px;
  padding: 18px;
  border: 1px solid var(--color-border);
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.84);
  box-shadow: var(--shadow-soft);
}

.hero-template {
  min-height: 128px;
  padding: 18px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  border: 1px solid rgba(217, 229, 227, 0.9);
  border-radius: var(--radius);
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.98), rgba(247, 249, 252, 0.98));
  color: inherit;
  text-align: left;
  cursor: pointer;
  transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
}

.hero-template:hover {
  transform: translateY(-3px);
  border-color: rgba(47, 161, 213, 0.42);
  box-shadow: var(--shadow-panel);
}

.hero-template-index {
  color: var(--color-accent-strong);
  font-size: 12px;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
}

.hero-template-name {
  font-size: 20px;
  font-weight: 800;
  color: var(--color-text-primary);
}

.hero-template-summary {
  color: var(--color-text-secondary);
  font-size: 13px;
  line-height: 1.65;
}

.hero-scroll-hint {
  position: absolute;
  left: 50%;
  bottom: 26px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  color: var(--color-text-muted);
  font-size: 12px;
  transform: translateX(-50%);
  animation: float 2.4s ease-in-out infinite;
}

@keyframes float {
  0%, 100% {
    transform: translateX(-50%) translateY(0);
  }
  50% {
    transform: translateX(-50%) translateY(6px);
  }
}

.main {
  position: relative;
}

.template-section {
  min-height: 100vh;
  padding: 92px 24px;
  display: flex;
  align-items: center;
  background: #ffffff;
}

.template-section--alt {
  background: var(--color-surface-soft);
}

.template-inner {
  width: min(1180px, 100%);
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(320px, 0.92fr) minmax(420px, 1.08fr);
  gap: 60px;
  align-items: center;
}

.template-header {
  display: flex;
  align-items: flex-start;
  gap: 18px;
  margin-bottom: 24px;
}

.template-index {
  width: 48px;
  height: 48px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  border: 1px solid rgba(47, 161, 213, 0.28);
  border-radius: var(--radius);
  background: rgba(47, 161, 213, 0.1);
  color: var(--color-accent-strong);
  font-size: 14px;
  font-weight: 820;
  font-variant-numeric: tabular-nums;
}

.template-name {
  font-size: clamp(30px, 4vw, 48px);
  line-height: 1.08;
  font-weight: 820;
  color: var(--color-text-primary);
}

.template-summary {
  margin-top: 10px;
  color: var(--color-accent-strong);
  font-size: 16px;
  font-weight: 680;
  line-height: 1.7;
}

.template-description-card {
  padding: 22px 24px;
  border-left: 3px solid var(--color-accent);
  background: linear-gradient(90deg, rgba(47, 161, 213, 0.08), rgba(47, 161, 213, 0));
}

.content-label,
.scene-label,
.sample-label {
  color: var(--color-text-muted);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.template-description {
  margin-top: 8px;
  color: var(--color-text-secondary);
  font-size: 15px;
  line-height: 1.95;
}

.template-scene {
  margin-top: 28px;
}

.scene-tags {
  margin-top: 12px;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.scene-tag {
  min-height: 32px;
  display: inline-flex;
  align-items: center;
  padding: 0 12px;
  border: 1px solid var(--color-border);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.74);
  color: var(--color-text-secondary);
  font-size: 13px;
  font-weight: 620;
  white-space: nowrap;
}

.sample-card {
  padding: 18px;
  border: 1px solid var(--color-border);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.82);
  box-shadow: var(--shadow-soft);
  width: min(420px, 100%);
  justify-self: center;
}

.sample-topline {
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.sample-status {
  min-height: 26px;
  display: inline-flex;
  align-items: center;
  padding: 0 10px;
  border-radius: 999px;
  background: var(--color-accent-soft);
  color: var(--color-accent-strong);
  font-size: 12px;
  font-weight: 720;
  white-space: nowrap;
}

.sample-media {
  position: relative;
  overflow: hidden;
  aspect-ratio: 9 / 16;
  width: min(360px, 100%);
  margin: 0 auto;
  border-radius: var(--radius);
  border: 1px solid rgba(194, 211, 226, 0.9);
  background: #05080d;
}

.sample-switcher {
  margin-top: 12px;
  display: flex;
  justify-content: center;
  gap: 8px;
}

.sample-switch {
  width: 34px;
  height: 28px;
  border: 1px solid var(--color-border-strong);
  border-radius: 999px;
  background: #fff;
  color: var(--color-text-secondary);
  font-size: 12px;
  font-weight: 760;
  cursor: pointer;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.sample-switch:hover,
.sample-switch--active {
  border-color: var(--color-accent);
  background: var(--color-accent);
  color: #fff;
}

.sample-video {
  width: 100%;
  height: 100%;
  object-fit: contain;
  position: relative;
  z-index: 1;
}

.sample-placeholder {
  position: absolute;
  inset: 0;
  display: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  overflow: hidden;
  color: #fff;
  text-align: center;
  z-index: 2;
}

.sample-placeholder::before {
  content: "";
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.09) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.07) 1px, transparent 1px);
  background-size: 34px 34px;
  opacity: 0.72;
}

.sample-placeholder--visible {
  display: flex;
}

.sample-frame {
  position: absolute;
  inset: 18px;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 10px;
  opacity: 0.2;
}

.sample-frame span {
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.9);
}

.play-icon,
.sample-placeholder-title,
.sample-placeholder-hint {
  position: relative;
  z-index: 1;
}

.play-icon {
  filter: drop-shadow(0 10px 24px rgba(0, 0, 0, 0.24));
}

.sample-placeholder-title {
  font-size: 18px;
  font-weight: 820;
}

.sample-placeholder-hint {
  color: rgba(255, 255, 255, 0.78);
  font-size: 13px;
  font-weight: 620;
}

.footer {
  min-height: 88px;
  padding: 26px 24px;
  border-top: 1px solid var(--color-border);
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  color: var(--color-text-muted);
  font-size: 13px;
}

.footer-brand {
  color: var(--color-text-primary);
  font-weight: 800;
}

.footer-sep {
  width: 1px;
  height: 14px;
  background: var(--color-border-strong);
}

@media (max-width: 980px) {
  .nav-inner {
    padding: 0 18px;
    justify-content: flex-start;
  }

  .nav-logo-text {
    display: none;
  }

  .hero {
    min-height: auto;
    padding-top: calc(var(--nav-height) + 42px);
  }

  .hero-inner,
  .template-inner {
    grid-template-columns: 1fr;
    gap: 34px;
  }

  .hero-copy {
    max-width: 720px;
  }

  .hero-title {
    max-width: 9em;
  }

  .template-section {
    min-height: auto;
    padding: 72px 22px;
  }

  .sample-card {
    max-width: 420px;
    margin: 0 auto;
  }
}

@media (max-width: 680px) {
  :root {
    --nav-height: 58px;
  }

  .nav-inner {
    gap: 12px;
  }

  .nav-link {
    min-height: 32px;
    padding: 0 10px;
  }

  .nav-link-index {
    display: none;
  }

  .hero {
    padding: calc(var(--nav-height) + 34px) 18px 58px;
  }

  .hero-kicker {
    font-size: 11px;
  }

  .hero-title {
    font-size: 42px;
  }

  .hero-subtitle {
    font-size: 15px;
    line-height: 1.8;
  }

  .hero-actions {
    flex-direction: column;
  }

  .primary-action,
  .secondary-action {
    width: 100%;
  }

  .hero-board {
    grid-template-columns: 1fr;
    padding: 12px;
    border-radius: 12px;
  }

  .hero-template {
    min-height: 118px;
  }

  .template-section {
    padding: 58px 18px;
  }

  .template-header {
    gap: 13px;
  }

  .template-index {
    width: 40px;
    height: 40px;
  }

  .template-name {
    font-size: 30px;
  }

  .template-summary {
    font-size: 14px;
  }

  .template-description-card {
    padding: 18px 18px;
  }

  .sample-card {
    padding: 12px;
    border-radius: 12px;
  }

  .sample-topline {
    align-items: flex-start;
    flex-direction: column;
    gap: 8px;
  }

  .scene-tag {
    max-width: 100%;
    white-space: normal;
  }
}
</style>
