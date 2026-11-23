<script setup>
/** 资产设备管理：设备台账（类型 / 型号 / 使用人 / 项目 / 凭据），中心节点 assets.json 持久化 */
import { computed, onMounted, reactive, ref } from 'vue'
import * as XLSX from 'xlsx'
import { api } from '../api.js'
import ComboSelect from '../components/ComboSelect.vue'

const props = defineProps({
  toast: { type: Function, required: true },
  role: { type: String, default: '' }
})

// 普通用户：只读台账，IP 与密码由服务端脱敏（不下发），前端展示"已隐藏"
const readOnly = computed(() => props.role === 'user')

const STATUS = ['在用', '闲置', '维修', '报废']
const TYPE_SUGGEST = ['显示器', '工控机', '工作站', '服务器', '笔记本', '台式机', '网络设备', '其他']

const assets = ref([])
const loading = ref(true)

async function load() {
  loading.value = true
  try {
    const r = await api('/api/assets')
    assets.value = r.assets || []
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    loading.value = false
  }
}
onMounted(load)

// ---- 筛选 ----
const q = ref('')
const fType = ref('')
const fStatus = ref('')
const fProject = ref('')

const types = computed(() => [...new Set(assets.value.map(a => a.type).filter(Boolean))])
const projects = computed(() => [...new Set(assets.value.map(a => a.project).filter(Boolean))])

// ---- 表单状态（提前声明：下方建议列表的计算属性依赖它） ----
const form = reactive({ type: '显示器', model: '', user: '', project: '', project_no: '', ip: '', username: '', password: '', main_stream: '', sub_stream: '', note: '', status: '在用' })

// ---- 表单下拉建议：已有台账里的历史值（同类设备型号 / 同项目工号优先） ----
const models = computed(() => [...new Set(assets.value.map(a => a.model).filter(Boolean))])
const projectNos = computed(() => [...new Set(assets.value.map(a => a.project_no).filter(Boolean))])
// 设备类型：内置常用类型 + 台账里已出现过的类型
const typeSuggest = computed(() => [...new Set([...TYPE_SUGGEST, ...types.value])])

// 型号建议：已填类型时只给同类型的历史型号，否则给全部历史型号
const modelSuggest = computed(() => {
  const t = form.type.trim()
  const same = t ? [...new Set(assets.value.filter(a => a.type === t).map(a => a.model).filter(Boolean))] : []
  return same.length ? same : models.value
})

// 工号建议：已填项目时只给同项目的历史工号，否则给全部历史工号
const projectNoSuggest = computed(() => {
  const p = form.project.trim()
  const same = p ? [...new Set(assets.value.filter(a => a.project === p).map(a => a.project_no).filter(Boolean))] : []
  return same.length ? same : projectNos.value
})

/** 选定已有项目后，若工号为空则自动带出该项目的历史工号 */
function fillProjectNo() {
  if (form.project_no.trim()) return
  const hit = assets.value.find(a => a.project === form.project.trim() && a.project_no)
  if (hit) form.project_no = hit.project_no
}

// ---- 表头排序：点一次升序（相同值聚在一起），再点切降序，第三次恢复默认 ----
const sortKey = ref('')
const sortDir = ref(1)
const SORT_COLS = [
  { key: 'status', label: '状态' },
  { key: 'type', label: '类型' },
  { key: 'model', label: '型号' },
  { key: 'user', label: '使用人' },
  { key: 'project', label: '所属项目' },
  { key: 'project_no', label: '项目工号' },
  { key: 'ip', label: '对应 IP' },
  { key: 'username', label: '登录用户' }
]
function sortBy(key) {
  if (sortKey.value !== key) { sortKey.value = key; sortDir.value = 1 }
  else if (sortDir.value === 1) sortDir.value = -1
  else { sortKey.value = ''; sortDir.value = 1 }
}
function arw(key) {
  return sortKey.value === key ? (sortDir.value === 1 ? ' ↑' : ' ↓') : ''
}

const filtered = computed(() => {
  const kw = q.value.trim().toLowerCase()
  const rows = assets.value.filter(a =>
    (!fType.value || a.type === fType.value) &&
    (!fStatus.value || a.status === fStatus.value) &&
    (!fProject.value || a.project === fProject.value) &&
    (!kw || [a.type, a.model, a.user, a.project, a.project_no, a.ip, a.username, a.note, a.main_stream, a.sub_stream]
      .some(v => String(v || '').toLowerCase().includes(kw)))
  )
  const k = sortKey.value
  if (!k) return rows
  const dir = sortDir.value
  return [...rows].sort((x, y) => {
    const a = String(x[k] ?? '').trim()
    const b = String(y[k] ?? '').trim()
    // 空值不参与分组，始终沉底
    if (!a && b) return 1
    if (a && !b) return -1
    return dir * a.localeCompare(b, 'zh-Hans-CN', { numeric: true, sensitivity: 'base' })
  })
})

const stats = computed(() => ({
  total: assets.value.length,
  active: assets.value.filter(a => a.status === '在用').length,
  idle: assets.value.filter(a => a.status === '闲置' || a.status === '维修').length,
  projects: projects.value.length
}))

const STATUS_COLOR = {
  '在用': 'var(--accent-2)',
  '闲置': 'var(--muted)',
  '维修': 'var(--warn)',
  '报废': 'var(--danger)'
}
const STATUS_BG = {
  '在用': 'rgba(52,211,153,.12)',
  '闲置': 'rgba(148,163,184,.12)',
  '维修': 'rgba(245,158,11,.12)',
  '报废': 'rgba(239,68,68,.12)'
}

// 长码流地址截断显示（悬停看完整，复制按钮取完整值）
const trunc = (s, n = 36) => { const t = String(s || ''); return t.length > n ? t.slice(0, n) + '…' : t }

// ---- 设备使用情况表（金山文档，新标签页打开） ----
const KDOCS_URL = 'https://365.kdocs.cn/l/cqqMMvRYgbxv'
function openKdocs() {
  window.open(KDOCS_URL, '_blank', 'noopener')
}

// ---- 新增 / 编辑 ----
const editModal = reactive({ show: false, id: '', busy: false })

function openAdd() {
  Object.assign(form, {
    type: types.value[0] || '显示器', model: '', user: '',
    project: fProject.value || '', project_no: '', ip: '',
    username: '', password: '', main_stream: '', sub_stream: '', note: '', status: '在用'
  })
  editModal.id = ''
  editModal.show = true
}
function openEdit(a) {
  Object.assign(form, a)
  editModal.id = a.id
  editModal.show = true
}
const formValid = computed(() => form.type.trim() || form.model.trim())
async function saveAsset() {
  editModal.busy = true
  try {
    const r = await api('/api/assets/save', { id: editModal.id, ...form })
    assets.value = r.assets || []
    props.toast(editModal.id ? '已更新资产' : '已新增资产')
    editModal.show = false
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    editModal.busy = false
  }
}

// ---- 删除 ----
const delModal = reactive({ show: false, id: '', label: '', busy: false })
function confirmDel(a) {
  delModal.id = a.id
  delModal.label = `${a.type} ${a.model || ''}（${a.user || '未分配'}）`
  delModal.show = true
}
async function doDel() {
  delModal.busy = true
  try {
    const r = await api('/api/assets/delete', { id: delModal.id })
    assets.value = r.assets || []
    props.toast('已删除资产')
    delModal.show = false
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    delModal.busy = false
  }
}

// ---- 密码显隐 / 复制 ----
const shown = reactive({})
function togglePw(id) { shown[id] = !shown[id] }

/** 复制到剪贴板：安全上下文走 Clipboard API；HTTP 内网回退 execCommand；仍失败则弹窗供手动 Ctrl+C */
async function copy(text, tip) {
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text)
    } else {
      const ta = document.createElement('textarea')
      ta.value = text
      ta.style.cssText = 'position:fixed;top:-9999px;left:-9999px;opacity:0'
      document.body.appendChild(ta)
      ta.focus()
      ta.select()
      const ok = document.execCommand('copy')
      ta.remove()
      if (!ok) throw new Error('execCommand failed')
    }
    props.toast(tip + '已复制')
  } catch {
    window.prompt(`${tip}自动复制失败，请手动复制（Ctrl+C）：`, text)
  }
}

// ---- CSV 导出（当前筛选结果，带 BOM 方便 Excel 直接打开） ----
function exportCsv() {
  const head = ['设备类型', '设备型号', '设备使用人', '对应项目', '项目工号', '对应IP', '用户名', '密码', '状态', '备注', '主码流', '辅码流']
  const rows = filtered.value.map(a => [a.type, a.model, a.user, a.project, a.project_no, a.ip, a.username, a.password, a.status, a.note, a.main_stream, a.sub_stream])
  const cell = v => `"${String(v ?? '').replace(/"/g, '""')}"`
  const csv = '\uFEFF' + [head, ...rows].map(r => r.map(cell).join(',')).join('\r\n')
  const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv' }))
  const el = document.createElement('a')
  el.href = url
  el.download = `设备使用情况表_${new Date().toISOString().slice(0, 10)}.csv`
  el.click()
  URL.revokeObjectURL(url)
  props.toast(`已导出 ${rows.length} 条`)
}

// ---- 批量导入（Excel / CSV 文件直传 / JSON 粘贴） ----
const FIELD_ALIASES = {
  type: ['设备类型', '类型', '设备类别', '类别'],
  model: ['设备型号', '型号', '设备规格', '规格'],
  user: ['设备使用人', '使用人', '使用人员', '使用员工'],
  project: ['对应项目', '所属项目', '项目', '项目名称'],
  project_no: ['项目工号', '工号', '项目编号'],
  ip: ['对应ip', 'ip地址', '设备ip', '管理ip', 'ip'],
  username: ['用户名', '登录用户名', '登录用户', '登录账号', '账号'],
  password: ['密码', '口令'],
  main_stream: ['主码流', '主码流地址', '主码流url', '主码'],
  sub_stream: ['辅码流', '辅码流地址', '辅码流url', '子码流', '辅码'],
  note: ['备注', '说明', '设备名称', '别名', '名称'],
  status: ['状态', '使用状态', '设备状态']
}
const CSV_HEADS = ['设备类型', '设备型号', '设备使用人', '对应项目', '项目工号', '对应IP', '用户名', '密码', '状态', '备注', '主码流', '辅码流']
const FIELD_NAMES = { type: '设备类型', model: '设备型号', user: '设备使用人', project: '对应项目', project_no: '项目工号', ip: '对应IP', username: '用户名', password: '密码', main_stream: '主码流', sub_stream: '辅码流', note: '备注', status: '状态' }

const impModal = reactive({ show: false, busy: false, fileName: '', items: [], mapped: [], unmapped: [], error: '', notice: '', wipe: false, jsonText: '' })
const fileInput = ref(null)
const dragOver = ref(false)

function openImport() {
  Object.assign(impModal, { fileName: '', items: [], mapped: [], unmapped: [], error: '', notice: '', wipe: false })
  impModal.jsonText = ''
  impModal.show = true
}

/** 表头标准化：全角→半角、去空白与标点、小写（「设备 类型（台）」→「设备类型台」） */
function normHead(h) {
  return String(h ?? '')
    .replace(/[\uFF01-\uFF5E\u3000]/g, ch => ch === '\u3000' ? ' ' : String.fromCharCode(ch.charCodeAt(0) - 0xFEE0))
    .trim().toLowerCase().replace(/[\s：:、,，.。·\-—_（）()\[\]【】「」/\\|~*#]/g, '')
}

/** 编辑距离（小字符串，O(nm) 足够） */
function lev(a, b) {
  if (a === b) return 0
  if (!a.length || !b.length) return a.length || b.length
  let prev = Array.from({ length: b.length + 1 }, (_, i) => i)
  for (let i = 1; i <= a.length; i++) {
    const cur = [i]
    for (let j = 1; j <= b.length; j++) {
      cur[j] = Math.min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (a[i - 1] === b[j - 1] ? 0 : 1))
    }
    prev = cur
  }
  return prev[b.length]
}

/** 表头与别名的匹配分：精确=3，包含=2+长度加成，编辑距离相似≥0.7=1 */
function aliasScore(h, alias) {
  const a = normHead(alias)
  if (!a) return 0
  if (h === a) return 3
  const minL = Math.min(h.length, a.length)
  if (minL >= 2 && (h.includes(a) || a.includes(h))) return 2 + minL * 0.01
  const sim = 1 - lev(h, a) / Math.max(h.length, a.length)
  return sim >= 0.7 ? 1 + sim * 0.01 : 0
}

/** 单个表头在所有字段别名中的最佳匹配分 */
function headScore(h) {
  if (!h) return 0
  let best = 0
  for (const alias of Object.values(FIELD_ALIASES)) {
    for (const a of alias) best = Math.max(best, aliasScore(h, a))
  }
  return best
}

/**
 * 自动检测表头行：前 10 行里「能匹配上的表头数」最多的行。
 * 兼容 Excel 顶部合并单元格大标题（如「设备使用情况表」）、空行、前置说明行。
 */
function detectHeaderRow(rows) {
  let bestIdx = 0, bestHits = 0
  for (let i = 0; i < Math.min(rows.length, 10); i++) {
    const hits = rows[i].filter(h => headScore(normHead(h)) >= 2).length
    if (hits > bestHits) { bestHits = hits; bestIdx = i }
  }
  return bestHits >= 2 ? bestIdx : 0
}

/**
 * 表头 → 字段映射（一对一贪心：所有「列×字段」候选按分数排序，依次占用）。
 * 同分时先出现的字段优先，避免「项目名称」被「名称」抢占。
 */
function buildKeyMap(heads) {
  const cands = []
  heads.forEach((h, i) => {
    const nh = normHead(h)
    if (!nh) return
    for (const [k, alias] of Object.entries(FIELD_ALIASES)) {
      for (const a of alias) {
        const s = aliasScore(nh, a)
        if (s > 0) { cands.push({ i, k, s, order: Object.keys(FIELD_ALIASES).indexOf(k) }); break }
      }
    }
  })
  cands.sort((x, y) => y.s - x.s || x.order - y.order)
  const keyMap = new Array(heads.length).fill('')
  const usedCols = new Set(), usedFields = new Set()
  for (const c of cands) {
    if (usedCols.has(c.i) || usedFields.has(c.k)) continue
    keyMap[c.i] = c.k
    usedCols.add(c.i); usedFields.add(c.k)
  }
  return keyMap
}

/** 行数组 → 资产条目（自动检测表头行 + 模糊映射），返回数据条目与识别情况 */
function csvToItems(rows) {
  const headRow = detectHeaderRow(rows)
  const heads = rows[headRow].map(normHead)
  const keyMap = buildKeyMap(heads)
  const mapped = [...new Set(keyMap.filter(Boolean))].map(k => FIELD_NAMES[k])
  const unmapped = rows[headRow].filter((h, i) => h && !keyMap[i])
  const items = []
  let dropped = 0
  for (const r of rows.slice(headRow + 1)) {
    if (!r.some(v => String(v || '').trim())) continue
    const it = {}
    keyMap.forEach((k, i) => { if (k) it[k] = String(r[i] ?? '').trim() })
    if (it.type || it.model || it.user || it.ip) items.push(it)
    else dropped++
  }
  return { items, mapped, unmapped, headRow, dropped }
}

/** 解析 CSV 文本（支持引号包裹、双引号转义、\r\n / \n 换行） */
function parseCsv(text) {
  const rows = []
  let cur = [], field = '', inQ = false
  const push = () => { cur.push(field); field = '' }
  const endRow = () => { push(); if (cur.some(f => String(f).trim() !== '')) rows.push(cur); cur = [] }
  for (let i = 0; i < text.length; i++) {
    const c = text[i]
    if (inQ) {
      if (c === '"') { if (text[i + 1] === '"') { field += '"'; i++ } else inQ = false }
      else field += c
    } else if (c === '"') inQ = true
    else if (c === ',') push()
    else if (c === '\n' || c === '\r') { if (c === '\r' && text[i + 1] === '\n') i++; endRow() }
    else field += c
  }
  endRow()
  return rows
}

/** 读取 Excel（.xlsx / .xls）第一个工作表，返回二维字符串数组（raw:false 按显示格式取值，日期/数字不再变序列号） */
function parseXlsx(buf) {
  const wb = XLSX.read(buf, { type: 'array' })
  const name = wb.SheetNames[0]
  if (!name) throw new Error('工作簿中没有任何工作表')
  const ws = wb.Sheets[name]
  const rows = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: '' })
    .map(r => r.map(v => String(v ?? '').trim()))
  // 合并单元格：把左上角的值填充到整个合并区域（类型/型号/项目等合并列的续行不再丢值）
  for (const m of ws['!merges'] || []) {
    const v = rows[m.s.r]?.[m.s.c] ?? ''
    if (!v) continue
    for (let r = m.s.r; r <= m.e.r; r++) {
      if (!rows[r]) continue
      for (let c = m.s.c; c <= m.e.c; c++) rows[r][c] = v
    }
  }
  return rows
}

/** 读取文件：CSV 走文本解析（自动识别 UTF-8 / GBK），Excel 走 SheetJS 解析 */
async function handleFile(file) {
  if (!file) return
  const isXlsx = /\.xlsx$|\.xls$|\.xlsm$/i.test(file.name)
  if (!isXlsx && !/\.csv$|\.txt$/i.test(file.name)) {
    impModal.error = '请选择 .xlsx / .xls 或 .csv 文件（Excel 文件可直接上传，无需另存为 CSV）'
    return
  }
  try {
    const buf = await file.arrayBuffer()
    let rows
    if (isXlsx) {
      rows = parseXlsx(buf)
    } else {
      let text = new TextDecoder('utf-8').decode(buf)
      if (text.charCodeAt(0) === 0xFEFF) text = text.slice(1)          // 去 UTF-8 BOM
      if (/\uFFFD/.test(text)) text = new TextDecoder('gbk').decode(buf) // 乱码 → 按 GBK 重解
      rows = parseCsv(text)
    }
    if (rows.length < 2) { impModal.error = '未解析到数据行（至少需要表头 + 1 行数据）'; return }
    const { items, mapped, unmapped, headRow, dropped } = csvToItems(rows)
    if (!items.length) {
      impModal.error = '未识别到有效数据。表头需包含：' + CSV_HEADS.slice(0, 5).join('、') + ' …（支持模糊匹配，可先「下载导入模板」参考）'
      Object.assign(impModal, { fileName: '', items: [], notice: '' })
      return
    }
    const parts = []
    if (headRow > 0) parts.push(`已自动跳过顶部 ${headRow} 行，识别第 ${headRow + 1} 行为表头`)
    if (dropped > 0) parts.push(`${dropped} 行因「类型 / 型号 / 使用人 / IP」均为空被忽略（常见于合并单元格的续行）`)
    Object.assign(impModal, { fileName: file.name, items, mapped, unmapped, error: '', notice: parts.join('；') })
  } catch (e) {
    impModal.error = '文件读取失败：' + (e.message || e)
  }
}

function onDrop(e) {
  dragOver.value = false
  handleFile(e.dataTransfer?.files?.[0])
}

/** 下载导入模板（含表头 + 示例行） */
function downloadTemplate() {
  const demo = ['显示器', 'Dell UltraSharp U2725QE', '张三', '巡检机器人', '1008000086', '192.168.1.100', 'zpmc', 'demo123456', '在用', '示例行，导入前可删除']
  const cell = v => `"${String(v ?? '').replace(/"/g, '""')}"`
  const csv = '\uFEFF' + [CSV_HEADS, demo].map(r => r.map(cell).join(',')).join('\r\n')
  const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv' }))
  const el = document.createElement('a')
  el.href = url
  el.download = '资产导入模板.csv'
  el.click()
  URL.revokeObjectURL(url)
}

async function doImport() {
  let items = []
  if (impModal.items.length) {
    items = impModal.items
  } else if (impModal.jsonText.trim()) {
    try {
      const j = JSON.parse(impModal.jsonText)
      if (!Array.isArray(j)) throw new Error('需要 JSON 数组格式')
      items = j
    } catch (e) {
      props.toast(e.message || 'JSON 解析失败', false)
      return
    }
  } else {
    props.toast('请先上传 Excel / CSV 文件或粘贴 JSON', false)
    return
  }
  impModal.busy = true
  try {
    const r = await api('/api/assets/import', { items, wipe: impModal.wipe })
    assets.value = r.assets || []
    const added = r.added ?? items.length
    const skipped = r.skipped || 0
    props.toast(`已导入 ${added} 条资产${skipped ? `，跳过重复 ${skipped} 条` : ''}${impModal.wipe ? '（覆盖模式）' : ''}`)
    impModal.show = false
  } catch (e) {
    props.toast(e.message, false)
  } finally {
    impModal.busy = false
  }
}
</script>

<template>
  <section>
    <div class="page-head">
      <div>
        <span class="eyebrow"><i></i>ASSETS</span>
        <h1>资产设备管理</h1>
        <div class="sub">{{ readOnly
          ? '设备台账 · 普通用户只读视图（IP 与密码已隐藏，如需完整信息请联系管理员）'
          : '设备台账 · 类型 / 使用人 / 项目 / 凭据 · 保存在中心节点 assets.json（不入库）' }}</div>
      </div>
      <div v-if="!readOnly" style="display:flex;gap:8px">
        <button class="btn ghost sm" @click="openKdocs">
          <span>设备使用情况表</span>
          <span class="ic"><svg width="12" height="12" viewBox="0 0 16 16" fill="none"><path d="M6.5 3.5h-2a1.5 1.5 0 0 0-1.5 1.5v7.5A1.5 1.5 0 0 0 4.5 14H12a1.5 1.5 0 0 0 1.5-1.5v-2M9.5 2.5H13.5V6.5M13 3 7.5 8.5" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
        </button>
        <button class="btn ghost sm" @click="openImport"><span>导入</span></button>
        <button class="btn ghost sm" :disabled="!filtered.length" @click="exportCsv"><span>导出 CSV</span></button>
        <button class="btn sm" @click="openAdd">
          <span>新增设备</span>
          <span class="ic"><svg width="12" height="12" viewBox="0 0 16 16" fill="none"><path d="M8 2.5v11M2.5 8h11" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></span>
        </button>
      </div>
      <div v-else style="display:flex;gap:8px;align-items:center">
        <button class="btn ghost sm" @click="openKdocs">
          <span>设备使用情况表</span>
          <span class="ic"><svg width="12" height="12" viewBox="0 0 16 16" fill="none"><path d="M6.5 3.5h-2a1.5 1.5 0 0 0-1.5 1.5v7.5A1.5 1.5 0 0 0 4.5 14H12a1.5 1.5 0 0 0 1.5-1.5v-2M9.5 2.5H13.5V6.5M13 3 7.5 8.5" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
        </button>
        <span class="chip" style="color:var(--warn);background:rgba(245,158,11,.12);border-color:transparent">
          <svg width="11" height="11" viewBox="0 0 16 16" fill="none" style="vertical-align:-1px;margin-right:4px"><rect x="3.2" y="7" width="9.6" height="6.4" rx="1.6" stroke="currentColor" stroke-width="1.4"/><path d="M5.4 7V5.2a2.6 2.6 0 0 1 5.2 0V7" stroke="currentColor" stroke-width="1.4"/></svg>只读 · 凭据已脱敏
        </span>
      </div>
    </div>

    <!-- 统计 -->
    <div class="bento" style="margin-bottom:18px">
      <div class="b-3 bezel stat rise in"><div class="core">
        <div class="label">设备总数</div>
        <div class="value">{{ stats.total }}</div>
      </div></div>
      <div class="b-3 bezel stat rise in"><div class="core">
        <div class="label">在用</div>
        <div class="value" style="color:var(--accent-2)">{{ stats.active }}</div>
      </div></div>
      <div class="b-3 bezel stat rise in"><div class="core">
        <div class="label">闲置 / 维修</div>
        <div class="value" style="color:var(--warn)">{{ stats.idle }}</div>
      </div></div>
      <div class="b-3 bezel stat rise in"><div class="core">
        <div class="label">涉及项目</div>
        <div class="value">{{ stats.projects }}</div>
      </div></div>
    </div>

    <!-- 筛选 -->
    <div class="bezel rise in" style="margin-bottom:18px"><div class="core">
      <div style="display:flex;gap:14px;flex-wrap:wrap;align-items:center">
        <div class="msearch bezel" style="max-width:420px;margin:0"><div class="core">
          <svg width="14" height="14" viewBox="0 0 16 16" fill="none" style="flex:none"><circle cx="7" cy="7" r="4.5" stroke="var(--faint)" stroke-width="1.4"/><path d="m10.5 10.5 3 3" stroke="var(--faint)" stroke-width="1.4" stroke-linecap="round"/></svg>
          <input v-model="q" class="msearch-inp" placeholder="搜索型号 / 使用人 / 项目 / IP / 备注…" autocomplete="off">
        </div></div>
        <select v-model="fProject" class="inp" style="width:auto;padding:9px 14px">
          <option value="">全部项目</option>
          <option v-for="p in projects" :key="p" :value="p">{{ p }}</option>
        </select>
        <div class="mselect" style="flex:1">
          <button class="mpill" :class="{ on: !fType }" @click="fType = ''">全部类型</button>
          <button v-for="t in types" :key="t" class="mpill" :class="{ on: fType === t }" @click="fType = fType === t ? '' : t">{{ t }}</button>
        </div>
      </div>
      <div class="mselect" style="margin-top:10px">
        <button class="mpill all" :class="{ on: !fStatus }" @click="fStatus = ''">全部状态</button>
        <button v-for="s in ['在用', '闲置', '维修', '报废']" :key="s" class="mpill" :class="{ on: fStatus === s }" @click="fStatus = fStatus === s ? '' : s">{{ s }}</button>
        <span style="margin-left:auto;align-self:center;font-size:12px;color:var(--faint)">
          {{ filtered.length === assets.length ? `共 ${assets.length} 台` : `符合筛选 ${filtered.length} / ${assets.length} 台` }}
        </span>
      </div>
    </div></div>

    <!-- 台账表格 -->
    <div class="bezel rise in"><div class="core" style="padding:0">
      <div class="atable-wrap">
        <div v-if="loading" class="loading">加载中…</div>
        <div v-else-if="!filtered.length" class="loading">{{ assets.length ? '没有符合筛选条件的设备' : '暂无资产，点击右上角「新增设备」或「导入」开始建档' }}</div>
        <table v-else class="atable">
          <thead>
            <tr>
              <th
                v-for="c in SORT_COLS" :key="c.key"
                class="sortable" :class="{ on: sortKey === c.key }"
                :title="`按${c.label}分组排序`" @click="sortBy(c.key)"
              >{{ c.label }}{{ arw(c.key) }}</th>
              <th>密码</th>
              <th class="sortable" :class="{ on: sortKey === 'note' }" title="按备注排序" @click="sortBy('note')">备注{{ arw('note') }}</th>
              <th>主码流</th><th>辅码流</th><th v-if="!readOnly" style="text-align:right">操作</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="a in filtered" :key="a.id">
              <td><span class="chip" :style="{ color: STATUS_COLOR[a.status], background: STATUS_BG[a.status], borderColor: 'transparent' }">{{ a.status }}</span></td>
              <td><span class="chip">{{ a.type }}</span></td>
              <td class="strong">{{ a.model || '—' }}</td>
              <td>{{ a.user || '—' }}</td>
              <td>{{ a.project || '—' }}</td>
              <td class="mono">{{ a.project_no || '—' }}</td>
              <td class="mono">
                <template v-if="readOnly"><span class="dim" title="普通用户无权查看 IP">已隐藏</span></template>
                <template v-else>{{ a.ip || '—' }}</template>
              </td>
              <td class="mono">{{ a.username || '—' }}</td>
              <td>
                <template v-if="readOnly"><span class="dim" title="普通用户无权查看密码">已隐藏</span></template>
                <template v-else-if="a.password">
                  <div style="display:flex;align-items:center;gap:4px;white-space:nowrap">
                    <span class="mono" style="cursor:pointer" :title="shown[a.id] ? '点击隐藏' : '点击显示'" @click="togglePw(a.id)">{{ shown[a.id] ? a.password : '••••••••' }}</span>
                    <button class="iact" style="padding:1px 8px" @click="togglePw(a.id)">{{ shown[a.id] ? '隐藏' : '显示' }}</button>
                    <button class="iact" style="padding:1px 8px" @click="copy(a.password, '密码')">复制</button>
                  </div>
                </template>
                <template v-else>—</template>
              </td>
              <td class="dim">{{ a.note || '—' }}</td>
              <td class="mono" style="white-space:nowrap">
                <template v-if="a.main_stream">
                  <span :title="a.main_stream">{{ trunc(a.main_stream) }}</span>
                  <button class="iact" style="margin-left:4px;padding:1px 8px" @click="copy(a.main_stream, '主码流')">复制</button>
                </template>
                <template v-else>—</template>
              </td>
              <td class="mono" style="white-space:nowrap">
                <template v-if="a.sub_stream">
                  <span :title="a.sub_stream">{{ trunc(a.sub_stream) }}</span>
                  <button class="iact" style="margin-left:4px;padding:1px 8px" @click="copy(a.sub_stream, '辅码流')">复制</button>
                </template>
                <template v-else>—</template>
              </td>
              <td v-if="!readOnly" style="text-align:right;white-space:nowrap">
                <button class="iact" @click="openEdit(a)">编辑</button>
                <button class="iact del" style="margin-left:6px" @click="confirmDel(a)">删除</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div></div>

    <!-- 新增 / 编辑 -->
    <div class="modal-mask" :class="{ show: editModal.show }" @click.self="!editModal.busy && (editModal.show = false)">
      <div class="modal bezel" style="width:min(620px,100%)"><div class="core">
        <h3>{{ editModal.id ? '编辑设备' : '新增设备' }}</h3>
        <div class="msub">{{ editModal.id ? '修改后立即保存到中心节点' : '录入设备台账信息' }}</div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:0 18px">
          <div class="field">
            <label>设备类型</label>
            <ComboSelect v-model="form.type" :options="typeSuggest" placeholder="如 显示器 / 工控机" />
          </div>
          <div class="field">
            <label>设备型号</label>
            <ComboSelect v-model="form.model" :options="modelSuggest" placeholder="如 Dell UltraSharp U2725QE" />
          </div>
          <div class="field">
            <label>设备使用人</label>
            <input v-model="form.user" class="inp" placeholder="如 张三" autocomplete="off">
          </div>
          <div class="field">
            <label>状态</label>
            <div class="mselect">
              <button v-for="s in STATUS" :key="s" type="button" class="mpill" :class="{ on: form.status === s }" @click="form.status = s">{{ s }}</button>
            </div>
          </div>
          <div class="field">
            <label>对应项目</label>
            <ComboSelect v-model="form.project" :options="projects" placeholder="如 巡检机器人" @change="fillProjectNo" />
          </div>
          <div class="field">
            <label>项目工号</label>
            <ComboSelect v-model="form.project_no" :options="projectNoSuggest" placeholder="如 1008000086" mono />
          </div>
          <div class="field">
            <label>对应 IP（可选）</label>
            <input v-model="form.ip" class="inp mono" placeholder="如 192.168.1.100" autocomplete="off">
          </div>
          <div class="field">
            <label>登录用户名（可选）</label>
            <input v-model="form.username" class="inp mono" placeholder="设备登录账号" autocomplete="off">
          </div>
          <div class="field">
            <label>密码（可选）</label>
            <input v-model="form.password" class="inp mono" placeholder="保存后默认遮蔽显示" autocomplete="off">
          </div>
          <div class="field">
            <label>备注（可选）</label>
            <input v-model="form.note" class="inp" placeholder="如 cctv1 / 机器人1" autocomplete="off">
          </div>
          <div class="field">
            <label>主码流（可选）</label>
            <input v-model="form.main_stream" class="inp mono" placeholder="如 rtsp://admin:pwd@192.168.1.64:554/Streaming/Channels/101" autocomplete="off">
          </div>
          <div class="field">
            <label>辅码流（可选）</label>
            <input v-model="form.sub_stream" class="inp mono" placeholder="如 rtsp://admin:pwd@192.168.1.64:554/Streaming/Channels/102" autocomplete="off">
          </div>
        </div>
        <div class="actions">
          <button class="btn ghost sm" :disabled="editModal.busy" @click="editModal.show = false"><span>取消</span></button>
          <button class="btn sm" :disabled="!formValid || editModal.busy" @click="saveAsset"><span>{{ editModal.busy ? '保存中…' : '保存' }}</span></button>
        </div>
      </div></div>
    </div>

    <!-- 删除确认 -->
    <div class="modal-mask" :class="{ show: delModal.show }">
      <div class="modal bezel"><div class="core">
        <h3>删除设备</h3>
        <div class="msub">从台账中删除该条记录，不影响设备本身</div>
        <div style="font-size:13px;color:var(--muted);margin-bottom:22px">将删除 <b style="color:var(--text)">{{ delModal.label }}</b></div>
        <div class="actions">
          <button class="btn ghost sm" @click="delModal.show = false"><span>取消</span></button>
          <button class="btn danger sm" :disabled="delModal.busy" @click="doDel"><span>{{ delModal.busy ? '删除中…' : '确认删除' }}</span></button>
        </div>
      </div></div>
    </div>

    <!-- 批量导入（CSV 上传 / JSON 粘贴） -->
    <div class="modal-mask" :class="{ show: impModal.show }" @click.self="!impModal.busy && (impModal.show = false)">
      <div class="modal bezel" style="width:min(680px,100%)"><div class="core" style="max-height:88vh;overflow-y:auto">
        <h3>批量导入资产</h3>
        <div class="msub">上传 Excel（.xlsx / .xls）或 CSV 文件，或粘贴 JSON 数组</div>

        <!-- CSV 拖拽 / 选择区 -->
        <div
          class="csv-drop" :class="{ over: dragOver }"
          @click="fileInput?.click()"
          @dragover.prevent="dragOver = true"
          @dragleave.prevent="dragOver = false"
          @drop.prevent="onDrop"
        >
          <svg width="22" height="22" viewBox="0 0 16 16" fill="none" style="margin:0 auto 8px;display:block;color:var(--accent)">
            <path d="M8 11V2.8M5.2 5.4 8 2.6l2.8 2.8" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M2.8 10.2v2A1.6 1.6 0 0 0 4.4 13.8h7.2a1.6 1.6 0 0 0 1.6-1.6v-2" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/>
          </svg>
          <div style="font-size:13.5px;color:var(--text)">点击选择 Excel / CSV 文件，或拖拽到此处</div>
          <div style="font-size:11.5px;color:var(--faint);margin-top:6px;line-height:1.7">
            支持 .xlsx / .xls / .csv（自动识别 UTF-8 / GBK 编码）。自动跳过顶部标题行，表头模糊匹配：设备类型 / 设备型号 / 设备使用人 / 对应项目 / 项目工号 / 对应IP / 用户名 / 密码 / 状态 / 备注 / 主码流 / 辅码流；与库中已有设备 **IP 相同**的行自动跳过，无 IP 的行始终导入
          </div>
          <input ref="fileInput" type="file" accept=".xlsx,.xls,.xlsm,.csv,.txt" style="display:none" @change="e => { handleFile(e.target.files[0]); e.target.value = '' }">
        </div>
        <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px">
          <button class="expand-btn" style="padding:2px 0" @click="downloadTemplate">↓ 下载导入模板（含示例行）</button>
          <span v-if="impModal.fileName" style="font-size:11.5px;color:var(--faint)">{{ impModal.fileName }}</span>
        </div>

        <!-- 解析错误 / 提示 -->
        <div v-if="impModal.error" style="color:var(--danger);font-size:12.5px;margin-top:10px">✕ {{ impModal.error }}</div>
        <div v-if="impModal.notice" style="color:var(--accent-2);font-size:12px;margin-top:8px">ℹ {{ impModal.notice }}</div>

        <!-- 解析预览 -->
        <div v-if="impModal.items.length" style="margin-top:14px">
          <div style="font-size:13px;color:var(--accent-2)">✓ 解析成功：{{ impModal.items.length }} 条记录 · 已识别字段 {{ impModal.mapped.join('、') }}</div>
          <div v-if="impModal.unmapped.length" style="font-size:11.5px;color:var(--warn);margin-top:4px">未识别的列（已忽略）：{{ impModal.unmapped.join('、') }}</div>
          <div class="atable-wrap" style="margin-top:10px;max-height:180px;overflow-y:auto">
            <table class="atable" style="min-width:0">
              <thead><tr><th>类型</th><th>型号</th><th>使用人</th><th>项目</th><th>IP</th><th>状态</th></tr></thead>
              <tbody>
                <tr v-for="(a, i) in impModal.items.slice(0, 8)" :key="i">
                  <td>{{ a.type || '—' }}</td>
                  <td class="strong">{{ a.model || '—' }}</td>
                  <td>{{ a.user || '—' }}</td>
                  <td>{{ a.project || '—' }}</td>
                  <td class="mono">{{ a.ip || '—' }}</td>
                  <td>{{ a.status || '在用' }}</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div v-if="impModal.items.length > 8" style="font-size:11px;color:var(--faint);margin-top:4px">…其余 {{ impModal.items.length - 8 }} 条已省略，导入后可见</div>
          <label style="display:flex;align-items:center;gap:8px;margin-top:14px;font-size:12.5px;color:var(--muted);cursor:pointer;user-select:none">
            <input type="checkbox" v-model="impModal.wipe" style="accent-color:var(--accent);width:14px;height:14px;cursor:pointer">
            覆盖导入（清空现有 {{ assets.length }} 条记录后重新导入）
          </label>
        </div>

        <!-- JSON 粘贴（高级） -->
        <details style="margin-top:14px">
          <summary style="font-size:12.5px;color:var(--muted);cursor:pointer;user-select:none">或粘贴 JSON 数组（高级）</summary>
          <textarea v-model="impModal.jsonText" class="inp mono" rows="5" style="resize:vertical;margin-top:10px" placeholder='[{"type": "显示器", "model": "Dell U2725QE", "user": "南俊宇", "project": "巡检机器人"}]' spellcheck="false"></textarea>
        </details>

        <div class="actions">
          <button class="btn ghost sm" :disabled="impModal.busy" @click="impModal.show = false"><span>取消</span></button>
          <button class="btn sm" :disabled="impModal.busy || (!impModal.items.length && !impModal.jsonText.trim())" @click="doImport">
            <span>{{ impModal.busy ? '导入中…' : (impModal.items.length ? `导入 ${impModal.items.length} 条` : '导入') }}</span>
          </button>
        </div>
      </div></div>
    </div>
  </section>
</template>
