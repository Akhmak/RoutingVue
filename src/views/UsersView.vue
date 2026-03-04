<template>
  <section>
    <div class="card">
      <h2 style="margin-top: 0; margin-bottom: 20px;">Users</h2>

      <div v-if="loading" class="text-muted">Loading users...</div>
      <div v-else-if="error" class="card__error">{{ error }}</div>

      <div v-else class="users-list">
        <div v-for="user in users" :key="user.id" class="users-list__item">
          <div>
            <div class="users-list__name">
              {{ user.firstName }} {{ user.lastName }} {{ user.maidenName }}
            </div>
          </div>
          <div class="text-muted">
            {{ user.email }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue';

const users = ref([]);
const loading = ref(true);
const error = ref('');

onMounted(async () => {
  try {
    const res = await fetch('https://dummyjson.com/users');
    const data = await res.json();
    if (!res.ok) {
      throw new Error(data.message || 'Failed to load users');
    }
    users.value = data.users || [];
  } catch (e) {
    error.value = e.message || 'Unknown error';
  } finally {
    loading.value = false;
  }
});
</script>

