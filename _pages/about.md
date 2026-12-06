---
permalink: /
title: ""
excerpt: "About me"
author_profile: false
body_class: home
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}
{% assign selected = site.publications | where_exp: "p", "p.selected" | sort: "selected" %}

<div class="home-page">
  <section class="intro">
    <img class="intro__photo" src="{{ base_path }}/images/portrait.jpg" alt="Kunming Shao" width="168" height="168">
    <div class="intro__text">
      <h1 class="intro__name">Kunming SHAO <span lang="zh">邵堃明</span></h1>
      <p class="intro__role">PhD Candidate &middot; HKUST ECE &amp; AI Chip Center for Emerging Smart Systems (ACCESS)</p>
      <p>
        I am a PhD candidate at The Hong Kong University of Science and Technology (HKUST), advised by
        <strong>Prof. Chi-Ying Tsui</strong> and <strong>Prof. Tim Kwang-Ting Cheng</strong>.
        I work on memory-efficient AI from circuits to systems: digital compute-in-memory (CIM) macros and their design automation,
        CIM accelerators for Transformers and retrieval, and LLM serving, where I study KV-cache management for agents and sparse attention.
      </p>
      <p class="intro__callout">
        I am a research intern on the <strong>Tencent Hunyuan team</strong>, where I work on evaluating and
        post-training large models for scientific applications (AI for Science).
      </p>
      <p class="intro__links">
        <a href="mailto:kshaoaa@connect.ust.hk"><i class="fas fa-envelope" aria-hidden="true"></i>Email</a>
        <a href="{{ base_path }}/cv/"><i class="fas fa-file-alt" aria-hidden="true"></i>CV</a>
        <a href="{{ site.author.googlescholar }}"><i class="fas fa-graduation-cap" aria-hidden="true"></i>Google Scholar</a>
        <a href="https://github.com/{{ site.author.github }}"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </p>
    </div>
  </section>

  <section class="home-section">
    <h2 class="section-title">News</h2>
    <ul class="news">
      {% for n in site.data.news limit: 5 %}
        <li><time datetime="{{ n.date | date: '%Y-%m-%d' }}">{{ n.date | date: "%b %Y" }}</time><span class="news__tag">{{ n.tag }}</span><span class="news__text">{{ n.text | markdownify | remove: "<p>" | remove: "</p>" }}</span></li>
      {% endfor %}
    </ul>
    <details class="news-more">
      <summary>Earlier news ({{ site.data.news.size | minus: 5 }})</summary>
      <ul class="news">
        {% for n in site.data.news offset: 5 %}
          <li><time datetime="{{ n.date | date: '%Y-%m-%d' }}">{{ n.date | date: "%b %Y" }}</time><span class="news__tag">{{ n.tag }}</span><span class="news__text">{{ n.text | markdownify | remove: "<p>" | remove: "</p>" }}</span></li>
        {% endfor %}
      </ul>
    </details>
  </section>

  <section class="home-section">
    <div class="section-head">
      <h2 class="section-title">Selected Research</h2>
      <a class="section-more" href="{{ base_path }}/publications/">All publications &rarr;</a>
    </div>
    <div class="features">
      {% for p in selected %}{% include pub-feature.html pub=p %}{% endfor %}
    </div>
  </section>

  <section class="home-section">
    <h2 class="section-title">Background &amp; Collaboration</h2>
    <p>
      Before HKUST, I received my BEng in Microelectronics from South China University of Technology (SCUT), ranked 1/120, with an
      excellent graduation thesis on digital CIM design automation. I hold the Hong Kong PhD Fellowship and the HKUST RedBird awards.
    </p>
    <p>
      I coordinate a multi-institution collaboration across HKUST, SCUT, Westlake University, SYSU, WHU, and other partners on in-memory
      computation, approximate computing, efficient algorithms, and emerging non-volatile memories. The projects and my roles are listed in
      my <a href="{{ base_path }}/cv/#research-collaborations">CV</a>.
    </p>
  </section>
</div>

<div class="visitor-map">
  <script type="text/javascript" id="clstr_globe" src="//clustrmaps.com/globe.js?d=dlQewDWXOFOO3ktbqFfI4LrHeaJPHclAPktKulGKfIo"></script>
</div>
