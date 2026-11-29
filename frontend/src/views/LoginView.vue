<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { toast } from '@/utils/toast'
import { useUserStore } from '@/stores/user'
import CoastalFlow from '@/components/CoastalFlow.vue'

const router = useRouter()
const route = useRoute()
const userStore = useUserStore()

const mode = ref<'login' | 'register'>('login')
const form = reactive({
  username: '',
  nickname: '',
  password: '',
})
const submitting = ref(false)

async function submit() {
  const username = form.username.trim()
  const nickname = form.nickname.trim()
  if (!username || !form.password) {
    toast.warning('请填写用户名和密码')
    return
  }
  if (username.length < 3) {
    toast.warning('用户名至少 3 个字符')
    return
  }
  if (username.length > 50) {
    toast.warning('用户名最多 50 个字符')
    return
  }
  if (!/^[A-Za-z0-9]+$/.test(username)) {
    toast.warning('用户名只能包含字母和数字')
    return
  }
  if (form.password.length < 6) {
    toast.warning('密码至少 6 位')
    return
  }
  if (mode.value === 'register' && nickname.length > 50) {
    toast.warning('昵称最多 50 个字符')
    return
  }
  form.username = username
  submitting.value = true
  try {
    if (mode.value === 'login') {
      await userStore.login(username, form.password)
      toast.success('欢迎回来 🌊')
    } else {
      await userStore.register(username, nickname || username, form.password)
      toast.success('注册成功，欢迎来到微澜 🌊')
    }
    // 登录成功后跳回原目标页（无则回首页）
    const redirect = typeof route.query.redirect === 'string' ? route.query.redirect : '/'
    router.push(redirect)
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <div class="login-wrap">
    <div class="login-shell">
      <aside class="login-story">
        <div class="story-brand"><span class="brand-logo" aria-hidden="true"></span> 微澜 <small>MICRORIPPLE</small></div>
        <div class="story-copy"><p>每个想法，都有抵达的地方。</p><h2>从一个念头，<br>到一场共鸣。</h2><p>写下此刻的灵感，让别人的回声<br>成为故事的下一行。</p></div>
        <CoastalFlow class="story-flow" />
        <span class="story-footer">记录 · 回应 · 连接</span>
      </aside>
      <div class="login-card">
        <div class="login-brand">
          <span class="login-logo brand-logo" aria-hidden="true"></span>
          <h1>微澜</h1>
          <p>捕捉每一朵思想涟漪</p>
        </div>

        <el-tabs v-model="mode" class="auth-tabs" stretch>
          <el-tab-pane label="登录" name="login" />
          <el-tab-pane label="注册" name="register" />
        </el-tabs>

        <el-form label-position="top" @submit.prevent="submit">
          <el-form-item label="用户名">
            <el-input
              v-model="form.username"
              :placeholder="mode === 'register' ? '3-50 位字母或数字' : 'demo（种子账号，密码 demo123456）'"
              @keyup.enter="submit"
            />
          </el-form-item>
          <el-form-item v-if="mode === 'register'" label="昵称">
            <el-input v-model="form.nickname" placeholder="大家怎么称呼你" @keyup.enter="submit" />
          </el-form-item>
          <el-form-item label="密码">
            <el-input
              v-model="form.password"
              type="password"
              show-password
              placeholder="≥6 位"
              @keyup.enter="submit"
            />
          </el-form-item>
          <el-button
            type="primary"
            size="large"
            class="submit-btn"
            :loading="submitting"
            @click="submit"
          >
            {{ mode === 'login' ? '进入微澜' : '注册并进入' }}
          </el-button>
        </el-form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.login-wrap {
  min-height: 100vh;
  min-height: 100svh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px clamp(16px, 4vw, 40px);
}

/* 左右两栏共用一张外壳，避免左重右轻、上下错位 */
.login-shell {
  width: min(1060px, 100%);
  height: min(720px, calc(100vh - 64px));
  min-height: 620px;
  display: grid;
  grid-template-columns: minmax(0, 1.06fr) minmax(360px, 0.94fr);
  overflow: hidden;
  background: #fff;
  border: 1px solid var(--wl-border);
  border-radius: 30px;
  box-shadow: 0 28px 80px rgba(15, 52, 68, 0.14);
}

.login-story {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: clamp(30px, 4vw, 46px);
  color: #eff7fb;
  background: var(--wl-navy);
}

.story-brand {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 18px;
  font-weight: 600;
}

.story-brand small {
  color: #a9c7d6;
  font-size: 8px;
  font-weight: 400;
  letter-spacing: 0.12em;
}

.story-copy {
  max-width: 410px;
  margin: auto 0;
  padding: 28px 0 88px;
}

.story-copy > p:first-child {
  margin: 0;
  color: #b3cedc;
  font-size: 11px;
  letter-spacing: 0.04em;
}

.story-copy h2 {
  margin: 16px 0;
  font-size: clamp(30px, 3.2vw, 42px);
  font-weight: 550;
  line-height: 1.46;
  letter-spacing: -0.03em;
}

.story-copy p {
  margin: 0;
  color: #b7d1df;
  font-size: 13px;
  line-height: 1.9;
}

.story-flow {
  position: absolute;
  bottom: 4px;
  left: -100px;
  z-index: -1;
  width: 650px;
  height: 280px;
  opacity: 0.22;
}

.story-footer {
  color: #a7c7d6;
  font-size: 10px;
  letter-spacing: 0.1em;
}

.login-card {
  width: 100%;
  max-width: 390px;
  align-self: center;
  justify-self: center;
  padding: 40px 30px;
}

.login-brand {
  margin-bottom: 30px;
}

.login-logo {
  display: inline-block;
  width: 42px;
  height: 42px;
}

.login-brand h1 {
  margin: 13px 0 7px;
  color: var(--wl-ink);
  font-size: 29px;
  letter-spacing: -0.02em;
}

.login-brand p {
  margin: 0;
  color: var(--wl-muted);
  font-size: 13px;
}

.auth-tabs {
  margin-bottom: 24px;
}

.login-card :deep(.el-form-item) {
  margin-bottom: 21px;
}

.submit-btn {
  width: 100%;
  min-height: 46px;
  margin-top: 8px;
  border-radius: 12px;
}

@media (max-width: 860px) {
  .login-wrap {
    padding: 20px 16px;
  }

  .login-shell {
    width: min(440px, 100%);
    height: auto;
    min-height: 0;
    grid-template-columns: 1fr;
    border-radius: 24px;
  }

  .login-story {
    display: none;
  }

  .login-card {
    max-width: 100%;
    padding: 32px 24px 36px;
  }
}
</style>
