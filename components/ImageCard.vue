<template>
  <div 
    class="image-card bg-white rounded-xl shadow-md overflow-hidden transition-all duration-300 hover:shadow-lg"
    :class="{ 'animate-fade-in': animate }"
  >
    <div class="relative">
      <img 
        :src="imageUrl" 
        :alt="title" 
        class="w-full h-48 object-cover"
        @error="onImageError"
      />
      <div v-if="badge" class="absolute top-2 right-2 bg-yellow-400 text-purple-900 px-3 py-1 rounded-full text-sm font-bold">
        {{ badge }}
      </div>
    </div>
    
    <div class="p-4">
      <h3 class="text-xl font-bold text-purple-700 mb-2">{{ title }}</h3>
      <p v-if="description" class="text-gray-600 text-sm mb-3">{{ description }}</p>
      
      <div class="flex justify-between items-center">
        <slot name="actions">
          <button 
            v-if="soundUrl" 
            @click="playSound" 
            class="flex items-center text-sm font-medium text-purple-600 hover:text-purple-800"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
            </svg>
            ฟังเสียง
          </button>
        </slot>
        
        <NuxtLink 
          v-if="linkTo" 
          :to="linkTo" 
          class="text-sm font-medium text-purple-600 hover:text-purple-800 flex items-center"
        >
          {{ linkText }}
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
          </svg>
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const props = defineProps({
  imageUrl: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    default: ''
  },
  badge: {
    type: String,
    default: ''
  },
  soundUrl: {
    type: String,
    default: ''
  },
  linkTo: {
    type: String,
    default: ''
  },
  linkText: {
    type: String,
    default: 'ดูเพิ่มเติม'
  }
});

const animate = ref(false);
const audio = ref(null);
const fallbackImage = 'https://cdn-icons-png.flaticon.com/512/3227/3227053.png';

onMounted(() => {
  // Trigger animation after component is mounted
  setTimeout(() => {
    animate.value = true;
  }, 100);
  
  // Initialize audio if soundUrl is provided
  if (props.soundUrl) {
    audio.value = new Audio(props.soundUrl);
  }
});

// Clean up when component is unmounted
onUnmounted(() => {
  if (audio.value) {
    audio.value.pause();
    audio.value = null;
  }
});

const playSound = () => {
  if (!audio.value) return;
  
  audio.value.currentTime = 0;
  audio.value.play()
    .catch(error => {
      console.error('Failed to play audio:', error);
    });
};

const onImageError = (e) => {
  e.target.src = fallbackImage;
};
</script>

<style scoped>
.image-card {
  width: 100%;
  border: 2px solid #f3e8ff;
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-in-out;
}

@keyframes fadeIn {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

.image-card:hover img {
  transform: scale(1.05);
  transition: transform 0.5s ease;
}
</style>
