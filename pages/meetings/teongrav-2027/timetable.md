---
layout: conference
title: Timetable | TEONGRAV Meeting 2027
description: Timetable for the TEONGRAV Meeting 2027 at GSSI.
permalink: /meetings/teongrav-2027/timetable/
conference: teongrav-2027
conference_page: timetable
---

{% assign conference = site.data.conferences[page.conference] %}

<header class="conference-page-intro">
  <h1>Timetable</h1>
</header>

<div class="conference-page-body">
  {% for day in conference.timetable %}
    <section class="conference-day" aria-labelledby="conference-day-{{ forloop.index }}">
      <header class="conference-day-label">
        <span>{{ day.day }}</span>
        <h2 id="conference-day-{{ forloop.index }}">{{ day.date }}</h2>
        {% if forloop.first and conference.talk_topics %}
          <aside class="conference-topic-legend" aria-label="Talk topic legend">
            <strong>Talk topics</strong>
            <ul>
              {% for topic in conference.talk_topics %}
                {% unless topic.show_in_legend == false %}
                  <li>
                    <span class="conference-topic-swatch" style="--topic-color: {{ topic.color }}" aria-hidden="true"></span>
                    <span>{{ topic.label }}</span>
                  </li>
                {% endunless %}
              {% endfor %}
            </ul>
          </aside>
        {% endif %}
      </header>

      <div class="conference-blocks">
        {% for block in day.blocks %}
          <details class="conference-block"{% if forloop.first and forloop.parentloop.first %} open{% endif %}>
            <summary>
              <span class="conference-block-label">{{ block.label }}</span>
              <span class="conference-block-meta">{{ block.time_range }} &middot; {{ block.slots.size }} items</span>
              <span class="conference-block-chevron" aria-hidden="true"></span>
            </summary>
            <div class="conference-slots">
              {% for slot in block.slots %}
                {% if slot.type == 'break' %}
                  <div class="conference-slot conference-slot-break">
                    <span class="conference-slot-time">{{ slot.time }}</span>
                    <div>
                      <h3>{{ slot.title }}</h3>
                    </div>
                  </div>
                {% else %}
                  {% assign slot_topic = conference.talk_topics | where: 'id', slot.topic | first %}
                  <article class="conference-slot{% if slot.type != 'talk' %} conference-slot-special conference-slot-{{ slot.type }}{% endif %}">
                    <span class="conference-slot-time">{{ slot.time }}</span>
                    <div>
                      <div class="conference-slot-title">
                        {% if slot_topic %}
                          <span class="conference-topic-marker" style="--topic-color: {{ slot_topic.color }}" title="{{ slot_topic.label }}" aria-label="{{ slot_topic.label }}"></span>
                        {% endif %}
                        <h3>{{ slot.title }}</h3>
                      </div>
                      <p>{{ slot.speaker }}{% if slot.affiliation %} &middot; {{ slot.affiliation }}{% endif %}</p>
                    </div>
                  </article>
                {% endif %}
              {% endfor %}
            </div>
          </details>
        {% endfor %}
      </div>
    </section>
  {% endfor %}

  <section class="conference-talk-index" aria-labelledby="conference-talk-index-title">
    <header class="conference-talk-index-header">
      <span>Alphabetical programme</span>
      <h2 id="conference-talk-index-title">Talk index</h2>
      <p>Speakers and contributions listed alphabetically by surname.</p>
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
