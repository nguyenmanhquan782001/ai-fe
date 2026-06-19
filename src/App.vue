<script setup lang="ts">
import { ref } from "vue";
import axios from "axios";

const message = ref("");
const answer = ref("");
const loading = ref(false);

const sendMessage = async () => {
  if (!message.value.trim()) return;

  loading.value = true;
  answer.value = "";

  try {
    const response = await axios.post("http://127.0.0.1:8000/chat", {
      message: message.value,
    });

    answer.value = response.data.answer;
  } catch (error) {
    answer.value = "Không gọi được backend.";
  } finally {
    loading.value = false;
  }
};
</script>

<template>
  <main class="container">
    <h1>AI HR Assistant</h1>

    <textarea
      v-model="message"
      rows="5"
      placeholder="Nhập câu hỏi..."
    />

    <button @click="sendMessage" :disabled="loading">
      {{ loading ? "Đang hỏi..." : "Gửi" }}
    </button>

    <div v-if="answer" class="answer">
      {{ answer }}
    </div>
  </main>
</template>

<style scoped>
.container {
  max-width: 720px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

textarea {
  width: 100%;
  padding: 12px;
  font-size: 16px;
}

button {
  margin-top: 12px;
  padding: 10px 20px;
}

.answer {
  margin-top: 24px;
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  white-space: pre-wrap;
}
</style>