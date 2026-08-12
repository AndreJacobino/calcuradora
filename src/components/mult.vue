<script setup lang="ts">
import { ref } from 'vue';

const valorX = ref(0);
const valorY = ref(0);
const resultado = ref(0);

function mult() {
  resultado.value = valorX.value * valorY.value;
}
</script>

<template>
  <div class="calculator-card">
    <h2 class="calculator-title">Multiplicação</h2>

    <div class="input-group">
      <input 
        type="number" 
        v-model="valorX" 
        class="calculator-input" 
        placeholder="Digite o primeiro número" 
      />

      <input 
        type="number" 
        v-model="valorY" 
        class="calculator-input" 
        placeholder="Digite o segundo número" 
      />

      <button @click="mult" class="calculator-button">Multiplicar</button>
    </div>

    <div class="result-box">
      <p class="result-text">
        Resultado: <span class="result-value">{{ resultado }}</span>
      </p>
    </div>
  </div>
</template>
<style></style>