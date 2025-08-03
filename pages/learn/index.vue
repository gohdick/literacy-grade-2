<template>
  <div>
    <div class="container mx-auto px-4 py-8">
      <div class="mb-8">
        <AnimatedHeading text="เลือกหมวดหมู่การเรียนรู้" animation="bounce" />
        <p class="text-lg text-gray-700 mt-4">เลือกว่าคุณต้องการเรียนรู้เกี่ยวกับพยัญชนะหรือสระภาษาไทย</p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mt-12">
        <!-- พยัญชนะ Card -->
        <div class="category-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-64 bg-blue-50">
            <img 
              src="/images/consonants/payanchanathai2.jpg" 
              alt="พยัญชนะไทย" 
              class="w-full h-full object-cover absolute inset-0"
            />
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-blue-700 mb-3">พยัญชนะไทย</h2>
            <p class="text-gray-600 mb-6 font-bold">เรียนรู้พยัญชนะไทยทั้ง 44 ตัว พร้อมเสียงและตัวอย่างคำ เหมาะสำหรับเด็กประถมศึกษาปีที่ 2</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-blue-600">44 ตัวอักษร</span>
              <NuxtLink 
                to="/learn/consonants" 
                class="inline-flex items-center px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors duration-300"
              >
                <span>เริ่มเรียนรู้</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
                </svg>
              </NuxtLink>
            </div>
          </div>
        </div>
        
        <!-- สระ Card -->
        <div class="category-card bg-white rounded-2xl shadow-lg overflow-hidden transform transition-all duration-300 hover:shadow-xl hover:-translate-y-2">
          <div class="relative h-64 bg-pink-50">
            <img 
              src="/images/vowels/sarathai.jpg" 
              alt="สระไทย" 
              class="w-full h-full object-cover absolute inset-0"
            />
          </div>
          
          <div class="p-6">
            <h2 class="text-2xl font-bold text-pink-700 mb-3">สระไทย</h2>
            <p class="text-gray-600 mb-6">เรียนรู้สระไทย ทั้งสระเดี่ยว สระประสม และสระเกิน พร้อมตัวอย่างการผสมคำ</p>
            
            <div class="flex justify-between items-center">
              <span class="text-sm font-medium text-pink-600">32 รูปแบบ</span>
              <NuxtLink 
                to="/learn/vowels" 
                class="inline-flex items-center px-4 py-2 bg-pink-600 text-white rounded-lg hover:bg-pink-700 transition-colors duration-300"
              >
                <span>เริ่มเรียนรู้</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L12.586 11H5a1 1 0 110-2h7.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd" />
                </svg>
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Learning Tips -->
      <div class="mt-16 bg-purple-50 rounded-2xl p-6 shadow-md border-2 border-purple-100">
        <h3 class="text-xl font-bold text-purple-800 mb-4">เคล็ดลับการเรียนรู้</h3>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="flex items-start">
            <div class="flex-shrink-0 bg-purple-200 rounded-full p-2 mr-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z" />
              </svg>
            </div>
            <div>
              <h4 class="font-semibold text-purple-700 mb-1">ฝึกออกเสียงตาม</h4>
              <p class="text-gray-600 text-sm">ฟังเสียงและพยายามออกเสียงตาม เพื่อฝึกการออกเสียงที่ถูกต้อง</p>
            </div>
          </div>
          
          <div class="flex items-start">
            <div class="flex-shrink-0 bg-purple-200 rounded-full p-2 mr-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <div>
              <h4 class="font-semibold text-purple-700 mb-1">เรียนรู้ทีละน้อย</h4>
              <p class="text-gray-600 text-sm">เรียนรู้ทีละ 3-5 ตัวอักษรต่อวัน แล้วทบทวนซ้ำเพื่อความเข้าใจที่ดีขึ้น</p>
            </div>
          </div>
          
          <div class="flex items-start">
            <div class="flex-shrink-0 bg-purple-200 rounded-full p-2 mr-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <div>
              <h4 class="font-semibold text-purple-700 mb-1">สนุกกับการเรียน</h4>
              <p class="text-gray-600 text-sm">ใช้เกมและกิจกรรมเพื่อทำให้การเรียนรู้สนุกและน่าสนใจมากขึ้น</p>
            </div>
          </div>
          
          <div class="flex items-start">
            <div class="flex-shrink-0 bg-purple-200 rounded-full p-2 mr-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
              </svg>
            </div>
            <div>
              <h4 class="font-semibold text-purple-700 mb-1">ฝึกฝนอย่างสม่ำเสมอ</h4>
              <p class="text-gray-600 text-sm">ฝึกฝนทุกวันแม้เพียงแค่ 10-15 นาทีเพื่อพัฒนาทักษะอย่างต่อเนื่อง</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Learn index page
</script>

<style scoped>
.category-card {
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.category-card:first-child:hover {
  border-color: #93c5fd; /* blue-300 */
}

.category-card:last-child:hover {
  border-color: #f9a8d4; /* pink-300 */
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
