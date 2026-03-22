<template>
  <div class="post-card">

    <!-- Текст поста -->
    <p class="post-text">{{ post.title }}</p>

    <!-- Разделитель -->
    <div class="divider"></div>

    <!-- Кнопки -->
    <div class="actions">
      <div class="actions-left">
        <button class="btn btn-blue" @click="toggleComments">Комментарии</button>
        <span class="comments-count">Количество комментариев — {{ post.comments.length }}</span>
      </div>
      <div class="actions-right">
        <button class="btn btn-blue" @click="openEdit">Изменить</button>
        <button class="btn btn-red" @click="store.deletePost(post.id)">Удалить</button>
      </div>
    </div>

    <!-- Секция комментариев -->
    <div v-if="isShow" class="comments-section">

      <!-- Форма нового комментария -->
      <div class="comment-form">
        <input
          v-model="newComment"
          type="text"
          placeholder="Новый комментарий..."
          class="text-input"
          @keydown.enter="submitComment"
        />
        <button class="btn btn-blue" @click="submitComment">Добавить</button>
      </div>

      <!-- Список комментариев -->
      <div v-if="post.comments.length" class="comments-list">
        <CommentItem
          v-for="comment in post.comments"
          :key="comment.id"
          :comment="comment"
          @delete="store.deleteComment(post.id, comment.id)"
        />
      </div>
      <p v-else class="no-comments">Нет комментариев. Будьте первым!</p>

      <!-- Кнопка скрыть -->
      <div class="hide-row">
        <button class="btn btn-outline" @click="toggleComments">Скрыть</button>
      </div>

    </div>
  </div>

  <!-- Модалка редактирования -->
  <AppModal v-model="editOpen">
    <div class="modal-body">
      <textarea
        v-model="editText"
        rows="3"
        class="edit-textarea"
        placeholder="Текст поста..."
      />
      <div class="modal-actions">
        <button class="btn btn-blue" @click="saveEdit">Подтвердить</button>
        <button class="btn btn-red" @click="closeEdit">Закрыть</button>
      </div>
    </div>
  </AppModal>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { usePostsStore } from '@/store/usePostsStore'
import type { Post } from '@/store/usePostsStore'
import AppModal from '@/components/ui/AppModal.vue'
import CommentItem from '@/components/CommentItem.vue'

const props = defineProps<{ post: Post }>()
const store = usePostsStore()

const isShow = ref(false)
function toggleComments() {
  isShow.value = !isShow.value
}

const newComment = ref('')
function submitComment() {
  const text = newComment.value.trim()
  if (!text) return
  store.addComment(props.post.id, text)
  newComment.value = ''
}

const editOpen = ref(false)
const editText = ref('')

function openEdit() {
  editText.value = props.post.title
  editOpen.value = true
}

function saveEdit() {
  const text = editText.value.trim()
  if (!text) return
  store.updatePost(props.post.id, text)
  editOpen.value = false
}

function closeEdit() {
  editOpen.value = false
}
</script>

<style scoped>
.post-card {
  background: #fff;
  border: 2px solid #6C9EFF96;
  border-radius: 16px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.post-text {
  font-size: 27px;
  color: #3D4766;
  line-height: 1.6;
  margin: 0;
}

.divider {
  height: 1px;
  background: #9CA3AF;
  margin: 0 16px;
}

.actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.actions-left {
  display: flex;
  align-items: center;
  gap: 16px;
}

.actions-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.comments-count {
  font-size: 17px;
  color: #3D4766;
  font-weight: 500;
}

/* Кнопки */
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

.btn-blue {
  background: #216CFF;
  color: #fff;
}

.btn-red {
  background: #FF218B;
  color: #fff;
}

.btn-outline {
  background: #216CFF;
  color: #fff;
  border: none;
}

/* Секция комментариев */
.comments-section {
  border-top: 1px solid #D0E4F4;
  padding-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.comment-form {
  display: flex;
  align-items: center;
  gap: 12px;
}

.text-input {
  flex: 1;
  border: 1px solid #9CA3AF;
  border-radius: 12px;
  padding: 8px 16px;
  font-size: 17px;
  color: #3D4766;
  outline: none;
  background: #fff;
}

.text-input::placeholder {
  color: #9CA3AF;
}

.comments-list {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.no-comments {
  font-size: 17px;
  color: #9CA3C2;
  font-style: italic;
  margin: 0;
}

.hide-row {
  display: flex;
  justify-content: flex-start;
}

/* Модалка */
.modal-body {
  padding: 28px 32px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.edit-textarea {
  width: 100%;
  resize: none;
  border: 1px solid #9CA3AF;
  border-radius: 12px;
  padding: 10px 16px;
  font-size: 22px;
  color: #3D4766;
  line-height: 1.5;
  outline: none;
  background: #fff;
  box-sizing: border-box;
  overflow: hidden;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}
</style>
