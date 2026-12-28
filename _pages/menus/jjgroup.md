---
layout: pages
author_profile: false
title: "JJ Group"
title_html: 'JJ Group'
permalink: /jjgroup/
---

<!-- Hero Video -->
<section class="homepage-hero">
  <video autoplay muted loop playsinline class="homepage-hero__video">
    <source src="/assets/videos/hero-bg.mp4" type="video/mp4">
  </video>
  <div class="homepage-hero__overlay">
    <h1 class="homepage-hero__title">Jiyeon Jeon</h1>
    <p class="homepage-hero__subtitle">Pianist, Composer, Arranger &amp; Educator</p>
  </div>
</section>

<!-- Profile -->
<section class="homepage-profile">
  <div style="display: flex; flex-direction: column; align-items: center; gap: 0.5em;">
    <img src="/assets/images/IMG_5964.PNG" alt="Jiyeon Jeon" class="homepage-profile__photo" />
    <a href="/about/" style="font-size: 0.9em;">About JJ →</a>
  </div>
  <div class="homepage-profile__bio">
    <p>Jiyeon Jeon (<span class="homepage-concerts__gold">JJ</span>) is a pianist, composer, arranger, and educator based in Berlin, Germany.
    Originally from Seoul, South Korea, she has over 20 years of experience on stage and in the studio — performing in Korea, Japan, China, the USA, and Germany.</p>
    <p>She holds degrees in Jazz Piano and Music Education, and has released more than 12 albums as a composer, arranger, and session pianist.
    Her debut leader album <em>Journey Together</em> was released in December 2025.</p>
  </div>
</section>

<!-- JJ Group -->
<section class="homepage-profile">
  <div class="homepage-profile__bio">
    <h2><span class="homepage-concerts__gold">JJ Group</span> <a href="/jjgroup/jjgroup-kor" style="font-size: 0.55em; font-weight: normal; margin-left: 0.6em; vertical-align: middle;">한국어로 보기 🇰🇷</a></h2>
    <p><span class="homepage-concerts__gold">JJ Group</span> is a contemporary jazz band based in Berlin, bringing a refined approach to modern jazz that bridges the musical worlds of Germany and Korea. Built on solid, groove-oriented foundations, the band layers intricate melodies and harmonies that unfold with both precision and spontaneity.</p>
    <p>At the heart of their sound is a deep commitment to interplay — the dynamic, organic conversations that emerge between musicians in the moment. <span class="homepage-concerts__gold">JJ Group</span> pursues a musical dialogue that is simultaneously structured and free, carefully crafted yet open to the unexpected. Their music seeks harmonic progressions that feel contemplative and bittersweet, while always carrying an undercurrent of hope.</p>
    <p>With their debut album <em>Journey Together</em> (released December 2025), <span class="homepage-concerts__gold">JJ Group</span> announces their collective voice to the international jazz scene — a sound shaped by diverse backgrounds and shared vision, exploring the space between compositional precision and improvisational freedom. The result is music that is rhythmically compelling, melodically nuanced, and unmistakably their own.</p>
  </div>
</section>

{% include jj-releases.html heading="Releases" featured=true %}

<!-- Monthly Jiyeonish -->
<div class="jj-compact-section">
  <a href="/jiyeonish/" style="display: block; max-width: 620px; padding: 0.4em 0; text-decoration: none;">
    <strong style="display: block; font-size: 1.6em; line-height: 1.2;">Monthly Jiyeonish (월간 지연이씨)</strong>
    <span style="display: block; margin-top: 0.35em;">Discover new music from Jiyeon every month.</span>
  </a>
</div>

<!-- Media -->
<div class="jj-compact-section">
  <a href="/media/" style="display: flex; align-items: center; justify-content: flex-start; gap: 0.65em; max-width: 620px; padding: 0.4em 0; text-decoration: none;">
    <span>
      <strong style="display: block; font-size: 1.6em; line-height: 1.2;">Media</strong>
      <span style="display: block; margin-top: 0.35em;">Explore JJ Group's broadcasts and press features.</span>
    </span>
    <img src="/assets/images/Screenshot 2026-09-27 at 21.55.14.png" alt="Media icons" style="display: block; flex: 0 0 72px; width: 72px; height: 72px; object-fit: contain; border-radius: 4px;" />
  </a>
</div>

<!-- Videos -->
<h2><span class="homepage-concerts__gold">JJ Group</span> <span style="font-size: 0.6em;">Berlin</span> 🇩🇪 <span style="font-size: 0.6em;">Seoul</span> 🇰🇷</h2>

<div class="homepage-videos">
  <div>
    {% include video id="QVjsWMAU9bk" provider="youtube" %}
  </div>
  <div>
    {% include video id="J8UnnAXEFTM" provider="youtube" %}
  </div>
  <div>
    {% include video id="g60ob9gfv-M" provider="youtube" %}
  </div>
  <div>
    {% include video id="QxaR9C79qk0" provider="youtube" %}
  </div>
  <div>
    {% include video id="tfsjCnQchcA" provider="youtube" %}
  </div>
  <div>
    {% include video id="Y4aycjElJHE" provider="youtube" %}
  </div>
</div>

<h3><span class="homepage-concerts__gold">JJ Group</span> <span style="font-size: 0.7em;">Worship</span></h3>

<div class="homepage-videos">
  <div>
    {% include video id="NcW4UQqCHQA" provider="youtube" %}
  </div>
  <div>
    {% include video id="sw1LKL3cYMA" provider="youtube" %}
  </div>
  <div>
    {% include video id="I2UoSQ36elU" provider="youtube" %}
  </div>
  <div>
    {% include video id="qfDW6Ca28WM" provider="youtube" %}
  </div>
</div>

<!-- Upcoming Concerts -->
<div class="jj-compact-section">
<h2>Upcoming Concerts</h2>

{% assign today = site.time | date: "%Y%m%d" %}
{% assign upcoming = "" | split: "" %}
{% assign past = "" | split: "" %}
{% for concert in site.data.concerts %}
  {% assign concert_date = concert.date | date: "%Y%m%d" %}
  {% if concert_date >= today %}
    {% assign upcoming = upcoming | push: concert %}
  {% else %}
    {% assign past = past | push: concert %}
  {% endif %}
{% endfor %}
{% assign upcoming = upcoming | sort: "date" %}
{% assign past = past | sort: "date" | reverse %}

<div class="homepage-concerts">
  {% if upcoming.size > 0 %}
    <ul class="homepage-concerts__list">
      {% for concert in upcoming %}
        <li class="homepage-concerts__item">
          <span class="homepage-concerts__date">{{ concert.date | date: "%b %d, %Y" }}</span>
          <span class="homepage-concerts__details">
            {% unless concert.hide_title %}<span class="homepage-concerts__venue">{{ concert.title | replace: "JJ Group", '<span class="homepage-concerts__gold">JJ Group</span>' }}</span> —{% endunless %}
            {{ concert.venue }}{% if concert.city and concert.city != "" %}<span class="homepage-concerts__city">, {{ concert.city }}</span>{% endif %}{% if concert.time %} · {{ concert.time }}{% endif %}
            {% if concert.url and concert.url != "" %}
              <a href="{{ concert.url }}" target="_blank">Tickets</a>
            {% endif %}
            {% if concert.info and concert.info != "" %}
              <a href="#" class="homepage-concerts__info-toggle" onclick="this.nextElementSibling.classList.toggle('is-visible');return false;">More Details</a>
              <span class="homepage-concerts__info">{{ concert.info | newline_to_br }}</span>
            {% endif %}
          </span>
        </li>
      {% endfor %}
    </ul>
  {% else %}
    <p class="homepage-concerts__empty">New concert dates coming soon — stay tuned!</p>
  {% endif %}
</div>
</div>

<!-- JJ Special Schedule -->
<div class="jj-compact-section">
<h2><span class="homepage-concerts__gold">JJ</span> Special Schedule</h2>

<div class="homepage-concerts">
  <ul class="homepage-concerts__list">
    <li class="homepage-concerts__item">
      <span class="homepage-concerts__date">January 19, 2027</span>
      <span class="homepage-concerts__details">
        <span class="homepage-concerts__venue">
          <strong>JJ Group</strong> — <em>Breathing Berlin</em> Duo Mini Album Release
        </span>
        <span class="homepage-concerts__city"> · Jiyeon Jeon (piano) &amp; Jung Sang E (bass) · Scheduled for release</span>
        <a href="#" class="homepage-concerts__info-toggle" onclick="this.nextElementSibling.classList.toggle('is-visible');return false;">More Details</a>
        <span class="homepage-concerts__info"><a href="/assets/images/Breathing%20Berlin%20Artwork.png" target="_blank" rel="noopener"><img src="/assets/images/Breathing%20Berlin%20Artwork.png" alt="Breathing Berlin album cover" style="display: block; width: 100%; max-width: 260px; height: auto; margin-top: 12px; border-radius: 4px;" /></a></span>
      </span>
    </li>
    <li class="homepage-concerts__item">
      <span class="homepage-concerts__date">First Half of 2027</span>
      <span class="homepage-concerts__details">
        <span class="homepage-concerts__venue"><strong>Secrets of Funk Piano</strong> Workshop</span>
        <span class="homepage-concerts__city"> · JJ Music × Onmamdahye · Planned<br><a href="https://gartc.kr/product/detail.html?product_no=88&amp;page_6=3" target="_blank" rel="noopener noreferrer">Homepage</a></span>
      </span>
    </li>
  </ul>
</div>
<details>
  <summary style="font-size: 1.1em; font-weight: 700; cursor: pointer; margin-bottom: 0.5em;">Archive — Past Workshops</summary>
  <div class="homepage-concerts">
    <ul class="homepage-concerts__list">
      <li class="homepage-concerts__item" style="opacity: 0.7;">
        <span class="homepage-concerts__date">June 20, 2026</span>
        <span class="homepage-concerts__details">
          <span class="homepage-concerts__venue"><strong>Secrets of Funk Piano</strong> Workshop 1</span>
          <span class="homepage-concerts__city"> · Online · In Korean · 8:30–10:30 PM KST</span>
          <br><img src="/assets/images/Screenshot%202026-06-25%20at%2016.31.49.png" alt="Secrets of Funk Piano workshop poster" style="max-width:120px; width:100%; border-radius:4px; margin-top:6px; display:block;" />
        </span>
      </li>
      <li class="homepage-concerts__item" style="opacity: 0.7;">
        <span class="homepage-concerts__date">October 13, 2026</span>
        <span class="homepage-concerts__details">
          <span class="homepage-concerts__venue"><strong>Secrets of Funk Piano</strong> Workshop 2</span>
          <span class="homepage-concerts__city"> · Online · In Korean · 8:00–10:00 PM KST</span>
        </span>
      </li>
    </ul>
  </div>
</details>
</div>

<!-- Past Concerts -->
{% assign jj_past = "" | split: "" %}
{% assign other_past = "" | split: "" %}
{% for concert in past %}
  {% if concert.title contains "JJ Group" %}
    {% assign jj_past = jj_past | push: concert %}
  {% else %}
    {% assign other_past = other_past | push: concert %}
  {% endif %}
{% endfor %}
{% if jj_past.size > 0 %}
<div class="jj-compact-section">
<h2>Past Concerts</h2>

<div class="homepage-concerts">
  <ul class="homepage-concerts__list">
    {% for concert in jj_past %}
      <li class="homepage-concerts__item" style="opacity: 0.7;">
        <span class="homepage-concerts__date">{{ concert.date | date: "%b %d, %Y" }}</span>
        <span class="homepage-concerts__details">
          {% unless concert.hide_title %}<span class="homepage-concerts__venue">{{ concert.title | replace: "JJ Group", '<span class="homepage-concerts__gold">JJ Group</span>' }}</span> —{% endunless %}
          {{ concert.venue }}{% if concert.city and concert.city != "" %}<span class="homepage-concerts__city">, {{ concert.city }}</span>{% endif %}
          {% if concert.info and concert.info != "" %}
            <a href="#" class="homepage-concerts__info-toggle" onclick="this.nextElementSibling.classList.toggle('is-visible');return false;">More Details</a>
            <span class="homepage-concerts__info">{{ concert.info | newline_to_br }}</span>
          {% endif %}
        </span>
      </li>
    {% endfor %}
  </ul>
</div>
</div>
{% endif %}

{% if other_past.size > 0 %}
<div class="jj-compact-section">
<details>
<summary style="font-size: 1.5em; font-weight: 700; cursor: pointer; margin-bottom: 0.5em;">Other Past Concerts</summary>

<div class="homepage-concerts">
  <ul class="homepage-concerts__list">
    {% for concert in other_past %}
      <li class="homepage-concerts__item" style="opacity: 0.7;">
        <span class="homepage-concerts__date">{{ concert.date | date: "%b %d, %Y" }}</span>
        <span class="homepage-concerts__details">
          <span class="homepage-concerts__venue">{{ concert.title }}</span> —
          {{ concert.venue }}{% if concert.city and concert.city != "" %}<span class="homepage-concerts__city">, {{ concert.city }}</span>{% endif %}
          {% if concert.info and concert.info != "" %}
            <a href="#" class="homepage-concerts__info-toggle" onclick="this.nextElementSibling.classList.toggle('is-visible');return false;">More Details</a>
            <span class="homepage-concerts__info">{{ concert.info | newline_to_br }}</span>
          {% endif %}
        </span>
      </li>
    {% endfor %}
  </ul>
</div>
</details>
</div>
{% endif %}

<!-- Albums -->
<h2>Recordings</h2>

<div class="homepage-albums">
  <div class="homepage-albums__grid">

    <div class="homepage-albums__item">
      <h3>Journey Together (12.2025)</h3>
      <img src="/assets/images/jjalbumjourney.png" alt="Journey Together Album Cover" class="homepage-albums__cover" />
      <div class="homepage-albums__links">
        <a href="https://open.spotify.com/album/4vwzXEDvkDBK9Dyh3Sb1Ox?si=Q55B49qrQ1G1pZMzmE0xxQ" target="_blank" class="homepage-albums__link" style="color: #1DB954; border-color: #1DB954;">
          <i class="fab fa-spotify" aria-hidden="true"></i> Spotify
        </a>
        <a href="https://music.youtube.com/playlist?list=OLAK5uy_npc9lW305o3i3-2LxqEgn1ALvpxb_lUZg&si=-2SCwDi1VbaqQYCE" target="_blank" class="homepage-albums__link" style="color: #FF0000; border-color: #FF0000;">
          <i class="fab fa-youtube" aria-hidden="true"></i> YouTube Music
        </a>
        <a href="https://music.apple.com/us/album/journey-together/1859004949" target="_blank" class="homepage-albums__link" style="color: #FA243C; border-color: #FA243C;">
          <i class="fab fa-apple" aria-hidden="true"></i> Apple Music
        </a>
        <a href="https://music.amazon.de/albums/B0G5BCPY17" target="_blank" class="homepage-albums__link" style="color: #FF9900; border-color: #FF9900;">
          <i class="fab fa-amazon" aria-hidden="true"></i> Amazon Music
        </a>
      </div>
      <p style="margin-top: 0.8em; font-weight: 600;">Buy Now:</p>
      <div class="homepage-albums__links">
        <a href="https://music.apple.com/us/album/journey-together/1859004949" target="_blank" class="homepage-albums__link" style="color: #FA243C; border-color: #FA243C;">
          <i class="fab fa-itunes-note" aria-hidden="true"></i> iTunes
        </a>
        <a href="https://www.amazon.com/dp/B0G5BCQG7W/" target="_blank" class="homepage-albums__link" style="color: #FF9900; border-color: #FF9900;">
          <i class="fab fa-amazon" aria-hidden="true"></i> Amazon
        </a>
        <a href="https://jiyeonjeon.bandcamp.com/album/journey-together" target="_blank" class="homepage-albums__link" style="color: #1DA0C3; border-color: #1DA0C3;">
          <i class="fas fa-music" aria-hidden="true"></i> Bandcamp
        </a>
      </div>
    </div>

    <div class="homepage-albums__item">
      <h3>As Co-Leader</h3>
      <div style="display: flex; gap: 10px; flex-wrap: wrap;">
        <img src="/assets/images/jjcoleader2.png" alt="JJ Co-Leader Album" class="homepage-albums__cover" style="max-width: 140px;" />
        <img src="/assets/images/jjcoleader1.jpg" alt="JJ Co-Leader Album" class="homepage-albums__cover" style="max-width: 140px;" />
      </div>
      <div class="homepage-albums__links">
        <a href="https://youtube.com/playlist?list=PLHLU9NVhDC6OSTIwqyvpUIVaYR1A4n9s_&si=z0V2gcKS_OisPBt7" target="_blank" class="homepage-albums__link" style="color: #FF0000; border-color: #FF0000;">
          <i class="fab fa-youtube" aria-hidden="true"></i> Playlist
        </a>
      </div>
      <img src="/assets/images/bg-texture.png" alt="Jiyeon Jeon at Piano" class="homepage-albums__cover" style="max-width: 290px; margin-top: 1em; border-radius: 4px;" />
    </div>

  </div>

  <p style="margin-top: 1.5em;">
    <a href="/music/" class="btn btn--primary">View All Recordings</a>
  </p>
</div>
