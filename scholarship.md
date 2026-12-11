---
layout: page
title: "Scholarship"
---

<!-- Scholarship: editorial portfolio with matching Digital Projects typography. -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600;1,700&display=swap');

html:has(.scholarship-page) body,
body:has(.scholarship-page) > article,
body:has(.scholarship-page) > article > header {
  background: #f4efe4 !important;
}
body:has(.scholarship-page) > article > header,
body:has(.scholarship-page) > article > header h1 {
  text-align: left !important;
  text-align-last: left !important;
}
body:has(.scholarship-page) > article > header h1,
body:has(.scholarship-page) > article > header h1 a {
  color: #332f2b !important;
  font-family: Roboto, "Helvetica Neue", Arial, sans-serif !important;
  font-size: clamp(1.5rem, 3vw, 1.8rem) !important;
  font-weight: 700 !important;
  line-height: 1.25;
  letter-spacing: normal;
}
.scholarship-page {
  --ink: #332f2b;
  --muted: #6e6359;
  --accent: #802e30;
  --rule: #d6c9b8;
  --surface: #faf6ed;
  --sans: Roboto, "Helvetica Neue", Arial, sans-serif;
  box-sizing: border-box;
  max-width: 70rem;
  margin: 0 auto;
  padding: 0 0 1rem;
  color: var(--ink);
  font: 400 18px/1.68 var(--sans);
  text-align: left !important;
  text-align-last: auto !important;
  overflow-wrap: anywhere;
}
.scholarship-page *, .scholarship-page *::before,
.scholarship-page *::after { box-sizing: border-box; }
.scholarship-page p, .scholarship-page li,
.scholarship-page ul, .scholarship-page summary {
  font-family: var(--sans);
  text-align: left !important;
  text-align-last: auto !important;
}
.scholarship-page a, .scholarship-page a:visited {
  color: var(--accent) !important;
  text-decoration-thickness: 1px;
  text-underline-offset: .18em;
}
.scholarship-page a:hover { color: #4f1717 !important; }
.scholarship-page a:focus-visible,
.scholarship-page summary:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}
.scholarship-page .scholarship-intro {
  margin: .5rem 0 1.5rem;
  text-align: left !important;
  color: var(--ink);
  font: 400 .95em/1.6 var(--sans);
}
.scholarship-page .scholarship-index {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: .45rem 1.2rem;
  padding: .95rem .5rem;
  margin: 0 0 2rem;
  border-block: 1px solid var(--rule);
  font: 500 .83rem/1.5 var(--sans);
}
.scholarship-page .scholarship-index a { text-decoration: none; }
.scholarship-page .scholarship-index a:hover { text-decoration: underline; }
.scholarship-page .scholarship-group {
  margin: 0 0 2.1rem;
  border: 1px solid var(--rule);
  border-radius: 4px;
  background: var(--surface);
  box-shadow: 0 3px 12px rgba(59, 43, 28, .045);
  scroll-margin-top: 1rem;
}
.scholarship-page .scholarship-group > summary {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 1.65rem;
  align-items: center;
  gap: .5rem 1rem;
  list-style: none;
  cursor: pointer;
  padding: clamp(1.1rem, 3vw, 1.8rem);
  color: var(--ink);
  border: 0;
}
.scholarship-page .scholarship-group > summary::-webkit-details-marker { display: none; }
.scholarship-page .scholarship-group > summary::marker { content: ""; }
.scholarship-page .scholarship-heading { display: block; min-width: 0; }
.scholarship-page .scholarship-title {
  display: block;
  font: 600 clamp(1.35rem, 2.8vw, 1.6rem)/1.3 var(--sans);
  letter-spacing: normal;
}
.scholarship-page .scholarship-heading::after {
  content: "";
  display: block;
  width: 72px;
  height: 2px;
  margin-top: .7rem;
  background: var(--accent);
}
.scholarship-page .scholarship-group > summary::after {
  content: "+";
  display: grid;
  place-items: center;
  width: 1.65rem;
  height: 1.65rem;
  border: 1px solid var(--rule);
  border-radius: 50%;
  color: var(--accent);
  font: 400 1.2rem/1 var(--sans);
}
.scholarship-page .scholarship-group[open] > summary::after { content: "−"; }
.scholarship-page .scholarship-group > summary:hover .scholarship-title { color: var(--accent); }
.scholarship-page .scholarship-body {
  padding: 0 clamp(1.1rem, 3vw, 1.8rem) clamp(1.25rem, 3vw, 1.8rem);
  min-width: 0;
}
/* Publication entries: preserve all existing thumbnails, embeds, and links. */
.scholarship-page .scholarship-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: .85rem;
  align-items: stretch;
}
.scholarship-page .scholarship-item {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: .65rem;
  min-width: 0;
  padding: .85rem;
  border: 1px solid var(--rule);
  border-radius: 3px;
  background: transparent;
}
.scholarship-page .scholarship-item img {
  display: block;
  width: auto;
  max-width: 100%;
  max-height: 210px;
  height: auto;
  object-fit: contain;
  object-position: left top;
  margin: 0;
  border: 0;
  box-shadow: none;
}
.scholarship-page .scholarship-item iframe {
  display: block;
  width: 300px;
  max-width: 100%;
  height: 260px;
  border: 0;
}
.scholarship-page .scholarship-item p {
  margin: 0;
  font: 400 .95em/1.5 var(--sans);
}
.scholarship-page .scholarship-item strong { font-weight: 500; }
.scholarship-page .scholarship-item a { overflow-wrap: anywhere; }
.scholarship-page .scholarship-interlude {
  width: min(75%, 360px);
  margin: 3rem auto 1.2rem;
  padding: .5rem;
  border: 1px solid var(--rule);
  background: var(--surface);
}
.scholarship-page .scholarship-interlude img { display: block; width: 100%; height: auto; }
.scholarship-page .scholarship-back {
  margin: 1.4rem 0 0;
  font-size: .8rem;
  text-align: center !important;
}
@media (max-width: 540px) {
  .scholarship-page { font-size: 17px; }
  .scholarship-page .scholarship-group { margin-bottom: 1.4rem; }
  .scholarship-page .scholarship-index { gap: .4rem .9rem; margin-bottom: 1.4rem; }
}
@media (prefers-reduced-motion: reduce) {
  .scholarship-page * { transition: none !important; }
}
@media print {
  .scholarship-page .scholarship-index, .scholarship-page .scholarship-back,
  .scholarship-page .scholarship-group > summary::after { display: none; }
  .scholarship-page .scholarship-group { box-shadow: none; }
}
</style>

<div class="scholarship-page">

  <p class="scholarship-intro">
    For a full list, see my
    <a href="https://scholar.google.com/citations?user=8jtmeYUAAAAJ&amp;hl=en">Google Scholar profile</a>.
  </p>


  <nav class="scholarship-index" aria-label="Jump to a publication category">
    <a href="#articles-and-book-chapters-publications">Articles &amp; Book Chapters</a>
    <a href="#essays-publications">Essays</a>
    <a href="#dissertation-publications">Dissertation</a>
    <a href="#public-scholarship-publications">Public Scholarship</a>
  </nav>

  <!-- ARTICLES AND BOOK CHAPTERS -->
  <details class="scholarship-group" id="articles-and-book-chapters" open>
    <summary>
      <span class="scholarship-heading">
        <span class="scholarship-title">Articles &amp; Book Chapters</span>
      </span>
    </summary>
    <div class="scholarship-body scholarship-list" id="articles-and-book-chapters-publications">

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub5.png"
             alt="The 'Ambroise Affair'"
             loading="lazy">
        <p>
          <strong>
            <a href="https://drive.google.com/file/d/13HDaWQDQkAgnthVORFdYn4tqqhlsAguF/view?usp=sharing">The 'Ambroise Affair'...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub2.png"
             alt="Gender, Family, and Social Control"
             loading="lazy">
        <p>
          <strong>
            <a href="https://drive.google.com/file/d/1wrS2phtMkgjha5g6sPnsUbgIQzGT8S3Z/view?usp=sharing">Gender, Family, and Social Control...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub3.png"
             alt="‘Free and Naturalized Frenchwomen’"
             loading="lazy">
        <p>
          <strong>
            <a href="https://drive.google.com/file/d/1ro_OSNdbyXvhlbsgDIOxa0Bu_vPYurnD/view?usp=sharing">‘Free and Naturalized Frenchwomen’...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub7.png"
             alt="‘A Thousand Prejudices’"
             loading="lazy">
        <p>
          <strong>
            <a href="https://drive.google.com/file/d/11tlLSyZsk0CGviQG3r8ItdsuyUudYvXS/view?usp=sharing">‘A Thousand Prejudices’...</a>
          </strong>
        </p>
      </div>

    </div>
  </details>

  <!-- ESSAYS -->
  <details class="scholarship-group" id="essays" open>
    <summary>
      <span class="scholarship-heading">
        <span class="scholarship-title">Essays</span>
      </span>
    </summary>
    <div class="scholarship-body scholarship-list" id="essays-publications">

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub0.png"
             alt="Gender in Slave and Post-Emancipation Societies"
             loading="lazy">
        <p>
          <strong>
            <a href="https://doi.org/10.4000/11oa3">Gender in Slave and Post-Emancipation...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub4.png"
             alt="France and its Empire in the Indian Ocean"
             loading="lazy">
        <p>
          <strong>
            <a href="https://drive.google.com/file/d/1E-aXR8FHurDIJGhWrcERDPEunQA0EhkR/view?usp=sharing">France and its Empire in the Indian Ocean...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub6.png"
             alt="Instructions du Ministère de la Marine"
             loading="lazy">
        <p>
          <strong>
            <a href="https://www.cairn.info/revue-outre-mers-2015-2-page-285.htm">Instructions du Ministère de la Marine...</a>
          </strong>
        </p>
      </div>

    </div>
  </details>

  <!-- DISSERTATION -->
  <details class="scholarship-group" id="dissertation" open>
    <summary>
      <span class="scholarship-heading">
        <span class="scholarship-title">Dissertation</span>
      </span>
    </summary>
    <div class="scholarship-body scholarship-list" id="dissertation-publications">

      <div class="scholarship-item">
        <p>
          <strong>
            <a href="https://drive.google.com/file/d/1ywHXi5mUUO-OqxAZwqNq_DLvdJ8_UHwt/view?usp=sharing">Ph.D. Dissertation</a>
          </strong>
        </p>
      </div>

    </div>
  </details>

  <!-- PUBLIC SCHOLARSHIP -->
  <details class="scholarship-group" id="public-scholarship" open>
    <summary>
      <span class="scholarship-heading">
        <span class="scholarship-title">Public Scholarship</span>
      </span>
    </summary>
    <div class="scholarship-body scholarship-list" id="public-scholarship-publications">

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub1.png"
             alt="Église, État, et Esclavage"
             loading="lazy">
        <p>
          <strong>
            <a href="https://www.portail-esclavage-reunion.fr/documentaires/l-esclavage/leglise-et-lesclavage/eglise-etat-et-esclavage-les-familles-vendues-comme-biens-nationaux-a-lile-de-la-reunion-pendant-la-revolution-francaise/">Église, État, et Esclavage...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <img src="{{ site.baseurl }}/pub0.jpg"
             alt="Looking for 'Petit Jean'"
             loading="lazy">
        <p>
          <strong>
            <a href="https://64parishes.org/looking-for-petit-jean">Looking for 'Petit Jean'...</a>
          </strong>
        </p>
      </div>

      <div class="scholarship-item">
        <iframe
          src="https://v.calameo.com/?bkcode=00522093399f6cf3724ae&amp;mode=mini&amp;showsharemenu=false&amp;clickto=view&amp;clicktarget=_blank"
          width="300"
          height="260"
          title="Digital Publication"
          loading="lazy"
          allowfullscreen>
        </iframe>
        <p>
          <strong>
            <a href="https://www.portail-esclavage-reunion.fr/dossiers-documentaires/laffaire-abby-guy-le-combat-dune-femme-pour-la-liberte-dans-le-sud-des-etats-unis-exposition-musee-de-villele/">“L’affaire Abby Guy : Le combat d’une femme pour la liberté dans le Sud des États-Unis”</a>
          </strong>
        </p>
      </div>

    </div>
  </details>

  <!-- DECORATIVE IMAGE -->
  <div class="scholarship-interlude">
    <img src="{{ site.baseurl }}/3bassins.gif"
         alt="3 Bassins"
         loading="lazy">
  </div>

  <!-- BACK TO TOP -->
  <p class="scholarship-back">
    <a href="#">Back to Top</a>
  </p>

</div>
