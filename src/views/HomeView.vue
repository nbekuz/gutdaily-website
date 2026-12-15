<template>
  <section class="hero" aria-label="GutDaily">
    <div class="hero__media" aria-hidden="true">
      <img src="/hero.png" alt="" />
    </div>
    <div class="hero__content">
      <p class="hero__brand">GutDaily</p>
      <h1 class="hero__headline">Understand your gut daily</h1>
      <p class="hero__lede">
        Track digestion, spot patterns, and keep a calm personal diary — one log at a time.
      </p>
      <div class="hero__actions">
        <RouterLink class="button button--light" to="/support">Get support</RouterLink>
        <RouterLink class="button button--ghost" to="/privacy">Privacy Policy</RouterLink>
      </div>
    </div>
  </section>

  <section class="section">
    <div class="shell">
      <h2 class="section__title">A quiet place for gut notes</h2>
      <p class="section__lede">
        GutDaily is a personal digestion diary — not a medical product. Log bowel movements,
        food and drink, and daily factors, then review patterns over time.
      </p>
      <div class="feature-row">
        <article class="feature">
          <h3>Daily logging</h3>
          <p>Capture bowel movements, meals, drinks, and factors in a calm, private diary.</p>
        </article>
        <article class="feature">
          <h3>Pattern reports</h3>
          <p>
            Optional AI period reports describe patterns in what you logged. They do not diagnose
            or treat.
          </p>
        </article>
        <article class="feature">
          <h3>Your data, your control</h3>
          <p>
            Sign in to sync securely. Request a copy or delete your account anytime — see Privacy
            and Support.
          </p>
        </article>
      </div>
    </div>
  </section>
</template>
