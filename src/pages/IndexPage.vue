<template>
  <q-page class="flex flex-center">
    <div class="container">
      <div class="data-container">
        <!-- Stage 1: Multiple Choice -->
        <div v-if="currentStage === 1 && currentStage1Word" class="text-center">
          <h5 class="q-mb-lg">{{ currentStage1Word.translated }}</h5>

          <div class="row">
            <div
              v-for="(option, index) in currentStage1Word.options"
              :key="index"
              class="col-6"
            >
              <q-btn
                :label="option.word"
                color="primary"
                flat
                class="full-width"
                @click="handleStage1Choice(currentStage1Index, currentStage1Word.word.word === option.word)"
              />
            </div>
          </div>
        </div>

        <!-- Stage 2: Listening -->
        <div v-if="currentStage === 2 && currentStage2Word" class="text-center">
          <div class="q-mb-md">
            <q-btn
              label="Проиграть еще раз"
              color="primary"
              @click="playWord(currentStage2Word.word)"
            />
          </div>

          <q-input
            ref="stage2Input"
            v-model="stage2InputValue"
            label="Введите прозвучавшее слово"
            @keydown="handleStage2Input"
            autofocus
            class="q-mt-md"
          />
        </div>

        <!-- Stage 3: Translation -->
        <div v-if="currentStage === 3 && currentStage3Word" class="text-center">
          <h5 class="q-mb-lg">{{ currentStage3Word.translation }}</h5>

          <q-input
            ref="stage3Input"
            v-model="stage3InputValue"
            label="Введите на английском"
            @keydown="handleStage3Input"
            autofocus
            class="q-mt-md"
          />
        </div>

        <!-- No Words Message -->
        <div v-if="noWords" class="text-center">
          <h2>Нет слов для повторения</h2>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script>
import axios from "axios";

export default {
  name: 'VocabularyTrainer',

  data() {
    return {
      // Data from backend
      jsonData: {
        firstStage: [],
        words: []
      },

      // Stage states
      stage1State: {
        doneWords: [],
        undoneWords: []
      },

      stage2State: {
        iter1Words: new Set(),
        errors: new Set()
      },

      stage3State: {
        iter1Words: new Set(),
        errors: new Set()
      },

      resultState: {},

      // Current state
      currentStage: 1,
      currentStage1Index: 0,
      currentStage1Word: null,
      currentStage2Word: null,
      currentStage3Word: null,

      // Input values
      stage2InputValue: '',
      stage3InputValue: '',

      // UI states
      noWords: false,
      completed: false
    }
  },

  mounted() {
    this.init();
  },

  methods: {
    init() {
      this.completed = false;
      this.currentStage = 1;
      this.currentStage1Index = 0;
      this.stage1State = {
        doneWords: [],
        undoneWords: []
      }
      this.stage2State = {
        iter1Words: new Set(),
        errors: new Set()
      }
      this.stage3State = {
        iter1Words: new Set(),
        errors: new Set()
      }
      this.resultState = {}
      this.currentStage1Word = null;
      this.currentStage2Word = null;
      this.currentStage3Word = null;
      this.stage2InputValue = '';
      this.stage3InputValue = '';

      this.initializeData();
    },
    async initializeData() {
      // This should be replaced with actual data from your backend
      // For now, using empty data structure

      this.loading = true;
      this.error = null;
      this.noWords = false;

      try {
        const response = await axios.get('http://localhost:5000/repeatWords');

        this.jsonData = response.data;

        if (this.jsonData.firstStage && this.jsonData.firstStage.length === 0) {
          this.noWords = true;
        } else {
          this.startStage1();
        }

      } catch (error) {
        console.error('Ошибка при загрузке данных:', error);
        // this.error = this.getErrorMessage(error);
      } finally {
        this.loading = false;
      }

      if (this.jsonData.firstStage.length === 0) {
        this.noWords = true;
        return;
      }

      this.startStage1();
    },

    startStage1() {
      if (this.jsonData.firstStage.length > 0) {
        this.currentStage1Word = this.jsonData.firstStage[0];
        this.currentStage1Index = 0;
      }
    },

    async handleStage1Choice(index, isCorrect) {
      const word = this.jsonData.firstStage[index];

      // Update result state
      if (!(word.word.wordId in this.resultState) ||
        (word.word.wordId in this.resultState && this.resultState[word.word.wordId] === true)) {
        this.resultState[word.word.wordId] = isCorrect;
      }

      if (!isCorrect) {
        // Add word back to the queue
        this.jsonData.firstStage.push(word);
        alert('Неверно!')
      } else {
        await this.playWord(word.word.word);
      }

      // Move to next word or next stage
      if (index < this.jsonData.firstStage.length - 1) {
        this.currentStage1Index = index + 1;
        this.currentStage1Word = this.jsonData.firstStage[index + 1];
      } else {
        this.startStage2();
      }
    },

    startStage2() {
      this.currentStage = 2;
      const nextWord = this.getNextStage2Word();

      if (!nextWord) {
        this.startStage3();
        return;
      }

      this.currentStage2Word = nextWord.word;
      this.currentStage2Index = nextWord.index;

      this.$nextTick(() => {
        this.playWord(nextWord.word.word);
        this.$refs.stage2Input?.focus();
      });
    },

    getNextStage2Word() {
      // First iteration - find words not yet processed
      if (this.stage2State.iter1Words.size !== this.jsonData.words.length) {
        for (let i = 0; i < this.jsonData.words.length; i++) {
          if (!this.stage2State.iter1Words.has(i)) {
            return {word: this.jsonData.words[i], index: i};
          }
        }
      }

      // Error iteration - process words with errors
      if (this.stage2State.errors.size !== 0) {
        const iterator = this.stage2State.errors.values();
        const firstElement = iterator.next().value;
        if (firstElement !== undefined) {
          this.stage2State.errors.delete(firstElement);
          return {word: this.jsonData.words[firstElement], index: firstElement};
        }
      }

      return null;
    },

    handleStage2Input(event) {
      if (event.key !== 'Enter') return;

      this.stage2State.iter1Words.add(this.currentStage2Index);

      if (this.stage2InputValue !== this.currentStage2Word.word) {
        alert(`Неверно! Должно быть ${this.currentStage2Word.word}`)
        this.resultState[this.currentStage2Word.wordId] = false;
        this.stage2State.errors.add(this.currentStage2Index);
      }

      this.stage2InputValue = '';
      this.startStage2();
    },

    startStage3() {
      this.currentStage = 3;
      const nextWord = this.getNextStage3Word();

      if (!nextWord) {
        this.sendResults();
        return;
      }

      this.currentStage3Word = nextWord.word;
      this.currentStage3Index = nextWord.index;

      this.$nextTick(() => {
        this.$refs.stage3Input?.focus();
      });
    },

    getNextStage3Word() {
      // First iteration - find words not yet processed
      if (this.stage3State.iter1Words.size !== this.jsonData.words.length) {
        for (let i = 0; i < this.jsonData.words.length; i++) {
          if (!this.stage3State.iter1Words.has(i)) {
            return {word: this.jsonData.words[i], index: i};
          }
        }
      }

      // Error iteration - process words with errors
      if (this.stage3State.errors.size !== 0) {
        const iterator = this.stage3State.errors.values();
        const firstElement = iterator.next().value;
        if (firstElement !== undefined) {
          this.stage3State.errors.delete(firstElement);
          return {word: this.jsonData.words[firstElement], index: firstElement};
        }
      }

      return null;
    },

    async handleStage3Input(event) {
      if (event.key !== 'Enter') return;

      this.stage3State.iter1Words.add(this.currentStage3Index);

      if (this.stage3InputValue !== this.currentStage3Word.word) {
        alert(`Неверно! Должно быть ${this.currentStage3Word.word}`)
        this.resultState[this.currentStage3Word.wordId] = false;
        this.stage3State.errors.add(this.currentStage3Index);
      } else {
        await this.playWord(this.currentStage3Word.word);
      }

      this.stage3InputValue = '';
      this.startStage3();
    },

    playWord(word) {
      return new Promise((resolve) => {
        if ('speechSynthesis' in window) {
          const utterance = new SpeechSynthesisUtterance(word);
          utterance.lang = 'en-US';
          utterance.onend = () => {
            setTimeout(resolve, 500);
          };
          speechSynthesis.speak(utterance);
        } else {
          setTimeout(resolve, 1000);
        }
      });
    },

    async sendResults() {
      try {
        const response = await fetch('http://localhost:5000/repeatWords', {
          method: 'POST',
          body: JSON.stringify({
            "resultState": this.resultState
          }),
          headers: {
            'Content-type': 'application/json; charset=UTF-8'
          }
        });

        const result = await response.json();

        if (result.success === false) {
          const errorMessage = result.err || result.error || 'Произошла ошибка';
          alert("При отправке результатов произошла ошибка")
          return;
        }

        alert("Повторение завершено")

        this.completed = true;
        this.init();
      } catch (error) {
        alert("При отправке результатов произошла ошибка")
      }
    }
  }
}
</script>

<style scoped>
.data-container {
  height: 80vh;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}
</style>
