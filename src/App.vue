<script setup>
  import { ref } from 'vue'

  // Упражнение 1
  const name = ref('Алина')
  const university = ref('НИТУ МИСИС')
  const course = ref('2 курс')
  const changed = ref(false)

  function changeTitle() {
    changed.value = true
  }

  // Упражнение 2
  const points = ref(0)
  const step = ref(1)
  const MAX_POINTS = 20

  function addPoint() {
    points.value = Math.min(points.value + step.value, MAX_POINTS)
  }

  function removePoint() {
    if (points.value > 0){
      points.value = Math.max(points.value - step.value, 0)
    }
  }

  // Упражнение 3
  const username = ref('')

  // Упражнение 4
  const isDark = ref(false)

  function toggleTheme() {
    isDark.value = !isDark.value
  }

</script>

<template>
  <main class="page">

    <h1>VUE-project 1</h1>
    <div class="content">
      <div class="block">
        <h2>Упражнение 1</h2>
      
        <h1>{{ changed ? 'Заголовок изменен' : name }}</h1>
        <p>{{ university }}</p>
        <p>Курс: {{ course }}</p>
        <button @click="changeTitle">Изменить заголовок</button>
      </div>
      
      <div class="block">
        <h2>Упражнение 2</h2>
        <div class='points'>
          <button :disabled="points === 0" @click="removePoint">Уменьшить</button>
          <span :class="{ full: points === MAX_POINTS, empty: points ===0}">
            {{ points }}/{{ MAX_POINTS }}
          </span>
          <button :disabled="points === MAX_POINTS" @click="addPoint">Увеличить</button>
        </div>
        <label>
          Шаг:
          <input v-model.number="step" type="number" min="1">
        </label>
      </div>

      <div class="block">
        <h2>Упражнение 3</h2>
        <input v-model.trim="username" type="text" placeholder="Введите имя">
        <p>Привет, {{ username }}!</p>
        <p>
          Количество символов:
          <span :class="{red: username.length >=12}">{{ username.length }}</span>
        </p>
        <button :disabled="username.length < 4">Регистрация</button>
      </div>

      <div class="block">
        <h2>Упражнение 4</h2>
        <div class="box" :class="{ dark: isDark }">
          Я меняюсь
        </div>
        <button @click="toggleTheme">
          {{ isDark ? 'Включить светлый режим' : 'Включить тёмный режим' }}
        </button>
      </div>
    </div>
    

  </main>
</template>

<style scoped>
  .page {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    flex-direction: column;
    align-items: center;
    padding: 80px;
    gap: 40px;
    background-color: rgb(246, 210, 216);
  }
  .content {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 40px;
  }
  .block {
    width: 300px;
    display: flex;
    flex-direction: column;
    align-items: center;
    height: 360px;
    padding: 20px;
    background-color:white;
    text-align: center;
    gap: 10px;
  }
  button {
    padding: 8px 16px;
    cursor: pointer;
  }
  .points { 
    display: flex; 
    align-items: center; 
    gap: 14px; 
    margin: 16px 0; 
  }
  .points span { 
    min-width: 70px; 
    text-align: center; 
    font-size: 1.4rem; 
  }
  input {
    width: 200px;
    padding: 8px;
  }
  .red {
    color: red;
    font-weight: bold;
  }
  .box {
    width: 100%;
    height: 200px;
    display: flex;
    justify-content: center;
    align-items: center;
  }
  .dark {
    background-color: black;
    color: azure;
  }
</style>
