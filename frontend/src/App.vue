<!--
  Page principale de l'appli.
  - Grille en 3 lignes: Header • Contenu • Footer
  - Le contenu contient 2 cartes: titre/navigation et graphique
  - La hauteur du graphique est calculée dynamiquement pour éviter tout scroll
-->
<template>
  <div class="viewport">
    <HeaderBar v-if="isAuthenticated" :user="user" :isAuthenticated="isAuthenticated" @logout="logout" />
    <div class="main" :class="{ 'align-top': isAuthenticated }" ref="mainRef">
      <!-- Background particles applied to the whole main container -->
      <LoginParticles id="bg-stars" :options="particlesOptions" />
      <!-- Authenticated: stack + charts -->
      <div v-if="isAuthenticated" class="stack" ref="stackRef">
        <div class="card" ref="titleRef">
          <div style="display:flex; align-items:center; justify-content:center;">
            <h1 style="margin-bottom:8px;">{{ current.title }}</h1>
          </div>
          <div class="chip-row">
            <div class="chip-arrow-wrapper">
              <button class="title-arrow" type="button" @click="prevChart" aria-label="Graphique précédent">◀</button>
            </div>
            <div class="chip-scroller" ref="chipsRowRef">
              <TransitionGroup name="chips" tag="div" class="chip-track">
                <div
                  v-for="(c,i) in chips"
                  :key="c.key"
                  class="chip"
                  :class="{active: i===idx}"
                  @click="selectIdx(i)"
                  :ref="setChipRef(i)"
                >
                  {{ c.title || 'Vide' }}
                </div>
              </TransitionGroup>
            </div>
            <div class="chip-arrow-wrapper">
              <button class="title-arrow" type="button" @click="nextChart" aria-label="Graphique suivant">▶</button>
            </div>
          </div>
        </div>
        <div class="card chart" ref="chartCardRef">
          <component :is="current.component" :height="chartHeight" />
        </div>
      </div>
      <!-- Not authenticated: only the login card centered -->
      <div v-else class="login-host">
        <LoginCard />
      </div>
    </div>
    <div class="footer muted" ref="footerRef">Tous droits réservés © 2025 - Made with ❤️</div>

  </div>
</template>

<script setup>
// Vue 3 <script setup>: composition APIs and components
import { computed, ref, onMounted, onUnmounted, nextTick, watch } from 'vue'
import HeaderBar from './components/HeaderBar.vue'
import LoginCard from './components/LoginCard.vue'
import StackedChart from './components/StackedChart.vue'
import ChargesChart from './components/ChargesChart.vue'
import FeesDetailChart from './components/FeesDetailChart.vue'
import ProjectionChart from './components/ProjectionChart.vue'
import TvaChart from './components/TvaChart.vue'
import { useAuth } from './auth/useAuth'
import LoginParticles from './components/LoginParticles.vue'

// Définition des "pages" (composants graphiques) disponibles
const charts = [
  { key: 'charges', title: "Charges d'exploitation", component: ChargesChart },
  { key: 'stack', title: 'Rémunération RBE', component: StackedChart },
  { key: 'fees', title: "Frais généraux", component: FeesDetailChart },
  { key: 'projection', title: 'Projection Holding', component: ProjectionChart },
  { key: 'tva', title: 'TVA', component: TvaChart },
]
// Index du graphique courant (défaut: Charges d'exploitation)
const idx = ref(0)
// Pointeurs dérivés
const current = computed(() => charts[idx.value] || {})
// Chips: afficher toutes les pages, puce active = idx courant
const chips = computed(() => charts.map((c, i) => ({ key: `c-${i}`, title: c.title })))

// Auth
const { user, isAuthenticated, fetchMe, signOut } = useAuth()
function logout(){ signOut() }

// Charts navigation
function prevChart(){ idx.value = (idx.value - 1 + charts.length) % charts.length }
function nextChart(){ idx.value = (idx.value + 1) % charts.length }
function selectIdx(i){ idx.value = i }

// Inactivity auto-logout (1h)
const inactivityLimitMs = 60 * 60 * 1000
let inactivityTimer = null
let inactivityListenersAttached = false
const activityEvents = ['mousemove', 'keydown', 'mousedown', 'touchstart', 'visibilitychange']

function clearInactivityTimer(){ if (inactivityTimer) { clearTimeout(inactivityTimer); inactivityTimer = null } }
function scheduleInactivityLogout(){
  clearInactivityTimer()
  if (!isAuthenticated.value) return
  inactivityTimer = setTimeout(() => {
    signOut()
  }, inactivityLimitMs)
}
function onActivity(event){
  if (!isAuthenticated.value) return
  if (event?.type === 'visibilitychange' && document.visibilityState !== 'visible') return
  scheduleInactivityLogout()
}
function attachActivityListeners(){
  if (inactivityListenersAttached) return
  inactivityListenersAttached = true
  for (const evt of activityEvents) window.addEventListener(evt, onActivity, { passive: true })
  scheduleInactivityLogout()
}
function detachActivityListeners(){
  if (!inactivityListenersAttached) return
  inactivityListenersAttached = false
  for (const evt of activityEvents) window.removeEventListener(evt, onActivity)
  clearInactivityTimer()
}

// Center the active chip within the chips row
const chipsRowRef = ref(null)
const chipRefs = ref([])
const chipRefHandlers = new Map()
let ignoreChipScroll = false

function setChipRef(index){
  if (!chipRefHandlers.has(index)) {
    chipRefHandlers.set(index, (el) => {
      if (el) chipRefs.value[index] = el
      else delete chipRefs.value[index]
    })
  }
  return chipRefHandlers.get(index)
}

async function centerActiveChip(behavior = 'smooth', waitForDom = true){
  if (waitForDom) await nextTick()
  const container = chipsRowRef.value
  if (!container) return
  const maxScroll = container.scrollWidth - container.clientWidth
  if (maxScroll <= 0) { container.scrollLeft = 0; return }
  const activeEl = chipRefs.value[idx.value]
  if (!activeEl) return
  const containerRect = container.getBoundingClientRect()
  const chipRect = activeEl.getBoundingClientRect()
  const target = container.scrollLeft + (chipRect.left + chipRect.width / 2) - (containerRect.left + containerRect.width / 2)
  if (Math.abs(container.scrollLeft - target) < 1) return
  ignoreChipScroll = true
  container.scrollTo({ left: target, behavior })
  requestAnimationFrame(() => { ignoreChipScroll = false })
}

function onChipScroll(){
  if (ignoreChipScroll) return
  centerActiveChip('auto', false)
}

// Dynamic height calculation for the chart card (between header and footer)
const titleRef = ref(null)
const stackRef = ref(null)
const chartCardRef = ref(null)
const footerRef = ref(null)
const mainRef = ref(null)
const chartHeight = ref(420)
function recomputeHeight(){
  // Available height = window height - header - footer
  const vh = window.innerHeight || 800
  const headerH = isAuthenticated.value ? (document.querySelector('.topbar')?.offsetHeight || 64) : 0
  const footerH = 48 // footer fixe
  // No bottom margin: the chart card should touch the footer
  const safeBottom = 0
  const available = Math.max(300, vh - headerH - footerH - safeBottom)
  // Constrain the stack container to the available height for proper centering
  if (stackRef.value) {
    stackRef.value.style.height = `${available}px`
  }
  // Read computed styles to subtract paddings/gaps/borders
  const stackEl = stackRef.value
  const stackStyles = stackEl ? getComputedStyle(stackEl) : null
  const paddingTop = stackStyles ? parseFloat(stackStyles.paddingTop) || 0 : 20
  const paddingBottom = stackStyles ? parseFloat(stackStyles.paddingBottom) || 0 : 20
  const gap = stackStyles ? parseFloat(stackStyles.rowGap || stackStyles.gap) || 0 : 16
  const titleH = titleRef.value?.offsetHeight || 96
  const chartEl = chartCardRef.value
  const chartStyles = chartEl ? getComputedStyle(chartEl) : null
  const chartPadTop = chartStyles ? parseFloat(chartStyles.paddingTop) || 0 : 18
  const chartPadBottom = chartStyles ? parseFloat(chartStyles.paddingBottom) || 0 : 18
  const chartBorderTop = chartStyles ? parseFloat(chartStyles.borderTopWidth) || 0 : 1
  const chartBorderBottom = chartStyles ? parseFloat(chartStyles.borderBottomWidth) || 0 : 1
  const reserved = paddingTop + paddingBottom + gap + titleH + chartPadTop + chartPadBottom + chartBorderTop + chartBorderBottom
  // hauteur exacte disponible pour la carte (sans limite haute)
  const h = Math.max(240, Math.floor(available - reserved))
  // On n'écrit que si la valeur change réellement pour éviter les boucles
  if (h !== chartHeight.value) chartHeight.value = h
}
let resizeTimer = null
function onResize(){
  // Debounce de l'événement resize pour éviter les rafales
  if (resizeTimer) clearTimeout(resizeTimer)
  resizeTimer = setTimeout(() => { recomputeHeight() }, 120)
}
// Keyboard navigation (arrow keys) on charts page
function onKeydown(e){
  if (!isAuthenticated.value) return
  const tag = (e.target && e.target.tagName) ? e.target.tagName.toLowerCase() : ''
  if (tag === 'input' || tag === 'textarea') return
  if (e.key === 'ArrowLeft') { e.preventDefault(); prevChart() }
  else if (e.key === 'ArrowRight') { e.preventDefault(); nextChart() }
}
// Do not call /auth/me when not authenticated (avoid early 401).
// After login, sync the session server-side in the background.
onMounted(async () => {
  await nextTick()
  recomputeHeight()
  window.addEventListener('resize', onResize)
  window.addEventListener('keydown', onKeydown)
  if (isAuthenticated.value) attachActivityListeners()
  centerActiveChip('auto')
})
onUnmounted(() => {
  if (resizeTimer) clearTimeout(resizeTimer)
  window.removeEventListener('resize', onResize)
  window.removeEventListener('keydown', onKeydown)
  detachActivityListeners()
  const scroller = chipsRowRef.value
  if (scroller) scroller.removeEventListener('scroll', onChipScroll)
})

// Recompute layout when the current chart changes (title height may vary)
watch(() => idx.value, async () => { await nextTick(); recomputeHeight(); centerActiveChip() })
watch(() => chipsRowRef.value, (el, prev) => {
  if (prev) prev.removeEventListener('scroll', onChipScroll)
  if (el) {
    el.addEventListener('scroll', onChipScroll, { passive: true })
    centerActiveChip('auto')
  }
}, { immediate: true })
// Recompute layout when switching from login -> charts
watch(() => isAuthenticated.value, async (v) => {
  if (v) {
    // Après connexion, afficher d'abord "Charges d'exploitation"
    idx.value = 0
    // Synchronise le profil depuis la session serveur sans bloquer l'UI
    fetchMe().catch(() => {})
    await nextTick();
    recomputeHeight();
    centerActiveChip();
    attachActivityListeners()
  } else {
    detachActivityListeners()
  }
})

// tsParticles options — preset "stars" (starry sky). Interactivity kept as-is.
const particlesOptions = {
  background: { color: { value: 'transparent' } },
  fullScreen: { enable: false },
  fpsLimit: 60,
  preset: 'stars',
  interactivity: {
    events: { onHover: { enable: true, mode: 'repulse' }, resize: true },
    modes: { repulse: { distance: 100, duration: 0.4 } },
  },
  detectRetina: true,
}

// Events now handled inside LoginParticles component
</script>

<style scoped>
.main{ position: relative; overflow: hidden }
.chip{border:1px solid rgba(255,255,255,0.15); padding:6px 10px; border-radius:999px; color:#cbd5e1; cursor:pointer; scroll-snap-align:center; scroll-snap-stop:always;}
.chip.active{background: var(--accent); color:#001018; border-color: transparent; font-weight: 800;}
.chip-scroller{ flex:1; display:flex; justify-content:center; margin-top:0; overflow:auto; padding: 2px; -webkit-overflow-scrolling: touch;
  scroll-snap-type: x mandatory;
  mask-image: linear-gradient(to right, transparent, black 30px, black calc(100% - 30px), transparent);
  -webkit-mask-image: linear-gradient(to right, transparent, black 30px, black calc(100% - 30px), transparent);
}
.chip-track{ display:flex; gap:10px; width:max-content; }
.chips-enter-active, .chips-leave-active{transition: opacity .2s ease}
.chips-enter-from, .chips-leave-to{opacity:0}
.chips-leave-active{position:absolute; left:50%; transform:translateX(-50%)}

.chip-row{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:16px;
  margin-top:6px;
}

.chip-arrow-wrapper{
  flex:0 0 auto;
  display:flex;
  align-items:center;
  justify-content:center;
}

.title-arrow{
  width:40px;
  height:40px;
  display:grid;
  place-items:center;
  border-radius:14px;
  border:1px solid rgba(255,255,255,0.12);
  background:rgba(255,255,255,0.12);
  color:#f8fafc;
  font-size:18px;
  cursor:pointer;
  transition:background .18s ease, transform .18s ease;
}
.title-arrow:hover{ background:rgba(255,255,255,0.22); transform:translateY(-1px); }
.title-arrow:active{ transform:translateY(0); }

/* Login host should fill available height so footer stays at bottom */
.login-host{ display:grid; place-items:center; width:100%; height: calc(100vh - 48px); }
.login-host{ position:relative; overflow:hidden }
.login-host > *{ position:relative; z-index:1 }

/* Login host centers the login card without outer card; ensure footer sticks to bottom */
.login-host{ display:grid; place-items:center; padding:24px; }

/* canvas particles en fond */
.particles-bg{ position:absolute; inset:0; z-index:0; width:100%; height:100%; pointer-events:none }
/* DEBUG (désactivé): visualiser la surface du canvas */
/* .particles-bg canvas{ outline: 1px dashed rgba(96,165,250,.4) } */

/* Ensure charts content sits above the background */
.stack{ position: relative }
.stack > *{ position: relative; z-index: 1 }
</style>
