<script setup>
import { ref } from "vue";
import TodoItem from "./components/TodoItem.vue";

const newTodo = ref("");
const todos = ref([]);
const editId = ref(null);
const inputRef = ref(null);

const addTodo = () => {
  const value = newTodo.value;
  if (!value.trim()) return;
  if (editId.value !== null) {
    todos.value.forEach((todo) => {
      if (todo.id === editId.value) {
        todo.task = value;
        console.log(value);
      }
    });
    editId.value = null;
    todos.value[editId] = value;
    editId.value = null;
  } else {
    todos.value.push({
      id: Date.now(),
      task: value,
      done: false,
    });
  }
  newTodo.value = "";
};
const toogle = (task) => {
  task.done = !task.done;
};
const edit = (taskId) => {
  const task = todos.value.find((todo) => todo.id === taskId);
  newTodo.value = task.task;
  editId.value = task.id;
  inputRef.value.focus();
};
const remove = (taskId) => {
  todos.value = todos.value.filter((task) => task.id != taskId);
};
</script>

<template>
  <div>
    <div>
      <input
        type="text"
        @keyup.enter="addTodo"
        v-model="newTodo"
        ref="inputRef"
      />
      <button @click="addTodo">Add</button>
    </div>
    <TodoItem :todos="todos" @toogle="toogle" @remove="remove" @edit="edit" />
  </div>
</template>
