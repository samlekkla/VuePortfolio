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
/* Globala stilar - Modern 2025 Design */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Space+Grotesk:wght@400;500;600;700;800&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  --secondary-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  --accent-gradient: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
  --dark-bg: #0a0e27;
  --glass-bg: rgba(255, 255, 255, 0.08);
  --glass-border: rgba(255, 255, 255, 0.18);
  --text-primary: #ffffff;
  --text-secondary: rgba(255, 255, 255, 0.8);
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  line-height: 1.7;
  color: var(--text-primary);
  background: var(--dark-bg);
  background-image: 
    radial-gradient(at 0% 0%, rgba(102, 126, 234, 0.4) 0px, transparent 50%),
    radial-gradient(at 100% 0%, rgba(118, 75, 162, 0.4) 0px, transparent 50%),
    radial-gradient(at 100% 100%, rgba(250, 112, 154, 0.3) 0px, transparent 50%),
    radial-gradient(at 0% 100%, rgba(79, 172, 254, 0.3) 0px, transparent 50%);
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
}

body::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(circle at 20% 50%, rgba(102, 126, 234, 0.2) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(250, 112, 154, 0.2) 0%, transparent 50%),
    radial-gradient(circle at 40% 20%, rgba(79, 172, 254, 0.15) 0%, transparent 50%);
  pointer-events: none;
  z-index: 0;
  animation: gradientShift 20s ease infinite;
}

@keyframes gradientShift {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.8; }
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 1;
}

.main-content {
  flex: 1;
  padding: 3rem 1.5rem;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.footer {
  background: var(--glass-bg);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-top: 1px solid var(--glass-border);
  color: var(--text-secondary);
  text-align: center;
  padding: 2.5rem;
  margin-top: 5rem;
  font-weight: 300;
  letter-spacing: 1px;
  font-size: 0.95rem;
}

/* Smooth scrolling */
html {
  scroll-behavior: smooth;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.05);
}

::-webkit-scrollbar-thumb {
  background: var(--primary-gradient);
  border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--secondary-gradient);
}

/* Responsiv design */
@media (max-width: 768px) {
  .main-content {
    padding: 2rem 1rem;
  }
  
  .footer {
    padding: 2rem 1rem;
    font-size: 0.85rem;
  }
}
</style>


