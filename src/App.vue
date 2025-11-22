<template>
  <div class="todo-app">
    <h1>Vue Todo List</h1>

    <div class="input-container">
      <input
          v-model="newTodo"
          @keyup.enter="addTodo"
          placeholder="Add a new todo"
      />
      <button @click="addTodo">Add</button>
    </div>

    <ul>
      <li
          v-for="(todo, index) in todos"
          :key="index"
          :class="{ completed: todo.completed }"
      >
        <div class="todo-content">
          <div class="todo-checkbox" @click="toggleTodo(todo)"></div>
          <span class="todo-text" @click="toggleTodo(todo)">{{ todo.text }}</span>
        </div>
        <button class="remove-btn" @click="removeTodo(index)">Remove</button>
      </li>
    </ul>

    <div class="stats">
      <p>Total todos: {{ todos.length }}</p>
      <p>Completed todos: {{ completedCount }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newTodo: '',
      todos: []
    }
  },
  computed: {
    completedCount() {
      return this.todos.filter(t => t.completed).length;
    }
  },
  methods: {
    addTodo() {
      const trimmed = this.newTodo.trim();
      if (trimmed) {
        this.todos.push({ text: trimmed, completed: false });
        this.newTodo = '';
      }
    },
    removeTodo(index) {
      this.todos.splice(index, 1);
    },
    toggleTodo(todo) {
      todo.completed = !todo.completed;
    }
  }
}
</script>

<style scoped>
.todo-app {
  max-width: 500px;
  margin: 50px auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  color: white;
}

h1 {
  color: white;
  margin-bottom: 30px;
  font-weight: 600;
  text-align: center;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.input-container {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

input {
  flex: 1;
  padding: 12px 15px;
  font-size: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 8px;
  outline: none;
  background: rgba(255, 255, 255, 0.9);
  transition: all 0.3s;
}

input:focus {
  border-color: white;
  background: white;
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
}

button {
  padding: 12px 20px;
  font-size: 16px;
  cursor: pointer;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 8px;
  transition: all 0.3s;
  backdrop-filter: blur(10px);
}

button:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: white;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px;
  margin-bottom: 10px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.3s;
}

li:hover {
  background: rgba(255, 255, 255, 0.15);
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

li.completed {
  background: rgba(39, 174, 96, 0.3);
  border-color: rgba(39, 174, 96, 0.5);
}

.todo-content {
  display: flex;
  align-items: center;
  gap: 15px;
  flex: 1;
}

.todo-checkbox {
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255, 255, 255, 0.5);
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  background: rgba(255, 255, 255, 0.1);
}

li.completed .todo-checkbox {
  background: #27ae60;
  border-color: #27ae60;
}

li.completed .todo-checkbox::after {
  content: '✓';
  color: white;
  font-size: 14px;
  font-weight: bold;
}

.todo-text {
  flex: 1;
  text-align: left;
  cursor: pointer;
  font-size: 16px;
  color: white;
}

li.completed .todo-text {
  text-decoration: line-through;
  color: rgba(255, 255, 255, 0.7);
}

.remove-btn {
  background: rgba(231, 76, 60, 0.7);
  border: 1px solid rgba(231, 76, 60, 0.5);
  padding: 8px 12px;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 5px;
}

.remove-btn:hover {
  background: rgba(192, 57, 43, 0.8);
  border-color: rgba(192, 57, 43, 0.7);
}

.remove-btn::before {
  content: '🗑️';
  font-size: 14px;
}

.stats {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.3);
}

.stats p {
  margin: 0;
  padding: 8px 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  font-weight: 500;
  color: white;
  backdrop-filter: blur(10px);
}
</style>
