<script setup>
import { onMounted, ref } from "vue";
import Chart from "chart.js/auto";

const canvasRef = ref(null);

onMounted(() => {
  new Chart(canvasRef.value, {
    type: "doughnut",

    data: {
      labels: [
        "Citas",
        "Eventos",
        "Recordatorios",
        "Tareas"
      ],

      datasets: [
        {
          data: [42, 28, 18, 12],

          backgroundColor: [
            "#10B981",
            "#3B82F6",
            "#F59E0B",
            "#EF4444"
          ],

          borderWidth: 2,
          borderColor: "#FFFFFF"
        }
      ]
    },

    options: {
      responsive: true,
      maintainAspectRatio: false,

      plugins: {
        legend: {
          position: "bottom",
          labels: {
            padding: 20,
            usePointStyle: true
          }
        }
      }
    }
  });
});
</script>

<template>
  <div class="h-72">
    <canvas ref="canvasRef"></canvas>
  </div>
</template>