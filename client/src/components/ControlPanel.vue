<script setup>
import { MOTOR_STATES } from "@/constants/motor";
import { computed } from "vue";

const MESSAGES = {
  batteryDepleted: "Battery depleted! Charge to continue.",
  batteryFull: "The battery is fully charged. You can start motor at any time.",
  motorStopped: "Motor is stopped. You can start motor or charge.",
  motorRunning: "Motor is running. Stop motor before charging.",
  chargingStatus: (charge) => `Charging... battery at ${charge}%`,
  motorOverheated: "Overheated! Motor locked until temp drops below 40°C. You can charge while waiting.",
  btnStartMotor: "Start motor",
  btnStopMotor: "Stop motor",
  btnCharge: "Charge",
  btnStopCharging: "Stop charging",
};

const props = defineProps({
  motorState: { type: String, default: MOTOR_STATES.stopped },
  batteryCharge: { type: Number, default: null },
  isSending: { type: Boolean, default: false },
});
const emit = defineEmits(["command"]);

const motorButtonRender = computed(() => {
  const isRunning = props.motorState === MOTOR_STATES.running;
  return {
    label: isRunning ? MESSAGES.btnStopMotor : MESSAGES.btnStartMotor,
    className: isRunning ? "btn--stop" : "btn--start",
    disabled:
      props.isSending || !(props.motorState === MOTOR_STATES.running || props.motorState === MOTOR_STATES.stopped),
  };
});

const batteryButtonRender = computed(() => {
  const isCharging = props.motorState === MOTOR_STATES.charging;
  return {
    label: isCharging ? MESSAGES.btnStopCharging : MESSAGES.btnCharge,
    className: isCharging ? "btn--charging" : "btn--ready",
    disabled: props.isSending || props.batteryCharge >= 100 || props.motorState === MOTOR_STATES.running,
  };
});

const stateText = computed(() => {
  if (props.motorState === MOTOR_STATES.running) {
    return MESSAGES.motorRunning;
  } else if (props.motorState === MOTOR_STATES.charging) {
    return MESSAGES.chargingStatus(props.batteryCharge?.toFixed(1) ?? "--");
  } else if (props.motorState === MOTOR_STATES.depleted) {
    return MESSAGES.batteryDepleted;
  } else if (props.motorState === MOTOR_STATES.overheated) {
    return MESSAGES.motorOverheated;
  } else if (props.batteryCharge >= 100) {
    return MESSAGES.batteryFull;
  } else {
    return MESSAGES.motorStopped;
  }
});

function handleMotorClick() {
  if (props.motorState === MOTOR_STATES.stopped) {
    emit("command", "start");
  } else if (props.motorState === MOTOR_STATES.running) {
    emit("command", "stop");
  }
}

function handleChargeClick() {
  if (
    props.motorState === MOTOR_STATES.stopped ||
    props.motorState === MOTOR_STATES.overheated ||
    props.motorState === MOTOR_STATES.depleted
  ) {
    emit("command", "charge");
  } else if (props.motorState === MOTOR_STATES.charging) {
    emit("command", "stop_charge");
  }
}
</script>
<template>
  <h4>Control Panel</h4>
  <button
    class="btn"
    :class="motorButtonRender.className"
    :disabled="motorButtonRender.disabled"
    @click="handleMotorClick()"
  >
    {{ motorButtonRender.label }}
  </button>
  <button
    class="btn"
    :class="batteryButtonRender.className"
    :disabled="batteryButtonRender.disabled"
    @click="handleChargeClick()"
  >
    {{ batteryButtonRender.label }}
  </button>
  <span class="control-panel__state-text">{{ stateText }}</span>
</template>

<style scoped>
.btn {
  margin: auto 0.2rem auto 0.2rem;
  padding: 0.75rem 1.5rem;
  border-radius: 0.375rem;
  border: 1px solid var(--btn-border-color);
  font-size: 0.875rem;
  font-weight: 700;
  cursor: pointer;
}

.btn:disabled {
  cursor: not-allowed;
}

.btn--stop {
  background-color: var(--color-danger);
}

.btn--start {
  background-color: var(--color-full);
}

.btn--ready {
  background-color: var(--color-ready);
}

.btn--charging {
  background-color: var(--color-charging);
}

.control-panel__state-text {
  margin-left: 0.5rem;
  display: inline-block;
}
</style>
