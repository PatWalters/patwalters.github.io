---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
{% include base_path %}
{% assign latest_posts = site.posts %}
{% assign featured = latest_posts.first %}
{% assign sorted_videos = site.data.videos | sort: "date" | reverse %}

{% assign featured_img = "" %}
{% if featured %}
  {% if featured.header.teaser %}
    {% assign featured_img = featured.header.teaser %}
  {% elsif featured.excerpt contains 'src="' %}
    {% assign src_parts = featured.excerpt | split: 'src="' %}
    {% assign candidate_img = src_parts[1] | split: '"' | first %}
    {% unless candidate_img contains 'data:image' %}
      {% assign featured_img = candidate_img %}
    {% endunless %}
  {% endif %}
{% endif %}

{::nomarkdown}
<div class="home-page">
  <section class="home-hero">
    <div class="home-hero__main">
      <h1 class="home-hero__title">Pat Walters</h1>
      <p class="home-hero__lead">
        Pat Walters is the Chief Scientist at <a href="https://openadmet.org/" target="_blank" rel="noopener noreferrer">OpenADMET</a>, an open-science initiative integrating high-throughput experimentation, structural biology, and machine learning to advance ADMET prediction. Alongside his work at OpenADMET, he serves as an Adjunct Professor in the Department of Bioengineering &amp; Therapeutic Sciences at UCSF.
      </p>
      <p class="home-hero__bio">
        Pat brings over thirty years of industry leadership to his roles, having previously held senior positions at Relay Therapeutics and Vertex Pharmaceuticals. A dedicated educator and communicator, he is the author of the widely read blog <a href="{{ base_path }}/year-archive/">Practical Cheminformatics</a>, where he shares technical insights on computational drug discovery.
      </p>
      <p class="home-hero__bio">
        His contributions to the field were recognized by the American Chemical Society with the 2023 <a href="https://www.acscinf.org/latest-news/2023-skolnik-winner-dr-patrick-walters" target="_blank" rel="noopener noreferrer">Herman Skolnik Award</a> for Chemical Information Science. Pat is a co-author of <a href="https://www.amazon.com/Deep-Learning-Life-Sciences-Microscopy/dp/1492039837/" target="_blank" rel="noopener noreferrer">Deep Learning for the Life Sciences</a> (O&rsquo;Reilly, 2019) and serves on the editorial advisory boards for the <em>Journal of Chemical Information and Modeling</em> and <em>Artificial Intelligence in the Life Sciences</em>. He earned his Ph.D. in Organic Chemistry from the University of Arizona and his B.S. in Chemistry from UC Santa Barbara.
      </p>
      <div class="home-hero__actions">
        <a class="home-btn home-btn--primary" href="{{ base_path }}/year-archive/">Read the Blog &rarr;</a>
        <a class="home-btn home-btn--secondary" href="{{ base_path }}/videos/">Watch Talks</a>
        <a class="home-btn home-btn--secondary" href="https://scholar.google.com/citations?hl=en&user=fBOQPb8AAAAJ&view_op=list_works&sortby=pubdate" target="_blank" rel="noopener noreferrer">Google Scholar &#8599;</a>
      </div>
    </div>
  </section>

  {% if featured %}
  <section class="home-section">
    <div class="home-section__header">
      <h2>Latest from the Blog</h2>
      <a class="home-section__all" href="{{ base_path }}/year-archive/">All {{ latest_posts.size }} posts &rarr;</a>
    </div>

    {% assign f_words = featured.content | strip_html | number_of_words %}
    {% assign f_mins = f_words | divided_by: 200 %}
    {% if f_mins < 1 %}{% assign f_mins = 1 %}{% endif %}
    {% assign f_excerpt = featured.excerpt | strip_html | normalize_whitespace %}
    {% assign f_prefix = f_excerpt | slice: 0, 13 %}
    {% if f_prefix == "Introduction " %}{% assign f_excerpt = f_excerpt | remove_first: "Introduction " %}{% endif %}

    <div class="blog-featured">
      <a class="blog-featured__card{% if featured_img == '' %} blog-featured__card--no-img{% endif %}" href="{{ base_path }}{{ featured.url }}">
        {% if featured_img != "" %}
        <div class="blog-featured__img">
          <img src="{{ featured_img }}" alt="{{ featured.title | escape }}">
        </div>
        {% endif %}
        <div class="blog-featured__body">
          <div class="blog-meta">
            <span class="blog-badge blog-badge--latest">Latest</span>
            <time datetime="{{ featured.date | date_to_xmlschema }}">{{ featured.date | date: "%B %-d, %Y" }}</time>
            <span class="blog-meta__dot">&middot;</span>
            <span>{{ f_mins }} min read</span>
          </div>
          <h3 class="blog-featured__title">{{ featured.title }}</h3>
          <p class="blog-featured__excerpt">{{ f_excerpt | truncatewords: 34 }}</p>
          <div class="blog-featured__footer">
            <span class="blog-featured__cta">Read post &rarr;</span>
            {% if featured.tags.size > 0 %}
            <div class="blog-tags">
              {% for t in featured.tags %}
              <span class="blog-tag">{{ t }}</span>
              {% endfor %}
            </div>
            {% endif %}
          </div>
        </div>
      </a>
    </div>

    <div class="home-posts-grid">
      {% for post in latest_posts offset:1 limit:2 %}
        {% assign p_words = post.content | strip_html | number_of_words %}
        {% assign p_mins = p_words | divided_by: 200 %}
        {% if p_mins < 1 %}{% assign p_mins = 1 %}{% endif %}
        {% assign p_excerpt = post.excerpt | strip_html | normalize_whitespace %}
        {% assign p_prefix = p_excerpt | slice: 0, 13 %}
        {% if p_prefix == "Introduction " %}{% assign p_excerpt = p_excerpt | remove_first: "Introduction " %}{% endif %}
      <a class="home-post-card" href="{{ base_path }}{{ post.url }}">
        <div class="home-post-card__top">
          <div class="blog-meta">
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
            <span class="blog-meta__dot">&middot;</span>
            <span>{{ p_mins }} min read</span>
          </div>
          {% if post.tags.first %}
          <span class="blog-tag">{{ post.tags.first }}</span>
          {% endif %}
        </div>
        <h3 class="home-post-card__title">{{ post.title }}</h3>
        <p class="home-post-card__excerpt">{{ p_excerpt | truncatewords: 28 }}</p>
        <span class="home-post-card__read">Read article <span>&rarr;</span></span>
      </a>
      {% endfor %}
    </div>
  </section>
  {% endif %}

  {% if sorted_videos.size > 0 %}
  <section class="home-section">
    <div class="home-section__header">
      <h2>Recent Talks &amp; Videos</h2>
      <a class="home-section__all" href="{{ base_path }}/videos/">All {{ sorted_videos.size }} videos &rarr;</a>
    </div>
    <div class="videos-grid">
      {% for video in sorted_videos limit:2 %}
      <a class="video-card"
         href="https://www.youtube.com/watch?v={{ video.youtube_id }}"
         target="_blank"
         rel="noopener noreferrer">
        <div class="video-thumb">
          <img class="video-thumb__img"
               src="https://img.youtube.com/vi/{{ video.youtube_id }}/maxresdefault.jpg"
               onerror="this.onerror=null;this.src='https://img.youtube.com/vi/{{ video.youtube_id }}/hqdefault.jpg';"
               alt="{{ video.title | escape }}" />
          <div class="video-thumb__scrim"></div>
          <div class="video-thumb__play" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
          </div>
          {% if video.duration %}<span class="video-thumb__duration"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M8 5v14l11-7z"/></svg>{{ video.duration }}</span>{% endif %}
        </div>
        <div class="video-card__body">
          <div class="video-meta">
            <span class="video-badge video-badge--{{ video.category }}">{% if video.category == 'interview' %}Interview{% else %}Talk{% endif %}</span>
            <time class="video-date" datetime="{{ video.date | date: '%Y-%m-%d' }}">{{ video.date | date: "%B %-d, %Y" }}</time>
          </div>
          <h3 class="video-card__title">{{ video.title }}</h3>
          {% if video.venue and video.venue != "" %}<p class="video-card__venue">{{ video.venue }}</p>{% endif %}
        </div>
      </a>
      {% endfor %}
    </div>
  </section>
  {% endif %}

  <section class="home-section">
    <div class="home-section__header">
      <h2>Projects &amp; Resources</h2>
    </div>
    <div class="home-resources-grid">
      <a class="home-resource-card" href="https://patwalters.github.io/model-validation-central/" target="_blank" rel="noopener noreferrer">
        <div class="home-resource-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
        </div>
        <div class="home-resource-card__body">
          <h3 class="home-resource-card__title">Model Validation Central &#8599;</h3>
          <p class="home-resource-card__desc">Automated benchmark reports evaluating new ML methods on curated drug discovery datasets.</p>
        </div>
      </a>

      <a class="home-resource-card" href="https://github.com/PatWalters/practical_cheminformatics_tutorials" target="_blank" rel="noopener noreferrer">
        <div class="home-resource-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
        </div>
        <div class="home-resource-card__body">
          <h3 class="home-resource-card__title">Cheminformatics Tutorials &#8599;</h3>
          <p class="home-resource-card__desc">Open-source notebooks and code covering RDKit, SAR analysis, and ML workflows.</p>
        </div>
      </a>

      <a class="home-resource-card" href="{{ base_path }}/viewers/">
        <div class="home-resource-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><polygon points="12 2 2 7 12 12 22 7 12 2"/><polyline points="2 17 12 22 22 17"/><polyline points="2 12 12 17 22 12"/></svg>
        </div>
        <div class="home-resource-card__body">
          <h3 class="home-resource-card__title">Visualization Experiments &rarr;</h3>
          <p class="home-resource-card__desc">Interactive, self-contained molecular viewers for exploring chemical space and SAR.</p>
        </div>
      </a>

      <a class="home-resource-card" href="https://github.com/PatWalters/resources_2025" target="_blank" rel="noopener noreferrer">
        <div class="home-resource-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
        </div>
        <div class="home-resource-card__body">
          <h3 class="home-resource-card__title">ML in Drug Discovery Resources &#8599;</h3>
          <p class="home-resource-card__desc">Curated collection of key papers, datasets, and tools for computational drug discovery.</p>
        </div>
      </a>
    </div>
  </section>
</div>
{:/nomarkdown}
