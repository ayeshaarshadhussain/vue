<template>
  <div class="app">
    <h1>📝 My Vue To-Do List</h1>
    <input v-model="newTask" placeholder="Add new task" @keyup.enter="addTask" />
    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        <span :class="{ done: task.done }" @click="toggleTask(index)">
          {{ task.text }}
        </span>
        <button @click="removeTask(index)">❌</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newTask: '',
      tasks: []
    }
  },
  methods: {
    addTask() {
      if (this.newTask.trim()) {
        this.tasks.push({ text: this.newTask, done: false });
        this.newTask = '';
      }
    },
    toggleTask(index) {
      this.tasks[index].done = !this.tasks[index].done;
    },
    removeTask(index) {
      this.tasks.splice(index, 1);
    }
  }
}
</script>

<style>
.app {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
}
.done {
  text-decoration: line-through;
  color: gray;
}
</style>
