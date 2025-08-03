<template>
  <div>
    <div v-if="loading" class="container mx-auto px-4 py-12 flex justify-center">
      <div class="animate-spin rounded-full h-16 w-16 border-t-4 border-b-4 border-blue-500"></div>
    </div>
    
    <div v-else-if="error" class="container mx-auto px-4 py-12">
      <div class="bg-red-50 border-l-4 border-red-500 p-4 rounded-md">
        <div class="flex items-center">
          <div class="flex-shrink-0">
            <svg class="h-5 w-5 text-red-500" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd" />
            </svg>
          </div>
          <div class="ml-3">
            <p class="text-sm text-red-700">
              {{ error }}
            </p>
          </div>
        </div>
      </div>
      
      <div class="mt-6 text-center">
        <NuxtLink to="/learn/consonants" class="inline-flex items-center px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors duration-300">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M9.707 16.707a1 1 0 01-1.414 0l-6-6a1 1 0 010-1.414l6-6a1 1 0 011.414 1.414L5.414 9H17a1 1 0 110 2H5.414l4.293 4.293a1 1 0 010 1.414z" clip-rule="evenodd" />
          </svg>
          กลับไปหน้าพยัญชนะ
        </NuxtLink>
      </div>
    </div>
    
    <div v-else class="container mx-auto px-4 py-8">
      <!-- Navigation and Back Button -->
      <div class="flex justify-between items-center mb-8">
        <NuxtLink to="/learn/consonants" class="inline-flex items-center px-3 py-2 text-blue-600 hover:text-blue-800 transition-colors duration-300">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M9.707 16.707a1 1 0 01-1.414 0l-6-6a1 1 0 010-1.414l6-6a1 1 0 011.414 1.414L5.414 9H17a1 1 0 110 2H5.414l4.293 4.293a1 1 0 010 1.414z" clip-rule="evenodd" />
          </svg>
          กลับไปหน้าพยัญชนะ
        </NuxtLink>
        
        <div class="flex space-x-2">
          <button 
            v-if="prevConsonant" 
            @click="navigateToConsonant(prevConsonant.id)" 
            class="inline-flex items-center px-3 py-2 border border-gray-300 rounded-md hover:bg-gray-100 transition-colors duration-300"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M12.707 5.293a1 1 0 010 1.414L9.414 10l3.293 3.293a1 1 0 01-1.414 1.414l-4-4a1 1 0 010-1.414l4-4a1 1 0 011.414 0z" clip-rule="evenodd" />
            </svg>
            {{ prevConsonant.letter }}
          </button>
          
          <button 
            v-if="nextConsonant" 
            @click="navigateToConsonant(nextConsonant.id)" 
            class="inline-flex items-center px-3 py-2 border border-gray-300 rounded-md hover:bg-gray-100 transition-colors duration-300"
          >
            {{ nextConsonant.letter }}
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 ml-1" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z" clip-rule="evenodd" />
            </svg>
          </button>
        </div>
      </div>
      
      <!-- Main Content -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <!-- Left Column - Letter Card -->
        <div class="lg:col-span-1">
          <div class="bg-white rounded-2xl shadow-lg p-6 text-center">
            <div class="relative mb-4 mx-auto w-40 h-40">
              <img 
                :src="consonant.image" 
                :alt="consonant.title"
                class="w-full h-full object-contain"
                @error="handleImageError"
              />
            </div>
            
            <h1 class="text-4xl font-bold text-blue-700 mb-2">{{ consonant.letter }}</h1>
            <h2 class="text-2xl text-gray-700 mb-6">{{ consonant.title }}</h2>
            
            <div class="mb-6">
              <AudioPlayer 
                :src="consonant.sound" 
                :title="`เสียง${consonant.title}`" 
              />
            </div>
            
            <div class="mt-4 p-3 bg-blue-50 rounded-lg">
              <p class="text-sm text-gray-600">คลิกที่ปุ่มเล่นเพื่อฟังเสียง</p>
            </div>
          </div>
        </div>
        
        <!-- Right Column - Details -->
        <div class="lg:col-span-2">
          <!-- Pronunciation Guide -->
          <div class="bg-white rounded-2xl shadow-lg p-6 mb-6">
            <h3 class="text-xl font-bold text-blue-700 mb-4">วิธีการออกเสียง</h3>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
              <div class="bg-blue-50 rounded-lg p-4">
                <h4 class="font-semibold text-blue-800 mb-2">เสียงพยัญชนะ</h4>
                <p>{{ consonant.pronunciation || 'เสียง' + consonant.letter }}</p>
              </div>
              
              <div class="bg-blue-50 rounded-lg p-4">
                <h4 class="font-semibold text-blue-800 mb-2">หมวดหมู่</h4>
                <p>{{ consonant.class || 'อักษรกลาง' }}</p>
              </div>
            </div>
            
            <div class="bg-yellow-50 rounded-lg p-4 mt-4">
              <h4 class="font-semibold text-yellow-800 mb-2">เคล็ดลับการออกเสียง</h4>
              <p>{{ consonant.pronunciationTip || 'ออกเสียงโดยใช้ลิ้นและลมให้ถูกต้อง' }}</p>
            </div>
          </div>
          
          <!-- Example Words -->
          <div class="bg-white rounded-2xl shadow-lg p-6 mb-6">
            <h3 class="text-xl font-bold text-blue-700 mb-4">ตัวอย่างคำ</h3>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div 
                v-for="(example, index) in consonant.examples || defaultExamples" 
                :key="index"
                class="bg-white border border-gray-200 rounded-lg p-4 flex items-center shadow-sm hover:shadow-md transition-shadow duration-300"
              >
                <div class="flex-shrink-0 mr-4">
                  <img 
                    :src="example.image || 'https://cdn-icons-png.flaticon.com/512/1160/1160358.png'" 
                    :alt="example.word"
                    class="w-12 h-12 object-contain"
                    @error="e => e.target.src = 'https://cdn-icons-png.flaticon.com/512/1160/1160358.png'"
                  />
                </div>
                
                <div class="flex-grow">
                  <p class="font-semibold text-gray-800">{{ example.word }}</p>
                  <p class="text-sm text-gray-600">{{ example.meaning }}</p>
                </div>
                
                <div class="flex-shrink-0 ml-2">
                  <SoundButton :src="example.sound || consonant.sound" />
                </div>
              </div>
            </div>
          </div>
          
          <!-- Writing Practice -->
          <div class="bg-white rounded-2xl shadow-lg p-6">
            <h3 class="text-xl font-bold text-blue-700 mb-4">ฝึกเขียน</h3>
            
            <div class="bg-blue-50 rounded-lg p-4 mb-6">
              <h4 class="font-semibold text-blue-800 mb-2">วิธีเขียน {{ consonant.letter }}</h4>
              <p>{{ consonant.writingGuide || `เริ่มเขียนจากบนลงล่าง ให้เส้นโค้งสวยงาม` }}</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
              <div class="bg-gray-100 rounded-lg p-4 flex flex-col items-center">
                <span class="text-5xl font-bold text-gray-400">{{ consonant.letter }}</span>
                <span class="mt-2 text-sm text-gray-600">ตัวอย่าง</span>
              </div>
              
              <div class="bg-gray-100 rounded-lg p-4 flex flex-col items-center">
                <span class="text-5xl font-bold text-gray-300">{{ consonant.letter }}</span>
                <span class="mt-2 text-sm text-gray-600">ลากเส้นตาม</span>
              </div>
              
              <div class="bg-gray-100 rounded-lg p-4 flex flex-col items-center">
                <span class="text-5xl font-bold text-transparent" style="text-shadow: 0 0 1px rgba(0,0,0,0.2);">{{ consonant.letter }}</span>
                <span class="mt-2 text-sm text-gray-600">ฝึกเขียนเอง</span>
              </div>
            </div>
            
            <div class="text-center">
              <button class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors duration-300">
                พิมพ์แบบฝึกหัด
              </button>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Related Consonants -->
      <div class="mt-12">
        <h3 class="text-xl font-bold text-blue-700 mb-6">พยัญชนะในหมวดเดียวกัน</h3>
        
        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-4">
          <div 
            v-for="related in relatedConsonants" 
            :key="related.id"
            class="bg-white rounded-xl p-3 text-center shadow-sm hover:shadow-md transition-shadow duration-300 cursor-pointer"
            @click="navigateToConsonant(related.id)"
          >
            <div class="text-3xl font-bold text-blue-700 mb-1">{{ related.letter }}</div>
            <div class="text-sm text-gray-600">{{ related.title }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router';

const route = useRoute();
const router = useRouter();

// State
const consonant = ref({});
const allConsonants = ref([]);
const loading = ref(true);
const error = ref(null);

// Default examples if none provided
const defaultExamples = [
  {
    word: 'กา',
    meaning: 'กาน้ำ',
    image: 'https://cdn-icons-png.flaticon.com/512/2935/2935313.png',
    sound: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3'
  },
  {
    word: 'กิน',
    meaning: 'รับประทาน',
    image: 'https://cdn-icons-png.flaticon.com/512/2424/2424848.png',
    sound: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3'
  },
  {
    word: 'กบ',
    meaning: 'สัตว์ครึ่งบกครึ่งน้ำ',
    image: 'https://cdn-icons-png.flaticon.com/512/3196/3196017.png',
    sound: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3'
  },
  {
    word: 'แกะ',
    meaning: 'สัตว์เลี้ยงลูกด้วยนม',
    image: 'https://cdn-icons-png.flaticon.com/512/1998/1998610.png',
    sound: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3'
  }
];

// Fetch consonant data
onMounted(async () => {
  try {
    // In a real app, this would be an API call to fetch all consonants
    // For now, we'll use mock data
    allConsonants.value = [
      {
        "id": "ko-kai",
        "title": "ก ไก่",
        "letter": "ก",
        "image": "https://cdn-icons-png.flaticon.com/512/616/616408.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
        "example": "ไก่ขันตอนเช้า",
        "class": "อักษรกลาง",
        "pronunciation": "เสียง ก",
        "pronunciationTip": "ออกเสียงโดยใช้ลิ้นหลังแตะเพดานอ่อน"
      },
      {
        "id": "kho-khai",
        "title": "ข ไข่",
        "letter": "ข",
        "image": "https://cdn-icons-png.flaticon.com/512/2718/2718224.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3",
        "example": "ไข่ดาวร้อนๆ",
        "class": "อักษรสูง",
        "pronunciation": "เสียง ข",
        "pronunciationTip": "ออกเสียงโดยใช้ลิ้นหลังแตะเพดานอ่อน แล้วปล่อยลมออกมาแรงกว่าเสียง ก"
      },
      {
        "id": "kho-khuat",
        "title": "ฃ ขวด",
        "letter": "ฃ",
        "image": "https://cdn-icons-png.flaticon.com/512/2674/2674505.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3",
        "example": "ขวดน้ำใส",
        "class": "อักษรสูง",
        "pronunciation": "เสียง ข",
        "pronunciationTip": "ออกเสียงเหมือน ข ไข่ (ปัจจุบันไม่ใช้แล้ว)"
      },
      {
        "id": "kho-khwai",
        "title": "ค ควาย",
        "letter": "ค",
        "image": "https://cdn-icons-png.flaticon.com/512/2395/2395796.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3",
        "example": "ควายกินหญ้า",
        "class": "อักษรต่ำ",
        "pronunciation": "เสียง ค",
        "pronunciationTip": "ออกเสียงโดยใช้ลิ้นหลังแตะเพดานอ่อน คล้ายเสียง ก แต่มีลมมากกว่า"
      },
      {
        "id": "kho-khon",
        "title": "ฅ คน",
        "letter": "ฅ",
        "image": "https://cdn-icons-png.flaticon.com/512/1256/1256650.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3",
        "example": "คนเดินทาง",
        "class": "อักษรต่ำ",
        "pronunciation": "เสียง ค",
        "pronunciationTip": "ออกเสียงเหมือน ค ควาย (ปัจจุบันไม่ใช้แล้ว)"
      },
      {
        "id": "kho-rakhang",
        "title": "ฆ ระฆัง",
        "letter": "ฆ",
        "image": "https://cdn-icons-png.flaticon.com/512/2784/2784087.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3",
        "example": "ระฆังดังก้อง",
        "class": "อักษรต่ำ",
        "pronunciation": "เสียง ค",
        "pronunciationTip": "ออกเสียงเหมือน ค ควาย"
      },
      {
        "id": "ngo-ngu",
        "title": "ง งู",
        "letter": "ง",
        "image": "https://cdn-icons-png.flaticon.com/512/616/616733.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-7.mp3",
        "example": "งูเลื้อยในป่า",
        "class": "อักษรต่ำ",
        "pronunciation": "เสียง ง",
        "pronunciationTip": "ออกเสียงโดยใช้ลิ้นหลังแตะเพดานอ่อน แล้วเปล่งเสียงผ่านจมูก"
      },
      {
        "id": "cho-chan",
        "title": "จ จาน",
        "letter": "จ",
        "image": "https://cdn-icons-png.flaticon.com/512/2674/2674446.png",
        "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-8.mp3",
        "example": "จานใบใหญ่",
        "class": "อักษรกลาง",
        "pronunciation": "เสียง จ",
        "pronunciationTip": "ออกเสียงโดยใช้ลิ้นแตะเพดานแข็ง"
      }
    ];
    
    // Find the current consonant
    const currentId = route.params.id;
    const currentConsonant = allConsonants.value.find(c => c.id === currentId);
    
    if (currentConsonant) {
      consonant.value = currentConsonant;
    } else {
      error.value = "ไม่พบข้อมูลพยัญชนะที่ต้องการ";
    }
    
    loading.value = false;
  } catch (err) {
    console.error('Error fetching consonant:', err);
    error.value = "เกิดข้อผิดพลาดในการโหลดข้อมูล กรุณาลองใหม่อีกครั้ง";
    loading.value = false;
  }
});

// Navigation functions
const navigateToConsonant = (id) => {
  router.push(`/learn/consonants/${id}`);
};

// Handle image error
const handleImageError = (e) => {
  e.target.src = 'https://cdn-icons-png.flaticon.com/512/1160/1160358.png';
};

// Compute previous and next consonants
const currentIndex = computed(() => {
  return allConsonants.value.findIndex(c => c.id === consonant.value.id);
});

const prevConsonant = computed(() => {
  if (currentIndex.value > 0) {
    return allConsonants.value[currentIndex.value - 1];
  }
  return null;
});

const nextConsonant = computed(() => {
  if (currentIndex.value < allConsonants.value.length - 1) {
    return allConsonants.value[currentIndex.value + 1];
  }
  return null;
});

// Related consonants (same class)
const relatedConsonants = computed(() => {
  if (!consonant.value.class) return [];
  
  return allConsonants.value
    .filter(c => c.class === consonant.value.class && c.id !== consonant.value.id)
    .slice(0, 6); // Limit to 6 related consonants
});
</script>

<style scoped>
/* Add any component-specific styles here */
</style>
