<script setup>
import { computed } from "vue";

const props = defineProps({
  status: { type: String, default: null },
  value: { type: Number, default: null },
  valueClass: { type: String, default: null },
  unit: { type: String, default: null },
  warn: { type: Number, default: null },
  danger: { type: Number, default: null },
  bar: { type: Boolean, default: false },
});

const STATUS_CONFIG = {
  running: { label: "Running", color: "var(--color-full)" },
  stopped: { label: "Stopped", color: "var(--color-stopped)" },
  overheated: { label: "Overheated", color: "var(--color-danger)" },
  charging: { label: "Charging", color: "var(--color-charging)" },
  depleted: { label: "Depleted", color: "var(--color-danger)" },
};

const valueColor = computed(() => {
  if (props.value === null || props.warn === null || props.danger === null) return null;

  if (props.danger < props.warn) {
    if (props.value <= props.danger) {
      return "var(--color-danger)";
    } else if (props.value <= props.warn) {
      return "var(--color-mid)";
    } else {
      return "var(--color-full)";
    }
  } else {
    if (props.value > props.danger) {
      return "var(--color-danger)";
    } else if (props.value > props.warn) {
      return "var(--color-mid)";
    } else {
      return null;
    }
  }
});

const statusInfo = computed(() => {
  if (!props.status) return null;
  return STATUS_CONFIG[props.status] ?? STATUS_CONFIG.stopped;
});
</script>

<template>
  <div class="card">
    <h3><slot /></h3>
    <div v-if="bar">
      <p>
        <span :class="valueClass" :style="{ color: valueColor }">{{ value }}</span>
        <span v-if="unit" :style="{ color: valueColor }">
          {{ unit }}
        </span>
      </p>
      <div class="bar card__bar">
        <div class="bar__fill" :style="{ width: `${value}%`, backgroundColor: valueColor }" />
      </div>
    </div>
    <div v-else-if="!status">
      <span :class="valueClass" :style="{ color: valueColor }">{{ value ?? "━" }}</span>
      <span v-if="unit && value !== null">
        {{ unit }}
      </span>
    </div>
    <div v-if="statusInfo" class="card__status" :style="{ color: statusInfo.color }">
      <span class="circle" :style="{ backgroundColor: statusInfo.color }"></span>
      <span class="card__status-text">{{ statusInfo.label }}</span>
    </div>
  </div>
</template>
