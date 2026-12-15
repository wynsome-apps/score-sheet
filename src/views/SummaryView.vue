<script setup>
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import SvgIcon from '@jamescoyle/vue-icon'
import { mdiTrophy, mdiReplay, mdiHome } from '@mdi/js'
import { useGameHistoryStore } from '../stores/gameHistory'
import { useGameSessionStore } from '../stores/gameSession'

const route = useRoute()
const router = useRouter()
const historyStore = useGameHistoryStore()
const sessionStore = useGameSessionStore()

const game = computed(() => historyStore.history.find(g => g.id === route.params.id) || null)
const isReverse = computed(() => game.value?.template.scoringType === 'reverse')

// Series slots in fixed order (validated categorical palette). A player's color
// follows their seat in the game, never their rank. Seats past the eighth fall
// back to a neutral gray rather than inventing new hues.
const SERIES_SLOTS = 8
function seriesVar(seat) {
  return seat < SERIES_SLOTS ? `var(--series-${seat + 1})` : 'var(--series-other)'
}

// Rounds that actually have at least one score entered (drops the trailing
// empty input row the play screen always keeps).
const playedRounds = computed(() => {
  if (!game.value) return []
  return game.value.rounds.filter(r => r.some(s => s !== null && s !== ''))
})

// cumulative[seat] = [0, after round 1, after round 2, ...]
const cumulative = computed(() => {
  if (!game.value) return []
  return game.value.players.map((_, seat) => {
    const points = [0]
    playedRounds.value.forEach(round => {
      points.push(points[points.length - 1] + (Number(round[seat]) || 0))
    })
    return points
  })
})

const finalTotals = computed(() => cumulative.value.map(points => points[points.length - 1]))

// Each player's running total relative to the table average after each round.
// Flipped for lowest-wins games so a better position always plots higher. This
// keeps the lines level and makes lead changes show up as crossings.
const relative = computed(() => {
  const n = cumulative.value.length
  if (!n) return []
  const sign = isReverse.value ? -1 : 1
  const steps = cumulative.value[0].length
  const means = Array.from({ length: steps }, (_, i) =>
    cumulative.value.reduce((sum, points) => sum + points[i], 0) / n
  )
  return cumulative.value.map(points => points.map((v, i) => sign * (v - means[i])))
})

function signed(v) {
  const r = Math.round(v * 10) / 10
  if (r === 0) return '0'
  return (r > 0 ? '+' : '−') + Math.abs(r)
}

// Sole leader after each round (null at the start or when tied for the lead).
const leaders = computed(() => {
  if (!relative.value.length) return []
  return relative.value[0].map((_, i) => {
    if (i === 0) return null
    const best = Math.max(...relative.value.map(r => r[i]))
    const top = relative.value.map((r, seat) => (r[i] === best ? seat : -1)).filter(s => s >= 0)
    return top.length === 1 ? top[0] : null
  })
})

// Rounds where someone other than the previous sole leader took the lead.
const leadChanges = computed(() => {
  const changes = []
  let prev = null
  leaders.value.forEach((seat, i) => {
    if (seat === null) return
    if (prev !== null && seat !== prev) changes.push({ i, seat })
    prev = seat
  })
  return changes
})

// Rounds each player spent as sole leader.
const roundsLed = computed(() => {
  const counts = (game.value?.players || []).map(() => 0)
  leaders.value.forEach(seat => { if (seat !== null) counts[seat]++ })
  return counts
})

// Players ordered best -> worst, with standard competition ranking (1, 1, 3).
const standings = computed(() => {
  if (!game.value) return []
  const rows = game.value.players.map((player, seat) => ({
    player,
    seat,
    total: finalTotals.value[seat],
    color: seriesVar(seat)
  }))
  rows.sort((a, b) => (isReverse.value ? a.total - b.total : b.total - a.total))
  const best = rows[0]?.total
  rows.forEach((row, i) => {
    row.rank = i > 0 && row.total === rows[i - 1].total ? rows[i - 1].rank : i + 1
    row.behind = Math.abs(row.total - best)
  })

  // Score bars share one zero-based scale (bars are never truncated); a zero
  // line sits inside the track when someone finished below zero.
  const lo = Math.min(0, ...rows.map(r => r.total))
  const hi = Math.max(0, ...rows.map(r => r.total))
  const span = hi - lo || 1
  const zero = ((0 - lo) / span) * 100
  rows.forEach(row => {
    const pos = ((row.total - lo) / span) * 100
    row.bar = { left: Math.min(zero, pos), width: Math.abs(pos - zero) }
    row.led = roundsLed.value[row.seat]
  })
  rows.zero = lo < 0 ? zero : null
  return rows
})

const winners = computed(() => standings.value.filter(r => r.rank === 1))

function formatDuration(start, end) {
  if (!start || !end) return ''
  const mins = Math.round((new Date(end) - new Date(start)) / 60000)
  if (mins < 1) return 'under a minute'
  if (mins < 60) return `${mins} min`
  const h = Math.floor(mins / 60)
  const m = mins % 60
  return m ? `${h} h ${m} min` : `${h} h`
}

function ordinal(n) {
  const s = ['th', 'st', 'nd', 'rd']
  const v = n % 100
  return n + (s[(v - 20) % 10] || s[v] || s[0])
}

// ---- Chart geometry -------------------------------------------------------

// The chart is drawn at its real on-screen width (not a scaled viewBox) so
// text stays legible on narrow phones.
const chartCard = ref(null)
const W = ref(600)
const H = computed(() => Math.round(Math.min(320, Math.max(220, W.value * 0.6))))
let resizeObserver = null
onMounted(() => {
  if (!chartCard.value) return
  resizeObserver = new ResizeObserver(([entry]) => {
    W.value = Math.max(260, Math.floor(entry.contentRect.width))
  })
  resizeObserver.observe(chartCard.value)
})
onUnmounted(() => resizeObserver?.disconnect())
const directLabels = computed(() => (game.value?.players.length || 0) <= 4)
const pad = computed(() => ({ top: 14, right: directLabels.value ? 84 : 16, bottom: 34, left: 40 }))
const plotW = computed(() => W.value - pad.value.left - pad.value.right)
const plotH = computed(() => H.value - pad.value.top - pad.value.bottom)

function niceStep(range, targetTicks) {
  const raw = range / targetTicks
  const mag = Math.pow(10, Math.floor(Math.log10(raw)))
  const norm = raw / mag
  const step = norm <= 1 ? 1 : norm <= 2 ? 2 : norm <= 2.5 ? 2.5 : norm <= 5 ? 5 : 10
  return step * mag
}

const yScale = computed(() => {
  const all = relative.value.flat()
  let min = Math.min(0, ...all)
  let max = Math.max(0, ...all)
  if (min === max) max = min + 10
  const step = niceStep(max - min, 4)
  min = Math.floor(min / step) * step
  max = Math.ceil(max / step) * step
  const ticks = []
  for (let v = min; v <= max + step / 2; v += step) ticks.push(Math.round(v * 100) / 100)
  // Leave headroom so the end labels and lead markers don't clip.
  if (ticks.length < 3) { ticks.unshift(min - step); ticks.push(max + step); min -= step; max += step }
  return { min, max, ticks }
})

const roundCount = computed(() => playedRounds.value.length)

function x(i) {
  return pad.value.left + (roundCount.value === 0 ? 0 : (i / roundCount.value) * plotW.value)
}
function y(v) {
  const { min, max } = yScale.value
  return pad.value.top + plotH.value - ((v - min) / (max - min)) * plotH.value
}

const xTicks = computed(() => {
  const n = roundCount.value
  const step = n <= 10 ? 1 : n <= 20 ? 2 : n <= 50 ? 5 : 10
  const ticks = []
  for (let i = 0; i <= n; i += step) ticks.push(i)
  return ticks
})

const lines = computed(() =>
  relative.value.map((points, seat) => ({
    seat,
    name: game.value.players[seat].name,
    color: seriesVar(seat),
    d: points.map((v, i) => `${i === 0 ? 'M' : 'L'}${x(i).toFixed(1)},${y(v).toFixed(1)}`).join(' ')
  }))
)

// Direct end-of-line labels, nudged apart so they never overlap.
const endLabels = computed(() => {
  if (!directLabels.value) return []
  const minGap = 15
  const labels = relative.value
    .map((points, seat) => ({
      seat,
      name: game.value.players[seat].name,
      color: seriesVar(seat),
      lineY: y(points[points.length - 1]),
      y: y(points[points.length - 1])
    }))
    .sort((a, b) => a.y - b.y)
  for (let i = 1; i < labels.length; i++) {
    if (labels[i].y - labels[i - 1].y < minGap) labels[i].y = labels[i - 1].y + minGap
  }
  const overflow = labels.length ? labels[labels.length - 1].y - (pad.value.top + plotH.value) : 0
  if (overflow > 0) labels.forEach(l => { l.y -= overflow })
  return labels
})

// ---- Hover crosshair + tooltip -------------------------------------------

const svgEl = ref(null)
const TOOLTIP_W = 210
const hoverIdx = ref(null)

function onPointer(event) {
  const rect = svgEl.value.getBoundingClientRect()
  const svgX = ((event.clientX - rect.left) / rect.width) * W.value
  const rel = (svgX - pad.value.left) / plotW.value
  hoverIdx.value = Math.max(0, Math.min(roundCount.value, Math.round(rel * roundCount.value)))
}
function clearHover() {
  hoverIdx.value = null
}

const tooltip = computed(() => {
  if (hoverIdx.value === null) return null
  const i = hoverIdx.value
  const rows = relative.value
    .map((points, seat) => ({
      seat,
      name: game.value.players[seat].name,
      color: seriesVar(seat),
      rel: points[i],
      total: cumulative.value[seat][i]
    }))
    .sort((a, b) => b.rel - a.rel)
  const leaderSeat = leaders.value[i]
  rows.forEach(row => {
    const gap = Math.abs(row.total - rows[0].total)
    if (row.seat === leaderSeat) {
      const runnerUp = rows[1]
      row.note = runnerUp ? `leads by ${Math.abs(row.total - runnerUp.total)}` : ''
    } else {
      row.note = gap === 0 ? (i === 0 ? '' : 'tied') : `${gap} back`
    }
  })
  // Keep the tooltip inside the chart: right of the crosshair when it fits,
  // otherwise left of it, clamped to the chart's edges.
  const px = x(i)
  let left = px + 12 + TOOLTIP_W <= W.value ? px + 12 : px - 12 - TOOLTIP_W
  left = Math.max(0, Math.min(W.value - TOOLTIP_W, left))
  return { i, rows, left }
})

// ---- Actions ---------------------------------------------------------------

const showRounds = ref(false)

function playAgain() {
  const g = game.value
  sessionStore.startGame(g.template, g.players.map(p => ({ id: p.id, name: p.name })))
  router.push('/play')
}
</script>

<template>
  <div class="summary-view viz-root">
    <div v-if="!game" class="not-found">
      <p>That game couldn't be found.</p>
      <RouterLink to="/history">Back to history</RouterLink>
    </div>

    <template v-else>
      <header class="summary-header">
        <p class="eyebrow">Final results</p>
        <h1>{{ game.template.name }}</h1>
        <p class="meta">
          {{ roundCount }} {{ roundCount === 1 ? 'round' : 'rounds' }}
          <template v-if="formatDuration(game.startTime, game.endTime)">
            · {{ formatDuration(game.startTime, game.endTime) }}
          </template>
          · {{ isReverse ? 'Lowest score wins' : 'Highest score wins' }}
        </p>
      </header>

      <section class="winner-banner">
        <svg-icon type="mdi" :path="mdiTrophy" class="trophy" :size="40"></svg-icon>
        <div>
          <p class="winner-label">{{ winners.length > 1 ? "It's a tie!" : 'Winner' }}</p>
          <p class="winner-name">
            {{ winners.map(w => w.player.name).join(' & ') }}
            <span class="winner-score">{{ winners[0]?.total }}</span>
          </p>
        </div>
      </section>

      <section class="standings" aria-label="Final standings">
        <ol>
          <li v-for="row in standings" :key="row.seat" :class="{ first: row.rank === 1 }">
            <span class="rank">{{ ordinal(row.rank) }}</span>
            <div class="player-cell">
              <div class="player-line">
                <span class="swatch" :style="{ background: row.color }" aria-hidden="true"></span>
                <span class="name">{{ row.player.name }}</span>
                <span class="behind" v-if="row.rank !== 1">
                  {{ isReverse ? '+' : '−' }}{{ row.behind }}
                </span>
              </div>
              <div class="bar-track" aria-hidden="true">
                <span
                  v-if="standings.zero !== null"
                  class="bar-zero"
                  :style="{ left: standings.zero + '%' }"
                ></span>
                <span
                  class="bar"
                  :style="{ left: row.bar.left + '%', width: row.bar.width + '%', background: row.color }"
                ></span>
              </div>
              <p v-if="roundCount > 1" class="led">
                Led {{ row.led }} of {{ roundCount }} {{ roundCount === 1 ? 'round' : 'rounds' }}
              </p>
            </div>
            <span class="total">{{ row.total }}</span>
          </li>
        </ol>
      </section>

      <section class="chart-card" ref="chartCard">
        <h2>How the lead changed</h2>
        <p v-if="roundCount > 0" class="chart-sub">
          Points {{ isReverse ? 'better or worse than' : 'above or below' }} the table average after each round{{ isReverse ? ' (lower scores plot higher)' : '' }}.
          <strong>
            {{ leadChanges.length === 0 ? 'The lead never changed hands.' : `The lead changed ${leadChanges.length} ${leadChanges.length === 1 ? 'time' : 'times'}.` }}
          </strong>
        </p>
        <p v-if="roundCount === 0" class="empty">No rounds were scored.</p>
        <div v-else class="chart-wrap">
          <svg
            ref="svgEl"
            :viewBox="`0 0 ${W} ${H}`"
            :width="W"
            :height="H"
            class="chart"
            role="img"
            :aria-label="`Each player's score relative to the table average across ${roundCount} rounds`"
            @pointermove="onPointer"
            @pointerdown="onPointer"
            @pointerleave="clearHover"
          >
            <!-- grid + y axis -->
            <g class="grid">
              <line
                v-for="t in yScale.ticks"
                :key="`g${t}`"
                :x1="pad.left" :x2="pad.left + plotW"
                :y1="y(t)" :y2="y(t)"
                :class="{ zero: t === 0 }"
              />
            </g>
            <g class="axis-text">
              <text
                v-for="t in yScale.ticks"
                :key="`y${t}`"
                :x="pad.left - 8" :y="y(t)"
                text-anchor="end" dominant-baseline="middle"
              >{{ t === 0 ? 'avg' : signed(t) }}</text>
              <text
                v-for="i in xTicks"
                :key="`x${i}`"
                :x="x(i)" :y="H - pad.bottom + 18"
                text-anchor="middle"
              >{{ i }}</text>
              <text :x="pad.left + plotW / 2" :y="H - 2" text-anchor="middle" class="axis-title">Round</text>
            </g>

            <!-- crosshair -->
            <line
              v-if="tooltip"
              class="crosshair"
              :x1="x(tooltip.i)" :x2="x(tooltip.i)"
              :y1="pad.top" :y2="pad.top + plotH"
            />

            <!-- series -->
            <path
              v-for="line in lines"
              :key="line.seat"
              :d="line.d"
              class="series-line"
              :style="{ stroke: line.color }"
            />

            <!-- lead changes -->
            <g class="lead-marks">
              <circle
                v-for="c in leadChanges"
                :key="`lc${c.i}`"
                :cx="x(c.i)" :cy="y(relative[c.seat][c.i])" r="5"
                :style="{ fill: seriesVar(c.seat) }"
              />
            </g>

            <!-- hovered points -->
            <g v-if="tooltip">
              <circle
                v-for="row in tooltip.rows"
                :key="`p${row.seat}`"
                :cx="x(tooltip.i)" :cy="y(row.rel)" r="4.5"
                class="hover-dot"
                :style="{ fill: row.color }"
              />
            </g>

            <!-- direct labels -->
            <g v-if="directLabels" class="end-labels">
              <g v-for="l in endLabels" :key="`l${l.seat}`">
                <circle :cx="x(roundCount) + 8" :cy="l.y" r="4" :style="{ fill: l.color }" />
                <text :x="x(roundCount) + 16" :y="l.y" dominant-baseline="middle">{{ l.name }}</text>
              </g>
            </g>

            <!-- hit area -->
            <rect
              :x="pad.left - 10" :y="pad.top"
              :width="plotW + 20" :height="plotH"
              fill="transparent"
            />
          </svg>

          <div
            v-if="tooltip"
            class="tooltip"
            :style="{ left: tooltip.left + 'px', width: TOOLTIP_W + 'px' }"
          >
            <p class="tooltip-title">{{ tooltip.i === 0 ? 'Start' : `After round ${tooltip.i}` }}</p>
            <p v-for="row in tooltip.rows" :key="`t${row.seat}`" class="tooltip-row">
              <span class="swatch" :style="{ background: row.color }"></span>
              <span class="tooltip-name">{{ row.name }}</span>
              <span class="tooltip-value">{{ row.total }}</span>
              <span class="tooltip-note">{{ row.note }}</span>
            </p>
          </div>
        </div>

        <ul v-if="roundCount > 0" class="legend">
          <template v-if="!directLabels">
            <li v-for="line in lines" :key="`lg${line.seat}`">
              <span class="swatch" :style="{ background: line.color }"></span>{{ line.name }}
            </li>
          </template>
          <li v-if="leadChanges.length">
            <span class="swatch lead-key"></span>Took the lead
          </li>
        </ul>

        <button v-if="roundCount > 0" class="link-button" @click="showRounds = !showRounds">
          {{ showRounds ? 'Hide' : 'Show' }} round-by-round scores
        </button>
        <div v-if="showRounds" class="rounds-table-wrap">
          <table class="rounds-table">
            <thead>
              <tr>
                <th>#</th>
                <th v-for="p in game.players" :key="p.id">{{ p.name }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(round, rIdx) in playedRounds" :key="rIdx">
                <td>{{ rIdx + 1 }}</td>
                <td v-for="(score, seat) in round" :key="seat">{{ score ?? '–' }}</td>
              </tr>
            </tbody>
            <tfoot>
              <tr>
                <td>Σ</td>
                <td v-for="(total, seat) in finalTotals" :key="seat">{{ total }}</td>
              </tr>
            </tfoot>
          </table>
        </div>
      </section>

      <div class="actions">
        <button class="secondary" @click="playAgain">
          <svg-icon type="mdi" :path="mdiReplay"></svg-icon>
          Play again
        </button>
        <button @click="router.push('/')">
          <svg-icon type="mdi" :path="mdiHome"></svg-icon>
          Done
        </button>
      </div>
    </template>
  </div>
</template>

<style scoped>
.viz-root {
  --surface-1: #ffffff;
  --text-primary: #191919;
  --text-secondary: #666666;
  --gridline: #e7e7e7;
  --baseline: #c2c2c2;
  --series-1: #257de0;
  --series-2: #f47230;
  --series-3: #00b894;
  --series-4: #f2a600;
  --series-5: #ee7fac;
  --series-6: #008a17;
  --series-7: #6a4ce2;
  --series-8: #ec4647;
  --series-other: #9a9a9a;
}

@media (prefers-color-scheme: dark) {
  .viz-root {
    --surface-1: #191919;
    --text-primary: #efefef;
    --text-secondary: #9c9c9c;
    --gridline: #303030;
    --baseline: #474747;
    --series-1: #338ced;
    --series-2: #e76624;
    --series-3: #00a888;
    --series-4: #d28e05;
    --series-5: #e24d8b;
    --series-6: #0aac23;
    --series-7: #9887ef;
    --series-8: #eb6263;
    --series-other: #6c6c6c;
  }
  .standings .first .rank,
  .summary-header .eyebrow {
    color: var(--color-accent);
  }
}

.summary-view {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.summary-header h1 {
  margin: 0;
  font-size: 2rem;
  line-height: 1.15;
}

.eyebrow {
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-primary);
}

.meta {
  margin: 0.25rem 0 0;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.winner-banner {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.25rem;
  border-radius: 12px;
  background: var(--color-dark);
  color: white;
}

.trophy {
  color: var(--color-accent);
  flex-shrink: 0;
}

.winner-label {
  margin: 0;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  opacity: 0.8;
}

.winner-name {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 700;
  line-height: 1.2;
}

.winner-score {
  margin-left: 0.4rem;
  font-weight: 400;
  opacity: 0.8;
}

.standings ol {
  list-style: none;
  margin: 0;
  padding: 0;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  overflow: hidden;
}

.standings li {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--color-border);
  font-variant-numeric: tabular-nums;
}

.standings li:last-child {
  border-bottom: none;
}

.standings li.first {
  background: rgba(252, 159, 91, 0.12);
}

.rank {
  width: 2.25rem;
  flex-shrink: 0;
  font-weight: 700;
  color: var(--text-secondary);
}

.first .rank {
  color: var(--color-primary);
}

.swatch {
  display: inline-block;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.player-cell {
  flex: 1;
  min-width: 0;
}

.player-line {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.bar-track {
  position: relative;
  height: 8px;
  margin-top: 0.4rem;
  border-radius: 4px;
  background: var(--gridline);
  overflow: hidden;
}

.bar {
  position: absolute;
  top: 0;
  bottom: 0;
  border-radius: 4px;
}

.bar-zero {
  position: absolute;
  top: -2px;
  bottom: -2px;
  width: 2px;
  margin-left: -1px;
  background: var(--text-secondary);
  z-index: 1;
}

.led {
  margin: 0.3rem 0 0;
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.name {
  flex: 1;
  font-weight: 500;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.behind {
  font-variant-numeric: tabular-nums;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.total {
  line-height: 1.2;
  min-width: 3rem;
  text-align: right;
  font-size: 1.2rem;
  font-weight: 700;
}

.chart-card {
  padding: 1rem;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background: var(--surface-1);
  color: var(--text-primary);
}

.chart-card h2 {
  margin: 0 0 0.5rem;
  font-size: 1.1rem;
}

.chart-sub {
  margin: 0 0 0.75rem;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.chart-sub strong {
  color: var(--text-primary);
  font-weight: 600;
}

.lead-marks circle {
  stroke: var(--text-primary);
  stroke-width: 2;
}

.lead-key {
  background: transparent;
  border: 2px solid var(--text-primary);
  box-sizing: border-box;
}

.tooltip-note {
  min-width: 4.5rem;
  text-align: right;
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.empty {
  color: var(--text-secondary);
}

.chart-wrap {
  position: relative;
}

.chart {
  display: block;
  width: 100%;
  height: auto;
  touch-action: pan-y;
  user-select: none;
}

.grid line {
  stroke: var(--gridline);
  stroke-width: 1;
}

.grid line.zero {
  stroke: var(--baseline);
}

.axis-text text {
  fill: var(--text-secondary);
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}

.axis-title {
  font-size: 12px;
}

.series-line {
  fill: none;
  stroke-width: 2;
  stroke-linejoin: round;
  stroke-linecap: round;
}

.crosshair {
  stroke: var(--baseline);
  stroke-width: 1;
}

.hover-dot {
  stroke: var(--surface-1);
  stroke-width: 2;
}

.end-labels text {
  fill: var(--text-primary);
  font-size: 13px;
}

.tooltip {
  position: absolute;
  top: 0;
  pointer-events: none;
  box-sizing: border-box;
  padding: 0.5rem 0.65rem;
  border-radius: 8px;
  background: var(--surface-1);
  color: var(--text-primary);
  border: 1px solid var(--color-border);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
  font-size: 0.85rem;
  z-index: 2;
}

.tooltip p {
  margin: 0;
}

.tooltip-title {
  color: var(--text-secondary);
  margin-bottom: 0.25rem !important;
}

.tooltip-row {
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.tooltip-name {
  flex: 1;
}

.tooltip-value {
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  list-style: none;
  margin: 0.5rem 0 0;
  padding: 0;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.legend li {
  display: flex;
  align-items: center;
  gap: 0.35rem;
}

.link-button {
  margin-top: 0.75rem;
  padding: 0;
  background: none;
  border: none;
  color: var(--color-secondary);
  font-size: 0.9rem;
}

.rounds-table-wrap {
  margin-top: 0.5rem;
  overflow-x: auto;
}

.rounds-table {
  width: 100%;
  border-collapse: collapse;
  font-variant-numeric: tabular-nums;
  font-size: 0.9rem;
}

.rounds-table th,
.rounds-table td {
  padding: 0.35rem 0.5rem;
  border-bottom: 1px solid var(--gridline);
  text-align: center;
}

.rounds-table tfoot td {
  font-weight: 700;
  border-bottom: none;
}

.actions {
  display: flex;
  gap: 0.75rem;
}

.actions button {
  flex: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.85rem;
  font-size: 1.05rem;
}

.not-found {
  text-align: center;
  padding: 3rem 1rem;
}
</style>
