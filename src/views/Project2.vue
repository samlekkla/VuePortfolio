<template>
  <div class="project-page">
    <!-- Projekt titel -->
    <div class="project-header">
      <h1 class="project-main-title">Projekt 2: Backend och API-utveckling</h1>
    </div>

    <!-- Vad uppgiften gick ut på -->
    <section class="project-section">
      <h2 class="section-heading">Vad uppgiften gick ut på</h2>
      <p class="section-text">
        I detta projekt fokuserade jag på backend-utveckling och att bygga REST API:er.
        Uppgiften gick ut på att skapa en server med Node.js och Express som kunde hantera
        HTTP-förfrågningar, kommunicera med en databas och returnera data i JSON-format.
        Jag lärde mig hur man strukturerar en backend-applikation, hanterar routes och
        implementerar CRUD-operationer (Create, Read, Update, Delete).
      </p>
    </section>

    <!-- Vad jag lärde mig -->
    <section class="project-section">
      <h2 class="section-heading">Vad jag lärde mig</h2>
      <ul class="learning-list">
        <li>Hur man sätter upp en Node.js server med Express</li>
        <li>Skapa REST API:er med olika HTTP-metoder (GET, POST, PUT, DELETE)</li>
        <li>Hantera request och response i Express</li>
        <li>Ansluta till databaser och utföra databasoperationer</li>
        <li>Validera och hantera inkommande data</li>
        <li>Felhantering och error responses</li>
        <li>Strukturera backend-kod på ett organiserat sätt</li>
      </ul>
    </section>

    <!-- Skärmdumpar -->
    <section class="project-section">
      <h2 class="section-heading">Skärmdumpar</h2>
      <div class="screenshots-grid">
        <!-- Skärmdump 1: Koden -->
        <div class="screenshot-item">
          <h3 class="screenshot-title">Server-koden</h3>
          <img 
            src="" 
            alt="Skärmdump av server-koden från Projekt 2 - Lägg till din bild här" 
            class="screenshot-image"
          />
          <p class="screenshot-caption">
            Här ser du hur jag strukturerade server-filen med Express routes
            och databasanslutning.
          </p>
        </div>

        <!-- Skärmdump 2: Resultatet -->
        <div class="screenshot-item">
          <h3 class="screenshot-title">API-respons</h3>
          <img 
            src="" 
            alt="Skärmdump av API-respons från Projekt 2 - Lägg till din bild här" 
            class="screenshot-image"
          />
          <p class="screenshot-caption">
            Ett exempel på hur API:et returnerar data i JSON-format när man
            gör en GET-förfrågan.
          </p>
        </div>

        <!-- Skärmdump 3: Extra bild -->
        <div class="screenshot-item">
          <h3 class="screenshot-title">Databasstruktur</h3>
          <img 
            src="" 
            alt="Skärmdump av databasstrukturen från Projekt 2 - Lägg till din bild här" 
            class="screenshot-image"
          />
          <p class="screenshot-caption">
            En bild som visar databasstrukturen och hur tabellerna är relaterade
            till varandra.
          </p>
        </div>
      </div>
    </section>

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
.project-page {
  animation: fadeInUp 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  max-width: 1100px;
  margin: 0 auto;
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

.project-header {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 24px;
  padding: 3rem 2rem;
  margin-bottom: 2.5rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  text-align: center;
  position: relative;
  overflow: hidden;
}

.project-header::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(102, 126, 234, 0.15) 0%, transparent 70%);
  animation: rotate 15s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.project-main-title {
  font-size: 3rem;
  font-weight: 900;
  background: linear-gradient(135deg, #ffffff 0%, rgba(255, 255, 255, 0.8) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-family: 'Space Grotesk', sans-serif;
  letter-spacing: -1px;
  position: relative;
  z-index: 1;
}

.project-section {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 24px;
  padding: 3rem 2.5rem;
  margin-bottom: 2.5rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.section-heading {
  font-size: 2rem;
  font-weight: 800;
  margin-bottom: 2rem;
  background: linear-gradient(135deg, #ffffff 0%, rgba(255, 255, 255, 0.7) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-family: 'Space Grotesk', sans-serif;
  border-bottom: 2px solid rgba(102, 126, 234, 0.5);
  padding-bottom: 1rem;
  position: relative;
}

.section-heading::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 100px;
  height: 2px;
  background: linear-gradient(135deg, #667eea 0%, #f093fb 100%);
  border-radius: 2px;
}

.section-text {
  font-size: 1.15rem;
  color: rgba(255, 255, 255, 0.85);
  line-height: 1.9;
  font-weight: 400;
}

.learning-list {
  list-style: none;
  padding: 0;
}

.learning-list li {
  font-size: 1.1rem;
  color: rgba(255, 255, 255, 0.9);
  padding: 1.25rem 1.5rem;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  border-left: 4px solid rgba(102, 126, 234, 0.8);
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.learning-list li::before {
  content: "✓ ";
  color: rgba(102, 126, 234, 1);
  font-weight: bold;
  margin-right: 0.75rem;
  font-size: 1.2rem;
}

.learning-list li:hover {
  transform: translateX(8px);
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 100%);
  border-left-color: rgba(102, 126, 234, 1);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.3);
}

.screenshots-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.screenshot-item {
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border-radius: 20px;
  padding: 2rem;
  border: 1px solid rgba(255, 255, 255, 0.15);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.screenshot-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transition: left 0.5s;
}

.screenshot-item:hover::before {
  left: 100%;
}

.screenshot-item:hover {
  border-color: rgba(255, 255, 255, 0.3);
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.3);
  transform: translateY(-5px);
}

.screenshot-title {
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 1.25rem;
  background: linear-gradient(135deg, #ffffff 0%, rgba(255, 255, 255, 0.8) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-family: 'Space Grotesk', sans-serif;
}

.screenshot-image {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 16px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
  border: 2px dashed rgba(255, 255, 255, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.25rem;
  transition: all 0.3s ease;
}

.screenshot-item:hover .screenshot-image {
  border-color: rgba(255, 255, 255, 0.5);
  transform: scale(1.02);
}

.screenshot-caption {
  font-size: 1rem;
  color: rgba(255, 255, 255, 0.75);
  line-height: 1.7;
  font-style: italic;
  font-weight: 300;
}

.back-button-container {
  text-align: center;
  margin-top: 4rem;
}

.back-button {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.8) 0%, rgba(118, 75, 162, 0.8) 50%, rgba(250, 147, 251, 0.8) 100%);
  backdrop-filter: blur(10px);
  color: white;
  padding: 1.25rem 2.5rem;
  border-radius: 16px;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.05rem;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
  border: 1px solid rgba(255, 255, 255, 0.2);
  position: relative;
  overflow: hidden;
}

.back-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
}

.back-button:hover::before {
  left: 100%;
}

.back-button:hover {
  transform: translateY(-5px) scale(1.05);
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.5);
  background: linear-gradient(135deg, rgba(102, 126, 234, 1) 0%, rgba(118, 75, 162, 1) 50%, rgba(250, 147, 251, 1) 100%);
}

/* Responsiv design */
@media (max-width: 768px) {
  .project-main-title {
    font-size: 2rem;
  }

  .section-heading {
    font-size: 1.6rem;
  }

  .project-section {
    padding: 2rem 1.5rem;
  }

  .project-header {
    padding: 2rem 1.5rem;
  }

  .screenshots-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .screenshot-image {
    height: 180px;
  }
}
</style>
