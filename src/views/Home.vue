<template>
  <div class="home">
    <!-- Presentation sektion -->
    <section class="hero">
      <div class="hero-content">
        <h1 class="hero-title">Välkommen till min portfolio!</h1>
        <p class="hero-text">
          Hej!, 
          Jag är en utvecklare som nyligen har gått kursen på Distansakademin.
          Här kan du se alla projekt och övningar jag har gjort under kursen.
          Denna portfolio visar min resa från nybörjare till någon som kan bygga
          fungerande webbapplikationer.
        </p>
      </div>
    </section>

    <!-- Kunskaper sektion -->
    <section class="skills">
      <h2 class="section-title">Mina kunskaper</h2>
      <div class="skills-grid">
        <div class="skill-card">
          <h3>Frontend</h3>
          <p>Vue.js, HTML, CSS, JavaScript</p>
        </div>
        <div class="skill-card">
          <h3>Backend</h3>
          <p>C#, ASP .NET, Node.js, API-utveckling</p>
        </div>
        <div class="skill-card">
          <h3>Databas</h3>
          <p>SQL, MongoDB, Databasdesign</p>
        </div>
        <div class="skill-card">
          <h3>Verktyg</h3>
          <p>Git, VS Code, Visual Studio, NPM</p>
        </div>
      </div>
    </section>

    <!-- Filosofi sektion -->
    <section class="philosophy">
      <div class="philosophy-content">
        <h2 class="section-title">Vad jag tycker är roligast</h2>
        <p class="philosophy-text">
          Jag tycker att det är roligast när jag kan jobba med hela kedjan:
          frontend, backend och databas samtidigt. Det ger mig en komplett
          förståelse för hur allt hänger ihop och gör utvecklingen mycket mer
          intressant och givande.
        </p>
      </div>
    </section>

    <!-- Projekt sektion -->
    <section class="projects">
      <h2 class="section-title">Mina projekt</h2>
      <p class="section-subtitle">
        Klicka på ett projekt för att läsa mer om vad jag lärde mig
      </p>
      <div class="projects-grid">
        <!-- Projekt 1 kort -->
        <router-link to="/project1" class="project-card">
          <div class="project-card-content">
            <h3 class="project-title">Projekt 1</h3>
            <p class="project-description">
              Ett spännande projekt där jag lärde mig grunderna i Vue.js
              och hur man bygger interaktiva webbapplikationer.
            </p>
            <span class="project-link">Läs mer →</span>
          </div>
        </router-link>

        <!-- Projekt 2 kort -->
        <router-link to="/project2" class="project-card">
          <div class="project-card-content">
            <h3 class="project-title">Projekt 2</h3>
            <p class="project-description">
              Här arbetade jag med backend-utveckling och API:er för att
              skapa en fungerande server med databasanslutning.
            </p>
            <span class="project-link">Läs mer →</span>
          </div>
        </router-link>

        <!-- Projekt 3 kort -->
        <router-link to="/project3" class="project-card">
          <div class="project-card-content">
            <h3 class="project-title">Projekt 3</h3>
            <p class="project-description">
              En Drink Recipe Manager byggd som MVC-app med full CRUD mot
              MongoDB där jag visar hur jag jobbar med hela kedjan.
            </p>
            <span class="project-link">Läs mer →</span>
          </div>
        </router-link>
      </div>
    </section>
  </div>
</template>

<script setup>
// Home komponenten behöver ingen logik, bara template
</script>

<style scoped>
@import '../assets/styles/home.css';
</style>

