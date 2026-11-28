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
</template>

<style scoped>
.login-wrap {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px 16px;
}

.login-card {
  width: 100%;
  max-width: 380px;
  background: #fff;
  border: 1px solid var(--wl-border);
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 8px 32px rgba(31, 122, 140, 0.08);
}

.login-brand {
  text-align: center;
  margin-bottom: 20px;
}

.login-logo {
  font-size: 40px;
}

.login-brand h1 {
  margin: 8px 0 4px;
  font-size: 26px;
  color: var(--wl-primary);
}

.login-brand p {
  margin: 0;
  color: #90a4ae;
  font-size: 13px;
}

.auth-tabs {
  margin-bottom: 16px;
}

.submit-btn {
  width: 100%;
  margin-top: 8px;
}
.login-wrap { max-width: 1100px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; gap: clamp(35px,7vw,90px); padding: 50px 40px; align-items: center; }
.login-story { align-self: stretch; min-height: 550px; position: relative; isolation: isolate; overflow: hidden; background: var(--wl-navy); border-radius: 28px; padding: 32px; color: #eff7fb; display: flex; flex-direction: column; justify-content: space-between; }
.story-brand { display: flex; align-items: center; gap: 8px; font-weight: 600; font-size: 18px; }
.story-brand small { font-weight: 400; font-size: 8px; letter-spacing: .12em; color: #a9c7d6; }
.story-copy { margin: 30px 0 90px; }
.story-copy > p:first-child { color: #b3cedc; font-size: 11px; }
.story-copy h2 { margin: 15px 0; font-size: clamp(29px,3.5vw,41px); font-weight: 550; letter-spacing: -.03em; line-height: 1.5; }
.story-copy p { font-size: 13px; line-height: 1.9; color: #b7d1df; }
.story-flow { position: absolute; width: 650px; height: 280px; bottom: 5px; left: -100px; opacity: .22; z-index: -1; }
.story-footer { font-size: 10px; color: #a7c7d6; letter-spacing: .1em; }
.login-card { max-width: 390px; background: transparent; border: 0; box-shadow: none; padding: 15px; }
.login-brand { text-align: left; margin-bottom: 28px; }
.login-logo { display: inline-block; width: 42px; height: 42px; }
.login-brand h1 { margin: 13px 0 7px; font-size: 29px; color: var(--wl-ink); }
.login-brand p { color: var(--wl-muted); }
.submit-btn { margin-top: 12px; min-height: 43px; }
@media (max-width: 700px) { .login-wrap { display: flex; padding: 32px 24px; } .login-story { display: none; } .login-card { padding: 22px; background: white; border: 1px solid var(--wl-border); border-radius: 22px; } }
</style>
