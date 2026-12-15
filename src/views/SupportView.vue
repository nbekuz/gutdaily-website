<template>
  <div class="support-page">
    <div class="shell">
      <div class="support-page__intro">
        <h1>Support</h1>
        <p class="meta">
          Write from the email on your GutDaily account if you need help, a copy of your data, or
          help deleting the account.
        </p>
      </div>

      <div class="support-card">
        <h2 class="section__title" style="font-size: 1.35rem">Contact</h2>
        <a class="email" href="mailto:support@gutdaily.app">support@gutdaily.app</a>
        <p class="section__lede" style="max-width: none">
          Typical requests: account access, data export, account deletion, and product questions.
          We aim to reply as soon as we can.
        </p>
        <div class="hero__actions" style="margin-top: 1.5rem">
          <RouterLink class="button button--primary" to="/privacy">Privacy Policy</RouterLink>
          <RouterLink
            class="button button--ghost"
            style="color: var(--primary-dark); border-color: var(--line)"
            to="/terms"
          >
            Terms of Service
          </RouterLink>
        </div>
      </div>
    </div>
  </div>
</template>
