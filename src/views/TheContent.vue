<script setup lang="ts">
import { ref } from 'vue';

// import the data from ts file
// import { animals, type Animal } from '@/data/animals';
import jsonData from '../assets/animals.json';
const animals = ref(jsonData);
</script>
<template>
  <div class="min-h-screen py-10 px-4 relative overflow-x-hidden">
    <!-- Background Decor -->
    <div class="float-shape s1"></div>
    <div class="float-shape s2"></div>
    <div class="float-shape s3"></div>

    <!-- Main Container -->
    <main class="max-w-7xl mx-auto">
      <h1
        class="text-4xl md:text-5xl font-extrabold text-center text-indigo-700 mb-10 drop-shadow-sm tracking-tight"
      >
        🐾 Zootopia 🌍
      </h1>

      <!-- Responsive Grid Layout -->
      <div
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6 md:gap-8"
      >
        <!-- CARD 1: Lion -->
        <article
          v-for="animal in animals"
          :key="animal.id"
          class="kid-card bg-white rounded-3xl shadow-xl border-4 border-dashed border-yellow-300 overflow-hidden flex flex-col h-full"
        >
          <!-- Image (Low Priority) -->
          <div
            class="h-20 bg-gradient-to-r from-sky-100 to-indigo-50 flex items-center justify-center relative"
          >
            <img
              :src="animal.img_dir"
              alt="Lion"
              class="h-16 w-16 object-contain rounded-full border-4 border-white shadow-sm"
            />
            <!-- <span
              id="location"
              class="absolute top-2 right-2 bg-white/90 px-2 py-0.5 rounded-full text-xs font-bold text-indigo-600 shadow-sm"
              >🌍 location</span
            > -->
          </div>

          <div class="p-5 flex-1 flex flex-col">
            <h2
              class="text-3xl font-extrabold text-center text-indigo-700 mb-4 tracking-tight"
            >
              {{ animal.name }}
            </h2>

            <!-- Audio 1: Pronunciation -->
            <div class="audio-pronounce rounded-2xl p-3 mb-3">
              <div class="flex items-center gap-2 mb-1.5">
                <span class="text-lg">🗣️</span>
                <span
                  class="text-xs font-extrabold uppercase tracking-wider text-pink-600"
                  >Say My Name</span
                >
              </div>
              <audio controls preload="metadata" class="kid-audio">
                <source :src="animal.prounciation" type="audio/mpeg" />
              </audio>
            </div>

            <!-- Audio 2: Animal Sound -->
            <div class="audio-sound rounded-2xl p-3 mb-4">
              <div class="flex items-center gap-2 mb-1.5">
                <span class="text-lg">🔊</span>
                <span
                  class="text-xs font-extrabold uppercase tracking-wider text-emerald-600"
                  >My Sound</span
                >
              </div>
              <audio controls preload="metadata" class="kid-audio">
                <source :src="animal.sound" type="audio/mpeg" />
              </audio>
            </div>

            <!-- Diet Info -->
            <div
              class="mt-auto bg-amber-50 rounded-2xl p-3 border-2 border-dashed border-amber-300 text-center"
            >
              <p class="text-sm font-bold text-amber-700 mb-0.5">
                🍖 What I Eat:
              </p>
              <p class="text-gray-600 font-semibold text-sm leading-snug">
                {{ animal.diets }}
              </p>
              <span
                id="location"
                class="bg-white/90 px-2 rounded-full text-xs font-bold text-indigo-600 shadow-sm"
                >🌍 {{ animal.location }}</span
              >
            </div>
          </div>
        </article>
      </div>
    </main>
  </div>
</template>

<style scoped>
/* Base Font & Background */
div {
  font-family: 'Nunito', sans-serif;
  background: radial-gradient(
    circle at 10% 20%,
    rgb(239, 246, 255) 0%,
    rgb(254, 243, 199) 90%
  );
}

/* Card Hover Animation */
.kid-card {
  transition:
    transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1),
    box-shadow 0.35s ease;
}

.kid-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow:
    0 25px 30px -5px rgba(0, 0, 0, 0.15),
    0 10px 12px -6px rgba(0, 0, 0, 0.1);
}

/* Audio Player Styling */
.kid-audio {
  width: 100%;
  height: 36px;
  border-radius: 9999px;
  background: transparent;
}

/* Webkit browsers (Chrome, Safari, Edge) */
.kid-audio::-webkit-media-controls-panel {
  background: rgba(255, 255, 255, 0.75);
  border-radius: 9999px;
}

.kid-audio::-webkit-media-controls-play-button {
  background-color: #f59e0b;
  border-radius: 50%;
  width: 26px !important;
  height: 26px !important;
  margin-left: 4px;
}

.kid-audio::-webkit-media-controls-current-time-display,
.kid-audio::-webkit-media-controls-time-remaining-display {
  display: none;
  /* Hide timer for cleaner kid UI */
}

/* Audio Box Backgrounds */
.audio-pronounce {
  background-color: #fce7f3;
  border: 2px solid #fbcfe8;
}

.audio-sound {
  background-color: #d1fae5;
  border: 2px solid #a7f3d0;
}

/* Decorative floating shapes (optional but adds playfulness) */
.float-shape {
  position: fixed;
  border-radius: 50%;
  opacity: 0.12;
  z-index: -1;
  animation: float 8s ease-in-out infinite;
}

.s1 {
  top: 5%;
  left: 5%;
  width: 180px;
  height: 180px;
  background: #8b5cf6;
  animation-delay: 0s;
}

.s2 {
  bottom: 10%;
  right: 8%;
  width: 140px;
  height: 140px;
  background: #ec4899;
  animation-delay: 2s;
}

.s3 {
  top: 30%;
  right: 12%;
  width: 90px;
  height: 90px;
  background: #10b981;
  animation-delay: 4s;
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0px) rotate(0deg);
  }

  50% {
    transform: translateY(-25px) rotate(5deg);
  }
}
</style>
