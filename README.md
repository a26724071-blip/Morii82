
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080808">
<meta name="description" content="MORII_82 — A digital art collection exploring imagination, beauty and infinity.">
<title>MORII_82 | Digital Art Gallery</title>

<style>
:root {
  --black: #080808;
  --gold: #d8b45b;
  --gold-light: #f0d99a;
  --muted: #aaa18e;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--black);
  color: #fff;
  font-family: Georgia, serif;
  line-height: 1.7;
}

a { color: inherit; text-decoration: none; }

header {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba(8,8,8,.95);
  border-bottom: 1px solid rgba(216,180,91,.25);
  backdrop-filter: blur(12px);
  padding: 12px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand img {
  width: 43px;
  height: 43px;
  object-fit: contain;
}

.brand span {
  color: var(--gold);
  letter-spacing: 3px;
  font-size: 19px;
}

nav {
  display: flex;
  gap: 25px;
  font-family: Arial, sans-serif;
  font-size: 12px;
  letter-spacing: 2px;
}

nav a:hover { color: var(--gold); }

.hero {
  min-height: 75vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 70px 20px;
  background:
    radial-gradient(ellipse at center, #292013 0%, #080808 68%);
}

.eyebrow {
  color: var(--gold);
  letter-spacing: 5px;
  font: 11px Arial, sans-serif;
  margin-bottom: 25px;
}

.hero h1 {
  font-size: clamp(42px, 9vw, 88px);
  color: var(--gold-light);
  letter-spacing: 9px;
  line-height: 1.2;
}

.hero p {
  color: var(--muted);
  max-width: 550px;
  margin: 22px auto 30px;
  font-size: 16px;
}

.gold-button {
  display: inline-block;
  padding: 13px 30px;
  border: 1px solid var(--gold);
  color: var(--gold);
  font: 12px Arial, sans-serif;
  letter-spacing: 3px;
  transition: .3s;
}

.gold-button:hover {
  background: var(--gold);
  color: #080808;
}

section.content {
  max-width: 1100px;
  margin: auto;
  padding: 85px 22px;
}

.section-title {
  text-align: center;
  margin-bottom: 45px;
}

.section-title h2 {
  color: var(--gold-light);
  font-size: 34px;
  letter-spacing: 4px;
}

.section-title p {
  color: var(--muted);
  font: 11px Arial, sans-serif;
  letter-spacing: 3px;
  margin-top: 10px;
}

.art-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0,1fr));
  gap: 35px;
}

.art-card {
  text-align: center;
  padding-bottom: 25px;
  border: 1px solid rgba(216,180,91,.22);
  background: #10100e;
  overflow: hidden;
  transition: .3s;
}

.art-card:hover {
  border-color: var(--gold);
  transform: translateY(-5px);
}

.art-card img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  cursor: zoom-in;
  transition: transform .5s;
}

.art-card:hover img { transform: scale(1.025); }

.art-card h3 {
  color: var(--gold-light);
  font-size: 19px;
  letter-spacing: 2px;
  margin: 22px 10px 8px;
}

.art-card p {
  color: var(--muted);
  font: 13px Arial, sans-serif;
  padding: 0 15px;
}

.number {
  color: var(--gold);
  font: 11px Arial, sans-serif;
  letter-spacing: 3px;
  margin-top: 15px;
}

.about {
  text-align: center;
  background: linear-gradient(180deg, #080808, #17130b, #080808);
}

.about p {
  max-width: 650px;
  margin: auto;
  color: #c1b9a7;
  font-size: 17px;
}

.contact {
  text-align: center;
  border-top: 1px solid rgba(216,180,91,.2);
}

.contact p {
  color: var(--muted);
  margin: 15px 0 25px;
}

footer {
  text-align: center;
  padding: 35px 15px;
  border-top: 1px solid rgba(216,180,91,.25);
  color: var(--muted);
  font: 11px Arial, sans-serif;
  letter-spacing: 2px;
}

footer strong { color: var(--gold); }

/* FULL SCREEN IMAGE VIEWER */

.lightbox {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(0,0,0,.97);
  align-items: center;
  justify-content: center;
  padding: 55px 15px 25px;
}

.lightbox.active { display: flex; }

.lightbox img {
  max-width: 95%;
  max-height: 85vh;
  object-fit: contain;
  border: 1px solid var(--gold);
  box-shadow: 0 0 35px rgba(216,180,91,.12);
}

.close-lightbox {
  position: absolute;
  top: 12px;
  right: 22px;
  background: transparent;
  border: none;
  color: var(--gold);
  font-size: 42px;
  cursor: pointer;
}

@media(max-width:700px) {
  header { padding: 12px 4%; }
  .brand span { font-size: 15px; }
  nav { gap: 12px; font-size: 10px; }
  .hero { min-height: 65vh; }
  .hero h1 { letter-spacing: 4px; }
  .art-grid { grid-template-columns: 1fr; }
  section.content { padding: 65px 17px; }
}
</style>
</head>

<body>

<header>
  <a class="brand" href="#home">
    <img src="assets/morii-logo.png" alt="MORII_82 Logo">
    <span>MORII_82</span>
  </a>

  <nav>
    <a href="#home">HOME</a>
    <a href="#gallery">GALLERY</a>
    <a href="#about">ABOUT</a>
  </nav>
</header>

<main>

<section class="hero" id="home">
  <div class="eyebrow">WELCOME TO THE ART EXPERIENCE</div>
  <h1>MORII_82</h1>
  <p>
    Beyond imagination. Beyond reality.
    Discover a universe where digital art meets infinite creativity.
  </p>
  <a class="gold-button" href="#gallery">EXPLORE THE COLLECTION</a>
</section>

<section class="content" id="gallery">
  <div class="section-title">
    <h2>THE COLLECTION</h2>
    <p>ART • VISION • INFINITY</p>
  </div>

  <div class="art-grid">

    <article class="art-card">
      <img
        src="assets/golden-universe.png"
        alt="The Golden Universe"
        loading="lazy">
      <div class="number">ARTWORK NO. 001</div>
      <h3>THE GOLDEN UNIVERSE</h3>
      <p>Where nature meets infinity. A golden vision beyond the stars.</p>
    </article>

    <article class="art-card">
      <img
        src="assets/golden-phoenix.png"
        alt="The Golden Phoenix"
        loading="lazy">
      <div class="number">ARTWORK NO. 002</div>
      <h3>THE GOLDEN PHOENIX</h3>
      <p>Born from light, rising beyond the limits of imagination.</p>
    </article>

  </div>
</section>

<section class="content about" id="about">
  <div class="section-title">
    <h2>ABOUT THE VISION</h2>
    <p>THE STORY BEHIND MORII_82</p>
  </div>

  <p>
    MORII_82 is a digital art vision inspired by imagination,
    cosmic beauty and the timeless elegance of gold.
    Each creation tells a story beyond the ordinary.
  </p>
</section>

<section class="content contact" id="contact">
  <div class="section-title">
    <h2>GET IN TOUCH</h2>
    <p>ART CONNECTS US</p>
  </div>
  <p>Interested in the collection? Stay connected with MORII_82.</p>
  <a href="#home" class="gold-button">BACK TO TOP</a>
</section>

</main>

<footer>
  <p><strong>MORII_82</strong></p>
  <p>ART • VISION • INFINITY</p>
  <p style="margin-top:15px">© 2026 MORII_82. ALL RIGHTS RESERVED.</p>
</footer>

<!-- IMAGE LIGHTBOX -->

<div class="lightbox" id="lightbox" aria-modal="true" role="dialog">
  <button class="close-lightbox" id="closeLightbox"
    type="button" aria-label="Close image">&times;</button>
  <img id="lightboxImage" src="" alt="Artwork preview">
</div>
<script>
document.addEventListener("DOMContentLoaded", function () {

  const lightbox = document.getElementById("lightbox");
  const preview = document.getElementById("lightboxImage");
  const closeButton = document.getElementById("closeLightbox");

  const images = document.querySelectorAll(".art-card img");

  images.forEach(function (image) {

    image.addEventListener("click", function () {

      preview.src = image.src;
      preview.alt = image.alt;

      lightbox.classList.add("active");
      document.body.style.overflow = "hidden";

    });

  });

  function closeViewer() {
    lightbox.classList.remove("active");
    preview.src = "";
    document.body.style.overflow = "";
  }

  closeButton.addEventListener("click", closeViewer);

  lightbox.addEventListener("click", function (event) {
    if (event.target === lightbox) {
      closeViewer();
    }
  });

  document.addEventListener("keydown", function (event) {
    if (event.key === "Escape") {
      closeViewer();
    }
  });

});
</script>
</body>
</html>

</script>

</body>
</html>
