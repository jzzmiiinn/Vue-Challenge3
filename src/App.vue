<script>
import { ref } from "vue";
export default {
  name: "App",
  setup() {
    const count = ref(0);

    const increment = () => {
      count.value++;
    };

    const decrement = () => {
      if (count.value > 0) {
        count.value--;
      }
    };

    return {
      count,
      increment,
      decrement
    };
  }
};
</script>

<template>
  <div class="counter-app">
    <h1>Counter</h1>
    <p class="count">{{ count }}</p>
    <div class="buttons">
      <button @click="decrement" :disabled="count === 0">–</button>
      <button @click="increment">+</button>
    </div>
  </div>
</template>

<style>
.counter-app {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 50px;
}
.count {
  font-size: 40px;
  margin: 20px 0;
}
.buttons button {
  font-size: 20px;
  padding: 10px 20px;
  border-radius: 10px;
  margin: 0 10px;
}
</style>
