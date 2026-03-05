<template>
  <div class="layout">
    <header class="layout__header">
      <nav class="layout__nav">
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
      </nav>
    </header>

    <main class="layout__main">
      <RouterView />
    </main>

    <footer class="layout__footer">
      <div class="layout__footer-icons">
        <a href="#" aria-label="Facebook" class="social-icon social-icon--facebook">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path
              d="M13.5 21v-7h2.3l.4-3h-2.7V9.1c0-.9.3-1.5 1.6-1.5H16V5.1C15.7 5 14.9 5 14 5c-2.4 0-4 1.4-4 4v2.9H7.5v3H10v7h3.5z"
              fill="currentColor"
            />
          </svg>
        </a>
        <a href="#" aria-label="Instagram" class="social-icon social-icon--instagram">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <rect x="3" y="3" width="18" height="18" rx="5" ry="5" fill="none" stroke="currentColor" stroke-width="1.6" />
            <circle cx="12" cy="12" r="4" fill="none" stroke="currentColor" stroke-width="1.6" />
            <circle cx="17" cy="7" r="1.2" fill="currentColor" />
          </svg>
        </a>
        <a href="#" aria-label="Twitter" class="social-icon social-icon--twitter">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path
              d="M19.5 7.5c-.6.3-1.2.4-1.9.5.7-.4 1.2-1 1.4-1.8-.6.4-1.3.6-2 .8-.6-.6-1.4-1-2.3-1-1.7 0-3 1.3-3 3 0 .2 0 .5.1.7-2.4-.1-4.5-1.3-5.9-3.1-.3.5-.4 1-.4 1.6 0 1.1.6 2.1 1.6 2.7-.5 0-1-.2-1.5-.4v.1c0 1.5 1.1 2.7 2.5 3-.3.1-.6.1-.9.1-.2 0-.4 0-.6-.1.4 1.2 1.6 2.1 3 2.1-1.1.9-2.5 1.4-4 1.4H5c1.4.9 3.1 1.5 4.9 1.5 5.8 0 9-4.8 9-9 0-.1 0-.3 0-.4.6-.4 1.1-1 1.6-1.6z"
              fill="currentColor"
            />
          </svg>
        </a>
        <a href="#" aria-label="LinkedIn" class="social-icon social-icon--linkedin">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path
              d="M6.3 19.5H4V9.3h2.3v10.2zM5.1 8.2C4.3 8.2 3.7 7.6 3.7 7s.6-1.2 1.4-1.2 1.4.5 1.4 1.2c0 .6-.6 1.2-1.4 1.2zM20 19.5h-2.3v-5.5c0-1.3-.5-2.2-1.7-2.2-1 0-1.5.7-1.8 1.3-.1.2-.1.5-.1.8v5.6H11.8V9.3h2.3v1.5c.3-.5 1.1-1.7 2.8-1.7 2 0 3.2 1.3 3.2 3.9v6.5z"
              fill="currentColor"
            />
          </svg>
        </a>
      </div>
      <div class="layout__footer-copy">Copyright &copy;2020 All rights reserved</div>
    </footer>
  </div>
</template>

<script setup>
import { useRoute, RouterLink, RouterView } from 'vue-router';

const route = useRoute();

const isActive = (path) => route.path.startsWith(path);
</script>

