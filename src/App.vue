<template>
  <div class="calculadora">
    <h1>Calculadora</h1>
    <CampoNumero label="Número 1" v-model="numero1" />
    <SeletorOperacao v-model="operacao" />
    <CampoNumero label="Número 2" v-model="numero2" />
    <ResultadoCalculo :resultado="resultado" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import CampoNumero from './components/CampoNumero.vue'
import SeletorOperacao from './components/SeletorOperacao.vue'
import ResultadoCalculo from './components/ResultadoCalculo.vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('soma')

const resultado = computed(() => {
  const n1 = numero1.value
  const n2 = numero2.value

  switch (operacao.value) {
    case 'soma':
      return n1 + n2
    case 'subtracao':
      return n1 - n2
    case 'multiplicacao':
      return n1 * n2
    case 'divisao':
      return n2 === 0 ? 'Não é possível dividir por zero' : n1 / n2
    default:
      return 0
  }
})
</script>

<style scoped>
.calculadora {
  max-width: 340px;
  margin: 60px auto;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
  gap: 16px;
  font-family: sans-serif;
}
</style>