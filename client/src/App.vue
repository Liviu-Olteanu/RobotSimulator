<script setup>
import StatusCard from "./components/StatusCard.vue";
import { ref, onMounted, onUnmounted } from "vue";

let intervalId = null;
const motorState = ref("stopped");
const batteryCharge = ref(null);
const temperatureValue = ref(null);
const motorSpeedValue = ref(null);

async function fetchTelemetry() {
  const telemetryResponse = await fetch("/api/telemetry");
  const telemetryData = await telemetryResponse.json();

  motorState.value = telemetryData.motorState;
  batteryCharge.value = telemetryData.batteryCharge;
  temperatureValue.value = telemetryData.temperatureValue;
  motorSpeedValue.value = telemetryData.motorSpeedValue;
}

onMounted(() => {
  fetchTelemetry();
  intervalId = setInterval(fetchTelemetry, 1000);
});

onUnmounted(() => {
  clearInterval(intervalId);
});
</script>

<template>
  <div class="dashboard-container">
    <section class="status-cards">
      <StatusCard :value="batteryCharge" unit="%" value-class="card__battery" bar :warn="50" :danger="20"
        >Battery</StatusCard
      >
      <StatusCard :value="motorState === 'running' ? motorSpeedValue : null" unit="RPM" value-class="card__speed-value"
        >Motor Speed</StatusCard
      >
      <StatusCard :value="temperatureValue" unit="°C" value-class="card__temperature" :warn="45" :danger="60"
        >Temperature</StatusCard
      >
      <StatusCard :status="motorState">Motor Status</StatusCard>
    </section>
  </div>
</template>

<style scoped></style>
