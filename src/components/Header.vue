<template>
  <header class="header">
    <nav class="nav">
      <div class="nav-brand">
        <h1>Sam Lekkla</h1>
      </div>
      <ul class="nav-links">
        <!-- Navigation länkar med router-link -->
        <li>
          <router-link to="/" class="nav-link">Hem</router-link>
        </li>
        <li>
          <router-link to="/project1" class="nav-link">Projekt 1</router-link>
        </li>
        <li>
          <router-link to="/project2" class="nav-link">Projekt 2</router-link>
        </li>
        <li>
          <router-link to="/project3" class="nav-link">Projekt 3</router-link>
        </li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
@import '../assets/styles/header.css';
</style>


