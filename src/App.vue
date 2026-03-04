<template>
  <div class="layout">
    <header class="layout__header">
      <RouterLink
        to="/home"
        class="nav-link"
        :class="{ 'nav-link--active': isActive('/home') }"
      >
        Home
      </RouterLink>
      <RouterLink
        to="/users"
        class="nav-link"
        :class="{ 'nav-link--active': isActive('/users') }"
      >
        Users
      </RouterLink>
      <RouterLink
        to="/profile"
        class="nav-link"
        :class="{ 'nav-link--active': isActive('/profile') }"
      >
        Profile
      </RouterLink>
    </header>

    <main class="layout__main">
      <RouterView />
    </main>

    <footer class="layout__footer">
      <div class="layout__footer-icons">
        <span class="icon-square">f</span>
        <span class="icon-square">i</span>
        <span class="icon-square">t</span>
        <span class="icon-square">in</span>
      </div>
      <div>Copyright &copy;2020 All rights reserved</div>
    </footer>
  </div>
</template>

<script setup>
import { useRoute, RouterLink, RouterView } from 'vue-router';

const route = useRoute();

const isActive = (path) => route.path.startsWith(path);
</script>

