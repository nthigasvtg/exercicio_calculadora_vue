<template>
  <div class="campo">
    <label>{{ label }}</label>
    <input
      type="number"
      :value="modelValue"
      @input="$emit('update:modelValue', Number($event.target.value))"
      placeholder="0"
    />
  </div>
</template>

<script setup>
defineProps({
  label: String,
  modelValue: Number
})
defineEmits(['update:modelValue'])
</script>

<style scoped>
.campo {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
input {
  padding: 8px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
</style>