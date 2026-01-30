<script setup>
import { ref } from 'vue'
const emit = defineEmits(['login'])

const email = ref('')
const password = ref('')

const login = () => {
  const user = JSON.parse(localStorage.getItem('user'))
  if (user && user.email === email.value && user.password === password.value) {
    emit('login')
  } else {
    alert('Invalid credentials')
  }
}
</script>

<template>
  <div class="auth-card">
    <h2>Login</h2>
    <input v-model="email" type="email" placeholder="Email" />
    <input v-model="password" type="password" placeholder="Password" />
    <button @click="login">Login</button>
  </div>
</template>

<style scoped>
.auth-card {
  max-width: 400px;
  margin: 20px auto;
  padding: 25px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 6px 20px rgba(0,0,0,0.1);
  text-align: center;
}

.auth-card h2 {
  color: #c9a200;
  margin-bottom: 20px;
}

.auth-card input {
  width: 100%;
  padding: 12px;
  margin-bottom: 15px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

.auth-card button {
  width: 100%;
  padding: 12px;
  border: none;
  background: #c9a200;
  color: white;
  font-weight: bold;
  border-radius: 6px;
  cursor: pointer;
}

.auth-card button:hover {
  background: #b38c00;
}
</style>
