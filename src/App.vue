<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-helpdesk-key-123' // build variant 2
const html = ref('<b>Helpdesk</b>')
const category = ref('')
</script>

<template>
  <main>
    <h1>Helpdesk</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="category" placeholder="category" />
  </main>
</template>
