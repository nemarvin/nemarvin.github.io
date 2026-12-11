---
layout: page
title: "CV"
---

<!-- CV: coordinated academic portfolio styling. -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;600;700&display=swap');

html:has(.cv-page) body,
body:has(.cv-page) > article,
body:has(.cv-page) > article > header {
  background: #f4efe4 !important;
}
body:has(.cv-page) > article > header,
body:has(.cv-page) > article > header h1 {
  text-align: left !important;
  text-align-last: left !important;
}
body:has(.cv-page) > article > header h1,
body:has(.cv-page) > article > header h1 a {
  color: #332f2b !important;
  font-family: Roboto, "Helvetica Neue", Arial, sans-serif !important;
  font-size: clamp(1.5rem, 3vw, 1.8rem) !important;
  font-weight: 700 !important;
  line-height: 1.25;
  letter-spacing: normal;
}
.cv-page {
  --ink: #332f2b;
  --accent: #802e30;
  --rule: #d6c9b8;
  --surface: #faf6ed;
  box-sizing: border-box;
  max-width: 70rem;
  margin: 0 auto;
  padding: 0 0 1rem;
  color: var(--ink);
  font: 400 18px/1.68 Roboto, "Helvetica Neue", Arial, sans-serif;
  text-align: left !important;
  text-align-last: auto !important;
}
.cv-page *, .cv-page *::before, .cv-page *::after { box-sizing: border-box; }
.cv-page::before {
  content: "";
  display: block;
  width: 72px;
  height: 2px;
  margin: 0 0 1.5rem;
  background: var(--accent);
}
.cv-page .cv-panel {
  padding: clamp(1.1rem, 3vw, 1.8rem);
  border: 1px solid var(--rule);
  border-radius: 4px;
  background: var(--surface);
  box-shadow: 0 3px 12px rgba(59, 43, 28, .045);
}
.cv-page .cv-panel h2 {
  margin: 0 0 .9rem;
  padding: 0;
  border: 0;
  color: var(--ink);
  font: 700 clamp(1.2rem, 2.5vw, 1.45rem)/1.3 Roboto, "Helvetica Neue", Arial, sans-serif;
  text-align: left !important;
  text-align-last: auto !important;
}
.cv-page .cv-link, .cv-page .cv-link:visited {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  max-width: 100%;
  padding: .65rem .9rem;
  border: 1px solid var(--rule);
  border-radius: 3px;
  color: var(--accent) !important;
  font: 500 1rem/1.45 Roboto, "Helvetica Neue", Arial, sans-serif;
  text-decoration: none;
  text-align: left !important;
}
.cv-page .cv-link:hover {
  color: #4f1717 !important;
  border-color: #b9a28e;
  background: #f0e6d7;
  text-decoration: underline;
}
.cv-page .cv-link:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}
.cv-page .cv-interlude {
  width: min(75%, 360px);
  margin: 3rem auto 1.2rem;
  padding: .5rem;
  border: 1px solid var(--rule);
  background: var(--surface);
}
.cv-page .cv-interlude img { display: block; width: 100%; height: auto; margin: 0; }
@media (max-width: 540px) {
  .cv-page { font-size: 17px; line-height: 1.6; }
  .cv-page .cv-interlude { width: 85%; }
}
</style>

<div class="cv-page">
  <section class="cv-panel" aria-labelledby="cv-heading">
    <h2 id="cv-heading">Curriculum Vitae</h2>
    <a class="cv-link" href="https://docs.google.com/document/d/10En4En17DeJadPC6YplzNeQgRdE76q0k/preview">View full CV <span aria-hidden="true">↗</span></a>
  </section>

  <div class="cv-interlude">
    <img src="{{ site.baseurl }}/arles.gif" alt="" loading="lazy">
  </div>
</div>
