<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import confetti from 'canvas-confetti'

const isReady = ref(false)
const carBump = ref(false)
const colors = ['#245344', '#7ea58f', '#dbe8d8', '#f2d7bd', '#fffaf0', '#c9d9cc']
const leafColors = ['#315e4c', '#667d3e', '#86a888', '#a9c5a5', '#496b48']
const scheduled = new Set()
let leafCanvas
let leafContext
let leafFrame = 0
let removeLeafListeners = () => {}

function schedule(callback, delay) {
  const timer = window.setTimeout(() => {
    scheduled.delete(timer)
    callback()
  }, delay)
  scheduled.add(timer)
}

function celebrate(origin = 0.5) {
  confetti({
    particleCount: 70,
    spread: 62,
    startVelocity: 34,
    gravity: 0.9,
    scalar: 0.9,
    origin: { x: origin, y: 0.58 },
    colors,
    disableForReducedMotion: true,
  })
}

function handleReady() {
  isReady.value = true
  celebrate(0.5)
  schedule(() => celebrate(0.32), 120)
  schedule(() => celebrate(0.68), 240)
}

function handleCarClick() {
  carBump.value = false
  schedule(() => { carBump.value = true }, 20)
  schedule(() => { carBump.value = false }, 520)
}

onMounted(() => {
  schedule(() => {
    celebrate(0.34)
    schedule(() => celebrate(0.66), 180)
  }, 450)

  leafCanvas = document.querySelector('.leaf-layer')
  leafContext = leafCanvas.getContext('2d', { alpha: true })
  const context = leafContext
  const scene = leafCanvas.parentElement
  const svgLeaf = new Path2D('M 0 -13 C 8 -12 11 -5 0 13 C -11 -5 -8 -12 0 -13 Z')
  const leafStem = new Path2D('M 0 10 C 0 3 0 -4 0 -11')
  const particles = []
  const ambientCount = 13
  let width = 0
  let height = 0
  let lastTime = 0
  let lastTrail = 0
  let previousPoint = null

  function resize() {
    const bounds = scene.getBoundingClientRect()
    const ratio = Math.min(window.devicePixelRatio || 1, 2)
    width = bounds.width
    height = bounds.height
    leafCanvas.width = Math.round(width * ratio)
    leafCanvas.height = Math.round(height * ratio)
    leafCanvas.style.width = `${width}px`
    leafCanvas.style.height = `${height}px`
    context.setTransform(ratio, 0, 0, ratio, 0, 0)
  }

  function makeLeaf(x, y, options = {}) {
    const angle = options.angle ?? Math.random() * Math.PI * 2
    const speed = options.speed ?? 0.25 + Math.random() * 0.55
    return {
      x, y,
      vx: options.vx ?? Math.cos(angle) * speed + 0.2,
      vy: options.vy ?? 0.2 + Math.random() * 0.5,
      rotation: Math.random() * Math.PI * 2,
      spin: (Math.random() - 0.5) * 0.035,
      sway: Math.random() * Math.PI * 2,
      size: options.size ?? 7 + Math.random() * 9,
      color: leafColors[Math.floor(Math.random() * leafColors.length)],
      alpha: options.alpha ?? 0.48 + Math.random() * 0.35,
      age: 0,
      life: options.life ?? Infinity,
      ambient: options.ambient ?? false,
    }
  }

  function seedAmbient() {
    while (particles.filter((leaf) => leaf.ambient).length < ambientCount) {
      particles.push(makeLeaf(Math.random() * width, Math.random() * height, {
        ambient: true,
        size: 6 + Math.random() * 9,
        vy: 0.18 + Math.random() * 0.42,
        vx: (Math.random() - 0.5) * 0.35,
        alpha: 0.26 + Math.random() * 0.32,
      }))
    }
  }

  function addTrail(x, y, count = 1, burst = false) {
    for (let i = 0; i < count; i += 1) {
      const angle = burst ? (Math.PI * 2 * i) / count + Math.random() * 0.45 : -Math.PI / 2 + (Math.random() - 0.5) * 1.5
      const speed = burst ? 1.2 + Math.random() * 2.1 : 0.35 + Math.random() * 0.75
      particles.push(makeLeaf(x + (Math.random() - 0.5) * 12, y + (Math.random() - 0.5) * 12, {
        angle,
        speed,
        vy: burst ? Math.sin(angle) * speed : 0.15 + Math.random() * 0.4,
        vx: burst ? Math.cos(angle) * speed : (Math.random() - 0.5) * 1.2 + 0.25,
        size: 6 + Math.random() * (burst ? 8 : 6),
        alpha: 0.8,
        life: burst ? 1000 + Math.random() * 500 : 650 + Math.random() * 350,
      }))
    }
    if (particles.length > 100) {
      particles.splice(0, particles.length - 100)
    }
  }

  function pointFromEvent(event) {
    const bounds = scene.getBoundingClientRect()
    return { x: event.clientX - bounds.left, y: event.clientY - bounds.top }
  }

  function handlePointerMove(event) {
    const now = performance.now()
    const point = pointFromEvent(event)
    if (event.pointerType === 'touch') {
      addTrail(point.x, point.y, 2)
      previousPoint = point
      return
    }
    if (now - lastTrail > 38 && (!previousPoint || Math.hypot(point.x - previousPoint.x, point.y - previousPoint.y) > 5)) {
      addTrail(point.x, point.y)
      lastTrail = now
      previousPoint = point
    }
  }

  function handlePointerDown(event) {
    const point = pointFromEvent(event)
    const count = 5 + Math.floor(Math.random() * 4)
    addTrail(point.x, point.y, count, true)
    previousPoint = point
  }

  function animate(time) {
    const delta = Math.min((time - (lastTime || time)) / 16.67, 2.5)
    lastTime = time
    context.clearRect(0, 0, width, height)
    seedAmbient()

    for (let index = particles.length - 1; index >= 0; index -= 1) {
      const leaf = particles[index]
      leaf.age += delta * 16.67
      leaf.sway += 0.018 * delta
      leaf.x += (leaf.vx + Math.sin(leaf.sway) * (leaf.ambient ? 0.25 : 0.16)) * delta
      leaf.y += leaf.vy * delta
      leaf.rotation += leaf.spin * delta
      if (leaf.ambient && (leaf.y > height + 28 || leaf.x > width + 30 || leaf.x < -30)) {
        particles[index] = makeLeaf(Math.random() * width, -20 - Math.random() * 80, { ambient: true, size: 6 + Math.random() * 9, vy: 0.18 + Math.random() * 0.42, vx: (Math.random() - 0.5) * 0.35, alpha: 0.26 + Math.random() * 0.32 })
        continue
      }
      if (!leaf.ambient && leaf.age >= leaf.life) {
        particles.splice(index, 1)
        continue
      }

      const fade = leaf.ambient ? 1 : Math.max(0, 1 - leaf.age / leaf.life)
      context.save()
      context.translate(leaf.x, leaf.y)
      context.rotate(leaf.rotation)
      context.scale(leaf.size / 13, leaf.size / 13)
      context.globalAlpha = leaf.alpha * fade
      context.fillStyle = leaf.color
      context.fill(svgLeaf)
      context.strokeStyle = '#e1ead7a0'
      context.lineWidth = 0.8
      context.stroke(leafStem)
      context.restore()
    }
    leafFrame = window.requestAnimationFrame(animate)
  }

  resize()
  seedAmbient()
  leafFrame = window.requestAnimationFrame(animate)
  window.addEventListener('resize', resize, { passive: true })
  scene.addEventListener('pointermove', handlePointerMove, { passive: true })
  scene.addEventListener('pointerdown', handlePointerDown, { passive: true })
  removeLeafListeners = () => {
    window.removeEventListener('resize', resize)
    scene.removeEventListener('pointermove', handlePointerMove)
    scene.removeEventListener('pointerdown', handlePointerDown)
  }
})

onBeforeUnmount(() => {
  window.cancelAnimationFrame(leafFrame)
  removeLeafListeners()
  for (const timer of scheduled) window.clearTimeout(timer)
  scheduled.clear()
})
</script>

<template>
  <main class="scene relative isolate flex min-h-[100svh] items-center justify-center overflow-hidden px-5 py-12 text-pine-950">
    <canvas class="leaf-layer" aria-hidden="true"></canvas>
    <div class="sun-glow" aria-hidden="true"></div>
    <svg class="landscape" viewBox="0 0 1440 900" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
      <defs>
        <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
          <stop stop-color="#dce9e3" />
          <stop offset=".55" stop-color="#f5f0e5" />
          <stop offset="1" stop-color="#e8e6d9" />
        </linearGradient>
        <linearGradient id="ridge-back" x1="0" y1="0" x2="0" y2="1">
          <stop stop-color="#9db8a9" />
          <stop offset="1" stop-color="#b9c9ba" />
        </linearGradient>
        <linearGradient id="ridge-mid" x1="0" y1="0" x2="0" y2="1">
          <stop stop-color="#668d79" />
          <stop offset="1" stop-color="#789987" />
        </linearGradient>
        <linearGradient id="ridge-front" x1="0" y1="0" x2="0" y2="1">
          <stop stop-color="#315e4c" />
          <stop offset="1" stop-color="#214536" />
        </linearGradient>
        <pattern id="pines" width="88" height="112" patternUnits="userSpaceOnUse">
          <path d="M22 112 39 58 31 58 45 25 39 25 49 0 59 25 53 25 67 58 59 58 77 112Z" fill="#193b2d" opacity=".72" />
          <path d="M-20 112 -3 64 -10 64 2 38 -3 38 6 14 15 38 10 38 22 64 15 64 32 112Z" fill="#244b39" opacity=".55" />
        </pattern>
        <filter id="mist-blur"><feGaussianBlur stdDeviation="18" /></filter>
      </defs>
      <path fill="url(#sky)" d="M0 0h1440v900H0z" />
      <circle cx="1080" cy="235" r="118" fill="#f8e6c9" opacity=".62" />
      <path d="m0 535 130-102 80 45 133-136 149 135 115-105 130 107 134-162 130 145 141-95 118 111 150-81v403H0Z" fill="url(#ridge-back)" opacity=".7" />
      <path d="M0 590c170-102 244-57 372-131 133-77 214-60 331 10 118 71 216-65 354-47 130 17 226 93 383 31v447H0Z" fill="url(#ridge-mid)" opacity=".86" />
      <g class="mist" filter="url(#mist-blur)" fill="#fffdf5" opacity=".58">
        <ellipse cx="278" cy="570" rx="340" ry="24" />
        <ellipse cx="980" cy="515" rx="400" ry="28" />
        <ellipse cx="1360" cy="610" rx="300" ry="22" />
      </g>
      <path d="M0 690c190-106 332-83 478-33 155 53 268-66 425-45 168 23 273 115 537 29v259H0Z" fill="url(#ridge-front)" />
      <path d="M0 714c130-75 271-72 408-28 162 52 277-49 404-29 176 27 304 108 628 8v235H0Z" fill="url(#pines)" opacity=".74" />
    </svg>
    <div class="haze" aria-hidden="true"></div>

    <div class="car-track">
      <svg class="car-wake car-wake-one" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1C20 4 22 11 12 23 2 11 4 4 12 1Z" /></svg>
      <svg class="car-wake car-wake-two" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1C20 4 22 11 12 23 2 11 4 4 12 1Z" /></svg>
      <svg class="car-wake car-wake-three" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1C20 4 22 11 12 23 2 11 4 4 12 1Z" /></svg>
      <button class="car-ride" :class="{ 'car-bump': carBump }" type="button" aria-label="Bốn người bạn đang trên đường đến Đà Lạt" @click="handleCarClick">
        <img src="/vf3-friends.png" alt="Xe VinFast VF3 màu vàng chở bốn người bạn" draggable="false" />
      </button>
    </div>

    <section class="welcome relative z-10 flex w-full max-w-[590px] flex-col items-center text-center">
      <div class="check-wrap mb-7" aria-label="Tham gia thành công">
        <span class="check-halo"></span>
        <span class="check-circle">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="m6.5 12.5 3.7 3.7 7.5-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" /></svg>
        </span>
      </div>

      <p class="eyebrow mb-3">MỘT CHUYẾN ĐI ĐANG CHỜ</p>
      <h1 class="mb-4 text-[1.75rem] font-semibold tracking-[-0.04em] sm:text-[2rem]">Chúc mừng bạn! <span class="inline-block">🎉</span></h1>
      <p class="intro mb-1 text-sm leading-7 sm:text-base">Bạn đã chính thức tham gia chuyến đi đến</p>
      <div class="destination-wrap">
        <span class="destination">Đà Lạt</span>
        <svg class="destination-line" viewBox="0 0 220 14" fill="none" aria-hidden="true"><path d="M3 9C54 3 135 3 217 8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" /></svg>
      </div>
      <p class="description mt-5 max-w-[420px] text-sm leading-7 sm:text-base">Thành phố ngàn hoa đang chờ bạn. Hãy cùng nhau tạo nên những kỷ niệm tuyệt vời!</p>

      <button class="ready-button mt-8 inline-flex min-h-14 items-center justify-center gap-3 rounded-full px-7 text-sm font-semibold text-cream transition duration-300 hover:-translate-y-1 hover:shadow-xl focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-pine-700 sm:px-8 sm:text-base" @click="handleReady">
        <span>{{ isReady ? 'Hẹn gặp bạn tại Đà Lạt! 💚' : 'Sẵn sàng lên đường' }}</span>
        <svg v-if="!isReady" viewBox="0 0 20 20" fill="none" aria-hidden="true"><path d="M4 10h11m-4-4 4 4-4 4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" /></svg>
      </button>
      <p class="location mt-8 text-[10px] font-medium uppercase tracking-[.24em]">Đà Lạt · Lâm Đồng · Việt Nam</p>
    </section>
    <div class="grain" aria-hidden="true"></div>
  </main>
</template>
