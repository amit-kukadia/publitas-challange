<script setup>
import { ref, onMounted } from 'vue'
import { useEventListener, useRafFn } from '@vueuse/core'

const CANVAS_WIDTH = 640
const CANVAS_HEIGHT = 400

const imageSources = ['/images/0.jpg', '/images/2.jpg', '/images/3.jpg']

const canvas = ref(null)
const offset = ref(0)
const isDragging = ref(false)
const dragStart = ref(0)
const isLoading = ref(true)
const hasError = ref(false)

const loadedImages = ref([])
let ctx = null

async function preloadImages() {
  try {
    loadedImages.value = await Promise.all(imageSources.map(src => {
      return new Promise((resolve, reject) => {
        const img = new Image()
        img.onload = () => resolve(img)
        img.onerror = () => reject(new Error(`Failed to load image: ${src}`))
        img.src = src
      })
    }))
    isLoading.value = false
  } catch (error) {
    console.error('Image loading failed:', error)
    hasError.value = true
    isLoading.value = false
  }
}

function setupCanvas() {
  canvas.value.width = CANVAS_WIDTH
  canvas.value.height = CANVAS_HEIGHT
  ctx = canvas.value.getContext('2d')
}

function drawImageAt(img, position) {
  const scale = Math.min(CANVAS_WIDTH / img.width, CANVAS_HEIGHT / img.height)
  const w = img.width * scale
  const h = img.height * scale
  const x = (CANVAS_WIDTH - w) / 2 + position
  const y = (CANVAS_HEIGHT - h) / 2
  ctx.drawImage(img, x, y, w, h)
}

function renderImage() {
  if (!ctx || !loadedImages.value.length) return

  ctx.clearRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  const startIdx = Math.floor(-offset.value / CANVAS_WIDTH)
  for (let i = startIdx - 1; i <= startIdx + 1; i++) {
    if (i >= 0 && i < imageSources.length) {
      drawImageAt(loadedImages.value[i], offset.value + i * CANVAS_WIDTH)
    }
  }
}

function startDrag(x) {
  isDragging.value = true
  dragStart.value = x
}

function updateDrag(x) {
  if (!isDragging.value) return
  const delta = x - dragStart.value
  const newOffset = offset.value + delta
  const maxOffset = -(imageSources.length - 1) * CANVAS_WIDTH

  offset.value = Math.max(maxOffset, Math.min(0, newOffset))
  dragStart.value = x
}

function endDrag() {
  isDragging.value = false
}

useEventListener(canvas, 'mousedown', (e) => startDrag(e.clientX))
useEventListener('mousemove', (e) => updateDrag(e.clientX))
useEventListener('mouseup', endDrag)
useEventListener(canvas, 'touchstart', (e) => startDrag(e.touches[0].clientX), { passive: true })
useEventListener(canvas, 'touchmove', (e) => updateDrag(e.touches[0].clientX), { passive: true })
useEventListener(canvas, 'touchend', endDrag)
useRafFn(renderImage)

onMounted(async () => {
  await preloadImages()
  if (!hasError.value) {
    setupCanvas()
    renderImage()
  }
})
</script>

<template>
  <div class="slider-wrapper">
    <div v-if="isLoading" class="loading">Loading images...</div>
    <div v-else-if="hasError" class="error">Failed to load images. Please refresh the page.</div>
    <canvas v-else ref="canvas" :class="{ 'is-dragging': isDragging }" />
    <p v-if="!isLoading && !hasError" class="hint">Drag to change image</p>
  </div>
</template>

<style scoped>
.slider-wrapper {
  max-width: 800px;
  margin: 0 auto;
}

canvas {
  display: block;
  background: white;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  cursor: grab;
  user-select: none;
  -webkit-user-select: none;
  touch-action: none;
  margin: 0 auto;
}

canvas.is-dragging {
  cursor: grabbing;
}

.hint {
  text-align: center;
  color: #666;
  margin-top: 16px;
  font-size: 14px;
}

.loading,
.error {
  width: 640px;
  height: 400px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin: 0 auto;
}

.error {
  color: #d32f2f;
}
</style>
