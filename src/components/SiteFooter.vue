<template>
  <footer class="site-footer">
    <div class="shell site-footer__inner">
      <p>© {{ year }} Miragate FZCO · GutDaily</p>
      <div class="footer-links">
        <RouterLink to="/privacy">Privacy Policy</RouterLink>
        <RouterLink to="/terms">Terms of Service</RouterLink>
        <RouterLink to="/support">Support</RouterLink>
        <a href="mailto:support@gutdaily.app">support@gutdaily.app</a>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>
