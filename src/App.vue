<template>
  <div>
    <h1>Hello Vue 3!</h1>

    <h2>{{ count }}</h2>

    <button type="button" @click="increment">Increment</button>
    <!-- Ternary operator -->
    <button type="button" @click="count > 0 ? count-- : count">Decrement</button>
  </div>
</template>

<script setup>
// export default {
//   name: "App",
// };
import { ref } from "vue";

// reactive variables with ref
const count = ref(0);
// methods

const increment = () => {
  if (count.value < 10) count.value++;
};
</script>

<style scoped>
h1 {
  color: green;
}
h2 {
  color: blue;
  font-size: 20px;
}
div {
  display: flex;
  flex-direction: column;
  min-width: 20%;
  /* justify-content: center; */
  align-items: center;
}
button {
  width: 100%;
  margin-bottom: 20px;
  padding: 10px 10px;
  border-radius: 8px;
  color: blue;
  background-color: aqua;
}
button:hover {
  background-color: red;
  color: white;
  cursor: pointer;
}
</style>
