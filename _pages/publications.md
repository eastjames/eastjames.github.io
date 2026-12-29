---
layout: page
permalink: /publications/
title: Publications
description: Publications and preprints by James D. East on methane, satellite remote sensing, and air quality.
years1: [2026, 2025, 2024, 2022, 2021] #[1967, 1956, 1950, 1935, 1905]
years2: [2026, 2020, 2019] #[1967, 1956, 1950, 1935, 1905]
nav: true
nav_order: 2
---
*Updated December 2026*  
[Google Scholar profile](https://scholar.google.com/citations?user=L1NLrxoAAAAJ)

\* = *submitted*


### **Publications**
<!-- _pages/publications.md -->
<div class="publications">

{%- for y in page.years1 %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>


### **Other publications**
<div class="publications">

{%- for y in page.years2 %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f papersother -q @*[year={{y}}]* %}
{% endfor %}

</div>



<!-- _pages/publications.md -->
<!-- <div class="publications"> -->

<!-- {%- for y in page.years %} -->
<!--   <h2 class="year">{{y}}</h2> -->
<!--   {% bibliography -f papers -q @*[year={{y}}]* %} -->
<!-- {% endfor %} -->

<!-- </div> -->


