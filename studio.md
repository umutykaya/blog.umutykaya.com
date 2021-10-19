---
layout: page
title: Studio
permalink: /studio/
images:
  - image_path: /assets/img/landing_page.jpg
    title: Landing Page
    link: /assets/img/landing_page.jpg
  - image_path: /assets/img/ecs_concept.png
    title: ECS Overview
    link: /assets/img/ecs_concept.png
---

<ul class="photo-gallery" >
  {% for image in page.images %}
    <li style="list-style-type: none; padding: 20px;">
      <a href="{{ image.link }}">
        <img src="{{ image.image_path }}" alt="{{ image.title}}"/>
      </a>
    </li>
  {% endfor %}
</ul>