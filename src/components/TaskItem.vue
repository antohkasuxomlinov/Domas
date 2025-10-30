<!-- src/components/TaskItem.vue -->
<script setup>
// Принимаем один объект задачи через props
defineProps({
  task: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div style="border: 1px solid #ccc; padding: 16px; margin: 10px 0; border-radius: 8px;">
    <h3>{{ task.title }}</h3>
    <p>{{ task.text }}</p>
  </div>
</template>
