<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { ArrowRight, RefreshRight } from '@element-plus/icons-vue'
import { getHotTides } from '@/api/ripples'
import type { TideOut } from '@/api/types'

const tides = ref<TideOut[]>([])
const loading = ref(true)
const failed = ref(false)
const selectedId = ref<number>()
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
      <div class="edition"><span class="edition-dot"></span>社区观测 / TOPIC TIDES <span>微澜 · 话题刊</span></div>
      <div class="heading-body">
        <div><p class="eyebrow">每个话题，都有自己的潮汐。</p><h1>此刻，<br>什么正在<span class="title-mark">泛起回响<svg viewBox="0 0 250 15" aria-hidden="true"><path d="M3 9 Q65 0 125 8 T247 7" /></svg></span><span class="title-dot">？</span></h1><p class="intro">沿着讨论的水纹，找一个想加入的话题。</p></div>
        <div class="tide-art" aria-hidden="true"><span>一念落下 / 回声生长</span><svg viewBox="0 0 340 200" fill="none"><ellipse class="ripple" cx="172" cy="124" rx="139" ry="53"/><ellipse class="ripple ripple-two" cx="172" cy="124" rx="107" ry="40"/><ellipse class="ripple ripple-three" cx="172" cy="124" rx="72" ry="27"/><ellipse cx="172" cy="124" rx="34" ry="12"/><path class="drop-line" d="M172 20v65"/><circle class="water-drop" cx="172" cy="89" r="8"/><path d="m286 55 5-12m-1 17 12-3M55 58l-9-5m13 0-1-11"/></svg><small>◎ MICRORIPPLE OBSERVATORY</small></div>
      </div>
    </header>

    <p v-if="loading" class="page-state" role="status">正在读取话题热度…</p>
    <p v-else-if="failed" class="page-state">话题热度加载失败。 <button type="button" @click="loadTides">重试</button></p>
    <p v-else-if="!selected" class="page-state">暂无话题</p>
    <template v-else>
    <div class="observation-strip"><p><span class="live-dot"></span>话题观测中 <span>{{ updatedAt }} 更新</span></p><span><b>{{ number.format(totals.posts) }}</b> 条微澜 <i>/</i> <b>{{ number.format(totals.echoes) }}</b> 条回声</span><button type="button" @click="loadTides"><RefreshRight aria-hidden="true"/>刷新</button></div>
    <div class="tide-layout">
      <section aria-label="话题排名">
        <div class="section-heading"><h2>话题潮汐榜 <sup>{{ String(tides.length).padStart(2, '0') }}</sup></h2><span>按热度排序 · 点击切换观测</span></div>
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
        <p class="ranking-footnote">↳ 热度会随时间自然回落，新的回应让话题重新涨潮。</p>
      </section>

      <aside class="observation-column" aria-label="所选话题互动概况">
      <section class="topic-detail">
        <header>
          <p class="detail-label">正在观测 <span>TOPIC / {{ String(tides.findIndex(item => item.topic.id === selected.topic.id) + 1).padStart(2, '0') }}</span></p>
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
    <div class="page-colophon"><span>小小的念头，也有回响。</span><span>MICRORIPPLE / 话题观测站</span></div>
  </div>
</template>

<style scoped>
.tide-page { --ink: #233e37; --muted: #62736a; --coral: #c05338; --line: #b8c2b5; color: var(--ink); margin: -8px -20px 0; padding: 24px 28px 18px; border: 1px solid #dcded1; border-radius: 4px; background: radial-gradient(#acb7a538 .7px, transparent .7px) 0 0 / 9px 9px, #fffcf4; }
.edition { display: flex; align-items: center; gap: 8px; padding-bottom: 13px; border-bottom: 1px solid var(--ink); font-size: 10px; font-weight: 650; letter-spacing: .1em; }
.edition-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--coral); }
.edition > span:last-child { margin-left: auto; letter-spacing: .04em; font-weight: 400; }
.heading-body { display: grid; grid-template-columns: 1.3fr 1fr; align-items: center; padding: 27px 0 22px; }
.eyebrow { margin: 0 0 12px; color: var(--muted); font-size: 12px; letter-spacing: .12em; }
h1 { margin: 0; font-size: clamp(28px, 3.8vw, 43px); font-weight: 750; line-height: 1.45; letter-spacing: -.025em; }
.title-mark { position: relative; display: inline-block; margin-left: 3px; }
.title-mark svg { position: absolute; left: 0; bottom: -3px; width: 100%; height: 12px; stroke: var(--coral); stroke-width: 3; fill: none; }
.title-dot { color: var(--coral); }
.intro { margin: 15px 0 0; color: var(--muted); font-size: 13px; }
.tide-art { position: relative; padding: 15px 0 0 20px; transform: rotate(-5deg); }
.tide-art > svg { width: 100%; max-height: 210px; stroke: var(--ink); stroke-width: 1.4; }
.tide-art > span { display: block; color: var(--coral); font-size: 12px; text-align: center; letter-spacing: .14em; }
.tide-art small { display: block; text-align: right; color: var(--muted); font: 8px/1.5 monospace; letter-spacing: .06em; }
.water-drop { fill: var(--coral); stroke: var(--coral); animation: drop-drift 3.6s ease-in-out infinite; }
.drop-line { stroke-dasharray: 2 5; opacity: .4; }
.ripple { transform-origin: 172px 124px; animation: water-breathe 5s ease-in-out infinite; }
.ripple-two { animation-delay: -.8s; }
.ripple-three { animation-delay: -1.6s; }
@keyframes water-breathe { 0%,100% { transform: scale(.95); opacity: .45; } 50% { transform: scale(1.02); opacity: 1; } } @keyframes drop-drift { 0%,100% { transform: translateY(-3px); } 50% { transform: translateY(4px); } }
.observation-strip { display: flex; align-items: center; flex-wrap: wrap; gap: 10px 20px; padding: 11px 0; border-block: 1px solid var(--ink); font-size: 11px; }
.observation-strip p { display: flex; align-items: center; gap: 6px; margin: 0 auto 0 0; }
.live-dot { width: 6px; height: 6px; border-radius: 50%; background: #497761; box-shadow: 0 0 0 3px #49776115; }
.observation-strip p > span:last-child { margin-left: 5px; color: var(--muted); }
.observation-strip b { font-weight: 650; font-variant-numeric: tabular-nums; }
.observation-strip i { font-style: normal; color: #aaa; margin: 0 8px; }
.observation-strip button { display: inline-flex; gap: 5px; align-items: center; font: inherit; border: 0; background: none; color: var(--ink); cursor: pointer; padding: 3px; }
.observation-strip button svg { width: 13px; height: 13px; }
.observation-strip button:hover { color: var(--coral); }
.tide-layout { display: grid; grid-template-columns: minmax(0, 1fr) minmax(250px, 33%); align-items: start; gap: 26px; margin-top: 24px; }
.section-heading { display: flex; align-items: center; flex-wrap: wrap; gap: 6px 12px; margin-bottom: 13px; }
.section-heading h2 { margin: 0 auto 0 0; font-size: 17px; letter-spacing: -.025em; }
.section-heading sup { font: 10px monospace; color: var(--coral); margin-left: 3px; }
.section-heading > span { font-size: 10px; color: var(--muted); }
.tide-list { margin: 0; padding: 0; list-style: none; display: grid; gap: 10px; }
.tide-row { display: grid; grid-template-columns: minmax(0,1fr) 34px; background: #fffef9; border: 1px solid var(--line); border-radius: 3px 11px 11px 3px; transition: transform .2s, box-shadow .2s, background .2s; animation: row-arrive .45s both; animation-delay: calc(var(--order) * 60ms); }
.tide-row:hover { transform: translate(-2px,-2px); box-shadow: 3px 3px 0 #233e3720; border-color: var(--ink); }
.tide-row.is-selected { background: #eef2df; border-color: var(--ink); box-shadow: 3px 3px 0 var(--ink); transform: translate(-2px,-2px); }
.topic-select { display: grid; grid-template-columns: 39px minmax(0,1fr) 62px; gap: 9px; align-items: center; min-height: 104px; padding: 12px 5px 12px 13px; border: 0; background: none; font: inherit; color: inherit; text-align: left; cursor: pointer; }
.rank { font: italic 26px/1 Georgia,serif; color: #849185; }
.is-selected .rank { color: var(--coral); }
.topic-copy { display: grid; gap: 5px; min-width: 0; }
.topic-copy strong { font-size: 17px; overflow-wrap: anywhere; }
.hash { color: #799281; font-weight: 400; }
.topic-copy > span { font-size: 11px; color: var(--muted); overflow-wrap: anywhere; }
.topic-copy small { font-size: 10px; color: var(--muted); }
.heat { display: grid; gap: 4px; text-align: right; font-variant-numeric: tabular-nums; }
.heat strong { font: 600 21px/1.2 system-ui,sans-serif; letter-spacing: -.03em; }
.heat-label { font-size: 9px; color: var(--muted); }
.heat-track { height: 3px; margin-top: 5px; background: #dce2d3; overflow: hidden; }
.heat-track i { display: block; height: 100%; background: #789a7b; transform-origin: left; transform: scaleX(var(--value)); animation: heat-in .7s ease-out both; }
.is-selected .heat-track i { background: var(--coral); }
@keyframes heat-in { from { transform: scaleX(0); } } @keyframes row-arrive { from { opacity: 0; translate: 0 7px; } to { opacity: 1; translate: 0; } }
.topic-go { display: grid; place-items: center; color: var(--ink); }
.topic-go svg { width: 16px; height: 16px; transition: transform .2s; }
.topic-go:hover svg { transform: translateX(3px); }
.ranking-footnote { color: var(--muted); font-size: 10px; line-height: 1.7; margin: 16px 0 0; }
.observation-column { display: grid; gap: 22px; padding-top: 4px; }
.topic-detail { position: relative; padding: 18px 20px 20px; border: 1px solid var(--ink); border-radius: 11px 3px 3px 3px; background: #f4dfbd; box-shadow: 4px 4px 0 var(--ink); }
.detail-label { display: flex; justify-content: space-between; align-items: center; gap: 8px; font-size: 10px; border-bottom: 1px solid #233e3740; padding-bottom: 12px; margin: 0 0 25px; }
.detail-label span { font: 9px monospace; }
.topic-detail h2 { font-size: 27px; margin: 0; letter-spacing: -.03em; overflow-wrap: anywhere; animation: detail-arrive .25s ease-out; }
.detail-description { font-size: 12px; line-height: 1.7; margin: 8px 0 0; color: #576052; }
@keyframes detail-arrive { from { opacity: .5; transform: translateY(4px); } }
.detail-heat { display: flex; align-items: center; gap: 13px; margin: 18px 0 9px; }
.detail-heat > strong { font: 500 57px/1 Georgia,serif; letter-spacing: -.07em; }
.detail-heat > span { font-size: 10px; color: #576052; }
.trend { display: block; font-size: 11px; color: #576052; }
.trend[data-trend='↑'] { color: #235b43; }
.trend[data-trend='↓'] { color: #a13d27; }
.topic-totals { display: grid; grid-template-columns: 1fr 1fr; margin: 18px 0; padding: 13px 0; border-block: 1px dashed #233e3755; }
.topic-totals div { display: flex; align-items: baseline; gap: 8px; }
.topic-totals dt { color: #576052; font-size: 10px; }
.topic-totals dd { margin: 0; font-size: 19px; font-variant-numeric: tabular-nums; }
.topic-detail h3 { display: flex; justify-content: space-between; align-items: center; margin: 0 0 14px; font-size: 12px; }
.topic-detail h3 small { font-size: 9px; font-weight: 400; color: #576052; }
.activity { margin-bottom: 12px; }
.activity > div:first-child { display: flex; justify-content: space-between; gap: 10px; font-size: 10px; margin-bottom: 5px; }
.activity strong { font-size: 12px; font-variant-numeric: tabular-nums; }
.activity-track { height: 7px; border-radius: 1px; overflow: hidden; background: #233e3710; }
.activity-track > i { display: block; height: 100%; background: var(--ink); transform-origin: left; transition: transform .45s; }
.activity-track > i.previous { background: #8e947f; }
.quiet-note { font-size: 10px; line-height: 1.6; color: #576052; }
.detail-link { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-top: 24px; padding: 12px 14px; border: 1px solid var(--ink); border-radius: 4px; background: var(--ink); color: #fffdf4; font-size: 12px; font-weight: 600; text-decoration: none; box-shadow: 2px 2px 0 #fffdf4; transition: transform .18s, box-shadow .18s; }
.detail-link svg { width: 16px; height: 16px; }
.detail-link:hover { transform: translate(-2px,-2px); box-shadow: 4px 4px 0 #fffdf4; }
.tide-method { padding: 14px 16px; background: #f5f4e9; border: 1px solid var(--line); border-radius: 3px; font-size: 11px; }
.tide-method summary { cursor: pointer; display: flex; align-items: center; justify-content: space-between; list-style: none; font-weight: 600; }
.tide-method summary::-webkit-details-marker { display: none; }
.tide-method summary span { font-size: 16px; transition: rotate .2s; }
.tide-method[open] summary span { rotate: 45deg; }
.tide-method p { color: var(--muted); line-height: 1.8; margin: 10px 0 0; }
.page-colophon { display: flex; justify-content: space-between; gap: 15px; flex-wrap: wrap; margin-top: 25px; padding-top: 13px; border-top: 1px solid var(--ink); font-size: 9px; letter-spacing: .05em; color: var(--muted); }
.page-state { min-height: 180px; padding-top: 30px; font-size: 13px; }
.page-state button { font: inherit; cursor: pointer; }
:is(.topic-select,.topic-go,.detail-link,summary,.observation-strip button):focus-visible { outline: 2px solid var(--coral); outline-offset: 3px; }
@media (max-width: 760px) { .tide-page { margin: 0; padding: 20px; }
.tide-layout { gap: 18px; grid-template-columns: minmax(0,1fr) 235px; }
.topic-select { grid-template-columns: 30px minmax(0,1fr) 50px; padding-left: 10px; gap: 6px; }
.topic-copy strong { font-size: 15px; }
.topic-detail { padding: 16px; }
.section-heading > span { font-size: 9px; } }
@media (max-width: 620px) { .tide-page { padding: 16px; }
.heading-body { grid-template-columns: 1fr 105px; gap: 6px; padding-block: 22px; }
.heading-body h1 { font-size: 27px; }
.eyebrow { font-size: 10px; letter-spacing: 0; }
.intro { font-size: 11px; line-height: 1.7; }
.tide-art { padding-left: 0; }
.tide-art > span { font-size: 8px; line-height: 1.8; }
.tide-art small { display: none; }
.tide-art > svg { min-height: 95px; }
.edition { font-size: 8px; letter-spacing: .04em; }
.edition > span:last-child { font-size: 9px; }
.observation-strip { gap: 9px 12px; }
.observation-strip p { flex-basis: 100%; }
.observation-strip button { margin-left: auto; }
.tide-layout { grid-template-columns: minmax(0,1fr); gap: 23px; }
.section-heading > span { font-size: 9px; }
.topic-select { grid-template-columns: 32px minmax(0,1fr) 58px; min-height: 96px; }
.topic-detail { padding: 20px; }
.page-colophon { font-size: 8px; } }
@media (prefers-reduced-motion: reduce) { .tide-page *, .tide-page *::before, .tide-page *::after { animation: none !important; transition: none !important; } }
</style>
