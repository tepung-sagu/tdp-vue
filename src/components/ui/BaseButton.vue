<template>
  <button class="btn rounded-pill" @click="$emit('clickButton')" :type="type">
    <slot></slot>
  </button>
</template>

<script setup>
defineProps({
  type: { type: String, default: "button" },
});
</script>
