<script setup>
import { ref, computed } from "vue";

const props = defineProps({ skills: Array });
const filter = ref("all");
const filters = [
  { key: "all", label: "Semua" },
  { key: "tech", label: "Teknis" },
  { key: "soft", label: "Soft Skill" },
];
const visible = computed(() =>
  filter.value === "all" ? props.skills : props.skills.filter((s) => s.category === filter.value)
);
</script>

<template>
  <section id="keahlian" class="section">
    <div class="container">
      <h2>Area <span>Keahlian</span></h2>
      <div class="filters">
        <button
          v-for="f in filters"
          :key="f.key"
          :class="['filter-btn', { active: filter === f.key }]"
          @click="filter = f.key"
        >
          {{ f.label }}
        </button>
      </div>
      <TransitionGroup name="fade" tag="div" class="tags">
        <span v-for="s in visible" :key="s.name" class="tag">{{ s.name }}</span>
      </TransitionGroup>
    </div>
  </section>
</template>

<style scoped>
.filters { display: flex; gap: 0.5rem; margin-bottom: 1.5rem; flex-wrap: wrap; }
.filter-btn {
  background: transparent;
  color: var(--muted);
  border: 1px solid var(--border);
  padding: 0.4rem 0.9rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.85rem;
}
.filter-btn.active { color: var(--text); border-color: var(--accent); }
.tags { display: flex; flex-wrap: wrap; gap: 0.6rem; }
.tag {
  padding: 0.45rem 0.9rem;
  border-radius: 999px;
  font-size: 0.9rem;
  background: var(--surface-2);
  border: 1px solid var(--border);
  transition: border-color 0.2s, transform 0.2s;
}
.tag:hover { border-color: var(--accent); transform: translateY(-2px); }
.fade-enter-active, .fade-leave-active { transition: opacity 0.25s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
