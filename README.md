
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#07070a">
  <meta name="description" content="MORII_82 — A futuristic digital art universe. Discover Golden Universe and Golden Phoenix.">
  <title>MORII_82 | Beyond Imagination</title>

  <style>
    :root {
      --bg: #07070a;
      --gold: #d7ad59;
      --gold-light: #ffe2a0;
      --muted: #a7a5a1;
      --panel: #111116;
      --border: rgba(215,173,89,.25);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 85px;
    }

    body {
      background: var(--bg);
      color: #f5f2eb;
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.7;
      overflow-x: hidden;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -2;
      pointer-events: none;
      background:
        radial-gradient(ellipse at 50% 15%, rgba(128,91,36,.13), transparent 55%),
        radial-gradient(ellipse at 90% 80%, rgba(70,50,100,.10), transparent 45%),
        #07070a;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font: inherit;
    }

    .container {
      width: min(1120px, 90%);
      margin: auto;
    }

    /* HEADER */

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(7,7,10,.88);
      backdrop-filter: blur(18px);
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
      font-size: 21px;
      font-weight: bold;
      letter-spacing: 3px;
    }

    .brand img {
      width: 43px;
      height: 43px;
      object-fit: contain;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 29px;
    }

    .nav-links a {
      color: #c8c1b4;
      font-size: 12px;
      letter-spacing: 1.8px;
      transition: .3s;
    }

    .nav-links a:hover {
      color: var(--gold-light);
    }

    .nav-cta {
      border: 1px solid var(--gold);
      padding: 9px 16px;
      color: var(--gold-light) !important;
    }

    /* HERO */

    .hero {
      min-height: 610px;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      overflow: hidden;
      background:
        radial-gradient(circle at center, rgba(160,115,45,.18), transparent 35%),
        radial-gradient(ellipse at 50% 110%, rgba(92,64,28,.15), transparent 50%);
    }

    .hero::before,
    .hero::after {
      content: "";
      position: absolute;
      width: 360px;
      height: 360px;
      border: 1px solid rgba(215,173,89,.10);
      border-radius: 50%;
      pointer-events: none;
    }

    .hero::after {
      width: 510px;
      height: 510px;
      border-color: rgba(215,173,89,.06);
    }

    .hero-content {
      position: relative;
      z-index: 2;
      padding: 80px 15px;
    }

    .eyebrow {
      color: var(--gold);
      font-size: 11px;
      letter-spacing: 5px;
      text-transform: uppercase;
      margin-bottom: 22px;
    }

    .hero h1 {
      font-size: clamp(48px, 10vw, 100px);
      line-height: 1.1;
      letter-spacing: 8px;
      font-weight: 700;
      color: var(--gold-light);
      text-shadow: 0 0 35px rgba(215,173,89,.2);
    }

    .hero h2 {
      margin-top: 20px;
      font-size: clamp(16px, 3vw, 24px);
      font-weight: 400;
      letter-spacing: 5px;
      color: #e7dfd0;
    }

    .hero p {
      max-width: 570px;
      margin: 22px auto 0;
      color: var(--muted);
      font-size: 14px;
    }

    .hero-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 35px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-height: 47px;
      padding: 12px 25px;
      font-size: 11px;
      letter-spacing: 2px;
      border: 1px solid var(--gold);
      transition: .3s;
      cursor: pointer;
    }

    .btn-primary {
      background: var(--gold);
      color: #111;
    }

    .btn-primary:hover {
      background: var(--gold-light);
      box-shadow: 0 0 25px rgba(215,173,89,.3);
    }

    .btn-outline {
      color: var(--gold-light);
      background: transparent;
    }

    .btn-outline:hover {
      background: rgba(215,173,89,.12);
    }

    /* SECTION TITLES */

    .section {
      padding: 100px 0;
    }

    .section-heading {
      text-align: center;
      margin-bottom: 48px;
    }

    .section-heading span {
      color: var(--gold);
      font-size: 10px;
      letter-spacing: 5px;
    }

    .section-heading h2 {
      color: var(--gold-light);
      font-size: clamp(27px, 5vw, 39px);
      letter-spacing: 4px;
      margin-top: 10px;
    }

    .section-heading p {
      color: var(--muted);
      font-size: 13px;
      margin-top: 12px;
    }

    .line {
      width: 65px;
      height: 1px;
      background: var(--gold);
      margin: 19px auto 0;
      box-shadow: 0 0 12px var(--gold);
    }

    /* GALLERY */

    .gallery {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 30px;
    }

    .art-card {
      background: linear-gradient(145deg, #17171d, #0d0d11);
      border: 1px solid var(--border);
      padding: 13px;
      transition: transform .35s, border-color .35s, box-shadow .35s;
    }

    .art-card:hover {
      transform: translateY(-8px);
      border-color: var(--gold);
      box-shadow: 0 15px 40px rgba(0,0,0,.4);
    }

    .art-image {
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      display: block;
      cursor: zoom-in;
      background: #17171d;
    }

    .art-info {
      padding: 20px 10px 12px;
    }

    .art-number {
      color: var(--gold);
      font-size: 10px;
      letter-spacing: 3px;
    }

    .art-info h3 {
      color: #f1dfb8;
      font-size: 22px;
      margin-top: 6px;
    }

    .art-info p {
      color: var(--muted);
      font-size: 13px;
      margin-top: 7px;
    }

    .art-status {
      display: inline-block;
      margin-top: 15px;
      border: 1px solid var(--border);
      padding: 5px 10px;
      color: var(--gold);
      font-size: 9px;
      letter-spacing: 2px;
    }

    /* ABOUT */

    .about-box {
      max-width: 800px;
      margin: auto;
      text-align: center;
      padding: 45px 30px;
      border: 1px solid var(--border);
      background: linear-gradient(145deg, rgba(215,173,89,.07), rgba(20,20,25,.5));
    }

    .about-box p {
      color: #bdb6a9;
      font-size: 15px;
    }

    .about-box p + p {
      margin-top: 18px;
    }

    /* COLLECTION */

    .collection-box {
      max-width: 850px;
      margin: auto;
      text-align: center;
      padding: 50px 25px;
      background: radial-gradient(ellipse at center, rgba(215,173,89,.10), transparent 70%);
      border: 1px solid var(--border);
    }

    .collection-symbol {
      color: var(--gold);
      font-size: 42px;
      margin-bottom: 15px;
    }

    .collection-box h3 {
      color: var(--gold-light);
      font-size: 23px;
      letter-spacing: 2px;
    }

    .collection-box p {
      max-width: 580px;
      margin: 15px auto 0;
      color: var(--muted);
      font-size: 13px;
    }

    /* CONTACT */

    .contact-area {
      text-align: center;
    }

    .contact-area p {
      color: var(--muted);
      font-size: 14px;
    }

    /* FOOTER */

    footer {
      border-top: 1px solid var(--border);
      padding: 35px 0;
      text-align: center;
      background: #08080b;
    }

    footer .footer-brand {
      color: var(--gold);
      letter-spacing: 4px;
      font-size: 19px;
      font-weight: bold;
    }

    footer p {
      color: #77736b;
      font-size: 11px;
      margin-top: 10px;
    }

    /* LIGHTBOX */

    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: rgba(0,0,0,.96);
      align-items: center;
      justify-content: center;
      padding: 60px 15px 20px;
    }

    .lightbox.active {
      display: flex;
    }

    .lightbox img {
      max-width: 95%;
      max-height: 85vh;
      object-fit: contain;
      border: 1px solid var(--gold);
      box-shadow: 0 0 35px rgba(215,173,89,.15);
    }

    .close-lightbox {
      position: absolute;
      top: 15px;
      right: 24px;
      background: transparent;
      border: none;
      color: var(--gold-light);
      font-size: 43px;
      cursor: pointer;
    }

    /* RESPONSIVE */

    @media (max-width: 700px) {
      .navbar {
        flex-direction: column;
        padding: 13px 0;
      }

      .nav-links {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
      }

      .nav-links a {
        font-size: 10px;
      }

      .hero {
        min-height: 530px;
      }

      .hero h1 {
        letter-spacing: 4px;
      }

      .hero h2 {
        letter-spacing: 2px;
      }

      .section {
        padding: 70px 0;
      }

      .gallery {
        grid-template-columns: 1fr;
        gap: 22px;
      }

      .about-box {
        padding: 30px 20px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }

      *, *::before, *::after {
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>

<body>

  <!-- HEADER -->
  <header>
    <div class="container navbar">

      <a href="#home" class="brand">
        <img src="assets/morii-logo.png" alt="MORII_82 Logo">
        <span>MORII_82</span>
      </a>

      <nav class="nav-links" aria-label="Main navigation">
        <a href="#home">HOME</a>
        <a href="#gallery">GALLERY</a>
        <a href="#about">ABOUT</a>
        <a href="#collection">COLLECTION</a>
        <a href="#contact">CONTACT</a>
      </nav>

    </div>
  </header>

  <main>

    <!-- HERO -->
    <section class="hero" id="home">
      <div class="hero-content">

        <div class="eyebrow">DIGITAL ART • CREATIVE UNIVERSE</div>

        <h1>MORII_82</h1>

        <h2>BEYOND IMAGINATION</h2>

        <p>
          Enter a universe where imagination meets digital art.
          Discover unique creations inspired by cosmic beauty,
          golden light and limitless creativity.
        </p>

        <div class="hero-actions">
          <a href="#gallery" class="btn btn-primary">
            EXPLORE ARTWORKS
          </a>

          <a href="#about" class="btn btn-outline">
            DISCOVER MORII
          </a>
        </div>

      </div>
    </section>

    <!-- GALLERY -->
    <section class="section" id="gallery">
      <div class="container">

        <div class="section-heading">
          <span>THE DIGITAL COLLECTION</span>
          <h2>ART GALLERY</h2>
          <div class="line"></div>
          <p>Two visions. One creative universe.</p>
        </div>

        <div class="gallery">

          <article class="art-card">

            <img
              class="art-image"
              src="assets/golden-universe.png"
              alt="Golden Universe digital artwork"
              loading="lazy"
            >

            <div class="art-info">
              <span class="art-number">ARTWORK 001</span>
              <h3>Golden Universe</h3>
              <p>
                A journey beyond reality, where golden light
                reveals the beauty of an endless universe.
              </p>
              <span class="art-status">COLLECTION PREVIEW</span>
            </div>

          </article>

          <article class="art-card">

            <img
              class="art-image"
              src="assets/golden-phoenix.png"
              alt="Golden Phoenix digital artwork"
              loading="lazy"
            >

            <div class="art-info">
              <span class="art-number">ARTWORK 002</span>
              <h3>Golden Phoenix</h3>
              <p>
                A timeless symbol of rebirth, strength,
                transformation and eternal imagination.
              </p>
              <span class="art-status">COLLECTION PREVIEW</span>
            </div>

          </article>

        </div>
      </div>
    </section>

    <!-- ABOUT -->
    <section class="section" id="about">
      <div class="container">

        <div class="section-heading">
          <span>THE STORY BEHIND THE ART</span>
          <h2>ABOUT MORII_82</h2>
          <div class="line"></div>
        </div>

        <div class="about-box">
          <p>
            MORII_82 is an independent digital art identity
            built around imagination, creativity and futuristic aesthetics.
          </p>

          <p>
            Inspired by the universe, golden elements and powerful symbols,
            each artwork represents a different vision of digital expression.
          </p>

          <p>
            Our mission is to create a distinctive artistic universe
            where every creation tells its own story.
          </p>
        </div>

      </div>
    </section>

    <!-- COLLECTION -->
    <section class="section" id="collection">
      <div class="container">

        <div class="section-heading">
          <span>THE NEXT CHAPTER</span>
          <h2>DIGITAL COLLECTION</h2>
          <div class="line"></div>
        </div>

        <div class="collection-box">
          <div class="collection-symbol">✧</div>

          <h3>THE MORII_82 UNIVERSE</h3>

          <p>
            Our digital art collection is being prepared.
            More information about the official NFT collection
            will be announced when it is ready.
          </p>

          <span class="art-status">NFT PREPARATION</span>
        </div>

      </div>
    </section>

    <!-- CONTACT -->
    <section class="section" id="contact">
      <div class="container">

        <div class="section-heading">
          <span>LET'S CONNECT</span>
          <h2>CONTACT</h2>
          <div class="line"></div>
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
  <footer>
    <div class="container">
      <div class="footer-brand">MORII_82</div>
      <p>BEYOND IMAGINATION</p>
      <p>© 2026 MORII_82. All Rights Reserved.</p>
    </div>
  </footer>

  <!-- IMAGE LIGHTBOX -->
  <div
    class="lightbox"
    id="lightbox"
    role="dialog"
    aria-modal="true"
    aria-label="Artwork preview"
  >

    <button
      class="close-lightbox"
      id="closeLightbox"
      type="button"
      aria-label="Close image"
    >&times;</button>

    <img id="lightboxImage" src="" alt="Artwork preview">

  </div>

  <!-- JAVASCRIPT -->
  <script>
    document.addEventListener("DOMContentLoaded", function () {

      const lightbox = document.getElementById("lightbox");
      const preview = document.getElementById("lightboxImage");
      const closeButton = document.getElementById("closeLightbox");
      const images = document.querySelectorAll(".art-card img");

      function closeViewer() {
        lightbox.classList.remove("active");
        preview.src = "";
        document.body.style.overflow = "";
      }

      images.forEach(function (image) {

        image.addEventListener("click", function () {

          preview.src = image.src;
          preview.alt = image.alt;

          lightbox.classList.add("active");
          document.body.style.overflow = "hidden";

        });

      });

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
