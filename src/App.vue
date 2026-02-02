<script setup lang="ts"></script>

<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/about">About</router-link>
    </nav>
    <router-view />
  </div>
</template>

<style scoped>
@reference "./style.css";

nav {
  @apply flex gap-4 p-4 border-b border-border;
}

nav a {
  @apply font-medium text-muted-foreground hover:text-foreground transition-colors;
}

nav a.router-link-active {
  @apply text-foreground;
}
</style>
