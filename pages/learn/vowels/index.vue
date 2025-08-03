<template>
  <div>
    <div class="container mx-auto px-4 py-8">
      <div class="mb-6">
        <!-- Title with animated character -->
        <div class="relative">
          <div class="flex items-center justify-center">
            <div class="text-center">
              <h1 class="text-4xl md:text-5xl font-bold text-green-600 mb-3" style="text-shadow: 2px 2px 4px rgba(0,0,0,0.1);">สระไทย</h1>
              <!-- <h2 class="text-xl md:text-2xl text-orange-500 font-semibold">มี 32 เสียง</h2> -->
            </div>
          </div>
        </div>
      </div>
      
      <!-- Loading Spinner -->
      <div v-if="loading" class="flex justify-center items-center py-12">
        <div class="animate-spin rounded-full h-12 w-12 border-t-2 border-b-2 border-green-500"></div>
      </div>
      
      <!-- Vowel Grid -->
      <div v-else>
          <!-- Vowel Chart - Similar to the example image -->
          <div class="bg-white rounded-xl p-8 shadow-xl border-4 border-dashed border-orange-400 relative overflow-hidden" style="background: linear-gradient(to bottom right, #ffffff, #f0f9ff);">
            <!-- Character decoration -->
            <img 
              src="https://cdn-icons-png.flaticon.com/512/4140/4140047.png" 
              alt="Thai Character" 
              class="absolute top-2 left-2 w-20 h-20 md:w-28 md:h-28 animate-bounce-slow"
            >
            <div class="ml-16 md:ml-24 mb-2">
              <h2 class="text-3xl font-bold text-green-700" style="text-shadow: 1px 1px 3px rgba(0,0,0,0.1);">สระไทย มี 32 เสียง</h2>
            </div>
            <br>
            <br>
            <br>
            
            <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-6 gap-6 md:gap-10">
              <!-- Row 1 -->
              <div v-for="vowel in vowelGroups.row1" :key="vowel.id">
                <LetterCardVowels
                  :title="vowel.title"
                  :letter="vowel.symbol"
                  :detail-link="`/learn/vowels/${vowel.id}`"
                  :bg-color="vowel.bgColor"
                />
              </div>
              
              <!-- Row 2 -->
              <div v-for="vowel in vowelGroups.row2" :key="vowel.id">
                <LetterCardVowels
                  :title="vowel.title"
                  :letter="vowel.symbol"
                  :detail-link="`/learn/vowels/${vowel.id}`"
                  :bg-color="vowel.bgColor"
                />
              </div>
              
              <!-- Row 3 -->
              <div v-for="vowel in vowelGroups.row3" :key="vowel.id">
                <LetterCardVowels
                  :title="vowel.title"
                  :letter="vowel.symbol"
                  :detail-link="`/learn/vowels/${vowel.id}`"
                  :bg-color="vowel.bgColor"
                />
              </div>
              
              <!-- Row 4 -->
              <div v-for="vowel in vowelGroups.row4" :key="vowel.id">
                <LetterCardVowels
                  :title="vowel.title"
                  :letter="vowel.symbol"
                  :detail-link="`/learn/vowels/${vowel.id}`"
                  :bg-color="vowel.bgColor"
                />
              </div>
              
              <!-- Row 5 -->
              <div v-for="vowel in vowelGroups.row5" :key="vowel.id">
                <LetterCardVowels
                  :title="vowel.title"
                  :letter="vowel.symbol"
                  :detail-link="`/learn/vowels/${vowel.id}`"
                  :bg-color="vowel.bgColor"
                />
              </div>
              
              <!-- Row 6 -->
              <div v-for="vowel in vowelGroups.row6" :key="vowel.id">
                <LetterCardVowels
                  :title="vowel.title"
                  :letter="vowel.symbol"
                  :detail-link="`/learn/vowels/${vowel.id}`"
                  :bg-color="vowel.bgColor"
                />
              </div>
            </div>
          </div>
      </div>
      
      <!-- Learning Tips -->
      <div class="mt-12 bg-green-50 rounded-xl p-6 shadow-lg border-2 border-green-200" style="background: linear-gradient(to bottom, #f0fff4, #e6ffea);">
        <h3 class="text-2xl font-bold text-green-800 mb-5 flex items-center" style="text-shadow: 1px 1px 2px rgba(0,0,0,0.1);">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          เกร็ดความรู้เกี่ยวกับสระไทย
        </h3>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-white p-4 rounded-lg shadow-sm border-l-4 border-yellow-400">
            <h4 class="text-lg font-semibold text-green-700 mb-2">สระไทยมีทั้งหมด 21 รูป 32 เสียง</h4>
            <p class="text-gray-700 text-base">แบ่งเป็นสระเสียงสั้นและสระเสียงยาว มีความหลากหลายในการออกเสียง</p>
          </div>
          
          <div class="bg-white p-4 rounded-lg shadow-sm border-l-4 border-blue-400">
            <h4 class="text-lg font-semibold text-green-700 mb-2">ตำแหน่งของสระ</h4>
            <p class="text-gray-700 text-base">สระไทยมีทั้งที่อยู่หน้า หลัง บน ล่าง และรอบพยัญชนะ ทำให้มีความหลากหลายในการเขียน</p>
          </div>
          
          <div class="bg-white p-4 rounded-lg shadow-sm border-l-4 border-red-400">
            <h4 class="text-lg font-semibold text-green-700 mb-2">สระเดี่ยว</h4>
            <p class="text-gray-700 text-base">สระที่ประกอบด้วยเสียงสระเพียงเสียงเดียว เช่น อะ อา อิ อี อึ อื อุ อู</p>
          </div>
          
          <div class="bg-white p-4 rounded-lg shadow-sm border-l-4 border-purple-400">
            <h4 class="text-lg font-semibold text-green-700 mb-2">สระประสม</h4>
            <p class="text-gray-700 text-base">สระที่ประกอบด้วยเสียงสระตั้งแต่ 2 เสียงขึ้นไป เช่น เอียะ เอีย เอือะ เอือ อัวะ อัว</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';

// State
const vowels = ref([]);
const loading = ref(true);

// Define all Thai vowels data with appropriate formatting for the grid display
const vowelGroups = ref({
  row1: [
    { id: "sara-a", title: "อ่านว่า อะ", symbol: "-ะ", bgColor: "blue-100", type: "single" },
    { id: "sara-aa", title: "อ่านว่า อา", symbol: "-า", bgColor: "yellow-100", type: "single" },
    { id: "sara-i", title: "อ่านว่า อิ", symbol: "-ิ", bgColor: "pink-100", type: "single" },
    { id: "sara-ii", title: "อ่านว่า อี", symbol: "-ี", bgColor: "orange-100", type: "single" },
    { id: "sara-ue", title: "อ่านว่า อึ", symbol: "-ึ", bgColor: "teal-100", type: "single" },
    { id: "sara-uee", title: "อ่านว่า อื", symbol: "-ื", bgColor: "green-100", type: "single" }
  ],
  row2: [
    { id: "sara-u", title: "อ่านว่า อุ", symbol: "-ุ", bgColor: "green-100", type: "single" },
    { id: "sara-uu", title: "อ่านว่า อู", symbol: "-ู", bgColor: "blue-100", type: "single" },
    { id: "sara-e", title: "อ่านว่า เอะ", symbol: "เ-ะ", bgColor: "red-100", type: "single" },
    { id: "sara-ee", title: "อ่านว่า เอ", symbol: "เ-", bgColor: "yellow-100", type: "single" },
    { id: "sara-ae", title: "อ่านว่า แอะ", symbol: "แ-ะ", bgColor: "purple-100", type: "single" },
    { id: "sara-aee", title: "อ่านว่า แอ", symbol: "แ-", bgColor: "pink-100", type: "single" }
  ],
  row3: [
    { id: "sara-o", title: "อ่านว่า โอะ", symbol: "โ-ะ", bgColor: "orange-100", type: "single" },
    { id: "sara-oo", title: "อ่านว่า โอ", symbol: "โ-", bgColor: "teal-100", type: "single" },
    { id: "sara-aw", title: "อ่านว่า อาะ", symbol: "เ-าะ", bgColor: "blue-100", type: "single" },
    { id: "sara-or", title: "อ่านว่า ออ", symbol: "-อ", bgColor: "red-100", type: "single" },
    { id: "sara-ia-short", title: "อ่านว่า เออะ", symbol: "เ-อะ", bgColor: "yellow-100", type: "combined" },
    { id: "sara-oe", title: "อ่านว่า เออ", symbol: "เ-อ", bgColor: "pink-100", type: "combined" }
  ],
  row4: [
    { id: "sara-ia-short", title: "อ่านว่า เอียะ", symbol: "เ-ียะ", bgColor: "green-100", type: "combined" },
    { id: "sara-ia", title: "อ่านว่า เอีย", symbol: "เ-ีย", bgColor: "orange-100", type: "combined" },
    { id: "sara-uea-short", title: "อ่านว่า เอือะ", symbol: "เ-ือะ", bgColor: "blue-100", type: "combined" },
    { id: "sara-uea", title: "อ่านว่า เอือ", symbol: "เ-ือ", bgColor: "teal-100", type: "combined" },
    { id: "sara-ua-short", title: "อ่านว่า อัวะ", symbol: "-ัวะ", bgColor: "red-100", type: "special" },
    { id: "sara-ua", title: "อ่านว่า อัว", symbol: "-ัว", bgColor: "purple-100", type: "special" }
  ],
  row5: [
    { id: "sara-am", title: "อ่านว่า อำ", symbol: "-ำ", bgColor: "pink-100", type: "special" },
    { id: "sara-ai-maimuan", title: "อ่านว่า ใอ", symbol: "ใ-", bgColor: "yellow-100", type: "special" },
    { id: "sara-ai", title: "อ่านว่า ไอ", symbol: "ไ-", bgColor: "blue-100", type: "special" },
    { id: "sara-ao", title: "อ่านว่า อา", symbol: "เ-า", bgColor: "green-100", type: "special" },
    { id: "sara-rue", title: "อ่านว่า รึ", symbol: "ฤ", bgColor: "pink-100", type: "special" },
    { id: "sara-ruea", title: "อ่านว่า รือ", symbol: "ฤา", bgColor: "orange-100", type: "special" },
    { id: "sara-ro", title: "อ่านว่า ลึ", symbol: "ฦ", bgColor: "blue-100", type: "special" },
    { id: "sara-roa", title: "อ่านว่า ลือ", symbol: "ฦา", bgColor: "green-100", type: "special" }

  ]
});

// Fetch vowels data
onMounted(async () => {
  try {
    vowels.value = [
      ...vowelGroups.value.row1,
      ...vowelGroups.value.row2,
      ...vowelGroups.value.row3,
      ...vowelGroups.value.row4,
      ...vowelGroups.value.row5,
    ];
    
    loading.value = false;
  } catch (error) {
    console.error('Error setting up vowels:', error);
    loading.value = false;
  }
});

const allVowels = computed(() => {
  return [...vowels.value];
});
</script>