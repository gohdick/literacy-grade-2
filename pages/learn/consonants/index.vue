<template>
  <div>
    <div class="container mx-auto px-4 py-8">
      <div class="mb-8">
        <AnimatedHeading text="พยัญชนะไทย" animation="fade-in" />
        <p class="text-lg text-gray-700 mt-4">เรียนรู้พยัญชนะไทยทั้ง 44 ตัว พร้อมเสียงและตัวอย่างคำ</p>
      </div>
      
      <!-- Search and Filter -->
      <div class="bg-white rounded-xl p-4 shadow-md mb-8">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div class="relative flex-grow max-w-md">
            <input 
              v-model="searchQuery" 
              type="text" 
              placeholder="ค้นหาพยัญชนะ..." 
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
            />
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-gray-400 absolute right-3 top-1/2 transform -translate-y-1/2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>
          
          <!-- <div class="flex items-center space-x-4">
            <span class="text-sm text-gray-600">จัดเรียงตาม:</span>
            <select 
              v-model="sortBy" 
              class="px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
            >
              <option value="default">ลำดับปกติ</option>
              <option value="alphabetical">ตามตัวอักษร</option>
              <option value="class">ตามหมวดหมู่</option>
            </select>
          </div> -->
        </div>
      </div>
      
      <!-- Consonants Grid -->
      <div v-if="loading" class="flex justify-center items-center py-12">
        <div class="animate-spin rounded-full h-12 w-12 border-t-2 border-b-2 border-purple-500"></div>
      </div>
      
      <div v-else>
        <div v-if="filteredConsonants.length === 0" class="text-center py-12">
          <p class="text-lg text-gray-600">ไม่พบพยัญชนะที่ค้นหา</p>
          <button @click="searchQuery = ''" class="mt-4 px-4 py-2 bg-purple-500 text-white rounded-lg hover:bg-purple-600 transition-colors duration-300">
            ล้างการค้นหา
          </button>
        </div>
        
        <div v-else class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
          <div 
            v-for="consonant in filteredConsonants" 
            :key="consonant.id"
            class="flex justify-center"
          >
            <LetterCard 
              :title="consonant.title"
              :letter="consonant.letter"
              :image="consonant.image"
              :sound="consonant.sound"
              :example="consonant.example"
            />
          </div>
        </div>
      </div>

      <!-- :detail-link="`/learn/consonants/${consonant.id}`" -->
      
      <!-- Learning Tips -->
      <div class="mt-12 bg-blue-50 rounded-xl p-6 shadow-md">
        <h3 class="text-xl font-bold text-blue-800 mb-4">เกร็ดความรู้เกี่ยวกับพยัญชนะไทย</h3>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <h4 class="font-semibold text-blue-700 mb-2">พยัญชนะไทยมีทั้งหมด 44 ตัว</h4>
            <p class="text-gray-600 text-sm">แบ่งออกเป็น 3 หมวดตามเสียง คือ เสียงสูง เสียงกลาง และเสียงต่ำ</p>
          </div>
          
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <h4 class="font-semibold text-blue-700 mb-2">พยัญชนะไทยแบ่งตามรูปร่าง</h4>
            <p class="text-gray-600 text-sm">พยัญชนะไทยสามารถแบ่งตามลักษณะรูปร่างได้ เช่น กลุ่มที่มีหัว กลุ่มที่ไม่มีหัว</p>
          </div>
          
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <h4 class="font-semibold text-blue-700 mb-2">พยัญชนะต้น</h4>
            <p class="text-gray-600 text-sm">พยัญชนะที่อยู่ต้นคำ จะออกเสียงตามปกติของพยัญชนะนั้นๆ</p>
          </div>
          
          <div class="bg-white p-4 rounded-lg shadow-sm">
            <h4 class="font-semibold text-blue-700 mb-2">พยัญชนะท้าย</h4>
            <p class="text-gray-600 text-sm">พยัญชนะที่อยู่ท้ายคำ จะมีเสียงเพียง 8 เสียง คือ ก ด บ น ง ม ย และ ว</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';

// State
const consonants = ref([]);
const loading = ref(true);
const searchQuery = ref('');
const sortBy = ref('default');

// Fetch consonants data
onMounted(async () => {
  try {
    // In a real app, this would be an API call
    // For now, we'll use mock data based on Thai alphabet book
    consonants.value = [
      {
        "id": "ko-kai",
        "title": "ก อ่านว่า กอ",
        "letter": "ก",
        "image": "/images/consonants/ko-kai.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
        "example": "ก ไก่",
        "pronunciation": "กอ"
      },
      {
        "id": "kho-khai",
        "title": "ข อ่านว่า ขอ",
        "letter": "ข",
        "image": "/images/consonants/egg.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3",
        "example": "ข ไข่",
        "pronunciation": "ขอ"
      },
      {
        "id": "kho-khuat",
        "title": "ฃ อ่านว่า ขอ",
        "letter": "ฃ",
        "image": "/images/consonants/water.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3",
        "example": "ฃ ฃวด",
        "pronunciation": "ขอ"
      },
      {
        "id": "kho-khwai",
        "title": "ค อ่านว่า คอ",
        "letter": "ค",
        "image": "/images/consonants/buffalo.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3",
        "example": "ค ควาย",
        "pronunciation": "คอ"
      },
      {
        "id": "kho-khon",
        "title": "ฅ อ่านว่า คอ",
        "letter": "ฅ",
        "image": "/images/consonants/human.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3",
        "example": "ฅ คน",
        "pronunciation": "คอ"
      },
      {
        "id": "kho-rakhang",
        "title": "ฆ อ่านว่า คอ",
        "letter": "ฆ",
        "image": "/images/consonants/bell.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3",
        "example": "ฆ ระฆัง",
        "pronunciation": "คอ"
      },
      {
        "id": "ngo-ngu",
        "title": "ง อ่านว่า งอ",
        "letter": "ง",
        "image": "/images/consonants/snake.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-7.mp3",
        "example": "ง งู",
        "pronunciation": "งอ"
      },
      {
        "id": "cho-chan",
        "title": "จ อ่านว่า จอ",
        "letter": "จ",
        "image": "/images/consonants/plate.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-8.mp3",
        "example": "จ จาน",
        "pronunciation": "จอ"
      },
      {
        "id": "cho-ching",
        "title": "ฉ อ่านว่า ฉอ",
        "letter": "ฉ",
        "image": "/images/consonants/cymbals.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-9.mp3",
        "example": "ฉ ฉิ่ง",
        "pronunciation": "ฉอ"
      },
      {
        "id": "cho-chang",
        "title": "ช อ่านว่า ชอ",
        "letter": "ช",
        "image": "/images/consonants/elephant.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-10.mp3",  
        "example": "ช ช้าง",
        "pronunciation": "ชอ"
      },
      {
        "id": "cho-so",
        "title": "ซ อ่านว่า ซอ",
        "letter": "ซ",
        "image": "/images/consonants/chain.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-11.mp3",
        "example": "ซ โซ่ล่ามตี",
        "pronunciation": "ซอ"
      },
      {
        "id": "cho-ching",
        "title": "ฌ อ่านว่า ชอ",
        "letter": "ฌ",
        "image": "/images/consonants/tree.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-9.mp3",
        "example": "ฌ ฌอ",
        "pronunciation": "ชอ"
      },
      {
        "id": "yo-ying",
        "title": "ญ อ่านว่า ยอ",
        "letter": "ญ",
        "image": "/images/consonants/woman.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-12.mp3",
        "example": "ญ หญิง",
        "pronunciation": "ยอ"
      },
      {
        "id": "do-chada",
        "title": "ฎ อ่านว่า ดอ",
        "letter": "ฎ",
        "image": "/images/consonants/crown.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-13.mp3",
        "example": "ฎ ชฎา",
        "pronunciation": "ดอ"
      },
      {
        "id": "to-patak",
        "title": "ฏ อ่านว่า ตอ",
        "letter": "ฏ",
        "image": "/images/consonants/spear.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-14.mp3",
        "example": "ฏ ปฏัก",
        "pronunciation": "ตอ"
      },
      {
        "id": "tho-than",
        "title": "ฐ อ่านว่า ทอ",
        "letter": "ฐ",
        "image": "/images/consonants/barracks.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-15.mp3",
        "example": "ฐ ฐาน",
        "pronunciation": "ถอ"
      },
      {
        "id": "tho-nangmontho",
        "title": "ฑ อ่านว่า ทอ",
        "letter": "ฑ",
        "image": "/images/consonants/nangmontho.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-16.mp3",
        "example": "ฑ มณโฑ",
        "pronunciation": "ทอ"
      },
      {
        "id": "tho-phuthao",
        "title": "ฒ อ่านว่า ทอ",
        "letter": "ฒ",
        "image": "/images/consonants/old-man.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-17.mp3",
        "example": "ฒ ผู้เฒ่า",
        "pronunciation": "ทอ"
      },
      {
        "id": "no-noo",
        "title": "ณ อ่านว่า นอ",
        "letter": "ณ",
        "image": "/images/consonants/monk.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-18.mp3",
        "example": "ณ เณร",
        "pronunciation": "นอ"
      },
      {
        "id": "do-dek",
        "title": "ด อ่านว่า ดอ",
        "letter": "ด",
        "image": "/images/consonants/playtime.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-19.mp3",
        "example": "ด เด็ก",
        "pronunciation": "ดอ"
      },
      {
        "id": "to-tao",
        "title": "ต อ่านว่า ตอ",
        "letter": "ต",
        "image": "/images/consonants/sea-turtle.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-20.mp3",
        "example": "ต เต่า",
        "pronunciation": "ตอ"
      },
      {
        "id": "tho-thung",
        "title": "ถ อ่านว่า ถอ",
        "letter": "ถ",
        "image": "/images/consonants/online-shopping.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-21.mp3",
        "example": "ถ ถุง",
        "pronunciation": "ถอ"
      },
      {
        "id": "tho-thahan",
        "title": "ท อ่านว่า ทอ",
        "letter": "ท",
        "image": "/images/consonants/soldier.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-22.mp3",
        "example": "ท ทหาร",
        "pronunciation": "ทอ"
      },
      {
        "id": "tho-thong",
        "title": "ธ อ่านว่า ทอ",
        "letter": "ธ",
        "image": "/images/consonants/flag.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-23.mp3",
        "example": "ธงชาติไทย",
        "pronunciation": "ธอ"
      },
      {
        "id": "no-nu",
        "title": "น อ่านว่า นอ",
        "letter": "น",
        "image": "https://cdn-icons-png.flaticon.com/512/616/616475.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-24.mp3",
        "example": "น หนู",
        "pronunciation": "นอ"
      },
      {
        "id": "bo-baimai",
        "title": "บ อ่านว่า บอ",
        "letter": "บ",
        "image": "/images/consonants/leaf.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-25.mp3",
        "example": "บ ใบไม้",
        "pronunciation": "บอ"
      },
      {
        "id": "po-pla",
        "title": "ป อ่านว่า ปอ",
        "letter": "ป",
        "image": "/images/consonants/fish.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-26.mp3",
        "example": "ป ปลา",
        "pronunciation": "ปอ"
      },
      {
        "id": "pho-phung",
        "title": "ผ อ่านว่า ผอ",
        "letter": "ผ",
        "image": "/images/consonants/bee.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-27.mp3",
        "example": "ผ ผึ้ง",
        "pronunciation": "ผอ"
      },
      {
        "id": "fo-fa",
        "title": "ฝ อ่านว่า ฟอ",
        "letter": "ฝ",
        "image": "/images/consonants/cooking.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-28.mp3",
        "example": "ฝ ฝา",
        "pronunciation": "ฟอ"
      },
      {
        "id": "pho-phan",
        "title": "พ อ่านว่า พอ",
        "letter": "พ",
        "image": "/images/consonants/tray.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-29.mp3",
        "example": "พ พานวานตั้ง",
        "pronunciation": "พอ"
      },
      {
        "id": "fo-fan",
        "title": "ฟ อ่านว่า ฟอ",
        "letter": "ฟ",
        "image": "/images/consonants/tooth.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-30.mp3",
        "example": "ฟ ฟัน",
        "pronunciation": "ฟอ"
      },
      {
        "id": "pho-samphao",
        "title": "ภ อ่านว่า พอ",
        "letter": "ภ",
        "image": "/images/consonants/pirate-ship.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-31.mp3",
        "example": "ภ สำเภา",
        "pronunciation": "พอ"
      },
      {
        "id": "mo-ma",
        "title": "ม อ่านว่า มอ",
        "letter": "ม",
        "image": "/images/consonants/horse.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-32.mp3",
        "example": "ม ม้า",
        "pronunciation": "มอ"
      },
      {
        "id": "yo-yak",
        "title": "ย อ่านว่า ยอ",
        "letter": "ย",
        "image": "/images/consonants/giant.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-33.mp3",
        "example": "ย ยักษ์",
        "pronunciation": "ยอ"
      },
      {
        "id": "ro-rua",
        "title": "ร อ่านว่า รอ",
        "letter": "ร",
        "image": "/images/consonants/cargo-ship.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-34.mp3",
        "example": "ร เรือ",
        "pronunciation": "รอ"
      },
      {
        "id": "lo-ling",
        "title": "ล อ่านว่า ลอ",
        "letter": "ล",
        "image": "/images/consonants/monkey.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-35.mp3",
        "example": "ล ลิง",
        "pronunciation": "ลอ"
      },
      {
        "id": "wo-waen",
        "title": "ว อ่านว่า วอ",
        "letter": "ว",
        "image": "/images/consonants/diamond-ring.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-36.mp3",
        "example": "ว แหวน",
        "pronunciation": "วอ"
      },
      {
        "id": "so-sala",
        "title": "ศ อ่านว่า สอ",
        "letter": "ศ",
        "image": "/images/consonants/pavilion.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-37.mp3",
        "example": "ศ ศาลา",
        "pronunciation": "สอ"
      },
      {
        "id": "so-rusi",
        "title": "ษ อ่านว่า สอ",
        "letter": "ษ",
        "image": "/images/consonants/rusi.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-38.mp3",
        "example": "ษ ฤษี",
        "pronunciation": "สอ"
      },
      {
        "id": "so-sua",
        "title": "ส อ่านว่า สอ",
        "letter": "ส",
        "image": "/images/consonants/tiger.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-39.mp3",
        "example": "ส เสือ",
        "pronunciation": "สอ"
      },
      {
        "id": "ho-hip",
        "title": "ห อ่านว่า หอ",
        "letter": "ห",
        "image": "/images/consonants/treasure-chest.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-40.mp3",
        "example": "ห หีบ",
        "pronunciation": "หอ"
      },
      {
        "id": "lo-chula",
        "title": "ฬ อ่านว่า ลอ",
        "letter": "ฬ",
        "image": "/images/consonants/kite.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-41.mp3",
        "example": "ฬ จุฬา",
        "pronunciation": "ลอ"
      },
      {
        "id": "o-ang",
        "title": "อ อ่านว่า ออ",
        "letter": "อ",
        "image": "/images/consonants/sink.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-42.mp3",
        "example": "อ อ่าง",
        "pronunciation": "ออ"
      },
      {
        "id": "ho-nok-huk",
        "title": "ฮ อ่านว่า ฮอ",
        "letter": "ฮ",
        "image": "/images/consonants/owl.png",
        // "sound": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-43.mp3",
        "example": "ฮ นกฮูก",
        "pronunciation": "ฮอ"
      }
    ];
    
    loading.value = false;
  } catch (error) {
    console.error('Error fetching consonants:', error);
    loading.value = false;
  }
});

// Filtered and sorted consonants
const filteredConsonants = computed(() => {
  let result = [...consonants.value];
  
  // Filter by search query
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase();
    result = result.filter(consonant => 
      consonant.title.toLowerCase().includes(query) || 
      consonant.letter.toLowerCase().includes(query) ||
      consonant.example.toLowerCase().includes(query)
    );
  }
  
  // Sort
  if (sortBy.value === 'alphabetical') {
    result.sort((a, b) => a.letter.localeCompare(b.letter, 'th'));
  } else if (sortBy.value === 'class') {
    // In a real app, we would sort by consonant class
    // For now, just keep the default order
  }
  
  return result;
});
</script>

<style scoped>
/* Add any component-specific styles here */
</style>
