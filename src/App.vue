<script setup>
import { ref } from 'vue'

const weight = ref()
const height = ref()
const bmi = ref()

function calculate() {
  const h = height.value / 100
  bmi.value = weight.value / (h * h)
}
</script>

<template>
  <h1>คำนวนค่า BMI v1.0</h1>
  กรุณาป้อนน้ำหนัก
  <input type="text" v-model="weight"><br>
  กรุณาป้อนส่วนสูง
  <input type="text" v-model="height"><br>
  <button @click="calculate">คำนวน</button>

  <h1>{{ bmi }}</h1>
</template>