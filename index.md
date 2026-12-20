---
layout: default
title: Home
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

The goal of my research is the design of principled and scalable algorithms at the interface of machine learning, optimization, and scientific computing that integrate *data* with *simulation* to enable data-driven discovery in the applied sciences. I am interested in methods that combine the interpretability and predictive power of mechanistic models with the flexibility of learning, and in the numerical analysis that makes them trustworthy &mdash; stability, structure preservation, and a rigorous accounting of uncertainty. My work is driven by applications in medical imaging and the life sciences, and much of it is released as open-source software for GPU and supercomputing platforms.

## News

{% comment %} Items of _data/news.yml that are upcoming or dated within the last
`news_days` days before the build are listed here, and never fewer than the
newest `news_min` items; the rest are folded by year under "Older News" below.
The window moves with each rebuild (each push). {% endcomment %}
{% assign news_days = 240 %}
{% assign news_min = 6 %}
{% assign news_window = news_days | times: 86400 %}
{% assign news_since = site.time | date: "%s" | minus: news_window | date: "%Y-%m-%d" %}
{% assign sorted_news = site.data.news | sort: "date" | reverse %}
<ul class="news-list">
{% for item in sorted_news %}{% assign item_day = item.date | date: "%Y-%m-%d" %}{% if item_day >= news_since or forloop.index <= news_min %}<li><span class="news-date">{{ item.date | date: "%b %Y" }}</span><span class="news-text">{{ item.text }}.</span></li>
{% endif %}{% endfor %}</ul>

## Prospective Students & Advising

Information on open positions, graduate and undergraduate advising, and **letter-of-recommendation requests** is on the [advising page](/advising/). *Before emailing me about positions or recommendation letters, please read it.*

## Older News

{% comment %} Items of _data/news.yml not listed under "News", one fold per year. {% endcomment %}
{% assign fold_year = "" %}
{% for item in sorted_news %}{% assign item_day = item.date | date: "%Y-%m-%d" %}{% unless item_day >= news_since or forloop.index <= news_min %}{% assign item_year = item.date | date: "%Y" %}{% if item_year != fold_year %}{% if fold_year != "" %}</ul>
</details>
{% endif %}<details>
<summary><strong>{{ item_year }}</strong></summary>
<ul>
{% assign fold_year = item_year %}{% endif %}<li>{{ item.text }}.</li>
{% endunless %}{% endfor %}{% if fold_year != "" %}</ul>
</details>
{% endif %}

<details markdown="1">
<summary><strong>2025</strong></summary>

- Co-organized (with L. Cappanera, Y. He, and M. Wang) the CBMS Conference "Research at the Interface of Applied Mathematics and Machine Learning" (NSF Award DMS-2430460), University of Houston, December 8&ndash;12, 2025.
- Attended the IMSI workshop "Optimal Control and Decision Making Under Uncertainty for Digital Twins" in Chicago, IL, October 27&ndash;31, 2025.
- Co-organized (with E. Hartman and N. Charon (UHouston)) a mini-symposium on "Recent Advances in High-Dimensional and Geometric Data Analysis" at the 2025 SIAM TX-LA Annual Meeting in Austin, TX, September 26&ndash;28, 2025.
- Jannatul Chhoa successfully defended her dissertation in August 2025.
- Co-organized CHAMELEON summer school at the University of Houston, TX, August 11&ndash;15, 2025.
- Attended SIAM AN25 in Montreal, Quebec, Canada, July 28&ndash;August 1, 2025.
- Co-organized (with A. K. Saibaba (NCState)) a mini-symposium on "Data- and Model-driven Approaches for Inverse Problems" at SIAM AN25 in Montreal.
- Attended ICCOPT in Los Angeles, CA, July 19&ndash;24, 2025.
- Participated in the "Inverse Methods for Complex Systems under Uncertainty ASCR Workshop" sponsored by the U.S. DOE, Washington, DC, June 10&ndash;12, 2025.
- Presented work at the TAMIDS SciML Summer School at Texas A&M, May 12&ndash;16, 2025.
- Attended the NSF Computational Mathematics Meeting at the University of Utah, May 8&ndash;9, 2025.
- Co-organized (with J. Rudi and I.-G. Farcas) a mini-symposium at SIAM CSE25 in Fort Worth, TX, March 3&ndash;7, 2025.
- Presented research at DTE & AICOMAS in Paris, France, February 17&ndash;21, 2025.

</details>

<details markdown="1">
<summary><strong>2024</strong></summary>

- Co-organized a mini-symposium (with M. Chung (Emory)) at SIAM MDS24, Atlanta, GA, October 21&ndash;25, 2024.
- Co-organized a mini-symposium (with D. Onofrei (UHouston)) at SIAM TX-LA, Baylor University, Waco, TX, October 11&ndash;13, 2024.
- Presented research at MOPTA at Lehigh University, Bethlehem, PA, August 14&ndash;16, 2024.
- Presented research at the INFORMS Optimization Society Conference at Rice University, Houston, TX.
- Co-organized (with A. Arnold (WPI)) a mini-symposium at CMBE, George Mason University, Arlington, VA.
- Co-organized (with J. Modersitzki (ULuebeck) and J. Lellmann (ULuebeck)) a mini-symposium at SIAM IS, Atlanta, GA.
- Co-organized (with E. Newman (Emory) and S. Gamble (NREL)) a mini-symposium at SIAM IS, Atlanta, GA.
- Presented work on CLAIRE at SIAM UQ24, Trieste, IT, February 27&ndash;March 1, 2024.
- Co-organized (with A. Arnold (WPI)) a mini-symposium at SIAM UQ24, Trieste, IT.
- Organized a SIAM Minisymposium at JMM24, San Francisco, January 3&ndash;6, 2024.

</details>

<p class="text-muted" style="margin-top:0.5rem;">For news from 2023 and earlier, see the <a href="/news/">news archive</a>.</p>
