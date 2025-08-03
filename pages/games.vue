<template>
  <div>
    <div class="container mx-auto px-4 py-8">
      <div class="mb-8">
        <AnimatedHeading text="เกมฝึกทักษะภาษาไทย" animation="wave" />
        <p class="text-lg text-gray-700 mt-4">เล่นเกมสนุกๆ เพื่อฝึกทักษะการอ่านและเขียนภาษาไทยสำหรับเด็กชั้นประถมศึกษาปีที่ 2</p>
      </div>
      
      <!-- Games Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mt-8">
        <!-- Game 1 -->
        <div class="game-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-48 bg-purple-100">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153788.png" 
              alt="จับคู่พยัญชนะและภาพ" 
              class="w-32 h-32 object-contain absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2"
            />
            <div class="absolute top-3 right-3 bg-purple-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              ง่าย
            </div>
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-purple-700 mb-3">จับคู่พยัญชนะและภาพ</h2>
            <p class="text-gray-600 mb-6">จับคู่พยัญชนะไทยกับภาพที่ขึ้นต้นด้วยพยัญชนะนั้น เช่น ก กับ ไก่</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-purple-600">พยัญชนะ</span>
              <button class="inline-flex items-center px-4 py-2 bg-purple-600 text-white rounded-lg hover:bg-purple-700 transition-colors duration-300">
                <span>เล่นเกม</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>
        
        <!-- Game 2 -->
        <div class="game-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-48 bg-pink-100">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153380.png" 
              alt="เรียงคำให้ถูกต้อง" 
              class="w-32 h-32 object-contain absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2"
            />
            <div class="absolute top-3 right-3 bg-pink-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              ปานกลาง
            </div>
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-pink-700 mb-3">เรียงคำให้ถูกต้อง</h2>
            <p class="text-gray-600 mb-6">เรียงพยัญชนะและสระให้เป็นคำที่ถูกต้อง จากภาพที่กำหนดให้</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-pink-600">คำศัพท์</span>
              <button class="inline-flex items-center px-4 py-2 bg-pink-600 text-white rounded-lg hover:bg-pink-700 transition-colors duration-300">
                <span>เล่นเกม</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>
        
        <!-- Game 3 -->
        <div class="game-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-48 bg-blue-100">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153523.png" 
              alt="ฟังและเลือกคำ" 
              class="w-32 h-32 object-contain absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2"
            />
            <div class="absolute top-3 right-3 bg-blue-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              ปานกลาง
            </div>
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-blue-700 mb-3">ฟังและเลือกคำ</h2>
            <p class="text-gray-600 mb-6">ฟังเสียงและเลือกคำที่ตรงกับเสียงที่ได้ยิน ฝึกทักษะการฟังและจดจำ</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-blue-600">การฟัง</span>
              <button class="inline-flex items-center px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors duration-300">
                <span>เล่นเกม</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>
        
        <!-- Game 4 -->
        <div class="game-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-48 bg-yellow-100">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153318.png"
              alt="ค้นหาคำในตาราง" 
              class="w-32 h-32 object-contain absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2"
            />
            <div class="absolute top-3 right-3 bg-yellow-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              ยาก
            </div>
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-yellow-700 mb-3">ค้นหาคำในตาราง</h2>
            <p class="text-gray-600 mb-6">ค้นหาคำภาษาไทยที่ซ่อนอยู่ในตารางตัวอักษร ฝึกการจดจำคำศัพท์</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-yellow-600">คำศัพท์</span>
              <button class="inline-flex items-center px-4 py-2 bg-yellow-600 text-white rounded-lg hover:bg-yellow-700 transition-colors duration-300">
                <span>เล่นเกม</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>
        
        <!-- Game 5 -->
        <div class="game-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-48 bg-green-100">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153303.png" 
              alt="เกมทายคำ" 
              class="w-32 h-32 object-contain absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2"
            />
            <div class="absolute top-3 right-3 bg-green-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              ปานกลาง
            </div>
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-green-700 mb-3">เกมทายคำ</h2>
            <p class="text-gray-600 mb-6">ทายคำจากภาพที่เห็น โดยเลือกพยัญชนะและสระให้ถูกต้อง</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-green-600">คำศัพท์</span>
              <button class="inline-flex items-center px-4 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors duration-300">
                <span>เล่นเกม</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>
        
        <!-- Game 6 -->
        <div class="game-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-48 bg-indigo-100">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153788.png" 
              alt="เกมเขียนตามคำบอก" 
              class="w-32 h-32 object-contain absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2"
            />
            <div class="absolute top-3 right-3 bg-indigo-500 text-white text-xs font-bold px-2 py-1 rounded-full">
              ยาก
            </div>
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-indigo-700 mb-3">เกมเขียนตามคำบอก</h2>
            <p class="text-gray-600 mb-6">ฟังเสียงและเขียนคำให้ถูกต้อง ฝึกทักษะการฟังและการสะกดคำ</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-indigo-600">การเขียน</span>
              <button class="inline-flex items-center px-4 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition-colors duration-300">
                <span>เล่นเกม</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Coming Soon Section -->
      <div class="mt-16 bg-gradient-to-r from-purple-100 to-pink-100 rounded-2xl p-8 shadow-md">
        <div class="flex flex-col md:flex-row items-center justify-between">
          <div class="mb-6 md:mb-0 md:mr-8">
            <h3 class="text-2xl font-bold text-purple-800 mb-3">เกมใหม่กำลังจะมา!</h3>
            <p class="text-gray-700">เราจะเพิ่มเกมใหม่ๆ เพื่อช่วยให้การเรียนรู้ภาษาไทยสนุกยิ่งขึ้น ติดตามการอัพเดทได้เร็วๆ นี้</p>
          </div>
          
          <div class="flex-shrink-0">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/2153/2153639.png" 
              alt="Coming Soon" 
              class="w-32 h-32 object-contain animate-bounce"
            />
          </div>
        </div>
      </div>
      
      <!-- Learning Benefits -->
      <div class="mt-16">
        <h3 class="text-xl font-bold text-gray-800 mb-6">ประโยชน์ของการเล่นเกมเพื่อการเรียนรู้</h3>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div class="bg-white p-5 rounded-xl shadow-md">
            <div class="bg-purple-100 rounded-full w-12 h-12 flex items-center justify-center mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </div>
            <h4 class="font-semibold text-gray-800 mb-2">เพิ่มแรงจูงใจ</h4>
            <p class="text-gray-600 text-sm">การเรียนรู้ผ่านเกมช่วยเพิ่มแรงจูงใจและความสนุกในการเรียน</p>
          </div>
          
          <div class="bg-white p-5 rounded-xl shadow-md">
            <div class="bg-pink-100 rounded-full w-12 h-12 flex items-center justify-center mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-pink-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
              </svg>
            </div>
            <h4 class="font-semibold text-gray-800 mb-2">พัฒนาความจำ</h4>
            <p class="text-gray-600 text-sm">เกมช่วยพัฒนาความจำและการจดจำคำศัพท์ได้ดียิ่งขึ้น</p>
          </div>
          
          <div class="bg-white p-5 rounded-xl shadow-md">
            <div class="bg-blue-100 rounded-full w-12 h-12 flex items-center justify-center mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
            </div>
            <h4 class="font-semibold text-gray-800 mb-2">ฝึกทักษะหลายด้าน</h4>
            <p class="text-gray-600 text-sm">เกมช่วยฝึกทักษะการฟัง การอ่าน และการเขียนไปพร้อมกัน</p>
          </div>
          
          <div class="bg-white p-5 rounded-xl shadow-md">
            <div class="bg-green-100 rounded-full w-12 h-12 flex items-center justify-center mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-green-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h4 class="font-semibold text-gray-800 mb-2">สนุกไม่น่าเบื่อ</h4>
            <p class="text-gray-600 text-sm">การเรียนรู้ผ่านเกมช่วยลดความเบื่อหน่ายในการเรียน</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Games page
</script>

<style scoped>
.game-card {
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.game-card:hover {
  border-color: #d1d5db; /* gray-300 */
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}
</style>
