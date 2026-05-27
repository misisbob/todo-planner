<template>
  <div class="row justify-content-center mb-4">
    <div class="col-12 col-md-8 col-lg-6">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">Добавить задачу</h5>
          <div class="mb-3">
            <input
              v-model="newTitle"
              type="text"
              class="form-control"
              placeholder="Название задачи"
            />
          </div>
          <div class="mb-3">
            <select v-model="newPriority" class="form-select">
              <option value="высокий">Высокий</option>
              <option value="средний">Средний</option>
              <option value="низкий">Низкий</option>
            </select>
          </div>
          <button
            class="btn btn-success w-100"
            @click="submit"
            :disabled="!newTitle.trim()"
          >
            Добавить
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AddTask',
  data() {
    return {
      newTitle: '',
      newPriority: 'средний'
    }
  },
  methods: {
    submit() {
      if (!this.newTitle.trim()) return
      this.$emit('add-task', {
        title: this.newTitle.trim(),
        priority: this.newPriority
      })
      this.newTitle = ''
      this.newPriority = 'средний'
    }
  }
}
</script>