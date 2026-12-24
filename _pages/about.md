---
layout: about
title: About
permalink: /
subtitle: Immunologist

profile:
  align: right
  image: profile_placeholder.svg # blank spot; to use a photo, add it to assets/img/ and put its file name here
  image_circular: true # crops the image to make it circular

selected_papers: false # the list is added at the end of this page instead, so its heading can be capitalized
social: true # includes social icons at the bottom of the page
---

<style>
  /* Keep the picture small and on the right at every screen size. */
  .post .profile {
    float: right;
    width: clamp(104px, 20vw, 180px);
    margin: 0 0 1rem 1.5rem;
  }
</style>

I'm an immunologist and a postdoctoral scientist in immuno-oncology at Gilead Sciences.

I completed my Ph.D. in May 2025 in the Department of Integrative Immunobiology at Duke University. My primary research project investigated the utility of neoadjuvant immunotherapy to harness the anti-metastatic potential of intratumoral CD8<sup>+</sup> T cells. Other side projects I worked on investigated the potential of unconventional TCR or transcriptional regulators in mediating the development of exhausted T cells.

I worked in the laboratory of Dr. Xiao-Fan Wang from the Department of Pharmacology and Cancer Biology, and I was co-mentored by Dr. Qi-Jing Li from the Agency for Science, Technology and Research (A*STAR) in Singapore.

<h2 style="clear: both"><a href="{{ '/publications/' | relative_url }}" style="color: inherit">Selected publications</a></h2>

{% include selected_papers.liquid %}
