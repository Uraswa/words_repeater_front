<template>
  <q-page class="q-pa-md">
    <div class="row q-mb-md justify-between items-center">
      <h4 class="q-my-none">Словарь</h4>
      <q-btn color="primary" label="Добавить слово" @click="showAddDialog = true" icon="add" />
    </div>

    <q-input
      v-model="searchQuery"
      outlined
      label="Поиск по слову или переводу"
      class="q-mb-md"
      clearable
      debounce="300"
    >
      <template v-slot:prepend>
        <q-icon name="search" />
      </template>
    </q-input>

    <q-table
      :rows="filteredWords"
      :columns="columns"
      row-key="wordId"
      :loading="loading"
      :rows-per-page-options="[10, 25, 50, 0]"
      class="dictionary-table"
    >

      <template v-slot:body-cell-word="props">
        <q-td :props="props">
          <Token :hideAddToDictBtn="true" :token="props.row.word"/>
        </q-td>
      </template>

      <template v-slot:body-cell-example="props">
        <q-td :props="props">
          <div v-if="props.row.example && props.row.example.length > 0">
            <div v-for="(ex, index) in props.row.example" :key="index" class="q-mb-xs">
              {{ ex }}
            </div>
          </div>
          <span v-else class="text-grey-6">—</span>
        </q-td>
      </template>

      <template v-slot:body-cell-explanation="props">
        <q-td :props="props">
          <div v-if="props.row.explanation" class="text-caption">
            {{ props.row.explanation }}
          </div>
          <span v-else class="text-grey-6">—</span>
        </q-td>
      </template>

      <template v-slot:body-cell-nextRepeatTime="props">
        <q-td :props="props">
          {{ formatDate(props.row.nextRepeatTime) }}
        </q-td>
      </template>

      <template v-slot:body-cell-actions="props">
        <q-td :props="props">
          <q-btn
            flat
            dense
            round
            icon="delete"
            color="negative"
            @click="confirmDelete(props.row)"
          >
            <q-tooltip>Удалить слово</q-tooltip>
          </q-btn>
        </q-td>
      </template>
    </q-table>

    <!-- Add Word Dialog -->
    <add-word-dialog
      v-model="showAddDialog"
      @word-added="loadWords"
    />
  </q-page>
</template>

<script>
import axios from 'axios';
import AddWordDialog from 'components/AddWordDialog.vue';
import Token from "components/Token.vue";

export default {
  name: 'DictionaryPage',

  components: {
    Token,
    AddWordDialog
  },

  data() {
    return {
      words: [],
      searchQuery: '',
      loading: false,
      showAddDialog: false,
      columns: [
        {
          name: 'word',
          required: true,
          label: 'Слово',
          align: 'left',
          field: 'word',
          sortable: true
        },
        {
          name: 'translation',
          label: 'Перевод',
          align: 'left',
          field: 'translation',
          sortable: true
        },
        {
          name: 'example',
          label: 'Примеры',
          align: 'left',
          field: 'example'
        },
        {
          name: 'explanation',
          label: 'Пояснение',
          align: 'left',
          field: 'explanation'
        },
        {
          name: 'repeatIndex',
          label: 'Индекс повторения',
          align: 'center',
          field: 'repeatIndex',
          sortable: true
        },
        {
          name: 'nextRepeatTime',
          label: 'Следующая дата повторения',
          align: 'left',
          field: 'nextRepeatTime',
          sortable: true,
          sort: (a, b) => new Date(b) - new Date(a)
        },
        {
          name: 'actions',
          label: 'Действия',
          align: 'center',
          field: 'actions'
        }
      ]
    };
  },

  computed: {
    filteredWords() {
      if (!this.searchQuery) {
        return this.words;
      }

      const query = this.searchQuery.toLowerCase();
      return this.words.filter(word => {
        return word.word.toLowerCase().includes(query) ||
               word.translation.toLowerCase().includes(query);
      });
    }
  },

  mounted() {
    this.loadWords();
  },

  methods: {
    async loadWords() {
      this.loading = true;
      try {
        const response = await axios.get('http://localhost:5000/getWords');
        this.words = response.data.sort((a, b) =>
          new Date(b.nextRepeatTime) - new Date(a.nextRepeatTime)
        );
      } catch (error) {
        console.error('Error loading words:', error);
        this.$q.notify({
          type: 'negative',
          message: 'Ошибка загрузки словаря'
        });
      } finally {
        this.loading = false;
      }
    },

    formatDate(dateString) {
      if (!dateString) return '—';
      const date = new Date(dateString);
      return date.toLocaleDateString('ru-RU', {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit'
      });
    },

    confirmDelete(word) {
      this.$q.dialog({
        title: 'Подтверждение удаления',
        message: `Вы действительно хотите удалить слово "${word.word}"?`,
        cancel: {
          label: 'Отмена',
          flat: true,
          color: 'grey-7'
        },
        ok: {
          label: 'Удалить',
          flat: true,
          color: 'negative'
        },
        persistent: true
      }).onOk(() => {
        this.deleteWord(word.wordId);
      });
    },

    async deleteWord(wordId) {
      try {
        const response = await axios.delete(`http://localhost:5000/deleteWord/${wordId}`);

        if (response.data.success) {
          this.$q.notify({
            type: 'positive',
            message: 'Слово успешно удалено'
          });
          this.loadWords();
        } else {
          this.$q.notify({
            type: 'negative',
            message: response.data.error || 'Ошибка при удалении слова'
          });
        }
      } catch (error) {
        console.error('Error deleting word:', error);
        const errorMessage = error.response?.data?.error || 'Ошибка при удалении слова';
        this.$q.notify({
          type: 'negative',
          message: errorMessage
        });
      }
    }
  }
};
</script>

<style scoped>
.dictionary-table {
  max-height: 70vh;
}
</style>
