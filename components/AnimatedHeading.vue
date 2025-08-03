<template>
  <div class="animated-heading-container" :class="{ 'has-loaded': hasLoaded }">
    <h2 
      class="animated-heading text-3xl md:text-4xl font-bold text-purple-800"
      :class="[textClass, animationClass]"
    >
      <span v-if="icon" class="inline-block mr-2">{{ icon }}</span>
      {{ text }}
    </h2>
    <div v-if="showUnderline" class="heading-underline" :class="underlineClass"></div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const props = defineProps({
  text: {
    type: String,
    required: true
  },
  icon: {
    type: String,
    default: ''
  },
  textClass: {
    type: String,
    default: ''
  },
  animation: {
    type: String,
    default: 'fade-in' // Options: fade-in, slide-in, bounce, wave
  },
  showUnderline: {
    type: Boolean,
    default: true
  },
  underlineColor: {
    type: String,
    default: 'purple' // Options: purple, yellow, pink, blue
  }
});

const hasLoaded = ref(false);
const animationClass = ref('');
const underlineClass = ref('');

onMounted(() => {
  // Set animation class based on prop
  switch (props.animation) {
    case 'slide-in':
      animationClass.value = 'animate-slide-in';
      break;
    case 'bounce':
      animationClass.value = 'animate-bounce-in';
      break;
    case 'wave':
      animationClass.value = 'animate-wave';
      break;
    case 'fade-in':
    default:
      animationClass.value = 'animate-fade-in';
  }
  
  // Set underline color class
  switch (props.underlineColor) {
    case 'yellow':
      underlineClass.value = 'bg-yellow-400';
      break;
    case 'pink':
      underlineClass.value = 'bg-pink-400';
      break;
    case 'blue':
      underlineClass.value = 'bg-blue-400';
      break;
    case 'purple':
    default:
      underlineClass.value = 'bg-purple-400';
  }
  
  // Trigger animation after a short delay
  setTimeout(() => {
    hasLoaded.value = true;
  }, 100);
});
</script>

<style scoped>
.animated-heading-container {
  margin-bottom: 1.5rem;
}

.heading-underline {
  height: 6px;
  width: 0;
  border-radius: 3px;
  margin-top: 0.5rem;
  transition: width 0.8s ease-out;
}

.has-loaded .heading-underline {
  width: 100px;
}

/* Animation classes */
.animate-fade-in {
  opacity: 0;
  transform: translateY(10px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.animate-slide-in {
  opacity: 0;
  transform: translateX(-20px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.animate-bounce-in {
  opacity: 0;
  transform: scale(0.8);
  transition: opacity 0.6s ease-out, transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.animate-wave {
  animation: wave 2s infinite;
}

.has-loaded .animate-fade-in,
.has-loaded .animate-slide-in,
.has-loaded .animate-bounce-in {
  opacity: 1;
  transform: translate(0) scale(1);
}

@keyframes wave {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-5px);
  }
}
</style>
