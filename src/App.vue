<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Keep your portfolio yours</h1>
    <p>Fake agencies reuse models' pictures. Check where yours are being used.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Keep your contracts and releases handy.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
