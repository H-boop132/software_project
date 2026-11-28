<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { storeToRefs } from 'pinia'
import { Bell, Compass, House, TrendCharts, PartlyCloudy, Plus, ArrowDown, User, SwitchButton } from '@element-plus/icons-vue'
import { useUserStore } from '@/stores/user'
import { useNotificationStore } from '@/stores/notifications'

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const { isLoggedIn, user } = storeToRefs(userStore)
const notifications = useNotificationStore()
let notificationTimer: number | undefined
const accountMenu = ref<HTMLDetailsElement>()

function closeAccount(event: PointerEvent) {
  if (event.target instanceof Node && !accountMenu.value?.contains(event.target)) {
    if (accountMenu.value) accountMenu.value.open = false
  }
}
function escapeAccount(event: KeyboardEvent) {
  if (event.key === 'Escape' && accountMenu.value?.open) {
    accountMenu.value.open = false
    accountMenu.value.querySelector('summary')?.focus()
  }
}
watch(() => route.fullPath, () => { if (accountMenu.value) accountMenu.value.open = false })

function refreshNotifications() {
  if (!document.hidden) void notifications.refresh()
}

// 裸页面（如登录页）：不显示顶栏与页脚
const bare = computed(() => route.meta.bare === true)
const wide = computed(() => route.name === 'home' || route.name === 'explore')

// 进入页面时恢复登录态（刷新后 user 信息需要重新拉取）
onMounted(() => {
  userStore.refreshMe()
  notificationTimer = window.setInterval(refreshNotifications, 30000)
  document.addEventListener('visibilitychange', refreshNotifications)
  document.addEventListener('pointerdown', closeAccount)
  document.addEventListener('keydown', escapeAccount)
})
onBeforeUnmount(() => {
  window.clearInterval(notificationTimer)
  document.removeEventListener('visibilitychange', refreshNotifications)
  document.removeEventListener('pointerdown', closeAccount)
  document.removeEventListener('keydown', escapeAccount)
})

function logout() {
  userStore.logout()
  router.push('/login')
}
</script>

<template>
  <div class="app-shell">
    <header v-if="!bare" class="topbar">
      <div class="topbar-inner">
        <router-link to="/" class="brand">
          <span class="brand-logo" aria-hidden="true"></span>
          <span class="brand-wordmark"><span class="brand-name">微澜</span><span class="brand-sub">MICRORIPPLE</span></span>
        </router-link>

        <nav class="nav" aria-label="主导航">
          <router-link to="/" class="nav-link" exact-active-class="active"><span class="nav-symbol"><House aria-hidden="true" /></span><span>时间线</span></router-link>
          <router-link to="/explore" class="nav-link" active-class="active"><span class="nav-symbol"><Compass aria-hidden="true" /></span><span>探索</span></router-link>
          <router-link to="/tide" class="nav-link" active-class="active"><span class="nav-symbol"><TrendCharts aria-hidden="true" /></span><span>潮汐榜</span></router-link>
          <router-link to="/mood" class="nav-link" active-class="active"><span class="nav-symbol"><PartlyCloudy aria-hidden="true" /></span><span>情绪气象</span></router-link>
          <router-link
            v-if="isLoggedIn && user?.role === 'admin'"
            to="/admin"
            class="nav-link"
            active-class="active"
          ><span class="nav-symbol"><User aria-hidden="true" /></span><span>管理</span></router-link>
        </nav>

        <div class="actions">
          <router-link
            v-if="isLoggedIn && user?.role !== 'admin'"
            to="/compose"
            class="compose-btn"
          ><Plus aria-hidden="true" />发微澜</router-link>
          <template v-if="isLoggedIn && user">
            <router-link to="/notifications" class="notification-link" :aria-label="notifications.unread ? `消息，${notifications.unread} 条未读` : '消息'">
              <Bell aria-hidden="true" />
              <span v-if="notifications.unread" class="notification-badge" aria-hidden="true">{{ notifications.unread > 99 ? '99+' : notifications.unread }}</span>
            </router-link>
            <details ref="accountMenu" class="account-menu">
              <summary :aria-label="`账号菜单，${user.nickname}`"><span class="user-initial" aria-hidden="true"><img v-if="user.avatar_url" :src="user.avatar_url" alt="" /><template v-else>{{ user.nickname.slice(0, 1) }}</template></span><span class="account-label">我的</span><ArrowDown class="account-chevron" aria-hidden="true" /></summary>
              <div class="account-popover">
                <div class="account-identity"><strong>{{ user.nickname }}</strong><span>@{{ user.username }}</span></div>
                <router-link to="/profile" @click="accountMenu && (accountMenu.open = false)"><User aria-hidden="true" />个人中心</router-link>
                <button type="button" @click="logout"><SwitchButton aria-hidden="true" />退出登录</button>
              </div>
            </details>
          </template>
          <template v-else>
            <router-link to="/login" class="user-chip">登录</router-link>
          </template>
        </div>
      </div>
    </header>

    <main class="main" :class="{ 'main-wide': wide }">
      <router-view />
    </main>

    <footer v-if="!bare" class="footer">微澜 · 捕捉每一朵思想涟漪</footer>
  </div>
</template>

<style scoped>
.notification-link { position: relative; display: grid; place-items: center; width: 42px; height: 42px; flex: 0 0 42px; border-radius: 50%; color: #617f91; }
.notification-link:hover, .notification-link.router-link-active { background: #e3eff4; }
.notification-link svg { width: 19px; height: 19px; }
.notification-badge { position: absolute; top: 1px; right: 0; min-width: 16px; padding: 1px 4px; border-radius: 10px; color: white; background: #a94638; text-align: center; font-size: 10px; line-height: 14px; border: 2px solid white; }
.account-menu { position: relative; }
.account-menu summary { display: flex; align-items: center; gap: 8px; min-height: 44px; padding: 3px 7px 3px 4px; border-radius: 28px; list-style: none; color: #547589; cursor: pointer; font-size: 12px; }
.account-menu summary::-webkit-details-marker { display: none; }
.account-menu summary:hover, .account-menu[open] summary { background: #edf4f7; }
.account-chevron { width: 10px; height: 10px; transition: transform .2s; }
.account-menu[open] .account-chevron { transform: rotate(180deg); }
.account-popover { position: absolute; right: 0; top: calc(100% + 12px); z-index: 15; width: 218px; max-width: calc(100vw - 32px); padding: 9px; border: 1px solid #dfe9ee; background: #fff; border-radius: 17px; box-shadow: 0 14px 40px #1d41561a; }
.account-identity { display: grid; gap: 5px; padding: 12px; border-bottom: 1px solid #edf2f5; margin-bottom: 6px; overflow-wrap: anywhere; }
.account-identity strong { color: var(--wl-ink); font-size: 14px; font-weight: 600; }
.account-identity span { color: #7b929f; font-size: 11px; }
.account-popover a, .account-popover button { display: flex; align-items: center; gap: 10px; border: 0; width: 100%; min-height: 43px; padding: 10px 12px; border-radius: 10px; background: transparent; color: #47697d; text-decoration: none; font: inherit; font-size: 13px; text-align: left; cursor: pointer; }
.account-popover a:hover, .account-popover button:hover { background: #edf4f7; }
.account-popover svg { width: 15px; height: 15px; }
@media (max-width: 500px) { .account-label { display: none; } .account-menu summary { gap: 5px; padding-right: 3px; } }
</style>
