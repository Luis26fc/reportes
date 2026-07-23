<script setup>
defineProps({
  filters: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <section
    class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm"
  >
    <div
      class="grid grid-cols-1 gap-4 lg:grid-cols-5"
    >

      <!-- Buscar -->

      <div class="lg:col-span-2">

        <label
          class="mb-2 block text-sm font-medium text-slate-600"
        >
          Buscar actividad
        </label>

       <input
            type="text"
            v-model="filters.search"
            placeholder="Ingrese el título de la actividad..."
            class="w-full rounded-xl border border-slate-300 px-4 py-3 outline-none transition focus:border-emerald-500"
        />

      </div>

      <!-- Estado -->

      <div>

        <label
          class="mb-2 block text-sm font-medium text-slate-600"
        >
          Estado
        </label>

        <select
        v-model="filters.status"
          class="w-full rounded-xl border border-slate-300 px-4 py-3"
        >
          <option>Todos</option>
          <option>Pendiente</option>
          <option>Finalizado</option>
        </select>

      </div>

      <!-- Tipo -->

      <div>

        <label
          class="mb-2 block text-sm font-medium text-slate-600"
        >
          Tipo de actividad
        </label>

        <select
        v-model="filters.type"
          class="w-full rounded-xl border border-slate-300 px-4 py-3"
        >
          <option>Todos</option>
          <option>Reunión</option>
          <option>Abordajes Medicos</option>
          <option>Eventos</option>
        </select>

      </div>

      <!-- Privacidad -->

      <div>

        <label
          class="mb-2 block text-sm font-medium text-slate-600"
        >
          Privacidad
        </label>

        <select
        v-model="filters.privacy"
          class="w-full rounded-xl border border-slate-300 px-4 py-3"
        >
          <option>Todas</option>
          <option>Pública</option>
          <option>Privada</option>
        </select>

      </div>

    </div>
  </section>
</template>