<script setup lang="ts">
import {
  layoutNextLine,
  prepareWithSegments,
  type LayoutLine,
  type LayoutCursor,
  type PreparedTextWithSegments,
} from '@chenglou/pretext'
import { nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = withDefaults(
  defineProps<{
    text: string
    font?: string
    lineHeight?: number
    whiteSpace?: 'normal' | 'pre-wrap'
  }>(),
  {
    font: "16px 'Noto Sans SC'",
    lineHeight: 26,
    whiteSpace: 'normal',
  },
)

const hostRef = ref<HTMLElement | null>(null)
const lines = ref<LayoutLine[]>([])

let prepared: PreparedTextWithSegments | null = null
let observer: ResizeObserver | null = null
let rafId: number | null = null
let lastWidth = -1

const prepareText = () => {
  prepared = prepareWithSegments(props.text, props.font, { whiteSpace: props.whiteSpace })
}

const relayout = () => {
  if (!hostRef.value) {
    return
  }

  if (!prepared) {
    prepareText()
  }

  if (!prepared) {
    return
  }

  const widthSource = hostRef.value.parentElement ?? hostRef.value
  const width = Math.max(1, Math.floor(widthSource.getBoundingClientRect().width))
  if (width <= 0) {
    return
  }

  if (width === lastWidth && lines.value.length > 0) {
    return
  }

  lastWidth = width

  const nextLines: LayoutLine[] = []
  let cursor: LayoutCursor = { segmentIndex: 0, graphemeIndex: 0 }

  while (true) {
    const line = layoutNextLine(prepared, cursor, width)
    if (line === null) {
      break
    }

    nextLines.push(line)
    cursor = line.end
  }

  lines.value = nextLines
}

const scheduleRelayout = () => {
  if (rafId !== null) {
    return
  }

  rafId = requestAnimationFrame(() => {
    rafId = null
    relayout()
  })
}

watch(
  () => [props.text, props.font, props.whiteSpace] as const,
  async () => {
    prepareText()
    lastWidth = -1

    await nextTick()
    scheduleRelayout()
  },
  { immediate: true },
)

watch(
  () => props.lineHeight,
  () => {
    scheduleRelayout()
  },
)

onMounted(() => {
  if (typeof ResizeObserver !== 'undefined') {
    observer = new ResizeObserver(() => {
      scheduleRelayout()
    })

    if (hostRef.value) {
      observer.observe(hostRef.value)
    }
  }

  scheduleRelayout()

  if ('fonts' in document) {
    void document.fonts.ready.then(() => {
      prepareText()
      lastWidth = -1
      scheduleRelayout()
    })
  }
})

onBeforeUnmount(() => {
  if (rafId !== null) {
    cancelAnimationFrame(rafId)
    rafId = null
  }

  observer?.disconnect()
  observer = null
})
</script>

<template>
  <p
    ref="hostRef"
    class="pretext-paragraph"
    :style="{ '--pretext-line-height': `${lineHeight}px` }"
  >
    <template v-if="lines.length > 0">
      <span
        v-for="(line, index) in lines"
        :key="`${index}-${line.start.segmentIndex}-${line.start.graphemeIndex}`"
        class="pretext-line"
      >
        {{ line.text || '\u00A0' }}
      </span>
    </template>
    <span v-else class="pretext-line">{{ text }}</span>
  </p>
</template>

<style scoped>
.pretext-paragraph {
  display: block;
  margin: 0;
  width: 100%;
  min-width: 0;
  max-width: 100%;
  overflow-x: hidden;
}

.pretext-line {
  display: block;
  width: 100%;
  max-width: 100%;
  line-height: var(--pretext-line-height);
  min-height: var(--pretext-line-height);
  white-space: pre;
  overflow: hidden;
}
</style>
