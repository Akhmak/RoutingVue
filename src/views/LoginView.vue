<template>
  <section>
    <div class="card card--auth">
      <div class="card__title">
        <span>Authorization</span>
        <span v-if="error" class="card__error">{{ error }}</span>
      </div>

      <form @submit.prevent="handleSubmit">
        <div class="form-field">
          <label for="login">Login</label>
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

const handleSubmit = async () => {
  error.value = '';
  submitting.value = true;
  try {
    const res = await fetch('https://dummyjson.com/auth/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        username: username.value,
        password: password.value
      })
    });

    const data = await res.json();

    if (!res.ok) {
      error.value = data.message || 'Invalid credentials';
      return;
    }

    if (data.token) {
      localStorage.setItem('token', data.token);
    }

    router.push('/profile');
  } catch (e) {
    error.value = e.message || 'Network error';
  } finally {
    submitting.value = false;
  }
};
</script>

