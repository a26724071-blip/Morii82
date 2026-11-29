
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#07070a">
  <meta name="description" content="MORII_82 — A futuristic digital art universe exploring golden light, cosmic worlds and imagination.">
  <meta property="og:title" content="MORII_82 | Beyond Imagination">
  <meta property="og:description" content="Discover the digital art universe of MORII_82.">
  <meta property="og:type" content="website">

  <title>MORII_82 | Beyond Imagination</title>

  <style>
    :root {
      --bg: #07070a;
      --panel: #111116;
      --panel-light: #191820;
      --gold: #d7ad59;
      --gold-light: #ffe4a3;
      --text: #f5f0e5;
      --muted: #aaa69c;
      --border: rgba(215,173,89,.25);
      --glow: rgba(215,173,89,.16);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 95px;
    }

    body {
      min-width: 320px;
      background: var(--bg);
      color: var(--text);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.7;
      overflow-x: hidden;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background:
        radial-gradient(ellipse at 50% 0%, rgba(128,91,36,.17), transparent 55%),
        radial-gradient(ellipse at 90% 80%, rgba(65,45,95,.09), transparent 45%);
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font: inherit;
    }

    img {
      max-width: 100%;
    }

    .container {
      width: min(1120px, 90%);
      margin-inline: auto;
    }

    /* HEADER */

    .site-header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(7,7,10,.91);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--border);
    }

    .navbar {
      min-height: 78px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      color: var(--gold-light);
      font-size: 20px;
      font-weight: bold;
      letter-spacing: 3px;
      flex-shrink: 0;
    }

    .brand img {
      width: 43px;
      height: 43px;
      object-fit: contain;
    }

    .nav-links {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 25px;
    }

    .nav-links a {
      color: #d0c8b9;
      font-size: 11px;
      letter-spacing: 1.6px;
      transition: color .25s;
    }

    .nav-links a:hover,
    .nav-links a:focus-visible {
      color: var(--gold-light);
    }

    /* HERO */

    .hero {
      min-height: 610px;
      display: grid;
      grid-template-columns: 1.05fr .95fr;
      align-items: center;
      gap: 55px;
      padding: 80px 0;
      position: relative;
    }

    .hero-copy {
      position: relative;
      z-index: 2;
    }

    .eyebrow {
      color: var(--gold);
      font-size: 10px;
      letter-spacing: 4px;
      text-transform: uppercase;
    }

    .hero h1 {
      margin: 20px 0;
      color: var(--gold-light);
      font-size: clamp(48px, 7vw, 88px);
      line-height: 1.05;
      letter-spacing: 3px;
      font-weight: 700;
      text-shadow: 0 0 35px rgba(215,173,89,.18);
    }

    .hero h1 span {
      color: var(--gold);
      font-style: italic;
    }

    .hero h2 {
      color: #eee5d5;
      font-size: 17px;
      letter-spacing: 4px;
      font-weight: 400;
    }

    .hero-description {
      max-width: 510px;
      margin-top: 20px;
      color: var(--muted);
      font-size: 14px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 13px;
      margin-top: 30px;
    }

    .btn {
      min-height: 46px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 11px 22px;
      border: 1px solid var(--gold);
      font-size: 10px;
      letter-spacing: 1.7px;
      transition: .25s;
    }

    .btn-primary {
      background: var(--gold);
      color: #111;
    }

    .btn-primary:hover {
      background: var(--gold-light);
      box-shadow: 0 0 25px var(--glow);
    }

    .btn-outline {
      color: var(--gold-light);
      background: transparent;
    }

    .btn-outline:hover {
      background: rgba(215,173,89,.1);
    }

    .hero-art {
      position: relative;
      isolation: isolate;
    }

    .hero-art::before {
      content: "";
      position: absolute;
      inset: -18px;
      z-index: -1;
      border: 1px solid rgba(215,173,89,.2);
      transform: rotate(3deg);
    }

    .hero-art img {
      width: 100%;
      display: block;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      border: 1px solid var(--border);
      box-shadow: 0 20px 70px #000;
    }

    /* GENERAL SECTIONS */

    .section {
      padding: 90px 0;
    }

    .section-heading {
      text-align: center;
      margin-bottom: 42px;
    }

    .section-heading h2 {
      margin-top: 9px;
      color: var(--gold-light);
      font-size: clamp(29px, 5vw, 42px);
      letter-spacing: 3px;
      font-weight: 400;
    }

    .section-heading p {
      margin-top: 10px;
      color: var(--muted);
      font-size: 13px;
    }

    .gold-line {
      width: 65px;
      height: 1px;
      margin: 17px auto 0;
      background: var(--gold);
      box-shadow: 0 0 12px var(--gold);
    }

    /* GALLERY */

    .gallery {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 28px;
    }

    .art-card {
      overflow: hidden;
      background: linear-gradient(145deg, var(--panel-light), #0c0c11);
      border: 1px solid var(--border);
      transition: transform .3s, border-color .3s, box-shadow .3s;
    }

    .art-card:hover {
      transform: translateY(-6px);
      border-color: var(--gold);
      box-shadow: 0 15px 40px rgba(0,0,0,.4);
    }

    .art-open {
      display: block;
      width: 100%;
      padding: 10px 10px 0;
      border: 0;
      background: transparent;
      cursor: zoom-in;
      text-align: left;
    }

    .art-open img {
      display: block;
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      background: #17171d;
      transition: filter .3s;
    }

    .art-open:hover img {
      filter: brightness(1.08);
    }

    .art-open:focus-visible {
      outline: 2px solid var(--gold-light);
      outline-offset: -3px;
    }

    .art-info {
      padding: 19px 20px 23px;
    }

    .art-number {
      color: var(--gold);
      font-size: 10px;
      letter-spacing: 3px;
    }

    .art-info h3 {
      margin-top: 7px;
      color: var(--gold-light);
      font-size: 22px;
      font-weight: 400;
    }

    .art-info p {
      margin-top: 7px;
      color: var(--muted);
      font-size: 13px;
    }

    .art-status {
      display: inline-block;
      margin-top: 15px;
      padding: 5px 10px;
      border: 1px solid var(--border);
      color: var(--gold);
      font-size: 9px;
      letter-spacing: 1.5px;
    }

    /* STORY */

    .story {
      padding: 70px 20px;
      text-align: center;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      background: linear-gradient(110deg, rgba(215,173,89,.07), transparent);
    }

    .story h2 {
      margin-top: 12px;
      color: var(--gold-light);
      font-size: clamp(27px, 5vw, 39px);
      font-weight: 400;
    }

    .story p {
      max-width: 750px;
      margin: 20px auto;
      color: #c9c1b2;
      font-size: 15px;
    }

    .signature {
      margin-top: 22px;
      color: var(--gold);
      font-size: 25px;
      font-style: italic;
    }

    /* ABOUT */

    .about-box {
      display: grid;
      grid-template-columns: 160px 1fr;
      align-items: center;
      gap: 35px;
      max-width: 820px;
      margin: auto;
      padding: 35px;
      border: 1px solid var(--border);
      background: linear-gradient(145deg, rgba(215,173,89,.07), rgba(20,20,25,.5));
    }

    .about-logo {
      width: 150px;
      height: 150px;
      object-fit: contain;
      margin: auto;
    }

    .about-box h3 {
      margin: 8px 0;
      color: var(--gold-light);
      font-size: 27px;
      font-weight: 400;
    }

    .about-box p {
      color: #c4bdaf;
      font-size: 14px;
    }

    /* COLLECTION */

    .collection-box {
      max-width: 850px;
      margin: auto;
      padding: 45px 25px;
      text-align: center;
      border: 1px solid var(--border);
      background: radial-gradient(ellipse at center, rgba(215,173,89,.1), transparent 70%);
    }

    .collection-symbol {
      color: var(--gold);
      font-size: 43px;
    }

    .collection-box h3 {
      margin-top: 10px;
      color: var(--gold-light);
      font-size: 22px;
      letter-spacing: 2px;
    }

    .collection-box p {
      max-width: 570px;
      margin: 14px auto;
      color: var(--muted);
      font-size: 13px;
    }

    /* CONTACT */

    .contact-area {
      text-align: center;
      color: var(--muted);
      font-size: 14px;
    }

    /* FOOTER */

    .site-footer {
      padding: 35px 0;
      border-top: 1px solid var(--border);
      background: #08080b;
      text-align: center;
    }

    .footer-brand {
      color: var(--gold);
      font-size: 19px;
      font-weight: bold;
      letter-spacing: 4px;
    }

    .site-footer p {
      margin-top: 8px;
      color: #858078;
      font-size: 11px;
    }

    /* IMAGE VIEWER */

    [hidden] {
      display: none !important;
    }

    .lightbox {
      position: fixed;
      inset: 0;
      z-index: 9999;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 65px 16px 25px;
      background: rgba(0,0,0,.97);
      backdrop-filter: blur(12px);
    }

    .lightbox-content {
      max-width: 100%;
      max-height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .lightbox-image {
      display: block;
      max-width: min(94vw, 1100px);
      max-height: 82vh;
      object-fit: contain;
      border: 1px solid var(--gold);
      box-shadow: 0 0 40px rgba(215,173,89,.15);
    }

    .close-lightbox {
      position: absolute;
      top: 12px;
      right: 20px;
      width: 48px;
      height: 48px;
      display: grid;
      place-items: center;
      border: 1px solid var(--border);
      border-radius: 50%;
      background: #111;
      color: var(--gold-light);
      font-size: 32px;
      line-height: 1;
      cursor: pointer;
    }

    .close-lightbox:hover {
      background: #292016;
      border-color: var(--gold);
    }

    /* ACCESSIBILITY */

    :focus-visible {
      outline: 2px solid var(--gold-light);
      outline-offset: 4px;
    }

    .skip-link {
      position: absolute;
      left: 10px;
      top: -100px;
      z-index: 10000;
      padding: 10px;
      background: var(--gold);
      color: #111;
    }

    .skip-link:focus {
      top: 10px;
    }

    /* RESPONSIVE */

    @media (max-width: 760px) {
      .navbar {
        flex-direction: column;
        justify-content: center;
        padding: 13px 0;
        gap: 12px;
      }

      .nav-links {
        justify-content: center;
        gap: 12px 18px;
      }

      .nav-links a {
        font-size: 10px;
      }

      .hero {
        grid-template-columns: 1fr;
        min-height: auto;
        padding: 65px 0;
        gap: 42px;
      }

      .hero-copy {
        text-align: center;
      }

      .hero-description {
        margin-inline: auto;
      }

      .hero-actions {
        justify-content: center;
      }

      .hero-art {
        width: min(100%, 520px);
        margin: auto;
      }

      .gallery {
        grid-template-columns: 1fr;
      }

      .section {
        padding: 65px 0;
      }

      .about-box {
        grid-template-columns: 1fr;
        text-align: center;
        gap: 20px;
        padding: 25px 20px;
      }

      .about-logo {
        width: 115px;
        height: 115px;
      }
    }

    @media (max-width: 380px) {
      .brand {
        font-size: 17px;
      }

      .nav-links {
        gap: 10px;
      }

      .nav-links a {
        font-size: 9px;
        letter-spacing: 1px;
      }

      .hero h1 {
        font-size: 43px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }

      *,
      *::before,
      *::after {
        transition-duration: .01ms !important;
        animation-duration: .01ms !important;
      }
    }
  </style>
</head>

<body>

  <a class="skip-link" href="#main">Skip to content</a>

  <!-- HEADER -->
  <header class="site-header">
    <div class="container navbar">

      <a class="brand" href="#home" aria-label="MORII_82 Home">
        <img src="assets/morii-logo.png" alt="">
        <span>MORII_82</span>
      </a>

      <nav class="nav-links" aria-label="Main navigation">
        <a href="#home">HOME</a>
        <a href="#gallery">GALLERY</a>
        <a href="#story">STORY</a>
        <a href="#about">ABOUT</a>
        <a href="#collection">COLLECTION</a>
        <a href="#contact">CONTACT</a>
      </nav>

    </div>
  </header>

  <main id="main">

    <!-- HERO -->
    <section class="container hero" id="home">

      <div class="hero-copy">

        <div class="eyebrow">
          Independent Digital Art · Collection 01
        </div>

        <h1>
          MORII_<span>82</span>
        </h1>

        <h2>BEYOND IMAGINATION</h2>

        <p class="hero-description">
          Enter an imagined universe where cosmic wonder meets golden mythology.
          Discover visual stories inspired by rebirth, mystery and the beauty
          of worlds beyond our own.
        </p>

        <div class="hero-actions">
          <a class="btn btn-primary" href="#gallery">
            EXPLORE ARTWORKS
          </a>

          <a class="btn btn-outline" href="#about">
            DISCOVER MORII
          </a>
        </div>

      </div>

      <div class="hero-art">
        <img
          src="assets/golden-universe.png"
          alt="Golden Universe — a luminous golden tree in a cosmic world"
          fetchpriority="high"
        >
      </div>

    </section>

    <!-- GALLERY -->
    <section class="section" id="gallery">
      <div class="container">

        <div class="section-heading">
          <div class="eyebrow">Selected Works · 2026</div>
          <h2>THE COLLECTION</h2>
          <div class="gold-line"></div>
          <p>Two visions. One creative universe.</p>
        </div>

        <div class="gallery">

          <!-- ARTWORK 01 -->
          <article class="art-card">

            <button
              class="art-open"
              type="button"
              data-art-image="assets/golden-universe.png"
              data-art-alt="The Golden Universe — a luminous golden tree in a cosmic world"
              aria-label="Open Golden Universe artwork"
            >
              <img
                src="assets/golden-universe.png"
                alt="Golden Universe digital artwork"
                loading="lazy"
              >
            </button>

            <div class="art-info">
              <div class="art-number">ARTWORK 001</div>
              <h3>The Golden Universe</h3>
              <p>
                A symbol of life, wonder and eternity — a golden tree
                at the heart of an endless cosmos.
              </p>
              <span class="art-status">PORTFOLIO PREVIEW</span>
            </div>

          </article>

          <!-- ARTWORK 02 -->
          <article class="art-card">

            <button
              class="art-open"
              type="button"
              data-art-image="assets/golden-phoenix.png"
              data-art-alt="The Golden Phoenix — a radiant phoenix soaring through a cosmic sky"
              aria-label="Open Golden Phoenix artwork"
            >
              <img
                src="assets/golden-phoenix.png"
                alt="Golden Phoenix digital artwork"
                loading="lazy"
              >
            </button>

            <div class="art-info">
              <div class="art-number">ARTWORK 002</div>
              <h3>The Golden Phoenix</h3>
              <p>
                Born from the ashes, rising beyond the stars.
                A vision of renewal, courage and transformation.
              </p>
              <span class="art-status">PORTFOLIO PREVIEW</span>
            </div>

          </article>

        </div>
      </div>
    </section>

    <!-- STORY -->
    <section class="story" id="story">

      <div class="eyebrow">The Vision</div>

      <h2>Dream · Create · Collect</h2>

      <p>
        Every artwork is a window into a universe of its own.
        The Golden Universe celebrates the wonder of creation;
        The Golden Phoenix carries the promise of beginning again.
        Together, they open the first chapter of the MORII_82 visual world.
      </p>

      <div class="signature">MORII_82</div>

    </section>

    <!-- ABOUT -->
    <section class="section" id="about">
      <div class="container">

        <div class="section-heading">
          <div class="eyebrow">The Creative Identity</div>
          <h2>ABOUT MORII_82</h2>
          <div class="gold-line"></div>
        </div>

        <div class="about-box">

          <img
            class="about-logo"
            src="assets/morii-logo.png"
            alt="MORII_82 golden logo"
            loading="lazy"
          >

          <div>
            <div class="eyebrow">The Artist</div>
            <h3>MORII_82</h3>

            <p>
              An independent digital-art identity exploring fantasy,
              cosmic landscapes and golden visual symbolism.
              These works are part of an evolving creative practice
              built around imagination and digital expression.
            </p>
          </div>

        </div>

      </div>
    </section>

    <!-- COLLECTION STATUS -->
    <section class="section" id="collection">
      <div class="container">

        <div class="section-heading">
          <div class="eyebrow">The Next Chapter</div>
          <h2>DIGITAL COLLECTION</h2>
          <div class="gold-line"></div>
        </div>

        <div class="collection-box">

          <div class="collection-symbol">✧</div>

          <h3>THE MORII_82 UNIVERSE</h3>

          <p>
            Our digital art collection is being prepared.
            Official NFT details and marketplace links
            will be announced when the collection is ready.
          </p>

          <span class="art-status">NFT PREPARATION</span>

        </div>

      </div>
    </section>

    <!-- CONTACT -->
    <section class="section" id="contact">
      <div class="container">

        <div class="section-heading">
          <div class="eyebrow">Let's Connect</div>
          <h2>CONTACT</h2>
          <div class="gold-line"></div>
        </div>

        <div class="contact-area">
          <p>
            For collaborations, creative projects and future inquiries.
          </p>
          <p>
            Official contact information will be added soon.
          </p>
        </div>

      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container">

      <div class="footer-brand">MORII_82</div>

      <p>BEYOND IMAGINATION</p>

      <p>© 2026 MORII_82 · ALL RIGHTS RESERVED</p>

    </div>
  </footer>

  <!-- IMAGE VIEWER -->
  <div
    class="lightbox"
    id="lightbox"
    role="dialog"
    aria-modal="true"
    aria-label="Artwork image viewer"
    aria-hidden="true"
    hidden
  >

    <button
      class="close-lightbox"
      id="closeLightbox"
      type="button"
      aria-label="Close image viewer"
    >&times;</button>

    <div class="lightbox-content">
      <img
        class="lightbox-image"
        id="lightboxImage"
        src=""
        alt=""
      >
    </div>

  </div>

  <!-- JAVASCRIPT -->
  <script>
    (function () {
      "use strict";

      const lightbox = document.getElementById("lightbox");
      const preview = document.getElementById("lightboxImage");
      const closeButton = document.getElementById("closeLightbox");
      const artButtons = document.querySelectorAll(".art-open");

      if (!lightbox || !preview || !closeButton || !artButtons.length) {
        console.error("MORII_82: Image viewer elements are missing.");
        return;
      }

      let lastFocusedElement = null;
      let previousBodyOverflow = "";

      function openViewer(button) {
        const imagePath = button.getAttribute("data-art-image");
        const imageAlt = button.getAttribute("data-art-alt") || "Artwork preview";

        if (!imagePath) {
          console.error("MORII_82: Artwork image path is missing.");
          return;
        }

        lastFocusedElement = button;
        previousBodyOverflow = document.body.style.overflow;

        preview.src = imagePath;
        preview.alt = imageAlt;

        lightbox.hidden = false;
        lightbox.setAttribute("aria-hidden", "false");
        document.body.style.overflow = "hidden";

        closeButton.focus();
      }

      function closeViewer() {
        if (lightbox.hidden) {
          return;
        }

        lightbox.hidden = true;
        lightbox.setAttribute("aria-hidden", "true");

        preview.removeAttribute("src");
        preview.alt = "";

        document.body.style.overflow = previousBodyOverflow;

        if (lastFocusedElement) {
          lastFocusedElement.focus();
          lastFocusedElement = null;
        }
      }

      artButtons.forEach(function (button) {
        button.addEventListener("click", function () {
          openViewer(button);
        });
      });

      closeButton.addEventListener("click", closeViewer);

      lightbox.addEventListener("click", function (event) {
        if (event.target === lightbox) {
          closeViewer();
        }
      });

      document.addEventListener("keydown", function (event) {

        if (lightbox.hidden) {
          return;
        }

        if (event.key === "Escape") {
          event.preventDefault();
          closeViewer();
          return;
        }

        if (event.key === "Tab") {
          event.preventDefault();
          closeButton.focus();
        }

      });

    })();
  </script>

</body>
</html>
