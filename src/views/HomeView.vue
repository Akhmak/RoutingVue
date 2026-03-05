<template>
  <section class="home home--hero">
    <div class="home__content">
      <h1 class="home__title">Home page</h1>
      <p class="home__text">
        Amet minim mollit non deserunt ullamco est sit aliqua dolor do amet sint. Velit officia
        consequat duis enim velit mollit. Exercitation veniam consequat sunt nostrud amet.
      </p>
      <RouterLink to="/login">
        <button class="btn">Authorization</button>
      </RouterLink>
    </div>

    <div class="home__hero-art">
      <img class="home__hero-img" src="/tools.png" alt="Tools" />
    </div>
  </section>
</template>

<script setup>
import { RouterLink } from 'vue-router';
</script>

