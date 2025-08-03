<template>
  <div class="min-h-screen flex flex-col bg-gradient-to-b from-purple-50 to-white">
    <!-- Navbar -->
    <Navbar />
    
    <!-- Main Content -->
    <main class="flex-grow container mx-auto px-4 py-6">
      <slot />
    </main>
    
    <!-- Footer -->
    <Footer />
  </div>
</template>

<script setup>
// Layout for the entire application
</script>

<style>
/* Global styles */
html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Anuphan', 'Noto Sans Thai', sans-serif;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #ffffff;
}

::-webkit-scrollbar-thumb {
  background: #d60f0f;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #ffffff71;
}
</style>
