---
layout: page
permalink: /publications/
title: publications
description: An asterisk (*) marks the corresponding author of a journal paper.
nav: true
nav_order: 1
---

Citations are listed on my [Google Scholar profile](https://scholar.google.com/citations?user=mWc8NtcAAAAJ&hl=en).

{% include bib_search.liquid %}

<div class="publications">

<h2>Journal papers</h2>
{% bibliography --group_by none --query @*[category=journal]* %}

<h2>Journal papers (in Korean)</h2>
{% bibliography --group_by none --query @*[category=korean]* %}

<h2>Conference papers</h2>
{% bibliography --group_by none --query @*[category=conference]* %}

<h2>Technical report</h2>
{% bibliography --group_by none --query @*[category=report]* %}

</div>
