<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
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
const chartMax = computed(() => Math.max(10, Math.ceil(Math.max(0, ...readings.value.map(item => item.percent)) / 10) * 10))
const total = computed(() => readings.value.reduce((sum, item) => sum + item.count, 0))
const selected = computed(() => readings.value.find(item => item.code === selectedCode.value) ?? readings.value[0])
const current = computed(() => readings.value.find(item => item.code === (hoveredCode.value ?? focusedCode.value)) ?? selected.value)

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
        <div class="chart-heading"><h2 id="distribution-title">情绪占比</h2><span>点击一种情绪，看看大家的感受</span></div>
        <div class="chart-body">
        <div class="chart-axis" aria-hidden="true"><span>{{ chartMax }}%</span><span>0</span></div>
        <div class="distribution" role="group" aria-label="选择情绪查看占比详情" @pointerleave="hoveredCode = undefined">
          <button v-for="item in readings" :key="item.code" type="button" class="segment"
            :class="{ 'is-current': item.code === current.code }"
            :style="{ '--tone': item.tone, '--fill': item.fill, '--wash': item.wash, '--level': (item.percent / chartMax * 100) + '%' }"
            :aria-pressed="item.code === selected?.code" :aria-label="item.name + '，' + item.percent + '%'"
            @pointerenter="preview($event, item.code)" @focus="focusedCode = item.code" @blur="focusedCode = undefined"
            @click="selectedCode = item.code">
            <span class="column-plot"><span class="column-percent">{{ item.percent }}<small>%</small></span><span class="column-fill"><i></i></span></span>
            <span class="column-name"><i></i>{{ item.name }}</span>
          </button>
        </div>
        </div>
      </section>

      <div class="mood-layout">
        <section class="mood-table" aria-label="情绪明细">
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
        </section>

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
.mood-chart { padding: 25px 0 23px; border-bottom: 1px solid var(--rule); }
.chart-heading { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 28px; }
.chart-heading h2 { margin: 0; font-size: 16px; font-weight: 550; }
.chart-heading > span { font-size: 11px; color: #7a909c; }
.chart-body { display: grid; grid-template-columns: 32px minmax(0,1fr); gap: 12px; }
.chart-axis { height: 154px; display: flex; flex-direction: column; justify-content: space-between; margin-top: 20px; padding-bottom: 1px; color: #8a9ca7; font-size: 10px; font-variant-numeric: tabular-nums; }
.distribution { display: grid; grid-template-columns: repeat(6,minmax(0,1fr)); gap: clamp(9px,2vw,25px); }
.segment { position: relative; min-width: 0; border: 0; background: none; padding: 20px 8px 8px; border-radius: 14px; cursor: pointer; color: var(--wl-ink); font: inherit; transition: background .25s; }
.segment:hover, .segment:focus-visible { background: var(--wash); }
.column-plot { height: 154px; position: relative; display: block; border-bottom: 1px solid #cedee5; }
.column-fill { position: absolute; bottom: 0; left: 50%; translate: -50% 0; display: block; height: var(--level); width: min(100%,66px); border-radius: 14px 14px 3px 3px; background: var(--fill); overflow: hidden; transform-origin: bottom; animation: column-in .65s cubic-bezier(.2,.75,.3,1) both; }
.column-fill i { position: absolute; inset: 6px 7px auto; height: 5px; border-radius: 50%; background: #ffffff65; }
.column-percent { position: absolute; left: 0; right: 0; bottom: calc(var(--level) + 8px); font-size: 15px; line-height: 1.3; font-weight: 550; font-variant-numeric: tabular-nums; color: #526b78; z-index: 1; transition: color .2s; }
.column-percent small { font-size: 10px; font-weight: 400; margin-left: 1px; }
.column-name { display: flex; align-items: center; justify-content: center; gap: 6px; font-size: 12px; margin-top: 13px; }
.column-name i { width: 6px; height: 6px; border-radius: 50%; background: var(--tone); }
.segment.is-current .column-percent { color: var(--tone); font-weight: 700; }
.segment.is-current .column-name { color: var(--tone); font-weight: 650; }
.segment.is-current .column-fill { box-shadow: inset 0 0 0 1px var(--tone); }
@keyframes column-in { from { transform: scaleY(0); } to { transform: scaleY(1); } }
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
:is(.mood-item,.segment,a):focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
@media (max-width: 630px) { .page-heading { align-items: start; } .mood-layout { grid-template-columns: minmax(0,1fr); } .mood-detail { padding: 20px; } .distribution { gap: 4px; } .segment { padding-inline: 3px; } .column-name { font-size: 11px; gap: 3px; } .column-percent { font-size: 12px; } .chart-body { gap: 4px; grid-template-columns: 25px minmax(0,1fr); } .column-fill { border-radius: 10px 10px 2px 2px; } }
@media (prefers-reduced-motion: reduce) { .mood-page *, .mood-page *::after { animation: none; transition: none; } }
</style>
