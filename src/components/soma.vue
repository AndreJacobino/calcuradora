<script setup lang="ts">
import { ref } from 'vue';

const valorX = ref(0);
const valorY = ref(0);
const resultado = ref(0);

function soma() {
  resultado.value = valorX.value + valorY.value;
}
</script>

<template>
  <div class="calculator-card">
    <h2 class="calculator-title">Soma</h2>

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

      <button @click="soma" class="calculator-button">Somar</button>
    </div>

    <div class="result-box">
      <p class="result-text">
        Resultado: <span class="result-value">{{ resultado }}</span>
      </p>
    </div>
  </div>
</template>
<style></style>