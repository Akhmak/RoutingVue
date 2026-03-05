<template>
  <section>
    <div class="card card--auth">
      <div class="card__title">
        <span>Authorization</span>
        <span v-if="error" class="card__error">{{ error }}</span>
      </div>

      <form @submit.prevent="handleSubmit">
        <div class="form-field">
          <label for="login">Username</label>
          <input
            id="login"
            v-model="username"
            type="text"
            class="input"
            autocomplete="username"
            required
          />
        </div>

        <div class="form-field">
          <label for="password">Password</label>
          <input
            id="password"
            v-model="password"
            type="password"
            class="input"
            autocomplete="current-password"
            required
          />
        </div>

        <button class="btn" type="submit" :disabled="submitting">
          {{ submitting ? 'Submitting...' : 'Submit' }}
        </button>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();

const username = ref('');
const password = ref('');
const error = ref('');
const submitting = ref(false);

const withTimeout = (ms) => {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), ms);
  return { signal: controller.signal, clear: () => clearTimeout(timeoutId) };
};

const handleSubmit = async () => {
  error.value = '';
  submitting.value = true;
  try {
    const timeout = withTimeout(10000);
    const options = {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      signal: timeout.signal,
      body: JSON.stringify({
        username: username.value.trim(),
        password: password.value.trim()
      })
    };

    let res;
    try {
      res = await fetch('https://dummyjson.com/auth/login', options);
    } catch {
      res = await fetch('/api/auth/login', options);
    }
    timeout.clear();

    const data = await res.json();

    if (!res.ok) {
      error.value = data.message || 'Invalid credentials';
      return;
    }

    const token = data.token || data.accessToken;
    if (!token) {
      error.value = 'Auth succeeded, but token is missing in response';
      return;
    }
    localStorage.setItem('token', token);

    router.push('/profile');
  } catch (e) {
    if (e?.name === 'AbortError') {
      error.value = 'Timeout: cannot reach dummyjson.com (check internet / firewall)';
    } else {
      error.value = e?.message || 'Network error';
    }
  } finally {
    submitting.value = false;
  }
};
</script>

