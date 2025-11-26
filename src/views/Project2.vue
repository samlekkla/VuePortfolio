<template>
  <div class="project-page">
    <!-- Projekt titel -->
    <div class="project-header">
      <h1 class="project-main-title">Projekt 2: Vue.js Portfolio</h1>
    </div>

    <!-- Vad uppgiften gick ut på -->
    <section class="project-section">
      <h2 class="section-heading">Vad uppgiften gick ut på</h2>
      <p class="section-text">
        Detta projekt handlar om grundläggande frontend-utveckling i Vue.js med fokus på styling och användarupplevelse.
        Jag byggde en responsiv portfolio-webbplats(denna hemsida) som visar mina projekt och färdigheter.
        Projektet demonstrerar modern Vue.js-utveckling med komponentbaserad arkitektur,
        Vue Router för navigation, och avancerad CSS med glassmorphism-effekter.
        Målet var att skapa en visuellt tilltalande och användarvänlig portfolio som fungerar perfekt på alla enheter.
      </p>
    </section>

    <!-- Vad jag lärde mig -->
    <section class="project-section">
      <h2 class="section-heading">Vad jag lärde mig</h2>
      <ul class="learning-list">
        <li>Vue.js fundamentals och komponentbaserad utveckling</li>
        <li>Vue Router för single-page application navigation</li>
        <li>Avancerad CSS med glassmorphism och gradient-effekter</li>
        <li>Responsiv design och mobile-first approach</li>
        <li>CSS animationer och övergångar för bättre UX</li>
        <li>Modern JavaScript (ES6+) och Vue Composition API</li>
        <li>Vite för snabb utveckling och byggprocess</li>
        <li>Git versionshantering och deployment till GitHub Pages</li>
      </ul>
    </section>



    <!-- GitHub länk -->
    <div class="project-links">
      <a
        class="github-link"
        href="https://github.com/samlekkla/VuePortfolio"
        target="_blank"
        rel="noopener noreferrer"
      >
        Besök GitHub-repot för projektet →
      </a>
    </div>

    <!-- Tillbaka knapp -->
    <div class="back-button-container">
      <router-link to="/" class="back-button">← Tillbaka till startsidan</router-link>
    </div>
  </div>
</template>

<script setup>
// Project2 komponenten behöver ingen logik, bara template
</script>

<style scoped>
@import '../assets/styles/project2.css';
</style>
