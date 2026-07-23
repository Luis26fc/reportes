<script setup>
import { ref } from "vue";

const filters = ["Diario", "Semanal", "Mensual"];

const active = ref("Diario");
</script>

<template>
  <div class="flex gap-4">

    <button
      v-for="filter in filters"
      :key="filter"
      @click="active = filter"
      :class="[
        'rounded-xl px-5 py-2 text-sm font-medium transition duration-200',
        active === filter
          ? 'bg-emerald-600 text-white shadow-md'
          : 'bg-white border border-slate-200 text-slate-600 hover:bg-emerald-50'
      ]"
    >

      {{ filter }}

    </button>

  </div>
</template>