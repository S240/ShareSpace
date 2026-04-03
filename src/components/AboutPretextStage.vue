<script setup lang="ts">
import {
  layoutNextLine,
  prepareWithSegments,
  type LayoutCursor,
  type PreparedTextWithSegments,
} from '@chenglou/pretext'
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

type Interval = {
  left: number
  right: number
}

type PositionedLine = {
  x: number
  y: number
  text: string
  lineHeight: number
}

type PointerState = {
  x: number
  y: number
  active: boolean
}

const props = defineProps<{
  paragraphs: string[]
}>()

const stageRef = ref<HTMLDivElement | null>(null)
const stageWidth = ref(0)
const stageHeight = ref(0)

const headlineLines = ref<PositionedLine[]>([])
const bodyLines = ref<PositionedLine[]>([])
const wavePaths = ref<string[]>([])
const electricSamples = ref<Array<{ x: number; y: number }>>([])
const pointer = ref<PointerState>({ x: 0, y: 0, active: false })
const videoRef = ref<HTMLVideoElement | null>(null)
const headlineMeta = ref({ left: 0, top: 0, height: 0 })
const playerMeta = ref({ left: 0, top: 0, width: 280, height: 158 })
const lineVisibility = ref(1)
const stageReady = ref(false)
const videoReady = ref(false)
const showLoadingMask = computed(() => !(stageReady.value && videoReady.value))

const headlineText = 'The performance improvement'
const bodyText = computed(() => props.paragraphs.join('\n\n'))
const gradientId = `curve-gradient-${Math.random().toString(36).slice(2, 8)}`
const introVideoSrc = '/intro.mp4'

const bodyFont = `18px "Iowan Old Style", "Palatino Linotype", "Book Antiqua", Palatino, serif`
const bodyLineHeight = 30

const curveBaseYRatioMin = 0.22
const curveBaseYRatioMax = 0.78
const curveFollowRadius = 230
const curveFollowStrength = 0.28
const electricLineHalfWidth = 18
const electricSlotMinWidth = 88

let preparedBody: PreparedTextWithSegments | null = null
let preparedHeadline: PreparedTextWithSegments | null = null
let headlineFont = ''
let headlineLineHeight = 0
let lastFrame = 0
let elapsedTime = 0
let rafId: number | null = null
let resizeObserver: ResizeObserver | null = null
let nextInterferenceAt = 2.8
let interferenceEndAt = 0
let interferenceCenterX = 0
let interferenceWidth = 140
let interferenceAmplitude = 12
let interferenceNoisePhase = 0
let curveBaseYRatioCurrent = 0.5
let curveBaseYRatioTarget = 0.5
let nextBaseShiftAt = 0.35
let loadingMaskTimer: number | null = null

const clamp = (value: number, min: number, max: number) => Math.min(max, Math.max(min, value))

const carveSlots = (base: Interval, blocked: Interval[]): Interval[] => {
  let slots: Interval[] = [base]

  for (let i = 0; i < blocked.length; i++) {
    const segment = blocked[i]!
    const next: Interval[] = []

    for (let j = 0; j < slots.length; j++) {
      const slot = slots[j]!
      if (segment.right <= slot.left || segment.left >= slot.right) {
        next.push(slot)
        continue
      }

      if (segment.left > slot.left) {
        next.push({ left: slot.left, right: segment.left })
      }
      if (segment.right < slot.right) {
        next.push({ left: segment.right, right: slot.right })
      }
    }

    slots = next
  }

  return slots.filter((slot) => slot.right - slot.left >= electricSlotMinWidth)
}

const buildHeadlinePrepared = () => {
  const size = clamp(Math.floor(stageWidth.value * 0.05), 30, 56)
  headlineLineHeight = Math.round(size * 0.93)
  headlineFont = `italic 500 ${size}px "Playfair Display", "Times New Roman", serif`
  preparedHeadline = prepareWithSegments(headlineText, headlineFont)
}

const buildBodyPrepared = () => {
  preparedBody = prepareWithSegments(bodyText.value, bodyFont, { whiteSpace: 'pre-wrap' })
}

const electricNoise = (x: number, timeSec: number, seed: number) => {
  const a = Math.sin(x * 0.29 + timeSec * 34 + seed)
  const b = Math.sin(x * 0.91 - timeSec * 57 + seed * 1.7)
  const c = Math.sin(x * 1.73 + timeSec * 83 + seed * 0.37)
  const step = Math.sign(Math.sin(x * 0.18 + timeSec * 24 + seed)) * 0.55
  return a * 0.28 + b * 0.22 + c * 0.18 + step
}

const pickRandomBaseYRatio = () =>
  curveBaseYRatioMin + Math.random() * (curveBaseYRatioMax - curveBaseYRatioMin)

const updateInterferenceState = (timeSec: number) => {
  if (!pointer.value.active && timeSec > interferenceEndAt && timeSec >= nextBaseShiftAt) {
    curveBaseYRatioTarget = pickRandomBaseYRatio()
    nextBaseShiftAt = timeSec + 1.1 + Math.random() * 1.8
  }

  if (pointer.value.active) {
    interferenceEndAt = 0
    nextInterferenceAt = timeSec + 2.8
    return
  }

  if (timeSec >= nextInterferenceAt) {
    const stageW = Math.max(stageWidth.value, 1)
    interferenceCenterX = Math.random() * stageW
    interferenceWidth = 100 + Math.random() * 220
    interferenceAmplitude = 5 + Math.random() * 7
    interferenceNoisePhase = Math.random() * 200
    curveBaseYRatioTarget = curveBaseYRatioCurrent
    interferenceEndAt = timeSec + 0.64 + Math.random() * 0.64
    nextInterferenceAt = timeSec + 3.2 + Math.random() * 5.6
  }
}

const waveYAt = (x: number, timeSec: number, offset = 0) => {
  const baseY = stageHeight.value * curveBaseYRatioCurrent + offset
  let y = baseY

  if (pointer.value.active) {
    const dx = x - pointer.value.x
    const influence = Math.exp(-(dx * dx) / (2 * curveFollowRadius * curveFollowRadius))
    y += (pointer.value.y - y) * influence * curveFollowStrength
    y += electricNoise(x, timeSec, 0.8) * (8 + influence * 22)
  } else if (timeSec <= interferenceEndAt) {
    const dx = x - interferenceCenterX
    const envelope = Math.exp(-(dx * dx) / (2 * interferenceWidth * interferenceWidth))
    y +=
      envelope *
      electricNoise(x, interferenceNoisePhase + timeSec * 0.55, 1.6) *
      interferenceAmplitude
  }

  return y
}

const buildWavePaths = (timeSec: number) => {
  if (lineVisibility.value <= 0.05) {
    electricSamples.value = []
    wavePaths.value = []
    return
  }

  const step = 12
  let primary = `M 0 ${waveYAt(0, timeSec, 0).toFixed(2)}`
  const samples: Array<{ x: number; y: number }> = [{ x: 0, y: waveYAt(0, timeSec, 0) }]

  for (let x = step; x <= stageWidth.value; x += step) {
    const y = waveYAt(x, timeSec, 0)
    primary += ` L ${x} ${y.toFixed(2)}`
    samples.push({ x, y })
  }

  electricSamples.value = samples
  wavePaths.value = [primary]
}

const layoutHeadline = (left: number, top: number, maxWidth: number) => {
  if (!preparedHeadline) {
    headlineLines.value = []
    return 0
  }

  const nextHeadlineLines: PositionedLine[] = []
  let cursor: LayoutCursor = { segmentIndex: 0, graphemeIndex: 0 }
  let y = top

  while (true) {
    const line = layoutNextLine(preparedHeadline, cursor, maxWidth)
    if (!line) {
      break
    }

    if (
      line.end.segmentIndex === cursor.segmentIndex &&
      line.end.graphemeIndex === cursor.graphemeIndex
    ) {
      break
    }

    nextHeadlineLines.push({ x: left, y, text: line.text, lineHeight: headlineLineHeight })
    cursor = line.end
    y += headlineLineHeight
  }

  headlineLines.value = nextHeadlineLines
  return y
}

const layoutBody = (top: number, left: number, maxWidth: number, maxHeight: number) => {
  if (!preparedBody) {
    bodyLines.value = []
    return
  }

  const columns = maxWidth > 980 ? 2 : 1
  const colGap = columns === 1 ? 0 : 28
  const colWidth = Math.floor((maxWidth - colGap * (columns - 1)) / columns)

  const nextBodyLines: PositionedLine[] = []
  let cursor: LayoutCursor = { segmentIndex: 0, graphemeIndex: 0 }

  for (let col = 0; col < columns; col++) {
    let y = top
    const colLeft = left + col * (colWidth + colGap)

    while (y + bodyLineHeight <= top + maxHeight) {
      const bandTop = y
      const bandBottom = y + bodyLineHeight
      const blocked: Interval[] = []

      if (lineVisibility.value <= 0.05) {
        const fullLine = layoutNextLine(preparedBody, cursor, colWidth)
        if (!fullLine) {
          bodyLines.value = nextBodyLines
          return
        }

        if (
          fullLine.end.segmentIndex === cursor.segmentIndex &&
          fullLine.end.graphemeIndex === cursor.graphemeIndex
        ) {
          bodyLines.value = nextBodyLines
          return
        }

        nextBodyLines.push({
          x: Math.round(colLeft),
          y: Math.round(y),
          text: fullLine.text,
          lineHeight: bodyLineHeight,
        })
        cursor = fullLine.end
        y += bodyLineHeight
        continue
      }

      for (let i = 0; i < electricSamples.value.length; i++) {
        const sample = electricSamples.value[i]!
        if (
          sample.x < colLeft - electricLineHalfWidth ||
          sample.x > colLeft + colWidth + electricLineHalfWidth
        ) {
          continue
        }

        if (
          sample.y >= bandTop - electricLineHalfWidth &&
          sample.y <= bandBottom + electricLineHalfWidth
        ) {
          blocked.push({
            left: sample.x - electricLineHalfWidth,
            right: sample.x + electricLineHalfWidth,
          })
        }
      }

      const slots = carveSlots({ left: colLeft, right: colLeft + colWidth }, blocked).sort(
        (a, b) => a.left - b.left,
      )

      if (slots.length === 0) {
        y += bodyLineHeight
        continue
      }

      let consumedAny = false

      for (let i = 0; i < slots.length; i++) {
        const slot = slots[i]!
        const line = layoutNextLine(preparedBody, cursor, slot.right - slot.left)
        if (!line) {
          bodyLines.value = nextBodyLines
          return
        }

        if (
          line.end.segmentIndex === cursor.segmentIndex &&
          line.end.graphemeIndex === cursor.graphemeIndex
        ) {
          bodyLines.value = nextBodyLines
          return
        }

        consumedAny = true
        nextBodyLines.push({
          x: Math.round(slot.left),
          y: Math.round(y),
          text: line.text,
          lineHeight: bodyLineHeight,
        })
        cursor = line.end
      }

      if (!consumedAny) {
        break
      }

      y += bodyLineHeight
    }
  }

  bodyLines.value = nextBodyLines
}

const layoutStage = (timeSec: number) => {
  if (!stageRef.value || stageWidth.value <= 0 || stageHeight.value <= 0) {
    return
  }

  const horizontalPad = stageWidth.value > 900 ? 44 : 20
  const topPad = stageWidth.value > 900 ? 32 : 18
  const isDesktopEditorial = stageWidth.value > 980

  let headlineLeft = horizontalPad + (stageWidth.value > 900 ? 12 : 8)
  let headlineTop = topPad + (stageWidth.value > 900 ? 18 : 12)
  let headlineWidth = Math.min(Math.floor(stageWidth.value * 0.46), 520)
  let bodyLeft = horizontalPad
  let bodyTop = 0
  let bodyWidth = 0
  let bodyHeight = 0

  if (isDesktopEditorial) {
    const quotePanelWidth = Math.min(Math.floor(stageWidth.value * 0.34), 430)
    const panelGap = 34

    headlineLeft = horizontalPad + 10
    headlineTop = topPad + 20
    headlineWidth = quotePanelWidth - 28

    bodyLeft = horizontalPad + quotePanelWidth + panelGap
    bodyTop = topPad + 10
    bodyWidth = Math.max(260, stageWidth.value - bodyLeft - horizontalPad)
    bodyHeight = Math.max(120, stageHeight.value - bodyTop - topPad)
  } else {
    bodyTop = 0
    bodyWidth = stageWidth.value - horizontalPad * 2
    bodyHeight = 0
  }

  const headlineBottom = layoutHeadline(headlineLeft, headlineTop, headlineWidth)
  const playerTop = headlineBottom + (stageWidth.value > 900 ? 12 : 10)
  const playerMaxWidth = stageWidth.value - horizontalPad * 2
  const playerWidth = Math.max(220, Math.min(playerMaxWidth, headlineWidth + 24))
  const playerHeight = Math.round(playerWidth * 0.5625)

  playerMeta.value = {
    left: headlineLeft - 20,
    top: playerTop + 100,
    width: playerWidth,
    height: playerHeight,
  }

  if (!isDesktopEditorial) {
    bodyTop = playerTop + playerHeight + (stageWidth.value > 900 ? 24 : 16)
    bodyWidth = stageWidth.value - horizontalPad * 2
    bodyHeight = Math.max(120, stageHeight.value - bodyTop - topPad)
  }

  headlineMeta.value = {
    left: headlineLeft,
    top: headlineTop,
    height: Math.max(48, headlineBottom - headlineTop),
  }

  layoutBody(bodyTop, bodyLeft, bodyWidth, bodyHeight)
  buildWavePaths(timeSec)
}

const onPointerMove = (event: PointerEvent) => {
  if (!stageRef.value) {
    return
  }

  const rect = stageRef.value.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top
  pointer.value = { x, y, active: true }
}

const onPointerLeave = () => {
  pointer.value.active = false
}

const frame = (timestamp: number) => {
  if (lastFrame === 0) {
    lastFrame = timestamp
  }

  const dt = Math.min((timestamp - lastFrame) / 1000, 0.06)
  lastFrame = timestamp
  elapsedTime += dt
  updateInterferenceState(elapsedTime)
  if (pointer.value.active || elapsedTime > interferenceEndAt) {
    curveBaseYRatioCurrent +=
      (curveBaseYRatioTarget - curveBaseYRatioCurrent) * Math.min(1, dt * 5.2)
  }

  const lineVisibleTarget = pointer.value.active || elapsedTime <= interferenceEndAt ? 1 : 0
  lineVisibility.value += (lineVisibleTarget - lineVisibility.value) * Math.min(1, dt * 10)
  if (lineVisibility.value < 0.001) {
    lineVisibility.value = 0
  }

  layoutStage(elapsedTime)

  rafId = requestAnimationFrame(frame)
}

const refreshSize = () => {
  if (!stageRef.value) {
    return
  }

  const bounds = stageRef.value.getBoundingClientRect()
  const nextWidth = Math.floor(bounds.width)
  const nextHeight = Math.floor(bounds.height)

  if (nextWidth <= 0 || nextHeight <= 0) {
    return
  }

  const widthChanged = nextWidth !== stageWidth.value
  const heightChanged = nextHeight !== stageHeight.value

  stageWidth.value = nextWidth
  stageHeight.value = nextHeight

  if (widthChanged || heightChanged) {
    buildHeadlinePrepared()
    buildBodyPrepared()
  }

  layoutStage(elapsedTime)
}

const onVideoLoaded = () => {
  videoReady.value = true
}

const onVideoError = () => {
  videoReady.value = true
}

watch(bodyText, () => {
  buildBodyPrepared()
  layoutStage(elapsedTime)
})

onMounted(async () => {
  if ('fonts' in document) {
    await document.fonts.ready
  }

  buildBodyPrepared()
  buildHeadlinePrepared()
  curveBaseYRatioCurrent = pickRandomBaseYRatio()
  curveBaseYRatioTarget = curveBaseYRatioCurrent
  refreshSize()
  stageReady.value = true

  if (videoRef.value?.readyState && videoRef.value.readyState >= 2) {
    videoReady.value = true
  }

  loadingMaskTimer = window.setTimeout(() => {
    stageReady.value = true
    videoReady.value = true
  }, 3500)

  if (typeof ResizeObserver !== 'undefined' && stageRef.value) {
    resizeObserver = new ResizeObserver(() => {
      refreshSize()
    })
    resizeObserver.observe(stageRef.value)
  }

  rafId = requestAnimationFrame(frame)
})

onBeforeUnmount(() => {
  if (rafId !== null) {
    cancelAnimationFrame(rafId)
    rafId = null
  }

  resizeObserver?.disconnect()
  resizeObserver = null

  if (loadingMaskTimer !== null) {
    window.clearTimeout(loadingMaskTimer)
    loadingMaskTimer = null
  }
})
</script>

<template>
  <div
    ref="stageRef"
    class="pretext-stage"
    aria-label="Pretext dynamic text stage"
    @pointermove="onPointerMove"
    @pointerleave="onPointerLeave"
  >
    <svg
      class="waves-layer"
      :viewBox="`0 0 ${Math.max(stageWidth, 1)} ${Math.max(stageHeight, 1)}`"
      preserveAspectRatio="none"
      aria-hidden="true"
    >
      <defs>
        <linearGradient :id="gradientId" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="#6EC9FF" />
          <stop offset="58%" stop-color="#5D8EFF" />
          <stop offset="100%" stop-color="#D9B46B" />
        </linearGradient>
      </defs>

      <path
        v-for="(path, index) in wavePaths"
        :key="`wave-${index}`"
        class="wave-path"
        :d="path"
        :stroke="`url(#${gradientId})`"
        :style="{ '--path-index': `${index}`, opacity: lineVisibility }"
      />
    </svg>

    <span
      class="headline-rail"
      :style="{
        left: `${Math.max(8, headlineMeta.left - 22)}px`,
        top: `${headlineMeta.top + 2}px`,
        height: `${headlineMeta.height}px`,
      }"
    ></span>

    <span
      v-for="(line, index) in headlineLines"
      :key="`headline-${index}`"
      class="headline-line"
      :style="{
        left: `${line.x}px`,
        top: `${line.y}px`,
        lineHeight: `${line.lineHeight}px`,
        font: headlineFont,
      }"
    >
      {{ line.text }}
    </span>

    <div
      class="headline-player"
      :style="{
        left: `${playerMeta.left}px`,
        top: `${playerMeta.top}px`,
        width: `${playerMeta.width}px`,
      }"
    >
      <video
        ref="videoRef"
        class="player-control"
        controls
        preload="auto"
        playsinline
        @loadeddata="onVideoLoaded"
        @canplay="onVideoLoaded"
        @error="onVideoError"
      >
        <source :src="introVideoSrc" type="video/mp4" />
        Your browser does not support the video element.
      </video>
    </div>

    <span
      v-for="(line, index) in bodyLines"
      :key="`body-${index}`"
      class="body-line"
      :style="{
        left: `${line.x}px`,
        top: `${line.y}px`,
        lineHeight: `${line.lineHeight}px`,
      }"
    >
      {{ line.text }}
    </span>

    <transition name="loading-fade">
      <div v-if="showLoadingMask" class="loading-mask" role="status" aria-live="polite">
        <div class="loading-dot"></div>
        <p>Content loading, please wait...</p>
      </div>
    </transition>
  </div>
</template>

<style scoped>
.pretext-stage {
  position: relative;
  height: clamp(520px, 78vh, 780px);
  border-radius: 18px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background:
    radial-gradient(circle at 15% 22%, rgba(32, 105, 96, 0.34), transparent 26%),
    radial-gradient(circle at 70% 38%, rgba(205, 150, 65, 0.24), transparent 30%),
    radial-gradient(circle at 88% 60%, rgba(82, 62, 145, 0.28), transparent 26%),
    linear-gradient(180deg, #070b17 0%, #04060f 55%, #050812 100%);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.08),
    0 16px 44px rgba(3, 7, 20, 0.5);
}

.pretext-stage::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size:
    100% 24px,
    24px 100%;
  opacity: 0.22;
  pointer-events: none;
}

.stage-hud {
  position: absolute;
  z-index: 5;
  top: 14px;
  right: 16px;
  border-radius: 999px;
  padding: 0.38rem 0.72rem;
  font-size: 0.72rem;
  color: rgba(225, 229, 242, 0.8);
  background: rgba(5, 9, 19, 0.62);
  backdrop-filter: blur(5px);
}

.waves-layer {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
  transform: scale(1.04);
  transform-origin: center;
}

.wave-path {
  fill: none;
  stroke-width: 3px;
  stroke-linecap: round;
  stroke-linejoin: round;
  filter: drop-shadow(0 0 8px rgba(110, 201, 255, 0.45))
    drop-shadow(0 0 24px rgba(93, 142, 255, 0.28)) drop-shadow(0 0 38px rgba(217, 180, 107, 0.2));
  mix-blend-mode: screen;
  opacity: calc(0.95 - var(--path-index) * 0.24);
}

.headline-line {
  position: absolute;
  z-index: 4;
  color: rgba(216, 178, 97, 0.98);
  letter-spacing: 0.01em;
  white-space: pre;
  text-shadow:
    0 0 8px rgba(216, 178, 97, 0.18),
    0 0 20px rgba(216, 178, 97, 0.08);
}

.headline-rail {
  position: absolute;
  z-index: 4;
  width: 2px;
  background: linear-gradient(180deg, rgba(216, 178, 97, 0.86), rgba(216, 178, 97, 0.62));
  box-shadow: 0 0 12px rgba(216, 178, 97, 0.28);
  border-radius: 999px;
}

.headline-player {
  position: absolute;
  z-index: 4;
  border-radius: 14px;
  overflow: hidden;
  border: 1px solid rgba(218, 184, 109, 0.36);
  background: rgba(8, 14, 29, 0.82);
  box-shadow:
    0 12px 24px rgba(3, 7, 20, 0.44),
    0 0 0 1px rgba(255, 255, 255, 0.04) inset;
}

.player-control {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.96;
  filter: drop-shadow(0 8px 16px rgba(4, 8, 20, 0.36));
}

.loading-mask {
  position: absolute;
  inset: 0;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  background: rgba(4, 8, 18, 0.62);
  backdrop-filter: blur(8px);
}

.loading-mask p {
  margin: 0;
  color: rgba(236, 226, 202, 0.94);
  font:
    500 14px/1.4 'Noto Serif SC',
    'Iowan Old Style',
    'Palatino Linotype',
    serif;
  letter-spacing: 0.03em;
}

.loading-dot {
  width: 28px;
  height: 28px;
  border-radius: 999px;
  border: 2px solid rgba(110, 201, 255, 0.28);
  border-top-color: rgba(217, 180, 107, 0.95);
  animation: loading-spin 0.85s linear infinite;
}

.loading-fade-enter-active,
.loading-fade-leave-active {
  transition: opacity 0.26s ease;
}

.loading-fade-enter-from,
.loading-fade-leave-to {
  opacity: 0;
}

@keyframes loading-spin {
  to {
    transform: rotate(360deg);
  }
}

.body-line {
  position: absolute;
  z-index: 4;
  color: rgba(243, 239, 226, 0.95);
  font:
    400 18px/34px 'Iowan Old Style',
    'Palatino Linotype',
    'Book Antiqua',
    Palatino,
    serif;
  white-space: pre;
}

@media (max-width: 900px) {
  .stage-hud {
    display: none;
  }

  .body-line {
    font-size: 16px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .wave-path {
    filter: none;
  }

  .loading-dot {
    animation: none;
  }
}
</style>
