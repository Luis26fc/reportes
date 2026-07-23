<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },

  value: {
    type: [String, Number],
    required: true,
  },

  subtitle: {
    type: String,
    default: "",
  },
});
</script>

<template>

<article
class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition-all duration-300 hover:-translate-y-1 hover:shadow-lg"
>

<p class="text-sm font-medium uppercase tracking-wide text-slate-500">

{{ title }}

</p>

<h2 class="mt-4 text-4xl font-bold text-slate-800">

{{ value }}

</h2>

<p
v-if="subtitle"
class="mt-4 text-sm font-medium text-emerald-600"
>

{{ subtitle }}

</p>

</article>

</template>