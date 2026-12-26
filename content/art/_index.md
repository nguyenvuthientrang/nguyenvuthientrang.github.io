---
title: "Art"
hero_video: "/images/art/karina-loop.mp4"
hero_video_mobile: "/images/art/karina-loop-mobile.mp4"
hero_poster: "/images/art/karina-loop-poster.jpg"
---

<p style="text-align: center;">A few drawings of mine.</p>

<div class="art-gallery">
  <div class="art-slideshow">
    <a class="is-active" href="/images/art/karina-front.png"><img src="/images/art/karina-front.png" alt="Karina, front view"></a>
    <a href="/images/art/karina-side-left.png"><img src="/images/art/karina-side-left.png" alt="Karina, side view facing right"></a>
    <a href="/images/art/karina-side-right.png"><img src="/images/art/karina-side-right.png" alt="Karina, side view facing left"></a>
  </div>
  <a href="/images/art/drawing-7.jpeg"><img src="/images/art/drawing-7.jpeg" alt="Drawing 7" loading="lazy"></a>
  <a href="/images/art/drawing-6.jpeg"><img src="/images/art/drawing-6.jpeg" alt="Drawing 6" loading="lazy"></a>
  <a href="/images/art/drawing-5.jpeg"><img src="/images/art/drawing-5.jpeg" alt="Drawing 5" loading="lazy"></a>
  <a href="/images/art/drawing-1.jpeg"><img src="/images/art/drawing-1.jpeg" alt="Drawing 1" loading="lazy"></a>
  <a href="/images/art/drawing-3.jpeg"><img src="/images/art/drawing-3.jpeg" alt="Drawing 2" loading="lazy"></a>
  <a href="/images/art/drawing-4.jpeg"><img src="/images/art/drawing-4.jpeg" alt="Drawing 3" loading="lazy"></a>
  <a href="/images/art/drawing-2.jpeg"><img src="/images/art/drawing-2.jpeg" alt="Drawing 4" loading="lazy"></a>
</div>

<div class="art-viewer" role="dialog" aria-modal="true" aria-label="Karina 3D art" hidden>
  <div class="art-viewer-track">
    <div class="art-viewer-slide"><a href="/images/art/karina-front.png"><img src="/images/art/karina-front.png" alt="Karina, front view"></a></div>
    <div class="art-viewer-slide"><a href="/images/art/karina-side-left.png"><img src="/images/art/karina-side-left.png" alt="Karina, side view facing right"></a></div>
    <div class="art-viewer-slide"><a href="/images/art/karina-side-right.png"><img src="/images/art/karina-side-right.png" alt="Karina, side view facing left"></a></div>
    <div class="art-viewer-slide"><a href="/images/art/karina-material-preview.png"><img src="/images/art/karina-material-preview.png" alt="Karina, material preview" loading="lazy"></a></div>
    <div class="art-viewer-slide"><a href="/images/art/karina-closeup.png"><img src="/images/art/karina-closeup.png" alt="Karina, close-up" loading="lazy"></a></div>
    <div class="art-viewer-slide"><a href="/images/art/karina-loop.mp4"><video muted loop playsinline preload="none" poster="/images/art/karina-loop-poster.jpg" aria-label="Karina, looping close-up animation"><source src="/images/art/karina-loop-mobile.mp4" type="video/mp4" media="(max-width: 900px)"><source src="/images/art/karina-loop.mp4" type="video/mp4"></video></a></div>
  </div>
  <button class="art-viewer-btn art-viewer-close" type="button" aria-label="Close"><svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><line x1="6" y1="6" x2="18" y2="18"></line><line x1="18" y1="6" x2="6" y2="18"></line></svg></button>
  <button class="art-viewer-btn art-viewer-prev" type="button" aria-label="Previous"><svg viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="15 6 9 12 15 18"></polyline></svg></button>
  <button class="art-viewer-btn art-viewer-next" type="button" aria-label="Next"><svg viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="9 6 15 12 9 18"></polyline></svg></button>
  <div class="art-viewer-count" aria-live="polite"></div>
</div>

<style>
.art-gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  margin-top: 1.5rem;
}
.art-gallery img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 6px;
  display: block;
}
/* One full-width row that crossfades between its images. */
.art-slideshow {
  grid-column: 1 / -1;
  position: relative;
  aspect-ratio: 16 / 9;
  border-radius: 6px;
  overflow: hidden;
  background: #000;
}
.art-slideshow a {
  position: absolute;
  inset: 0;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.4s ease;
}
.art-slideshow a.is-active {
  opacity: 1;
  pointer-events: auto;
}
.art-slideshow img { border-radius: 0; }
@media (prefers-reduced-motion: reduce) {
  .art-slideshow a { transition: none; }
}
/* Viewer that opens from the slideshow: swipe or use the arrows to move between pieces. */
.art-viewer {
  position: fixed;
  inset: 0;
  z-index: 1000;
  background: rgba(0, 0, 0, 0.94);
}
.art-viewer[hidden] { display: none; }
.art-viewer-track {
  display: flex;
  width: 100%;
  height: 100%;
  overflow-x: auto;
  overflow-y: hidden;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  overscroll-behavior: contain;
}
.art-viewer-track::-webkit-scrollbar { display: none; }
.art-viewer-slide {
  flex: 0 0 100%;
  height: 100%;
  box-sizing: border-box;
  padding: 56px 72px;
  scroll-snap-align: center;
  scroll-snap-stop: always;
  display: flex;
  align-items: center;
  justify-content: center;
}
.art-viewer-slide a {
  display: flex;
  max-width: 100%;
  max-height: 100%;
  line-height: 0;
  cursor: zoom-in;
}
.art-viewer-slide img,
.art-viewer-slide video {
  display: block;
  max-width: 100%;
  max-height: calc(100vh - 112px);
  max-height: calc(100svh - 112px);
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 6px;
}
.art-viewer-btn {
  position: absolute;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  padding: 0;
  border: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
  cursor: pointer;
  transition: background 150ms, opacity 150ms;
}
.art-viewer-btn:hover { background: rgba(255, 255, 255, 0.28); }
.art-viewer-btn:disabled { opacity: 0.25; cursor: default; background: rgba(255, 255, 255, 0.12); }
.art-viewer-close { top: 12px; right: 12px; }
.art-viewer-prev { left: 12px; top: 50%; transform: translateY(-50%); }
.art-viewer-next { right: 12px; top: 50%; transform: translateY(-50%); }
.art-viewer-count {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 16px;
  text-align: center;
  color: rgba(255, 255, 255, 0.75);
  font-size: 14px;
  pointer-events: none;
}
@media (max-width: 600px) {
  .art-viewer-slide { padding: 64px 12px; }
  .art-viewer-slide img, .art-viewer-slide video { max-height: calc(100vh - 128px); max-height: calc(100svh - 128px); }
  .art-viewer-prev, .art-viewer-next { top: auto; bottom: 8px; transform: none; }
}
@media (max-width: 600px) {
  .art-gallery { grid-template-columns: 1fr; }
}
</style>

<script>
(function () {
  var slides = document.querySelectorAll('.art-slideshow a');
  if (slides.length < 2) return;
  var i = 0;
  setInterval(function () {
    if (document.hidden) return;
    slides[i].classList.remove('is-active');
    i = (i + 1) % slides.length;
    slides[i].classList.add('is-active');
  }, 1000);
})();
</script>
<script>
(function () {
  var viewer = document.querySelector('.art-viewer');
  var openers = document.querySelectorAll('.art-slideshow a');
  if (!viewer || !openers.length) return;
  var track = viewer.querySelector('.art-viewer-track');
  var slides = viewer.querySelectorAll('.art-viewer-slide');
  var video = viewer.querySelector('video');
  var prev = viewer.querySelector('.art-viewer-prev');
  var next = viewer.querySelector('.art-viewer-next');
  var count = viewer.querySelector('.art-viewer-count');
  var lastFocus = null;
  function current() { return Math.round(track.scrollLeft / track.clientWidth) || 0; }
  function update() {
    var i = current();
    prev.disabled = i <= 0;
    next.disabled = i >= slides.length - 1;
    count.textContent = (i + 1) + ' / ' + slides.length;
    // Only run the video while its slide is the one on screen.
    if (slides[i].contains(video)) { var p = video.play(); if (p) p.catch(function () {}); }
    else video.pause();
  }
  function go(i, smooth) {
    i = Math.max(0, Math.min(slides.length - 1, i));
    track.scrollTo({ left: i * track.clientWidth, behavior: smooth ? 'smooth' : 'auto' });
  }
  function open(i) {
    lastFocus = document.activeElement;
    viewer.hidden = false;
    // The extra pieces are lazy so they cost nothing until the viewer is opened; fetch them all now.
    Array.prototype.forEach.call(viewer.querySelectorAll('img'), function (img) { img.loading = 'eager'; });
    document.documentElement.style.overflow = 'hidden';
    go(i, false);
    update();
    viewer.querySelector('.art-viewer-close').focus();
  }
  function close() {
    viewer.hidden = true;
    document.documentElement.style.overflow = '';
    video.pause();
    if (lastFocus && lastFocus.focus) lastFocus.focus();
  }
  // Always start from the first piece, whichever slideshow image was clicked.
  Array.prototype.forEach.call(openers, function (a) {
    a.addEventListener('click', function (e) { e.preventDefault(); open(0); });
  });
  prev.addEventListener('click', function () { go(current() - 1, true); });
  next.addEventListener('click', function () { go(current() + 1, true); });
  viewer.querySelector('.art-viewer-close').addEventListener('click', close);
  // Clicking the dark area around a piece closes the viewer.
  track.addEventListener('click', function (e) {
    if (e.target === track || e.target.classList.contains('art-viewer-slide')) close();
  });
  track.addEventListener('scroll', update);
  window.addEventListener('resize', function () { if (!viewer.hidden) go(current(), false); });
  document.addEventListener('keydown', function (e) {
    if (viewer.hidden) return;
    if (e.key === 'Escape') close();
    else if (e.key === 'ArrowLeft') { e.preventDefault(); go(current() - 1, true); }
    else if (e.key === 'ArrowRight') { e.preventDefault(); go(current() + 1, true); }
  });
})();
</script>
