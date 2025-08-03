<template>
  <div 
    class="letter-card bg-white rounded-2xl shadow-lg p-4 transition-all duration-300 transform hover:scale-105 hover:shadow-xl"
    :class="{ 'animate-fade-in': animate }"
  >
    <div class="flex flex-col items-center">
      <div class="relative mb-3">
        <img 
          :src="image" 
          :alt="title" 
          class="w-32 h-32 object-contain rounded-xl"
          @error="onImageError"
        />
      </div>
      
      <h3 class="text-2xl font-bold text-purple-700 mb-2">{{ title }}</h3>
      
      <div class="letter-display bg-purple-100 rounded-full w-20 h-20 flex items-center justify-center mb-3">
        <span class="text-4xl font-bold text-purple-800">{{ letter }}</span>
      </div>
      
      <p v-if="example" class="text-gray-600 text-center mb-3">{{ example }}</p>
      
      <SoundButton 
        v-if="sound" 
        :sound-url="sound" 
        :label="'ฟังเสียง ' + letter"
      />
      
      <NuxtLink 
        v-if="detailLink" 
        :to="detailLink" 
        class="mt-3 inline-flex items-center px-4 py-2 bg-purple-500 text-white rounded-lg hover:bg-purple-600 transition-colors duration-300"
      >
        <span>เรียนรู้เพิ่มเติม</span>
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
        </svg>
      </NuxtLink>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const props = defineProps({
  title: {
    type: String,
    required: true
  },
  letter: {
    type: String,
    required: true
  },
  image: {
    type: String,
    default: ''
  },
  sound: {
    type: String,
    default: ''
  },
  example: {
    type: String,
    default: ''
  },
  detailLink: {
    type: String,
    default: ''
  }
});

const animate = ref(false);
const fallbackImage = 'https://cdn-icons-png.flaticon.com/512/3227/3227053.png';

onMounted(() => {
  // Trigger animation after component is mounted
  setTimeout(() => {
    animate.value = true;
  }, 100);
});

const onImageError = (e) => {
  e.target.src = fallbackImage;
};
</script>

<style scoped>
.letter-card {
  width: 100%;
  max-width: 280px;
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

.letter-display {
  transition: all 0.3s ease;
}

.letter-card:hover .letter-display {
  transform: scale(1.1);
  background-color: #e9d5ff;
}
</style>
