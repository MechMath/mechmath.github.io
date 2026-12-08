---
layout: default
title: "MechCrypto: Agent-Assisted Cryptanalysis of the First-Round NGCC Candidates"
authors: Zhengyang Wang, Yichuan Cao, Kunyu Wu, Hongbo Li, Xiao-Shan Gao
abstract: >-
  MechCrypto is a research agent for analyzing cryptographic submissions. It tracks how claims, proofs, complexity estimates, and code support each other, and uses an independent verification step to check the evidence against the task requirements. The study evaluated all 119 first-round NGCC candidates without access to existing NGCC attack reports and obtained 115 comparable principal results, including 23 rated Critical. The accompanying repository provides reports and supporting artifacts.
tag: Cryptography
publication_date: 2026-11-27 00:00:00 +0000
eprint: https://eprint.iacr.org/2026/3050
github: https://github.com/MechMath/NGCC-results
related_system_url: /systems/#cryptography
related_system_label: Explore MechCrypto
permalink: /publication/mechcrypto/
---

<article class="home-card publication-detail-card" markdown="1">

<div class="publication-detail-date">
  <time class="publication-date" datetime="{{ page.publication_date | date_to_xmlschema }}">{{ page.publication_date | date: "%b %-d, %Y" }}</time>
</div>

# {{ page.title }}

<p class="publication-detail-authors">{{ page.authors }}</p>

<hr class="publication-detail-divider">

{{ page.abstract }}

{% include publication-links.html publication=page %}

</article>
