<script setup>
/** 可选可填的下拉输入：聚焦/点击即列出全部已有选项，输入时按内容过滤，仍允许输入新值 */
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue'

const props = defineProps({
  modelValue: { type: String, default: '' },
  options: { type: Array, default: () => [] },
  placeholder: { type: String, default: '' },
  mono: { type: Boolean, default: false }
})
const emit = defineEmits(['update:modelValue', 'change'])

const open = ref(false)
const typed = ref(false)      // 本次是否手动输入过：决定面板是「全部选项」还是「过滤后」
const active = ref(-1)        // 键盘高亮项
const root = ref(null)
const pop = ref(null)

// 去重 + 排序；未手动输入时始终给全部选项（避免被输入框里的旧值过滤掉）
const list = computed(() => {
  const all = [...new Set(props.options.filter(Boolean))].sort((a, b) => a.localeCompare(b, 'zh'))
  const q = String(props.modelValue || '').trim().toLowerCase()
  if (!typed.value || !q) return all
  return all.filter(o => o.toLowerCase().includes(q))
})

function show() {
  if (!open.value) typed.value = false
  open.value = true
  active.value = -1
}
function toggle() { open.value ? (open.value = false) : show() }

function pick(v) {
  emit('update:modelValue', v)
  emit('change', v)
  open.value = false
  typed.value = false
}

function onInput(e) {
  emit('update:modelValue', e.target.value)
  typed.value = true
  open.value = true
  active.value = -1
}

function onBlur(e) {
  // 选项上用 mousedown.prevent，点击选项不会触发关闭；其它地方失焦才关
  if (!root.value?.contains(e.relatedTarget)) open.value = false
}

function scrollActive() {
  nextTick(() => pop.value?.children?.[active.value]?.scrollIntoView({ block: 'nearest' }))
}

function onKey(e) {
  if (e.key === 'Escape') { open.value = false; return }
  if (!open.value && (e.key === 'ArrowDown' || e.key === 'Enter')) { show(); return }
  if (e.key === 'ArrowDown') {
    e.preventDefault()
    active.value = Math.min(list.value.length - 1, active.value + 1)
    scrollActive()
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    active.value = Math.max(0, active.value - 1)
    scrollActive()
  } else if (e.key === 'Enter' && active.value >= 0 && list.value[active.value]) {
    e.preventDefault()
    pick(list.value[active.value])
  }
}

const onDocDown = e => { if (open.value && !root.value?.contains(e.target)) open.value = false }
onMounted(() => document.addEventListener('mousedown', onDocDown))
onBeforeUnmount(() => document.removeEventListener('mousedown', onDocDown))
</script>

<template>
  <div ref="root" class="combo">
    <div class="combo-inp" :class="{ open }">
      <input
        class="inp" :class="{ mono }"
        :value="modelValue" :placeholder="placeholder"
        autocomplete="off"
        @input="onInput" @focus="show" @click="show" @keydown="onKey" @blur="onBlur"
      >
      <button type="button" class="combo-arw" tabindex="-1" aria-label="展开已有选项" @click="toggle">
        <svg width="10" height="10" viewBox="0 0 16 16" fill="none"><path d="M3 6l5 5 5-5" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
    </div>
    <div v-if="open && list.length" ref="pop" class="combo-pop">
      <button
        v-for="(o, i) in list" :key="o" type="button"
        class="combo-opt" :class="{ on: o === modelValue, act: i === active }"
        @mousedown.prevent="pick(o)"
      >{{ o }}</button>
    </div>
    <div v-else-if="open" class="combo-pop empty">暂无历史选项，直接输入即可</div>
  </div>
</template>
