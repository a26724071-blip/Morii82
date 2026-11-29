
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MORII_82 | Digital Art</title>
.art img {
  cursor: zoom-in;
  transition: transform 0.3s ease;
}
.art img:hover {
  transform: scale(1.02);
}
.lightbox {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(0,0,0,0.96);
  align-items: center;
  justify-content: center;
  padding: 20px;
}
.lightbox.active {
  display: flex;
}
.lightbox img {
  max-width: 95%;
  max-height: 85vh;
  object-fit: contain;
  border: 1px solid #d8b45b;
}
.lightbox button {
  position: absolute;
  top: 20px;
  right: 25px;
  background: transparent;
  border: none;
  color: #d8b45b;
  font-size: 40px;
  cursor: pointer;
}
  
<style>
*{box-sizing:border-box}
body{margin:0;background:#080808;color:#eee;font-family:Georgia,serif}
header{text-align:center;padding:35px 15px;border-bottom:1px solid #9c7935}
.logo{width:85px;height:85px;object-fit:contain}
h1{color:#d8b45b;letter-spacing:7px;font-size:30px}
header p,.intro p{color:#b6a477;letter-spacing:2px}
.intro{text-align:center;padding:65px 20px 35px}
.intro h2{color:#e2c477;font-size:30px}
.gallery{max-width:950px;margin:auto;padding:20px}
.art{margin:35px 0;text-align:center}
.art img{width:100%;max-width:650px;border:1px solid #a98743;border-radius:4px}
.art h3{color:#e2c477;letter-spacing:3px}
.art p{color:#aaa;line-height:1.8}
footer{text-align:center;padding:40px 15px;border-top:1px solid #9c7935;color:#b6a477}
</style>
</head>
<body>
<div class="lightbox" id="lightbox">
  <button id="closeLightbox" aria-label="Close">&times;</button>
  <img id="lightboxImage" src="" alt="Artwork preview">
</div>

<script>
const lightbox = document.getElementById("lightbox");
const preview = document.getElementById("lightboxImage");
const closeButton = document.getElementById("closeLightbox");

document.querySelectorAll(".art img").forEach(image => {
  image.addEventListener("click", () => {
    preview.src = image.src;
    preview.alt = image.alt;
    lightbox.classList.add("active");
  });
});

function closeLightbox() {
  lightbox.classList.remove("active");
  preview.src = "";
}

closeButton.addEventListener("click", closeLightbox);

lightbox.addEventListener("click", event => {
  if (event.target === lightbox) {
    closeLightbox();
  }
});

document.addEventListener("keydown", event => {
  if (event.key === "Escape") {
    closeLightbox();
  }
});
</script>
</body>
<div class="lightbox" id="lightbox">
  <button id="closeLightbox" aria-label="Close">&times;</button>
  <img id="lightboxImage" src="" alt="Artwork preview">
</div>

<script>
const lightbox = document.getElementById("lightbox");
const preview = document.getElementById("lightboxImage");
const closeButton = document.getElementById("closeLightbox");

document.querySelectorAll(".art img").forEach(image => {
  image.addEventListener("click", () => {
    preview.src = image.src;
    preview.alt = image.alt;
    lightbox.classList.add("active");
  });
});

function closeLightbox() {
  lightbox.classList.remove("active");
  preview.src = "";
}

closeButton.addEventListener("click", closeLightbox);

lightbox.addEventListener("click", event => {
  if (event.target === lightbox) {
    closeLightbox();
  }
});

document.addEventListener("keydown", event => {
  if (event.key === "Escape") {
    closeLightbox();
  }
});
</script>
</body>
<div class="lightbox" id="lightbox">
  <button id="closeLightbox" aria-label="Close">&times;</button>
  <img id="lightboxImage" src="" alt="Artwork preview">
</div>

<script>
const lightbox = document.getElementById("lightbox");
const preview = document.getElementById("lightboxImage");
const closeButton = document.getElementById("closeLightbox");

document.querySelectorAll(".art img").forEach(image => {
  image.addEventListener("click", () => {
    preview.src = image.src;
    preview.alt = image.alt;
    lightbox.classList.add("active");
  });
});

function closeLightbox() {
  lightbox.classList.remove("active");
  preview.src = "";
}

closeButton.addEventListener("click", closeLightbox);

lightbox.addEventListener("click", event => {
  if (event.target === lightbox) {
    closeLightbox();
  }
});

document.addEventListener("keydown", event => {
  if (event.key === "Escape") {
    closeLightbox();
  }
});
</script>

<div class="lightbox" id="lightbox">
  <button id="closeLightbox" aria-label="Close">&times;</button>
  <img id="lightboxImage" src="" alt="Artwork preview">
</div>

<script>
const lightbox = document.getElementById("lightbox");
const preview = document.getElementById("lightboxImage");
const closeButton = document.getElementById("closeLightbox");

document.querySelectorAll(".art img").forEach(image => {
  image.addEventListener("click", () => {
    preview.src = image.src;
    preview.alt = image.alt;
    lightbox.classList.add("active");
  });
});

function closeLightbox() {
  lightbox.classList.remove("active");
  preview.src = "";
}

closeButton.addEventListener("click", closeLightbox);

lightbox.addEventListener("click", event => {
  if (event.target === lightbox) {
    closeLightbox();
  }
});

document.addEventListener("keydown", event => {
  if (event.key === "Escape") {
    closeLightbox();
  }
});
</script>
</body>
</html>
/body>
</html>

</html>
</html>

<header>
<img class="logo" src="assets/morii-logo.png" alt="Morii Logo">
<h1>MORII_82</h1>
<p>DIGITAL ART • BEYOND IMAGINATION</p>
</header>

<section class="intro">
<h2>Welcome to My Universe</h2>
<p>A collection of imagination, art and digital creation.</p>
</section>

<main class="gallery">
<section class="art">
<img src="assets/golden-universe.png" alt="The Golden Universe">
<h3>THE GOLDEN UNIVERSE</h3>
<p>Where nature meets infinity. A golden vision beyond the stars.</p>
</section>

<section class="art">
<img src="assets/golden-phoenix.png" alt="The Golden Phoenix">
<h3>THE GOLDEN PHOENIX</h3>
<p>Born from light, rising beyond the limits of imagination.</p>
</section>
</main>

<footer>
<p>© 2026 MORII_82</p>
<p>ART • VISION • INFINITY</p>
</footer>
</body>
</html>
