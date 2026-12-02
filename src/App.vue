<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import confetti from 'canvas-confetti'

const isReady = ref(false)
const nameEntry = ref(true)
const nameInput = ref('')
const nameError = ref(false)
const dateError = ref(false)
const invitation = ref(true)
const success = ref(false)
const trolling = ref(0)
const celebrating = ref(false)
const trollMessage = ref('')
const runawayMode = ref(false)
const runawayPosition = ref({ left: '50vw', top: '70vh' })
const refusalEffect = ref('hop')
const refusalAnimating = ref(false)
const refusalVisit = ref(0)
const carBump = ref(false)
const heartBurstId = ref(0)
const carBubble = ref('')
const signGreeting = ref(false)
const squirrelVisible = ref(false)
const squirrelJump = ref(false)
const squirrelMessage = ref('')
const squirrelPosition = ref({ left: '5%', bottom: '4%' })
const squirrelVisit = ref(0)
const squirrelSad = ref(false)
const squirrelPushing = ref(false)
const ctaSpring = ref(false)
const carExcited = ref(false)
const carBubbleLocked = ref(false)
const colors = ['#245344', '#7ea58f', '#dbe8d8', '#f2d7bd', '#fffaf0', '#c9d9cc']
const leafColors = ['#315e4c', '#667d3e', '#86a888', '#a9c5a5', '#496b48']
const travelName = ref('')
const departureValue = new URLSearchParams(window.location.search).get('date') || new URLSearchParams(window.location.search).get('departure') || ''
const departureOptions = [
  { value: '2026-12-05', label: '5/12/2026' },
  { value: '2027-02-21', label: '21/02/2027' },
]
const selectedDate = ref(departureOptions.some((option) => option.value === departureValue) ? departureValue : '')
const departureAt = ref(parseDepartureDate(selectedDate.value))
const countdown = ref(null)
const carBubbles = ['Đà Lạt ơi!', 'Đi thôi!', 'Lên đường nào!']
const squirrelMessages = ['Chào bạn!', 'Đà Lạt đang chờ bạn!', 'Đi chơi thôi!', 'Hẹn gặp bạn tại Đà Lạt! 💚']
const trollMessages = ['Chậm quá rồi! 😂', 'Bắt được mình đi!', 'Nút này biết chạy nha!', 'Sóc không cho bấm đâu!', 'VF3 đang chờ bạn kìa!', 'Nút này có 100% khả năng né tránh!', 'Bạn chưa mỏi tay à?', 'Đà Lạt đang gọi tên bạn!']
const refusalEffects = ['hop', 'spin', 'shrink', 'run', 'pine', 'squirrel', 'car']
const squirrelSpots = [
  { left: '4%', bottom: '4%' },
  { left: '82%', bottom: '6%' },
  { left: '11%', bottom: '8%' },
  { left: '76%', bottom: '3%' },
]
const squirrelHearts = [
  { x: '-20px', y: '-25px', delay: '0ms', color: '#d8878c' },
  { x: '0px', y: '-39px', delay: '90ms', color: '#edaaa5' },
  { x: '22px', y: '-23px', delay: '150ms', color: '#c87680' },
  { x: '10px', y: '-49px', delay: '220ms', color: '#e49aa0' },
]
const heartParticles = [
  { x: '-35px', y: '-49px', delay: '0ms', color: '#cf7e79' },
  { x: '-14px', y: '-67px', delay: '70ms', color: '#e4a1a0' },
  { x: '12px', y: '-62px', delay: '130ms', color: '#a8676c' },
  { x: '36px', y: '-45px', delay: '40ms', color: '#d58d8b' },
  { x: '1px', y: '-82px', delay: '190ms', color: '#bd6972' },
]
const scheduled = new Set()
let leafCanvas
let leafContext
let leafFrame = 0
let removeLeafListeners = () => {}
let countdownInterval = 0
let emitLeafBurst = () => {}
let lastTrollAt = 0
let lastPointerPosition = { x: 0, y: 0 }

function parseDepartureDate(value) {
  if (!value) return null
  const parsed = /^\d{4}-\d{2}-\d{2}$/.test(value) ? new Date(`${value}T00:00:00`) : new Date(value)
  return Number.isNaN(parsed.getTime()) ? null : parsed
}

function updateCountdown() {
  if (!departureAt.value) return
  const remaining = departureAt.value.getTime() - Date.now()
  if (remaining <= 0) {
    countdown.value = null
    return
  }
  const minutes = Math.floor(remaining / 60000)
  const days = Math.floor(minutes / 1440)
  const hours = Math.floor((minutes % 1440) / 60)
  const restMinutes = minutes % 60
  countdown.value = `${days} ngày · ${String(hours).padStart(2, '0')} giờ · ${String(restMinutes).padStart(2, '0')} phút`
}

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

function continueToInvitation() {
  const name = nameInput.value.trim()
  nameError.value = !name
  dateError.value = !selectedDate.value
  if (!name || !selectedDate.value) return
  travelName.value = name.slice(0, 32)
  nameInput.value = travelName.value
  departureAt.value = parseDepartureDate(selectedDate.value)
  updateCountdown()
  window.clearInterval(countdownInterval)
  countdownInterval = window.setInterval(updateCountdown, 30000)
  nameError.value = false
  dateError.value = false
  nameEntry.value = false
}

function handleJoin() {
  if (!invitation.value) return
  invitation.value = false
  success.value = true
  celebrating.value = true
  isReady.value = false
  celebrate(0.5)
  schedule(() => celebrate(0.32), 120)
  schedule(() => celebrate(0.68), 240)
  const bounds = document.querySelector('.scene').getBoundingClientRect()
  emitLeafBurst(bounds.width / 2, bounds.height * 0.62, 14)
  schedule(() => { celebrating.value = false }, 3000)

  carExcited.value = true
  carBubbleLocked.value = true
  carBubble.value = 'Đà Lạt thẳng tiến!'
  schedule(() => { carExcited.value = false }, 5600)
  schedule(() => {
    carBubbleLocked.value = false
    carBubble.value = ''
  }, 3600)

  squirrelSad.value = false
  squirrelPushing.value = false
  squirrelPosition.value = squirrelSpots[Math.floor(Math.random() * squirrelSpots.length)]
  squirrelVisible.value = true
  squirrelJump.value = false
  squirrelVisit.value += 1
  schedule(() => { squirrelJump.value = true }, 560)
  schedule(() => { squirrelJump.value = false }, 1320)
  schedule(() => { squirrelVisible.value = false }, 4400)
  scheduleSquirrel()
}

function handleReady() {
  if (isReady.value || !success.value) return
  isReady.value = true
  ctaSpring.value = true
  schedule(() => { ctaSpring.value = false }, 240)
}

function findRunawayPosition(pointer, button, leaveSquirrelRoom = false) {
  const viewportWidth = window.innerWidth
  const viewportHeight = window.innerHeight
  const width = Math.min(button?.getBoundingClientRect().width || 150, viewportWidth - 24)
  const height = Math.min(button?.getBoundingClientRect().height || 52, viewportHeight - 24)
  const margin = 12
  const maxX = Math.max(margin, viewportWidth - width - margin)
  const maxY = Math.max(margin, viewportHeight - height - margin)
  const blockers = [...document.querySelectorAll('.invitation-screen .eyebrow, .invite-title, .invitation-copy, .join-button, .troll-message')]
    .map((element) => element.getBoundingClientRect())
  const contentPadding = leaveSquirrelRoom ? 68 : 14
  let fallback = { x: margin, y: margin, score: -Infinity }

  for (let attempt = 0; attempt < 180; attempt += 1) {
    const x = margin + Math.random() * Math.max(0, maxX - margin)
    const y = margin + Math.random() * Math.max(0, maxY - margin)
    const box = { left: x, right: x + width, top: y, bottom: y + height }
    const overlapsContent = blockers.some((blocker) =>
      box.left < blocker.right + contentPadding && box.right > blocker.left - contentPadding &&
      box.top < blocker.bottom + contentPadding && box.bottom > blocker.top - contentPadding,
    )
    const pointerDistance = Math.hypot(x + width / 2 - pointer.x, y + height / 2 - pointer.y)
    const score = pointerDistance + Math.min(...blockers.map((blocker) => {
      const dx = Math.max(blocker.left - box.right, box.left - blocker.right, 0)
      const dy = Math.max(blocker.top - box.bottom, box.top - blocker.bottom, 0)
      return Math.hypot(dx, dy)
    }), 0)
    if (!overlapsContent && pointerDistance > 96) {
      return { left: `${x}px`, top: `${y}px` }
    }
    if (!overlapsContent && score > fallback.score) fallback = { x, y, score }
  }
  return { left: `${fallback.x}px`, top: `${fallback.y}px` }
}

function triggerSquirrelTroll(button, destination) {
  const bounds = button.getBoundingClientRect()
  const destinationX = Number.parseFloat(destination.left)
  const destinationY = Number.parseFloat(destination.top)
  const x = Math.max(8, Math.min(window.innerWidth - 90, (Number.isFinite(destinationX) ? destinationX : bounds.left) - 55))
  const top = Math.max(8, Math.min(window.innerHeight - 100, (Number.isFinite(destinationY) ? destinationY : bounds.top) - 20))
  const bottom = Math.max(8, window.innerHeight - top - 90)
  squirrelSad.value = true
  squirrelPushing.value = true
  squirrelPosition.value = { left: `${x}px`, bottom: `${bottom}px` }
  squirrelVisible.value = true
  squirrelJump.value = false
  squirrelVisit.value += 1
  schedule(() => { squirrelPushing.value = false }, 900)
  schedule(() => { squirrelSad.value = false; squirrelVisible.value = false }, 1800)
}

function triggerCarTroll() {
  carExcited.value = true
  carBubbleLocked.value = true
  carBubble.value = 'VF3 đang chở nút đi!'
  schedule(() => {
    carExcited.value = false
    carBubbleLocked.value = false
    carBubble.value = ''
  }, 1350)
}

function evadeRefusal(event) {
  if (!invitation.value) return
  const now = Date.now()
  if (now - lastTrollAt < 300) return
  lastTrollAt = now
  const isKeyboardActivation = event?.type === 'click' && event.detail === 0
  const pointer = event && !isKeyboardActivation && Number.isFinite(event.clientX)
    ? { x: event.clientX, y: event.clientY }
    : lastPointerPosition
  lastPointerPosition = pointer
  const eventTarget = event?.currentTarget
  const button = eventTarget?.matches?.('.refuse-button')
    ? eventTarget
    : document.querySelector('.runaway-refusal, .invitation-actions .refuse-button')
  if (!button) return

  trolling.value += 1
  const messages = trollMessages.filter((message) => message !== trollMessage.value)
  trollMessage.value = messages[Math.floor(Math.random() * messages.length)]
  refusalEffect.value = refusalEffects[Math.floor(Math.random() * refusalEffects.length)]
  const nextPosition = findRunawayPosition(pointer, button, refusalEffect.value === 'squirrel')
  if (refusalEffect.value === 'squirrel') triggerSquirrelTroll(button, nextPosition)
  if (refusalEffect.value === 'car') triggerCarTroll()

  if (!runawayMode.value) {
    runawayMode.value = true
    runawayPosition.value = nextPosition
    refusalVisit.value += 1
    return
  }

  refusalAnimating.value = true
  schedule(() => {
    runawayPosition.value = nextPosition
    refusalVisit.value += 1
    refusalAnimating.value = false
  }, 190)
}

function handleRefusePointerEnter(event) {
  if (event.pointerType === 'mouse') {
    lastPointerPosition = { x: event.clientX, y: event.clientY }
    evadeRefusal(event)
  }
}

function handleRefusePointerMove(event) {
  if (event.pointerType !== 'mouse') return
  lastPointerPosition = { x: event.clientX, y: event.clientY }
  const bounds = event.currentTarget.getBoundingClientRect()
  const distance = Math.hypot(event.clientX - (bounds.left + bounds.width / 2), event.clientY - (bounds.top + bounds.height / 2))
  if (distance <= 82) evadeRefusal(event)
}

function handleRefusePointerDown(event) {
  if (event.pointerType === 'touch' || event.pointerType === 'pen') {
    event.preventDefault()
    lastPointerPosition = { x: event.clientX, y: event.clientY }
    evadeRefusal(event)
  }
}

function handleRefuseClick(event) {
  if (event.detail === 0) evadeRefusal(event)
}

function repositionRunawayButton() {
  if (!runawayMode.value) return
  const button = document.querySelector('.runaway-refusal')
  if (button) runawayPosition.value = findRunawayPosition(lastPointerPosition, button)
}

function handleCtaPointerMove(event) {
  if (event.pointerType !== 'mouse' || isReady.value || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const bounds = event.currentTarget.getBoundingClientRect()
  const x = Math.max(-5, Math.min(5, (event.clientX - bounds.left - bounds.width / 2) * 0.13))
  const y = Math.max(-4, Math.min(4, (event.clientY - bounds.top - bounds.height / 2) * 0.13))
  event.currentTarget.style.setProperty('--cta-magnet-x', `${x}px`)
  event.currentTarget.style.setProperty('--cta-magnet-y', `${y}px`)
}

function resetCtaMagnet(event) {
  event.currentTarget.style.setProperty('--cta-magnet-x', '0px')
  event.currentTarget.style.setProperty('--cta-magnet-y', '0px')
}

function handleCarClick() {
  carBump.value = false
  heartBurstId.value += 1
  carBubble.value = 'Đi thôi!'
  schedule(() => { carBump.value = true }, 20)
  schedule(() => { carBump.value = false }, 520)
  schedule(() => { if (!carBubbleLocked.value) carBubble.value = '' }, 2200)
}

function handleSignClick() {
  signGreeting.value = true
  confetti({ particleCount: 24, spread: 50, startVelocity: 24, gravity: 0.85, scalar: 0.7, origin: { x: 0.16, y: 0.78 }, colors: leafColors, disableForReducedMotion: true })
  schedule(() => { signGreeting.value = false }, 2200)
}

function cycleCarBubbles() {
  schedule(() => {
    if (!carBubbleLocked.value) carBubble.value = carBubbles[Math.floor(Math.random() * carBubbles.length)]
    schedule(() => {
      if (!carBubbleLocked.value) carBubble.value = ''
      cycleCarBubbles()
    }, 1900)
  }, 2600 + Math.random() * 4700)
}

function scheduleSquirrel() {
  schedule(() => {
    squirrelPosition.value = squirrelSpots[Math.floor(Math.random() * squirrelSpots.length)]
    squirrelVisible.value = true
    squirrelJump.value = false
    squirrelSad.value = false
    squirrelPushing.value = false
    squirrelMessage.value = ''
    squirrelVisit.value += 1
    schedule(() => {
      squirrelVisible.value = false
      squirrelMessage.value = ''
      scheduleSquirrel()
    }, 4700)
  }, 15000 + Math.random() * 15000)
}

function handleSquirrelClick() {
  squirrelJump.value = false
  squirrelMessage.value = squirrelMessages[Math.floor(Math.random() * squirrelMessages.length)]
  schedule(() => { squirrelJump.value = true }, 20)
  schedule(() => { squirrelJump.value = false }, 760)
  schedule(() => { squirrelMessage.value = '' }, 2600)
}

onMounted(() => {
  lastPointerPosition = { x: window.innerWidth / 2, y: window.innerHeight / 2 }
  updateCountdown()
  if (departureAt.value) countdownInterval = window.setInterval(updateCountdown, 30000)
  cycleCarBubbles()
  window.addEventListener('resize', repositionRunawayButton, { passive: true })
  window.addEventListener('orientationchange', repositionRunawayButton, { passive: true })

  leafCanvas = document.querySelector('.leaf-layer')
  leafContext = leafCanvas.getContext('2d', { alpha: true })
  const context = leafContext
  const scene = leafCanvas.parentElement
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const svgLeaf = new Path2D('M 0 -13 C 8 -12 11 -5 0 13 C -11 -5 -8 -12 0 -13 Z')
  const leafStem = new Path2D('M 0 10 C 0 3 0 -4 0 -11')
  const particles = []
  const ambientCount = reduceMotion ? 0 : 13
  let width = 0
  let height = 0
  let lastTime = 0
  let lastTrail = 0
  let lastParallax = 0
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

  emitLeafBurst = (x, y, count = 12) => addTrail(x, y, count, true)

  function pointFromEvent(event) {
    const bounds = scene.getBoundingClientRect()
    return { x: event.clientX - bounds.left, y: event.clientY - bounds.top }
  }

  function handlePointerMove(event) {
    const now = performance.now()
    const point = pointFromEvent(event)
    if (event.pointerType === 'mouse') {
      lastPointerPosition = { x: event.clientX, y: event.clientY }
      if (invitation.value) {
        const refusal = document.querySelector('.runaway-refusal, .invitation-actions .refuse-button')
        if (refusal) {
          const bounds = refusal.getBoundingClientRect()
          const dx = Math.max(bounds.left - event.clientX, 0, event.clientX - bounds.right)
          const dy = Math.max(bounds.top - event.clientY, 0, event.clientY - bounds.bottom)
          if (Math.hypot(dx, dy) <= 84) evadeRefusal(event)
        }
      }
    }
    if (now - lastParallax > 28) {
      const bounds = scene.getBoundingClientRect()
      const shiftX = ((event.clientX - bounds.left) / bounds.width - 0.5) * 12
      const shiftY = ((event.clientY - bounds.top) / bounds.height - 0.5) * 8
      scene.style.setProperty('--parallax-far-x', `${shiftX * -0.28}px`)
      scene.style.setProperty('--parallax-mid-x', `${shiftX * -0.55}px`)
      scene.style.setProperty('--parallax-front-x', `${shiftX * -0.8}px`)
      scene.style.setProperty('--parallax-y', `${shiftY * -0.32}px`)
      scene.style.setProperty('--parallax-mid-y', `${shiftY * -0.22}px`)
      scene.style.setProperty('--parallax-front-y', `${shiftY * -0.13}px`)
      lastParallax = now
    }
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

  function resetParallax() {
    scene.style.setProperty('--parallax-far-x', '0px')
    scene.style.setProperty('--parallax-mid-x', '0px')
    scene.style.setProperty('--parallax-front-x', '0px')
    scene.style.setProperty('--parallax-y', '0px')
    scene.style.setProperty('--parallax-mid-y', '0px')
    scene.style.setProperty('--parallax-front-y', '0px')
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
  if (!reduceMotion) leafFrame = window.requestAnimationFrame(animate)
  window.addEventListener('resize', resize, { passive: true })
  if (!reduceMotion) {
    scene.addEventListener('pointermove', handlePointerMove, { passive: true })
    scene.addEventListener('pointerdown', handlePointerDown, { passive: true })
    scene.addEventListener('pointerleave', resetParallax, { passive: true })
  }
  removeLeafListeners = () => {
    window.removeEventListener('resize', resize)
    scene.removeEventListener('pointermove', handlePointerMove)
    scene.removeEventListener('pointerdown', handlePointerDown)
    scene.removeEventListener('pointerleave', resetParallax)
  }
})

onBeforeUnmount(() => {
  window.cancelAnimationFrame(leafFrame)
  removeLeafListeners()
  window.clearInterval(countdownInterval)
  window.removeEventListener('resize', repositionRunawayButton)
  window.removeEventListener('orientationchange', repositionRunawayButton)
  emitLeafBurst = () => {}
  for (const timer of scheduled) window.clearTimeout(timer)
  scheduled.clear()
})
</script>

<template>
  <main class="scene relative isolate flex min-h-[100svh] items-center justify-center overflow-hidden px-5 py-12 text-pine-950" :class="{ 'is-celebrating': celebrating }">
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
      <g class="cloud-parallax">
        <g class="sky-cloud cloud-back" fill="#fffdf6" opacity=".56">
          <ellipse cx="275" cy="205" rx="83" ry="20" /><ellipse cx="230" cy="207" rx="35" ry="22" /><ellipse cx="303" cy="195" rx="42" ry="27" />
        </g>
        <g class="sky-cloud cloud-front" fill="#fffdf6" opacity=".44">
          <ellipse cx="890" cy="298" rx="105" ry="17" /><ellipse cx="840" cy="296" rx="42" ry="20" /><ellipse cx="925" cy="286" rx="48" ry="25" />
        </g>
        <g class="sky-cloud cloud-high" fill="#fffdf8" opacity=".34">
          <ellipse cx="1240" cy="125" rx="72" ry="15" /><ellipse cx="1205" cy="126" rx="30" ry="17" /><ellipse cx="1266" cy="117" rx="36" ry="21" />
        </g>
      </g>
      <circle cx="1080" cy="235" r="118" fill="#f8e6c9" opacity=".62" />
      <path class="mountain-far" d="m0 535 130-102 80 45 133-136 149 135 115-105 130 107 134-162 130 145 141-95 118 111 150-81v403H0Z" fill="url(#ridge-back)" opacity=".7" />
      <path class="mountain-mid" d="M0 590c170-102 244-57 372-131 133-77 214-60 331 10 118 71 216-65 354-47 130 17 226 93 383 31v447H0Z" fill="url(#ridge-mid)" opacity=".86" />
      <g class="mist" filter="url(#mist-blur)" fill="#fffdf5" opacity=".58">
        <ellipse cx="278" cy="570" rx="340" ry="24" />
        <ellipse cx="980" cy="515" rx="400" ry="28" />
        <ellipse cx="1360" cy="610" rx="300" ry="22" />
      </g>
      <g class="mist-parallax" filter="url(#mist-blur)" fill="#f8fbf3">
        <g class="mist-stream mist-stream-one" opacity=".32">
          <ellipse cx="405" cy="637" rx="420" ry="15" />
          <ellipse cx="1110" cy="620" rx="380" ry="13" />
        </g>
        <g class="mist-stream mist-stream-two" opacity=".25">
          <ellipse cx="180" cy="475" rx="310" ry="11" />
          <ellipse cx="880" cy="488" rx="360" ry="14" />
        </g>
      </g>
      <path class="mountain-front" d="M0 690c190-106 332-83 478-33 155 53 268-66 425-45 168 23 273 115 537 29v259H0Z" fill="url(#ridge-front)" />
      <path class="mountain-front" d="M0 714c130-75 271-72 408-28 162 52 277-49 404-29 176 27 304 108 628 8v235H0Z" fill="url(#pines)" opacity=".74" />
    </svg>
    <div class="haze" aria-hidden="true"></div>

    <button class="signpost" type="button" aria-label="Khám phá lời nhắn bí mật ở biển chỉ đường" @click="handleSignClick">
      <svg viewBox="0 0 130 160" aria-hidden="true">
        <path class="sign-pole" d="M65 54v101" />
        <path class="sign-board" d="M9 20h103v48H9l12-24Z" />
        <path class="sign-edge" d="M14 25h91v38H14l9-19Z" />
        <text x="56" y="49" text-anchor="middle">Đà Lạt</text>
        <path class="sign-arrow" d="M77 55h20m-7-7 8 7-8 7" />
      </svg>
    </button>
    <div v-if="signGreeting" class="sign-greeting" aria-hidden="true">Hẹn gặp ở Đà Lạt! 🌲</div>

    <div class="car-track" :class="{ 'car-excited': carExcited, 'car-foreground': success }">
      <div v-if="carBubble" class="car-bubble" aria-hidden="true">{{ carBubble }}</div>
      <svg class="car-wake car-wake-one" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1C20 4 22 11 12 23 2 11 4 4 12 1Z" /></svg>
      <svg class="car-wake car-wake-two" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1C20 4 22 11 12 23 2 11 4 4 12 1Z" /></svg>
      <svg class="car-wake car-wake-three" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 1C20 4 22 11 12 23 2 11 4 4 12 1Z" /></svg>
      <button class="car-ride" :class="{ 'car-bump': carBump }" type="button" aria-label="Bốn người bạn đang trên đường đến Đà Lạt" @click="handleCarClick">
        <img src="/vf3-friends.png" alt="Xe VinFast VF3 màu vàng chở bốn người bạn" draggable="false" />
        <span v-if="heartBurstId" :key="heartBurstId" class="heart-burst" aria-hidden="true">
          <svg v-for="(heart, index) in heartParticles" :key="index" viewBox="0 0 24 24" :style="{ '--heart-x': heart.x, '--heart-y': heart.y, '--heart-delay': heart.delay, color: heart.color }"><path d="M12 21s-8-4.7-8-10.1C4 5.4 9 4.3 12 8c3-3.7 8-2.6 8 2.9C20 16.3 12 21 12 21Z" /></svg>
        </span>
      </button>
    </div>

    <div v-if="squirrelVisible" :key="squirrelVisit" class="squirrel-scene squirrel-visible" :class="{ 'squirrel-invitation-push': squirrelPushing }" :style="squirrelPosition">
      <button class="squirrel-button" :class="{ 'squirrel-jump': squirrelJump, 'squirrel-sad': squirrelSad, 'squirrel-pushing': squirrelPushing }" type="button" aria-label="Chú sóc rừng Đà Lạt — bấm để nhận lời nhắn" @click="handleSquirrelClick">
        <span v-if="squirrelMessage" class="squirrel-message">{{ squirrelMessage }}</span>
        <svg class="squirrel-art" viewBox="0 0 100 110" role="img" aria-label="Chú sóc chibi ló đầu sau gốc cây">
          <g class="squirrel-tail">
            <path d="M61 79c25 1 37-19 29-39-6-16-25-20-32-8-7 11 3 22 13 17 8-4 5-13-1-15 13 8 10 27-5 31-11 3-21-1-26-8Z" fill="#c9834c" stroke="#855438" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M72 38c8 7 8 17 1 23" fill="none" stroke="#e6ad76" stroke-width="4" stroke-linecap="round" />
          </g>
          <ellipse cx="57" cy="78" rx="16" ry="21" fill="#bf7946" stroke="#855438" stroke-width="2.5" />
          <ellipse cx="60" cy="81" rx="8" ry="12" fill="#f1d1a5" />
          <g class="squirrel-head">
            <path d="M39 37c-4-14 4-20 11-11M68 27c9-8 17-2 12 10" fill="#c9834c" stroke="#855438" stroke-width="3" stroke-linecap="round" />
            <path d="M43 28c0-4 4-5 6-1M72 28c4-3 7 0 5 4" fill="#efb9a2" />
            <circle cx="59" cy="48" r="24" fill="#c9834c" stroke="#855438" stroke-width="2.5" />
            <ellipse cx="61" cy="56" rx="15" ry="11" fill="#f5ddb9" />
            <ellipse cx="52" cy="48" rx="2.5" ry="3.5" fill="#382f2a" />
            <ellipse cx="68" cy="48" rx="2.5" ry="3.5" fill="#382f2a" />
            <circle cx="51" cy="47" r=".8" fill="#fff" /><circle cx="67" cy="47" r=".8" fill="#fff" />
            <path d="M58 55q3-4 6 0-3 4-6 0Z" fill="#805044" />
            <path v-if="!squirrelSad" d="M59 60q3 3 6 0" fill="none" stroke="#805044" stroke-width="1.6" stroke-linecap="round" />
            <path v-else d="M59 64q3-4 6 0" fill="none" stroke="#805044" stroke-width="1.6" stroke-linecap="round" />
            <path v-if="squirrelSad" d="M47 58q2 6 0 9m29-9q-2 6 0 9" fill="none" stroke="#83b8ce" stroke-width="2" stroke-linecap="round" />
            <circle cx="45" cy="56" r="3" fill="#e79b8a" opacity=".7" /><circle cx="76" cy="56" r="3" fill="#e79b8a" opacity=".7" />
          </g>
          <path d="M39 71q-8 5-4 12 4 4 10 0M65 92q7 4 11-1" fill="none" stroke="#855438" stroke-width="3" stroke-linecap="round" />
          <path class="squirrel-tree" d="M3 110V14q11 0 15-10 9 10 19 4v102Z" fill="#79553a" stroke="#5d402e" stroke-width="2" stroke-linejoin="round" />
          <path d="M11 31q9 5 18-2M8 69q10-4 23 2M16 92q6-3 13 0" fill="none" stroke="#a77a50" stroke-width="2" stroke-linecap="round" />
          <path d="M4 15q13 3 22-7" fill="none" stroke="#9a704a" stroke-width="2" stroke-linecap="round" />
        </svg>
        <span v-if="squirrelJump" class="squirrel-heart-burst" aria-hidden="true">
          <svg v-for="(heart, index) in squirrelHearts" :key="index" viewBox="0 0 24 24" :style="{ '--heart-x': heart.x, '--heart-y': heart.y, '--heart-delay': heart.delay, color: heart.color }"><path d="M12 21s-8-4.7-8-10.1C4 5.4 9 4.3 12 8c3-3.7 8-2.6 8 2.9C20 16.3 12 21 12 21Z" /></svg>
        </span>
      </button>
    </div>

    <Transition name="screen-transition" mode="out-in">
    <section v-if="nameEntry" key="name-entry" class="welcome name-entry-screen relative z-10 flex w-full max-w-[590px] flex-col items-center text-center">
      <p class="eyebrow reveal reveal-1 mb-3">TRƯỚC KHI BẮT ĐẦU</p>
      <h1 class="invite-title reveal reveal-2 mb-4">Tụi mình gọi bạn là gì nhỉ?</h1>
      <p class="description reveal reveal-3 max-w-[420px] text-sm leading-7 sm:text-base">Nhập tên và chọn ngày khởi hành để nhận lời mời riêng từ tụi mình.</p>
      <form class="name-form reveal reveal-4" @submit.prevent="continueToInvitation">
        <label class="name-label" for="traveller-name">Tên của bạn</label>
        <input id="traveller-name" v-model="nameInput" class="name-input" type="text" name="name" autocomplete="given-name" maxlength="32" placeholder="Nhập tên ở đây" aria-required="true" :aria-invalid="nameError" @input="nameError = false" />
        <p v-if="nameError" class="name-error" role="alert">Nhập tên trước khi tiếp tục nhé.</p>
        <fieldset class="departure-picker" :aria-invalid="dateError">
          <legend>Chọn ngày khởi hành</legend>
          <div class="departure-options">
            <label v-for="option in departureOptions" :key="option.value" class="departure-choice" :class="{ selected: selectedDate === option.value }">
              <input v-model="selectedDate" type="radio" name="departure-date" :value="option.value" aria-required="true" @change="dateError = false" />
              <span>{{ option.label }}</span>
            </label>
          </div>
        </fieldset>
        <p v-if="dateError" class="name-error" role="alert">Chọn ngày khởi hành trước khi tiếp tục nhé.</p>
        <button class="join-button name-continue" type="submit">Tiếp tục <span aria-hidden="true">→</span></button>
      </form>
    </section>

    <section v-else-if="invitation" key="invitation" class="welcome invitation-screen relative z-10 flex w-full max-w-[590px] flex-col items-center text-center">
      <p class="eyebrow reveal reveal-1 mb-3">MỘT CHUYẾN ĐI ĐANG CHỜ</p>
      <h1 class="invite-title reveal reveal-2 mb-4">{{ travelName ? `${travelName} ơi, bạn có muốn đi Đà Lạt cùng tụi mình không?` : 'Bạn có muốn đi Đà Lạt cùng tụi mình không?' }}</h1>
      <p class="description invitation-copy reveal reveal-3 max-w-[420px] text-sm leading-7 sm:text-base">Một chuyến đi, bốn người bạn và thật nhiều kỷ niệm.</p>
      <div class="invitation-actions reveal reveal-4">
        <button class="join-button" type="button" :style="{ '--join-scale': 1 + Math.min(trolling * 0.05, 0.25) }" @pointerdown.stop @click="handleJoin">Tham gia 💚</button>
        <button v-if="!runawayMode" class="refuse-button" type="button" aria-label="Không tham gia" @pointerenter="handleRefusePointerEnter" @pointermove="handleRefusePointerMove" @pointerdown="handleRefusePointerDown" @click="handleRefuseClick">
          Không tham gia
        </button>
      </div>
      <p class="troll-message" aria-live="polite">{{ trollMessage }}</p>
    </section>

    <section v-else-if="success" key="success" class="welcome relative z-10 flex w-full max-w-[590px] flex-col items-center text-center">
      <div class="check-wrap mb-7" aria-label="Tham gia thành công">
        <span class="check-halo"></span>
        <span class="check-circle">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="m6.5 12.5 3.7 3.7 7.5-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" /></svg>
        </span>
      </div>

      <p class="eyebrow reveal reveal-1 mb-3">MỘT CHUYẾN ĐI ĐANG CHỜ</p>
      <h1 class="reveal reveal-2 mb-4 text-[1.75rem] font-semibold tracking-[-0.04em] sm:text-[2rem]">{{ travelName ? `Chúc mừng ${travelName}!` : 'Chúc mừng bạn!' }} <span class="inline-block">🎉</span></h1>
      <p class="intro reveal reveal-3 mb-1 text-sm leading-7 sm:text-base">Bạn đã chính thức tham gia chuyến đi đến</p>
      <div class="destination-wrap reveal reveal-4">
        <span class="destination">Đà Lạt</span>
        <svg class="destination-line" viewBox="0 0 220 14" fill="none" aria-hidden="true"><path d="M3 9C54 3 135 3 217 8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" /></svg>
      </div>
      <p class="description reveal reveal-5 mt-5 max-w-[420px] text-sm leading-7 sm:text-base">Thành phố ngàn hoa đang chờ bạn. Hãy cùng nhau tạo nên những kỷ niệm tuyệt vời!</p>
      <p v-if="countdown" class="countdown reveal reveal-6" role="timer"><span>Khởi hành sau</span><strong>{{ countdown }}</strong></p>

      <button class="ready-button reveal reveal-7 mt-8 inline-flex min-h-14 items-center justify-center gap-3 rounded-full px-7 text-sm font-semibold text-cream transition duration-300 hover:-translate-y-1 hover:shadow-xl focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-pine-700 sm:px-8 sm:text-base" :class="{ 'ready-confirmed': isReady, 'cta-spring': ctaSpring }" :aria-pressed="isReady" @pointermove="handleCtaPointerMove" @pointerleave="resetCtaMagnet" @click="handleReady">
        <svg class="cta-leaf cta-leaf-one" viewBox="0 0 24 24" aria-hidden="true"><path d="M20 3C9 3 4 7 5 14c1 5 7 7 11 3 4-4 4-9 4-14ZM5 20c3-6 7-9 12-13" /></svg>
        <svg class="cta-leaf cta-leaf-two" viewBox="0 0 24 24" aria-hidden="true"><path d="M20 3C9 3 4 7 5 14c1 5 7 7 11 3 4-4 4-9 4-14ZM5 20c3-6 7-9 12-13" /></svg>
        <svg class="cta-leaf cta-leaf-three" viewBox="0 0 24 24" aria-hidden="true"><path d="M20 3C9 3 4 7 5 14c1 5 7 7 11 3 4-4 4-9 4-14ZM5 20c3-6 7-9 12-13" /></svg>
        <Transition name="cta-switch" mode="out-in">
          <span :key="isReady ? 'ready' : 'idle'" class="cta-copy">{{ isReady ? 'Đã sẵn sàng! ✓' : 'Sẵn sàng lên đường' }}</span>
        </Transition>
        <svg v-if="!isReady" class="cta-arrow" viewBox="0 0 20 20" fill="none" aria-hidden="true"><path d="M4 10h11m-4-4 4 4-4 4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" /></svg>
      </button>
    </section>
    </Transition>
    <button v-if="invitation && runawayMode" :key="refusalVisit" class="refuse-button runaway-refusal" :class="[`refusal-effect-${refusalEffect}`, { 'is-leaving': refusalAnimating }]" :style="runawayPosition" type="button" aria-label="Không tham gia" @pointerenter="handleRefusePointerEnter" @pointermove="handleRefusePointerMove" @pointerdown="handleRefusePointerDown" @click="handleRefuseClick">
      Không tham gia
      <svg v-if="refusalEffect === 'pine'" class="refusal-pine" viewBox="0 0 36 44" aria-hidden="true"><path d="m18 1 8 13h-5l10 13H5l10-13h-5Z" fill="#547653" /><path d="M16 27h4v16h-4z" fill="#76543a" /></svg>
    </button>
    <div class="grain" aria-hidden="true"></div>
  </main>
</template>
