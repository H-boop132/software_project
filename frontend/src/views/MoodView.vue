<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { ArrowRight } from '@element-plus/icons-vue'
import { getMoodSummary } from '@/api/ripples'
import type { MoodOut } from '@/api/types'

const moods = ref<MoodOut[]>([])
const loading = ref(true)
const failed = ref(false)
const selectedCode = ref<string>()
const hoveredCode = ref<string>()
const focusedCode = ref<string>()
const number = new Intl.NumberFormat('zh-CN')
const palette: Record<string, { tone: string; fill: string; wash: string }> = {
  think: { tone: '#477e70', fill: '#a6d2bd', wash: '#edf6f0' },
  calm: { tone: '#487b98', fill: '#a9cfe0', wash: '#edf5fa' },
  joy: { tone: '#9b6a39', fill: '#efc88d', wash: '#fff5e6' },
  anger: { tone: '#ac655d', fill: '#e6afa3', wash: '#fbefeb' },
  fear: { tone: '#7f6f9c', fill: '#c9bce0', wash: '#f3eff9' },
  sorrow: { tone: '#647ca5', fill: '#b5c7e5', wash: '#eef2fa' },
}

const readings = computed(() => moods.value.filter(item => item.count > 0).map(item => ({
  ...item, ...(palette[item.code] ?? { tone: '#637e8a', fill: '#b9cdd6', wash: '#eff5f7' }),
})))
let mapElement: HTMLElement | undefined
const mapWidth = ref(900)
let mapObserver: ResizeObserver | undefined
const blob = 'M100 12C133 5 153 22 170 46C191 67 194 98 180 126C171 153 146 178 118 184C87 196 55 177 35 157C10 138 7 107 17 80C22 50 44 19 73 16C82 14 91 14 100 12Z'
const total = computed(() => readings.value.reduce((sum, item) => sum + item.count, 0))
const selected = computed(() => readings.value.find(item => item.code === selectedCode.value) ?? readings.value[0])
const current = computed(() => readings.value.find(item => item.code === (hoveredCode.value ?? focusedCode.value)) ?? selected.value)
const islands = computed(() => {
  const mobile = mapWidth.value < 600
  const width = mobile ? 420 : 900
  const height = mobile ? 600 : 470
  const anchors = mobile ? [[105,105],[303,135],[150,310],[325,335],[85,492],[285,510]] : [[215,145],[525,132],[410,335],[725,230],[155,360],[720,385]]
  const unit = Math.min(mobile ? 140 : 230, (mobile ? 160 : 195) / Math.sqrt(Math.max(...readings.value.map(item => item.count / total.value), 1e-6)))
  const nodes = readings.value.map((item, index) => {
    const radius = unit * Math.sqrt(item.count / total.value)
    const anchor = anchors[index % anchors.length]
    return { ...item, radius, hit: Math.max(radius, mobile ? 32 : 38), x: anchor[0], y: anchor[1], rotation: index * 37 - 18, index }
  })
  if (nodes.length === 1) { nodes[0].x = width / 2; nodes[0].y = height / 2 }
  // Pack deterministic circles; identical island silhouettes preserve area ratios.
  for (let step = 0; step < 150; step++) {
    nodes.forEach((a, index) => {
      for (const b of nodes.slice(index + 1)) {
        const dx = b.x - a.x || .01
        const dy = b.y - a.y || .01
        const distance = Math.hypot(dx, dy)
        const gap = a.hit + b.hit + (mobile ? 14 : 22)
        if (distance < gap) {
          const push = (gap - distance) / 2
          a.x -= dx / distance * push; a.y -= dy / distance * push
          b.x += dx / distance * push; b.y += dy / distance * push
        }
      }
      a.x = Math.max(a.hit + 16, Math.min(width - a.hit - 16, a.x))
      a.y = Math.max(a.hit + 18, Math.min(height - a.hit - 18, a.y))
    })
  }
  return { width, height, nodes }
})

function observeMap(element: unknown) {
  if (element === mapElement) return
  mapObserver?.disconnect()
  mapElement = element instanceof HTMLElement ? element : undefined
  if (!mapElement) return
  mapWidth.value = mapElement.clientWidth
  mapObserver = new ResizeObserver(entries => { mapWidth.value = entries[0].contentRect.width })
  mapObserver.observe(mapElement)
}
onBeforeUnmount(() => mapObserver?.disconnect())

function preview(event: PointerEvent, code: string) {
  if (event.pointerType === 'mouse') hoveredCode.value = code
}

async function loadMoods() {
  loading.value = true
  failed.value = false
  try {
    moods.value = await getMoodSummary()
  } catch {
    failed.value = true
  } finally {
    loading.value = false
  }
}

onMounted(loadMoods)
</script>

<template>
  <div class="mood-page">
    <header class="page-heading">
      <div>
        <h1>情绪气象</h1>
        <p>统计全部当前公开微澜的情绪标签，包含历史内容。</p>
      </div>
      <div v-if="!loading && !failed && total" class="sample">
        <strong>{{ number.format(total) }}</strong>
        <span>条微澜参与统计</span>
      </div>
    </header>

    <p v-if="loading" class="page-state" role="status">正在汇总情绪…</p>
    <p v-else-if="failed" class="page-state">情绪数据加载失败。 <button type="button" @click="loadMoods">重试</button></p>
    <p v-else-if="!current" class="page-state">暂无带情绪标签的公开微澜。</p>
    <template v-else>
      <section class="mood-chart" aria-labelledby="distribution-title">
        <div class="chart-heading"><div><p class="map-eyebrow">THE EMOTIONAL ARCHIPELAGO</p><h2 id="distribution-title">此刻，我们的情绪群岛</h2></div><span>不同的感受，在这里相遇。</span></div>
        <div :ref="observeMap" class="island-map" :style="{ aspectRatio: islands.width + ' / ' + islands.height }" role="group" aria-label="选择情绪查看占比详情" @pointerleave="hoveredCode = undefined">
          <svg class="ocean-lines" viewBox="0 0 900 470" preserveAspectRatio="none" fill="none" aria-hidden="true"><path d="M-20 255C160 90 230 450 485 235S760 130 930 285"/><path d="M-20 270C160 105 230 465 485 250S760 145 930 300"/><path d="M-20 285C160 120 230 480 485 265S760 160 930 315"/></svg>
          <span class="map-caption" aria-hidden="true">情绪随浪而来，也各自成岛。</span>
          <button v-for="item in islands.nodes" :key="item.code" type="button" class="island"
            :class="{ 'is-current': item.code === current.code }"
            :style="{ '--tone': item.tone, '--fill': item.fill, '--wash': item.wash, left: (item.x / islands.width * 100) + '%', top: (item.y / islands.height * 100) + '%', width: (item.hit * 2 / islands.width * 100) + '%', '--shape': (item.radius / item.hit * 100) + '%', '--delay': (-item.index * 1.3) + 's' }"
            :aria-pressed="item.code === selected?.code" :aria-label="item.name + '，' + item.percent + '%'"
            @pointerenter="preview($event, item.code)" @focus="focusedCode = item.code" @blur="focusedCode = undefined"
            @click="selectedCode = item.code">
            <svg class="island-shape" viewBox="0 0 200 200" fill="none" aria-hidden="true">
              <g :transform="'rotate(' + item.rotation + ' 100 100)'">
                <path class="shore-halo" :d="blob" transform="translate(100 100) scale(1.15) translate(-100 -100)"/>
                <path class="island-land" :d="blob"/>
                <path v-for="level in [.8,.6,.4]" :key="level" class="contour" :d="blob" :transform="'translate(100 100) scale(' + level + ') translate(-100 -100)'"/>
                <path class="selected-shore" :d="blob" transform="translate(100 100) scale(1.06) translate(-100 -100)"/>
              </g>
            </svg>
            <span class="island-copy"><strong>{{ item.name }}</strong><span>{{ item.percent }}<small>%</small></span></span>
          </button>
          <span class="map-compass" aria-hidden="true">↑<small>感受的方向</small></span>
        </div>
        <div class="map-key"><span><i></i>岛屿面积对应情绪占比</span><span>轻触岛屿，查看与浏览对应微澜 <ArrowRight aria-hidden="true"/></span></div>
      </section>

      <div class="mood-layout">
        <details class="mood-table" aria-label="情绪明细">
          <summary>查看完整情绪数据 <span aria-hidden="true">＋</span></summary>
          <div class="table-head" aria-hidden="true"><span>情绪</span><span>微澜数</span><span>占比</span></div>
          <ul class="mood-list" @pointerleave="hoveredCode = undefined">
            <li v-for="item in readings" :key="item.code" class="mood-row">
              <button type="button" class="mood-item" :class="{ 'is-current': item.code === current.code }"
                :style="{ '--tone': item.tone, '--wash': item.wash }" :aria-pressed="item.code === selected?.code"
                :aria-label="item.name + '，' + item.count + ' 条微澜，占比 ' + item.percent + '%'"
                @pointerenter="preview($event, item.code)" @focus="focusedCode = item.code" @blur="focusedCode = undefined"
                @click="selectedCode = item.code">
                <span class="mood-name"><i aria-hidden="true"></i>{{ item.name }}</span>
                <span>{{ number.format(item.count) }}</span>
                <strong>{{ item.percent }}%</strong>
              </button>
            </li>
          </ul>
        </details>

        <aside class="mood-detail" :style="{ '--tone': current.tone, '--wash': current.wash }" aria-label="当前情绪详情">
          <div class="detail-name"><i aria-hidden="true"></i><h2>{{ current.name }}</h2></div>
          <div :key="current.code" class="detail-value">
            <strong>{{ current.percent }}<small>%</small></strong>
            <span>{{ number.format(current.count) }} / {{ number.format(total) }} 条微澜</span>
          </div>
          <router-link :to="{ name: 'explore', query: { mood: current.code } }">浏览「{{ current.name }}」微澜 <ArrowRight aria-hidden="true" /></router-link>
        </aside>
      </div>
    </template>
  </div>
</template>

<style scoped>
.mood-page { --rule: #dce6eb; --accent: #34718e; padding-top: 8px; }
.page-heading { display: flex; justify-content: space-between; align-items: end; flex-wrap: wrap; gap: 14px 24px; padding: 8px 0 22px; border-bottom: 1px solid var(--wl-border); }
.page-heading h1 { margin: 0; font-size: 25px; line-height: 1.3; font-weight: 650; }
.page-heading p { margin: 8px 0 0; color: var(--wl-muted); font-size: 12px; line-height: 1.7; }
.sample { display: flex; gap: 7px; align-items: baseline; color: var(--wl-muted); border-radius: 20px; padding: 9px 13px; background: #e9f1f5; font-size: 11px; }
.sample strong { color: var(--wl-ink); font-size: 21px; font-weight: 550; font-variant-numeric: tabular-nums; }

.mood-chart { padding: 23px 0 0; }
.chart-heading { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: end; gap: 8px; }
.chart-heading h2 { margin: 0; font-size: 20px; font-weight: 550; letter-spacing: -.02em; }
.map-eyebrow { margin: 0 0 7px; color: #7e9ca8; letter-spacing: .16em; font-size: 8px; }
.chart-heading > span { font-size: 11px; color: #7a909c; }
.island-map { position: relative; isolation: isolate; margin-top: 5px; min-width: 0; background: radial-gradient(ellipse at 42% 48%,#e6f2f5a0,transparent 65%); }
.ocean-lines { position: absolute; inset: 0; width: 100%; height: 100%; stroke: #bbd5dc; stroke-width: .8; opacity: .5; pointer-events: none; z-index: -1; }
.ocean-lines path:nth-child(2) { opacity: .6; }.ocean-lines path:nth-child(3) { opacity: .3; }
.map-caption { position: absolute; top: 18px; right: 3%; font-size: 9px; color: #829da9; letter-spacing: .06em; }
.map-compass { position: absolute; right: 2%; bottom: 5%; color: #7393a3; display: grid; justify-items: center; gap: 5px; font-size: 25px; font-weight: 200; }
.map-compass small { font-size: 8px; letter-spacing: .1em; }
.island { position: absolute; transform: translate(-50%,-50%); aspect-ratio: 1; border: 0; background: transparent; padding: 0; color: #294c58; cursor: pointer; container-type: inline-size; -webkit-tap-highlight-color: transparent; }
.island-shape { width: var(--shape); height: var(--shape); position: absolute; left: 50%; top: 50%; translate: -50% -50%; overflow: visible; animation: island-float 7s ease-in-out infinite; animation-delay: var(--delay); transition: filter .3s; pointer-events: none; }
.island-land { fill: var(--fill); fill-opacity: .86; stroke: var(--tone); stroke-opacity: .3; stroke-width: .7; }
.shore-halo { fill: var(--fill); opacity: .14; }
.contour { stroke: var(--tone); stroke-width: .8; opacity: .22; }
.selected-shore { stroke: var(--tone); stroke-width: 1; stroke-dasharray: 3 5; opacity: 0; transition: opacity .25s; }
.island.is-current .selected-shore { opacity: .65; animation: shoreline 35s linear infinite; }
.island.is-current .island-shape { filter: drop-shadow(0 6px 12px #466d7b18); }
.island-copy { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 4px; pointer-events: none; }
.island-copy strong { font: 550 clamp(11px,14cqw,24px)/1.3 'PingFang SC','Microsoft YaHei',sans-serif; letter-spacing: .04em; }
.island-copy > span { font: 450 clamp(12px,17cqw,30px)/1.15 'Segoe UI',sans-serif; font-variant-numeric: tabular-nums; letter-spacing: -.04em; }
.island-copy small { font-size: .5em; margin-left: 2px; }
.island:focus-visible { outline: 2px solid var(--tone); outline-offset: 5px; border-radius: 40%; }
@keyframes island-float { 0%,100% { transform: translateY(-2px); } 50% { transform: translateY(3px); } }
@keyframes shoreline { to { stroke-dashoffset: -80; } }
.map-key { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 9px 15px; color: #6d8b9a; font-size: 10px; border-bottom: 1px solid var(--rule); padding-bottom: 18px; }
.map-key > span { display: inline-flex; align-items: center; gap: 6px; }.map-key i { width: 7px; height: 7px; border-radius: 45%; background: #a8c7d2; }.map-key svg { width: 12px; height: 12px; }
.mood-table { border: 1px solid var(--rule); border-radius: 16px; background: #ffffff65; padding: 18px 20px; }
.mood-table summary { display: flex; align-items: center; justify-content: space-between; list-style: none; font-size: 12px; color: #54778b; cursor: pointer; }
.mood-table summary::-webkit-details-marker { display: none; }.mood-table summary > span { font-size: 17px; font-weight: 300; transition: rotate .2s; }.mood-table[open] summary { margin-bottom: 18px; }.mood-table[open] summary > span { rotate: 45deg; }
.mood-layout { display: grid; grid-template-columns: minmax(0,1fr) minmax(240px,30%); gap: 25px; align-items: start; margin-top: 23px; }
.table-head, .mood-item { display: grid; grid-template-columns: minmax(80px,1fr) minmax(48px,20%) minmax(60px,24%); align-items: center; text-align: right; padding-inline: 16px; }
.table-head { padding-block: 0 11px; color: var(--wl-muted); font-size: 11px; }
.table-head span:first-child { text-align: left; }
.mood-list { list-style: none; padding: 0; margin: 0; display: grid; gap: 4px; }
.mood-item { width: 100%; min-height: 50px; border: 0; border-radius: 12px; background: transparent; color: var(--wl-ink); cursor: pointer; font: inherit; font-size: 13px; font-variant-numeric: tabular-nums; transition: background .2s; }
.mood-item.is-current { background: var(--wash); }
.mood-name, .detail-name { display: flex; align-items: center; text-align: left; gap: 8px; }
.mood-name { font-weight: 550; }
.mood-name i, .detail-name i { flex: 0 0 8px; width: 8px; height: 8px; background: var(--tone); border-radius: 50%; }
.mood-item strong { font-weight: 600; }
.mood-detail { position: relative; border: 1px solid var(--wl-border); border-radius: 17px; background: linear-gradient(145deg,var(--wash),#ffffff 75%); padding: 23px; transition: background .25s; }
.detail-name h2 { margin: 0; font-size: 19px; font-weight: 600; }
.detail-value { display: grid; gap: 9px; margin: 15px 0 22px; animation: value-in .2s ease-out; }
@keyframes value-in { from { opacity: .6; transform: translateY(3px); } }
.detail-value strong { color: var(--wl-ink); font-size: 40px; font-weight: 550; line-height: 1; letter-spacing: -.04em; font-variant-numeric: tabular-nums; }
.detail-value small { font-size: .5em; margin-left: 3px; color: #788e9b; }
.detail-value > span { color: var(--wl-muted); font-size: 12px; }
.mood-detail a { display: inline-flex; gap: 6px; align-items: center; color: var(--accent); font-size: 12px; font-weight: 550; text-decoration: none; }
.mood-detail a svg { width: 15px; height: 15px; transition: transform .2s; }
.mood-detail a:hover svg { transform: translateX(3px); }
.page-state { padding-block: 26px; color: var(--wl-muted); }
.page-state button { font: inherit; cursor: pointer; }
:is(.mood-item,a):focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

@media (max-width: 630px) { .page-heading { align-items: start; } .mood-layout { grid-template-columns: minmax(0,1fr); } .mood-detail { grid-row: 1; padding: 20px; } .chart-heading h2 { font-size: 19px; } .chart-heading > span { font-size: 10px; } .map-caption { top: 8px; right: 0; font-size: 8px; } .map-compass { display: none; } .island-copy { gap: 2px; } .island-copy strong { font-size: clamp(11px,14cqw,18px); } .island-copy > span { font-size: clamp(12px,17cqw,22px); } .map-key { font-size: 9px; } }
@media (prefers-reduced-motion: reduce) { .mood-page *, .mood-page *::after { animation: none; transition: none; } }
</style>
