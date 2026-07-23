<script setup>
import { computed, ref, watch } from "vue";
const props = defineProps({
  filters: {
    type: Object,
    required: true,
  },
});

const currentPage = ref(1);
watch(
  () => [
    props.filters.search,
    props.filters.status,
    props.filters.type,
    props.filters.privacy,
  ],
  () => {
    currentPage.value = 1;
  }
);
const rowsPerPage = 10;

const locations = [
  "Calle 18, Entre Carrera 1 y 2, La Peñita, Guanare, Portuguesa",
  "Calle 50, Edificio Global Plaza",
  "Vía España, Plaza Concordia",
  "Costa del Este, Torre Empresarial",
  "Brisas del Golf, Calle Principal",
];

const reports = Array.from({ length: 35 }, (_, index) => ({
  id: index + 1,
  title: `Actividad ${index + 1}`,
  type: ["Abordajes Medicos", "Eventos", "Reunión", "Académica"][index % 4],
  date: `0${(index % 9) + 1}/08/2026`,
  start: "09:00",
  end: "11:00",
  location: locations[index % locations.length],
  privacy: index % 2 === 0 ? "Pública" : "Privada",
  status: index % 3 === 0 ? "Pendiente" : "Finalizado",
}));

const filteredReports = computed(() => {

  return reports.filter((report) => {

    const matchesSearch =
      report.title
        .toLowerCase()
        .includes(props.filters.search.toLowerCase());

    const matchesStatus =
      props.filters.status === "Todos" ||
      report.status === props.filters.status;

    const matchesType =
      props.filters.type === "Todos" ||
      report.type === props.filters.type;

    const matchesPrivacy =
      props.filters.privacy === "Todas" ||
      report.privacy === props.filters.privacy;

    return (
      matchesSearch &&
      matchesStatus &&
      matchesType &&
      matchesPrivacy
    );

  });

});

const totalPages = computed(() =>
  Math.max(
    1,
    Math.ceil(filteredReports.value.length / rowsPerPage)
  )
);

const paginatedReports = computed(() => {
  const start = (currentPage.value - 1) * rowsPerPage;
  return filteredReports.value.slice(
  start,
  start + rowsPerPage
);
});

function nextPage() {
  if (currentPage.value < totalPages.value) {
    currentPage.value++;
  }
}

function previousPage() {
  if (currentPage.value > 1) {
    currentPage.value--;
  }
}
</script>

<template>

<section class="rounded-2xl bg-white shadow-sm border border-slate-200">
  
  <div
  class="flex items-center justify-between border-b border-slate-200 px-6 py-4"
>

  <div>

    <h2 class="text-lg font-semibold text-slate-800">
      Reporte de actividades
    </h2>

    <p class="text-sm text-slate-500">
      {{ filteredReports.length }} actividades encontradas
    </p>

  </div>

</div>

  <div class="overflow-x-auto">

  <table class="min-w-full">

  <thead
  class="bg-slate-100 text-slate-700 uppercase text-xs tracking-wide"
  >

  <tr>

  <th class="px-6 py-4 text-left text-sm font-semibold">Título</th>

  <th class="px-6 py-4 text-left text-sm font-semibold">Tipo</th>

  <th class="px-6 py-4 text-left text-sm font-semibold">Fecha</th>

  <th class="px-6 py-4 text-center text-sm font-semibold">Hora Inicio</th>

  <th class="px-6 py-4 text-center text-sm font-semibold">Hora Fin</th>

  <th class="px-6 py-4 text-left text-sm font-semibold">Ubicación</th>

  <th class="px-6 py-4 text-left text-sm font-semibold">Privacidad</th>

  <th class="px-6 py-4 text-left text-sm font-semibold">Estado</th>

  </tr>

  </thead>

  <tbody>

  <tr
  v-for="report in paginatedReports"
  :key="report.id"
  class="border-t transition-colors duration-200 hover:bg-emerald-50"
  >

  <td class="px-6 py-4">

  <span class="font-medium text-slate-800">

  {{ report.title }}

  </span>

  </td>

  <td class="px-6 py-4">{{ report.type }}</td>

  <td class="px-6 py-4">{{ report.date }}</td>

  <td class="px-6 py-4 text-center font-medium">{{ report.start }}</td>

  <td class="px-6 py-4 text-center font-medium">{{ report.end }}</td>

  <td
  class="max-w-xs px-6 py-4"
  >

  <p
  class="truncate"
  :title="report.location"
  >

  {{ report.location }}

  </p>

  </td>

  <td class="px-6 py-4">{{ report.privacy }}</td>

  <td class="px-6 py-4">

  <span
  :class="[
  'rounded-full px-3 py-1 text-sm font-medium',
  report.status === 'Finalizado'
  ? 'bg-emerald-100 text-emerald-700'
  : 'bg-amber-100 text-amber-700'
  ]"
  >

  {{ report.status }}

  </span>

  </td>

  </tr>

  </tbody>

  </table>

  </div>

</section>

<section
  class="mt-5 flex flex-col items-center justify-between gap-4 rounded-xl bg-white p-4 shadow-sm md:flex-row"
>
<p class="text-sm text-slate-500">

  <template v-if="filteredReports.length > 0">

    Mostrando

    {{ (currentPage - 1) * rowsPerPage + 1 }}

    -

    {{ Math.min(currentPage * rowsPerPage, filteredReports.length) }}

    de

    {{ filteredReports.length }}

    registros

  </template>

  <template v-else>

    No se encontraron registros.

  </template>

</p>

  <div class="flex items-center gap-2">

    <button
      @click="previousPage"
      :disabled="currentPage === 1"
      class="rounded-lg border px-4 py-2 disabled:opacity-40"
    >
      Anterior
    </button>

    <button
      v-for="page in totalPages"
      :key="page"
      @click="currentPage = page"
      :class="[
        'rounded-lg px-4 py-2',
        currentPage === page
          ? 'bg-emerald-600 text-white'
          : 'border'
      ]"
    >
      {{ page }}
    </button>

    <button
      @click="nextPage"
      :disabled="currentPage === totalPages"
      class="rounded-lg border px-4 py-2 disabled:opacity-40"
    >
      Siguiente
    </button>

  </div>
</section>

</template>