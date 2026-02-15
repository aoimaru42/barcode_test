<template>
  <div class="app">
    <header class="header">
      <h1>バーコード読み取り練習</h1>
    </header>
    <main class="main">
      <BarcodeScanner />
    </main>
  </div>
</template>

<script setup>
import BarcodeScanner from './components/BarcodeScanner.vue'
</script>

<style>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  font-family: 'Segoe UI', system-ui, sans-serif;
  background: #1a1a2e;
  color: #eee;
  min-height: 100vh;
}
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
.header {
  padding: 1rem 1.5rem;
  background: #16213e;
  border-bottom: 1px solid #0f3460;
}
.header h1 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
}
.main {
  flex: 1;
  padding: 1.5rem;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}
</style>
