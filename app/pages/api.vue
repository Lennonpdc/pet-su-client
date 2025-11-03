<script setup lang="ts">
import SwaggerUI from "swagger-ui-dist/swagger-ui-es-bundle.js"; // ✅ Use the ES bundle entry
import "swagger-ui-dist/swagger-ui.css";
import { onMounted } from "vue";

onMounted(() => {
  SwaggerUI({
    dom_id: "#swagger",
    url: "/swagger/openapi.json", // Replace with your backend swagger endpoint
  });
});
</script>

<template>
  <div id="swagger" class="min-h-screen bg-white" />
</template>
