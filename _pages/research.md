---
layout: page
permalink: /research/
title: Research
icon: fa-solid fa-microscope # symbol beside the heading, from https://fontawesome.com/icons
description: Myeloid Cells, T Cells and Tumor Immunity.
nav: true
nav_order: 1
---

<style>
  /* Clear steps in heading size, with more room above each section. */
  .post article h2 {
    margin: 3.5rem 0 1rem;
  }
  .post article h3 {
    margin: 2.25rem 0 0.75rem;
    font-size: 1.35rem;
    font-weight: 500;
  }
  .post article h4 {
    margin: 1.75rem 0 1rem;
    font-size: 1.05rem;
    font-weight: 500;
  }

  /* Each level steps to the right, so topics sit inside their section. */
  .topic,
  .topic-paper {
    margin-left: clamp(1rem, 4vw, 2.5rem);
  }

  /* Closing link for the whole page, set apart from the last topic. */
  .page-end {
    margin-top: 5rem;
    padding-top: 1.5rem;
    border-top: 1px solid var(--global-divider-color);
    text-align: center;
  }
</style>

## Current Research at Gilead Sciences, Inc.

My current research focuses on myeloid cells within the tumor microenvironment (TME).

## Ph.D. Research at Duke University

<div class="topic" markdown="1">

### Neoadjuvant immunotherapy

Treating tumors with immunotherapy prior to surgery can improve systemic anti-tumor immunity. My research focused on new targets that can improve egress of T cells in an effort to counter metastatic recurrence.

<div class="topic-paper" markdown="1">

#### Related paper

<div class="publications">

{% bibliography --group_by none --query @*[key=lim2025neoadjuvant] %}

</div>

</div>

### T cell exhaustion

T cells within the tumor undergo chronic antigen stimulation, driving them towards exhaustion. Understanding the heterogeneity of T cells allows us to uncover potential subsets that are therapeutically malleable. My research focused on identifying such subsets and potential molecular targets.

</div>

<p class="page-end"><a href="{{ '/publications/' | relative_url }}">See all publications</a></p>
