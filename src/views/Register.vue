<template>
  <div class="register">
    <h2>Criar conta</h2>

    <input v-model="email" placeholder="Email" />
    <input v-model="password" type="password" placeholder="Senha" />
    <input
      v-model="passwordConfirmation"
      type="password"
      placeholder="Confirmar senha"
    />

    <button @click="register">Registrar</button>

    <p>
      Já tem conta?
      <router-link to="/login">Entrar</router-link>
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import api from '@/services/api'

const email = ref('')
const password = ref('')
const passwordConfirmation = ref('')
const router = useRouter()

const register = async () => {
  try {
    await api.post('/register', {
      user: {
        email: email.value,
        password: password.value,
        password_confirmation: passwordConfirmation.value
      }
    })

    alert('Conta criada com sucesso!')
    router.push('/login')
  } catch (err) {
    alert('Erro ao criar conta')
  }
}
</script>
