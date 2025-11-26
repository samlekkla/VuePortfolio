<template>
  <div class="project-page">
    <!-- Projekt titel -->
    <div class="project-header">
      <h1 class="project-main-title">Projekt 3: Fullstack-applikation</h1>
    </div>

    <!-- Vad uppgiften gick ut på -->
    <section class="project-section">
      <h2 class="section-heading">Vad uppgiften gick ut på</h2>
      <p class="section-text">
        Detta var det största projektet där jag kombinerade allt jag hade lärt mig.
        Jag byggde en Drink Recipe Manager som en klassisk MVC-applikation med full
        CRUD-funktionalitet och MongoDB som databass. Fokus låg på att skapa tydliga
        controllers, modeller och vyer som samarbetar genom ett robust API.
        Projektet visar hur jag tänker när jag bygger en produktionslik lösning med
        strukturerad kod, säker datalagring och tydligt UI.
      </p>
    </section>

    <!-- Vad jag lärde mig -->
    <section class="project-section">
      <h2 class="section-heading">Vad jag lärde mig</h2>
      <ul class="learning-list">
        <li>Hur man integrerar frontend och backend i ett MVC-flöde</li>
        <li>Skicka HTTP-förfrågningar mellan controllers och tjänster</li>
        <li>Bygga CRUD-endpoints som kopplar till MongoDB-dokument</li>
        <li>Validera data innan den sparas och hantera fel på servern</li>
        <li>Skapa vyer som visualiserar cocktails, ingredienser och status</li>
        <li>Jobba med asynkrona anrop, promises och tydlig state-hantering</li>
        <li>Debugga problem som uppstår mellan de olika lagren i appen</li>
      </ul>
    </section>

    <!-- Skärmdumpar -->
    <section class="project-section">
      <h2 class="section-heading">Skärmdumpar</h2>
      <div class="screenshots-grid">
        <!-- Skärmdump 1: Frontend-koden -->
        <div class="screenshot-item">
          <h3 class="screenshot-title">MVC-vyer</h3>
          <img 
            src="/images/drink-manager.jpg" 
            alt="Skärmdump av MVC-vyn för Drink Recipe Manager" 
            class="screenshot-image"
            loading="lazy"
          />
          <p class="screenshot-caption">
            Vyerna där användaren kan skapa, läsa, uppdatera och ta bort drinkar
            och ingredienser på ett tydligt sätt.
          </p>
        </div>


      </div>
    </section>

    <!-- Tillbaka knapp -->
    <div class="project-links">
      <a
        class="github-link"
        href="https://github.com/samlekkla/DrinkRecipesApp_MVC_MongoDB"
        target="_blank"
        rel="noopener noreferrer"
      >
        Besök GitHub-repot för projektet →
      </a>
    </div>

    <div class="back-button-container">
      <router-link to="/" class="back-button">← Tillbaka till startsidan</router-link>
    </div>
  </div>
</template>

<script setup>
// Project3 komponenten behöver ingen logik, bara template
</script>

<style scoped>
@import '../assets/styles/project3.css';
</style>

