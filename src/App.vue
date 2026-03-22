<template>
  <div class="page">
    <main class="container">

      <!-- Форма добавления поста -->
      <div class="card form-block">
        <input
          v-model="newPostText"
          type="text"
          placeholder="Новый пост..."
          class="text-input"
          @keydown.enter="submitPost"
        />
        <button class="btn btn-blue" @click="submitPost">Добавить</button>
      </div>

      <!-- Список постов -->
      <div class="posts-list">
        <PostCard
          v-for="post in store.posts"
          :key="post.id"
          :post="post"
        />
      </div>

      <!-- Пусто -->
      <div v-if="!store.posts.length" class="empty">
        <p>Записей пока нет. Добавьте первый пост выше.</p>
      </div>

    </main>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { usePostsStore } from '@/store/usePostsStore'
import PostCard from '@/components/PostCard.vue'

const store = usePostsStore()
const newPostText = ref('')

function submitPost() {
  const text = newPostText.value.trim()
  if (!text) return
  store.addPost(text)
  newPostText.value = ''
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #E1F8FF;
  padding: 40px 24px;
}

.container {
  max-width: 860px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-block {
  display: flex;
  align-items: center;
  gap: 16px;
}

.card {
  background: #fff;
  border: 2px solid #6C9EFF96;
  border-radius: 16px;
  padding: 14px 20px;
}

.text-input {
  flex: 1;
  border: 1px solid #9CA3AF;
  border-radius: 12px;
  padding: 14px 16px;
  font-size: 17px;
  color: #3D4766;
  outline: none;
  background: #fff;
}

.text-input::placeholder {
  color: #6B7280;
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

.btn-blue {
  background: #216CFF;
  color: #fff;
}

.posts-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.empty {
  text-align: center;
  padding: 60px 0;
  color: #3D6A9A;
  font-size: 18px;
}
</style>
