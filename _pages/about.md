---
layout: about
title: About
permalink: /
subtitle: Immunologist
icon: fa-solid fa-shield-virus # symbol beside the subtitle, from https://fontawesome.com/icons

profile:
  align: right
  image: profile_placeholder.svg # blank spot; to use a photo, add it to assets/img/ and put its file name here
  image_circular: true # crops the image to make it circular

selected_papers: false # the list is added at the end of this page instead, so its heading can be capitalized
social: true # includes social icons next to the name
---

<style>
  /* Keep the picture small and on the right at every screen size. */
  .post .profile {
    float: right;
    width: clamp(104px, 20vw, 180px);
    margin: 0 0 1rem 1.5rem;
  }
  /* Black edge around the picture (it turns light in dark mode so it stays visible). */
  .post .profile img {
    border: 3px solid var(--global-text-color);
  }

  /* Small profile icons next to the name. */
  .post-header .name-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.25rem 1.5rem;
  }
  .post-header .name-row .post-title {
    margin-bottom: 0;
    font-size: 2.9rem;
  }
  .post-header .contact-icons {
    display: flex;
    gap: 0.9rem;
    font-size: 1.6rem;
    line-height: 1;
  }
  @media (max-width: 575px) {
    .post-header .name-row {
      column-gap: 0.9rem;
    }
    .post-header .name-row .post-title {
      font-size: 2.6rem;
    }
    .post-header .contact-icons {
      gap: 0.6rem;
      font-size: 1.25rem;
    }
  }
</style>

I'm a postdoctoral scientist in Immuno-oncology at Gilead Sciences.

I completed my Ph.D. in May 2025 in the Department of Integrative Immunobiology at Duke University. My primary research project investigated the utility of neoadjuvant immunotherapy to harness the anti-metastatic potential of intratumoral CD8<sup>+</sup> T cells. Other side projects I worked on investigated the potential of unconventional TCR or transcriptional regulators in mediating the development of exhausted T cells.

I worked in the laboratory of Dr. Xiao-Fan Wang from the Department of Pharmacology and Cancer Biology, and I was co-mentored by Dr. Qi-Jing Li from the Agency for Science, Technology and Research (A*STAR) in Singapore.

<h2 style="clear: both"><a href="{{ '/publications/' | relative_url }}" style="color: inherit">Selected publications</a></h2>

{% include selected_papers.liquid %}
