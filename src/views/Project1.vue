<template>
  <div class="project-page">
    <!-- Projekt titel -->
    <div class="project-header">
      <h1 class="project-main-title">Projekt 1: Broadcast-applikation</h1>
    </div>

    <!-- Vad uppgiften gick ut på -->
    <section class="project-section">
      <h2 class="section-heading">Vad uppgiften gick ut på</h2>
      <p class="section-text">
        Detta projekt var en fullständig social media-applikation byggd med MVC-arkitektur, Entity Framework och SQL Database.
        Broadcast-applikationen tillåter användare att skapa konton, posta meddelanden, följa andra användare, ladda upp bilder och 
        interagera genom gilla-markeringar. Jag implementerade avancerade funktioner som användarautentisering, bilduppladdning, 
        rekommendationssystem och felhantering. Projektet demonstrerar djup förståelse för fullstack-utveckling med .NET Core, 
        databasdesign och användarupplevelse.
      </p>
    </section>

    <!-- Vad jag lärde mig -->
    <section class="project-section">
      <h2 class="section-heading">Funktionalitet jag implementerade</h2>
      <ul class="learning-list">
        <li>Avfölja användare - Möjlighet att sluta följa andra användare genom att modifiera PostListen-funktionen</li>
        <li>Bilduppladdning - Funktionalitet för att ladda upp profilbilder och bilder till inlägg med .NET Core och Entity Framework</li>
        <li>Unika användarnamn - Validering vid registrering med .Any()-metoden för att säkerställa unika användarnamn</li>
        <li>Unik styling - Anpassad CSS och JavaScript för attraktiv och interaktiv design</li>
        <li>Gilla-markeringar - System för att "gilla" broadcasts med räknare som visar antal gillningar per inlägg</li>
        <li>Featured-sida - Sida som visar mest populära inlägg sorterade efter gilla-markeringar med .OrderBy() och .Take()</li>
        <li>Rekommendera användare - Separat sida som föreslår användare att följa baserat på .Where()-filtrering</li>
        <li>Felmeddelanden - Omfattande felhantering för tomma inlägg och upptagna användarnamn</li>
      </ul>
    </section>

    <!-- Skärmdumpar -->
    <section class="project-section">
      <h2 class="section-heading">Skärmdumpar</h2>
      <div class="screenshots-grid">
        <!-- Skärmdump 1: Broadcast-applikationen -->
        <div class="screenshot-item">
          <h3 class="screenshot-title">Broadcast-applikationen</h3>
          <img 
            src="/images/Project1.png" 
            alt="Skärmdump av Broadcast-applikationen" 
            class="screenshot-image"
            loading="lazy"
          />
          <p class="screenshot-caption">
            Den kompletta Broadcast-applikationen med användarautentisering, 
            inläggshantering, följar-system och gilla-funktionalitet.
          </p>
        </div>
      </div>
    </section>

    <!-- GitHub länk -->
    <div class="project-links">
      <a
        class="github-link"
        href="https://github.com/samlekkla/BroadcastApp_MVC_EF"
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
// Project1 komponenten behöver ingen logik, bara template
</script>

<style scoped>
@import '../assets/styles/project1.css';
</style>

