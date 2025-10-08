<script setup>
import { ref } from 'vue'
import { vConfetti } from '@neoconfetti/vue'

// reaktive Variablen
const count = ref(0)
const text = ref('')
const showConfetti = ref(false)

// Funktion: Button-Klick
const handleClick = () => {
  count.value++
  showConfetti.value = true
  // Confetti nach 2 Sekunden automatisch beenden
  setTimeout(() => {
    showConfetti.value = false
  }, 2000)
}
</script>

<template>
  <header>
    <!-- Logo -->
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="container">
      <h1>Hallo Welt mit Vue 🎉</h1>

      <!-- Button mit Konfetti -->
      <button @click="handleClick" class="btn">
        Du hast {{ count }} Mal geklickt
      </button>

      <!-- Eingabefeld -->
      <div class="input-box">
        <input v-model="text" placeholder="Schreib etwas..." />
        <p>Deine Eingabe: {{ text }}</p>
      </div>

      <!-- Konfetti nur anzeigen, wenn showConfetti = true -->
      <div v-confetti v-if="showConfetti" />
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
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}
.btn:hover {
  background: #2c8f6f;
}
.input-box {
  margin-top: 1rem;
}
</style>







