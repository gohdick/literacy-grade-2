<template>
  <div class="vowel-practice bg-white rounded-xl shadow-md overflow-hidden border-2 border-purple-100">
    <div class="p-4">
      <h3 class="text-xl font-bold text-purple-700 mb-3">{{ title }}</h3>
      
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div class="flex flex-col items-center">
          <div class="vowel-display bg-purple-100 rounded-xl w-full h-32 flex items-center justify-center mb-3">
            <span class="text-6xl font-bold text-purple-800">{{ symbol }}</span>
          </div>
          
          <button 
            v-if="sound" 
            @click="playSound" 
            class="flex items-center px-4 py-2 bg-yellow-400 text-purple-900 rounded-full hover:bg-yellow-500 transition-colors duration-300"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
            </svg>
            ฟังเสียง {{ symbol }}
          </button>
        </div>
        
        <div class="flex flex-col">
          <p class="text-gray-700 mb-3">{{ description }}</p>
          
          <div class="bg-yellow-50 p-3 rounded-lg border-l-4 border-yellow-400">
            <h4 class="font-semibold text-yellow-800 mb-1">วิธีการออกเสียง</h4>
            <p class="text-sm text-gray-700">{{ pronunciationTip || 'ลองฝึกออกเสียงตามตัวอย่าง' }}</p>
          </div>
        </div>
      </div>
      
      <div v-if="practiceWords && practiceWords.length > 0" class="mt-6">
        <h4 class="text-lg font-semibold text-purple-700 mb-3">ฝึกอ่าน</h4>
        
        <div class="practice-container">
          <div 
            v-for="(word, index) in practiceWords" 
            :key="index" 
            class="practice-word bg-purple-50 rounded-lg p-3 mb-2 hover:bg-purple-100 transition-colors duration-300"
            :class="{ 'active': activeWordIndex === index }"
            @click="selectWord(index)"
          >
            <div class="flex items-center justify-between">
              <div class="flex items-center">
                <span class="text-xl font-bold text-purple-800 mr-3">{{ word.text }}</span>
                <span class="text-sm text-gray-600">{{ word.meaning || '' }}</span>
              </div>
              
              <button 
                v-if="word.sound" 
                @click.stop="playWordSound(word.sound)" 
                class="text-purple-600 hover:text-purple-800 focus:outline-none"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
                </svg>
              </button>
            </div>
            
            <div v-if="activeWordIndex === index" class="mt-3 flex items-center">
              <img 
                v-if="word.image" 
                :src="word.image" 
                :alt="word.text" 
                class="w-16 h-16 object-contain rounded-md mr-3"
                @error="onImageError"
              />
              <p class="text-sm text-gray-700">{{ word.example || '' }}</p>
            </div>
          </div>
        </div>
      </div>
      
      <div v-if="showProgressBar" class="mt-6">
        <div class="flex items-center justify-between mb-1">
          <span class="text-sm font-medium text-purple-700">ความคืบหน้า</span>
          <span class="text-sm font-medium text-purple-700">{{ progressPercentage }}%</span>
        </div>
        <div class="h-2 bg-gray-200 rounded-full overflow-hidden">
          <div class="h-full bg-purple-500 rounded-full" :style="{ width: `${progressPercentage}%` }"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
  title: {
    type: String,
    default: 'ฝึกอ่าน'
  },
  symbol: {
    type: String,
    required: true
  },
  description: {
    type: String,
    default: ''
  },
  pronunciationTip: {
    type: String,
    default: ''
  },
  sound: {
    type: String,
    default: ''
  },
  practiceWords: {
    type: Array,
    default: () => []
  },
  showProgressBar: {
    type: Boolean,
    default: true
  },
  initialProgress: {
    type: Number,
    default: 0
  }
});

const emit = defineEmits(['progress-update']);

const audio = ref(null);
const wordAudio = ref(null);
const activeWordIndex = ref(-1);
const progress = ref(props.initialProgress);
const fallbackImage = 'https://cdn-icons-png.flaticon.com/512/3227/3227053.png';

const progressPercentage = computed(() => {
  return Math.min(100, Math.max(0, progress.value));
});

// Play main vowel sound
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

// Play practice word sound
const playWordSound = (soundUrl) => {
  if (!soundUrl) return;
  
  if (wordAudio.value) {
    wordAudio.value.pause();
  }
  
  wordAudio.value = new Audio(soundUrl);
  wordAudio.value.play()
    .catch(error => {
      console.error('Failed to play word audio:', error);
    });
  
  // Update progress when a word is played
  updateProgress(5);
};

// Select a practice word
const selectWord = (index) => {
  if (activeWordIndex.value === index) {
    activeWordIndex.value = -1;
  } else {
    activeWordIndex.value = index;
    
    // Update progress when a word is selected
    updateProgress(2);
    
    // Play the word sound if available
    if (props.practiceWords[index].sound) {
      playWordSound(props.practiceWords[index].sound);
    }
  }
};

// Update progress
const updateProgress = (amount) => {
  progress.value = Math.min(100, progress.value + amount);
  emit('progress-update', progress.value);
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
  
  if (wordAudio.value) {
    wordAudio.value.pause();
    wordAudio.value = null;
  }
});
</script>

<style scoped>
.vowel-practice {
  transition: all 0.3s ease;
}

.vowel-display {
  transition: all 0.3s ease;
}

.vowel-practice:hover .vowel-display {
  background-color: #e9d5ff;
}

.practice-word {
  cursor: pointer;
  border-left: 3px solid transparent;
  transition: all 0.3s ease;
}

.practice-word.active {
  border-left: 3px solid #a855f7;
  background-color: #f3e8ff;
}

.practice-word:hover {
  transform: translateX(5px);
}
</style>
