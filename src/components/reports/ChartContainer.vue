<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <article
    class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm"
  >
    <h3 class="mb-5 text-lg font-semibold text-slate-700">
      {{ title }}
    </h3>

    <div
      class="h-72 rounded-xl border border-slate-100 bg-slate-50 p-4"
    >
      <slot>
        <div class="flex h-full items-center justify-center">
          <span class="text-slate-400">
            Área reservada para gráfico
          </span>
        </div>
      </slot>
    </div>
  </article>
</template>