---
layout: conference
title: Talk Index | TEONGRAV Meeting 2027
description: Alphabetical index of speakers and talks at the TEONGRAV Meeting 2027.
permalink: /meetings/teongrav-2027/talks/
conference: teongrav-2027
conference_page: talks
---

{% assign conference = site.data.conferences[page.conference] %}

<header class="conference-page-intro">
  <h1>Talk index</h1>
</header>

<div class="conference-page-body">
  <section class="conference-talk-index" aria-labelledby="conference-talk-index-title">
    <header class="conference-talk-index-header">
      <span>Alphabetical programme</span>
      <h2 id="conference-talk-index-title">Speakers and contributions</h2>
#      <p>Talks are listed alphabetically by speaker surname. Abstracts can be added to each entry later.</p>
    </header>

    <ul class="conference-talk-index-list">
      {% for participant in conference.participants %}
        {% for day in conference.timetable %}
          {% for block in day.blocks %}
            {% for slot in block.slots %}
              {% if slot.type == 'talk' and slot.speaker == participant.name %}
                {% assign slot_topic = conference.talk_topics | where: 'id', slot.topic | first %}
                <li class="conference-talk-index-item">
                  <div class="conference-talk-index-speaker">
                    {% if slot_topic %}
                      <span class="conference-topic-marker" style="--topic-color: {{ slot_topic.color }}" title="{{ slot_topic.label }}" aria-label="{{ slot_topic.label }}"></span>
                    {% endif %}
                    <h3>{{ slot.speaker }}</h3>
                  </div>
                  <p class="conference-talk-index-title">{{ slot.title }}</p>
                  <p class="conference-talk-index-meta">{{ slot.affiliation }} &middot; {{ day.day }}, {{ slot.time }}</p>
                </li>
              {% endif %}
            {% endfor %}
          {% endfor %}
        {% endfor %}
      {% endfor %}
    </ul>
  </section>
</div>
