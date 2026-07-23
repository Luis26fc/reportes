<script setup>
const currentDate = new Date().toLocaleString("es-ES", {
  dateStyle: "long",
  timeStyle: "short",
});
</script>

<template>
  <section class="flex flex-col gap-5 lg:flex-row lg:items-center lg:justify-between">

    <div>

      <h1 class="text-3xl font-bold text-slate-800">
        Gestor de Reportes
      </h1>

      <p class="mt-2 text-slate-500">
        Visualiza métricas diarias, semanales y mensuales de la Agenda Digital.
      </p>

      <p class="mt-3 text-sm text-slate-400">

        Última actualización

        <span class="font-semibold text-slate-600">

          {{ currentDate }}

        </span>

      </p>

    </div>

    <button
      class="rounded-xl bg-emerald-600 px-5 py-3 font-medium text-white shadow transition hover:bg-emerald-700 hover:shadow-lg"
    >
      Exportar Reporte
    </button>

  </section>
</template>