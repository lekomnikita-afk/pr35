<template>
    <div class="page">
      <h1>Профиль пользователя</h1>
      <p>Роль: <strong>{{ authStore.role }}</strong></p>
  
      <!-- Кнопка только для админов -->
      <div v-if="authStore.isAdmin" style="margin-bottom: 1rem;">
        <button @click="goToAdmin" class="btn-admin">
          Перейти в панель администратора
        </button>
      </div>
  
      <!-- Блок смены пароля (индивидуальное задание) -->
      <div class="password-section">
        <h3>Смена пароля</h3>
        <form @submit.prevent="handlePasswordChange">
          <div class="form-group">
            <label>Текущий пароль</label>
            <input v-model="passwords.old" type="password" class="form-input" placeholder="Введите старый пароль" />
          </div>
          <div class="form-group">
            <label>Новый пароль</label>
            <input v-model="passwords.new" type="password" class="form-input" placeholder="Введите новый пароль" />
          </div>
          <button type="submit" class="btn-save">Изменить пароль</button>
        </form>
        <p v-if="passwordSuccess" class="success-message">{{ passwordSuccess }}</p>
        <p v-if="passwordError" class="error-message">{{ passwordError }}</p>
      </div>
  
      <button @click="logout" class="btn-danger">Выйти</button>
    </div>
  </template>
  
  <script setup>
  import { reactive, ref } from 'vue'
  import { useAuthStore } from '../stores/auth'
  import { useRouter } from 'vue-router'
  
  const authStore = useAuthStore()
  const router = useRouter()
  
  const passwords = reactive({
    old: '',
    new: ''
  })
  const passwordSuccess = ref('')
  const passwordError = ref('')
  
  const handlePasswordChange = () => {
    passwordSuccess.value = ''
    passwordError.value = ''
  
    try {
      const message = authStore.changePassword(passwords.old.trim(), passwords.new.trim())
      passwordSuccess.value = message // Выведет: "Пароль изменён"
      passwords.old = ''
      passwords.new = ''
    } catch (err) {
      passwordError.value = err.message
    }
  }
  
  const logout = () => {
    authStore.logout()
    router.push('/login')
  }
  
  const goToAdmin = () => {
    router.push('/admin')
  }
  </script>
  
  <style scoped>
  .page { max-width: 450px; margin: 2rem auto; }
  .btn-admin { background: #3b82f6; color: white; padding: 0.7rem 1rem; border: none; border-radius: 4px; cursor: pointer; }
  .btn-danger { margin-top: 1.5rem; padding: 0.7rem 1rem; background: #ef4444; color: white; border: none; border-radius: 4px; cursor: pointer; }
  .password-section { margin-top: 1.5rem; padding: 1rem; border: 1px solid #e5e7eb; border-radius: 6px; background: #fafafa; }
  .form-group { margin-bottom: 0.8rem; }
  .form-group label { display: block; margin-bottom: 0.3rem; font-size: 0.9rem; }
  .form-input { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
  .btn-save { padding: 0.6rem 1rem; background: #10b981; color: white; border: none; border-radius: 4px; cursor: pointer; }
  .success-message { color: #059669; font-weight: bold; margin-top: 0.7rem; }
  .error-message { color: #dc2626; margin-top: 0.7rem; }
  </style>
  