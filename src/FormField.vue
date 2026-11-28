<script setup>
import { ref, computed, watch } from "vue";

const props = defineProps({
  modelValue: {
    type: String,
    default: "",
  },
  label: {
    type: String,
    required: true,
  },
  type: {
    type: String,
    default: "text",
  },
  rules: {
    type: Array,
    default: () => [],
  },
});

const emit = defineEmits(["update:modelValue", "validity"]);

const touched = ref(false);

const errorMessage = computed(() => {
  for (const rule of props.rules) {
    const result = rule(props.modelValue);
    if (result !== true) {
      return result;
    }
  }
  return "";
});

const isValid = computed(() => errorMessage.value === "");

watch(
  isValid,
  (newValidity) => {
    emit("validity", newValidity);
  },
  { immediate: true },
);
</script>

<template>
  <div class="form-field">
    <label>{{ label }}</label>
    <input
      :type="type"
      :value="modelValue"
      @input="emit('update:modelValue', $event.target.value)"
      @blur="touched = true"
    />
    <span v-if="touched && errorMessage" class="error">
      {{ errorMessage }}
    </span>
  </div>
</template>

<style scoped>
.form-field {
  display: flex;
  flex-direction: column;
  margin-bottom: 16px;
}
label {
  margin-bottom: 6px;
  font-size: 14px;
  font-weight: 500;
}
input {
  padding: 8px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 14px;
}
.error {
  margin-top: 4px;
  font-size: 13px;
  color: #ef4444;
}
</style>
