---
layout: conference
title: Alternative Timetable | TEONGRAV Meeting 2027
description: Alternative timetable with ten-minute contributed talks for the TEONGRAV Meeting 2027 at GSSI.
permalink: /meetings/teongrav-2027/timetable2/
conference: teongrav-2027
conference_page: timetable2
---

{% assign conference = site.data.conferences[page.conference] %}
{% assign alternate = site.data.conferences['teongrav-2027-timetable2'] %}

<header class="conference-page-intro">
  <h1>Alternative timetable</h1>
</header>

<div class="conference-page-body">
  <div class="conference-prose">
    <p><strong>Discussion version:</strong> all contributed talks are allocated 10 minutes. Coffee breaks are 30 minutes on Day 1 and 40 minutes on Days 2 and 3.</p>
  </div>
  {% include conference-timetable.html timetable=alternate.timetable %}
</div>
