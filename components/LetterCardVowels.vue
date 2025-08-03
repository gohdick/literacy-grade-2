<template>
  <div 
    :class="[
      'vowel-card',
      `bg-${bgColor}`,
      { 'animate-bounce-in': animate, 'list-mode': isList, 'detail-mode': !isList }
    ]"
    @click="$emit('cardClick')"
  >
    <div class="vowel-content">
      <!-- Vowel Symbol with line marker if applicable -->
      <div class="vowel-symbol-container">
        <span class="vowel-symbol">{{ letter }}</span>
        <span v-if="toneMark" class="tone-mark">{{ toneMark }}</span>
      </div>
      
      <!-- Vowel Name (Title) -->
      <div class="vowel-name">
        {{ title }}
      </div>
    </div>
    
    <!-- Detail Link (only in list mode) -->
    <NuxtLink 
      v-if="detailLink && isList" 
      :to="detailLink" 
      class="detail-link"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';

const props = defineProps({
  title: {
    type: String,
    required: true
  },
  letter: {
    type: String,
    required: true
  },
  toneMark: {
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
  },
  bgColor: {
    type: String,
    default: 'blue-100'
  },
  textColor: {
    type: String,
    default: 'gray-800'
  },
  isList: {
    type: Boolean,
    default: true
  }
});

const animate = ref(false);

onMounted(() => {
  // Trigger animation after component is mounted
  setTimeout(() => {
    animate.value = true;
  }, 100);
});
</script>

<style scoped>
.vowel-card {
  position: relative;
  border-radius: 1.25rem;
  box-shadow: 0 6px 12px rgba(0,0,0,0.15);
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s ease;
}

.list-mode {
  width: 110px;
  height: 110px;
  border: 3px solid rgba(255,255,255,0.6);
}

.detail-mode {
  width: 180px;
  height: 180px;
  border: 4px solid rgba(255,255,255,0.7);
}

.vowel-content {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.vowel-symbol-container {
  position: relative;
  margin-bottom: 2px;
}

.vowel-symbol {
  font-size: 2.5rem;
  font-weight: 700;
  color: #000;
  line-height: 1;
}

.detail-mode .vowel-symbol {
  font-size: 3.5rem;
}

.tone-mark {
  position: absolute;
  top: -8px;
  font-size: 1.25rem;
  color: #FF5252;
  font-weight: bold;
}

.vowel-name {
  font-size: 0.85rem;
  font-weight: 600;
  color: #333;
}

.detail-mode .vowel-name {
  font-size: 1.25rem;
  margin-top: 8px;
}

.detail-link {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.animate-bounce-in {
  animation: bounceIn 0.5s ease-in-out;
}

@keyframes bounceIn {
  0% {
    opacity: 0;
    transform: scale(0.8);
  }
  50% {
    opacity: 1;
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}

/* Background colors - brighter for better visibility */
.bg-blue-100 { background-color: #90CAF9; }
.bg-pink-100 { background-color: #F48FB1; }
.bg-green-100 { background-color: #A5D6A7; }
.bg-purple-100 { background-color: #CE93D8; }
.bg-orange-100 { background-color: #FFCC80; }
.bg-teal-100 { background-color: #80CBC4; }
.bg-yellow-100 { background-color: #FFF176; }
.bg-red-100 { background-color: #EF9A9A; }
</style>
