<script setup>
defineProps({ profile: Object });
</script>

<template>
  <section id="kontak" class="section contact">
    <div class="container">
      <h2>Mari <span>Terhubung</span></h2>
      <p class="muted">
        Terbuka untuk kolaborasi, peluang kerja, dan diskusi seputar teknologi maupun komunikasi organisasi.
      </p>
      <div class="btns">
        <a class="btn primary" :href="`mailto:${profile.email}`">Kirim Email</a>
        <a class="btn" :href="`tel:${profile.phoneLink}`">{{ profile.phone }}</a>
      </div>
      <p class="muted location">{{ profile.location }}</p>
    </div>
  </section>
</template>

<style scoped>
.contact { text-align: center; }
.contact p { margin-bottom: 1.5rem; }
.btns { display: flex; gap: 0.75rem; justify-content: center; flex-wrap: wrap; }
.location { margin-top: 1.5rem; font-size: 0.9rem; }
</style>
