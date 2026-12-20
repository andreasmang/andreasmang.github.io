---
layout: default
description: Andreas Mang, Associate Professor of Mathematics, Tufts University &mdash; research, teaching, and news.
---

<div class="home-grid">
<div class="home-bio" markdown="1">

<p class="bio-name">Andreas Mang &ensp;<span class="text-muted" style="font-weight:400;font-size:0.85rem;">[/an'dre:as mang/]</span></p>
<p class="bio-role">Associate Professor &middot; Department of Mathematics &middot; Tufts University</p>

I am an *Associate Professor* at the **Department of Mathematics** at **Tufts University**. On this page you can find information about my [research](/research/) and the [classes I teach](/teaching/).

<p class="announcement" markdown="1">**I joined the Department of Mathematics at Tufts University in Fall 2026.** Please use my new contact information below; my University of Houston address is no longer active.</p>

<dl class="contact-compact">
<dt>Email</dt><dd><a href="mailto:andreas.mang@tufts.edu">andreas.mang@tufts.edu</a></dd>
<dt>Office</dt><dd>Joyce Cummings Center (JCC), 565</dd>
<dt>Address</dt><dd>177 College Avenue, Medford, MA 02155</dd>
<dt>Group</dt><dd>Computational and Applied Mathematics</dd>
<dt>Hours</dt><dd class="muted">Spring 2027: MW 3:00PM&ndash;4:00PM or by appointment (<a href="mailto:andreas.mang@tufts.edu">andreas.mang@tufts.edu</a>)</dd>
</dl>

<div class="social-links">
<a href="https://scholar.google.com/citations?user=CJc0_msAAAAJ" target="_blank" rel="noopener">{% include icon-scholar.html %} Google Scholar</a>
<a href="https://github.com/andreasmang" target="_blank" rel="noopener">{% include icon-github.html %} GitHub</a>
<a href="https://orcid.org/0000-0003-4605-3290" target="_blank" rel="noopener">{% include icon-orcid.html %} ORCID</a>
</div>

</div>
<div class="home-photo">
<img src="/assets/images/profile-home.jpg" alt="Andreas Mang" class="profile-img" width="512" height="677">
</div>
</div>

## Research Interests

The goal of my research is the design of principled and scalable algorithms at the interface of machine learning, optimization, and scientific computing that integrate *data* with *simulation* to enable data-driven discovery in the applied sciences. My work is driven by applications in medical imaging and the life sciences, and much of it is released as open-source software for GPU and supercomputing platforms. More on the [research page](/research/).

## News

{% comment %} Items of _data/news.yml. "Upcoming" lists every item dated today
or later, soonest first. "Recent" lists past items dated within the last
`news_days` days before the build, newest first, and never fewer than
`news_min` of them. Every past item is also on the /news/ archive. Both lists
are recomputed on each rebuild (each push). {% endcomment %}
{% assign news_days = 240 %}
{% assign news_min = 6 %}
{% assign today = site.time | date: "%Y-%m-%d" %}
{% assign news_window = news_days | times: 86400 %}
{% assign news_since = site.time | date: "%s" | minus: news_window | date: "%Y-%m-%d" %}
{% assign upcoming_count = 0 %}{% for item in site.data.news %}{% assign item_day = item.date | date: "%Y-%m-%d" %}{% if item_day >= today %}{% assign upcoming_count = upcoming_count | plus: 1 %}{% endif %}{% endfor %}
{% if upcoming_count > 0 %}
### Upcoming

{% assign upcoming_news = site.data.news | sort: "date" %}
<ul class="news-list">
{% for item in upcoming_news %}{% assign item_day = item.date | date: "%Y-%m-%d" %}{% if item_day >= today %}<li><span class="news-date">{{ item.date | date: "%b %Y" }}</span><span class="news-text">{{ item.text }}.</span></li>
{% endif %}{% endfor %}</ul>
{% endif %}

### Recent

{% assign recent_news = site.data.news | sort: "date" | reverse %}
{% assign recent_count = 0 %}
<ul class="news-list">
{% for item in recent_news %}{% assign item_day = item.date | date: "%Y-%m-%d" %}{% if item_day < today %}{% assign recent_count = recent_count | plus: 1 %}{% if item_day >= news_since or recent_count <= news_min %}<li><span class="news-date">{{ item.date | date: "%b %Y" }}</span><span class="news-text">{{ item.text }}.</span></li>
{% endif %}{% endif %}{% endfor %}</ul>

<p class="text-muted">All past news, by year, is in the <a href="/news/">news archive</a>.</p>

## Prospective Students & Advising

Information on open positions, graduate and undergraduate advising, and **letter-of-recommendation requests** is on the [advising page](/advising/). *Before emailing me about positions or recommendation letters, please read it.*
