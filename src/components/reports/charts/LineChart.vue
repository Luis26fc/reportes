<script setup>
import { onMounted, ref } from "vue";
import Chart from "chart.js/auto";

const canvasRef = ref(null);

onMounted(() => {
  new Chart(canvasRef.value, {
    type: "line",

    data: {
      labels: [
        "Lun",
        "Mar",
        "Mié",
        "Jue",
        "Vie",
        "Sáb",
        "Dom",
      ],

      datasets: [
        {
          label: "Eventos",

          data: [12, 19, 15, 22, 18, 26, 24],

          borderColor: "#10B981",

          backgroundColor: "rgba(16,185,129,0.15)",

          fill: true,

          tension: 0.35,
        },
      ],
    },

    options: {

      responsive: true,

      maintainAspectRatio: false,

      plugins: {

        legend: {

          display: false,

        },

      },

    },

  });
});
</script>

<template>

<div class="h-72">

<canvas ref="canvasRef"></canvas>

</div>

</template>