<template>
  <section>
    <div class="card">
      <h1 class="profile__title">
        <span v-if="error">{{ error }}</span>
        <span v-else>My profile</span>
      </h1>

      <div v-if="loading" class="text-muted">Loading profile...</div>

      <div v-else-if="user && !error" class="profile">
        <div class="profile__info">
          <div><strong>Username:</strong> {{ user.username }}</div>
          <div><strong>Name:</strong> {{ user.firstName }}</div>
          <div><strong>Lastname:</strong> {{ user.lastName }}</div>
          <div><strong>Gender:</strong> {{ user.gender }}</div>
          <div><strong>Email:</strong> {{ user.email }}</div>
        </div>

        <div>
          <img
            v-if="user.image"
            :src="user.image"
            alt="avatar"
            class="profile__avatar"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue';

const user = ref(null);
const loading = ref(true);
const error = ref('');

const withTimeout = (ms) => {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), ms);
  return { signal: controller.signal, clear: () => clearTimeout(timeoutId) };
};

onMounted(async () => {
  const token = localStorage.getItem('token');

  if (!token) {
    error.value = 'User is not authorized';
    loading.value = false;
    return;
  }

  try {
    const timeout = withTimeout(10000);
    const options = {
      method: 'GET',
      headers: {
        Authorization: `Bearer ${token}`
      },
      signal: timeout.signal
    };

    let res;
    try {
      res = await fetch('https://dummyjson.com/auth/me', options);
    } catch {
      res = await fetch('/api/auth/me', options);
    }
    timeout.clear();

    const data = await res.json();

    if (!res.ok) {
      error.value = data.message || 'Invalid token';
      return;
    }

    user.value = data;
  } catch (e) {
    error.value =
      e?.name === 'AbortError'
        ? 'Timeout: cannot reach dummyjson.com (check internet / firewall)'
        : e?.message || 'Network error';
  } finally {
    loading.value = false;
  }
});
</script>

