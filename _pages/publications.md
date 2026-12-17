---
layout: page
permalink: /publications/
title: publications
description: (* denotes equal contribution; † denotes mentoring.)
years: [2027, 2026, 2025, 2024, 2023, 2022, 2020]
nav: true
---

<div class="publications">

{% for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>
