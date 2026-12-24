---
layout: page
permalink: /cv/
title: CV / Resume
icon: fa-solid fa-file-lines # symbol beside the heading, from https://fontawesome.com/icons
description: Education, experience and training.
nav: true
nav_order: 4
cv_pdf: # once the PDF is in assets/pdf/, put its path here, such as /assets/pdf/cv.pdf
---

{% if page.cv_pdf %}
<a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener">Open my CV (PDF)</a>

<object data="{{ page.cv_pdf | relative_url }}" type="application/pdf" style="width: 100%; height: 80vh" aria-label="CV"></object>
{% else %}
My CV will be available here soon. In the meantime, you can read about my [research]({{ '/research/' | relative_url }}), [publications]({{ '/publications/' | relative_url }}) and [teaching]({{ '/teaching/' | relative_url }}).
{% endif %}
