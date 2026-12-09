<script setup>
defineProps({ items: Array });
</script>

<template>
  <section id="pengalaman" class="section">
    <div class="container">
      <h2>Riwayat <span>Pengalaman</span></h2>
      <div class="timeline">
        <div v-for="(item, i) in items" :key="i" class="tl-item">
          <h3>{{ item.title }}</h3>
          <div class="org">{{ item.org }}</div>
          <div class="date">{{ item.period }} · {{ item.place }}</div>
          <ul>
            <li v-for="(p, j) in item.points" :key="j">{{ p }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.timeline { position: relative; padding-left: 1.5rem; }
.timeline::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 2px;
  background: var(--border);
}
.tl-item { position: relative; margin-bottom: 2rem; }
.tl-item::before {
  content: "";
  position: absolute;
  left: -1.9rem;
  top: 0.45rem;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--accent);
  border: 3px solid var(--bg);
}
h3 { font-size: 1.05rem; }
.org { color: var(--accent-2); font-size: 0.92rem; }
.date { font-size: 0.82rem; color: var(--muted); margin: 0.25rem 0 0.6rem; }
ul { padding-left: 1.1rem; color: var(--muted); font-size: 0.93rem; }
li + li { margin-top: 0.3rem; }
</style>
