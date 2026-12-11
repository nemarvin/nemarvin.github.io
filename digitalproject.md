---
layout: page
title: "Digital Projects"
---

<!-- Digital Projects: editorial portfolio with matching Scholarship typography. -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600;1,700&display=swap');

html:has(.digital-projects-page) body,
body:has(.digital-projects-page) > article,
body:has(.digital-projects-page) > article > header {
  background: #f4efe4 !important;
}
body:has(.digital-projects-page) > article > header,
body:has(.digital-projects-page) > article > header h1 {
  text-align: left !important;
  text-align-last: left !important;
}
body:has(.digital-projects-page) > article > header h1,
body:has(.digital-projects-page) > article > header h1 a {
  color: #332f2b !important;
  font-family: Roboto, "Helvetica Neue", Arial, sans-serif !important;
  font-size: clamp(1.5rem, 3vw, 1.8rem) !important;
  font-weight: 700 !important;
  line-height: 1.25;
  letter-spacing: normal;
}
.digital-projects-page {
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
.digital-projects-page *, .digital-projects-page *::before,
.digital-projects-page *::after { box-sizing: border-box; }
.digital-projects-page p, .digital-projects-page li,
.digital-projects-page ul, .digital-projects-page summary {
  font-family: var(--sans);
  text-align: left !important;
  text-align-last: auto !important;
}
.digital-projects-page a, .digital-projects-page a:visited {
  color: var(--accent) !important;
  text-decoration-thickness: 1px;
  text-underline-offset: .18em;
}
.digital-projects-page a:hover { color: #4f1717 !important; }
.digital-projects-page a:focus-visible,
.digital-projects-page summary:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}
.digital-projects-page .project-intro {
  margin: .5rem 0 1.5rem;
  text-align: left !important;
  color: var(--ink);
  font: 400 .95em/1.6 var(--sans);
}
.digital-projects-page .project-index {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: .45rem 1.2rem;
  padding: .95rem .5rem;
  margin: 0 0 2rem;
  border-block: 1px solid var(--rule);
  font: 500 .83rem/1.5 var(--sans);
}
.digital-projects-page .project-index a { text-decoration: none; }
.digital-projects-page .project-index a:hover { text-decoration: underline; }
.digital-projects-page .project-group {
  margin: 0 0 2.1rem;
  border: 1px solid var(--rule);
  border-radius: 4px;
  background: var(--surface);
  box-shadow: 0 3px 12px rgba(59, 43, 28, .045);
  scroll-margin-top: 1rem;
}
.digital-projects-page .project-group > summary {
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
.digital-projects-page .project-group > summary::-webkit-details-marker { display: none; }
.digital-projects-page .project-group > summary::marker { content: ""; }
.digital-projects-page .project-heading { display: block; min-width: 0; }
.digital-projects-page .project-kicker {
  display: block;
  margin-bottom: .45rem;
  color: var(--accent);
  font: 600 .69rem/1.4 var(--sans);
  letter-spacing: .12em;
  text-transform: uppercase;
}
.digital-projects-page .project-title {
  display: block;
  font: 600 clamp(1.35rem, 2.8vw, 1.6rem)/1.3 var(--sans);
  letter-spacing: normal;
}
.digital-projects-page .project-heading::after {
  content: "";
  display: block;
  width: 72px;
  height: 2px;
  margin-top: .7rem;
  background: var(--accent);
}
.digital-projects-page .project-group > summary::after {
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
.digital-projects-page .project-group[open] > summary::after { content: "−"; }
.digital-projects-page .project-group > summary:hover .project-title { color: var(--accent); }
.digital-projects-page .project-body {
  padding: 0 clamp(1.1rem, 3vw, 1.8rem) clamp(1.25rem, 3vw, 1.8rem);
  min-width: 0;
}
.digital-projects-page .project-body p {
  margin: 0 0 1rem;
  line-height: 1.68;
}
.digital-projects-page .project-body ul:not(.project-links) {
  padding-left: 1.25rem;
  margin: 0 0 1.15rem;
  font-size: .92em;
}
.digital-projects-page .project-body li { margin: .3rem 0; }
.digital-projects-page .project-images {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: .75rem;
  margin: 0 0 1.35rem;
  padding: .65rem;
  border: 1px solid var(--rule);
  background: #eee7da;
}
.digital-projects-page .project-images--pair {
  grid-template-columns: repeat(2, minmax(0, 1fr));
  align-items: center;
}
.digital-projects-page .project-images img {
  display: block;
  width: 100%;
  height: auto;
  max-height: 320px;
  object-fit: contain;
  margin: 0 auto;
  border: 0;
  box-shadow: none;
}
.digital-projects-page .project-images--pair img { max-height: 260px; }
.digital-projects-page .project-links-label {
  display: flex;
  align-items: center;
  gap: .8rem;
  margin: 1.5rem 0 .6rem !important;
  color: var(--muted);
  font: 600 .74rem/1.5 var(--sans);
  text-transform: uppercase;
  letter-spacing: .12em;
}
.digital-projects-page .project-links-label::after {
  content: "";
  flex: 1;
  height: 1px;
  background: var(--rule);
}
.digital-projects-page ul.project-links {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
  gap: .45rem .7rem;
  margin: 0;
  padding: 0;
  list-style: none;
}
.digital-projects-page .project-links li { margin: 0; min-width: 0; }
.digital-projects-page .project-links a {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: center;
  gap: .5rem;
  height: 100%;
  padding: .65rem .75rem;
  background: transparent;
  border: 1px solid var(--rule);
  border-radius: 3px;
  font: 500 .88rem/1.45 var(--sans);
  text-decoration: none;
  transition: background-color .15s, border-color .15s;
}
.digital-projects-page .project-links a::after {
  content: "↗";
  font-size: 1rem;
  font-weight: 400;
  align-self: center;
}
.digital-projects-page .project-links a:hover {
  background: #f0e6d7;
  border-color: #b9a28e;
  text-decoration: underline;
}
.digital-projects-page .project-interlude {
  width: min(75%, 360px);
  margin: 3rem auto 1.2rem;
  padding: .5rem;
  border: 1px solid var(--rule);
  background: var(--surface);
}
.digital-projects-page .project-interlude img { display: block; width: 100%; height: auto; }
.digital-projects-page .project-back {
  margin: 1.4rem 0 0;
  font-size: .8rem;
  text-align: center !important;
}
@media (max-width: 540px) {
  .digital-projects-page { font-size: 17px; }
  .digital-projects-page .project-images--pair { grid-template-columns: minmax(0, 1fr); }
  .digital-projects-page .project-group { margin-bottom: 1.4rem; }
  .digital-projects-page .project-index { gap: .4rem .9rem; margin-bottom: 1.4rem; }
}
@media (prefers-reduced-motion: reduce) {
  .digital-projects-page * { transition: none !important; }
}
@media print {
  .digital-projects-page .project-index, .digital-projects-page .project-back,
  .digital-projects-page .project-group > summary::after { display: none; }
  .digital-projects-page .project-group { box-shadow: none; }
}
</style>

<div class="digital-projects-page">
  <p class="project-intro">Digital history projects in progress. Updates posted here.</p>
  <nav class="project-index" aria-label="Jump to a project">
    <a href="#arkansas-creole">Arkansas Créole</a>
    <a href="#church-and-slavery">Church &amp; Slavery</a>
    <a href="#unalterable-friendship">New England &amp; the Indian Ocean</a>
    <a href="#jean-baptiste-tabardin">Jean-Baptiste Tabardin</a>
  </nav>


  <details class="project-group" id="arkansas-creole" open>
    <summary>
      <span class="project-heading">
        <span class="project-kicker">01 · Historical geography</span>
        <span class="project-title">Arkansas Créole: Recovering a Lost Vernacular Landscape</span>
      </span>
    </summary>
    <div class="project-body">
      <div class="project-images">
        <img src="{{ site.baseurl }}/image1.png" alt="Screenshot of Arkansas Creole Map" loading="lazy">
      </div>
      <p>Map App Companion to <em>Arkansas Créole</em>. Click the points on the map to reveal the stories behind the place names.</p>
      <ul>
        <li><strong>Layers:</strong> Toggle layers via the "Layers" button.</li>
        <li><strong>Info:</strong> Click map points for information pop-ups on the left.</li>
        <li><strong>Search:</strong> Search the database of historic names, or locate contemporary geographical features using the search function.</li>
      </ul>
      <p>The “French period” of Arkansas history has long been romanticized, whitewashed, or altogether dismissed as inconsequential. This digital history project shines light on the contributions to Arkansas’s culture and geography made by French-speaking people of European, Indigenous, and African descent who lived alongside the Ogahpah Nation under French, Spanish, and early U.S. rule. The accompanying map seeks to recover the stories of the people behind the names of many of the state's settlements, mountains, bayous, and streams.</p>
      <p class="project-links-label"><strong>Explore</strong></p>
      <ul class="project-links">
        <li><a href="https://www.arcgis.com/apps/instant/sidebar/index.html?appid=274918c16c384b2eae7ead967f951336">Map App</a></li>
        <li><a href="https://docs.google.com/spreadsheets/d/1KzCWSWgVIp_LNtOnzIFhbCU2DXkO-W9oFn4q6WbL3CY/preview">Dataset</a></li>
        <li><a href="https://arcg.is/1izPe01">Digital Guide (ESRI StoryMap Version)</a></li>
        <li><a href="https://nemarvin.github.io/arkansas-creole">Digital Guide (Open Source Markdown Version)</a></li>
        <li><a href="https://youtu.be/StffuOwZWGc?si=Gibl8l_xagVG6A-M">Video Introduction</a></li>
      </ul>
    </div>
  </details>

  <details class="project-group" id="church-and-slavery" open>
    <summary>
      <span class="project-heading">
        <span class="project-kicker">02 · Slavery and revolution</span>
        <span class="project-title">Enslaved by the Church, Sold for the Republic</span>
      </span>
    </summary>
    <div class="project-body">
      <div class="project-images project-images--pair">
        <img src="{{ site.baseurl }}/image3.png" alt="Victims of 1793, Reunion Island - screenshot 1" loading="lazy">
        <img src="{{ site.baseurl }}/image5.png" alt="Victims of 1793, Reunion Island - screenshot 2" loading="lazy">
      </div>
      <p>When French revolutionaries seized the assets of the Catholic Church as "national property," the thousands of men, women, and children enslaved by missionary organizations across the colonial empire were not spared. This digital narrative traces their stories of survival and resistance through a close reading of the documents drawn up to facilitate their re-enslavement. It features a first-of-its-kind interactive atlas that maps all sites of slaveholding by Roman Catholic orders and congregations in the French colonial world and beyond.</p>
      <p class="project-links-label"><strong>Explore</strong></p>
      <ul class="project-links">
        <li><a href="https://nemarvin.github.io/church-slavery-atlas/">Map: Church and Slavery Atlas (18th c.)</a></li>
        <li><a href="https://github.com/nemarvin/church-slavery-atlas/blob/main/french_clergy.csv">Dataset: French Colonial Clergy Slaveholding</a></li>
        <li><a href="https://github.com/nemarvin/church-slavery-atlas/blob/main/world_eccl.csv">Dataset: Global Ecclesiastical Slaveholding</a></li>
        <li><a href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRrdDuATLKsHAEQUUjAQ_yAUoS7FR_HYiVIRtJc6hq5A1zwIv5NGYTmcp9__7oK7g/pubhtml">Dataset: Person-Level Data from the Sale of Ecclesiastical Properties on La Réunion, 1793</a></li>
        <li><a href="https://arcg.is/14Liv82">Map: French Missions Worldwide (1782)</a></li>
        <li><a href="https://storymaps.arcgis.com/stories/68ea1822adba48acadb2848f40b29048">StoryMap Narrative (English)</a></li>
        <li><a href="https://storymaps.arcgis.com/stories/08351cc5814c4d6e9d1672145575b422">StoryMap Narrative (Français)</a></li>
        <li><a href="https://arcg.is/1SKG4u0">StoryMap Detail ("Les Ventes / 1793")</a></li>
      </ul>
    </div>
  </details>

  <details class="project-group" id="unalterable-friendship" open>
    <summary>
      <span class="project-heading">
        <span class="project-kicker">03 · Maritime history</span>
        <span class="project-title">This Unalterable Friendship: New England Merchants in the French Indian Ocean Islands</span>
      </span>
    </summary>
    <div class="project-body">
      <div class="project-images project-images--pair">
        <img src="{{ site.baseurl }}/image6.png" alt="Port Louis map screenshot 1" loading="lazy">
        <img src="{{ site.baseurl }}/image2.png" alt="Port Louis map screenshot 2" loading="lazy">
      </div>
      <p>Between 1786 and 1810, Boston was the leading point of origin for ships calling at Port Louis, Mauritius; this map-based overview explores why this distant French island port attracted so many Yankee captains—showing how the French free trade zone, the establishment of a U.S. consulate in 1794, a desire to bypass British markets, and a shared interest in preserving slavery in the Indian Ocean solidified a transoceanic connection between American merchants and Mascarene planters, and how, in the wake of the Haitian Revolution and France’s 1794 Abolition Decree, those same merchants supported a 1796 coup that expelled French commissioners enforcing emancipation (research supported by a Boston Athenæum Library Fellowship from ASECS).</p>
      <p class="project-links-label"><strong>Explore</strong></p>
      <ul class="project-links">
        <li><a href="https://storymaps.arcgis.com/stories/5a50f7f5c7824506a3256a0e8b496dcf">This Unalterable Friendship</a></li>
      </ul>
    </div>
  </details>

  <details class="project-group" id="jean-baptiste-tabardin" open>
    <summary>
      <span class="project-heading">
        <span class="project-kicker">04 · Life writing and mobility</span>
        <span class="project-title">Creoles Far From Our Native Place: Mapping the Global Peregrinations of Jean-Baptiste Tabardin</span>
      </span>
    </summary>
    <div class="project-body">
      <div class="project-images">
        <img src="{{ site.baseurl }}/image4.png" alt="Tabardin Project Screenshot" loading="lazy">
      </div>
      <p>Jean-Baptiste Tabardin, born to an enslaved mother in Mauritius, left behind a remarkable illustrated manuscript chronicling his voyages across the Indian and Atlantic Oceans during the French Revolutionary Wars. Today, "The Life and Adventures of J. B. Tabardin" (c. 1811) is preserved in the manuscript collections of Mauritius’s Carnegie Library. After twelve youthful years as a tailor, steward, and privateer turned prisoner of war, Tabardin reflected on love and masculinity, war and politics, race and religion, and the meaning of life itself.</p>
      <p class="project-links-label"><strong>Explore</strong></p>
      <ul class="project-links">
        <li><a href="https://storymaps.arcgis.com/stories/a4727bb429634c28a27c7b217e345419">Creoles Far From Our Land</a></li>
      </ul>
    </div>
  </details>

  <div class="project-interlude">
    <img src="{{ site.baseurl }}/caen2.gif" alt="Garden at the Abbaye-aux-Hommes, Caen, Normandy" loading="lazy">
  </div>

  <p class="project-back"><a href="#">Back to Top</a></p>
</div>
