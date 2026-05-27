<template>
  <div class="row">
    <div
      v-for="(task, index) in tasks"
      :key="task.id"
      class="col-12 col-md-6 col-lg-4 mb-3"
    >
      <div class="card h-100" :class="{ 'border-success': task.completed }">
        <div class="card-body">
          <h5
            class="card-title text-center text-md-start"
            :class="{ 'text-decoration-line-through': task.completed }"
            :title="'Задача: ' + task.title"
          >
            {{ task.title }}
          </h5>
          <p class="card-text">
            Приоритет: {{ task.priority }}<br />
            Статус: {{ task.completed ? 'Выполнено' : 'Активно' }}
          </p>
          <button
            class="btn btn-success me-2"
            @click="$emit('toggle-task', index)"
          >
            {{ task.completed ? 'Сделано' : 'Выполнить' }}
          </button>
          <button
            class="btn btn-danger"
            @click="$emit('delete-task', index)"
          >
            Удалить
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskList',
  props: {
    tasks: Array
  },
  emits: ['toggle-task', 'delete-task']
}
</script>