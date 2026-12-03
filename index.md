---
layout: default
title: 'Visual Oddity and Perceived Comfort in Everyday Scenes'
description: >-
  What looks out of place feels uncomfortable mostly because it is unexpected. In this study, adding a harmless out-of-place element to an everyday scene made it less comfortable to imagine entering, and that effect ran through how unexpected the scene looked.
author: Silvino Rodrigues
date: 2026-12-06
seo:
  type: ScholarlyArticle
image: ./assets/img/unexpected-pelican.min.jpg
js:
  - https://cdn.jsdelivr.net/npm/prismjs@1.30.0/prism.min.js
  - https://cdn.jsdelivr.net/npm/prismjs@1.30.0/components/prism-python.min.js
  - https://cdn.jsdelivr.net/npm/prismjs@1.30.0/plugins/line-numbers/prism-line-numbers.min.js
css:
  - prism-bs5.css
  - https://cdn.jsdelivr.net/npm/prismjs@1.30.0/plugins/line-numbers/prism-line-numbers.min.css
style: >-
  .doc_refs ul {
    list-style: none;
    padding-left: 0;
  }
  .doc_refs ul li {
    padding-left: 2em;
    text-indent: -1.333em;
  }
  code { font-size: .75em !important; }
  .table thead th small { font-weight: normal; }
  .table tbody th { font-weight: normal; }
  .table td, .table th { width: 20%; }
  .table tbody td small { font-size: 8px; line-height: 1.5; display: inline-block; }
  .table tbody td img { border-radius: 0.5em; min-width: 90px; }
  .table td.column-0 { background-color: rgba(127,127,127,0.25); }
  #appendix-c section, #appendix-d section { margin-top: 3rem; }
  .spss-title { font-weight: bold; margin: 1.75rem 0 0.5rem; }
  .spss { font-size: 0.85rem; width: auto; font-variant-numeric: tabular-nums; }
  .spss th, .spss td { padding: 0.25rem 0.6rem; vertical-align: bottom; }
  .spss thead th { font-weight: normal; }
  .spss tbody th { font-weight: normal; text-align: left; white-space: nowrap; }
  .spss tbody td { text-align: right; white-space: nowrap; }
  .spss-note { font-size: 0.8rem; margin: 0; }
  .spss-output { font-size: 0.8rem; line-height: 1.35; padding: 1rem; border: 1px solid rgba(127,127,127,0.35); border-radius: 0.5em; overflow-x: auto; }
  p[align="center"] { color: #678; text-align: center; }
  body { font-variant-ligatures: no-contextual; }
script: >-
  document.addEventListener('DOMContentLoaded', () => {
    document.querySelectorAll('p > strong:first-child').forEach(label => {
      if (/^(Figure|Table)\s/.test(label.textContent)) {
        label.parentElement.classList.add('tsandfs');
      }
    });
  });
---

# Visual Oddity and Perceived Comfort in Everyday Scenes

<div class="
  meta-block
  d-flex
  flex-wrap
  align-items-center
  column-gap-2
  small
  text-body-secondary
  mb-2
  ">
  <time datetime="{{ post.date | date_to_xmlschema }}"><i class="fa-regular fa-calendar" aria-hidden="true"></i> 6 December 2026</time>
  <span aria-hidden="true">&middot;</span>
  <span><i class="fa-solid fa-feather-pointed"></i> Silvino Rodrigues</span>
  <span aria-hidden="true">&middot;</span>
  <span><a class="text-decoration-none" href="https://raw.githubusercontent.com/silvinor/thesis-visual-oddity-perceived-comfort/main/published/2026_GDAP_Thesis_RODRIGUES_Silvino_%28Tsang%29.pdf"><i class="fa-regular fa-file-pdf"></i> Available in PDF</a></span>
</div>


{% assign here = page.path | remove: page.name %}

{% assign path = here | append: "abstract.html" %}
{% assign abstract = site.pages | where: "path", path | first %}
{{ abstract.content }}

{% assign path = here | append: "introduction.md" %}
{% assign introduction = site.pages | where: "path", path | first %}
{{ introduction.content | markdownify }}

{% assign path = here | append: "method.md" %}
{% assign method = site.pages | where: "path", path | first %}
{{ method.content | markdownify }}

{% assign path = here | append: "results.md" %}
{% assign results = site.pages | where: "path", path | first %}
{{ results.content | markdownify }}

{% assign path = here | append: "discussion.md" %}
{% assign discussion = site.pages | where: "path", path | first %}
{{ discussion.content | markdownify }}

<div class="doc_refs">
{% assign path = here | append: "references.md" %}
{% assign references = site.pages | where: "path", path | first %}
{{ references.content | markdownify }}
</div>

<p align="center" class="asterism">✦</p>

<blockquote><p><small class="text-muted">Full source and experimental data for this thesis is available at: <a href="https://github.com/silvinor/thesis-visual-oddity-perceived-comfort" target="_blank">github.com/silvinor/thesis-visual-oddity-perceived-comfort</a>. Copyrights apply and are listed.</small></p></blockquote>

<hr/>
