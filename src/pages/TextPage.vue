<script>
import axios from "axios";
import Token from "components/Token.vue";

export default {
  name: "TextPage",
  components: {Token},
  data() {
    return {
      // Generation settings
      showSettings: true,
      generationSettings: {
        textLength: 250,
        level: 'B1',
        style: 'повествовательный',
        textType: 'общий',
        topic: ''
      },
      levelOptions: ['A1', 'A2', 'B1', 'B2', 'C1', 'C2'],
      styleOptions: [
        'повествовательный',
        'описательный',
        'публицистический',
        'научно-популярный',
        'разговорный',
        'художественный'
      ],
      textTypeOptions: [
        'общий',
        'статья',
        'рассказ',
        'эссе',
        'новостная заметка',
        'блог-пост',
        'диалог',
        'инструкция'
      ],

      // Test data
      userCorrectionsOptions: ['Согласен', 'Не согласен', 'Невозможно определить'],
      ai_explain: [],
      text: "",
      header: "",
      tokens: [],
      text_inputs: [''],
      words_options: [],
      results: [],
      resultUserCorrections: [],
      resultState: {},
      answers: [],
      words_ids: [],
      isShowingResultPhase: false,
      isLoading: false,
      checkWithAi: true
    }
  },
  mounted() {
    // Don't auto-generate on mount
  },
  methods: {
    async generateText() {
      this.isLoading = true;
      this.text = "";
      this.isShowingResultPhase = false;
      this.tokens = [];
      this.words_ids = [];
      this.words_options = [];
      this.text_inputs = [];
      this.ai_explain = [];
      this.results = [];
      this.resultUserCorrections = [];

      try {
        const response = await axios.post('http://localhost:5000/generate_text', {
          textLength: this.generationSettings.textLength,
          level: this.generationSettings.level,
          style: this.generationSettings.style,
          textType: this.generationSettings.textType,
          topic: this.generationSettings.topic
        });

        let jsonData = response.data;
        this.text = jsonData.text;
        this.header = jsonData.Header;
        this.words_options = jsonData.words;
        this.words_ids = jsonData.Identifiers;
        this.answers = jsonData.answers;

        // Parse text into tokens
        let spliited = this.text.split(' ');
        let text_input_index = 0;
        for (let word of spliited) {
          this.tokens.push({
            word: " " + word + " ",
            text_input_index: text_input_index
          });
          if (word.includes('<>')) {
            text_input_index++;
            this.text_inputs.push('');
          }
        }

        this.showSettings = false;
      } catch (e) {
        console.error('Error generating text:', e);
        this.$q.notify({
          type: 'negative',
          message: 'Ошибка генерации текста. Попробуйте еще раз.'
        });
      } finally {
        this.isLoading = false;
      }
    },

    resetToSettings() {
      this.showSettings = true;
      this.text = "";
      this.tokens = [];
      this.text_inputs = [];
      this.isShowingResultPhase = false;
    },
    async check() {
      this.isLoading = true;

      this.results = [];
      this.resultUserCorrections = [];

      let resultState = {};
      for (let i = 0; i < this.text_inputs.length; i++) {
        let inputValue = this.text_inputs[i].toLowerCase().trim();
        let rightValue = this.answers[i].toLowerCase().trim();
        let id = this.words_ids[i];
        if (inputValue !== rightValue) {
          resultState[id] = false
          this.results.push(false);
        } else {
          resultState[id] = true
          this.results.push(true);
        }
        this.resultUserCorrections.push('Согласен');
      }

      this.resultState = resultState;
      if (this.checkWithAi) {
        const response = await fetch('http://localhost:5000/checkText', {
          method: 'POST',
          body: JSON.stringify({
            text: this.text,
            rightAnswers: this.answers,
            userAnswers: this.text_inputs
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
        } else {

        }
         this.ai_explain = result.ai_explain.split("\n")
      }


      this.isLoading = false;
      this.isShowingResultPhase = true;
    },
    async sendResults() {
      this.isLoading = true;
      for (let index in this.resultUserCorrections) {
        let identifier = this.words_ids[index];
        let userCorrectionVal = this.resultUserCorrections[index];
        if (userCorrectionVal === 'Не согласен') {
          delete this.resultState[identifier];
        } else if (userCorrectionVal === 'Невозможно определить') {
          this.resultState[identifier] = !this.resultState[identifier];
        }
      }

      const response = await fetch('http://localhost:5000/repeatWords', {
        method: 'POST',
        body: JSON.stringify({
          resultState: this.resultState,
          decreaseRepeatIndexOnly: true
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
      } else {

      }
      this.isLoading = false;
      this.isShowingResultPhase = false;

      this.resetToSettings();
    }
  }
}
</script>

<template>
  <q-page class="q-pa-md">
    <div class="container">
      <!-- Settings Form -->
      <div v-if="showSettings">
        <h4 class="q-mb-md">Настройки генерации текста</h4>

        <q-card class="q-mb-md">
          <q-card-section>
            <div class="row q-col-gutter-md">
              <div class="col-12 col-md-6">
                <q-input
                  v-model.number="generationSettings.textLength"
                  type="number"
                  outlined
                  label="Длина текста (слов)"
                  hint="Приблизительное количество слов в тексте"
                  :rules="[val => val > 0 || 'Должно быть больше 0']"
                />
              </div>

              <div class="col-12 col-md-6">
                <q-select
                  v-model="generationSettings.level"
                  :options="levelOptions"
                  outlined
                  label="Уровень знания английского"
                  emit-value
                  map-options
                />
              </div>

              <div class="col-12 col-md-6">
                <q-select
                  v-model="generationSettings.style"
                  :options="styleOptions"
                  outlined
                  label="Стиль текста"
                  emit-value
                  map-options
                />
              </div>

              <div class="col-12 col-md-6">
                <q-select
                  v-model="generationSettings.textType"
                  :options="textTypeOptions"
                  outlined
                  label="Тип текста"
                  emit-value
                  map-options
                />
              </div>

              <div class="col-12">
                <q-input
                  v-model="generationSettings.topic"
                  outlined
                  label="Тема текста (необязательно)"
                  hint="Оставьте пустым для случайной темы"
                  clearable
                />
              </div>
            </div>
          </q-card-section>

          <q-card-actions align="right">
            <q-btn
              color="primary"
              label="Сгенерировать текст"
              icon="auto_awesome"
              @click="generateText"
              :loading="isLoading"
              size="lg"
            />
          </q-card-actions>
        </q-card>
      </div>

      <!-- Text Exercise -->
      <div v-else class="data-container relative-position">
        <div>
          <div class="row justify-between items-center q-mb-md">
            <h4 class="q-my-none">{{ header }}</h4>
            <q-btn
              flat
              round
              icon="settings"
              color="grey-7"
              @click="resetToSettings"
            >
              <q-tooltip>Новый текст</q-tooltip>
            </q-btn>
          </div>

          <div class="q-mb-md">
            <q-chip v-for="opt in words_options" :key="opt" color="primary" text-color="white">
              {{ opt }}
            </q-chip>
          </div>

          <p class="text-body1 q-mb-md">
            <template v-for="(token, index) in tokens" :key="index">
              <token v-if="!token.word.includes('<>')" :token="token.word"></token>
              <template v-else>
                <input
                  type="text"
                  v-model="text_inputs[token.text_input_index]"
                  class="text-input"
                >
              </template>
            </template>
          </p>

          <!-- Results -->
          <div v-if="results.length > 0" class="q-mb-md">
            <div v-for="(res, index) in results" :key="index" class="row q-mb-sm items-center">
              <div class="col">
                <span class="text-weight-medium">{{ index + 1 }})</span>
                {{ text_inputs[index] }}
                <span v-if="text_inputs[index]">-</span>
                <span v-if="res">
                  <q-chip color="green" text-color="white" label="Правильно" />
                </span>
                <span v-else>
                  <q-chip color="red" text-color="white" label="Неправильно" />
                  Правильный ответ: <strong>{{ answers[index] }}</strong>
                </span>
              </div>
              <div class="col-auto">
                <q-select
                  dense
                  outlined
                  label="Правильность генерации"
                  v-model="resultUserCorrections[index]"
                  :options="userCorrectionsOptions"
                  style="min-width: 200px"
                />
              </div>
            </div>

            <div v-if="ai_explain.length > 0" class="q-mt-md q-pa-md bg-grey-2 rounded-borders">
              <div class="text-h6 q-mb-sm">Объяснение от ИИ:</div>
              <p v-for="(exp, index) in ai_explain" :key="index">{{ exp }}</p>
            </div>
          </div>

          <!-- Action Buttons -->
          <div class="q-gutter-sm">
            <q-btn
              v-if="!isShowingResultPhase && text !== ''"
              color="primary"
              label="Проверить"
              @click="check"
              :loading="isLoading"
            />
            <q-checkbox
              v-if="!isShowingResultPhase"
              v-model="checkWithAi"
              label="Проверить с помощью нейросети"
            />
            <q-btn
              v-if="isShowingResultPhase && text !== ''"
              color="secondary"
              label="Сохранить"
              @click="sendResults"
              :loading="isLoading"
            />
          </div>
        </div>

        <q-inner-loading :showing="isLoading">
          <q-spinner-gears size="50px" color="primary"/>
        </q-inner-loading>
      </div>
    </div>
  </q-page>
</template>

<style scoped>
.data-container {
  width: 100%;
}

.container {
  max-width: 900px;
  margin: 0 auto;
}

.text-input {
  border: none;
  border-bottom: 2px solid #1976d2;
  padding: 2px 8px;
  font-size: 16px;
  min-width: 120px;
  outline: none;
  background-color: #f5f5f5;
  border-radius: 4px 4px 0 0;
  transition: all 0.3s;
}

.text-input:focus {
  background-color: #e3f2fd;
  border-bottom-color: #0d47a1;
}
</style>
