<script setup>
import TaskItem from './components/TaskItem.vue'

// Массив дел (tasks)
const tasks = [
  { id: 1, title: 'Купить хлеб', text: 'Сходить в магазин и купить батон' },
  { id: 2, title: 'Погулять с собакой', text: 'Прогулка по парку 30 минут' },
  { id: 3, title: 'Сделать домашку', text: 'Закончить задание по Vue.js' }
]
</script>

<template>
  <div>
    <h1>Мой список дел</h1>
    <!-- Выводим каждую задачу через компонент TaskItem -->
    <TaskItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
    />
  </div>
</template>
