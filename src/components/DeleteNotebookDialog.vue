<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import NativeDialog from './NativeDialog.vue'
const props = defineProps<{ open: boolean; name: string; count: number; busy: boolean; error: string }>()
const emit = defineEmits<{ confirm: []; cancel: [] }>()
const input = ref('')
const matches = computed(() => input.value === props.name && !!props.name)
watch(() => props.open, () => { input.value = '' })
function cancel() { if (!props.busy) emit('cancel') }
function confirm() { if (matches.value && !props.busy) emit('confirm') }
</script>

<template>
  <Teleport to="body">
    <NativeDialog :open="open" aria-labelledby="delete-notebook-title" aria-describedby="delete-notebook-warning" :dismissible="!busy" @close="cancel">
      <div class="dialog delete-notebook-dialog" :aria-busy="busy">
        <h3 id="delete-notebook-title" class="dialog-title">永久删除笔记本</h3>
        <div id="delete-notebook-warning">
          <p class="delete-lead">「{{ name }}」及其中 <strong>{{ count }} 篇笔记</strong>将从所有设备永久删除，不进入回收站，无法撤销。</p>
          <p class="delete-shared-warning">正文与历史跨本引用均会同步清除，删除需保持联网。</p>
        </div>
        <label class="dialog-field">
          <span class="delete-confirm-label">请输入笔记本名称 <strong>{{ name }}</strong> 以确认</span>
          <input v-model="input" autofocus class="dialog-input" aria-label="确认笔记本名称" autocomplete="off" :disabled="busy" @keydown.enter.prevent="!$event.isComposing && confirm()" />
        </label>
        <p v-if="error" class="delete-error" role="alert">{{ error }}</p>
        <div class="dialog-footer">
          <button class="dialog-btn cancel" :disabled="busy" @click="cancel">取消</button>
          <button class="dialog-btn danger" :disabled="!matches || busy" @click="confirm">{{ busy ? '正在删除…' : '永久删除' }}</button>
        </div>
      </div>
    </NativeDialog>
  </Teleport>
</template>

<style scoped>
.delete-notebook-dialog { width: min(440px, calc(100vw - 32px)); }
.delete-lead { margin: 0 0 8px; font-size: 13px; line-height: 1.7; color: var(--text-primary); }
.delete-shared-warning { margin: 0; font-size: 12.5px; line-height: 1.65; color: var(--text-tertiary); }
.dialog-field { display: flex; flex-direction: column; gap: 7px; margin-top: 16px; font-size: 13px; }
.delete-confirm-label { color: var(--text-secondary); line-height: 1.6; overflow-wrap: anywhere; }
.delete-confirm-label strong { color: var(--text-primary); }
.delete-error { margin: 10px 0 0; font-size: 12.5px; color: var(--danger); }
.dialog-btn.danger { background: var(--danger); color: var(--on-danger); border-color: transparent; font-weight: 550; }
.dialog-btn.danger:hover:not(:disabled) { background: var(--danger-press); }
.dialog-btn:disabled { opacity: .45; cursor: not-allowed; }
</style>
