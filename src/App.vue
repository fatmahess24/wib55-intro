<script setup>
import { ref } from 'vue'

// Reaktive Variablen
const count = ref(0)   // Zähler für Button
const text = ref('')   // Eingabe-Text
</script>

<template>
  <header>
    <!-- Vue Logo -->
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="container">
      <!-- Überschrift -->
      <h1>Hallo Welt mit Vue 🎉</h1>

      <!-- Button -->
      <button @click="count++" class="btn">
        Du hast {{ count }} Mal geklickt
      </button>

      <!-- Eingabefeld -->
      <div class="input-box">
        <input v-model="text" placeholder="Schreib etwas..." />
        <p>Deine Eingabe: {{ text }}</p>
      </div>
    </div>
  </header>
</template>

<style scoped>
header {
  line-height: 1.5;
  text-align: center;
  padding: 2rem;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
  width: 100px;
}

.btn {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  background-color: #42b883;
  border: none;
  border-radius: 5px;
  color: white;
  cursor: pointer;
}

.btn:hover {
  background-color: #2c9c6a;
}

.input-box {
  margin-top: 1.5rem;
}
</style>


