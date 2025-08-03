<template>
  <div class="audio-player bg-white rounded-xl shadow-md p-4 border-2 border-purple-100">
    <div class="flex items-center">
      <button 
        @click="togglePlay" 
        class="play-button flex items-center justify-center w-12 h-12 rounded-full bg-purple-600 text-white hover:bg-purple-700 transition-colors duration-300 focus:outline-none"
        :class="{ 'playing': isPlaying }"
      >
        <svg v-if="!isPlaying" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
        </svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v4a1 1 0 102 0V8a1 1 0 00-1-1z" clip-rule="evenodd" />
        </svg>
      </button>
      
      <div class="ml-4 flex-grow">
        <div class="flex items-center justify-between mb-1">
          <div class="text-sm font-medium text-purple-800">{{ title }}</div>
          <div class="text-xs text-gray-500">{{ formattedCurrentTime }} / {{ formattedDuration }}</div>
        </div>
        
        <div class="progress-container h-2 bg-gray-200 rounded-full overflow-hidden cursor-pointer" @click="seek">
          <div class="progress-bar h-full bg-purple-500 rounded-full" :style="{ width: `${progress}%` }"></div>
        </div>
      </div>
      
      <div class="ml-4 flex items-center">
        <button 
          @click="adjustVolume(-0.1)" 
          class="volume-button p-1 text-gray-600 hover:text-purple-700 focus:outline-none"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM12.293 7.293a1 1 0 011.414 0L15 8.586l1.293-1.293a1 1 0 111.414 1.414L16.414 10l1.293 1.293a1 1 0 01-1.414 1.414L15 11.414l-1.293 1.293a1 1 0 01-1.414-1.414L13.586 10l-1.293-1.293a1 1 0 010-1.414z" clip-rule="evenodd" />
          </svg>
        </button>
        
        <div class="volume-slider w-16 mx-2">
          <input 
            type="range" 
            min="0" 
            max="1" 
            step="0.01" 
            v-model="volume" 
            class="w-full"
          />
        </div>
        
        <button 
          @click="adjustVolume(0.1)" 
          class="volume-button p-1 text-gray-600 hover:text-purple-700 focus:outline-none"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM14.657 2.929a1 1 0 011.414 0A9.972 9.972 0 0119 10a9.972 9.972 0 01-2.929 7.071 1 1 0 01-1.414-1.414A7.971 7.971 0 0017 10c0-2.21-.894-4.208-2.343-5.657a1 1 0 010-1.414zm-2.829 2.828a1 1 0 011.415 0A5.983 5.983 0 0115 10a5.984 5.984 0 01-1.757 4.243 1 1 0 01-1.415-1.415A3.984 3.984 0 0013 10a3.983 3.983 0 00-1.172-2.828 1 1 0 010-1.415z" clip-rule="evenodd" />
          </svg>
        </button>
      </div>
    </div>
    
    <div v-if="showDescription && description" class="mt-3 text-sm text-gray-600">
      {{ description }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';

const props = defineProps({
  audioUrl: {
    type: String,
    required: true
  },
  title: {
    type: String,
    default: 'เสียงตัวอย่าง'
  },
  description: {
    type: String,
    default: ''
  },
  showDescription: {
    type: Boolean,
    default: false
  },
  autoPlay: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['play', 'pause', 'ended']);

const audio = ref(null);
const isPlaying = ref(false);
const duration = ref(0);
const currentTime = ref(0);
const volume = ref(0.7);
const progress = computed(() => {
  return duration.value > 0 ? (currentTime.value / duration.value) * 100 : 0;
});

const formattedCurrentTime = computed(() => formatTime(currentTime.value));
const formattedDuration = computed(() => formatTime(duration.value));

// Format time in MM:SS format
const formatTime = (timeInSeconds) => {
  if (isNaN(timeInSeconds) || timeInSeconds === Infinity) return '00:00';
  
  const minutes = Math.floor(timeInSeconds / 60);
  const seconds = Math.floor(timeInSeconds % 60);
  
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
};

// Initialize audio element
onMounted(() => {
  audio.value = new Audio(props.audioUrl);
  audio.value.volume = volume.value;
  
  // Set up event listeners
  audio.value.addEventListener('loadedmetadata', () => {
    duration.value = audio.value.duration;
  });
  
  audio.value.addEventListener('timeupdate', () => {
    currentTime.value = audio.value.currentTime;
  });
  
  audio.value.addEventListener('ended', () => {
    isPlaying.value = false;
    emit('ended');
  });
  
  audio.value.addEventListener('error', (e) => {
    console.error('Audio error:', e);
    isPlaying.value = false;
  });
  
  // Auto play if enabled
  if (props.autoPlay) {
    togglePlay();
  }
});

// Clean up when component is unmounted
onUnmounted(() => {
  if (audio.value) {
    audio.value.pause();
    audio.value.removeEventListener('loadedmetadata', () => {});
    audio.value.removeEventListener('timeupdate', () => {});
    audio.value.removeEventListener('ended', () => {});
    audio.value.removeEventListener('error', () => {});
    audio.value = null;
  }
});

// Watch for volume changes
watch(volume, (newVolume) => {
  if (audio.value) {
    audio.value.volume = newVolume;
  }
});

// Toggle play/pause
const togglePlay = () => {
  if (!audio.value) return;
  
  if (isPlaying.value) {
    audio.value.pause();
    isPlaying.value = false;
    emit('pause');
  } else {
    audio.value.play()
      .then(() => {
        isPlaying.value = true;
        emit('play');
      })
      .catch(error => {
        console.error('Failed to play audio:', error);
      });
  }
};

// Seek to position in audio
const seek = (event) => {
  if (!audio.value || !duration.value) return;
  
  const container = event.currentTarget;
  const rect = container.getBoundingClientRect();
  const offsetX = event.clientX - rect.left;
  const clickPositionRatio = offsetX / rect.width;
  
  audio.value.currentTime = clickPositionRatio * duration.value;
};

// Adjust volume
const adjustVolume = (delta) => {
  const newVolume = Math.max(0, Math.min(1, volume.value + delta));
  volume.value = newVolume;
};
</script>

<style scoped>
.audio-player {
  max-width: 100%;
}

.play-button {
  min-width: 48px;
  transition: all 0.2s ease;
}

.play-button:active {
  transform: scale(0.95);
}

.play-button.playing {
  background-color: #7e22ce;
}

.progress-container {
  position: relative;
  transition: height 0.2s ease;
}

.progress-container:hover {
  height: 4px;
}

.volume-slider input[type="range"] {
  -webkit-appearance: none;
  height: 4px;
  border-radius: 2px;
  background: #e5e7eb;
  outline: none;
}

.volume-slider input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #7e22ce;
  cursor: pointer;
}

.volume-slider input[type="range"]::-moz-range-thumb {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #7e22ce;
  cursor: pointer;
  border: none;
}
</style>
