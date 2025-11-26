<template>
  <div id="app">
    <!-- Header komponent med navigation -->
    <Header />
    
    <!-- Router view visar den aktiva sidan -->
    <main class="main-content">
      <router-view />
    </main>
    
    <!-- Footer -->
    <footer class="footer">
      <p>&copy; 2024 Min Portfolio - Distansakademin</p>
    </footer>
  </div>
</template>

<script setup>
// Importerar Header komponenten
import Header from './components/Header.vue'
</script>

<style>
@import './assets/styles/global.css';
</style>


