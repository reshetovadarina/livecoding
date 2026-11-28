<script setup>
import { ref, computed } from "vue";
import BaseButton from "./BaseButton.vue";
import FormField from "./FormField.vue";

const isSaving = ref(false);
const saveCount = ref(0);

function handleSave() {
  if (isSaving.value) return;
  isSaving.value = true;
  saveCount.value++;

  setTimeout(() => {
    isSaving.value = false;
  }, 1500);
}

function handleCancel() {
  alert("Дію скасовано");
}

const name = ref("");
const email = ref("");

const isNameValid = ref(false);
const isEmailValid = ref(false);
const isSubmitted = ref(false);

const nameRules = [
  (v) => !!v.trim() || "Ім'я є обов'язковим",
  (v) => v.trim().length >= 2 || "Мінімум 2 символи",
];

const emailRules = [
  (v) => !!v.trim() || "Email є обов'язковим",
  (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) || "Некоректний формат email",
];

const isFormValid = computed(() => isNameValid.value && isEmailValid.value);

function handleSubmit() {
  if (!isFormValid.value) return;
  isSubmitted.value = true;
}
</script>

<template>
  <div class="container">
    <section>
      <h2>Задача 1: Кнопка-компонент</h2>
      <div class="buttons">
        <BaseButton
          label="Зберегти"
          variant="primary"
          :loading="isSaving"
          @click="handleSave"
        />
        <BaseButton
          label="Скасувати"
          variant="secondary"
          @click="handleCancel"
        />
        <BaseButton label="Видалити" variant="danger" disabled />
      </div>
      <p class="counter">Збережено разів: {{ saveCount }}</p>
    </section>

    <hr />

    <section>
      <h2>Задача 2: Поле форми з перевірками</h2>
      <form @submit.prevent="handleSubmit">
        <FormField
          v-model="name"
          label="Ім'я"
          :rules="nameRules"
          @validity="isNameValid = $event"
        />
        <FormField
          v-model="email"
          label="Email"
          type="email"
          :rules="emailRules"
          @validity="isEmailValid = $event"
        />
        <BaseButton
          label="Записатися"
          :disabled="!isFormValid"
          @click="handleSubmit"
        />
      </form>

      <p v-if="isSubmitted" class="success">
        Дякуємо, {{ name }}! Лист надіслано на {{ email }}.
      </p>
    </section>
  </div>
</template>

<style scoped>
.container {
  max-width: 440px;
  margin: 40px auto;
  font-family: sans-serif;
}
.buttons {
  display: flex;
  gap: 10px;
}
.counter {
  margin-top: 10px;
  font-size: 14px;
  color: #4b5563;
}
hr {
  margin: 30px 0;
  border: none;
  border-top: 1px solid #e5e7eb;
}
.success {
  margin-top: 16px;
  padding: 12px;
  background-color: #dcfce7;
  color: #166534;
  border-radius: 6px;
  font-weight: 500;
}
</style>
