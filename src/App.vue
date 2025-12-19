<script setup>
import HelloWorld from './components/Header.vue'
</script>

<template>
  <div id="app">
    <nav class="main-nav">
      <router-link to="/" class="nav-link">
        <i class="fas fa-home"></i> Home
      </router-link>
      <router-link to="/transactions" class="nav-link">
        <i class="fas fa-history"></i> Riwayat Transaksi
      </router-link>
      <router-link to="/about" class="nav-link">
        <i class="fas fa-info-circle"></i> Tentang
      </router-link>
    </nav>
    <router-view />
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background-color: #f5f7fa;
  color: #333;
  line-height: 1.6;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px;
}

.main-nav {
  background: linear-gradient(135deg, #2c3e50, #4a6491);
  padding: 15px 20px;
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-bottom: 20px;
}

.nav-link {
  color: white;
  text-decoration: none;
  padding: 10px 20px;
  border-radius: 5px;
  transition: background-color 0.3s;
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.nav-link.router-link-active {
  background-color: #4CAF50;
}

.notification {
  position: fixed;
  top: 20px;
  right: 20px;
  background-color: #4CAF50;
  color: white;
  padding: 15px 20px;
  border-radius: 5px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  font-weight: 600;
  animation: slideIn 0.3s ease-out;
}

@keyframes slideIn {
  from { transform: translateX(100%); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}

@keyframes slideOut {
  from { transform: translateX(0); opacity: 1; }
  to { transform: translateX(100%); opacity: 0; }
}
</style>