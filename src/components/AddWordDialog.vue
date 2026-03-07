<template>
  <q-dialog v-model="dialogOpen" persistent>
    <q-card style="min-width: 500px">
      <q-card-section>
        <div class="text-h6">Добавить новое слово</div>
      </q-card-section>

      <q-card-section class="q-pt-none">
        <q-input
          v-model="wordData.word"
          outlined
          label="Слово (на английском)"
          class="q-mb-md"
          autofocus
          :error="!!wordError"
          :error-message="wordError"
        />

        <q-input
          v-model="wordData.translation"
          outlined
          label="Перевод"
          class="q-mb-md"
          :error="!!translationError"
          :error-message="translationError"
        />

        <q-input
          v-model="wordData.explanation"
          outlined
          label="Пояснение к употреблению (необязательно)"
          type="textarea"
          rows="3"
          class="q-mb-md"
        />

        <div class="q-mb-md">
          <div class="text-subtitle2 q-mb-sm">Примеры использования</div>
          <div v-for="(example, index) in wordData.examples" :key="index" class="row q-mb-sm">
            <q-input
              v-model="wordData.examples[index]"
              outlined
              dense
              class="col"
              :placeholder="`Пример ${index + 1}`"
            />
            <q-btn
              flat
              dense
              round
              icon="close"
              color="negative"
              class="q-ml-sm"
              @click="removeExample(index)"
              v-if="wordData.examples.length > 1"
            />
          </div>
          <q-btn
            flat
            dense
            label="Добавить пример"
            icon="add"
            color="primary"
            @click="addExample"
          />
        </div>
      </q-card-section>

      <q-card-actions align="right">
        <q-btn flat label="Отмена" color="grey-7" @click="closeDialog" />
        <q-btn label="Добавить" color="primary" @click="saveWord" :loading="saving" />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>

<script>
import axios from 'axios';

export default {
  name: 'AddWordDialog',

  props: {
    modelValue: {
      type: Boolean,
      default: false
    },
    initialWord: {
      type: String,
      default: ''
    }
  },

  emits: ['update:modelValue', 'word-added'],

  data() {
    return {
      saving: false,
      wordError: '',
      translationError: '',
      wordData: {
        word: '',
        translation: '',
        explanation: '',
        examples: ['']
      }
    };
  },

  computed: {
    dialogOpen: {
      get() {
        return this.modelValue;
      },
      set(value) {
        this.$emit('update:modelValue', value);
      }
    }
  },

  watch: {
    modelValue(newVal) {
      if (newVal && this.initialWord) {
        this.wordData.word = this.initialWord;
      }
    }
  },

  methods: {
    addExample() {
      this.wordData.examples.push('');
    },

    removeExample(index) {
      this.wordData.examples.splice(index, 1);
    },

    validateForm() {
      this.wordError = '';
      this.translationError = '';

      if (!this.wordData.word.trim()) {
        this.wordError = 'Слово обязательно для заполнения';
        return false;
      }

      if (!this.wordData.translation.trim()) {
        this.translationError = 'Перевод обязателен для заполнения';
        return false;
      }

      return true;
    },

    async saveWord() {
      if (!this.validateForm()) {
        return;
      }

      this.saving = true;

      try {
        // Filter out empty examples
        const examples = this.wordData.examples.filter(ex => ex.trim() !== '');

        const response = await axios.post('http://localhost:5000/addWord', {
          word: this.wordData.word,
          translation: this.wordData.translation,
          explanation: this.wordData.explanation,
          examples: examples.length > 0 ? examples : []
        });

        if (response.data.success) {
          this.$q.notify({
            type: 'positive',
            message: 'Слово успешно добавлено'
          });
          this.$emit('word-added');
          this.closeDialog();
        } else {
          this.$q.notify({
            type: 'negative',
            message: response.data.error || 'Ошибка при добавлении слова'
          });
        }
      } catch (error) {
        console.error('Error adding word:', error);
        const errorMessage = error.response?.data?.error || 'Ошибка при добавлении слова';
        this.$q.notify({
          type: 'negative',
          message: errorMessage
        });
      } finally {
        this.saving = false;
      }
    },

    closeDialog() {
      this.dialogOpen = false;
      this.resetForm();
    },

    resetForm() {
      this.wordData = {
        word: '',
        translation: '',
        explanation: '',
        examples: ['']
      };
      this.wordError = '';
      this.translationError = '';
    }
  }
};
</script>
