<script>
import AddWordDialog from './AddWordDialog.vue';

export default {
  name: "Token",
  components: {
    AddWordDialog
  },
  props: ["token", "hideAddToDictBtn"],
  data() {
    return {
      showMenu: false,
      showAddDialog: false
    }
  },
  computed: {
    link() {
      let tokenClean = this.token.replace(",", "").toLowerCase().trim().replace(".", "");
      return 'https://context.reverso.net/%D0%BF%D0%B5%D1%80%D0%B5%D0%B2%D0%BE%D0%B4/%D0%B0%D0%BD%D0%B3%D0%BB%D0%B8%D0%B9%D1%81%D0%BA%D0%B8%D0%B9-%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9/' + tokenClean;
    },
    cleanToken() {
      return this.token.replace(/[,.\!\?;:]/g, "").toLowerCase().trim();
    }
  },
  methods: {
    openAddDialog() {
      this.showAddDialog = true;
      this.showMenu = false;
    }
  }
}
</script>

<template>
 <div
   style="display: inline" class="word-token"
    >
      {{token}}

      <q-menu v-model="showMenu">
        <q-list style="min-width: 100px">
          <q-item clickable v-close-popup>
            <q-item-section ><a target="_blank" class="word-token" :href=link>Перевод</a></q-item-section>
          </q-item>
          <q-item clickable @click="openAddDialog" v-if="!hideAddToDictBtn">
            <q-item-section>Добавить в словарь</q-item-section>
          </q-item>
        </q-list>
      </q-menu>

      <add-word-dialog
        v-model="showAddDialog"
        :initial-word="cleanToken"
      />
    </div>
</template>

<style scoped>
.word-token {
  color: black;
  text-decoration: none;
}

.word-token:hover {
  cursor: pointer;
  text-decoration: underline;
}
</style>
