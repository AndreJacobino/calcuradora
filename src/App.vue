<script setup lang="ts">
import { ref } from 'vue'
import Soma from './components/soma.vue'
import Sub from './components/sub.vue'
import Div from './components/div.vue'
import Mult from './components/mult.vue'

const showSoma = ref(false)
const showSub = ref(false)
const showMult = ref(false)
const showDiv = ref(false)

function resetViews() {
  showSoma.value = false
  showSub.value = false
  showMult.value = false
  showDiv.value = false
}

function soma() {
  resetViews()
  showSoma.value = true
  showSub.value = false
  showMult.value = false
  showDiv.value = false
}

function sub() {
  resetViews()
  showSoma.value = false
  showSub.value = true
  showMult.value = false
  showDiv.value = false
}

function mult() {
  resetViews()
  showSoma.value = false
  showSub.value = false
  showMult.value = true
  showDiv.value = false
}

function div() {
  resetViews()
  showSoma.value = false
  showSub.value = false
  showMult.value = false
  showDiv.value = true
}
</script>

<template>
  <main class="app-container">
    <header class="app-header">
      <h1 class="app-title">Calculadora</h1>
      <p class="app-subtitle">Execute as quatro operações básicas</p>
    </header>

    <section class="operations-section">
      <h2 class="operations-title">Escolha a operação</h2>
      
      <div class="buttons-grid">
        <button 
          @click="soma" 
          :class="['op-button', { active: showSoma }]"
          title="Somar"
        >
          +
        </button>
        <button 
          @click="sub" 
          :class="['op-button', { active: showSub }]"
          title="Subtrair"
        >
          -
        </button>
        <button 
          @click="mult" 
          :class="['op-button', { active: showMult }]"
          title="Multiplicar"
        >
          ×
        </button>
        <button 
          @click="div" 
          :class="['op-button', { active: showDiv }]"
          title="Dividir"
        >
          ÷
        </button>
      </div>
    </section>

    <section class="view-container">
      <Soma v-if="showSoma" />
      <Sub v-if="showSub" />
      <Mult v-if="showMult" />
      <Div v-if="showDiv" />
    </section>
  </main>
</template>

<style></style>