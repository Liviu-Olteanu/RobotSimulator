<script setup>
import ControlPanel from "./components/ControlPanel.vue";
import StatusCard from "./components/StatusCard.vue";
import { ref, onMounted, onUnmounted } from "vue";
import { MOTOR_STATES } from "./constants/motor.js";

let intervalId = null;
const motorState = ref(MOTOR_STATES.stopped);
const batteryCharge = ref(null);
const temperatureValue = ref(null);
const motorSpeedValue = ref(null);
const isSending = ref(false);

async function fetchTelemetry() {
  const telemetryResponse = await fetch("/api/telemetry");
  const telemetryData = await telemetryResponse.json();

  motorState.value = telemetryData.motorState;
  batteryCharge.value = telemetryData.batteryCharge;
  temperatureValue.value = telemetryData.temperatureValue;
  motorSpeedValue.value = telemetryData.motorSpeedValue;
}

async function sendCommand(action) {
  if (isSending.value) return;
  isSending.value = true;
  try {
    const response = await fetch("/api/command", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ action: action }),
    });

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    await fetchTelemetry();
  } catch (error) {
    console.error("The action could not be sent", error);
  } finally {
    isSending.value = false;
  }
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
      <StatusCard :value="batteryCharge.toFixed(1)" unit="%" value-class="card__battery" bar :warn="50" :danger="20"
        >Battery</StatusCard
      >
      <StatusCard
        :value="motorState === MOTOR_STATES.running ? motorSpeedValue : null"
        unit="RPM"
        value-class="card__speed-value"
        >Motor Speed</StatusCard
      >
      <StatusCard :value="temperatureValue" unit="°C" value-class="card__temperature" :warn="45" :danger="60"
        >Temperature</StatusCard
      >
      <StatusCard :status="motorState">Motor Status</StatusCard>
    </section>
    <div class="control-panel">
      <ControlPanel
        :battery-charge="batteryCharge"
        :motor-state="motorState"
        :is-sending="isSending"
        @command="sendCommand"
      />
    </div>
  </div>
</template>

<style scoped></style>
