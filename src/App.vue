<template>
  <main class="app-shell">
    <article class="advice-card" aria-live="polite">
      <p class="advice-id">ADVICE #{{ adviceId }}</p>

      <h1 class="advice-text">
        <template v-if="isLoading">Loading advice...</template>
        <template v-else-if="errorMessage">{{ errorMessage }}</template>
        <template v-else>"{{ adviceText }}"</template>
      </h1>

      <picture>
        <source media="(min-width: 768px)" :srcset="dividerDesktop">
        <img class="divider" :src="dividerMobile" alt="" aria-hidden="true">
      </picture>

      <button
        class="dice-button"
        type="button"
        :disabled="isLoading"
        @click="loadAdvice"
        aria-label="Get new advice"
      >
        <img :src="diceIcon" alt="" aria-hidden="true">
      </button>
    </article>
  </main>
</template>

<script>
const API_URL = 'https://api.adviceslip.com/advice'
import diceIcon from '../images/icon-dice.svg';
import dividerDesktop from '../images/pattern-divider-desktop.svg';
import dividerMobile from '../images/pattern-divider-mobile.svg';

export default {
  name: 'App',
  data () {
    return {
      adviceId: 117,
      adviceText: 'It is easy to sit up and take notice, what is difficult is getting up and taking action.',
      isLoading: false,
      errorMessage: '',
      dividerDesktop,
      dividerMobile,
      diceIcon
    }
  },
  mounted () {
    this.loadAdvice()
  },
  methods: {
    async loadAdvice () {
      this.isLoading = true
      this.errorMessage = ''

      try {
        const response = await fetch(`${API_URL}?t=${Date.now()}`)

        if (!response.ok) {
          throw new Error('Failed to fetch advice.')
        }

        const payload = await response.json()
        this.adviceId = payload.slip.id
        this.adviceText = payload.slip.advice
      } catch (error) {
        this.errorMessage = 'Unable to fetch new advice right now. Try again.'
      } finally {
        this.isLoading = false
      }
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Manrope:wght@800&display=swap');

:root {
  --blue-200: hsl(193, 38%, 86%);
  --green-300: hsl(150, 100%, 66%);
  --blue-600: hsl(217, 19%, 38%);
  --blue-900: hsl(217, 19%, 24%);
  --blue-950: hsl(218, 23%, 16%);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Manrope', sans-serif;
  background: var(--blue-950);
}

#app {
  min-height: 100vh;
}

.app-shell {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 1rem;
}

.advice-card {
  width: min(100%, 33.75rem);
  background-color: var(--blue-900);
  border-radius: 0.95rem;
  padding: 2.5rem 1.5rem 4rem;
  text-align: center;
  position: relative;
  box-shadow: 0 1.875rem 2.25rem rgba(0, 0, 0, 0.25);
}

.advice-id {
  margin: 0;
  color: var(--green-300);
  letter-spacing: 0.22rem;
  font-size: 0.72rem;
}

.advice-text {
  margin: 1.55rem 0 1.6rem;
  color: var(--blue-200);
  font-size: 1.75rem;
  line-height: 1.35;
}

.divider {
  width: 100%;
  display: block;
  margin-bottom: 0.15rem;
}

.dice-button {
  width: 4rem;
  height: 4rem;
  border: 0;
  border-radius: 50%;
  background: var(--green-300);
  display: grid;
  place-items: center;
  position: absolute;
  bottom: -2rem;
  left: 50%;
  transform: translateX(-50%);
  cursor: pointer;
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.dice-button:hover:not(:disabled),
.dice-button:focus-visible {
  box-shadow: 0 0 2.1rem rgba(82, 255, 168, 0.7);
}

.dice-button:disabled {
  cursor: progress;
  opacity: 0.85;
}

@media (min-width: 768px) {
  .advice-card {
    padding: 2.9rem 3rem 4.5rem;
    border-radius: 1rem;
  }

  .advice-id {
    font-size: 0.8rem;
  }

  .advice-text {
    margin-top: 1.72rem;
  }
}

@media (max-width: 767px) {
  .advice-text {
    font-size: 1.55rem;
    line-height: 1.38;
  }
}
</style>
