---
title: "Personal"
permalink: /Personal.html
# Set to true to bring back the Slideshow view (and the Collage / Slideshow switch).
slideshow: false
---

{% include nav.html %}

---

<section class="section-box personal-section">
  <div class="personal-header">
    <h2 class="section-title">Photography</h2>
    <a class="photo-more" href="https://www.flickr.com/photos/203606562@N02/" target="_blank" rel="noopener">See more of my photos</a>
  </div>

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

  <figure class="pull-quote">
    <blockquote>If you look for a meaning, you'll miss everything that happens.</blockquote>
    <figcaption>— Andrei Tarkovsky</figcaption>
  </figure>
</section>

<!-- Full-screen viewer for collage photos -->
<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Photo viewer" hidden>
  <button class="lightbox-close" type="button" aria-label="Close photo viewer"><i class="fas fa-xmark"></i></button>
  <button class="lightbox-arrow lightbox-prev" type="button" aria-label="Previous photo"><i class="fas fa-chevron-left"></i></button>
  <figure class="lightbox-figure">
    <img id="lightbox-image" src="" alt="Photography by Nikolas Xiros" width="1400" height="935">
    <figcaption class="lightbox-count" id="lightbox-count"></figcaption>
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

  // Colour photos first, then black & white, each kept in list order.
  const colour = files.filter(function (f) { return f.indexOf('Bl_') !== 0; });
  const mono = files.filter(function (f) { return f.indexOf('Bl_') === 0; });
  const photos = colour.concat(mono).map(function (f) { return base + f; });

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

  // Lay out one group (colour or black & white) on a 6-column grid, at most
  // two photos per line. Even groups are plain pairs. Odd groups open with a
  // feature block: one large photo (two lines tall) with two small ones stacked
  // beside it, so no photo is left alone on a line. Every tile is 3:2.
  function planGroup(n, mirror) {
    const blocks = [];
    let left = n;
    if (n === 1) {
      return [{ kind: 'single', size: 1 }];
    }
    if (n % 2 === 1) {
      blocks.push({ kind: 'feature', size: 3, mirror: mirror });
      left -= 3;
    }
    while (left > 0) {
      blocks.push({ kind: 'pair', size: 2 });
      left -= 2;
    }
    return blocks;
  }

  // Which photo of a feature block is the large one: the first, or (mirrored,
  // large photo on the right) the second, so the photos still read in order.
  function isBig(block, k) {
    return block.kind === 'feature' && k === (block.mirror ? 1 : 0);
  }

  const collage = document.getElementById('photo-collage');
  let offset = 0;
  let features = 0;

  [colour, mono].forEach(function (group) {
    if (!group.length) { return; }
    const grid = document.createElement('div');
    grid.className = 'collage-group';
    let i = 0;

    // The first large photo sits on the left, the next on the right, and so on.
    const blocks = planGroup(group.length, features % 2 === 1);
    if (blocks[0].kind === 'feature') { features++; }
    blocks.forEach(function (block) {
      for (let k = 0; k < block.size; k++, i++) {
        const idx = offset + i;
        const big = isBig(block, k);
        const tile = document.createElement('button');
        tile.type = 'button';
        tile.className = 'collage-item' + (big ? ' is-feature' : '');
        // Columns out of 6: large photo 4 (two lines tall), its neighbours 2,
        // a pair 3 each, a lone photo all 6.
        let col = 3;
        if (block.kind === 'feature') { col = big ? 4 : 2; }
        else if (block.kind === 'single') { col = 6; }
        tile.style.setProperty('--col', String(col));
        // On phones: two per line, with the large photo (or a lone one) full width.
        tile.style.setProperty('--col-sm', (big || block.kind === 'single') ? '2' : '1');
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
        grid.appendChild(tile);
      }
    });

    offset += group.length;
    collage.appendChild(grid);
  });

  /* ---------- Viewer for collage photos ---------- */

  const viewer = document.getElementById('lightbox');
  const viewerImg = document.getElementById('lightbox-image');
  const viewerCount = document.getElementById('lightbox-count');
  const viewerClose = viewer.querySelector('.lightbox-close');
  let viewerIndex = 0;
  let returnFocus = null;

  function viewerShow(i) {
    viewerIndex = wrap(i);
    viewerImg.src = photos[viewerIndex];
    viewerCount.textContent = (viewerIndex + 1) + ' / ' + photos.length;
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
