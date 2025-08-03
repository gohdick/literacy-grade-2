<template>
  <div>
    <div class="container mx-auto px-4 py-8">
      <div class="mb-8">
        <AnimatedHeading text="เกี่ยวกับเรา" animation="fade-in" />
        <p class="text-lg text-gray-700 mt-4">เว็บไซต์สำหรับการเรียนรู้เรื่องการอ่านออก และเขียนได้ภาษาไทยสำหรับนักเรียนชั้นประถมศึกษาปีที่ 2</p>
      </div>
      
      <!-- About Section -->
      <div class="bg-white rounded-2xl shadow-lg p-8 mb-12">
        <div class="flex flex-col md:flex-row">
          <div class="md:w-1/2 mb-6 md:mb-0 md:pr-8">
            <h2 class="text-2xl font-bold text-purple-700 mb-4">เราคือใคร</h2>
            <p class="text-gray-700 mb-4">
              &nbsp;&nbsp;เว็บไซต์นี้ถูกพัฒนาขึ้นเพื่อช่วยให้นักเรียนชั้นประถมศึกษาปีที่ 2 สามารถเรียนรู้ภาษาไทยได้อย่างสนุกสนานและมีประสิทธิภาพ
              โดยมุ่งเน้นการพัฒนาทักษะการอ่านและการเขียนภาษาไทย ผ่านการเรียนรู้พยัญชนะและสระต่างๆ
            </p>
            <p class="text-gray-700 mb-4">
              &nbsp;&nbsp;เราเชื่อว่าการเรียนรู้ที่สนุกและน่าสนใจจะช่วยให้เด็กๆ สามารถเข้าใจและจดจำได้ดียิ่งขึ้น
              จึงได้ออกแบบเว็บไซต์ให้มีสีสันสดใส มีภาพประกอบ เสียง และเกมต่างๆ เพื่อดึงดูดความสนใจของผู้เรียน
            </p>
            <p class="text-gray-700 mb-4 font-bold">
              &nbsp;&nbsp;เว็บไซต์นี้สามารถใช้ได้ทั้งในห้องเรียนโดยมีครูคอยแนะนำ หรือใช้เรียนรู้ด้วยตนเองที่บ้านก็ได้
            </p>
          </div>
          
          <div class="md:w-1/2 flex justify-center items-center">
            <img 
              src="https://cdn-icons-png.flaticon.com/512/3940/3940131.png" 
              alt="เกี่ยวกับเรา" 
              class="w-64 h-64 object-contain"
            />
          </div>
        </div>
      </div>
      
      <!-- Mission and Vision -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-12">
        <div class="bg-white rounded-2xl shadow-lg p-6">
          <div class="flex items-center mb-4">
            <div class="bg-blue-100 rounded-full p-3 mr-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </div>
            <h2 class="text-2xl font-bold text-blue-700">จุดมุ่งหมายของเรา</h2>
          </div>
          
          <p class="text-gray-700 mb-4">
            &nbsp;&nbsp;จุดมุ่งหมายของเราคือการสร้างเครื่องมือการเรียนรู้ที่มีคุณภาพและเข้าถึงได้สำหรับเด็กไทยทุกคน
            เพื่อช่วยพัฒนาทักษะการอ่านและการเขียนภาษาไทยอย่างถูกต้อง
          </p>
          
          <p class="text-gray-700 mb-4 font-bold">
            &nbsp;&nbsp;เราต้องการให้เด็กๆ มีความสนุกในการเรียนรู้ภาษาไทย และเห็นคุณค่าของภาษาประจำชาติไทยของเรา
          </p>
        </div>
        
        <div class="bg-white rounded-2xl shadow-lg p-6">
          <div class="flex items-center mb-4">
            <div class="bg-pink-100 rounded-full p-3 mr-4">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-pink-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
            </div>
            <h2 class="text-2xl font-bold text-pink-700">วิสัยทัศน์</h2>
          </div>
          
          <p class="text-gray-700 mb-4">
            &nbsp;&nbsp;เราวาดภาพอนาคตที่เด็กไทยทุกคนสามารถอ่านและเขียนภาษาไทยได้อย่างคล่องแคล่วและถูกต้อง
            โดยมีเครื่องมือการเรียนรู้ที่ทันสมัยและเข้าถึงได้
          </p>
          
          <p class="text-gray-700 mb-4 font-bold">
            &nbsp;&nbsp;เราเชื่อว่าการวางรากฐานทางภาษาที่ดีตั้งแต่วัยเด็กจะช่วยให้เกิดการพัฒนาทักษะอื่นๆ ต่อไปในอนาคต
          </p>
        </div>
      </div>
      
      <!-- Team Section -->
      <div class="mb-12">
        <h2 class="text-2xl font-bold text-purple-700 mb-6">ทีมพัฒนา</h2>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-2 gap-6">
          <!-- Team Member 1 -->
          <div class="bg-white rounded-xl shadow-md overflow-hidden">
            <div class="bg-gradient-to-r from-purple-100 to-blue-100 h-24"></div>
            <div class="relative px-6 pb-6">
              <div class="absolute -top-12 w-24 h-24 rounded-full border-4 border-white overflow-hidden">
                <img 
                  src="/nongluk.jpg" 
                  alt="ครูนงค์ลักษณ์ ทุมคำมี" 
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="pt-14">
                <h3 class="font-bold text-lg text-gray-800">คุณครูนงค์ลักษณ์ ทุมคำมี</h3>
                <p class="text-sm text-gray-500 mb-3">ตำแหน่งครูชำนาญการพิเศษ โรงเรียนบ้านหัวนา</p>
                <p class="text-sm text-gray-600">
                  มีประสบการณ์สอนมากกว่า 20 ปี เชี่ยวชาญด้านการสอนอ่านเขียนสำหรับเด็กเล็ก
                </p>
              </div>
            </div>
          </div>
          
          <!-- Team Member 2 -->
          <div class="bg-white rounded-xl shadow-md overflow-hidden">
            <div class="bg-gradient-to-r from-pink-100 to-purple-100 h-24"></div>
            <div class="relative px-6 pb-6">
              <div class="absolute -top-12 w-24 h-24 rounded-full border-4 border-white overflow-hidden">
                <img 
                  src="/dev.png" 
                  alt="ครูปิยะ" 
                  class="w-full h-full object-cover"
                />
              </div>
              
              <div class="pt-14">
                <h3 class="font-bold text-lg text-gray-800">นายธีรศักดิ์ สิมทอง</h3>
                <p class="text-sm text-gray-500 mb-3">นักพัฒนาเว็บไซต์</p>
                <p class="text-sm text-gray-600">
                  เชี่ยวชาญด้านการพัฒนาสื่อการเรียนรู้ดิจิทัลสำหรับเด็ก และระบบ ERP กับหน่วยงานราชการไทยครบวงจร
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Contact Section -->
      <div class="bg-white rounded-2xl shadow-lg p-8">
        <h2 class="text-2xl font-bold text-purple-700 mb-6">ติดต่อเรา</h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div>
            <div class="mb-6">
              <h3 class="font-semibold text-lg text-gray-800 mb-2">ข้อเสนอแนะและคำถาม</h3>
              <p class="text-gray-600">
                หากคุณมีข้อเสนอแนะหรือคำถามเกี่ยวกับเว็บไซต์ของเรา สามารถติดต่อเราได้ที่
                <a href="mailto:contact@thailiteracy.com" class="text-blue-600 hover:underline">thirasaksimtong@gmail.com</a>
              </p>
            </div>
            
            <div class="mb-6">
              <h3 class="font-semibold text-lg text-gray-800 mb-2">ติดตามเรา</h3>
              <div class="flex space-x-4">
                <a href="#" class="text-gray-500 hover:text-purple-600 transition-colors duration-300">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M22.675 0h-21.35c-.732 0-1.325.593-1.325 1.325v21.351c0 .731.593 1.324 1.325 1.324h11.495v-9.294h-3.128v-3.622h3.128v-2.671c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12v9.293h6.116c.73 0 1.323-.593 1.323-1.325v-21.35c0-.732-.593-1.325-1.325-1.325z"/>
                  </svg>
                </a>
          
                <a href="#" class="text-gray-500 hover:text-purple-600 transition-colors duration-300">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M19.615 3.184c-3.604-.246-11.631-.245-15.23 0-3.897.266-4.356 2.62-4.385 8.816.029 6.185.484 8.549 4.385 8.816 3.6.245 11.626.246 15.23 0 3.897-.266 4.356-2.62 4.385-8.816-.029-6.185-.484-8.549-4.385-8.816zm-10.615 12.816v-8l8 3.993-8 4.007z"/>
                  </svg>
                </a>
              </div>
            </div>
          </div>
          
          <div>
            <h3 class="font-semibold text-lg text-gray-800 mb-4">ส่งข้อความถึงเรา</h3>
            
            <form class="space-y-4">
              <div>
                <label for="name" class="block text-sm font-medium text-gray-700 mb-1">ชื่อ</label>
                <input 
                  type="text" 
                  id="name" 
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                  placeholder="กรุณากรอกชื่อของคุณ"
                />
              </div>
              
              <div>
                <label for="email" class="block text-sm font-medium text-gray-700 mb-1">อีเมล</label>
                <input 
                  type="email" 
                  id="email" 
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                  placeholder="กรุณากรอกอีเมลของคุณ"
                />
              </div>
              
              <div>
                <label for="message" class="block text-sm font-medium text-gray-700 mb-1">ข้อความ</label>
                <textarea 
                  id="message" 
                  rows="4" 
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                  placeholder="กรุณากรอกข้อความของคุณ"
                ></textarea>
              </div>
              
              <div>
                <button type="submit" class="w-full px-4 py-2 bg-purple-600 text-white rounded-lg hover:bg-purple-700 transition-colors duration-300">
                  ส่งข้อความ
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// About page
</script>

<style scoped>
/* Add any component-specific styles here */
</style>
