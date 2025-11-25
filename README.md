# Vue.js Portfolio - Distansakademin

En modern och snygg portfolio byggd med Vue 3 som visar upp alla projekt och övningar från kursen på Distansakademin.

## Projektbeskrivning

Denna portfolio är en sammanfattning av vad jag har lärt mig under kursen. Den innehåller:
- En startsida med presentation och kunskaper
- Tre projektsidor med detaljerad information om varje projekt
- Modern design med hover-effekter och responsiv layout
- Navigation mellan olika sidor

## Teknisk struktur

Projektet är byggt med:
- **Vue 3** med Composition API
- **Vue Router** för navigation
- **Vite** som build tool
- **Vanilla CSS** för styling (inga externa CSS-ramverk)

## Filstruktur

```
VuePortfolio/
├── index.html          # HTML entry point
├── package.json        # Projekt dependencies
├── vite.config.js     # Vite konfiguration
├── README.md          # Denna fil
└── src/
    ├── main.js        # Vue app entry point
    ├── App.vue        # Huvudkomponent
    ├── router.js      # Router konfiguration
    ├── components/
    │   └── Header.vue # Navigation komponent
    └── views/
        ├── Home.vue      # Startsida
        ├── Project1.vue  # Projekt 1 sida
        ├── Project2.vue  # Projekt 2 sida
        └── Project3.vue  # Projekt 3 sida
```

## Installation och start

Följ dessa steg för att köra projektet:

### 1. Installera dependencies

```bash
npm install
```

Detta kommer att installera alla nödvändiga paket:
- vue (^3.4.0)
- vue-router (^4.2.5)
- vite (^5.0.0)
- @vitejs/plugin-vue (^5.0.0)

### 2. Starta utvecklingsservern

```bash
npm run dev
```

Detta startar en lokal utvecklingsserver. Öppna webbläsaren och gå till den URL som visas i terminalen (vanligtvis `http://localhost:5173`).

### 3. Bygg för produktion

När du är redo att bygga projektet för produktion:

```bash
npm run build
```

Detta skapar en `dist` mapp med optimerade filer.

### 4. Förhandsgranska produktionsversionen

```bash
npm run preview
```

Detta startar en lokal server som visar den byggda produktionsversionen.

## Kommandon sammanfattning

```bash
# Installera dependencies
npm install

# Starta utvecklingsserver
npm run dev

# Bygg för produktion
npm run build

# Förhandsgranska produktionsversion
npm run preview
```

## Anpassning

### Lägga till bilder

För att lägga till skärmdumpar i projektsidorna:
1. Lägg dina bilder i en `public` mapp (skapa den om den inte finns)
2. Uppdatera `src` attributet i `<img>` taggarna i Project1.vue, Project2.vue och Project3.vue
3. Använd sökvägar som `/bildnamn.jpg` (Vite hanterar public-mappen automatiskt)

### Ändra texter

Alla texter finns i respektive Vue-komponent:
- `src/views/Home.vue` - Startsidans innehåll
- `src/views/Project1.vue` - Projekt 1 information
- `src/views/Project2.vue` - Projekt 2 information
- `src/views/Project3.vue` - Projekt 3 information

### Ändra färger och styling

Alla stilar finns i `<style>` sektionerna i respektive komponent. Huvudfärgerna är:
- Primär färg: `#667eea` (lila/blå)
- Sekundär färg: `#764ba2` (lila)
- Bakgrund: Gradient från `#667eea` till `#764ba2`

## Funktioner

- ✅ Responsiv design för mobil och desktop
- ✅ Modern UI med hover-effekter
- ✅ Smooth transitions och animationer
- ✅ Router-baserad navigation
- ✅ Komponentbaserad struktur
- ✅ Vue 3 Composition API
- ✅ Tydlig och enkel svenska i all text

## Licens

Detta projekt är skapat för kursen på Distansakademin.

