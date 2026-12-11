---
layout: page
title: "About Me"
---

<!-- Coordinated academic portfolio: matching Scholarship and Digital Projects. -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600;1,700&display=swap');

html:has(.about-page) body,
body:has(.about-page) > article,
body:has(.about-page) > article > header {
  background: #f4efe4 !important;
}
body:has(.about-page) > article > header,
body:has(.about-page) > article > header h1 {
  text-align: left !important;
  text-align-last: left !important;
}
body:has(.about-page) > article > header h1,
body:has(.about-page) > article > header h1 a {
  color: #332f2b !important;
  font-family: Roboto, "Helvetica Neue", Arial, sans-serif !important;
  font-size: clamp(1.5rem, 3vw, 1.8rem) !important;
  font-weight: 700 !important;
  line-height: 1.25;
  letter-spacing: normal;
}
.about-page {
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
.about-page *, .about-page *::before,
.about-page *::after { box-sizing: border-box; }
.about-page p, .about-page li,
.about-page ul, .about-page summary {
  font-family: var(--sans);
  text-align: left !important;
  text-align-last: auto !important;
}
.about-page a, .about-page a:visited {
  color: var(--accent) !important;
  text-decoration-thickness: 1px;
  text-underline-offset: .18em;
}
.about-page a:hover { color: #4f1717 !important; }
.about-page a:focus-visible,
.about-page summary:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}

.about-page p {
  margin: 0 0 1.15em;
  font: inherit;
  text-align: left !important;
  text-align-last: auto !important;
}
.about-page::before {
  content: "";
  display: block;
  width: 72px;
  height: 2px;
  margin: 0 0 1.5rem;
  background: var(--accent);
}
.about-page .about-portrait,
.about-page .about-harbor {
  display: block;
  height: auto;
  padding: .3rem;
  border: 1px solid var(--rule);
  background: var(--surface);
}
.about-page .about-portrait {
  float: left;
  width: 23%;
  max-width: 190px;
  margin: .25rem 1.5rem 1rem 0;
}
.about-page .about-harbor {
  float: right;
  width: 35%;
  margin: .25rem 0 1rem 1.5rem;
}
.about-page::after { content: ""; display: block; clear: both; }
@media (max-width: 540px) {
  .about-page { font-size: 17px; line-height: 1.6; }
  .about-page .about-portrait { width: 33%; max-width: 140px; margin-right: 1rem; }
  .about-page .about-harbor { width: 43%; margin-left: 1rem; }
}
@media (max-width: 360px) {
  .about-page .about-harbor { float: none; width: min(100%, 240px); margin: 1rem auto; }
}
</style>

<div class="about-page">

<img class="about-portrait" src="{{ site.baseurl }}/me24_2.png" alt="Nathan E. Marvin">

<p>I am a social and cultural historian of the French colonial world, working comparatively across Creole spaces in Africa’s Indian Ocean islands, North America, and the Caribbean. My research and teaching focus on places (and people) considered “marginal” to the histories of empires. Their histories are often especially revealing of how empires were made and sustained, and what endured after one was swapped for another.</p>

<p>My first book follows the shifting politics of race on Réunion Island in the Indian Ocean, showing how a colony treated as peripheral to the French and Haitian Revolutions was in fact deeply implicated in the transformations they set in motion. My work on the memoirs of a globetrotting sailor from Mauritius, a neighboring French island, explores what it meant to call oneself “Creole” in a maritime world remade by those revolutions, even after his home fell under British rule. My second book project documents the scope and scale of an understudied phenomenon across the French colonial world: slaveholding by Catholic orders and congregations. Beyond reconstructing the daily lives and resistance strategies of the thousands who labored on missionary-run plantations in the latter third of the eighteenth century, the project examines their relationships with the clergy who enslaved them and traces what happened to them when revolutionary governments declared them “national property.”</p>

<img class="about-harbor" src="{{ site.baseurl }}/portsmouthharbor_2.gif" alt="Portsmouth Harbor, New Hampshire–Maine">

<p>I teach history at the University of Arkansas-Little Rock, in a region whose own Creole history is often overlooked. There, I work with students to explore the survival of Francophone culture in early Arkansas through successive French, Spanish, and U.S. regimes, as well as the ways in which the legacies of that world—and of the families of diverse origins who shaped it—remain embedded in many of our state's place names. Doing history “from the margins,” whether geographical or social, does more than enrich scholarship; it can also prompt us to rethink how the past shapes the stories we tell about our communities and help foster a more meaningful sense of place.</p>

<p>I live and work in beautiful Central Arkansas. I am originally from the Piscataqua River region, between coastal New Hampshire and southern Maine.</p>

</div>
