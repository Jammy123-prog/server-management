<script setup>
/** 根组件：认证门 + 导航 + 视图切换 + Toast */
import { computed, onMounted, onUnmounted, reactive, ref, watch } from 'vue'
import { api } from './api.js'
import LoginView from './views/LoginView.vue'
import DashboardView from './views/DashboardView.vue'
import MachinesView from './views/MachinesView.vue'
import UsersView from './views/UsersView.vue'
import AdminsView from './views/AdminsView.vue'
import AuditView from './views/AuditView.vue'
import AssetsView from './views/AssetsView.vue'

const authed = ref(null)          // null=检查中, false, true
const currentView = ref('dash')
const state = ref(null)
const toast = reactive({ show: false, ok: true, msg: '' })
let toastTimer = null

const NAV = [
  { id: 'dash', label: '总览' },
  { id: 'machines', label: '机器管理' },
  { id: 'assets', label: '资产管理' },
  { id: 'users', label: '用户管理' },
  { id: 'admins', label: '账号管理' },
  { id: 'audit', label: '操作审计' }
]

// 普通用户（role=user）仅可见：集群总览 + 资产管理（只读、IP/密码脱敏）
const myRole = ref('')   // 登录响应立即回填，避免轮询间隙导航闪现
const effRole = computed(() => state.value?.role || myRole.value)
const navShown = computed(() =>
  effRole.value === 'user' ? NAV.filter(n => ['dash', 'assets'].includes(n.id)) : NAV
)
// 角色切换/收回权限后，若当前视图不可见则回落到总览
watch(navShown, list => {
  if (authed.value && !list.some(n => n.id === currentView.value)) currentView.value = 'dash'
}, { immediate: false })

function showToast(msg, ok = true) {
  toast.show = true
  toast.ok = ok
  toast.msg = msg
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toast.show = false }, 3400)
}

const pollInterval = 5000      // 正常轮询间隔
const retryInterval = 2000     // 断线后的重连间隔
const connected = ref(true)    // 与中心节点的连接状态
let pollTimer = null

async function poll() {
  try {
    state.value = await api('/api/state')
    if (!connected.value) showToast('已重新连接到中心节点')
    connected.value = true
  } catch (e) {
    // 401 由 api.js 统一派发事件处理；网络类错误进入断线重连模式
    if (e.message !== 'unauthorized') connected.value = false
  } finally {
    schedulePoll(connected.value ? pollInterval : retryInterval)
  }
}

// 自适应轮询：正常 5s；断线后每 2s 快速重试，直到恢复连接
function schedulePoll(ms) {
  clearTimeout(pollTimer)
  pollTimer = setTimeout(poll, ms)
}

// 页面重新可见时立即拉取一次，避免后台标签页休眠造成的数据滞后
function onVisible() {
  if (document.visibilityState === 'visible' && authed.value) poll()
}

// 手动刷新：触发后端立即全量采集一轮，再拉取最新状态（区别于 poll 只读缓存）
const refreshing = ref(false)
async function refreshAll() {
  if (refreshing.value) return
  refreshing.value = true
  try {
    await api('/api/refresh', {})
    await poll()
    showToast('已重新采集全部机器')
  } catch (e) {
    showToast('重新采集失败：' + (e.message || e), false)
  } finally {
    refreshing.value = false
  }
}

async function enterMain(role = '') {
  myRole.value = role || ''
  authed.value = true
  await poll()
}

function switchView(id) {
  currentView.value = id
}

async function logout() {
  try { await api('/api/logout', {}) } catch {}
  authed.value = false
  myRole.value = ''
  state.value = null
  currentView.value = 'dash'
}

function onUnauthorized() {
  authed.value = false
  myRole.value = ''
  state.value = null
}

onMounted(async () => {
  window.addEventListener('gpuc:unauthorized', onUnauthorized)
  document.addEventListener('visibilitychange', onVisible)
  try {
    const j = await api('/api/state')
    myRole.value = j.role || ''
    await enterMain(myRole.value)
  } catch {
    authed.value = false
  }
  schedulePoll(pollInterval)
})
onUnmounted(() => {
  clearTimeout(pollTimer)
  window.removeEventListener('gpuc:unauthorized', onUnauthorized)
  document.removeEventListener('visibilitychange', onVisible)
})
</script>

<template>
  <div class="orbs"></div>

  <!-- 认证检查中 -->
  <div v-if="authed === null" class="login-wrap">
    <div class="loading" style="padding:0">…</div>
  </div>

  <!-- 登录 -->
  <LoginView v-else-if="!authed" @success="enterMain" />

  <!-- 主界面 -->
  <div v-else class="shell">
    <nav class="nav">
      <div class="brand">
        <svg width="17" height="17" viewBox="0 0 18 18" fill="none">
          <rect x="1.5" y="1.5" width="15" height="15" rx="4.5" stroke="#22c55e" stroke-width="1.1"/>
          <path d="M5.5 6.5h7M5.5 9h4.5M5.5 11.5h6" stroke="rgba(248,250,252,.75)" stroke-width="1.1" stroke-linecap="round"/>
        </svg>
        <span>GPU Ops Center</span>
      </div>
      <div class="seg">
        <button
          v-for="n in navShown" :key="n.id"
          :class="{ on: currentView === n.id }"
          @click="switchView(n.id)"
        >{{ n.label }}</button>
      </div>
      <button class="logout" :title="'当前登录：' + (state?.me || '')" @click="logout"><span v-if="state?.me" style="margin-right:6px">{{ state.me }}{{ effRole === 'user' ? ' · 普通用户' : '' }}</span>退出</button>
    </nav>

    <!-- 断线提示：与中心节点失去连接时显示，自动重连 + 手动重试 -->
    <div v-if="!connected" class="conn-banner">
      <span class="dot off" style="width:8px;height:8px"></span>
      <span>与中心节点连接已断开，正在自动重连（每 2 秒重试）…</span>
      <button class="iact" @click="poll">立即重试</button>
    </div>

    <KeepAlive>
      <DashboardView v-if="currentView === 'dash'" :state="state" :on-refresh="refreshAll" :refreshing="refreshing" :toast="showToast" />
      <MachinesView v-else-if="currentView === 'machines' && state" :machines="state.machines" :toast="showToast" :on-refresh="poll" />
      <AssetsView v-else-if="currentView === 'assets'" :toast="showToast" :role="effRole" />
      <UsersView v-else-if="currentView === 'users' && state" :machines="state.machines" :toast="showToast" />
      <AdminsView v-else-if="currentView === 'admins' && state" :me="state.me" :toast="showToast" />
      <AuditView v-else-if="currentView === 'audit' && state" :audit="state.audit" />
    </KeepAlive>
  </div>

  <!-- Toast -->
  <div class="toast" :class="{ show: toast.show, ok: toast.ok, err: !toast.ok }">
    <i>●</i><span>{{ toast.msg }}</span>
  </div>
</template>
