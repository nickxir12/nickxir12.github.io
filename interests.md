---
title: "Personal"
permalink: /Personal.html
# Set to true to bring back the Slideshow view (and the Collage / Slideshow switch).
slideshow: false
---

{% include nav.html %}

---

<section class="section-box personal-section">
  <!-- Blog: lists every page that uses the "blog" layout, newest first. -->
  <header class="p-head" id="blog">
    <h2 class="p-title">Blog</h2>
  </header>

  {% assign posts = site.pages | where: "layout", "blog" | sort: "date" | reverse %}
  <ul class="blog-list">
    {% for post in posts %}
    <li>
      <a class="blog-item" href="{{ post.url | relative_url }}">
        <span class="blog-item-text">
          <span class="blog-item-title">{{ post.title }}</span>
          {% if post.description %}<span class="blog-item-desc">{{ post.description }}</span>{% endif %}
        </span>
        <span class="blog-item-date">{{ post.date | date: "%b %Y" }}</span>
      </a>
    </li>
    {% endfor %}
  </ul>

  <header class="p-head p-head-photos" id="photography">
    <h2 class="p-title">Photography</h2>
  </header>

  {% if page.slideshow %}
  <!-- Gallery layout switch: Collage or Slideshow (the original carousel). -->
  <div class="gallery-views" role="tablist" aria-label="Gallery layout">
    <button type="button" class="gallery-view-btn is-active" role="tab" aria-selected="true" aria-controls="photo-collage" data-view="collage">Collage</button>
    <button type="button" class="gallery-view-btn" role="tab" aria-selected="false" aria-controls="photo-slideshow" data-view="slideshow">Slideshow</button>
  </div>
  {% endif %}

  <!-- Filled in by the script below: colour photos first, then black & white. -->
  <div class="photo-collage" id="photo-collage" {% if page.slideshow %}role="tabpanel" {% endif %}aria-label="Photo collage"></div>

  {% if page.slideshow %}
  <div class="photo-carousel" id="photo-slideshow" role="tabpanel" aria-label="Photo slideshow" hidden>
    <div class="carousel-stage">
      <div class="carousel-side carousel-side-prev">
        <div class="carousel-dots" id="dots-prev" aria-label="Previous photos"></div>
        <button class="carousel-arrow carousel-prev" type="button" aria-label="Previous photo">
          <i class="fas fa-chevron-left"></i>
        </button>
      </div>

      <figure class="photo-frame">
        <img id="carousel-image" src="assets/css/img/photos/Col_1.webp" alt="Photography by Nikolas Xiros" width="1400" height="935">
      </figure>

      <div class="carousel-side carousel-side-next">
        <button class="carousel-arrow carousel-next" type="button" aria-label="Next photo">
          <i class="fas fa-chevron-right"></i>
        </button>
        <div class="carousel-dots" id="dots-next" aria-label="Next photos"></div>
      </div>
    </div>
  </div>
  {% endif %}

  <div class="photo-more-wrap">
    <a class="photo-more" href="https://www.flickr.com/photos/203606562@N02/" target="_blank" rel="noopener">See more of my photos</a>
  </div>
</section>

<!-- Full-screen viewer for collage photos -->
<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Photo viewer" hidden>
  <button class="lightbox-close" type="button" aria-label="Close photo viewer"><i class="fas fa-xmark"></i></button>
  <button class="lightbox-arrow lightbox-prev" type="button" aria-label="Previous photo"><i class="fas fa-chevron-left"></i></button>
  <figure class="lightbox-figure">
    <img id="lightbox-image" src="" alt="Photography by Nikolas Xiros" width="1400" height="935">
    <figcaption class="lightbox-caption-wrap">
      <span class="lightbox-caption" id="lightbox-caption"></span>
      <span class="lightbox-count" id="lightbox-count"></span>
    </figcaption>
  </figure>
  <button class="lightbox-arrow lightbox-next" type="button" aria-label="Next photo"><i class="fas fa-chevron-right"></i></button>
</div>

<script>
(function () {
  const base = 'assets/css/img/photos/';
  // To add a photo: export it as a 1400 x 935 .webp into the photos folder and list it here.
  // Names starting with "Bl_" are black & white and always go after the colour ones.
  const files = [
    'Col_1.webp',
    'Col_2.webp',
    'Col_3.webp',
    'Col_5.webp',
    'Col_6.webp',
    'Col_7.webp',
    'Col_8.webp',
    'Col_9.webp',
    'Bl_1.webp',
    'Bl_2.webp',
    'Bl_3.webp'
  ];

  // A short note shown under each photo when it is opened. Leave a photo out
  // (or use '') to show no note.
  const captions = {
    'Col_1.webp': 'Beijing, China · August 2025',
    'Col_2.webp': 'Lake Como, Italy · April 2026',
    'Col_3.webp': 'Athens, Greece',
    'Col_5.webp': 'Budapest, Hungary · December 2025',
    'Col_6.webp': 'Budapest, Hungary · December 2025',
    'Col_7.webp': 'Tanzania, Africa · August 2026',
    'Col_8.webp': 'Tanzania, Africa · August 2026',
    'Col_9.webp': 'Milan, Italy · April 2026',
    'Bl_1.webp': 'Shanghai, China · August 2025',
    'Bl_2.webp': 'Shanghai, China · August 2025',
    'Bl_3.webp': 'Lake Como, Italy · April 2026'
  };

  // Colour photos first, then black & white, each kept in list order.
  const colour = files.filter(function (f) { return f.indexOf('Bl_') !== 0; });
  const mono = files.filter(function (f) { return f.indexOf('Bl_') === 0; });
  const ordered = colour.concat(mono);
  const photos = ordered.map(function (f) { return base + f; });
  const notes = ordered.map(function (f) { return captions[f] || ''; });

  function wrap(i) {
    return (i % photos.length + photos.length) % photos.length;
  }

  // Warm the neighbours so the next click feels instant.
  function preload(i) {
    const pre = new Image();
    pre.src = photos[wrap(i)];
  }

  // Swipe on touch devices.
  function onSwipe(el, handler) {
    let touchX = null;
    el.addEventListener('touchstart', function (e) { touchX = e.changedTouches[0].clientX; }, { passive: true });
    el.addEventListener('touchend', function (e) {
      if (touchX === null) { return; }
      const delta = e.changedTouches[0].clientX - touchX;
      if (Math.abs(delta) > 45) { handler(delta < 0 ? 1 : -1); }
      touchX = null;
    }, { passive: true });
  }

  /* ---------- Slideshow (original carousel; only when slideshow: true) ---------- */

  const slideshow = document.getElementById('photo-slideshow');
  let slideStep = null;

  if (slideshow) {
    const SIDE = 3; // dots shown on each side of the photo
    const img = document.getElementById('carousel-image');
    const prevWrap = document.getElementById('dots-prev');
    const nextWrap = document.getElementById('dots-next');
    let index = 0;

    const buildDots = function (container, offsets) {
      container.innerHTML = '';
      offsets.forEach(function (offset) {
        const target = wrap(index + offset);
        const dot = document.createElement('button');
        dot.type = 'button';
        dot.className = 'carousel-dot';
        // Nearer photos read as more prominent.
        dot.classList.add('step-' + Math.min(Math.abs(offset), SIDE));
        dot.setAttribute('aria-label', 'Go to photo ' + (target + 1) + ' of ' + photos.length);
        dot.addEventListener('click', function () { show(target); });
        container.appendChild(dot);
      });
    };

    const show = function (next) {
      index = wrap(next);
      img.classList.add('is-swapping');
      const loader = new Image();
      loader.onload = function () {
        img.src = photos[index];
        img.classList.remove('is-swapping');
      };
      loader.src = photos[index];

      // Left column counts back from the photo, right column counts forward.
      buildDots(prevWrap, [-3, -2, -1]);
      buildDots(nextWrap, [1, 2, 3]);
      preload(index + 1);
      preload(index - 1);
    };

    slideStep = function (step) { show(index + step); };
    document.querySelector('.carousel-prev').addEventListener('click', function () { slideStep(-1); });
    document.querySelector('.carousel-next').addEventListener('click', function () { slideStep(1); });
    onSwipe(slideshow, slideStep);
    show(0);
  }

  /* ---------- Collage ---------- */

  // Split one group (colour or black & white) into blocks, at most two photos
  // per line:
  //   'feature' = one large photo with two small ones stacked beside it
  //               (the two small heights add up to the large one),
  //   'pair'    = two photos side by side,
  //   'single'  = one photo (only for a group of one).
  // Features and pairs alternate for variety, starting with a feature.
  function planGroup(n) {
    if (n === 1) { return ['single']; }
    // Pick f features and p pairs with 3f + 2p = n, as balanced as possible.
    let best = null;
    for (let f = n % 2; 3 * f <= n; f += 2) {
      const p = (n - 3 * f) / 2;
      const d = Math.abs(f - p);
      if (!best || d < best.d || (d === best.d && f > best.f)) { best = { f: f, p: p, d: d }; }
    }
    const kinds = [];
    let f = best.f;
    let p = best.p;
    while (f > 0 || p > 0) {
      if (f > 0) { kinds.push('feature'); f--; }
      if (p > 0) { kinds.push('pair'); p--; }
    }
    return kinds;
  }

  const SIZE = { feature: 3, pair: 2, single: 1 };
  const collage = document.getElementById('photo-collage');
  let offset = 0;
  let features = 0;

  [colour, mono].forEach(function (group) {
    if (!group.length) { return; }
    let i = 0;

    planGroup(group.length).forEach(function (kind) {
      // Large photos alternate sides: left, right, left, ...
      const mirror = kind === 'feature' && features % 2 === 1;
      if (kind === 'feature') { features++; }

      const block = document.createElement('div');
      block.className = 'collage-block is-' + kind + (mirror ? ' is-mirror' : '');

      for (let k = 0; k < SIZE[kind]; k++, i++) {
        const idx = offset + i;
        // The large photo is the first of its block, or the middle one when it
        // sits on the right, so the photos still read in order.
        const big = kind === 'feature' && k === (mirror ? 1 : 0);
        const tile = document.createElement('button');
        tile.type = 'button';
        tile.className = 'collage-item' + (big ? ' is-big' : '');
        tile.setAttribute('aria-label', 'Open photo ' + (idx + 1) + ' of ' + photos.length);

        const pic = document.createElement('img');
        pic.src = photos[idx];
        pic.alt = '';
        pic.width = 1400;
        pic.height = 935;
        pic.decoding = 'async';
        if (idx === 0) { pic.fetchPriority = 'high'; } else if (idx > 5) { pic.loading = 'lazy'; }
        tile.appendChild(pic);

        tile.addEventListener('click', function () { openViewer(idx, tile); });
        block.appendChild(tile);
      }

      collage.appendChild(block);
    });

    offset += group.length;
  });

  /* ---------- Viewer for collage photos ---------- */

  const viewer = document.getElementById('lightbox');
  const viewerImg = document.getElementById('lightbox-image');
  const viewerCount = document.getElementById('lightbox-count');
  const viewerCaption = document.getElementById('lightbox-caption');
  const viewerClose = viewer.querySelector('.lightbox-close');
  let viewerIndex = 0;
  let returnFocus = null;

  function viewerShow(i) {
    viewerIndex = wrap(i);
    viewerImg.src = photos[viewerIndex];
    viewerCount.textContent = (viewerIndex + 1) + ' / ' + photos.length;
    viewerCaption.textContent = notes[viewerIndex];
    viewerCaption.hidden = !notes[viewerIndex];
    viewerImg.alt = notes[viewerIndex] || 'Photography by Nikolas Xiros';
    preload(viewerIndex + 1);
    preload(viewerIndex - 1);
  }

  function openViewer(i, from) {
    returnFocus = from;
    viewerShow(i);
    viewer.hidden = false;
    document.body.style.overflow = 'hidden';
    viewerClose.focus();
  }

  function closeViewer() {
    viewer.hidden = true;
    document.body.style.overflow = '';
    if (returnFocus) { returnFocus.focus(); }
  }

  viewerClose.addEventListener('click', closeViewer);
  viewer.querySelector('.lightbox-prev').addEventListener('click', function () { viewerShow(viewerIndex - 1); });
  viewer.querySelector('.lightbox-next').addEventListener('click', function () { viewerShow(viewerIndex + 1); });
  // Clicking the dark backdrop (not the photo or a button) closes the viewer.
  viewer.addEventListener('click', function (e) {
    if (e.target === viewer || e.target.classList.contains('lightbox-figure')) { closeViewer(); }
  });
  onSwipe(viewer, function (step) { viewerShow(viewerIndex + step); });

  /* ---------- Layout switch (only when slideshow: true) ---------- */

  const tabs = document.querySelectorAll('.gallery-view-btn');
  const panels = { collage: collage, slideshow: slideshow };

  function setView(view) {
    tabs.forEach(function (t) {
      const on = t.getAttribute('data-view') === view;
      t.classList.toggle('is-active', on);
      t.setAttribute('aria-selected', on ? 'true' : 'false');
    });
    Object.keys(panels).forEach(function (k) {
      if (panels[k]) { panels[k].hidden = (k !== view); }
    });
  }

  tabs.forEach(function (t) {
    t.addEventListener('click', function () { setView(t.getAttribute('data-view')); });
  });

  /* ---------- Keyboard ---------- */

  document.addEventListener('keydown', function (e) {
    if (!viewer.hidden) {
      if (e.key === 'Escape') { closeViewer(); }
      else if (e.key === 'ArrowLeft') { viewerShow(viewerIndex - 1); }
      else if (e.key === 'ArrowRight') { viewerShow(viewerIndex + 1); }
      return;
    }
    if (!slideStep || slideshow.hidden) { return; }
    if (e.key === 'ArrowLeft') { slideStep(-1); }
    else if (e.key === 'ArrowRight') { slideStep(1); }
  });
})();
</script>
