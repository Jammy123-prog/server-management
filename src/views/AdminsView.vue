<script setup>
/** 账号管理：后台登录账号的增删（管理员 admins.json / 普通用户 users.json，普通用户为只读角色） */
import { computed, onActivated, onMounted, reactive, ref } from 'vue'
import { api, genPassword, ago } from '../api.js'

const props = defineProps({
  me: { type: String, default: '' },
  toast: { type: Function, required: true }
})

// ---- 列表 ----
const admins = ref([])
const viewers = ref([])   // 普通用户（只读角色）
const loading = ref(false)

async function load() {
  loading.value = true
  try {
    const r = await api('/api/admins')
    admins.value = r.admins || []
    const v = await api('/api/accounts')
    viewers.value = v.accounts || []
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    loading.value = false
  }
}
onMounted(load)
onActivated(load)

const nameTaken = n =>
  admins.value.some(a => a.name === n) || viewers.value.some(v => v.name === n)

// ---- 新增管理员 ----
const username = ref('')
const password = ref('')
const creating = ref(false)
const formValid = computed(() =>
  /^[a-zA-Z_][a-zA-Z0-9_-]{0,31}$/.test(username.value) &&
  password.value.length >= 6 &&
  !nameTaken(username.value)
)

async function createAdmin() {
  creating.value = true
  try {
    await api('/api/admins/add', { username: username.value, password: password.value })
    props.toast(`已创建管理员「${username.value}」`)
    username.value = ''; password.value = ''
    load()
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    creating.value = false
  }
}

// ---- 新增普通用户 ----
const vUsername = ref('')
const vPassword = ref('')
const creatingViewer = ref(false)
const viewerFormValid = computed(() =>
  /^[a-zA-Z_][a-zA-Z0-9_-]{0,31}$/.test(vUsername.value) &&
  vPassword.value.length >= 6 &&
  !nameTaken(vUsername.value)
)

async function createViewer() {
  creatingViewer.value = true
  try {
    await api('/api/accounts/add', { username: vUsername.value, password: vPassword.value })
    props.toast(`已创建普通用户「${vUsername.value}」`)
    vUsername.value = ''; vPassword.value = ''
    load()
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    creatingViewer.value = false
  }
}

// ---- 删除 ----
const delModal = reactive({ show: false, name: '', busy: false })
function confirmDelete(a) {
  delModal.name = a.name
  delModal.show = true
}
async function doDelete() {
  delModal.busy = true
  try {
    await api('/api/admins/delete', { username: delModal.name })
    props.toast(`已删除管理员「${delModal.name}」`)
    delModal.show = false
    load()
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    delModal.busy = false
  }
}

const vDelModal = reactive({ show: false, name: '', busy: false })
function confirmDeleteViewer(v) {
  vDelModal.name = v.name
  vDelModal.show = true
}
async function doDeleteViewer() {
  vDelModal.busy = true
  try {
    await api('/api/accounts/delete', { username: vDelModal.name })
    props.toast(`已删除普通用户「${vDelModal.name}」`)
    vDelModal.show = false
    load()
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    vDelModal.busy = false
  }
}
</script>

<template>
  <section>
    <div class="page-head">
      <div>
        <span class="eyebrow"><i></i>ACCOUNTS</span>
        <h1>账号管理</h1>
        <div class="sub">后台登录账号 · 管理员（admins.json）与普通用户（users.json）· 当前登录：{{ me || '—' }}</div>
      </div>
      <button class="btn ghost sm" :disabled="loading" @click="load">
        <span>{{ loading ? '加载中…' : '刷新' }}</span>
        <span class="ic"><svg width="12" height="12" viewBox="0 0 16 16" fill="none"><path d="M13.5 8a5.5 5.5 0 1 1-1.6-3.9M13.5 2.5v2.7h-2.7" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      </button>
    </div>

    <!-- 新增管理员 -->
    <div class="bezel rise in" style="margin-bottom:18px">
      <div class="core">
        <div style="font-size:16px;font-weight:600;margin-bottom:24px">新增管理员</div>
        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:0 28px">
          <div>
            <div class="field">
              <label>用户名</label>
              <input v-model="username" class="inp" placeholder="如 ops-admin（字母开头）" autocomplete="off">
            </div>
          </div>
          <div>
            <div class="field">
              <label>初始密码</label>
              <div class="pw-wrap">
                <input v-model="password" class="inp mono" placeholder="至少 6 位" autocomplete="off">
                <button class="gen-btn" type="button" @click="password = genPassword()">生成</button>
              </div>
            </div>
          </div>
        </div>
        <div style="display:flex;justify-content:flex-end;margin-top:8px">
          <button class="btn" :disabled="!formValid || creating" @click="createAdmin">
            <span>{{ creating ? '创建中…' : '创建管理员' }}</span>
            <span class="ic"><svg width="12" height="12" viewBox="0 0 16 16" fill="none"><path d="M8 2.5v11M2.5 8h11" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></span>
          </button>
        </div>
      </div>
    </div>

    <!-- 管理员列表 -->
    <div style="font-size:16px;font-weight:600;margin:6px 2px 16px">管理员（{{ admins.length }}）· 拥有全部权限</div>
    <div class="umatrix">
      <div v-for="a in admins" :key="a.name" class="bezel ucard rise">
        <div class="core">
          <div class="mtitle">
            <span class="dot on" style="width:7px;height:7px"></span>
            <span style="font-weight:600;font-size:15px">{{ a.name }}</span>
            <span v-if="a.name === me" class="count">当前登录</span>
          </div>
          <div style="font-size:12px;color:var(--muted)">
            创建于 {{ new Date(a.created * 1000).toLocaleString('zh-CN') }}<br>
            {{ a.last_login ? '最近登录 ' + ago(a.last_login) : '尚未登录过' }}
          </div>
          <div style="margin-top:auto;display:flex;justify-content:flex-end">
            <button class="iact del" :disabled="admins.length <= 1" @click="confirmDelete(a)">删除</button>
          </div>
        </div>
      </div>
    </div>

    <div style="height:30px"></div>

    <!-- 新增普通用户 -->
    <div class="bezel rise in" style="margin-bottom:18px">
      <div class="core">
        <div style="font-size:16px;font-weight:600;margin-bottom:6px">新增普通用户</div>
        <div style="font-size:12px;color:var(--faint);margin-bottom:20px;line-height:1.7">
          普通用户登录后仅可查看 <b style="color:var(--muted)">集群总览</b> 与 <b style="color:var(--muted)">资产设备管理</b>（只读，IP 与密码自动隐藏），不可管理机器、账号与审计
        </div>
        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:0 28px">
          <div>
            <div class="field">
              <label>用户名</label>
              <input v-model="vUsername" class="inp" placeholder="如 team-viewer（字母开头）" autocomplete="off">
            </div>
          </div>
          <div>
            <div class="field">
              <label>初始密码</label>
              <div class="pw-wrap">
                <input v-model="vPassword" class="inp mono" placeholder="至少 6 位" autocomplete="off">
                <button class="gen-btn" type="button" @click="vPassword = genPassword()">生成</button>
              </div>
            </div>
          </div>
        </div>
        <div style="display:flex;justify-content:flex-end;margin-top:8px">
          <button class="btn" :disabled="!viewerFormValid || creatingViewer" @click="createViewer">
            <span>{{ creatingViewer ? '创建中…' : '创建普通用户' }}</span>
            <span class="ic"><svg width="12" height="12" viewBox="0 0 16 16" fill="none"><path d="M8 2.5v11M2.5 8h11" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></span>
          </button>
        </div>
      </div>
    </div>

    <!-- 普通用户列表 -->
    <div style="font-size:16px;font-weight:600;margin:6px 2px 16px">普通用户（{{ viewers.length }}）· 只读，IP / 密码脱敏</div>
    <div v-if="viewers.length" class="umatrix">
      <div v-for="v in viewers" :key="v.name" class="bezel ucard rise">
        <div class="core">
          <div class="mtitle">
            <span class="dot" style="width:7px;height:7px;background:var(--muted)"></span>
            <span style="font-weight:600;font-size:15px">{{ v.name }}</span>
          </div>
          <div style="font-size:12px;color:var(--muted)">
            创建于 {{ new Date(v.created * 1000).toLocaleString('zh-CN') }}<br>
            {{ v.last_login ? '最近登录 ' + ago(v.last_login) : '尚未登录过' }}
          </div>
          <div style="margin-top:auto;display:flex;justify-content:flex-end">
            <button class="iact del" @click="confirmDeleteViewer(v)">删除</button>
          </div>
        </div>
      </div>
    </div>
    <div v-else class="bezel rise in"><div class="core" style="color:var(--faint);font-size:13px">
      暂无普通用户。创建后即可用该账号登录管理台，仅查看集群总览与资产台账。
    </div></div>

    <!-- 删除确认：管理员 -->
    <div class="modal-mask" :class="{ show: delModal.show }">
      <div class="modal bezel"><div class="core">
        <h3>删除管理员</h3>
        <div class="msub">该账号将立即无法登录管理台</div>
        <div style="font-size:13px;color:var(--muted);margin-bottom:22px">
          将删除管理员 <b style="color:var(--text)">{{ delModal.name }}</b>
        </div>
        <div class="actions">
          <button class="btn ghost sm" @click="delModal.show = false"><span>取消</span></button>
          <button class="btn danger sm" :disabled="delModal.busy" @click="doDelete"><span>{{ delModal.busy ? '删除中…' : '删除' }}</span></button>
        </div>
      </div></div>
    </div>

    <!-- 删除确认：普通用户 -->
    <div class="modal-mask" :class="{ show: vDelModal.show }">
      <div class="modal bezel"><div class="core">
        <h3>删除普通用户</h3>
        <div class="msub">该账号将立即无法登录管理台（已有会话同步吊销）</div>
        <div style="font-size:13px;color:var(--muted);margin-bottom:22px">
          将删除普通用户 <b style="color:var(--text)">{{ vDelModal.name }}</b>
        </div>
        <div class="actions">
          <button class="btn ghost sm" @click="vDelModal.show = false"><span>取消</span></button>
          <button class="btn danger sm" :disabled="vDelModal.busy" @click="doDeleteViewer"><span>{{ vDelModal.busy ? '删除中…' : '删除' }}</span></button>
        </div>
      </div></div>
    </div>
  </section>
</template>
