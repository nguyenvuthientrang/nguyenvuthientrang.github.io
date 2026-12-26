---
title: "Art"
hero_video: "/images/art/karina-loop.mp4"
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
