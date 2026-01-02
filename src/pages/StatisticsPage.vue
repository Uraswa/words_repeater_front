<template>
  <q-page class="q-pa-md">
    <h4 class="q-my-md">Статистика обучения</h4>

    <div v-if="loading" class="flex flex-center" style="min-height: 400px;">
      <q-spinner-gears size="50px" color="primary"/>
    </div>

    <div v-else>
      <!-- Summary Cards -->
      <div class="row q-col-gutter-md q-mb-lg">
        <div class="col-12 col-sm-6 col-md-3">
          <q-card class="stat-card">
            <q-card-section>
              <div class="text-h6 text-grey-7">Всего повторений</div>
              <div class="text-h3 text-primary q-mt-sm">{{ stats.totalRepetitions }}</div>
            </q-card-section>
          </q-card>
        </div>

        <div class="col-12 col-sm-6 col-md-3">
          <q-card class="stat-card">
            <q-card-section>
              <div class="text-h6 text-grey-7">Уникальных слов</div>
              <div class="text-h3 text-secondary q-mt-sm">{{ stats.uniqueWords }}</div>
            </q-card-section>
          </q-card>
        </div>

        <div class="col-12 col-sm-6 col-md-3">
          <q-card class="stat-card">
            <q-card-section>
              <div class="text-h6 text-grey-7">Текущая серия</div>
              <div class="text-h3 text-orange q-mt-sm">
                {{ stats.currentStreak }}
                <q-icon name="local_fire_department" size="32px" class="q-ml-xs"/>
              </div>
              <div class="text-caption text-grey-6">дней подряд</div>
            </q-card-section>
          </q-card>
        </div>

        <div class="col-12 col-sm-6 col-md-3">
          <q-card class="stat-card">
            <q-card-section>
              <div class="text-h6 text-grey-7">Среднее в день</div>
              <div class="text-h3 text-green q-mt-sm">{{ stats.averagePerDay }}</div>
              <div class="text-caption text-grey-6">за последние 30 дней</div>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <!-- Activity Chart -->
      <q-card class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 q-mb-md">Активность за последние 30 дней</div>
          <div class="activity-chart">
            <div
              v-for="day in activityChartData"
              :key="day.date"
              class="activity-bar-container"
            >
              <q-tooltip>
                {{ formatDate(day.date) }}: {{ day.count }} повторений
              </q-tooltip>
              <div
                class="activity-bar"
                :style="{
                  height: `${getBarHeight(day.count)}%`,
                  backgroundColor: getBarColor(day.count)
                }"
              ></div>
              <div class="activity-label">{{ formatDayMonth(day.date) }}</div>
            </div>
          </div>
        </q-card-section>
      </q-card>

      <!-- Upcoming Repetitions Timeline -->
      <q-card class="q-mb-lg">
        <q-card-section>
          <div class="text-h6 q-mb-md">Запланированные повторения на 30 дней вперед</div>

          <div v-if="stats.upcomingRepetitions && stats.upcomingRepetitions.length > 0" class="timeline">
            <q-timeline color="primary">
              <q-timeline-entry
                v-for="day in stats.upcomingRepetitions"
                :key="day.date"
                :title="formatTimelineDate(day.date)"
                :subtitle="`${day.count} ${getWordDeclension(day.count)}`"
                :icon="isToday(day.date) ? 'today' : 'event'"
                :color="getTimelineColor(day.date, day.count)"
              >
                <div class="timeline-content">
                  <q-chip
                    v-for="word in day.words.slice(0, 5)"
                    :key="word"
                    size="sm"
                    color="primary"
                    text-color="white"
                    class="q-mr-xs q-mb-xs"
                  >
                    {{ word }}
                  </q-chip>
                  <q-chip
                    v-if="day.words.length > 5"
                    size="sm"
                    color="grey-6"
                    text-color="white"
                    clickable
                    @click="showAllWords(day)"
                  >
                    +{{ day.words.length - 5 }} еще
                  </q-chip>
                </div>
              </q-timeline-entry>
            </q-timeline>
          </div>

          <div v-else class="text-center text-grey-6 q-pa-md">
            Нет запланированных повторений на ближайшие 30 дней
          </div>
        </q-card-section>
      </q-card>

      <div class="row q-col-gutter-md">
        <!-- Top Words -->
        <div class="col-12 col-md-6">
          <q-card>
            <q-card-section>
              <div class="text-h6 q-mb-md">Топ-10 повторяемых слов</div>
              <q-list separator>
                <q-item v-for="(word, index) in stats.topWords" :key="index">
                  <q-item-section avatar>
                    <q-avatar :color="getTopWordColor(index)" text-color="white">
                      {{ index + 1 }}
                    </q-avatar>
                  </q-item-section>
                  <q-item-section>
                    <q-item-label class="text-weight-medium">{{ word.word }}</q-item-label>
                    <q-item-label caption>{{ word.translation }}</q-item-label>
                  </q-item-section>
                  <q-item-section side>
                    <q-badge color="primary" :label="word.repetitions" />
                  </q-item-section>
                </q-item>
              </q-list>
            </q-card-section>
          </q-card>
        </div>

        <!-- Index Distribution -->
        <div class="col-12 col-md-6">
          <q-card>
            <q-card-section>
              <div class="text-h6 q-mb-md">Распределение по индексам повторения</div>
              <div class="index-chart">
                <div
                  v-for="item in stats.indexDistribution"
                  :key="item.index"
                  class="index-row"
                >
                  <div class="index-label">
                    Индекс {{ item.index }}
                    <span class="text-caption text-grey-6">({{ getIndexDescription(item.index) }})</span>
                  </div>
                  <div class="index-bar-container">
                    <div
                      class="index-bar"
                      :style="{
                        width: `${getIndexBarWidth(item.count)}%`,
                        backgroundColor: getIndexColor(item.index)
                      }"
                    >
                      <span class="index-count">{{ item.count }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </q-card-section>
          </q-card>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script>
import axios from 'axios';

export default {
  name: 'StatisticsPage',

  data() {
    return {
      loading: false,
      stats: {
        totalRepetitions: 0,
        repetitionsByDay: [],
        topWords: [],
        indexDistribution: [],
        currentStreak: 0,
        uniqueWords: 0,
        averagePerDay: 0,
        upcomingRepetitions: []
      }
    };
  },

  computed: {
    activityChartData() {
      // Fill in missing days with zero counts for the last 30 days
      const days = [];
      const today = new Date();
      const dataMap = new Map(
        this.stats.repetitionsByDay.map(item => [item.date, item.count])
      );

      for (let i = 29; i >= 0; i--) {
        const date = new Date(today);
        date.setDate(date.getDate() - i);
        const dateStr = date.toISOString().split('T')[0];
        days.push({
          date: dateStr,
          count: dataMap.get(dateStr) || 0
        });
      }

      return days;
    },

    maxActivityCount() {
      return Math.max(...this.activityChartData.map(d => d.count), 1);
    },

    maxIndexCount() {
      return Math.max(...this.stats.indexDistribution.map(d => d.count), 1);
    }
  },

  mounted() {
    this.loadStatistics();
  },

  methods: {
    async loadStatistics() {
      this.loading = true;
      try {
        const response = await axios.get('http://localhost:5000/getStatistics');
        this.stats = response.data;
      } catch (error) {
        console.error('Error loading statistics:', error);
        this.$q.notify({
          type: 'negative',
          message: 'Ошибка загрузки статистики'
        });
      } finally {
        this.loading = false;
      }
    },

    getBarHeight(count) {
      if (this.maxActivityCount === 0) return 0;
      return Math.max((count / this.maxActivityCount) * 100, 5);
    },

    getBarColor(count) {
      if (count === 0) return '#e0e0e0';
      if (count < 5) return '#81c784';
      if (count < 10) return '#66bb6a';
      if (count < 20) return '#4caf50';
      return '#388e3c';
    },

    getIndexBarWidth(count) {
      if (this.maxIndexCount === 0) return 0;
      return Math.max((count / this.maxIndexCount) * 100, 10);
    },

    getIndexColor(index) {
      const colors = ['#f44336', '#ff9800', '#ffc107', '#8bc34a', '#4caf50', '#2196f3', '#9c27b0'];
      return colors[Math.min(index, colors.length - 1)];
    },

    getIndexDescription(index) {
      const descriptions = {
        0: 'новое слово',
        1: '1 день',
        2: '2 дня',
        3: '3 дня',
        4: '7 дней',
        5: '14 дней',
        6: '14+ дней'
      };
      return descriptions[index] || '14+ дней';
    },

    getTopWordColor(index) {
      if (index === 0) return 'amber';
      if (index === 1) return 'grey-6';
      if (index === 2) return 'orange-8';
      return 'primary';
    },

    formatDate(dateStr) {
      const date = new Date(dateStr);
      return date.toLocaleDateString('ru-RU', {
        day: '2-digit',
        month: 'long',
        year: 'numeric'
      });
    },

    formatDayMonth(dateStr) {
      const date = new Date(dateStr);
      return date.toLocaleDateString('ru-RU', {
        day: '2-digit',
        month: '2-digit'
      });
    },

    formatTimelineDate(dateStr) {
      const date = new Date(dateStr);
      const today = new Date();
      const tomorrow = new Date(today);
      tomorrow.setDate(tomorrow.getDate() + 1);

      const dateOnly = new Date(date.getFullYear(), date.getMonth(), date.getDate());
      const todayOnly = new Date(today.getFullYear(), today.getMonth(), today.getDate());
      const tomorrowOnly = new Date(tomorrow.getFullYear(), tomorrow.getMonth(), tomorrow.getDate());

      if (dateOnly.getTime() === todayOnly.getTime()) {
        return 'Сегодня';
      } else if (dateOnly.getTime() === tomorrowOnly.getTime()) {
        return 'Завтра';
      } else {
        return date.toLocaleDateString('ru-RU', {
          day: 'numeric',
          month: 'long',
          weekday: 'short'
        });
      }
    },

    isToday(dateStr) {
      const date = new Date(dateStr);
      const today = new Date();
      return date.toDateString() === today.toDateString();
    },

    getTimelineColor(dateStr, count) {
      const date = new Date(dateStr);
      const today = new Date();

      if (date.toDateString() === today.toDateString()) {
        return 'orange';
      }

      if (count > 10) {
        return 'red';
      } else if (count > 5) {
        return 'amber';
      } else {
        return 'primary';
      }
    },

    getWordDeclension(count) {
      const lastDigit = count % 10;
      const lastTwoDigits = count % 100;

      if (lastTwoDigits >= 11 && lastTwoDigits <= 14) {
        return 'слов';
      }

      if (lastDigit === 1) {
        return 'слово';
      } else if (lastDigit >= 2 && lastDigit <= 4) {
        return 'слова';
      } else {
        return 'слов';
      }
    },

    showAllWords(day) {
      this.$q.dialog({
        title: `Слова на ${this.formatTimelineDate(day.date)}`,
        message: day.words.join(', '),
        fullWidth: true,
        ok: {
          label: 'Закрыть',
          flat: true,
          color: 'primary'
        }
      });
    }
  }
};
</script>

<style scoped>
.stat-card {
  height: 100%;
}

.timeline {
  max-height: 600px;
  overflow-y: auto;
}

.timeline-content {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}

.activity-chart {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  height: 200px;
  gap: 2px;
  padding: 10px 0;
}

.activity-bar-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  height: 100%;
  cursor: pointer;
}

.activity-bar {
  width: 100%;
  min-height: 3px;
  border-radius: 2px;
  transition: opacity 0.2s;
}

.activity-bar-container:hover .activity-bar {
  opacity: 0.7;
}

.activity-label {
  font-size: 10px;
  color: #757575;
  margin-top: 5px;
  writing-mode: horizontal-tb;
  transform: rotate(-45deg);
  transform-origin: center;
  white-space: nowrap;
}

.index-chart {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.index-row {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.index-label {
  font-size: 14px;
  font-weight: 500;
}

.index-bar-container {
  width: 100%;
  position: relative;
}

.index-bar {
  height: 32px;
  border-radius: 4px;
  display: flex;
  align-items: center;
  padding: 0 10px;
  transition: width 0.3s ease;
  min-width: 40px;
}

.index-count {
  color: white;
  font-weight: bold;
  font-size: 14px;
}
</style>
