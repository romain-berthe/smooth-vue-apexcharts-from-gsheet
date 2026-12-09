<template>
  <div class="chart-host">
    <div class="chart-toolbar" v-if="availableYears.length">
      <label class="year-select">
        <span>Année</span>
        <select v-model="selectedYear" aria-label="Choisir l'année">
          <option v-for="year in availableYears" :key="year" :value="year">{{ year }}</option>
        </select>
      </label>
    </div>
    <apexchart type="line" :height="height" :options="options" :series="series" />
    <button class="refresh-btn" :disabled="loading" @click="onRefresh" :aria-busy="loading" title="Rafraîchir les données">
      <span v-if="!loading">⟳</span>
      <span v-else class="spinner" />
    </button>
    <div v-if="hasTotals" class="legend-summary">
      <div>
        <span>TVA déclarée</span>
        <strong>{{ euro(totalDeclared) }}</strong>
      </div>
      <div>
        <span>TVA payée</span>
        <strong>{{ euro(totalPaid) }}</strong>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch, watchEffect } from 'vue'
import { useSheetTable } from '../data/useSheetTable'
import { cleanHeaderCell } from '../data/sheets'

const props = defineProps({ height: { type: [Number, String], default: 420 } })

const defaultRange = "'TVA'!A1:Z200"
const range = ref(import.meta.env.VITE_SHEETS_TVA_RANGE || defaultRange)
const { header, headerNorm, rows, loading, refresh } = useSheetTable(range)
function onRefresh(){ if (!loading.value) refresh() }

const monthHeaderKeywords = ['mois', 'month', 'periode', 'période']
const tableData = computed(() => {
  const rawHeader = header.value || []
  const normHeader = headerNorm.value || []
  const rawRows = rows.value || []
  const headerHasMonth = normHeader.some((cell) => monthHeaderKeywords.some((kw) => cell.includes(kw)))
  if (headerHasMonth) {
    return { headerRaw: rawHeader, headerNorm: normHeader, rows: rawRows }
  }
  if (rawRows.length) {
    const firstRowRaw = rawRows[0].map((c) => (c ?? '').toString())
    const firstRowNorm = firstRowRaw.map((c) => cleanHeaderCell(c))
    const rowHasMonth = firstRowNorm.some((cell) => monthHeaderKeywords.some((kw) => cell.includes(kw)))
    if (rowHasMonth) {
      return { headerRaw: firstRowRaw, headerNorm: firstRowNorm, rows: rawRows.slice(1) }
    }
  }
  return { headerRaw: rawHeader, headerNorm: normHeader, rows: rawRows }
})

const effectiveHeaderRaw = computed(() => tableData.value.headerRaw)
const effectiveHeaderNorm = computed(() => tableData.value.headerNorm)
const effectiveRows = computed(() => tableData.value.rows)

const warningCache = new Map()
function emitWarning(key, message, payload){
  if (!message) { warningCache.delete(key); return }
  const prev = warningCache.get(key)
  if (prev === message) return
  warningCache.set(key, message)
  // eslint-disable-next-line no-console
  console.warn(`[TVA] ${message}`, payload)
}
function clearWarning(key){ warningCache.delete(key) }

const euro = (v) => {
  const n = Number(v) || 0
  return new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 }).format(n)
}

function normalize(value){
  return (value ?? '')
    .toString()
    .trim()
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9]+/g, ' ')
    .trim()
}

function toNumber(v){
  const raw = (v ?? '').toString().trim()
  if (!raw) return 0
  let s = raw
  // Handle negatives in parentheses, e.g. (123)
  let sign = 1
  if (/^\(.*\)$/.test(s)) {
    sign = -1
    s = s.slice(1, -1)
  }
  s = s.replace(/\s+/g, '')
  const hasComma = s.includes(',')
  const hasDot = s.includes('.')
  if (hasComma && hasDot) {
    if (s.lastIndexOf('.') < s.lastIndexOf(',')) {
      s = s.replace(/\./g, '')
    }
  }
  s = s.replace(/[^0-9,.-]/g, '')
  if (hasComma) s = s.replace(/,/g, '.')
  const n = Number(s)
  return Number.isFinite(n) ? sign * n : 0
}

function extractYear(value){
  if (value instanceof Date && !Number.isNaN(value.getTime())) return String(value.getFullYear())
  if (typeof value === 'number') {
    if (value > 1900 && value < 2100) return String(Math.trunc(value))
    const dt = serialToDate(value)
    if (dt) return String(dt.getFullYear())
  }
  const raw = (value ?? '').toString().trim()
  if (!raw) return ''
  const match = raw.match(/(19|20)\d{2}/)
  if (match) return match[0]
  const parsed = new Date(raw)
  if (!Number.isNaN(parsed.getTime())) return String(parsed.getFullYear())
  return ''
}

const monthMeta = [
  { label: 'Janvier', short: 'Jan', aliases: ['janvier', 'janv', 'jan'] },
  { label: 'Février', short: 'Fév', aliases: ['fevrier', 'fevr', 'fev'] },
  { label: 'Mars', short: 'Mar', aliases: ['mars', 'mar'] },
  { label: 'Avril', short: 'Avr', aliases: ['avril', 'avr'] },
  { label: 'Mai', short: 'Mai', aliases: ['mai'] },
  { label: 'Juin', short: 'Juin', aliases: ['juin'] },
  { label: 'Juillet', short: 'Juil', aliases: ['juillet', 'juil', 'jul'] },
  { label: 'Août', short: 'Aoû', aliases: ['aout', 'aoû', 'août', 'aou'] },
  { label: 'Septembre', short: 'Sep', aliases: ['septembre', 'sept', 'sep'] },
  { label: 'Octobre', short: 'Oct', aliases: ['octobre', 'oct'] },
  { label: 'Novembre', short: 'Nov', aliases: ['novembre', 'nov'] },
  { label: 'Décembre', short: 'Déc', aliases: ['decembre', 'dec'] },
]

const monthIndexMap = new Map()
monthMeta.forEach((m, idx) => {
  for (const alias of m.aliases) monthIndexMap.set(normalize(alias), idx)
  const padded = String(idx + 1).padStart(2, '0')
  monthIndexMap.set(normalize(padded), idx)
  monthIndexMap.set(normalize(String(idx + 1)), idx)
})

const excelEpoch = Date.UTC(1899, 11, 30)

function serialToDate(serial){
  if (!Number.isFinite(serial)) return null
  if (serial < 60) return null
  return new Date(excelEpoch + serial * 24 * 60 * 60 * 1000)
}

function monthIndex(value){
  if (value instanceof Date && !Number.isNaN(value.getTime())) return value.getMonth()
  if (typeof value === 'number') {
    if (value >= 1 && value <= 12) return value - 1
    const asDate = serialToDate(value)
    if (asDate) return asDate.getMonth()
  }
  const raw = (value ?? '').toString().trim()
  if (!raw) return null
  const normalized = normalize(raw)
  if (!normalized) return null
  if (monthIndexMap.has(normalized)) return monthIndexMap.get(normalized)
  for (const [alias, idx] of monthIndexMap.entries()) {
    if (alias.length > 2 && normalized.includes(alias)) return idx
  }
  const isoMatch = raw.match(/(\d{4})[-/](\d{1,2})/)
  if (isoMatch) {
    const m = Number(isoMatch[2])
    if (Number.isFinite(m)) return m - 1
  }
  const frMatch = raw.match(/(\d{1,2})[-/](\d{4})/)
  if (frMatch) {
    const m = Number(frMatch[1])
    if (Number.isFinite(m)) return m - 1
  }
  const anyNumber = normalized.match(/(?<!\d)(1[0-2]|0?[1-9])(?!\d)/)
  if (anyNumber) {
    const m = Number(anyNumber[1])
    if (Number.isFinite(m)) return m - 1
  }
  const parsed = new Date(raw)
  if (!Number.isNaN(parsed.getTime())) return parsed.getMonth()
  return null
}

const columns = computed(() => {
  const h = effectiveHeaderNorm.value
  const findBy = (keywords) => {
    const tests = keywords.map((k) => normalize(k))
    return h.findIndex((col) => tests.some((kw) => col.includes(kw)))
  }
  const tvaColumns = h
    .map((col, idx) => ({ col, idx }))
    .filter(({ col }) => col.includes('tva'))
    .map(({ col, idx }) => ({ col, idx }))
  const declaredIdx = (() => {
    const idx = findBy(['tva declare', 'tva due', 'tva collecte', 'collecte', 'a declarer', 'declaree'])
    if (idx >= 0) return idx
    const fallback = tvaColumns.find(({ col }) => col.includes('collect'))
    return fallback ? fallback.idx : -1
  })()
  const paidIdx = (() => {
    const idx = findBy(['tva payee', 'tva paye', 'tva a payer', 'tva payer'])
    if (idx >= 0) return idx
    const fallback = tvaColumns.find(({ col }) => col.includes('paye') || col.includes('payee') || col.includes('payer'))
    return fallback ? fallback.idx : -1
  })()
  return {
    year: findBy(['annee', 'année', 'year', 'exercice', 'date']),
    month: findBy(['mois', 'period', 'période', 'periode', 'month']),
    declared: declaredIdx,
    paid: paidIdx,
  }
})

const columnIssues = computed(() => {
  const problems = []
  const { month, declared, paid } = columns.value
  if (month < 0) problems.push('Colonne Mois introuvable')
  if (declared < 0) problems.push('Colonne TVA déclarée introuvable')
  if (paid < 0) problems.push('Colonne TVA payée introuvable')
  if (!loading.value && effectiveRows.value.length === 0) problems.push('Aucune ligne reçue depuis la feuille TVA')
  return problems
})

watchEffect(() => {
  if (loading.value) { clearWarning('columns'); return }
  if (!effectiveHeaderNorm.value.length && !effectiveRows.value.length) { clearWarning('columns'); return }
  const issues = columnIssues.value
  if (!issues.length) { clearWarning('columns'); return }
  emitWarning('columns', issues.join('; '), {
    headerRaw: effectiveHeaderRaw.value,
    headerNorm: effectiveHeaderNorm.value,
  })
})

const availableYears = computed(() => {
  const idx = columns.value.year
  const set = new Set()
  const monthIdx = columns.value.month
  for (const row of effectiveRows.value){
    let year = ''
    if (idx >= 0) year = extractYear(row[idx])
    if (!year && monthIdx >= 0) year = extractYear(row[monthIdx])
    if (year) set.add(year)
  }
  if (!set.size) {
    set.add(currentYear)
  }
  return Array.from(set).sort((a, b) => {
    const na = Number(a)
    const nb = Number(b)
    if (Number.isFinite(na) && Number.isFinite(nb)) return na - nb
    return String(a).localeCompare(String(b))
  })
})

const currentYear = String(new Date().getFullYear())
const fallbackYear = '2025'

const selectedYear = ref('')

function pickDefaultYear(years) {
  if (!years.length) return ''
  if (years.includes(currentYear)) return currentYear
  if (years.includes(fallbackYear)) return fallbackYear
  return years[years.length - 1]
}

watch(availableYears, (years) => {
  if (!years.length) {
    selectedYear.value = ''
    return
  }
  if (years.includes(selectedYear.value)) return
  selectedYear.value = pickDefaultYear(years)
}, { immediate: true })

const monthlyData = computed(() => {
  const { year, month, declared, paid } = columns.value
  if ([month, declared, paid].some((i) => i < 0)) return []
  const targetYear = selectedYear.value
  if (!targetYear) return []
  const buckets = monthMeta.map((m, idx) => ({ monthIndex: idx, monthLabel: m.short, declared: 0, paid: 0, seen: false }))
  const byIndex = new Map(buckets.map((entry) => [entry.monthIndex, entry]))
  for (const row of effectiveRows.value){
    let rawYear = ''
    if (year >= 0) rawYear = extractYear(row[year])
    if (!rawYear) rawYear = extractYear(row[month])
    if (rawYear && rawYear !== targetYear) continue
    if (!rawYear && targetYear) {
      rawYear = targetYear
    }
    const idx = monthIndex(row[month])
    if (idx === null) continue
    const bucket = byIndex.get(idx)
    if (!bucket) continue
    bucket.seen = true
    bucket.declared += toNumber(row[declared])
    bucket.paid += toNumber(row[paid])
  }
  let lastIdx = -1
  for (let i = buckets.length - 1; i >= 0; i -= 1){
    const b = buckets[i]
    if (b.seen || Math.abs(b.declared) > 0 || Math.abs(b.paid) > 0) {
      lastIdx = i
      break
    }
  }
  if (lastIdx === -1) {
    const currentMonthIndex = targetYear === currentYear ? new Date().getMonth() : buckets.length - 1
    lastIdx = Math.min(currentMonthIndex, buckets.length - 1)
  }
  lastIdx = Math.max(0, lastIdx)
  return buckets.slice(0, lastIdx + 1).map(({ seen, ...rest }) => rest)
})

watchEffect(() => {
  if (loading.value) { clearWarning('empty-data'); return }
  if (!effectiveRows.value.length) { clearWarning('empty-data'); return }
  if (!monthlyData.value.length) {
    emitWarning('empty-data', 'Aucune donnée calculée pour le graphique TVA', {
      headerRaw: effectiveHeaderRaw.value,
      headerNorm: effectiveHeaderNorm.value,
      sample: effectiveRows.value.slice(0, 6),
      columns: columns.value,
      targetYear: selectedYear.value,
    })
  } else {
    clearWarning('empty-data')
  }
})

const monthCategories = computed(() => monthlyData.value.map((d) => `${d.monthLabel}. ${selectedYear.value || ''}`.trim()))

function sumData(values){
  return values.reduce((acc, val) => acc + (Number(val) || 0), 0)
}

const totalDeclared = computed(() => sumData(monthlyData.value.map((d) => d.declared)))
const totalPaid = computed(() => sumData(monthlyData.value.map((d) => d.paid)))

const series = computed(() => {
  const data = monthlyData.value
  if (!data.length) return []
  const declaredLabel = `TVA déclarée (${euro(totalDeclared.value)})`
  const paidLabel = `TVA payée (${euro(totalPaid.value)})`
  return [
    { name: declaredLabel, type: 'column', data: data.map((d) => d.declared), color: '#EF4444', yAxisIndex: 0 },
    { name: paidLabel, type: 'line', data: data.map((d) => d.paid), color: '#F59E0B', yAxisIndex: 0 },
  ]
})

const options = computed(() => {
  const md = monthlyData.value
  return {
    chart: { type: 'line', toolbar: { show: false }, foreColor: '#cbd5e1' },
    stroke: { width: [0, 3], curve: 'smooth' },
    dataLabels: { enabled: false },
    xaxis: {
      categories: monthCategories.value,
      labels: {
        rotate: -45,
        offsetY: 10,
        offsetX: -2,
        style: { colors: '#cbd5e1', fontSize: '13px', fontWeight: 500 },
        trim: true,
      },
      tickPlacement: 'on',
    },
    plotOptions: {
      bar: {
        columnWidth: '45%',
        borderRadius: 6,
        colors: {
          ranges: [
            { from: Number.NEGATIVE_INFINITY, to: -0.001, color: '#10B981' },
            { from: 0, to: Number.POSITIVE_INFINITY, color: '#EF4444' },
          ],
        },
      },
    },
    yaxis: [
      {
        seriesName: 'TVA déclarée',
        title: { text: `Déclarée / Payée ${selectedYear.value || ''}`, style: { color: '#cbd5e1', fontSize: '16px', fontWeight: 800 } },
        labels: { formatter: euro, style: { colors: '#cbd5e1', fontSize: '13px' } },
        axisTicks: { show: true },
        axisBorder: { show: true, color: '#cbd5e1' },
      },
    ],
    markers: {
      size: 5,
      hover: { sizeOffset: 2 },
      discrete: md.map((d, i) => ({
        seriesIndex: 1,
        dataPointIndex: i,
        fillColor: d.paid >= 0 ? '#EF4444' : '#10B981',
        strokeColor: d.paid >= 0 ? '#EF4444' : '#10B981',
      })),
    },
    legend: {
      position: 'right',
      horizontalAlign: 'center',
      offsetY: 36,
      floating: false,
      fontSize: '13px',
      labels: { colors: '#cbd5e1' },
      markers: { fillColors: ['#EF4444', '#F59E0B'], strokeWidth: 1, strokeColor: 'rgba(15,23,42,0.6)' },
      itemMargin: { vertical: 6 },
    },
    tooltip: { shared: true, intersect: false, theme: 'dark', y: { formatter: euro } },
    noData: {
      text: columnIssues.value.length ? columnIssues.value.join('\n') : 'Aucune donnée à afficher',
      align: 'center',
      style: { color: '#94a3b8', fontSize: '14px', fontWeight: 600 },
    },
  }
})

const hasTotals = computed(() => monthlyData.value.length > 0)
</script>

<style scoped>
.refresh-btn{ position:absolute; right:14px; bottom:14px; width:36px; height:36px; display:grid; place-items:center; background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.12); color:#fff; border-radius:10px; cursor:pointer; backdrop-filter: blur(6px); z-index:10 }
.refresh-btn span{ font-size:20px; line-height:1 }
.refresh-btn:hover{ background:rgba(255,255,255,0.14) }
.refresh-btn[disabled]{ opacity:.7; cursor:default }
.spinner{ width:14px; height:14px; border:2px solid rgba(255,255,255,0.3); border-top-color:#fff; border-radius:50%; animation: spin .8s linear infinite }
@keyframes spin{ to{ transform: rotate(360deg) } }
.chart-host{ position:relative }
.chart-toolbar{ position:absolute; top:12px; right:18px; z-index:12; display:flex; align-items:center; background:rgba(15,23,42,0.75); border:1px solid rgba(148,163,184,0.25); padding:6px 12px 6px 10px; border-radius:12px; gap:12px; backdrop-filter: blur(10px) }
.year-select{ display:flex; align-items:center; gap:6px; font-size:13px; color:#cbd5e1; letter-spacing:0.01em }
.year-select select{ background:rgba(15,23,42,0.6); color:#f8fafc; border:1px solid rgba(148,163,184,0.35); border-radius:8px; padding:4px 10px 4px 8px; font-size:13px; line-height:1.2; appearance:none; cursor:pointer }
.year-select select:focus{ outline:none; border-color: var(--accent, #38bdf8); box-shadow:0 0 0 1px rgba(56,189,248,0.35) }
.year-select span{ font-weight:600; text-transform:uppercase; font-size:11px; opacity:0.85; letter-spacing:0.06em }
.legend-summary{ position:absolute; top:110px; right:18px; z-index:11; display:flex; flex-direction:column; gap:8px; background:rgba(15,23,42,0.72); border:1px solid rgba(148,163,184,0.25); padding:10px 12px; border-radius:12px; min-width:170px; color:#e2e8f0; backdrop-filter: blur(8px) }
.legend-summary span{ display:block; font-size:11px; text-transform:uppercase; letter-spacing:0.05em; opacity:0.75 }
.legend-summary strong{ font-size:15px; font-weight:700; letter-spacing:0.01em }
</style>
