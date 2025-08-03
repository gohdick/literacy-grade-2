<template>
  <div>
    <NuxtRouteAnnouncer />
    <!-- Hero Section -->
    <section class="hero py-12 md:py-20 bg-gradient-to-b from-purple-100 to-white">
      <div class="container mx-auto px-4">
        <div class="flex flex-col md:flex-row items-center">
          <div class="md:w-1/2 mb-8 md:mb-0">
            <div class="animate-fade-in">
              <h1 class="text-4xl md:text-5xl font-bold text-purple-800 mb-4">การอ่านออกเขียนได้</h1>
              <h2 class="text-2xl md:text-3xl font-bold text-purple-600 mb-6">สำหรับเด็กประถมศึกษาปีที่ 2</h2>
              <p class="text-lg text-gray-700 mb-5">&nbsp;เรียนรู้พยัญชนะและสระภาษาไทยอย่างสนุกสนาน ผ่านเกมและกิจกรรมที่ออกแบบมาเพื่อเด็กๆโดยเฉพาะ</p>
              
              <NuxtLink to="/learn" class="inline-flex items-center px-6 py-3 bg-yellow-400 text-purple-900 rounded-full text-lg font-bold hover:bg-yellow-500 transition-colors duration-300 transform hover:scale-105">
                เริ่มเรียนรู้เลย
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 ml-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6" />
                </svg>
              </NuxtLink>
            </div>
          </div>
          
          <div class="md:w-1/2 flex justify-center">
            <div class="relative">
              <div class="absolute -inset-1 bg-gradient-to-r from-purple-400 to-pink-400 rounded-xl blur-2xl opacity-75 animate-pulse"></div>
              <div class="relative overflow-hidden rounded-3xl shadow-xl">
                <img 
                  src="/public/main_page1.jpg" 
                  alt="เด็กกำลังอ่านหนังสือ" 
                  class="w-full max-w-[700px] object-cover"
                />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Features Section -->
    <section class="features py-12 bg-white" id="features">
      <div class="container mx-auto px-4">
        <AnimatedHeading text="เรียนรู้อย่างสนุกสนาน" animation="bounce" />
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-8">
          <div class="feature-card bg-blue-50 rounded-xl p-6 shadow-md border-2 border-blue-100 transform transition-all duration-300 hover:scale-105">
            <div class="text-blue-500 mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-blue-700 mb-2">พยัญชนะไทย</h3>
            <p class="text-gray-600 mb-4">เรียนรู้พยัญชนะไทยทั้ง 44 ตัว พร้อมเสียงและตัวอย่างคำ</p>
            <NuxtLink to="/learn/consonants" class="text-blue-600 font-medium hover:text-blue-800 flex items-center">
              เรียนรู้เพิ่มเติม
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
              </svg>
            </NuxtLink>
          </div>
          
          <div class="feature-card bg-pink-50 rounded-xl p-6 shadow-md border-2 border-pink-100 transform transition-all duration-300 hover:scale-105">
            <div class="text-pink-500 mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-pink-700 mb-2">สระไทย</h3>
            <p class="text-gray-600 mb-4">เรียนรู้สระไทยทั้งสระเดี่ยว สระประสม และสระเกิน</p>
            <NuxtLink to="/learn/vowels" class="text-pink-600 font-medium hover:text-pink-800 flex items-center">
              เรียนรู้เพิ่มเติม
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
              </svg>
            </NuxtLink>
          </div>
          
          <div class="feature-card bg-yellow-50 rounded-xl p-6 shadow-md border-2 border-yellow-100 transform transition-all duration-300 hover:scale-105">
            <div class="text-yellow-500 mb-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-yellow-700 mb-2">เกมฝึกทักษะ</h3>
            <p class="text-gray-600 mb-4">เล่นเกมสนุกๆ เพื่อฝึกทักษะการจับคู่เสียงและตัวอักษร</p>
            <NuxtLink to="/games" class="text-yellow-600 font-medium hover:text-yellow-800 flex items-center">
              เล่นเกม
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
              </svg>
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>
    
    <!-- How It Works Section -->
    <section class="how-it-works py-12 bg-purple-50" id="how-it-works">
      <div class="container mx-auto px-4">
        <AnimatedHeading text="วิธีการใช้งาน" animation="slide-in" underlineColor="yellow" />
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mt-8">
          <div class="step-card bg-white rounded-xl p-5 shadow-md border-2 border-purple-100">
            <div class="step-number bg-purple-100 w-10 h-10 rounded-full flex items-center justify-center text-purple-800 font-bold text-xl mb-4">1</div>
            <h3 class="text-lg font-bold text-purple-700 mb-2">เลือกหมวดหมู่</h3>
            <p class="text-gray-600">เลือกว่าต้องการเรียนรู้พยัญชนะหรือสระ</p>
          </div>
          
          <div class="step-card bg-white rounded-xl p-5 shadow-md border-2 border-purple-100">
            <div class="step-number bg-purple-100 w-10 h-10 rounded-full flex items-center justify-center text-purple-800 font-bold text-xl mb-4">2</div>
            <h3 class="text-lg font-bold text-purple-700 mb-2">เลือกสระ</h3>
            <p class="text-gray-600">เลือกสระที่ต้องการเรียนรู้จากการ์ด</p>
          </div>
          
          <div class="step-card bg-white rounded-xl p-5 shadow-md border-2 border-purple-100">
            <div class="step-number bg-purple-100 w-10 h-10 rounded-full flex items-center justify-center text-purple-800 font-bold text-xl mb-4">3</div>
            <h3 class="text-lg font-bold text-purple-700 mb-2">ฟังและฝึกอ่าน</h3>
            <p class="text-gray-600">ฟังเสียงและฝึกอ่านตามตัวอย่าง</p>
          </div>
          
          <div class="step-card bg-white rounded-xl p-5 shadow-md border-2 border-purple-100">
            <div class="step-number bg-purple-100 w-10 h-10 rounded-full flex items-center justify-center text-purple-800 font-bold text-xl mb-4">4</div>
            <h3 class="text-lg font-bold text-purple-700 mb-2">เล่นเกมฝึกทักษะ</h3>
            <p class="text-gray-600">ทดสอบความรู้ด้วยเกมจับคู่สนุกๆ</p>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Call to Action -->
    <section class="cta py-16 bg-gradient-to-r from-purple-500 to-purple-700 text-white">
      <div class="container mx-auto px-4 text-center">
        <h2 class="text-3xl md:text-4xl font-bold mb-6">พร้อมที่จะเริ่มการเรียนรู้หรือยัง?</h2>
        <p class="text-xl mb-8 max-w-2xl mx-auto">เริ่มต้นการเดินทางสู่การอ่านออกเขียนได้กับเรา</p>
        
        <div class="flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-4">
          <NuxtLink to="/learn" class="px-8 py-3 bg-yellow-400 text-purple-900 rounded-full text-lg font-bold hover:bg-yellow-500 transition-colors duration-300">
            เริ่มเรียนรู้เลย
          </NuxtLink>
          
          <NuxtLink to="/about" class="px-8 py-3 bg-white bg-opacity-20 text-white rounded-full text-lg font-bold hover:bg-opacity-30 transition-colors duration-300">
            เกี่ยวกับเรา
          </NuxtLink>
        </div>
      </div>
    </section>
  </div>
</template>
