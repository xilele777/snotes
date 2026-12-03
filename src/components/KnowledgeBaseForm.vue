<script setup lang="ts">
import { ref, watch } from 'vue'
import type { KnowledgeBaseMeta } from '../../shared/knowledge-base'
import NativeDialog from './NativeDialog.vue'
const props = defineProps<{ open: boolean; initial?: KnowledgeBaseMeta; error?: string; busy?: boolean }>()
const emit = defineEmits<{ save: [KnowledgeBaseMeta]; close: [] }>()
const name = ref('')
const description = ref('')
const icon = ref('📚')
watch(() => props.open, open => {
  if (open) { name.value = props.initial?.name ?? ''; description.value = props.initial?.description ?? ''; icon.value = props.initial?.icon ?? '📚' }
}, { immediate: true })
function save() {
  if (!name.value.trim() || props.busy) return
  emit('save', { name: name.value.trim(), description: description.value, icon: icon.value, ord: props.initial?.ord ?? 0, invalid: props.initial?.invalid ?? 0 })
}
</script>
<template>
  <Teleport to="body">
    <NativeDialog :open="open" :aria-label="initial ? '编辑笔记本' : '新建笔记本'" @close="emit('close')">
      <form class="dialog kb-form" @submit.prevent="save">
        <h3 class="dialog-title">{{ initial ? '编辑笔记本' : '新建笔记本' }}</h3>
        <div class="kb-form-row">
          <label class="kb-form-icon">
            <span>图标</span>
            <input v-model="icon" class="dialog-input kb-icon-input" aria-label="笔记本图标" maxlength="32" />
          </label>
          <label class="kb-form-name">
            <span>名称</span>
            <input v-model="name" autofocus class="dialog-input" aria-label="笔记本名称" placeholder="例如：产品设计、读书笔记" maxlength="100" required />
          </label>
        </div>
        <label class="kb-form-field">
          <span>简介</span>
          <textarea v-model="description" class="dialog-input" aria-label="笔记本简介" placeholder="选填，简短说明用途" maxlength="2000" rows="3"></textarea>
        </label>
        <p v-if="error" class="kb-form-error" role="alert">{{ error }}</p>
        <div class="dialog-footer">
          <button type="button" class="dialog-btn cancel" :disabled="busy" @click="emit('close')">取消</button>
          <button class="dialog-btn ok" :disabled="!name.trim() || busy" :aria-busy="busy">{{ busy ? '保存中…' : '保存' }}</button>
        </div>
      </form>
    </NativeDialog>
  </Teleport>
</template>
<style scoped>
.kb-form { width: 440px; }
.kb-form-row { display: flex; gap: 12px; align-items: flex-end; margin-bottom: 16px; }
.kb-form-icon { width: 72px; flex: none; }
.kb-form-name { flex: 1; min-width: 0; }
.kb-form-field { display: block; }
.kb-form label > span { display: block; margin-bottom: 6px; color: var(--text-secondary); font-size: 12.5px; font-weight: 550; }
.kb-icon-input { text-align: center; font-size: 20px; padding: 0 6px; }
.kb-form-error { margin: 12px 0 0; font-size: 12.5px; color: var(--danger); }
</style>
