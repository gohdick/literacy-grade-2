<template>
  <nav class="sticky top-0 z-50 bg-gradient-to-r from-pink-200 via-purple-200 to-blue-200 shadow-lg border-b-4 border-yellow-300">
    <div class="container mx-auto px-4 py-3">
      <div class="flex items-center justify-between">
        <!-- Logo -->
        <NuxtLink to="/" class="flex items-center">
          <div class="flex items-center bg-white rounded-full p-2 shadow-md transform hover:scale-105 transition-transform duration-300">
            <div class="text-3xl mr-2 logo-emoji">✏️</div>
            <span class="text-2xl md:text-3xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-pink-500 via-purple-500 to-blue-500 font-display">สื่อการเรียนรู้ อ่านออกเขียนได้</span>
          </div>
        </NuxtLink>

        <!-- Mobile menu button -->
        <div class="md:hidden">
          <button @click="isOpen = !isOpen" class="bg-white p-2 rounded-full shadow-md text-purple-500 hover:text-pink-500 focus:outline-none transform hover:scale-110 transition-transform duration-300">
            <svg v-if="!isOpen" xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex md:items-center">
          <ul class="flex space-x-4 lg:space-x-6">
            <li v-for="(item, index) in navItems" :key="index" class="transform hover:scale-110 transition-transform duration-300">
              <NuxtLink :to="item.path" class="nav-link text-xl font-medium flex items-center gap-2 py-2 px-4 rounded-full" active-class="active-nav-link">
                <span v-html="item.icon" class="nav-icon"></span>
                <span>{{ item.name }}</span>
              </NuxtLink>
            </li>
          </ul>
        </div>
      </div>

      <!-- Mobile Navigation -->
      <div v-show="isOpen" class="md:hidden mt-3 rounded-2xl bg-white bg-opacity-90 shadow-lg overflow-hidden animate-fadeIn">
        <ul class="pt-2 pb-3 space-y-1">
          <li v-for="(item, index) in navItems" :key="index" class="block px-2">
            <NuxtLink :to="item.path" class="block py-3 px-4 text-xl font-medium rounded-xl hover:bg-gradient-to-r hover:from-pink-100 hover:to-purple-100 flex items-center gap-3 transition-colors duration-300" active-class="mobile-active-nav-link">
              <span v-html="item.icon" class="nav-icon"></span>
              <span>{{ item.name }}</span>
            </NuxtLink>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref, watch } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const isOpen = ref(false);

const navItems = [
  { 
    name: 'หน้าแรก', 
    path: '/',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" class="nav-svg" viewBox="0 0 24 24" fill="currentColor" stroke="currentColor">
            <path d="M12 3L4 9v12h16V9l-8-6z" />
            <path d="M9 22v-8h6v8" stroke-width="2" fill="none" />
            <path d="M12 7a1 1 0 100-2 1 1 0 000 2z" />
          </svg>`
  },
  { 
    name: 'เรียนรู้', 
    path: '/learn',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" class="nav-svg" viewBox="0 0 24 24" fill="currentColor">
            <path d="M6 2h12a2 2 0 012 2v16a2 2 0 01-2 2H6a2 2 0 01-2-2V4a2 2 0 012-2z" />
            <path d="M12 11a2 2 0 100-4 2 2 0 000 4z" fill="white" />
            <path d="M8 17h8M8 13h8" stroke="white" stroke-width="2" stroke-linecap="round" />
          </svg>`
  },
  { 
    name: 'เกม', 
    path: '/games',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" class="nav-svg" viewBox="0 0 24 24" fill="currentColor">
            <path d="M17 4c-3.2 0-6 2-7 5-1-3-3.8-5-7-5C1.5 4 0 5.5 0 7c0 2 1 3.5 2.5 5.5C4 14.5 7 16.5 10 18c3-1.5 6-3.5 7.5-5.5C19 10.5 20 9 20 7c0-1.5-1.5-3-3-3z" />
          </svg>`
  },
  { 
    name: 'เกี่ยวกับเรา', 
    path: '/about',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" class="nav-svg" viewBox="0 0 24 24" fill="currentColor">
            <circle cx="12" cy="12" r="10" />
            <path d="M12 16v-4M12 8h.01" stroke="white" stroke-width="3" stroke-linecap="round" />
          </svg>`
  }
];

// Close mobile menu when route changes
watch(() => route.path, () => {
  isOpen.value = false;
});

// Animation for mobile menu
const animateMenu = () => {
  isOpen.value = !isOpen.value;
};

// Smooth scroll function
const scrollToElement = (elementId) => {
  const element = document.getElementById(elementId);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>

<style scoped>
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fadeIn {
  animation: fadeIn 0.3s ease-out forwards;
}

.nav-link {
  @apply text-gray-700 hover:text-pink-500 transition-all duration-300 shadow-sm;
}

.nav-icon {
  @apply h-7 w-7 transition-transform duration-300;
}

.nav-svg {
  @apply h-7 w-7;
}

.active-nav-link {
  @apply bg-gradient-to-r from-pink-400 to-purple-400 text-white font-bold shadow-md;
}

.mobile-active-nav-link {
  @apply bg-gradient-to-r from-pink-200 to-purple-200 text-purple-700 font-bold;
}

/* Font for the logo */
.font-display {
  font-family: 'Comic Sans MS', 'Chalkboard SE', 'Arial Rounded MT Bold', sans-serif;
}
</style>
