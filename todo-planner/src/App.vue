<template>
  <div class="container mt-4">
    <h1 class="mb-4 d-none d-md-block">Мой планировщик дел</h1>
    <h3 class="mb-4 d-md-none">Планировщик</h3>

    <p class="lead text-center text-md-start">
      Выполнено задач: {{ completedCount }} из {{ tasks.length }}
    </p>

    <AddTask @add-task="addNewTask" />

    <div v-if="tasks.length === 0" class="alert alert-info mt-3">
      Список задач пуст. Добавьте новую задачу!
    </div>

    <TaskList
      v-else
      :tasks="tasks"
      @toggle-task="toggleComplete"
      @delete-task="deleteTask"
    />
  </div>
</template>

<script>
import TaskList from './components/TaskList.vue'
import AddTask from './components/AddTask.vue'

export default {
  name: 'App',
  components: {
    TaskList,
    AddTask
  },
  data() {
    return {
      tasks: [
        { id: 1, title: 'Купить продукты', completed: false, priority: 'высокий' },
        { id: 2, title: 'Сделать зарядку', completed: false, priority: 'средний' },
        { id: 3, title: 'Прочитать книгу', completed: false, priority: 'низкий' },
        { id: 4, title: 'Позвонить другу', completed: false, priority: 'высокий' },
        { id: 5, title: 'Убраться в комнате', completed: false, priority: 'низкий' }
      ],
      nextId: 6
    }
  },
  computed: {
    completedCount() {
      return this.tasks.filter(task => task.completed).length
    }
  },
  methods: {
    addNewTask(newTask) {
      this.tasks.push({
        id: this.nextId++,
        title: newTask.title,
        completed: false,
        priority: newTask.priority
      })
    },
    toggleComplete(index) {
      this.tasks[index].completed = !this.tasks[index].completed
    },
    deleteTask(index) {
      this.tasks.splice(index, 1)
    }
  }
}
</script>