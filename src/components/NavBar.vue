<script setup>
import { ref, onMounted, onUnmounted } from "vue";

defineProps({ name: String });

const links = [
  { href: "#tentang", label: "Tentang" },
  { href: "#pengalaman", label: "Pengalaman" },
  { href: "#keahlian", label: "Keahlian" },
  { href: "#pendidikan", label: "Pendidikan" },
  { href: "#kontak", label: "Kontak" },
];

const scrolled = ref(false);
const onScroll = () => (scrolled.value = window.scrollY > 20);
onMounted(() => window.addEventListener("scroll", onScroll));
onUnmounted(() => window.removeEventListener("scroll", onScroll));
</script>

<template>
  <nav :class="['navbar', { scrolled }]">
    <div class="container nav-inner">
      <a href="#top" class="logo">{{ name }}.</a>
      <ul>
        <li v-for="l in links" :key="l.href">
          <a :href="l.href">{{ l.label }}</a>
        </li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(15, 17, 21, 0.85);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border);
}
.nav-inner { display: flex; justify-content: space-between; align-items: center; height: 60px; }
.logo { font-weight: 700; color: var(--text); }
ul { display: flex; gap: 1.25rem; list-style: none; }
ul a { color: var(--muted); font-size: 0.9rem; }
ul a:hover { color: var(--text); text-decoration: none; }
@media (max-width: 480px) {
  ul { gap: 0.8rem; }
  ul a { font-size: 0.8rem; }
  li:nth-child(n + 4) { display: none; }
}
</style>
