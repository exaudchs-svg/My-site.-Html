
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Discover Africa with SMART AFRICA.">
<title>SMART AFRICA | Explore Africa</title>

<style>
:root {
  --blue: #1459d9;
  --navy: #102747;
  --light: #f2f6fc;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

html { scroll-behavior: smooth; }

body {
  color: #172b45;
  line-height: 1.6;
}

header {
  padding: 12px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: white;
  position: sticky;
  top: 0;
  z-index: 10;
  box-shadow: 0 2px 12px #0001;
}

.logo img {
  width: 155px;
  height: 65px;
  object-fit: contain;
}

nav {
  display: flex;
  gap: 22px;
}

nav a {
  text-decoration: none;
  color: var(--navy);
  font-weight: bold;
  font-size: 14px;
}

.menu {
  display: none;
  border: 0;
  background: none;
  font-size: 26px;
}

.hero {
  min-height: 560px;
  display: grid;
  place-items: center;
  text-align: center;
  padding: 70px 7%;
  color: white;
  background:
  linear-gradient(#071b36bb,#071b3680),
  url("https://images.unsplash.com/photo-1516026672322-bc52d61a55d5?w=1600")
  center/cover;
}

.hero-content { max-width: 800px; }

.hero h1 {
  font-size: clamp(38px,7vw,65px);
  line-height: 1.15;
  margin-bottom: 20px;
}

.hero p { font-size: 19px; }

.btn {
  display: inline-block;
  background: var(--blue);
  color: white;
  padding: 13px 25px;
  margin-top: 25px;
  border-radius: 5px;
  text-decoration: none;
  font-weight: bold;
}

section { padding: 75px 8%; }

.heading {
  text-align: center;
  margin-bottom: 35px;
}

.heading h2 {
  color: var(--blue);
  font-size: 34px;
}

.heading p { color: #64748b; }

.about {
  max-width: 850px;
  margin: auto;
  text-align: center;
  font-size: 17px;
}

.focus { background: var(--light); }

.cards {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 22px;
}

.card {
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 5px 20px #0000000c;
}

.card h3 {
  color: var(--blue);
  margin-bottom: 10px;
}

.card p { color: #64748b; }

.vision {
  background: var(--navy);
  color: white;
  text-align: center;
}

.vision h2 { margin-bottom: 12px; }

.vision p {
  max-width: 750px;
  margin: auto;
  font-size: 18px;
}

.founder {
  display: grid;
  grid-template-columns: 330px 1fr;
  gap: 40px;
  align-items: center;
}

.founder img {
  width: 100%;
  height: 420px;
  object-fit: cover;
  object-position: center 28%;
  border-radius: 12px;
}

.founder h2 {
  color: var(--navy);
  font-size: 32px;
}

.founder h3 { color: var(--blue); }

.contact {
  text-align: center;
  background: var(--light);
}

.contact a {
  color: var(--blue);
  text-decoration: none;
}

footer {
  background: #0b1d35;
  color: white;
  text-align: center;
  padding: 30px;
}

footer img {
  width: 140px;
  background: white;
  border-radius: 5px;
}

@media(max-width:700px) {
  .menu { display: block; }

  nav {
    display: none;
    position: absolute;
    top: 85px;
    left: 0;
    width: 100%;
    background: white;
    padding: 20px;
    flex-direction: column;
  }

  nav.open { display: flex; }

  .founder { grid-template-columns: 1fr; }

  .founder img {
    max-width: 350px;
    margin: auto;
  }

  .cards { grid-template-columns: 1fr; }

  section { padding: 55px 6%; }
}
</style>
</head>

<body>

<header>
  <a class="logo" href="#home">
    <img src="smart-africa-logo.png"
    alt="SMART AFRICA Logo">
  </a>

  <button class="menu" onclick="toggleMenu()">☰</button>

  <nav id="navigation">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#focus">Our Focus</a>
    <a href="#founder">Founder</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<!-- HOME -->

<div class="hero" id="home">
  <div class="hero-content">
    <h1>Discover Africa.<br>Experience Nature.</h1>

    <p>
      Explore Africa's incredible destinations,
      wildlife and unforgettable safari experiences
      with SMART AFRICA.
    </p>

    <p><strong>EXPLORE. EMPOWER. TRANSFORM.</strong></p>

    <a href="#about" class="btn">Discover More</a>
  </div>
</div>

<!-- ABOUT -->

<section id="about">
  <div class="heading">
    <h2>About SMART AFRICA</h2>
    <p>Discover our identity and vision</p>
  </div>

  <div class="about">
    <p>
      SMART AFRICA is an emerging African tourism
      initiative established in 2025 in Tanzania.

      Our vision is to connect African tourism
      with opportunities to discover the continent's
      natural beauty, wildlife and destinations.

      Starting in Tanzania, we aspire to build
      connections across Africa and beyond.
    </p>
  </div>
</section>

<!-- OUR FOCUS -->

<section class="focus" id="focus">
  <div class="heading">
    <h2>Explore Our Focus</h2>
    <p>Discover the beauty and experiences of Africa.</p>
  </div>

  <div class="cards">

    <div class="card">
      <h3>🌍 Tourism & Travel</h3>
      <p>
        Discover African destinations, cultures
        and memorable travel experiences.
      </p>
    </div>

    <div class="card">
      <h3>🚙 Safari Experiences</h3>
      <p>
        Explore African safari destinations
        and extraordinary natural landscapes.
      </p>
    </div>

    <div class="card">
      <h3>🐘 Wildlife & Nature</h3>
      <p>
        Discover African wildlife, biodiversity
        and the beauty of nature.
      </p>
    </div>

    <div class="card">
      <h3>🏔️ African Destinations</h3>
      <p>
        Explore Tanzania and other remarkable
        destinations across Africa.
      </p>
    </div>

  </div>
</section>

<!-- VISION -->

<section class="vision">
  <h2>Our Vision</h2>

  <p>
    A platform connecting African tourism
    and creating opportunities to discover
    the beauty of Africa.
  </p>
</section>

<!-- FOUNDER -->

<section id="founder">
  <div class="heading">
    <h2>Meet Our Founder</h2>
  </div>

  <div class="founder">

    <img src="founder.jpg"
    alt="Christian Exaud Nassary - Founder">

    <div>
      <h3>FOUNDER</h3>

      <h2>Christian Exaud Nassary</h2>

      <p>
        Founder of SMART AFRICA, established
        in 2025 in Tanzania.

        Driven by a vision of connecting
        African tourism and showcasing
        the continent's natural beauty.
      </p>

      <p><strong>Location:</strong> Tanzania</p>
    </div>

  </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
  <div class="heading">
    <h2>Connect With SMART AFRICA</h2>
    <p>Let's explore Africa together.</p>
  </div>

  <p>
    Email:
    <a href="mailto:exaudchriss9@gmail.com">
      exaudchriss9@gmail.com
    </a>
  </p>

  <p>
    Phone:
    <a href="tel:+255704992047">
      +255 704 992 047
    </a>
  </p>

  <p>Location: Tanzania</p>

  <p>
    Instagram:
    <a href="https://instagram.com/__smart_africa"
    target="_blank">
      @__smart_africa
    </a>
  </p>

  <a class="btn"
  href="https://wa.me/255704992047">
    Contact Us on WhatsApp
  </a>
</section>

<!-- FOOTER -->

<footer>
  <img src="smart-africa-logo.png"
  alt="SMART AFRICA">

  <p>EXPLORE. EMPOWER. TRANSFORM.</p>
  <p>Established 2025 | Tanzania</p>
  <p>© 2026 SMART AFRICA. All Rights Reserved.</p>
</footer>

<script>
function toggleMenu() {
  document.getElementById("navigation")
  .classList.toggle("open");
}

document.querySelectorAll("nav a").forEach(link => {
  link.addEventListener("click", () => {
    document.getElementById("navigation")
    .classList.remove("open");
  });
});
</script>

</body>
</html>
