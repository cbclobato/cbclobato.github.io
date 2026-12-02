---
layout: page
title: Gallery
order: 8
---

<style>
  .article--page {
    width: 100%;
  }

  .gallery-list {
    margin-top: 1rem;
  }

  .gallery-topic {
    margin-bottom: 3rem;
    padding-bottom: 2.5rem;
    border-bottom: 1px solid rgba(70, 65, 42, 0.16);
  }

  .gallery-topic:last-child {
    border-bottom: none;
    margin-bottom: 0;
    padding-bottom: 0;
  }

  .gallery-topic__title {
    margin-bottom: 0.4rem;
  }

  .gallery-topic__desc {
    margin-bottom: 1.25rem;
  }

  .gallery-viewer {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 12px;
    align-items: center;
  }

  .gallery-viewer--multi {
    grid-template-columns: minmax(0, 1fr);
  }

  @media (min-width: 700px) {
    .gallery-viewer--multi {
      grid-template-columns: minmax(0, 1fr) 184px;
      gap: 14px;
    }
  }

  .gallery-stage {
    position: relative;
    width: 100%;
    height: 300px;
    background: rgba(70, 65, 42, 0.08);
    border: 1px solid rgba(70, 65, 42, 0.15);
    border-radius: 10px;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  @media (min-width: 700px) {
    .gallery-stage {
      height: 430px;
    }
  }

  .gallery-stage__img {
    max-width: 100%;
    max-height: 100%;
    width: auto;
    height: auto;
    object-fit: contain;
    display: block;
    transition: opacity 0.22s ease;
  }

  .gallery-stage__img.is-fading {
    opacity: 0.25;
  }

  .typeset button.gallery-play-btn {
    position: absolute;
    top: 12px;
    left: 12px;
    z-index: 2;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 12px;
    border-radius: 999px;
    border: 1px solid rgba(255, 239, 200, 0.35);
    background: rgba(58, 54, 34, 0.8);
    color: #ffefc8;
    font-family: inherit;
    font-size: 0.78rem;
    font-weight: 600;
    line-height: 1.2;
    cursor: pointer;
    backdrop-filter: blur(4px);
    transition: background-color 0.15s ease, transform 0.15s ease;
  }

  .typeset button.gallery-play-btn:hover,
  .typeset button.gallery-play-btn:focus-visible {
    background: rgba(58, 54, 34, 0.96);
    color: #ffffff;
    transform: translateY(-1px);
    outline: none;
  }

  .typeset button.gallery-play-btn.is-playing {
    background: rgba(91, 91, 255, 0.9);
    border-color: rgba(255, 255, 255, 0.45);
    color: #ffffff;
  }

  .gallery-play-btn svg {
    width: 12px;
    height: 12px;
    fill: currentColor;
    flex-shrink: 0;
  }

  .gallery-counter {
    position: absolute;
    bottom: 10px;
    right: 12px;
    z-index: 2;
    padding: 3px 9px;
    border-radius: 999px;
    background: rgba(58, 54, 34, 0.72);
    color: #ffefc8;
    font-size: 0.74rem;
    line-height: 1.3;
    pointer-events: none;
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(72px, 1fr));
    gap: 8px;
    max-height: 430px;
    overflow-y: auto;
    padding: 2px;
  }

  @media (min-width: 700px) {
    .gallery-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  .typeset button.gallery-thumb {
    position: relative;
    aspect-ratio: 1 / 1;
    width: 100%;
    padding: 0;
    margin: 0;
    border: 2px solid transparent;
    border-radius: 7px;
    overflow: hidden;
    background: rgba(70, 65, 42, 0.1);
    cursor: pointer;
    opacity: 0.76;
    transition: opacity 0.15s ease, border-color 0.15s ease, transform 0.15s ease, box-shadow 0.15s ease;
  }

  .typeset button.gallery-thumb:hover,
  .typeset button.gallery-thumb:focus-visible {
    opacity: 1;
    transform: translateY(-1px);
    outline: none;
  }

  .typeset button.gallery-thumb.is-active {
    opacity: 1;
    border-color: #5B5BFF;
    box-shadow: 0 2px 8px rgba(91, 91, 255, 0.28);
  }

  .gallery-thumb img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
    display: block;
  }
</style>

<div class="gallery-list">
  {% for topic in site.data.gallery %}
  {% assign photo_count = topic.photos | size %}
  <section class="gallery-topic" data-gallery-topic="{{ topic.id }}">
    <h3 class="gallery-topic__title">{{ topic.title }}</h3>
    {% if topic.description %}
    <p class="gallery-topic__desc">{{ topic.description | markdownify | remove: '<p>' | remove: '</p>' }}</p>
    {% endif %}

    {% if photo_count > 0 %}
    {% assign first_photo = topic.photos | first %}
    <div class="gallery-viewer{% if photo_count > 1 %} gallery-viewer--multi{% endif %}">
      <div class="gallery-stage">
        {% if photo_count > 1 %}
        <button type="button" class="gallery-play-btn" aria-label="Play slideshow" aria-pressed="false">
          <svg class="gallery-icon-play" viewBox="0 0 16 16" aria-hidden="true"><polygon points="3,2 14,8 3,14"></polygon></svg>
          <svg class="gallery-icon-pause" viewBox="0 0 16 16" aria-hidden="true" style="display:none;"><rect x="3" y="2" width="3.5" height="12" rx="0.8"></rect><rect x="9.5" y="2" width="3.5" height="12" rx="0.8"></rect></svg>
          <span class="gallery-play-label">Play</span>
        </button>
        {% endif %}

        <img
          class="gallery-stage__img"
          src="{{ site.baseurl }}{{ first_photo.src }}"
          alt="{{ first_photo.alt | default: topic.title | escape }}"
        />

        {% if photo_count > 1 %}
        <span class="gallery-counter">1 / {{ photo_count }}</span>
        {% endif %}
      </div>

      {% if photo_count > 1 %}
      <div class="gallery-grid" role="list" aria-label="{{ topic.title | escape }} photos">
        {% for photo in topic.photos %}
        <button
          type="button"
          class="gallery-thumb{% if forloop.first %} is-active{% endif %}"
          data-index="{{ forloop.index0 }}"
          data-src="{{ site.baseurl }}{{ photo.src }}"
          data-alt="{{ photo.alt | default: topic.title | escape }}"
          aria-label="Show photo {{ forloop.index }} of {{ photo_count }}"
          aria-current="{% if forloop.first %}true{% else %}false{% endif %}"
        >
          <img
            src="{{ site.baseurl }}{{ photo.src }}"
            alt="{{ photo.alt | default: topic.title | escape }}"
            loading="lazy"
          />
        </button>
        {% endfor %}
      </div>
      {% endif %}
    </div>
    {% endif %}
  </section>
  {% endfor %}
</div>

<script>
  (function () {
    var INTERVAL_MS = 3500;

    document.querySelectorAll('.gallery-topic').forEach(function (section) {
      var stageImg = section.querySelector('.gallery-stage__img');
      var thumbs = Array.prototype.slice.call(section.querySelectorAll('.gallery-thumb'));
      var playBtn = section.querySelector('.gallery-play-btn');
      var counter = section.querySelector('.gallery-counter');

      if (!stageImg || thumbs.length <= 1) return;

      var playIcon = playBtn.querySelector('.gallery-icon-play');
      var pauseIcon = playBtn.querySelector('.gallery-icon-pause');
      var playLabel = playBtn.querySelector('.gallery-play-label');

      var currentIndex = 0;
      var timer = null;

      function showPhoto(index) {
        var nextIndex = (index + thumbs.length) % thumbs.length;
        var target = thumbs[nextIndex];
        if (!target) return;

        currentIndex = nextIndex;

        stageImg.classList.add('is-fading');
        window.setTimeout(function () {
          stageImg.src = target.getAttribute('data-src');
          stageImg.alt = target.getAttribute('data-alt') || '';
          stageImg.classList.remove('is-fading');
        }, 120);

        thumbs.forEach(function (thumb, idx) {
          var active = idx === currentIndex;
          thumb.classList.toggle('is-active', active);
          thumb.setAttribute('aria-current', active ? 'true' : 'false');
        });

        if (counter) {
          counter.textContent = (currentIndex + 1) + ' / ' + thumbs.length;
        }
      }

      function setPlaying(playing) {
        if (timer) {
          window.clearInterval(timer);
          timer = null;
        }
        if (playing) {
          timer = window.setInterval(function () {
            showPhoto(currentIndex + 1);
          }, INTERVAL_MS);
        }
        playBtn.classList.toggle('is-playing', playing);
        playBtn.setAttribute('aria-pressed', playing ? 'true' : 'false');
        playBtn.setAttribute('aria-label', playing ? 'Pause slideshow' : 'Play slideshow');
        playIcon.style.display = playing ? 'none' : '';
        pauseIcon.style.display = playing ? '' : 'none';
        playLabel.textContent = playing ? 'Pause' : 'Play';
      }

      thumbs.forEach(function (thumb, idx) {
        thumb.addEventListener('click', function () {
          showPhoto(idx);
          if (timer) {
            setPlaying(true);
          }
        });
      });

      playBtn.addEventListener('click', function () {
        setPlaying(!timer);
      });
    });
  })();
</script>
