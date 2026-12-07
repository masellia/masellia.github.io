---
layout: conference
title: Participants | TEONGRAV Meeting 2027
description: Participant list for the TEONGRAV Meeting 2027 at GSSI.
permalink: /meetings/teongrav-2027/participants/
conference: teongrav-2027
conference_page: participants
---

{% assign conference = site.data.conferences[page.conference] %}

<header class="conference-page-intro">
  <h1>Participants</h1>
</header>

<div class="conference-page-body">
  {% if conference.participants and conference.participants.size > 0 %}
    <ol class="conference-participant-list">
      {% for participant in conference.participants %}
        <li>
          <span class="conference-participant-number" aria-hidden="true">{{ forloop.index }}.</span>
          <strong>{% if participant.url %}<a href="{{ participant.url }}" target="_blank" rel="noopener noreferrer">{{ participant.name }}</a>{% else %}{{ participant.name }}{% endif %}</strong>
          <span class="conference-participant-separator" aria-hidden="true">&nbsp;-&nbsp;</span>
          <span class="conference-participant-affiliation">{{ participant.affiliation }}</span>
        </li>
      {% endfor %}
    </ol>
  {% else %}
    <section class="conference-empty-state">
      <div>
        <h2>List to be announced</h2>
        <p>The participant list will be published closer to the meeting.</p>
      </div>
    </section>
  {% endif %}
</div>
