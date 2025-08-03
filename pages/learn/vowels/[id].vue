
<template>
  <div class="container mx-auto px-4 py-8">
    <!-- Back button -->
    <NuxtLink to="/learn/vowels" class="inline-flex items-center mb-6 text-blue-600 hover:text-blue-800 transition-colors">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-1" viewBox="0 0 20 20" fill="currentColor">
        <path fill-rule="evenodd" d="M9.707 14.707a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414l4-4a1 1 0 011.414 1.414L7.414 9H15a1 1 0 110 2H7.414l2.293 2.293a1 1 0 010 1.414z" clip-rule="evenodd" />
      </svg>
      <span class="text-lg">กลับไปหน้าสระทั้งหมด</span>
    </NuxtLink>

    <!-- Loading state -->
    <div v-if="loading" class="flex justify-center items-center py-12">
      <div class="animate-spin rounded-full h-12 w-12 border-t-2 border-b-2 border-green-500"></div>
    </div>

    <!-- No data message -->
    <div v-else-if="!vowelData" class="bg-yellow-50 p-8 rounded-xl shadow-lg text-center">
      <span class="inline-block text-8xl" style="animation: bounce 1s ease-in-out infinite alternate, wiggle 2s ease-in-out infinite;">😊</span>
      <h2 class="text-2xl font-bold text-yellow-700 mb-2">ขออภัย ยังไม่พบข้อมูลสระตัวนี้</h2>
      <p class="text-lg text-yellow-600">เรากำลังพัฒนาเนื้อหาสำหรับสระตัวนี้</p>
    </div>

    <!-- Vowel content when data exists -->
    <div v-else class="space-y-8">
      <!-- Vowel header with title and symbol -->
      <div class="bg-gradient-to-r from-blue-50 to-purple-50 rounded-xl p-6 shadow-lg border-4 border-dashed border-pink-300">
        <div class="flex flex-col md:flex-row items-center justify-between">
          <div class="text-center md:text-left mb-4 md:mb-0">
            <h1 class="text-3xl md:text-4xl font-bold text-green-600 mb-2">สระ {{ vowelData.symbol }}</h1>
            <h2 class="text-xl md:text-2xl text-purple-600">{{ vowelData.title }}</h2>
          </div>
          
          <div class="flex items-center justify-center bg-white rounded-full p-4 shadow-lg border-4 border-pink-200 h-32 w-32">
            <span class="text-6xl font-bold">{{ vowelData.symbol }}</span>
          </div>
        </div>
      </div>

      <!-- Pronunciation section -->
      <div class="bg-white rounded-xl p-6 shadow-lg border-l-8 border-blue-400">
        <h3 class="text-2xl font-bold text-blue-700 mb-4 flex items-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z" />
          </svg>
          การออกเสียง
        </h3>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Left column: pronunciation info -->
          <div>
            <div v-if="vowelData.pronunciation" class="space-y-4">
              <div v-for="(item, index) in vowelData.pronunciation" :key="index" class="bg-blue-50 p-4 rounded-lg">
                <h4 class="text-lg font-semibold text-blue-800 mb-2">{{ item.title }}</h4>
                <div class="flex items-center space-x-3">
                  <div class="bg-white p-3 rounded-lg shadow-sm text-xl font-bold">{{ item.text }}</div>
                  <div class="text-gray-700">{{ item.description }}</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Right column: YouTube video and example image -->
          <div class="flex flex-col justify-center items-center space-y-4">
            <!-- YouTube video player -->
            <div v-if="vowelData.youtubeVideoId" class="w-full">
              <div class="relative pb-[56.25%] h-0 overflow-hidden rounded-lg shadow-md">
                <iframe 
                  class="absolute top-0 left-0 w-full h-full" 
                  :src="`https://www.youtube.com/embed/${vowelData.youtubeVideoId}?rel=0`" 
                  frameborder="0" 
                  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                  allowfullscreen
                ></iframe>
              </div>
            </div>
            
            <!-- Pronunciation image (shown if no video available) -->
            <div v-else class="flex justify-center items-center">
              <img :src="vowelData.pronunciationImage" alt="pronunciation example" class="max-h-64 rounded-lg shadow-md">
            </div>
          </div>
        </div>
      </div>

      <!-- Example words section -->
      <div class="bg-white rounded-xl p-6 shadow-lg border-l-8 border-green-400">
        <h3 class="text-2xl font-bold text-green-700 mb-4 flex items-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
          ตัวอย่างคำที่ใช้สระ {{ vowelData.symbol }}
        </h3>

        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div v-for="(word, index) in vowelData.exampleWords" :key="index" class="bg-green-50 rounded-xl p-4 text-center transition-transform hover:scale-105">
            <img :src="word.image" :alt="word.text" class="w-24 h-24 mx-auto mb-2 rounded-lg">
            <p class="text-xl font-bold text-green-800">{{ word.text }}</p>
          </div>
        </div>
      </div>

      <!-- Writing practice section -->
      <div class="bg-white rounded-xl p-6 shadow-lg border-l-8 border-yellow-400">
        <h3 class="text-2xl font-bold text-yellow-700 mb-4 flex items-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z" />
          </svg>
          ฝึกเขียน
        </h3>

        <div class="flex flex-col md:flex-row items-center justify-between">
          <div class="md:w-1/2 md:pl-6">
            <div class="bg-yellow-50 p-4 rounded-lg">
              <h4 class="text-lg font-semibold text-yellow-800 mb-2">วิธีการเขียนสระ {{ vowelData.symbol }}</h4>
              <ul class="list-disc list-inside space-y-2">
                <li v-for="(step, index) in vowelData.writingSteps" :key="index" class="text-gray-700">{{ step }}</li>
              </ul>
            </div>
          </div>
        </div>
      </div>

      <!-- Matching game section -->
      <div class="bg-white rounded-xl p-6 shadow-lg border-l-8 border-orange-400">
        <h3 class="text-2xl font-bold text-orange-700 mb-4 flex items-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          โยงเส้นจับคู่
        </h3>

        <div class="bg-orange-50 p-6 rounded-lg">
          <p class="text-lg text-center mb-4 bg-pink-100 p-3 rounded-lg shadow-sm">
            โยงเส้นจับคู่ให้เป็นคำที่มีความหมาย แล้วเขียนให้ถูกต้อง
          </p>
          
          <div class="flex flex-col md:flex-row justify-between items-center gap-4">
            <!-- Left side - words with images -->
            <div class="w-full md:w-1/2 space-y-4">
              <div v-for="(item, index) in vowelData.matchingGame.leftItems" :key="'left-'+index" 
                class="flex items-center gap-3 bg-white p-3 rounded-lg shadow-sm relative">
                <div class="w-12 h-12 flex items-center justify-center bg-orange-100 rounded-full font-bold text-orange-800">
                  {{ index + 1 }}.
                </div>
                <div class="flex-1 flex items-center">
                  <span class="ml-3 text-lg font-bold">{{ item.text }}</span>
                </div>
                <div class="absolute right-0 w-4 h-4 bg-orange-300 rounded-full"></div>
              </div>
            </div>

            <!-- Right side - matching words -->
            <div class="w-full md:w-1/2 space-y-4">
              <div v-for="(item, index) in vowelData.matchingGame.rightItems" :key="'right-'+index" 
                class="flex items-center gap-3 bg-white p-3 rounded-lg shadow-sm relative">
                <!-- <div class="w-12 h-12 flex items-center justify-center bg-yellow-100 rounded-full font-bold text-yellow-800">
                  {{ item.label }}
                </div> -->
                <div class="flex-1">
                  <div class="bg-yellow-50 p-2 rounded-lg text-lg font-bold">{{ item.text }}</div>
                </div>
                <div class="absolute left-0 w-4 h-4 bg-yellow-300 rounded-full"></div>
              </div>
            </div>
          </div>

          <!-- Answer section -->
          <div class="mt-6 bg-white p-4 rounded-lg shadow-sm">
            <h4 class="text-lg font-semibold text-orange-700 mb-2">เขียนคำตอบ</h4>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
              <div v-for="(item, index) in vowelData.matchingGame.leftItems" :key="'answer-'+index" 
                class="flex items-center gap-2">
                <span class="font-bold">{{ index + 1 }}.</span>
                <div class="flex-1 h-10 bg-blue-50 border-b-2 border-blue-300 rounded-md"></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Multiple choice exercise section -->
      <div class="bg-white rounded-xl p-6 shadow-lg border-l-8 border-purple-400">
        <h3 class="text-2xl font-bold text-purple-700 mb-4 flex items-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
          </svg>
          แบบทดสอบ
        </h3>

        <div class="bg-purple-50 p-6 rounded-lg">
          <div class="bg-white p-4 rounded-lg shadow-sm mb-6">
            <h4 class="text-lg font-semibold text-purple-800 mb-2 text-center bg-purple-100 p-2 rounded-lg">
              แบบทดสอบเกี่ยวกับ สระแอ - {{ vowelData.symbol }} (10 ข้อ 10 คะแนน เวลา 10 นาที)
            </h4>
            <p class="text-gray-600 mb-4 text-center">
              ให้นักเรียนเขียนเครื่องหมาย X ทับข้อ ก ข ค ที่ถูกที่สุดเพียงข้อเดียว
            </p>
          </div>

          <!-- Quiz questions - vertical columns (1-5 and 6-10) -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <!-- First column: questions 1-5 -->
            <div class="space-y-4">
              <div v-for="(question, qIndex) in vowelData.quiz.slice(0, 5)" :key="'question-'+qIndex" class="bg-white p-4 rounded-lg shadow-sm">
                <p class="font-semibold mb-3">{{ qIndex + 1 }}. {{ question.question }}</p>
                
                <div class="space-y-2 ml-4">
                  <div v-for="(choice, cIndex) in question.choices" :key="'choice-'+qIndex+'-'+cIndex"
                    class="flex items-center gap-2">
                    <span class="w-6 h-6 flex items-center justify-center bg-purple-100 rounded-full font-semibold text-sm">
                      {{ ['ก', 'ข', 'ค', 'ง'][cIndex] }}
                    </span>
                    <span>{{ choice }}</span>
                  </div>
                </div>
              </div>
            </div>
            
            <!-- Second column: questions 6-10 -->
            <div class="space-y-4">
              <div v-for="(question, qIndex) in vowelData.quiz.slice(5)" :key="'question-'+(qIndex+5)" class="bg-white p-4 rounded-lg shadow-sm">
                <p class="font-semibold mb-3">{{ qIndex + 6 }}. {{ question.question }}</p>
                
                <div class="space-y-2 ml-4">
                  <div v-for="(choice, cIndex) in question.choices" :key="'choice-'+(qIndex+5)+'-'+cIndex"
                    class="flex items-center gap-2">
                    <span class="w-6 h-6 flex items-center justify-center bg-purple-100 rounded-full font-semibold text-sm">
                      {{ ['ก', 'ข', 'ค', 'ง'][cIndex] }}
                    </span>
                    <span>{{ choice }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const loading = ref(true);
const vowelId = computed(() => route.params.id);

// Vowel data object
const vowelData = ref(null);

// Define the vowel data for sara-aee
const vowelsDatabase = {
  'sara-aee': {
    id: 'sara-aee',
    title: 'อ่านว่า แอ',
    symbol: 'แ-',
    type: 'single',
    description: 'สระแอ เป็นสระเสียงยาว เขียนไว้ข้างหน้าพยัญชนะ',
    pronunciationImage: 'https://via.placeholder.com/400x300?text=การออกเสียงสระแอ',
    youtubeVideoId: 'Sme53-z6zbo',
    pronunciation: [
      {
        title: 'การอ่านออกเสียง',
        text: 'แอ',
        description: 'เป็นสระเสียงยาว'
      },
      {
        title: 'การเขียนไว้ข้างหน้าพยัญชนะ',
        text: 'แ-',
        description: 'เช่น แกะ แพะ'
      }
    ],
    exampleWords: [
      { text: 'แม่ค้า', image: '/images/vowels/maaka.png' },
      { text: 'กาแฟ', image: '/images/vowels/coffee-cup.png' },
      { text: 'แตงโม', image: '/images/vowels/watermelon.png' },
      { text: 'ฝาแฝด', image: '/images/vowels/twins.png' }
    ],
    writingSteps: [
      'เขียนสระ แ- ไว้ข้างหน้าพยัญชนะ',
      'สระแอ เป็นสระเสียงยาว',
      'ใช้ในคำเช่น แม่ค้า กาแฟ แตงโม'
    ],
    exerciseImage: 'https://via.placeholder.com/800x400?text=แบบฝึกหัดสระแอ',
    // Matching game data
    matchingGame: {
      leftItems: [
        { text: 'แบ' },
        { text: 'กา' },
        { text: 'ไก่' },
        { text: 'แม่' },
        { text: 'ดู' },
        { text: 'แก้' }
      ],
      rightItems: [
        { text: 'แจ้' },
        { text: 'น้ำ' },
        { text: 'แฟ' },
        { text: 'มือ' },
        { text: 'ไข' },
        { text: 'แล' }
      ]
    },
    // Quiz questions
    quiz: [
      {
        question: 'สระ แ- เป็นสระเสียงใด',
        choices: [
          'เสียงสั้น',
          'เสียงยาว',
          'เสียงยาวและเสียงสั้น'
        ],
        answer: 1 // เสียงยาว
      },
      {
        question: 'ข้อใดประสมสระแอถูกต้อง',
        choices: [
          'แล',
          'ใจ',
          'แบ',
        ],
        answer: 1 // ใจ
      },
      {
        question: 'ข้อใดมีสระเหมือนกับคำว่า แม่',
        choices: [
          'เกเร',
          'เขา',
          'แพ',
        ],
        answer: 2 // แพ
      },
      {
        question: 'สระ แ- เขียนไว้ที่ใดของพยัญชนะ',
        choices: [
          'ข้างหน้า',
          'ข้างหลัง',
          'ข้างล่าง'
        ],
        answer: 0 // ข้างหน้า
      },
      {
        question: 'คำว่า แล ประสมสระอะใด',
        choices: [
          'สระ เ-',
          'สระ -า',
          'สระ แ-'
        ],
        answer: 2 // สระ แ-
      },
      {
        question: 'พ่อซื้อกา___ ควรเติมคำใด',
        choices: [
          'แม่',
          'แค',
          'แฟ'
        ],
        answer: 2 // แฟ
      },
      {
        question: 'คำว่า แก้ไอ คล้องจองกับคำว่าอะไร',
        choices: [
          'ถั่วแระ',
          'ไก่แจ้',
          'อำเภอ'
        ],
        answer: 0 // ถั่วแระ
      },
      {
        question: 'แม่ค้าขายกะละ____',
        choices: [
          'แม',
          'แล',
          'แบ'
        ],
        answer: 0 // แม
      },
      {
        question: 'อาซื้อยา___ไอ ควรเติมคำใด',
        choices: [
          'แก',
          'แก่',
          'แก้'
        ],
        answer: 2 // แก้
      },
      {
        question: 'ข้อใดเรียงประโยคได้ถูกต้อง',
        choices: [
          'พ่อ ไก่แจ้ เลี้ยง',
          'พ่อ เลี้ยง ไก่แจ้',
          'ไก่แจ้ เลี้ยง พ่อ'
        ],
        answer: 2 // ไก่แจ้ เลี้ยง พ่อ
      },
    ]
  }
};

// Load vowel data based on ID
const loadVowelData = () => {
  loading.value = true;
  
  // Simulate API call with setTimeout
  setTimeout(() => {
    vowelData.value = vowelsDatabase[vowelId.value] || null;
    loading.value = false;
  }, 500);
};

// Load data on mount
onMounted(() => {
  loadVowelData();
});

// Watch for route changes to reload data
watch(vowelId, () => {
  loadVowelData();
});
</script>

<style scoped>
.animate-bounce-slow {
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes wiggle {
  0%, 100% {
    transform: rotate(-5deg) scale(1);
  }
  25% {
    transform: rotate(5deg) scale(1.1);
  }
  50% {
    transform: rotate(-3deg) scale(1);
  }
  75% {
    transform: rotate(3deg) scale(1.05);
  }
}
</style>
