<script setup>
defineProps({
  scrolled: { type: Boolean, default: false },
})
</script>

<template>
  <header class="site-header" :class="{ 'is-scrolled': scrolled }">
    <div class="shell site-header__inner">
      <RouterLink class="brand" to="/">
        <img src="/logo.png" alt="" width="36" height="36" />
        <span>GutDaily</span>
      </RouterLink>
      <nav class="nav" aria-label="Primary">
        <RouterLink to="/privacy">Privacy</RouterLink>
        <RouterLink to="/terms">Terms</RouterLink>
        <RouterLink to="/support">Support</RouterLink>
      </nav>
    </div>
  </header>
</template>
