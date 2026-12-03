<script setup lang="ts">
import { computed } from 'vue'
import NativeDialog from './NativeDialog.vue'
import { fmtFull, fmtRelative } from '../format'
import type { LocalNote } from '../../shared/types'

const props = defineProps<{ open: boolean; note: LocalNote | undefined }>()
const emit = defineEmits<{ close: [] }>()

const rows = computed(() => {
  const n = props.note
  if (!n) return []
  const local = n.open_count ?? 0
  const others = n.open_others
  const lastOpen = Math.max(n.last_open_time ?? 0, n.open_others_time ?? 0)
  const dateRow = (label: string, ts: number) => {
    const full = fmtFull(ts)
    const rel = fmtRelative(ts)
    return { label, value: full, sub: rel !== full ? rel : '' }
  }
  const openFull = lastOpen ? fmtFull(lastOpen) : ''
  const openRel = lastOpen ? fmtRelative(lastOpen) : ''
  return [
    dateRow('创建时间', n.create_time),
    dateRow('更新时间', n.update_time),
    { label: '最近打开', value: openRel || '—', sub: openFull && openFull !== openRel ? openFull : '' },
    {
      label: '打开次数',
      value: others === undefined ? `${local} 次` : `${local + others} 次`,
      sub: others === undefined ? '' : `本机 ${local} · 其他设备 ${others}`,
    },
    {
      label: '内容版本',
      value: `v${n.version}`,
      sub: n.body_version ? `正文 v${n.body_version}` : '',
    },
  ]
})
</script>

<template>
  <Teleport to="body">
    <NativeDialog :open="open" aria-label="文档信息" @close="emit('close')">
      <div class="dialog info-dialog">
        <h3 class="dialog-title">文档信息</h3>
        <ul class="info-list">
          <li v-for="r in rows" :key="r.label">
            <span class="info-label">{{ r.label }}</span>
            <span class="info-value-group">
              <span class="info-value">{{ r.value }}</span>
              <span v-if="r.sub" class="info-sub">{{ r.sub }}</span>
            </span>
          </li>
        </ul>
        <div class="dialog-footer">
          <button class="dialog-btn ok" @click="emit('close')">关闭</button>
        </div>
      </div>
    </NativeDialog>
  </Teleport>
</template>
