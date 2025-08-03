<template>
  <div class="vowel-example bg-white rounded-xl shadow-md overflow-hidden border-2 border-purple-100">
    <div class="p-4">
      <h3 class="text-xl font-bold text-purple-700 mb-3">{{ title }}</h3>
      
      <div class="flex flex-col sm:flex-row items-center mb-4">
        <div class="w-full sm:w-1/3 mb-4 sm:mb-0 flex justify-center">
          <div class="relative">
            <img 
              :src="image" 
              :alt="example" 
              class="w-32 h-32 object-contain rounded-lg border-2 border-purple-200"
              @error="onImageError"
            />
          </div>
        </div>
        
        <div class="w-full sm:w-2/3 flex flex-col items-center sm:items-start sm:pl-4">
          <p class="text-lg font-medium text-gray-700 mb-2">{{ example }}</p>
          <p v-if="description" class="text-sm text-gray-600 mb-3">{{ description }}</p>
          
          <button 
            v-if="sound" 
            @click="playSound" 
            class="flex items-center px-4 py-2 bg-yellow-400 text-purple-900 rounded-full hover:bg-yellow-500 transition-colors duration-300"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
            </svg>
            ฟังตัวอย่าง
          </button>
        </div>
      </div>
      
      <div v-if="consonantMix && consonantMix.length > 0">
        <h4 class="text-lg font-semibold text-purple-700 mb-3">ตัวอย่างคำผสม</h4>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-3">
          <div 
            v-for="(item, index) in consonantMix" 
            :key="index" 
            class="flex items-center p-3 bg-purple-50 rounded-lg hover:bg-purple-100 transition-colors duration-300"
          >
            <img 
              :src="item.image" 
              :alt="item.word" 
              class="w-12 h-12 object-contain rounded-md mr-3"
              @error="onImageError"
            />
            
            <div class="flex-grow">
              <p class="font-bold text-purple-800">{{ item.word }}</p>
            </div>
            
            <button 
              v-if="item.sound" 
              @click="playMixSound(item.sound)" 
              class="text-purple-600 hover:text-purple-800 focus:outline-none"
            >
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  title: {
    type: String,
    default: 'ตัวอย่าง'
  },
  example: {
    type: String,
    required: true
  },
  description: {
    type: String,
    default: ''
  },
  image: {
    type: String,
    default: ''
  },
  sound: {
    type: String,
    default: ''
  },
  consonantMix: {
    type: Array,
    default: () => []
  }
});

const audio = ref(null);
const mixAudio = ref(null);
const fallbackImage = 'https://cdn-icons-png.flaticon.com/512/3227/3227053.png';

// Play main example sound
const playSound = () => {
  if (!props.sound) return;
  
  if (!audio.value) {
    audio.value = new Audio(props.sound);
  }
  
  audio.value.currentTime = 0;
  audio.value.play()
    .catch(error => {
      console.error('Failed to play audio:', error);
    });
};

// Play consonant mix sound
const playMixSound = (soundUrl) => {
  if (!soundUrl) return;
  
  if (mixAudio.value) {
    mixAudio.value.pause();
  }
  
  mixAudio.value = new Audio(soundUrl);
  mixAudio.value.play()
    .catch(error => {
      console.error('Failed to play mix audio:', error);
    });
};

// Handle image loading errors
const onImageError = (e) => {
  e.target.src = fallbackImage;
};

// Clean up when component is unmounted
onUnmounted(() => {
  if (audio.value) {
    audio.value.pause();
    audio.value = null;
  }
  
  if (mixAudio.value) {
    mixAudio.value.pause();
    mixAudio.value = null;
  }
});
</script>

<style scoped>
.vowel-example {
  transition: all 0.3s ease;
}

.vowel-example:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}
</style>
