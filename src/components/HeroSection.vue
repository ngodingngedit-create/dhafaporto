<script setup>
defineProps({ profile: Object });
</script>

<template>
  <header id="top" class="hero">
    <div class="container hero-grid">
      <div>
        <span class="badge">Terbuka untuk peluang baru</span>
        <h1>Halo, saya <span class="accent">{{ profile.name }}</span></h1>
        <p class="role">{{ profile.role }}</p>
        <p class="muted intro">{{ profile.intro }}</p>
        <div class="btns">
          <a class="btn primary" href="#kontak">Hubungi Saya</a>
          <a class="btn" href="#pengalaman">Lihat Pengalaman</a>
        </div>
      </div>
      <div class="avatar">{{ profile.initials }}</div>
    </div>
  </header>
</template>

<style scoped>
.hero { padding: 6rem 0 5rem; }
.hero-grid { display: grid; grid-template-columns: 1fr auto; gap: 2rem; align-items: center; }
.badge {
  display: inline-block;
  font-size: 0.8rem;
  padding: 0.35rem 0.75rem;
  border: 1px solid var(--border);
  border-radius: 999px;
  color: var(--accent-2);
  margin-bottom: 1.25rem;
}
h1 { font-size: clamp(2.2rem, 5vw, 3.4rem); line-height: 1.1; letter-spacing: -0.03em; }
.accent { color: var(--accent); }
.role { font-size: 1.15rem; color: var(--muted); margin: 0.75rem 0 1.5rem; }
.intro { max-width: 560px; margin-bottom: 2rem; }
.btns { display: flex; gap: 0.75rem; flex-wrap: wrap; }
.avatar {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 4rem;
  font-weight: 800;
  color: #0f1115;
}
@media (max-width: 760px) {
  .hero-grid { grid-template-columns: 1fr; text-align: center; }
  .btns { justify-content: center; }
  .intro { margin-left: auto; margin-right: auto; }
  .avatar { margin: 0 auto; width: 160px; height: 160px; font-size: 3rem; }
}
</style>
