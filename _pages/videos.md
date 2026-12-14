---
permalink: /videos/
title: ""
---
{% assign sorted_videos = site.data.videos | sort: "date" | reverse %}
{% assign talk_videos = sorted_videos | where: "category", "talk" %}
{% assign interview_videos = sorted_videos | where: "category", "interview" %}
{% assign featured = sorted_videos.first %}

{::nomarkdown}
<div class="videos-page">
  <div class="videos-header">
    <div class="videos-header__text">
      <h1>Videos</h1>
      <p>Talks, tutorials, and podcast conversations on cheminformatics, machine learning, and drug discovery.</p>
    </div>
    <div class="videos-filters" role="tablist" aria-label="Filter videos by category">
      <button type="button" class="videos-filter-btn is-active" data-filter="all" role="tab" aria-selected="true">
        All <span class="videos-filter-btn__count">{{ sorted_videos.size }}</span>
      </button>
      <button type="button" class="videos-filter-btn" data-filter="talk" role="tab" aria-selected="false">
        Talks <span class="videos-filter-btn__count">{{ talk_videos.size }}</span>
      </button>
      <button type="button" class="videos-filter-btn" data-filter="interview" role="tab" aria-selected="false">
        Interviews <span class="videos-filter-btn__count">{{ interview_videos.size }}</span>
      </button>
    </div>
  </div>

  {% if featured %}
  <div class="video-featured" data-category="{{ featured.category }}">
    <a class="video-featured__card js-video-trigger"
       href="https://www.youtube.com/watch?v={{ featured.youtube_id }}"
       target="_blank"
       rel="noopener noreferrer"
       data-youtube-id="{{ featured.youtube_id }}"
       data-title="{{ featured.title | escape }}"
       data-venue="{{ featured.venue | escape }}"
       data-date="{{ featured.date | date: '%B %-d, %Y' }}">
      <div class="video-thumb">
        <img class="video-thumb__img"
             src="https://img.youtube.com/vi/{{ featured.youtube_id }}/maxresdefault.jpg"
             onerror="this.onerror=null;this.src='https://img.youtube.com/vi/{{ featured.youtube_id }}/hqdefault.jpg';"
             alt="{{ featured.title | escape }}"
             loading="eager" />
        <div class="video-thumb__scrim"></div>
        <div class="video-thumb__play" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
        </div>
        {% if featured.duration %}<span class="video-thumb__duration"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M8 5v14l11-7z"/></svg>{{ featured.duration }}</span>{% endif %}
      </div>
      <div class="video-featured__body">
        <div class="video-meta">
          <span class="video-badge video-badge--latest">Latest</span>
          <span class="video-badge video-badge--{{ featured.category }}">{% if featured.category == 'interview' %}Interview{% else %}Talk{% endif %}</span>
          <time class="video-date" datetime="{{ featured.date | date: '%Y-%m-%d' }}">{{ featured.date | date: "%B %-d, %Y" }}</time>
        </div>
        <h2 class="video-featured__title">{{ featured.title }}</h2>
        {% if featured.venue and featured.venue != "" %}<p class="video-featured__venue">{{ featured.venue }}</p>{% endif %}
        <span class="video-featured__cta">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M8 5v14l11-7z"/></svg>
          Watch video
        </span>
      </div>
    </a>
  </div>
  {% endif %}

  <div class="videos-grid">
    {% for video in sorted_videos offset:1 %}
    <a class="video-card js-video-trigger"
       href="https://www.youtube.com/watch?v={{ video.youtube_id }}"
       target="_blank"
       rel="noopener noreferrer"
       data-category="{{ video.category }}"
       data-youtube-id="{{ video.youtube_id }}"
       data-title="{{ video.title | escape }}"
       data-venue="{{ video.venue | escape }}"
       data-date="{{ video.date | date: '%B %-d, %Y' }}">
      <div class="video-thumb">
        <img class="video-thumb__img"
             src="https://img.youtube.com/vi/{{ video.youtube_id }}/maxresdefault.jpg"
             onerror="this.onerror=null;this.src='https://img.youtube.com/vi/{{ video.youtube_id }}/hqdefault.jpg';"
             alt="{{ video.title | escape }}"
             loading="{% if forloop.index <= 4 %}eager{% else %}lazy{% endif %}" />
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
</div>

<div class="video-modal" id="video-modal" aria-hidden="true" role="dialog" aria-modal="true" aria-labelledby="video-modal-title">
  <div class="video-modal__dialog">
    <div class="video-modal__bar">
      <div class="video-modal__info">
        <h3 class="video-modal__title" id="video-modal-title"></h3>
        <p class="video-modal__sub" id="video-modal-sub"></p>
      </div>
      <div class="video-modal__actions">
        <a class="video-modal__yt" id="video-modal-yt" href="#" target="_blank" rel="noopener noreferrer">YouTube &#8599;</a>
        <button type="button" class="video-modal__close" id="video-modal-close" aria-label="Close video">&times;</button>
      </div>
    </div>
    <div class="video-modal__player">
      <iframe id="video-modal-iframe" src="" title="YouTube video player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
    </div>
  </div>
</div>

<script>
(function () {
  var filterBtns = document.querySelectorAll('.videos-filter-btn');
  var featured = document.querySelector('.video-featured');
  var cards = document.querySelectorAll('.videos-grid .video-card');

  filterBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      var filter = btn.getAttribute('data-filter');
      filterBtns.forEach(function (b) {
        var active = b === btn;
        b.classList.toggle('is-active', active);
        b.setAttribute('aria-selected', active ? 'true' : 'false');
      });

      if (featured) {
        var fCat = featured.getAttribute('data-category');
        featured.classList.toggle('is-hidden', filter !== 'all' && fCat !== filter);
      }

      cards.forEach(function (card) {
        var cat = card.getAttribute('data-category');
        card.classList.toggle('is-hidden', filter !== 'all' && cat !== filter);
      });
    });
  });

  var modal = document.getElementById('video-modal');
  var iframe = document.getElementById('video-modal-iframe');
  var modalTitle = document.getElementById('video-modal-title');
  var modalSub = document.getElementById('video-modal-sub');
  var modalYt = document.getElementById('video-modal-yt');
  var closeBtn = document.getElementById('video-modal-close');
  var lastFocused = null;

  function openModal(el) {
    var id = el.getAttribute('data-youtube-id');
    var title = el.getAttribute('data-title') || '';
    var venue = el.getAttribute('data-venue') || '';
    var date = el.getAttribute('data-date') || '';
    lastFocused = el;

    modalTitle.textContent = title;
    modalSub.textContent = venue ? (venue + ' · ' + date) : date;
    modalYt.href = 'https://www.youtube.com/watch?v=' + id;
    iframe.src = 'https://www.youtube-nocookie.com/embed/' + id + '?autoplay=1&rel=0';
    modal.classList.add('is-open');
    modal.setAttribute('aria-hidden', 'false');
    document.body.style.overflow = 'hidden';
    closeBtn.focus();
  }

  function closeModal() {
    modal.classList.remove('is-open');
    modal.setAttribute('aria-hidden', 'true');
    iframe.src = '';
    document.body.style.overflow = '';
    if (lastFocused) { lastFocused.focus(); }
  }

  document.querySelectorAll('.js-video-trigger').forEach(function (link) {
    link.addEventListener('click', function (e) {
      if (e.metaKey || e.ctrlKey || e.shiftKey || e.altKey || e.button !== 0) {
        return;
      }
      e.preventDefault();
      openModal(link);
    });
  });

  closeBtn.addEventListener('click', closeModal);
  modal.addEventListener('click', function (e) {
    if (e.target === modal) { closeModal(); }
  });
  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape' && modal.classList.contains('is-open')) {
      closeModal();
    }
  });
})();
</script>
{:/nomarkdown}
