<script setup>
const props = defineProps({
  label: {
    type: String,
    required: true,
  },
  variant: {
    type: String,
    default: "primary",
    validator: (value) => ["primary", "secondary", "danger"].includes(value),
  },
  loading: {
    type: Boolean,
    default: false,
  },
  disabled: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["click"]);

function handleClick(event) {
  if (props.loading || props.disabled) return;
  emit("click", event);
}
</script>

<template>
  <button
    type="button"
    :class="['btn', `btn--${variant}`]"
    :disabled="disabled || loading"
    @click="handleClick"
  >
    {{ loading ? "Зачекай..." : label }}
  </button>
</template>

<style scoped>
.btn {
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}
.btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}
.btn--primary {
  background-color: #3b82f6;
  color: #ffffff;
}
.btn--secondary {
  background-color: #e5e7eb;
  color: #1f2937;
}
.btn--danger {
  background-color: #ef4444;
  color: #ffffff;
}
</style>
