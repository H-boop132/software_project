<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { ArrowRight, RefreshRight } from '@element-plus/icons-vue'
import { getHotTides } from '@/api/ripples'
import type { TideOut } from '@/api/types'

const tides = ref<TideOut[]>([])
const loading = ref(true)
const failed = ref(false)
const selectedId = ref<number>()
const leading = computed(() => tides.value[0])
const updatedAt = ref('')
const totals = computed(() => tides.value.reduce((sum, item) => ({ posts: sum.posts + item.ripple_count, echoes: sum.echoes + item.echo_count }), { posts: 0, echoes: 0 }))
const selected = computed(() => tides.value.find(item => item.topic.id === selectedId.value) ?? tides.value[0])
const maxHeat = computed(() => Math.max(1, ...tides.value.map(item => item.heat)))
const activity = computed(() => selected.value ? [
  { label: '近 24 小时', score: selected.value.recent_activity },
  { label: '前 24 小时', score: selected.value.previous_activity },
] : [])
const maxActivity = computed(() => Math.max(1, ...activity.value.map(item => item.score)))
const trendLabels: Record<string, string> = { '↑': '上升', '↓': '回落', '→': '平稳' }
const number = new Intl.NumberFormat('zh-CN')

async function loadTides() {
  loading.value = true
  failed.value = false
  try {
    tides.value = await getHotTides()
    updatedAt.value = new Intl.DateTimeFormat('zh-CN', { hour: '2-digit', minute: '2-digit', hour12: false }).format(new Date())
  } catch {
    failed.value = true
  } finally {
    loading.value = false
  }
}

onMounted(loadTides)
</script>

<template>
  <div class="tide-page">
    <header class="page-heading">
      <div class="heading-body">
        <div><h1>话题潮汐榜</h1><p class="intro">发现此刻的热门讨论。</p></div>
        <span class="heading-note">MICRORIPPLE / DISCOVER</span>
      </div>
    </header>

    <p v-if="loading" class="page-state" role="status">正在读取话题热度…</p>
    <p v-else-if="failed" class="page-state">话题热度加载失败。 <button type="button" @click="loadTides">重试</button></p>
    <p v-else-if="!selected" class="page-state">暂无话题</p>
    <template v-else>
    <section v-if="leading" class="leading-topic" aria-label="当前热度第一的话题">
      <div class="tide-art" aria-hidden="true"><svg viewBox="0 0 480 210" fill="none"><path class="flow flow-back" d="M-30 160C80 200 80 0 220 70S350 230 510 85"/><path class="flow flow-middle" d="M-30 185C80 225 80 25 220 95S350 255 510 110"/><path class="flow flow-front" d="M-30 210C80 250 80 50 220 120S350 280 510 135"/></svg></div>
      <div class="leading-copy"><p class="leading-label"><span>01</span> 当前热度第一</p><router-link :to="{ name: 'topic', params: { id: leading.topic.id } }" class="leading-name">{{ leading.topic.name }}</router-link><p class="leading-description">{{ leading.topic.description }}</p></div>
      <div class="leading-action"><p><strong>{{ number.format(leading.heat) }}</strong> 热度 <span>·</span> {{ leading.echo_count }} 条回声</p><router-link :to="{ name: 'topic', params: { id: leading.topic.id } }" class="leading-link">去看看大家在聊什么 <ArrowRight aria-hidden="true"/></router-link></div>
    </section>
    <div class="observation-strip"><p><span class="live-dot"></span>话题观测中 <span>{{ updatedAt }} 更新</span></p><span><b>{{ number.format(totals.posts) }}</b> 条微澜 <i>/</i> <b>{{ number.format(totals.echoes) }}</b> 条回声</span><button type="button" @click="loadTides"><RefreshRight aria-hidden="true"/>刷新</button></div>
    <div class="tide-layout">
      <section aria-label="话题排名">
        <div class="section-heading"><h2>全部话题 <sup>{{ String(tides.length).padStart(2, '0') }}</sup></h2><span>按热度排序 · 选择话题查看详情</span></div>
        <ol class="tide-list">
          <li v-for="(item, index) in tides" :key="item.topic.id" class="tide-row" :style="{ '--order': index }"
            :class="{ 'is-selected': selected.topic.id === item.topic.id }">
            <button type="button" class="topic-select" :aria-pressed="selected.topic.id === item.topic.id"
              :aria-label="'第 ' + (index + 1) + ' 名，' + item.topic.name + '，热度 ' + item.heat + '，查看互动概况'"
              @click="selectedId = item.topic.id">
              <span class="rank">{{ String(index + 1).padStart(2, '0') }}</span>
              <span class="topic-copy">
                <strong><span class="hash">#</span> {{ item.topic.name }}</strong>
                <span v-if="item.topic.description">{{ item.topic.description }}</span>
                <small>{{ item.ripple_count }} 条微澜 · {{ item.echo_count }} 条回声</small>
              </span>
              <span class="heat">
                <strong>{{ number.format(item.heat) }}</strong>
                <span class="heat-label">热度 {{ item.trend }}</span>
                <span class="heat-track" aria-hidden="true"><i :style="{ '--value': item.heat / maxHeat }"></i></span>
              </span>
            </button>
            <router-link class="topic-go" :to="{ name: 'topic', params: { id: item.topic.id } }" :aria-label="'进入话题 ' + item.topic.name">
              <ArrowRight aria-hidden="true" />
            </router-link>
          </li>
        </ol>
        <p class="ranking-footnote">热度随时间回落，每一次回应都让话题重新涨潮。</p>
      </section>

      <aside class="observation-column" aria-label="所选话题互动概况">
      <section class="topic-detail">
        <header>
          <p class="detail-label">话题详情 <span>排名 {{ String(tides.findIndex(item => item.topic.id === selected.topic.id) + 1).padStart(2, '0') }}</span></p>
          <h2 :key="selected.topic.id">{{ selected.topic.name }}</h2>
          <p class="detail-description">{{ selected.topic.description }}</p>
          <div class="detail-heat"><strong>{{ number.format(selected.heat) }}</strong><span>当前热度</span></div>
          <span class="trend" :data-trend="selected.trend">{{ selected.trend }} {{ trendLabels[selected.trend] }}</span>
        </header>
        <dl class="topic-totals">
          <div><dt>微澜</dt><dd>{{ number.format(selected.ripple_count) }}</dd></div>
          <div><dt>回声</dt><dd>{{ number.format(selected.echo_count) }}</dd></div>
        </dl>
        <h3>互动的涨落 <small>互动分</small></h3>
        <div class="activity" v-for="(item, index) in activity" :key="item.label">
          <div><span>{{ item.label }}</span><strong>{{ number.format(item.score) }}</strong></div>
          <div class="activity-track" aria-hidden="true">
            <i :class="{ previous: index === 1 }" :style="{ transform: 'scaleX(' + item.score / maxActivity + ')' }"></i>
          </div>
        </div>
        <p v-if="activity.every(item => item.score === 0)" class="quiet-note">这两天还很安静，去留下第一个回应吧。</p>
        <router-link class="detail-link" :to="{ name: 'topic', params: { id: selected.topic.id } }">加入这个话题 <ArrowRight aria-hidden="true" /></router-link>
      </section>
      <details class="tide-method"><summary>读懂潮汐 <span aria-hidden="true">＋</span></summary><p>微澜、回声和点赞分别贡献 10、5 和 2 分，贡献每 72 小时减半，再加上话题基础热度。</p><p>涨落比较近 24 小时与前 24 小时的互动分。</p></details>
      </aside>
    </div>
    </template>
    <div class="page-colophon"><span>每个想法，都有抵达的地方。</span><span>MICRORIPPLE · 潮汐</span></div>
  </div>
</template>

<style scoped>
.tide-page { --ink: #203c50; --muted: #697f8a; --blue: #347ca5; color: var(--ink); padding: 4px 0 0; }
.page-heading { position: relative; }



.heading-body { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 8px 0 22px; }

h1 { font-size: 25px; font-weight: 650; letter-spacing: -.025em; line-height: 1.4; margin: 0; }

.intro { color: var(--muted); font-size: 12px; margin: 6px 0 0; }
.tide-art { position: absolute; right: 10%; top: -20px; width: 380px; height: 200px; opacity: .17; pointer-events: none; z-index: -1; }
.tide-art svg { width: 100%; overflow: visible; }
.flow { stroke-linecap: round; stroke-width: 20px; transform-origin: center; animation: flowing 8s ease-in-out infinite alternate; }
.flow-back { stroke: #d8e8eb; }
.flow-middle { stroke: #a8ced9; animation-delay: -2s; }
.flow-front { stroke: #69a8bf; animation-delay: -4s; }



@keyframes flowing { from { transform: translateY(-5px) rotate(-2deg); } to { transform: translateY(5px) rotate(2deg); } }
@keyframes pulse { from { transform: scale(.7); opacity: .8; } to { transform: scale(1.6); opacity: 0; } }
.observation-strip { display: flex; flex-wrap: wrap; align-items: center; gap: 12px 22px; padding: 15px 0; border-block: 1px solid #dce6e8; font-size: 11px; color: var(--muted); }
.observation-strip p { display: flex; align-items: center; gap: 6px; margin: 0 auto 0 0; }
.live-dot { background: #5e9c9a; width: 5px; height: 5px; border-radius: 50%; }
.observation-strip p > span:last-child { margin-left: 5px; color: #78909a; }
.observation-strip b { font-weight: 600; color: var(--ink); font-variant-numeric: tabular-nums; }
.observation-strip i { font-style: normal; margin: 0 10px; color: #c1ced2; }
.observation-strip button { display: flex; align-items: center; gap: 5px; background: none; border: 0; font: inherit; color: #49748a; cursor: pointer; padding: 4px; }
.observation-strip button svg { width: 14px; height: 14px; }
.tide-layout { display: grid; grid-template-columns: minmax(0,1fr) minmax(240px,30%); align-items: start; gap: 28px; margin-top: 22px; }
.tide-layout > section { min-width: 0; }
.observation-column { display: grid; gap: 14px; min-width: 0; }
.topic-detail { border: 1px solid #dce6e8; border-radius: 17px; background: #fafdfe; color: var(--ink); padding: 20px; }

.detail-label { display: flex; align-items: center; justify-content: space-between; color: var(--muted); font-size: 11px; margin: 0 0 18px; }
.detail-label span { font-size: 10px; color: #7893a1; }
.topic-detail h2 { font-size: 21px; font-weight: 600; line-height: 1.4; margin: 0; overflow-wrap: anywhere; animation: detail-in .3s ease-out; }
.detail-description { color: var(--muted); font-size: 11px; margin: 7px 0 0; line-height: 1.7; }
.detail-heat { display: flex; align-items: baseline; gap: 9px; margin: 15px 0 6px; }
.detail-heat > strong { font: 450 34px/1.2 'Segoe UI',sans-serif; letter-spacing: -.04em; font-variant-numeric: tabular-nums; }
.detail-heat > span { font-size: 10px; color: var(--muted); }
.trend { display: inline-block; font-size: 10px; padding: 4px 8px; border-radius: 20px; background: #eaf1f4; color: #507184; }
.trend[data-trend='↑'] { color: #357662; }
.trend[data-trend='↓'] { color: #927047; }
.topic-totals { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 17px 0; }
.topic-totals div { background: #eef4f6; border-radius: 10px; padding: 10px 12px; display: flex; flex-direction: column; gap: 5px; }
.topic-totals dt { font-size: 10px; color: var(--muted); }
.topic-totals dd { font: 450 20px/1.2 'Segoe UI',sans-serif; margin: 0; font-variant-numeric: tabular-nums; }
.topic-detail h3 { display: flex; align-items: center; justify-content: space-between; font-size: 12px; font-weight: 500; margin: 0 0 16px; }
.topic-detail h3 small { font-size: 9px; font-weight: 400; color: var(--muted); }
.activity { margin-bottom: 14px; }
.activity > div:first-child { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 7px; color: var(--muted); font-size: 10px; }
.activity strong { font-size: 12px; color: var(--ink); font-variant-numeric: tabular-nums; }
.activity-track { height: 5px; background: #e5eef2; border-radius: 6px; overflow: hidden; }
.activity-track i { display: block; height: 100%; background: #89c5d8; border-radius: 6px; transform-origin: left; transition: transform .5s ease; }
.activity-track i.previous { background: #67899d; }
.quiet-note { margin: 5px 0; font-size: 10px; color: var(--muted); line-height: 1.7; }
.detail-link { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 11px 0 0; border-top: 1px solid #dce6e8; color: #34718e; margin-top: 19px; text-decoration: none; font-size: 12px; font-weight: 500; transition: color .2s; }
.detail-link:hover { color: #1a4a64; }
.detail-link svg { width: 16px; height: 16px; }
.section-heading { display: flex; flex-wrap: wrap; align-items: baseline; gap: 7px; margin: 4px 0 15px; }
.section-heading h2 { margin: 0 auto 0 0; font-size: 18px; font-weight: 550; }
.section-heading sup { font-size: 10px; color: #7392a3; margin-left: 3px; }
.section-heading > span { color: var(--muted); font-size: 10px; }
.tide-list { padding: 0; margin: 0; list-style: none; display: grid; gap: 2px; }
.tide-row { display: grid; grid-template-columns: minmax(0,1fr) 35px; border-radius: 15px; position: relative; border-bottom: 1px solid #dce6e860; transition: background .25s, transform .25s; animation: row-in .45s both; animation-delay: calc(var(--order) * 60ms); }
.tide-row:hover { background: #eaf1f2; transform: translateX(3px); }
.tide-row.is-selected { background: #e1edf1; border-bottom-color: transparent; }
.topic-select { display: grid; grid-template-columns: 30px minmax(0,1fr) 64px; gap: 12px; align-items: center; padding: 14px 3px 14px 13px; min-height: 88px; border: 0; border-radius: 15px; background: none; font: inherit; color: inherit; text-align: left; cursor: pointer; }
.rank { font: 400 15px/1 'Segoe UI',sans-serif; color: #92a8b1; font-variant-numeric: tabular-nums; }
.is-selected .rank { color: #366e8c; }
.topic-copy { display: grid; gap: 6px; min-width: 0; }
.topic-copy strong { font-size: 18px; font-weight: 600; overflow-wrap: anywhere; }
.hash { font-weight: 400; color: #7ca3b3; margin-right: 2px; }
.topic-copy > span { font-size: 11px; color: var(--muted); overflow-wrap: anywhere; }
.topic-copy small { font-size: 11px; color: #718997; }
.heat { display: grid; gap: 5px; text-align: right; font-variant-numeric: tabular-nums; }
.heat strong { font: 550 23px/1.1 'Segoe UI',sans-serif; letter-spacing: -.04em; }
.heat-label { font-size: 9px; color: #6c8797; }
.heat-track { height: 3px; background: #ccdee4; border-radius: 3px; margin-top: 2px; overflow: hidden; }
.heat-track i { display: block; height: 100%; background: #69a5bc; transform: scaleX(var(--value)); transform-origin: left; animation: heat-in .6s ease-out; }
.topic-go { display: grid; place-items: center; color: #6a8f9f; }
.topic-go svg { width: 15px; height: 15px; transition: transform .2s; }
.topic-go:hover svg { transform: translateX(3px); }
.ranking-footnote { color: #7a929c; font-size: 10px; line-height: 1.8; margin: 18px 12px 0; }
.tide-method { background: #eaf0f1; border-radius: 13px; padding: 15px 18px; color: #5e7a8a; font-size: 11px; }
.tide-method summary { display: flex; justify-content: space-between; align-items: center; cursor: pointer; list-style: none; }
.tide-method summary::-webkit-details-marker { display: none; }
.tide-method summary span { font-size: 15px; transition: rotate .2s; }
.tide-method[open] summary span { rotate: 45deg; }
.tide-method p { font-size: 11px; line-height: 1.8; margin: 12px 0 0; }
.page-colophon { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; margin-top: 35px; padding-top: 17px; border-top: 1px solid #dce6e8; font-size: 10px; color: #7c929c; }
.page-state { min-height: 200px; padding-top: 30px; color: var(--muted); }
.page-state button { font: inherit; cursor: pointer; }
:is(button,a,summary):focus-visible { outline: 2px solid #5f9db8; outline-offset: 3px; }
@keyframes detail-in { from { opacity: .4; transform: translateY(5px); } } @keyframes row-in { from { opacity: 0; translate: 8px 0; } to { opacity: 1; translate: 0; } } @keyframes heat-in { from { transform: scaleX(0); } }

.heading-note { color: #8a9fa8; font-size: 9px; letter-spacing: .1em; }
.leading-topic { display: flex; align-items: center; justify-content: space-between; gap: 20px; position: relative; isolation: isolate; overflow: hidden; background: #203f56; color: #f0f7fa; border-radius: 20px; padding: 23px 30px; margin-bottom: 15px; }
.leading-label { display: flex; align-items: center; gap: 9px; font-size: 11px; color: #b0d0de; margin: 0 0 10px; }
.leading-label > span { font: 550 11px/1.2 'Segoe UI',sans-serif; border: 1px solid #a3cad04a; border-radius: 6px; padding: 4px 6px; }
.leading-name { font-size: clamp(25px,3vw,32px); font-weight: 650; letter-spacing: -.03em; color: #f0f7fa; text-decoration: none; line-height: 1.4; overflow-wrap: anywhere; }
.leading-name:hover { color: #b5e0ed; }
.leading-description { margin: 6px 0 0; color: #adc8d4; font-size: 12px; line-height: 1.6; }
.leading-action { flex-shrink: 0; text-align: right; }
.leading-action > p { margin: 0 0 12px; font-size: 11px; color: #b4cfdb; }
.leading-action strong { color: #e9f5f9; font-size: 18px; font-weight: 550; font-variant-numeric: tabular-nums; }
.leading-action p > span { margin: 0 7px; color: #7896a7; }
.leading-link { display: inline-flex; align-items: center; gap: 24px; padding: 11px 17px; background: #e3f0f4; color: #23485f; border-radius: 30px; text-decoration: none; font-size: 12px; font-weight: 600; transition: background .2s, transform .2s; }
.leading-link:hover { background: #fff; transform: translateY(-2px); }
.leading-link svg { width: 16px; height: 16px; }
@media (max-width: 760px) { .tide-layout { grid-template-columns: minmax(0,1fr) 230px; gap: 20px; } .topic-detail { padding: 17px; } .topic-select { grid-template-columns: 23px minmax(0,1fr) 55px; gap: 8px; padding-left: 9px; } .topic-copy strong { font-size: 16px; } }
@media (max-width: 620px) { .heading-body { padding-bottom: 18px; } h1 { font-size: 24px; } .heading-note { display: none; } .leading-topic { padding: 20px; align-items: start; flex-direction: column; gap: 15px; border-radius: 17px; } .leading-name { font-size: 28px; } .leading-action { width: 100%; display: flex; flex-wrap: wrap; gap: 12px; align-items: center; justify-content: space-between; text-align: left; } .leading-action > p { margin: 0; font-size: 10px; } .leading-link { font-size: 11px; gap: 12px; padding: 10px 13px; } .leading-topic .tide-art { right: -130px; top: 0; width: 360px; height: 200px; } .observation-strip { gap: 9px 12px; } .observation-strip p { flex-basis: 100%; } .observation-strip button { margin-left: auto; } .tide-layout { grid-template-columns: minmax(0,1fr); gap: 24px; margin-top: 20px; } .topic-select { grid-template-columns: 27px minmax(0,1fr) 55px; min-height: 89px; padding-left: 12px; gap: 10px; } .topic-detail { padding: 22px; } .page-colophon { font-size: 9px; } }
@media (prefers-reduced-motion: reduce) { .tide-page *, .tide-page *::before, .tide-page *::after { animation: none !important; transition: none !important; } }
</style>
