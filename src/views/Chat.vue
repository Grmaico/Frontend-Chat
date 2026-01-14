<template>
  <div class="chat">
    <h2>Chat</h2>

    <input v-model="receiver" placeholder="Email do destinatário" />
    <textarea v-model="content" placeholder="Mensagem"></textarea>

    <button @click="sendMessage">Enviar</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import api from '@/services/api'

const receiver = ref('')
const content = ref('')

const sendMessage = async () => {
  try {
    await api.post('/messages', {
      message: {
        receiver_email: receiver.value,
        content: content.value
      }
    })

    content.value = ''
    alert('Mensagem enviada')
  } catch {
    alert('Erro ao enviar mensagem')
  }
}
</script>
