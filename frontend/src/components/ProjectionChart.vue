<template>
  <apexchart type="donut" :height="height" :options="options" :series="series" />
  <button class="refresh-btn" :disabled="loadingAny" @click="onRefresh" :aria-busy="loadingAny" title="Rafraîchir les données">
    <span v-if="!loadingAny">⟳</span>
    <span v-else class="spinner" />
  </button>
</template>

<script setup>
import { computed, ref } from 'vue'
import { useSheetTable } from '../data/useSheetTable'
import { useKpis, loadKpis, refreshKpis } from '../data/kpis'
import { toNumber } from '../data/sheets'

const props = defineProps({ height: { type: [Number, String], default: 420 } })

const TARGET_YEAR = '2024'
const COLORS = ['#EF4444', '#3B82F6', '#10B981', '#F472B6']
const LABELS = [
  'Cotisations obligatoires',
  'Rémunération RBE',
  'Frais généraux',
  'Remboursement financement',
]

const a1 = import.meta.env.VITE_SHEETS_RANGES || 'A1:Z200'

const chargesRange = ref(`'Synthèse bilans'!${a1}`)
const { headerNorm: chargesHeader, rows: chargesRows, loading: loadingCharges, refresh: refreshCharges } = useSheetTable(chargesRange)

const feesRange = ref(`'Détail des frais'!${a1}`)
const { headerNorm: feesHeader, rows: feesRows, loading: loadingFees, refresh: refreshFees } = useSheetTable(feesRange)

const forecastRange = ref(`'Forecast'!${a1}`)
const { headerNorm: forecastHeader, rows: forecastRows, loading: loadingForecast, refresh: refreshForecast } = useSheetTable(forecastRange)

const { years: yearsRbe, remuneration, indemnites, dividendes, remboursements, loyer, loading: loadingKpis } = useKpis()
loadKpis()

function normalizeYear(value) {
  const raw = String(value ?? '').trim()
  const digits = raw.replace(/[^0-9]/g, '')
  return digits || raw
}

function collectIndices(header, predicates, { limit } = {}) {
  if (!Array.isArray(header) || header.length === 0) return []
  const set = new Set()
  header.forEach((cell, idx) => {
    const val = String(cell ?? '').toLowerCase()
    if (predicates.some((fn) => fn(val, idx))) set.add(idx)
  })
  const arr = Array.from(set.values())
  return typeof limit === 'number' ? arr.slice(0, Math.max(0, limit)) : arr
}

function sumForYear(rowsSrc, yearIdx, colIdxs, target, fallbackYears = []) {
  if (!Array.isArray(rowsSrc) || !rowsSrc.length) return 0
  const cols = (colIdxs || []).filter((idx) => Number.isInteger(idx) && idx >= 0)
  if (!cols.length) return 0

  const sumFor = (year) => {
    const key = normalizeYear(year)
    let total = 0
    for (const row of rowsSrc) {
      if (Number.isInteger(yearIdx) && yearIdx >= 0) {
        if (normalizeYear(row?.[yearIdx]) !== key) continue
      }
      for (const col of cols) total += toNumber(row?.[col])
    }
    return total
  }

  if (!Number.isInteger(yearIdx) || yearIdx < 0 || target == null) {
    return sumFor(target ?? '')
  }

  const primary = sumFor(target)
  if (primary) return primary

  for (const year of fallbackYears) {
    if (normalizeYear(year) === normalizeYear(target)) continue
    const val = sumFor(year)
    if (val) return val
  }
  return 0
}

const chargesYearIdx = computed(() => chargesHeader.value.findIndex((h) => h.includes('annee') || h.includes('year') || h.includes('date')))
const chargesCotisationIdxs = computed(() => collectIndices(chargesHeader.value, [
  (h) => h.includes('cotis') && h.includes('social'),
  (h) => h.includes('csg'),
  (h) => h.includes('cotis') && !h.includes('facult') && !h.includes('social'),
]))
const cotisationsObligatoires = computed(() => sumForYear(chargesRows.value, chargesYearIdx.value, chargesCotisationIdxs.value, TARGET_YEAR))

const numbers = (...values) => values.reduce((acc, v) => acc + (Number(v) || 0), 0)

const rbeTotalsByYear = computed(() => {
  const years = yearsRbe.value || []
  const map = new Map()
  const len = Math.max(
    years.length,
    remuneration.value?.length || 0,
    indemnites.value?.length || 0,
    dividendes.value?.length || 0,
    remboursements.value?.length || 0,
    loyer.value?.length || 0,
  )
  for (let i = 0; i < len; i++) {
    const year = normalizeYear(years[i])
    if (!year) continue
    const total = numbers(
      remuneration.value?.[i],
      indemnites.value?.[i],
      dividendes.value?.[i],
      remboursements.value?.[i],
      loyer.value?.[i],
    )
    map.set(year, (map.get(year) || 0) + total)
  }
  return map
})

const remunerationRbe = computed(() => rbeTotalsByYear.value.get(normalizeYear(TARGET_YEAR)) || 0)

const feesYearIdx = computed(() => feesHeader.value.findIndex((h) => h.includes('annee') || h.includes('year') || h.includes('date')))
const feesCategoryIdxs = computed(() => collectIndices(feesHeader.value, [
  (h, idx) => idx !== feesYearIdx.value && !h.includes('total') && !h.includes('restaurant') && !h.includes('restau') && !h.includes('cotis') && !h.includes('csg'),
]))
const totalFraisGeneraux = computed(() => sumForYear(feesRows.value, feesYearIdx.value, feesCategoryIdxs.value, TARGET_YEAR))

const forecastYearIdx = computed(() => forecastHeader.value.findIndex((h) => h.includes('annee') || h.includes('year') || h.includes('date')))
const forecastYears = computed(() => {
  const idx = forecastYearIdx.value
  if (idx < 0) return []
  const set = new Set()
  for (const row of forecastRows.value) {
    const year = normalizeYear(row?.[idx])
    if (year) set.add(year)
  }
  return Array.from(set.values()).sort((a, b) => Number(b) - Number(a))
})
const forecastFinancementIdxs = computed(() => collectIndices(forecastHeader.value, [
  (h) => (h.includes('remb') || h.includes('rembours')) && (h.includes('financ') || h.includes('emprunt') || h.includes('pret')),
]))
const remboursementFinancement = computed(() => sumForYear(
  forecastRows.value,
  forecastYearIdx.value,
  forecastFinancementIdxs.value,
  TARGET_YEAR,
  forecastYears.value,
))

const toValue = (v) => {
  const n = Number(v)
  return Number.isFinite(n) ? n : 0
}
const euro = (v) => new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 }).format(v)

const series = computed(() => [
  toValue(cotisationsObligatoires.value),
  toValue(remunerationRbe.value),
  toValue(totalFraisGeneraux.value),
  toValue(remboursementFinancement.value),
])

const options = computed(() => ({
  chart: { type: 'donut', toolbar: { show: false }, foreColor: '#cbd5e1' },
  labels: LABELS,
  colors: COLORS,
  noData: { text: 'Aucune donnée à afficher', align: 'center', verticalAlign: 'middle', style: { color: '#94a3b8', fontSize: '14px', fontWeight: 600 } },
  dataLabels: {
    enabled: true,
    formatter: (_val, opts) => {
      const raw = opts?.w?.globals?.series?.[opts.seriesIndex] || 0
      return raw > 0 ? euro(raw) : ''
    },
    style: { colors: ['#fff'], fontSize: '15px', fontWeight: 800 },
  },
  legend: {
    position: 'right',
    labels: { colors: '#cbd5e1' },
    formatter: (seriesName, opts) => {
      const val = opts?.w?.globals?.series?.[opts.seriesIndex] ?? 0
      return `${seriesName} · ${euro(val || 0)}`
    },
  },
  plotOptions: {
    pie: {
      donut: {
        size: '68%',
        labels: {
          show: true,
          name: { show: true, color: '#e2e8f0', fontSize: '14px', fontWeight: 600 },
          value: { show: true, formatter: (val) => euro(Number(val) || 0), color: '#f8fafc', fontSize: '20px', fontWeight: 800 },
          total: {
            show: true,
            label: 'Total',
            color: '#ffffff',
            fontSize: '22px',
            fontWeight: 900,
            formatter: (opts) => euro((opts?.globals?.seriesTotals || []).reduce((acc, cur) => acc + cur, 0)),
          },
        },
      },
    },
  },
  tooltip: { theme: 'dark', y: { formatter: (val) => euro(val || 0) } },
}))

const loadingAny = computed(() => loadingCharges.value || loadingFees.value || loadingForecast.value || loadingKpis.value)
function onRefresh(){
  if (!loadingAny.value) {
    refreshCharges()
    refreshFees()
    refreshForecast()
    refreshKpis()
  }
}
</script>

<style scoped>
.refresh-btn{ position:absolute; right:14px; bottom:14px; width:36px; height:36px; display:grid; place-items:center; background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.12); color:#fff; border-radius:10px; cursor:pointer; backdrop-filter: blur(6px); z-index:10 }
.refresh-btn span{ font-size:20px; line-height:1 }
.refresh-btn:hover{ background:rgba(255,255,255,0.14) }
.refresh-btn[disabled]{ opacity:.7; cursor:default }
.spinner{ width:14px; height:14px; border:2px solid rgba(255,255,255,0.3); border-top-color:#fff; border-radius:50%; animation: spin .8s linear infinite }
@keyframes spin{ to{ transform: rotate(360deg) } }
</style>
