<script setup>
import CountdownSegment from "@/components/CountdownSegment.vue";
import { ref, onMounted } from "vue";

const days = ref(0);
const hours = ref(0);
const minutes = ref(0);
const seconds = ref(0);

const calculateTimeLeft = () => {
  const now = new Date();
  const newYear = new Date(now.getFullYear() + 1, 0, 1);
  const timeLeft = newYear - now;

  return {
    days: Math.floor(timeLeft / (1000 * 60 * 60 * 24)),
    hours: Math.floor((timeLeft % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)),
    minutes: Math.floor((timeLeft % (1000 * 60 * 60)) / (1000 * 60)),
    seconds: Math.floor((timeLeft % (1000 * 60)) / 1000)
  };
};

const updateCountdown = () => {
  const timeValues = calculateTimeLeft();

  days.value = timeValues.days;
  hours.value = timeValues.hours;
  minutes.value = timeValues.minutes;
  seconds.value = timeValues.seconds;
};

const startTimer = () => {
  updateCountdown();
  setInterval(updateCountdown, 1000);
};

onMounted(startTimer);
</script>

<template>
  <header class="text-center">
    <h1 class="mt-2 mb-5 text-4xl">New Years Countdown</h1>
  </header>
  <main class="flex justify-center">
    <CountdownSegment data-test="days" label="days" :number="days" />
    <CountdownSegment data-test="hours" label="hours" :number="hours" />
    <CountdownSegment data-test="minutes" label="minutes" :number="minutes" />
    <CountdownSegment data-test="seconds" label="seconds" :number="seconds" />
  </main>
</template>
