<script setup lang="ts">
import { ref, watch } from 'vue'
import NativeDialog from './NativeDialog.vue'
import { countWords } from '../../shared/derive'
import { fetchCloudHistory, listHistory, mergeHistory, type MergedHistoryEntry } from '../db/history'
import { fmtFull, fmtRelative } from '../format'
import type { LocalNote } from '../../shared/types'

/**
 * 正文历史弹窗：本机快照与云端快照合并显示，同一份正文两边都有时只列一条。
 * 云端拿不到（离线、旧服务端）时只显示本机部分。只读态无恢复按钮。
 */
const props = defineProps<{ open: boolean; note: LocalNote | undefined; readonly?: boolean }>()
const emit = defineEmits<{ close: []; restore: [body: string] }>()

/** 弹窗打开或正文变化（恢复之后）时重新读；展开预览的那条用 id 记，列表刷新后仍能对上。 */
const history = ref<MergedHistoryEntry[]>([])
const previewId = ref<string | null>(null)
const loadingCloud = ref(false)
const loadError = ref(false)
async function loadHistory() {
  const id = props.note?.id
  if (!props.open || !id) { history.value = []; previewId.value = null; loadError.value = false; return }
  loadError.value = false
  // 本机快照读取失败（库异常等）不能变成 unhandled rejection 让弹窗停在空白
  let local: Awaited<ReturnType<typeof listHistory>>
  try { local = await listHistory(id) } catch { loadError.value = true; history.value = []; return }
  if (props.note?.id !== id) return
  // 本机部分先显示，云端到了再合并进来
  history.value = mergeHistory(local, [])
  loadingCloud.value = true
  const cloud = await fetchCloudHistory(id)
  loadingCloud.value = false
  if (props.note?.id === id && props.open) history.value = mergeHistory(local, cloud)
}
watch(() => [props.open, props.note?.id, props.note?.update_time] as const, loadHistory, { immediate: true })

const words = (body: string) => countWords(body).words.toLocaleString('zh-CN')
const extraTime = (time: number) => {
  const full = fmtFull(time)
  return fmtRelative(time) === full ? '' : full
}
function togglePreview(key: string) {
  previewId.value = previewId.value === key ? null : key
}
const sourceLabel = (entry: MergedHistoryEntry) => entry.sources.map((s) => (s === 'local' ? '本机' : '云端')).join(' · ')
</script>

<template>
  <Teleport to="body">
    <NativeDialog :open="open" aria-label="历史版本" @close="emit('close')">
      <div class="dialog history-dialog">
        <h3 class="dialog-title">历史版本<span v-if="history.length" class="history-count">{{ history.length }} 条</span></h3>
        <p v-if="loadError" class="history-hint" role="alert">历史版本读取失败，请关闭后重试。</p>
        <p v-else-if="loadingCloud" class="history-hint">正在读取云端…</p>
        <section class="history" aria-label="历史版本列表">
          <p v-if="history.length === 0" class="history-empty">暂无历史版本。</p>
          <ul v-else class="history-list">
            <li v-for="entry in history" :key="entry.key" class="history-item" :class="{ open: previewId === entry.key }" :data-sources="entry.sources.join(' ')">
              <div class="history-row">
                <div class="history-meta">
                  <div class="history-meta-top">
                    <span class="history-time" :title="fmtFull(entry.time)">{{ fmtRelative(entry.time) }}</span>
                    <span class="history-source">{{ sourceLabel(entry) }}</span>
                  </div>
                  <span class="history-words">{{ words(entry.body) }} 字<template v-if="extraTime(entry.time)"> · {{ extraTime(entry.time) }}</template></span>
                </div>
                <div class="history-actions">
                  <button class="history-btn" type="button" :aria-expanded="previewId === entry.key" @click="togglePreview(entry.key)">{{ previewId === entry.key ? '收起' : '预览' }}</button>
                  <button v-if="!readonly" class="history-btn restore" type="button" data-op="restore" @click="emit('restore', entry.body)">恢复</button>
                </div>
              </div>
              <pre v-if="previewId === entry.key" class="history-preview">{{ entry.body }}</pre>
            </li>
          </ul>
        </section>
        <div class="dialog-footer">
          <button class="dialog-btn ok" @click="emit('close')">关闭</button>
        </div>
      </div>
    </NativeDialog>
  </Teleport>
</template>
