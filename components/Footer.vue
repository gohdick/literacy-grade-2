<template>
  <footer class="bg-purple-100 py-6 mt-10">
    <div class="container mx-auto px-4">
      <div class="flex flex-col md:flex-row justify-between items-center">
        <div class="mb-4 md:mb-0">
          <p class="text-purple-800 font-medium">การอ่านออกเขียนได้ สำหรับเด็กประถมศึกษาปีที่ 2</p>
          <p class="text-gray-600 text-sm mt-1">ออกแบบโดย คุณครูนงค์ลักษณ์ ทุมคำมี</p>
        </div>
        
        <div class="flex flex-col items-center md:items-end">
          <p class="text-gray-600 text-sm">© {{ currentYear }} สงวนลิขสิทธิ์</p>
          <div class="flex space-x-4 mt-2">
            <a href="#" class="text-purple-600 hover:text-purple-800 transition-colors duration-300">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </a>
            <a href="#" class="text-purple-600 hover:text-purple-800 transition-colors duration-300">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 11c0 3.517-1.009 6.799-2.753 9.571m-3.44-2.04l.054-.09A13.916 13.916 0 008 11a4 4 0 118 0c0 1.017-.07 2.019-.203 3m-2.118 6.844A21.88 21.88 0 0015.171 17m3.839 1.132c.645-2.266.99-4.659.99-7.132A8 8 0 008 4.07M3 15.364c.64-1.319 1-2.8 1-4.364 0-1.457.39-2.823 1.07-4" />
              </svg>
            </a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear();
</script>

<style scoped>
footer {
  border-top: 2px solid #e1f0b9;
}
</style>
