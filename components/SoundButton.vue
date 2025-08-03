<template>
  <button 
    @click="playSound" 
    class="sound-button flex items-center justify-center px-4 py-2 bg-yellow-400 text-purple-900 rounded-full hover:bg-yellow-500 transition-colors duration-300 focus:outline-none focus:ring-2 focus:ring-yellow-500 focus:ring-opacity-50"
    :class="{ 'playing': isPlaying }"
  >
    <span class="mr-2">{{ label }}</span>
    <svg v-if="!isPlaying" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
      <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
    </svg>
    <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 animate-pulse" viewBox="0 0 20 20" fill="currentColor">
      <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v4a1 1 0 102 0V8a1 1 0 00-1-1z" clip-rule="evenodd" />
    </svg>
  </button>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  soundUrl: {
    type: String,
    required: true
  },
  label: {
    type: String,
    default: 'ฟังเสียง'
  },
  autoPlay: {
    type: Boolean,
    default: false
  }
});

const isPlaying = ref(false);
const audio = ref(null);

// Create audio element when component is mounted
onMounted(() => {
  audio.value = new Audio(props.soundUrl);
  
  audio.value.addEventListener('ended', () => {
    isPlaying.value = false;
  });
  
  audio.value.addEventListener('error', (e) => {
    console.error('Audio error:', e);
    isPlaying.value = false;
  });
  
  if (props.autoPlay) {
    playSound();
  }
});

// Clean up when component is unmounted
onUnmounted(() => {
  if (audio.value) {
    audio.value.pause();
    audio.value.removeEventListener('ended', () => {});
    audio.value.removeEventListener('error', () => {});
    audio.value = null;
  }
});

const playSound = () => {
  if (!audio.value) return;
  
  if (isPlaying.value) {
    audio.value.pause();
    audio.value.currentTime = 0;
    isPlaying.value = false;
  } else {
    audio.value.play()
      .then(() => {
        isPlaying.value = true;
      })
      .catch(error => {
        console.error('Failed to play audio:', error);
        isPlaying.value = false;
      });
  }
};
</script>

<style scoped>
.sound-button {
  min-width: 120px;
  font-weight: 600;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.sound-button.playing {
  background-color: #fcd34d;
  box-shadow: 0 0 0 2px #fcd34d;
}

.sound-button:active {
  transform: scale(0.98);
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.6;
  }
}

.animate-pulse {
  animation: pulse 1.5s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
</style>
