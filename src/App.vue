<template>
  <div class="app-shell">
    <aside class="sidebar card">
      <div class="brand-row">
        <div>
          <h1>小记账</h1>
          <p>轻量、直接、够用。记录每天花销，自动统计周 / 月 / 年支出。</p>
        </div>
        <span class="pill">Vue 3</span>
      </div>

      <div class="form-grid">
        <label class="field">
          <span>日期</span>
          <input v-model="form.date" type="date" />
        </label>

        <label class="field">
          <span>金额</span>
          <input
            v-model="form.amount"
            type="number"
            inputmode="decimal"
            placeholder="输入支出金额"
            @keydown.enter="addExpense"
          />
        </label>

        <label class="field">
          <span>分类</span>
          <input
            v-model="form.category"
            type="text"
            placeholder="如：餐饮、交通、购物"
            @keydown.enter="addExpense"
          />
        </label>

        <label class="field">
          <span>备注</span>
          <input
            v-model="form.note"
            type="text"
            placeholder="可选，例如：午饭、打车"
            @keydown.enter="addExpense"
          />
        </label>

        <button class="primary-btn" @click="addExpense">添加记录</button>
      </div>

      <div class="quick-hint">
        <span>数据保存在当前浏览器</span>
        <span>刷新页面也不会丢失</span>
      </div>
    </aside>

    <main class="main-content">
      <section class="stats-grid">
        <article class="card stat-card">
          <span>今日支出</span>
          <strong>{{ formatCurrency(todayTotal) }}</strong>
        </article>
        <article class="card stat-card">
          <span>本周支出</span>
          <strong>{{ formatCurrency(weekTotal) }}</strong>
        </article>
        <article class="card stat-card">
          <span>本月支出</span>
          <strong>{{ formatCurrency(monthTotal) }}</strong>
        </article>
        <article class="card stat-card">
          <span>本年支出</span>
          <strong>{{ formatCurrency(yearTotal) }}</strong>
        </article>
      </section>

      <section class="card panel">
        <div class="toolbar">
          <div class="tabs">
            <button
              v-for="tab in tabs"
              :key="tab"
              class="tab-btn"
              :class="{ active: activeTab === tab }"
              @click="activeTab = tab"
            >
              {{ tab }}
            </button>
          </div>

          <button v-if="sortedItems.length" class="ghost-btn" @click="clearAll">
            清空全部
          </button>
        </div>

        <div v-if="activeTab === '记录'" class="content-area">
          <div v-if="sortedItems.length === 0" class="empty-state">
            还没有记账记录，先添加一条试试。
          </div>
          <div v-else class="record-list">
            <article
              v-for="item in sortedItems"
              :key="item.id"
              class="record-item"
            >
              <div class="record-main">
                <div class="record-top">
                  <strong>{{ item.category }}</strong>
                  <span class="amount">{{ formatCurrency(item.amount) }}</span>
                </div>
                <div class="record-meta">
                  <span>{{ formatDate(item.date) }}</span>
                  <span v-if="item.note">· {{ item.note }}</span>
                </div>
              </div>
              <button class="delete-btn" @click="removeExpense(item.id)">
                删除
              </button>
            </article>
          </div>
        </div>

        <div v-else-if="activeTab === '周统计'" class="content-area">
          <div v-if="weeklySummary.length === 0" class="empty-state">
            暂无周统计数据。
          </div>
          <div v-else class="summary-list">
            <article
              v-for="[key, value] in weeklySummary"
              :key="key"
              class="summary-item"
            >
              <span>{{ key }}</span>
              <strong>{{ formatCurrency(value) }}</strong>
            </article>
          </div>
        </div>

        <div v-else-if="activeTab === '月统计'" class="content-area">
          <div v-if="monthlySummary.length === 0" class="empty-state">
            暂无月统计数据。
          </div>
          <div v-else class="summary-list">
            <article
              v-for="[key, value] in monthlySummary"
              :key="key"
              class="summary-item"
            >
              <span>{{ key }}</span>
              <strong>{{ formatCurrency(value) }}</strong>
            </article>
          </div>
        </div>

        <div v-else-if="activeTab === '年统计'" class="content-area">
          <div v-if="yearlySummary.length === 0" class="empty-state">
            暂无年统计数据。
          </div>
          <div v-else class="summary-list">
            <article
              v-for="[key, value] in yearlySummary"
              :key="key"
              class="summary-item"
            >
              <span>{{ key }}</span>
              <strong>{{ formatCurrency(value) }}</strong>
            </article>
          </div>
        </div>

        <div v-else class="content-area">
          <div v-if="categorySummary.length === 0" class="empty-state">
            暂无分类统计数据。
          </div>
          <div v-else class="summary-list">
            <article
              v-for="[key, value] in categorySummary"
              :key="key"
              class="summary-item"
            >
              <span>{{ key }}</span>
              <strong>{{ formatCurrency(value) }}</strong>
            </article>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { computed, reactive, ref, watch } from "vue";

const STORAGE_KEY = "mini-expense-tracker-vite-v1";
const tabs = ["记录", "周统计", "月统计", "年统计", "分类"];
const activeTab = ref("记录");

function todayStr() {
  const now = new Date();
  const y = now.getFullYear();
  const m = String(now.getMonth() + 1).padStart(2, "0");
  const d = String(now.getDate()).padStart(2, "0");
  return `${y}-${m}-${d}`;
}

function formatCurrency(value) {
  return new window.window.Intl.NumberFormat("zh-CN", {
    style: "currency",
    currency: "CNY",
    maximumFractionDigits: 2,
  }).format(Number(value || 0));
}

function formatDate(dateStr) {
  const d = new Date(`${dateStr}T00:00:00`);
  if (Number.isNaN(d.getTime())) return dateStr;
  return new window.Intl.DateTimeFormat("zh-CN", {
    month: "2-digit",
    day: "2-digit",
    weekday: "short",
  }).format(d);
}

function getWeekKey(dateStr) {
  const d = new Date(`${dateStr}T00:00:00`);
  const date = new Date(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()));
  const dayNum = date.getUTCDay() || 7;
  date.setUTCDate(date.getUTCDate() + 4 - dayNum);
  const yearStart = new Date(Date.UTC(date.getUTCFullYear(), 0, 1));
  const weekNo = Math.ceil(((date - yearStart) / 86400000 + 1) / 7);
  return `${date.getUTCFullYear()}-W${String(weekNo).padStart(2, "0")}`;
}

function getMonthKey(dateStr) {
  return dateStr.slice(0, 7);
}

function getYearKey(dateStr) {
  return dateStr.slice(0, 4);
}

function loadItems() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
  } catch {
    return [];
  }
}

const items = ref(loadItems());

watch(
  items,
  (value) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value));
  },
  { deep: true },
);

const form = reactive({
  date: todayStr(),
  amount: "",
  category: "餐饮",
  note: "",
});

const sortedItems = computed(() => {
  return [...items.value].sort((a, b) => {
    if (a.date !== b.date) return b.date.localeCompare(a.date);
    return b.createdAt - a.createdAt;
  });
});

const todayTotal = computed(() => {
  return items.value
    .filter((item) => item.date === todayStr())
    .reduce((sum, item) => sum + Number(item.amount), 0);
});

const weekTotal = computed(() => {
  const currentWeek = getWeekKey(todayStr());
  return items.value
    .filter((item) => getWeekKey(item.date) === currentWeek)
    .reduce((sum, item) => sum + Number(item.amount), 0);
});

const monthTotal = computed(() => {
  const currentMonth = getMonthKey(todayStr());
  return items.value
    .filter((item) => getMonthKey(item.date) === currentMonth)
    .reduce((sum, item) => sum + Number(item.amount), 0);
});

const yearTotal = computed(() => {
  const currentYear = getYearKey(todayStr());
  return items.value
    .filter((item) => getYearKey(item.date) === currentYear)
    .reduce((sum, item) => sum + Number(item.amount), 0);
});

const weeklySummary = computed(() => {
  const map = new Map();
  items.value.forEach((item) => {
    const key = getWeekKey(item.date);
    map.set(key, (map.get(key) || 0) + Number(item.amount));
  });
  return [...map.entries()]
    .sort((a, b) => b[0].localeCompare(a[0]))
    .slice(0, 16);
});

const monthlySummary = computed(() => {
  const map = new Map();
  items.value.forEach((item) => {
    const key = getMonthKey(item.date);
    map.set(key, (map.get(key) || 0) + Number(item.amount));
  });
  return [...map.entries()]
    .sort((a, b) => b[0].localeCompare(a[0]))
    .slice(0, 24);
});

const yearlySummary = computed(() => {
  const map = new Map();
  items.value.forEach((item) => {
    const key = getYearKey(item.date);
    map.set(key, (map.get(key) || 0) + Number(item.amount));
  });
  return [...map.entries()].sort((a, b) => b[0].localeCompare(a[0]));
});

const categorySummary = computed(() => {
  const map = new Map();
  items.value.forEach((item) => {
    map.set(item.category, (map.get(item.category) || 0) + Number(item.amount));
  });
  return [...map.entries()].sort((a, b) => b[1] - a[1]);
});

function addExpense() {
  const amount = Number(form.amount);
  if (!form.date || Number.isNaN(amount) || amount <= 0) return;

  items.value.unshift({
    id: crypto?.randomUUID?.() || Date.now().toString(36),
    date: form.date,
    amount,
    category: form.category?.trim() || "其他",
    note: form.note?.trim() || "",
    createdAt: Date.now(),
  });

  form.amount = "";
  form.note = "";
}

function removeExpense(id) {
  items.value = items.value.filter((item) => item.id !== id);
}

function clearAll() {
  items.value = [];
}
</script>

<style scoped>
.app-shell {
  max-width: 1180px;
  margin: 0 auto;
  padding: 24px;
  display: grid;
  grid-template-columns: 340px 1fr;
  gap: 18px;
}

.card {
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(226, 232, 240, 0.9);
  border-radius: 24px;
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
}

.sidebar {
  padding: 20px;
  height: fit-content;
  position: sticky;
  top: 24px;
}

.brand-row {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 18px;
}

.brand-row h1 {
  margin: 0;
  font-size: 30px;
  line-height: 1.1;
}

.brand-row p {
  margin: 8px 0 0;
  color: #64748b;
  font-size: 14px;
  line-height: 1.6;
}

.pill {
  flex-shrink: 0;
  height: fit-content;
  padding: 6px 10px;
  border-radius: 999px;
  background: #eef2ff;
  color: #4338ca;
  font-size: 12px;
  font-weight: 700;
}

.form-grid {
  display: grid;
  gap: 12px;
}

.field {
  display: grid;
  gap: 8px;
}

.field span {
  font-size: 14px;
  color: #334155;
}

.field input {
  width: 100%;
  padding: 12px 14px;
  border-radius: 14px;
  border: 1px solid #dbe4f0;
  background: #fff;
  outline: none;
  font-size: 14px;
  transition: 0.2s ease;
}

.field input:focus {
  border-color: #6366f1;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.12);
}

.primary-btn,
.tab-btn,
.ghost-btn,
.delete-btn {
  border: none;
  cursor: pointer;
  transition: 0.18s ease;
}

.primary-btn {
  width: 100%;
  padding: 13px 16px;
  border-radius: 16px;
  background: #111827;
  color: #fff;
  font-size: 14px;
  font-weight: 700;
}

.primary-btn:hover,
.ghost-btn:hover,
.tab-btn:hover,
.delete-btn:hover {
  transform: translateY(-1px);
}

.quick-hint {
  margin-top: 14px;
  display: grid;
  gap: 6px;
  color: #64748b;
  font-size: 13px;
}

.main-content {
  display: grid;
  gap: 18px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}

.stat-card {
  padding: 18px;
}

.stat-card span {
  display: block;
  color: #64748b;
  font-size: 13px;
  margin-bottom: 10px;
}

.stat-card strong {
  font-size: 26px;
  line-height: 1.2;
}

.panel {
  padding: 18px;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tab-btn,
.ghost-btn {
  padding: 10px 14px;
  border-radius: 14px;
  font-size: 14px;
}

.tab-btn {
  background: #f1f5f9;
  color: #334155;
}

.tab-btn.active {
  background: #111827;
  color: #fff;
}

.ghost-btn {
  background: #fff1f2;
  color: #be123c;
}

.content-area {
  min-height: 360px;
}

.record-list,
.summary-list {
  display: grid;
  gap: 10px;
}

.record-item,
.summary-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  border-radius: 18px;
  border: 1px solid #e9eef5;
  background: #fcfdff;
}

.record-main {
  flex: 1;
  min-width: 0;
}

.record-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.record-meta {
  margin-top: 6px;
  color: #64748b;
  font-size: 13px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.amount {
  font-weight: 700;
}

.delete-btn {
  padding: 9px 12px;
  border-radius: 12px;
  background: #fee2e2;
  color: #b91c1c;
  flex-shrink: 0;
}

.empty-state {
  min-height: 320px;
  display: grid;
  place-items: center;
  text-align: center;
  color: #64748b;
  border: 1px dashed #cbd5e1;
  border-radius: 18px;
  padding: 24px;
}

@media (max-width: 960px) {
  .app-shell {
    grid-template-columns: 1fr;
  }

  .sidebar {
    position: static;
  }

  .stats-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .app-shell {
    padding: 12px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .toolbar,
  .record-item,
  .summary-item,
  .record-top {
    flex-direction: column;
    align-items: stretch;
  }

  .delete-btn,
  .ghost-btn {
    width: 100%;
  }
}
</style>
