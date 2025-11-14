<template>
  <div class="flex border-2 border-green-950 rounded-xl p-8 shadow-[0_0_20px_0] shadow-green-400 cursor-pointer">
    <form class="flex flex-col gap-5" @submit.prevent>
      <div class="flex flex-col gap-4">
        <label class="text-2xl text-white">Тип сделки:</label>
        <select v-model="side"
          class="bg-gray-800 text-white p-2 rounded-xl border border-gray-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 transition-all duration-200">
          <option value="long">Long</option>
          <option value="short">Short</option>
        </select>
      </div>

      <div class="flex flex-col gap-4">
        <label class="text-2xl text-white" for="enter">Цена входа:</label>
        <input class="no-spinner border-2 border-indigo-900 text-white p-1 rounded-md" type="number" name="enter"
          id="enter" v-model.number="enter">
      </div>
      <div class="flex flex-col gap-4">
        <label class="text-2xl text-white" for="exit">Цена выхода:</label>
        <input class="no-spinner border-2 border-indigo-900 text-white p-1 rounded-md" type="number" name="exit"
          id="exit" v-model.number="exit">
      </div>
      <div class="flex flex-col gap-4 mb-5">
        <label class="text-2xl text-white" for="exit">Количество контрактов:</label>
        <input class="no-spinner border-2 border-indigo-900 text-white p-1 rounded-md" type="number" name="exit"
          id="exit" v-model.number="qty">
      </div>

      <div class="flex gap-2">
        <span class="text-white">Результат:</span>
        <span class="text-white" :class="{
          'text-green-400': pnl > 0,
          'text-red-400': pnl < 0,
        }">{{ pnl }}$</span>
      </div>
    </form>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed } from 'vue';

const side = ref<'long' | 'short'>('long');
const enter = ref(0);
const exit = ref(0);
const qty = ref(1);

const pnl = computed(() => {
  const value = side.value === 'long'
    ? (exit.value - enter.value) * qty.value
    : (enter.value - exit.value) * qty.value;

  return Number(value.toFixed(2));
});

</script>
