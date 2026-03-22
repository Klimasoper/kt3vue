<template>
  <div class="comment-item">
    <div class="comment-text-box">
      <p class="comment-text">{{ comment.text }}</p>
    </div>
    <button class="btn btn-red" @click="$emit('delete')">Удалить</button>
  </div>
</template>

<script setup lang="ts">
import type { Comment } from '@/store/usePostsStore'

defineProps<{ comment: Comment }>()
defineEmits<{ delete: [] }>()
</script>

<style scoped>
.comment-item {
  display: flex;
  align-items: center;
  gap: 12px;
}

.comment-text-box {
  flex: 1;
  background: #fff;
  border: 2px solid #6C9EFF96;
  border-radius: 12px;
  padding: 8px 16px;
}

.comment-text {
  font-size: 17px;
  color: #3D4766;
  margin: 0;
  line-height: 1.5;
}

.btn {
  border: none;
  border-radius: 10px;
  padding: 9px 24px;
  font-size: 17px;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
  transition: opacity 0.15s;
}

.btn:hover {
  opacity: 0.85;
}

.btn-red {
  background: #FF218B;
  color: #fff;
}
</style>
