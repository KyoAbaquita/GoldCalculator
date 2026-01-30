<script setup>
import { ref } from 'vue'
import Login from './components/Login.vue'
import Register from './components/Register.vue'
import GoldCalculator from './components/GoldCalculator.vue'

const isLoggedIn = ref(!!localStorage.getItem('user'))
const showRegister = ref(false)

// Get user info from localStorage
const user = ref(localStorage.getItem('user') ? JSON.parse(localStorage.getItem('user')) : null)

const handleLogin = () => {
  user.value = JSON.parse(localStorage.getItem('user'))
  isLoggedIn.value = true
}

const logout = () => {
  localStorage.removeItem('user')
  user.value = null
  isLoggedIn.value = false
}
</script>

<template>
  <div class="app-container">

    <!-- Header -->
    <header class="app-header" v-if="isLoggedIn">
      <h1>Gold Calculator</h1>
      <div class="user-info">
        <button @click="logout">Logout</button>
      </div>
    </header>

    <!-- Auth -->
    <div v-if="!isLoggedIn" class="auth-container">
      <Login v-if="!showRegister" @login="handleLogin" />
      <Register v-if="showRegister" />
      <p class="toggle-link">
        <a href="#" @click.prevent="showRegister = !showRegister">
          {{ showRegister ? 'Back to Login' : 'Create Account' }}
        </a>
      </p>
    </div>

    <!-- Gold Calculator -->
    <GoldCalculator v-if="isLoggedIn" />
  </div>
</template>

<style scoped>
.app-container {
  font-family: Arial, sans-serif;
  min-height: 100vh;
  background: #f4f4f4;
}

/* Header style */
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: #c9a200;
  color: #fff;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.app-header h1 {
  margin: 0;
  font-size: 1.8em;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
}

.user-info span {
  font-weight: bold;
}

.user-info button {
  padding: 6px 15px;
  border: none;
  border-radius: 6px;
  background: #fff;
  color: #c9a200;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

.user-info button:hover {
  background: #f0f0f0;
}

/* Auth container center */
.auth-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 50px;
}

.toggle-link {
  margin-top: 10px;
}

.toggle-link a {
  text-decoration: none;
  color: #0077ff;
  font-weight: bold;
}

.toggle-link a:hover {
  text-decoration: underline;
}
</style>
