<script setup>
import NavBar from "./components/NavBar.vue";
import HeroSection from "./components/HeroSection.vue";
import ExperienceSection from "./components/ExperienceSection.vue";
import SkillsSection from "./components/SkillsSection.vue";
import ContactSection from "./components/ContactSection.vue";
import { profile } from "./data/profile.js";
</script>

<template>
  <NavBar :name="profile.initials" />
  <main>
    <HeroSection :profile="profile" />

    <section id="tentang" class="section">
      <div class="container">
        <h2>Tentang <span>Saya</span></h2>
        <div class="grid-2">
          <div class="card">
            <h3>Profil</h3>
            <p class="muted">{{ profile.about }}</p>
          </div>
          <div class="card">
            <h3>Yang Saya Tawarkan</h3>
            <ul class="list">
              <li v-for="item in profile.offers" :key="item">{{ item }}</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <ExperienceSection :items="profile.experiences" />
    <SkillsSection :skills="profile.skills" />

    <section id="pendidikan" class="section">
      <div class="container">
        <h2>Pendidikan &amp; <span>Pencapaian</span></h2>
        <div class="grid-2">
          <div class="card">
            <h3>{{ profile.education.title }}</h3>
            <div class="meta">{{ profile.education.org }} · {{ profile.education.period }}</div>
            <p class="muted">{{ profile.education.note }}</p>
          </div>
          <div v-for="a in profile.achievements" :key="a.title" class="card">
            <h3>{{ a.title }}</h3>
            <div class="meta">{{ a.meta }}</div>
            <p class="muted">{{ a.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <ContactSection :profile="profile" />
  </main>

  <footer class="footer">
    <div class="container">
      <p>© {{ new Date().getFullYear() }} {{ profile.name }}. Dibuat dengan Vue.js.</p>
    </div>
  </footer>
</template>

<style>
:root {
  --bg: #0f1115;
  --surface: #171a21;
  --surface-2: #1e222b;
  --text: #e8eaf0;
  --muted: #9aa3b2;
  --accent: #5b8cff;
  --accent-2: #7ee0c3;
  --border: #2a2f3a;
  --radius: 14px;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.6;
}
a { color: var(--accent); text-decoration: none; }
a:hover { text-decoration: underline; }
.container { max-width: 1040px; margin: 0 auto; padding: 0 1.25rem; }
.section { padding: 5rem 0; border-top: 1px solid var(--border); }
h2 { font-size: 1.9rem; margin-bottom: 2rem; letter-spacing: -0.02em; }
h2 span { color: var(--accent); }
.muted { color: var(--muted); }
.meta { font-size: 0.85rem; color: var(--muted); margin-bottom: 0.75rem; }
.grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.25rem; }
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 1.5rem;
}
.card h3 { font-size: 1.05rem; margin-bottom: 0.25rem; }
.list { padding-left: 1.1rem; color: var(--muted); font-size: 0.93rem; margin-top: 0.5rem; }
.list li + li { margin-top: 0.35rem; }
.btn {
  padding: 0.7rem 1.3rem;
  border-radius: 10px;
  font-weight: 600;
  font-size: 0.95rem;
  border: 1px solid var(--border);
  color: var(--text);
  background: var(--surface);
  display: inline-block;
}
.btn.primary { background: var(--accent); border-color: var(--accent); color: #fff; }
.btn:hover { text-decoration: none; filter: brightness(1.1); }
.footer { border-top: 1px solid var(--border); padding: 2rem 0; text-align: center; color: var(--muted); font-size: 0.85rem; }
@media (max-width: 480px) {
  .section { padding: 4rem 0; }
}
</style>
