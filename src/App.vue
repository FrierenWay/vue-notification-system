<template>
  <div class="ui container">
    <h1>Уведомления</h1>

    <Notification type="success">
      <p>
        Отлично! Вы выиграли приз!</p>
    </Notification>

    <Notification type="info">
      <h3>Напоминание</h3>
      <p>В 10:00 встреча с руководителем проекта.</p>
    </Notification>

    <Notification type="error">
      <p>Ошибка! Ваш рейс был отменен :(</p>
    </Notification>
  </div>
</template>

<script setup>
// Импортируем наш новый компонент
import Notification from './components/Notification.vue';
</script>