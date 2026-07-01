<template>
  <div class="campo">
    <label>Operação</label>
    <select
      :value="modelValue"
      @change="$emit('update:modelValue', $event.target.value)"
    >
      <option value="soma">+ Soma</option>
      <option value="subtracao">- Subtração</option>
      <option value="multiplicacao">× Multiplicação</option>
      <option value="divisao">÷ Divisão</option>
    </select>
  </div>
</template>

<script setup>
defineProps({
  modelValue: String
})
defineEmits(['update:modelValue'])
</script>

<style scoped>
.campo {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
select {
  padding: 8px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
</style>