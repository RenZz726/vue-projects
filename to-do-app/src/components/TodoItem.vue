<script setup>
const props = defineProps({
  todos: Array,
});
const emit = defineEmits(["toogle", "remove", "edit"]);
const toogle = (task) => {
  emit("toogle", task);
};
const edit = (taskId) => {
  emit("edit", taskId);
};
const remove = (taskId) => {
  emit("remove", taskId);
};
</script>
<template>
  <ul v-for="task in todos" :key="task.id">
    <li
      @click="toogle(task)"
      :style="{ textDecoration: task.done ? 'line-through' : 'none' }"
    >
      {{ task.task }} <button @click="edit(task.id)">Edit</button
      ><button @click="remove(task.id)">X</button>
    </li>
  </ul>
</template>
