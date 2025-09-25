<script setup>
import CountdownHeader from "@/components/CountdownHeader.vue";
</script>
<template>
  <div class="app-wrapper">
    <div class="countdown-box">
      <transition name="slide-fade">
        <CountdownHeader />
      </transition>
    </div>
  </div>
</template>

<style scoped>
.app-wrapper {
  @apply flex items-center justify-center w-full h-full p-10;
}
.countdown-box {
  @apply shadow-md relative bg-white p-5 rounded-lg border-gray-100 border-[1px];
}
body {
  @apply bg-gray-100;
}
</style>
