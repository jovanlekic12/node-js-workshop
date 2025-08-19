<script setup lang="ts">
const fetchData = async () => {
  const response = await fetch("http://localhost:9000/products");
  const result = await response.json();
  console.log(result);
};
fetchData();
</script>

<template></template>

<style scoped></style>
