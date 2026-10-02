---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: false
---

{% include base_path %}
{% assign pubs = site.publications | sort: "date" | reverse %}
{% assign preprints = pubs | where: "pub_type", "preprint" %}
{% assign reviewed = pubs | where_exp: "p", "p.pub_type != 'preprint'" %}
{% assign years = reviewed | group_by_exp: "p", "p.date | date: '%Y'" %}

<div class="pubs-page">
  <p class="pubs-intro">
    <strong>Kunming Shao</strong> is in bold. See also <a href="{{ site.author.googlescholar }}">Google Scholar</a>.
  </p>

  <section class="pubs-group">
    <h2 class="pubs-heading">Preprints</h2>
    {% for p in preprints %}{% include pub-item.html pub=p %}{% endfor %}
  </section>

  <section class="pubs-group">
    <h2 class="pubs-heading">Peer-reviewed</h2>
    {% for y in years %}
      <h3 class="pubs-year">{{ y.name }}</h3>
      {% for p in y.items %}{% include pub-item.html pub=p level=4 %}{% endfor %}
    {% endfor %}
  </section>
</div>
