<template>
  <div class="home">
    <!-- Presentation sektion -->
    <section class="hero">
      <div class="hero-content">
        <h1 class="hero-title">Välkommen till min portfolio!</h1>
        <p class="hero-text">
          Hej! Jag är en utvecklare som nyligen har gått kursen på Distansakademin.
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
          <p>Node.js, Express, API-utveckling</p>
        </div>
        <div class="skill-card">
          <h3>Databas</h3>
          <p>SQL, MongoDB, Databasdesign</p>
        </div>
        <div class="skill-card">
          <h3>Verktyg</h3>
          <p>Git, VS Code, NPM</p>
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
              Ett fullstack-projekt där jag kombinerade frontend, backend
              och databas för att skapa en komplett applikation.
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
.home {
  animation: fadeInUp 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Hero sektion - Glassmorphism */
.hero {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 24px;
  padding: 4rem 3rem;
  margin-bottom: 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(102, 126, 234, 0.1) 0%, transparent 70%);
  animation: rotate 20s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.hero-content {
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
  position: relative;
  z-index: 1;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 900;
  margin-bottom: 2rem;
  background: linear-gradient(135deg, #ffffff 0%, rgba(255, 255, 255, 0.8) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-family: 'Space Grotesk', sans-serif;
  letter-spacing: -1px;
  line-height: 1.2;
  text-shadow: 0 0 40px rgba(102, 126, 234, 0.3);
}

.hero-text {
  font-size: 1.25rem;
  color: rgba(255, 255, 255, 0.85);
  line-height: 1.9;
  font-weight: 400;
  max-width: 700px;
  margin: 0 auto;
}

/* Kunskaper sektion */
.skills {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 24px;
  padding: 4rem 3rem;
  margin-bottom: 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.section-title {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 3rem;
  text-align: center;
  background: linear-gradient(135deg, #ffffff 0%, rgba(255, 255, 255, 0.7) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-family: 'Space Grotesk', sans-serif;
  letter-spacing: -0.5px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 2rem;
  max-width: 1100px;
  margin: 0 auto;
}

.skill-card {
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 50%, rgba(250, 147, 251, 0.3) 100%);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 2.5rem 2rem;
  border-radius: 20px;
  text-align: center;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.skill-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

.skill-card:hover::before {
  left: 100%;
}

.skill-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 20px 40px rgba(102, 126, 234, 0.4);
  border-color: rgba(255, 255, 255, 0.4);
}

.skill-card h3 {
  font-size: 1.6rem;
  margin-bottom: 0.75rem;
  font-weight: 700;
  font-family: 'Space Grotesk', sans-serif;
}

.skill-card p {
  font-size: 1rem;
  opacity: 0.95;
  font-weight: 400;
}

/* Filosofi sektion */
.philosophy {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 24px;
  padding: 4rem 3rem;
  margin-bottom: 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.philosophy-content {
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
}

.philosophy-text {
  font-size: 1.4rem;
  color: rgba(255, 255, 255, 0.9);
  line-height: 2;
  font-style: italic;
  font-weight: 400;
  padding: 2.5rem;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.15) 0%, rgba(118, 75, 162, 0.15) 100%);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  border-left: 4px solid rgba(102, 126, 234, 0.6);
  border-right: 4px solid rgba(250, 147, 251, 0.6);
  position: relative;
}

.philosophy-text::before {
  content: '"';
  font-size: 6rem;
  position: absolute;
  top: -20px;
  left: 20px;
  color: rgba(102, 126, 234, 0.2);
  font-family: serif;
  line-height: 1;
}

/* Projekt sektion */
.projects {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 24px;
  padding: 4rem 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.section-subtitle {
  text-align: center;
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 3rem;
  font-size: 1.1rem;
  font-weight: 400;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2.5rem;
  max-width: 1300px;
  margin: 0 auto;
}

.project-card {
  text-decoration: none;
  color: inherit;
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 20px;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  display: block;
  position: relative;
}

.project-card::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(250, 147, 251, 0.1) 100%);
  opacity: 0;
  transition: opacity 0.4s ease;
  z-index: 0;
}

.project-card:hover::after {
  opacity: 1;
}

.project-card:hover {
  transform: translateY(-15px) scale(1.02);
  box-shadow: 0 30px 60px rgba(102, 126, 234, 0.4);
  border-color: rgba(255, 255, 255, 0.3);
}

.project-card-content {
  padding: 2.5rem;
  position: relative;
  z-index: 1;
}

.project-title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 1.25rem;
  background: linear-gradient(135deg, #ffffff 0%, rgba(255, 255, 255, 0.8) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-family: 'Space Grotesk', sans-serif;
}

.project-description {
  color: rgba(255, 255, 255, 0.8);
  line-height: 1.8;
  margin-bottom: 2rem;
  font-size: 1.05rem;
}

.project-link {
  color: rgba(255, 255, 255, 0.95);
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  font-size: 1.05rem;
}

.project-card:hover .project-link {
  transform: translateX(8px);
  color: white;
}

.project-link::after {
  content: '→';
  transition: transform 0.3s ease;
}

.project-card:hover .project-link::after {
  transform: translateX(5px);
}

/* Responsiv design */
@media (max-width: 768px) {
  .hero {
    padding: 3rem 2rem;
  }

  .hero-title {
    font-size: 2.5rem;
  }

  .hero-text {
    font-size: 1.1rem;
  }

  .section-title {
    font-size: 2rem;
  }

  .skills,
  .philosophy,
  .projects {
    padding: 3rem 2rem;
  }

  .skills-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .projects-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .philosophy-text {
    font-size: 1.2rem;
    padding: 2rem 1.5rem;
  }
}
</style>

