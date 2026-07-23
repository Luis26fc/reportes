<script setup>
import { reactive } from "vue";

import DashboardHeader from "../../components/reports/DashboardHeader.vue";
import ReportToolbar from "../../components/reports/ReportToolbar.vue";
import RecentActivityTable from "../../components/reports/RecentActivityTable.vue";

const filters = reactive({
  search: "",
  status: "Todos",
  type: "Todos",
  privacy: "Todas",
});
</script>

<template>
  <div class="space-y-8">

    <DashboardHeader />

    <ReportToolbar
  :filters="filters"
/>

<section>
  <RecentActivityTable
  :filters="filters"
/>
</section>

  </div>
</template> 