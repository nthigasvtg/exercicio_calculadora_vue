<template>
  <div class="resultado">
    <span>Resultado</span>
    <strong>{{ resultado }}</strong>
  </div>
</template>

<script setup>
defineProps({
  resultado: [Number, String]
})
</script>

<style scoped>
.resultado {
  margin-top: 20px;
  padding: 16px;
  background: #f4f4f4;
  border-radius: 8px;
  text-align: center;
}
strong {
  font-size: 28px;
  display: block;
}
</style>