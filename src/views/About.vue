<template>
  <div class="flex flex-col items-center justify-center min-h-screen p-8">
    <h1 class="text-4xl font-bold mb-4">About</h1>
    <p class="text-lg text-muted-foreground mb-8">This is the about page.</p>
    <nav>
      <router-link 
        to="/" 
        class="text-primary hover:text-primary/80 font-semibold underline underline-offset-4"
      >
        Go to Home
      </router-link>
    </nav>
  </div>
</template>

<script setup lang="ts">
</script>

