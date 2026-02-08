<script setup>
import { ref } from 'vue'
const name = ref('')
const birthYear = ref('')
const apiBase = ref(import.meta.env.VITE_API_URL || 'http://localhost:8081')
const result = ref(null)
const error = ref(null)

async function handleSubmit(e) {
  e.preventDefault()
  error.value = null
  result.value = 'Loading…'
  try {
    const base = (apiBase.value || '').replace(/\/$/, '')
    const url = `${base}/greet?name=${encodeURIComponent(name.value)}&birth_year=${encodeURIComponent(birthYear.value)}`
    const res = await fetch(url)
    const data = await res.json()
    result.value = res.ok ? JSON.stringify(data, null, 2) : `Error: ${data.error || res.status}`
  } catch (err) {
    error.value = err.message
    result.value = null
  }
}
</script>

<template>
  <div style="max-width: 400px; margin: 2rem auto; padding: 16px; font-family: system-ui">
    <h1>Greet (Vue + Go)</h1>
    <p>Vue frontend + Go API — one repo.</p>
    <form @submit="handleSubmit">
      <label style="display:block;margin-bottom:8px">Name</label>
      <input v-model="name" required placeholder="Alice" style="width:100%;padding:8px;margin-bottom:12px;box-sizing:border-box" />
      <label style="display:block;margin-bottom:8px">Birth year</label>
      <input v-model.number="birthYear" type="number" required placeholder="1990" style="width:100%;padding:8px;margin-bottom:12px;box-sizing:border-box" />
      <label style="display:block;margin-bottom:8px">API URL</label>
      <input v-model="apiBase" placeholder="http://localhost:8081" style="width:100%;padding:8px;margin-bottom:12px;box-sizing:border-box" />
      <button type="submit" style="padding:8px 16px">Greet</button>
    </form>
    <p v-if="error" style="color:#c00">Error: {{ error }}</p>
    <pre v-if="result" style="background:#f0f0f0;padding:16px;border-radius:4px;white-space:pre-wrap">{{ result }}</pre>
  </div>
</template>
