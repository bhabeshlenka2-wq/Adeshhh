
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#070709">
<title>Adesh Singh — Video Editor & Visual Storyteller</title>
<meta name="description" content="Adesh Singh — Professional video editor crafting cinematic narratives, high-retention edits and scroll-stopping social content.">

<!-- Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<!-- GSAP -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

<style>
:root {
  --bg:#070709;
  --surface:#101014;
  --white:#f5f5f7;
  --muted:#92929d;
  --cyan:#48e5ff;
  --amber:#ffb84d;
  --green:#25d366;
  --line:rgba(255,255,255,.10);
  --font-display:'Syne',sans-serif;
  --font-body:'Plus Jakarta Sans',sans-serif;
}

* {
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
  background:var(--bg);
}

body {
  background:var(--bg);
  color:var(--white);
  font-family:var(--font-body);
  overflow-x:hidden;
  cursor:none;
}

a,button {
  color:inherit;
  text-decoration:none;
  cursor:none;
}

button {font-family:inherit;}

::selection {
  background:var(--cyan);
  color:#000;
}

/* FILM GRAIN */

body::after {
  content:"";
  position:fixed;
  inset:-50%;
  width:200%;
  height:200%;
  pointer-events:none;
  z-index:1000;
  opacity:.075;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.95' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.45'/%3E%3C/svg%3E");
  animation:grain .22s steps(2) infinite;
}

@keyframes grain {
  0% {transform:translate(0,0)}
  25% {transform:translate(2%,-2%)}
  50% {transform:translate(-2%,2%)}
  75% {transform:translate(2%,2%)}
  100% {transform:translate(-2%,-2%)}
}

/* CUSTOM CURSOR */

.cursor {
  position:fixed;
  left:0;
  top:0;
  width:12px;
  height:12px;
  background:var(--cyan);
  border-radius:50%;
  pointer-events:none;
  z-index:2000;
  transform:translate(-50%,-50%);
  mix-blend-mode:difference;
  display:flex;
  justify-content:center;
  align-items:center;
  transition:width .3s,height .3s,background .3s;
}

.cursor span {
  font-size:9px;
  font-weight:800;
  opacity:0;
  color:#000;
}

.cursor.active {
  width:76px;
  height:76px;
  mix-blend-mode:normal;
  background:var(--cyan);
}

.cursor.active span {opacity:1;}

@media(pointer:coarse) {
  body,a,button {cursor:auto;}
  .cursor {display:none;}
}

/* AMBIENT BACKGROUND */

.ambient {
  position:fixed;
  width:550px;
  height:550px;
  border-radius:50%;
  filter:blur(120px);
  opacity:.12;
  pointer-events:none;
  z-index:0;
  animation:orb 14s ease-in-out infinite alternate;
}

.orb-one {
  background:var(--cyan);
  top:-200px;
  right:-200px;
}

.orb-two {
  background:#6540ff;
  bottom:5%;
  left:-300px;
  animation-delay:-6s;
}

@keyframes orb {
  from {transform:translate(0,0) scale(1)}
  to {transform:translate(-100px,120px) scale(1.3)}
}

.container {
  width:min(1200px,90%);
  margin:auto;
  position:relative;
  z-index:2;
}

.section {
  padding:125px 0;
  position:relative;
  z-index:2;
}

.eyebrow {
  font-size:11px;
  text-transform:uppercase;
  letter-spacing:3px;
  color:var(--cyan);
  display:flex;
  align-items:center;
  gap:12px;
  margin-bottom:22px;
}

.eyebrow::before {
  content:"";
  width:25px;
  height:1px;
  background:var(--cyan);
}

.section-title {
  font-family:var(--font-display);
  font-size:clamp(38px,6vw,76px);
  line-height:1.05;
  letter-spacing:-3px;
  font-weight:700;
}

.section-title span {
  color:var(--muted);
}

/* NAVIGATION */

nav {
  position:fixed;
  top:20px;
  left:50%;
  transform:translateX(-50%);
  width:min(1150px,92%);
  z-index:500;
  padding:15px 25px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  border:1px solid var(--line);
  border-radius:14px;
  background:rgba(12,12,16,.72);
  backdrop-filter:blur(22px);
  -webkit-backdrop-filter:blur(22px);
}

.logo {
  font-family:var(--font-display);
  font-size:20px;
  font-weight:800;
  letter-spacing:-1px;
}

.logo span {color:var(--cyan);}

.nav-links {
  display:flex;
  gap:30px;
  list-style:none;
  align-items:center;
}

.nav-links a {
  font-size:11px;
  color:#b8b8c0;
  transition:.3s;
}

.nav-links a:hover {color:var(--cyan);}

.nav-cta {
  padding:11px 18px;
  background:rgba(72,229,255,.10);
  border:1px solid rgba(72,229,255,.3);
  border-radius:8px;
  color:var(--cyan);
  font-size:11px;
  font-weight:700;
}

.menu-toggle {
  display:none;
  background:none;
  border:0;
  color:white;
  font-size:24px;
}

/* HERO */

.hero {
  min-height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  padding:150px 0 90px;
  position:relative;
  overflow:hidden;
}

.hero::before {
  content:"";
  position:absolute;
  width:700px;
  height:700px;
  border:1px solid rgba(72,229,255,.08);
  border-radius:50%;
  right:-220px;
  top:5%;
  box-shadow:0 0 100px rgba(72,229,255,.04);
}

.hero-content {
  position:relative;
  z-index:2;
}

.availability {
  display:inline-flex;
  align-items:center;
  gap:10px;
  border:1px solid var(--line);
  padding:10px 15px;
  border-radius:30px;
  color:#b8b8c0;
  font-size:11px;
  margin-bottom:35px;
  background:rgba(255,255,255,.025);
}

.availability i {
  width:7px;
  height:7px;
  background:#50ed9b;
  border-radius:50%;
  box-shadow:0 0 12px #50ed9b;
}

.hero h1 {
  font-family:var(--font-display);
  font-size:clamp(55px,10vw,132px);
  line-height:.94;
  letter-spacing:-7px;
  font-weight:800;
  max-width:1100px;
}

.hero h1 .outline {
  color:transparent;
  -webkit-text-stroke:1px rgba(255,255,255,.65);
}

.hero h1 .accent {color:var(--cyan);}

.hero-description {
  max-width:580px;
  font-size:15px;
  line-height:1.9;
  color:var(--muted);
  margin:30px 0;
}

.hero-actions {
  display:flex;
  gap:15px;
  flex-wrap:wrap;
  align-items:center;
}

.btn {
  display:inline-flex;
  justify-content:center;
  align-items:center;
  gap:12px;
  padding:17px 25px;
  border-radius:8px;
  font-size:12px;
  font-weight:800;
  transition:transform .3s,box-shadow .3s;
}

.btn:hover {transform:translateY(-4px);}

.btn-primary {
  color:#05090c;
  background:var(--cyan);
  box-shadow:0 0 30px rgba(72,229,255,.25);
}

.btn-primary:hover {
  box-shadow:0 0 45px rgba(72,229,255,.5);
}

.btn-glass {
  background:rgba(255,255,255,.045);
  border:1px solid rgba(255,255,255,.17);
  backdrop-filter:blur(15px);
}

.btn-glass:hover {
  border-color:var(--green);
}

.hero-bottom {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-top:110px;
  border-top:1px solid var(--line);
  padding-top:22px;
  color:var(--muted);
  font-size:10px;
  letter-spacing:2px;
}

.scroll-indicator {
  display:flex;
  align-items:center;
  gap:12px;
}

.scroll-line {
  width:45px;
  height:1px;
  background:var(--cyan);
}

/* MARQUEE */

.marquee-section {
  overflow:hidden;
  padding:27px 0;
  border-top:1px solid var(--line);
  border-bottom:1px solid var(--line);
  background:rgba(255,255,255,.018);
}

.marquee {
  display:flex;
  width:max-content;
  animation:marquee 28s linear infinite;
}

.marquee span {
  font-family:var(--font-display);
  font-size:19px;
  font-weight:700;
  padding:0 35px;
  color:#777781;
  white-space:nowrap;
}

.marquee span b {
  color:var(--cyan);
  margin-right:30px;
}

@keyframes marquee {
  to {transform:translateX(-50%)}
}

/* PORTFOLIO */

.portfolio-header {
  display:flex;
  justify-content:space-between;
  align-items:end;
  margin-bottom:55px;
  gap:30px;
}

.portfolio-header p {
  color:var(--muted);
  font-size:12px;
  max-width:280px;
  line-height:1.8;
}

.video-grid {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:35px;
}

.video-card {
  perspective:1000px;
  cursor:none;
}

.video-image {
  position:relative;
  overflow:hidden;
  aspect-ratio:16/10;
  border-radius:12px;
  background:#15151b;
  border:1px solid var(--line);
  transform-style:preserve-3d;
}

.video-image img {
  width:100%;
  height:100%;
  object-fit:cover;
  transition:transform .7s,filter .5s;
}

.video-card:hover img {
  transform:scale(1.08);
  filter:brightness(.65);
}

.video-overlay {
  position:absolute;
  inset:0;
  display:flex;
  align-items:center;
  justify-content:center;
  opacity:0;
  transition:.4s;
}

.video-card:hover .video-overlay {opacity:1;}

.play-circle {
  width:70px;
  height:70px;
  border-radius:50%;
  display:grid;
  place-items:center;
  border:1px solid white;
  background:rgba(255,255,255,.12);
  backdrop-filter:blur(10px);
  font-size:22px;
}

.video-number {
  position:absolute;
  top:20px;
  left:20px;
  font-size:10px;
  letter-spacing:2px;
  background:rgba(0,0,0,.5);
  padding:9px 12px;
  border-radius:4px;
}

.video-info {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:20px 2px;
}

.video-info h3 {
  font-family:var(--font-display);
  font-size:19px;
}

.video-info p {
  font-size:10px;
  color:var(--muted);
  margin-top:7px;
}

.video-arrow {
  color:var(--cyan);
  font-size:23px;
}

/* LIGHTBOX */

.lightbox {
  position:fixed;
  inset:0;
  background:rgba(0,0,0,.94);
  z-index:1500;
  display:none;
  justify-content:center;
  align-items:center;
  padding:25px;
}

.lightbox.show {display:flex;}

.lightbox-content {
  width:min(950px,100%);
  position:relative;
}

.lightbox iframe {
  width:100%;
  aspect-ratio:16/9;
  border:0;
  border-radius:10px;
}

.close-lightbox {
  position:absolute;
  right:0;
  bottom:calc(100% + 15px);
  background:none;
  border:0;
  color:white;
  font-size:30px;
}

/* SERVICES */

.services-grid {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:15px;
  margin-top:55px;
}

.service-card {
  position:relative;
  min-height:260px;
  padding:27px 22px;
  border:1px solid var(--line);
  border-radius:12px;
  background:linear-gradient(145deg,rgba(255,255,255,.055),rgba(255,255,255,.01));
  backdrop-filter:blur(15px);
  overflow:hidden;
  transition:.4s;
}

.service-card::after {
  content:"";
  position:absolute;
  width:150px;
  height:150px;
  background:var(--cyan);
  filter:blur(90px);
  opacity:0;
  right:-70px;
  bottom:-70px;
  transition:.5s;
}

.service-card:hover {
  border-color:rgba(72,229,255,.4);
  transform:translateY(-8px);
}

.service-card:hover::after {opacity:.3;}

.service-icon {
  width:48px;
  height:48px;
  margin-bottom:38px;
  color:var(--cyan);
}

.service-icon svg {
  width:100%;
  height:100%;
  fill:none;
  stroke:currentColor;
  stroke-width:1.5;
  stroke-linecap:round;
  stroke-linejoin:round;
}

.service-card h3 {
  font-family:var(--font-display);
  font-size:17px;
  margin-bottom:12px;
}

.service-card p {
  color:var(--muted);
  font-size:11px;
  line-height:1.8;
}

/* ABOUT */

.about-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:80px;
  align-items:center;
}

.about-visual {
  min-height:450px;
  position:relative;
  border-radius:15px;
  overflow:hidden;
  background:
    linear-gradient(0deg,rgba(0,0,0,.7),transparent),
    url('https://images.unsplash.com/photo-1485846234645-a62644f84728?w=1000') center/cover;
  border:1px solid var(--line);
}

.about-visual::after {
  content:"VISUAL STORYTELLER";
  position:absolute;
  bottom:28px;
  left:28px;
  font-family:var(--font-display);
  font-size:clamp(20px,4vw,35px);
  font-weight:800;
  letter-spacing:-1px;
}

.about-content > p {
  color:var(--muted);
  line-height:2;
  font-size:13px;
  margin:25px 0 35px;
}

.stats-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:25px;
}

.stat {
  padding:22px 0;
  border-top:1px solid var(--line);
}

.stat h3 {
  font-family:var(--font-display);
  font-size:38px;
  color:var(--cyan);
  letter-spacing:-2px;
}

.stat p {
  font-size:10px;
  color:var(--muted);
  letter-spacing:1px;
  text-transform:uppercase;
  margin-top:5px;
}

/* CONTACT */

.contact-section {
  text-align:center;
  padding:140px 0;
  position:relative;
  overflow:hidden;
}

.contact-section::before {
  content:"";
  position:absolute;
  width:500px;
  height:500px;
  border-radius:50%;
  background:var(--cyan);
  filter:blur(160px);
  opacity:.09;
  left:50%;
  top:50%;
  transform:translate(-50%,-50%);
}

.contact-section h2 {
  font-family:var(--font-display);
  font-size:clamp(45px,8vw,95px);
  letter-spacing:-5px;
  line-height:1;
  position:relative;
}

.contact-section h2 span {color:var(--cyan);}

.contact-section p {
  color:var(--muted);
  font-size:13px;
  margin:25px 0 35px;
  position:relative;
}

.whatsapp-main {
  display:inline-flex;
  align-items:center;
  gap:13px;
  background:var(--green);
  color:#04170a;
  padding:19px 30px;
  border-radius:9px;
  font-weight:800;
  font-size:13px;
  box-shadow:0 0 35px rgba(37,211,102,.25);
  transition:.3s;
  position:relative;
}

.whatsapp-main:hover {
  transform:translateY(-5px);
  box-shadow:0 0 55px rgba(37,211,102,.45);
}

footer {
  padding:35px 0;
  border-top:1px solid var(--line);
  position:relative;
  z-index:2;
}

.footer-content {
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:25px;
}

.footer-content p {
  font-size:10px;
  color:var(--muted);
}

.social-links {
  display:flex;
  gap:20px;
}

.social-links a {
  font-size:11px;
  color:#aaa;
  transition:.3s;
}

.social-links a:hover {color:var(--cyan);}

/* FLOATING WHATSAPP */

.floating-wa {
  position:fixed;
  right:28px;
  bottom:28px;
  width:58px;
  height:58px;
  border-radius:50%;
  background:var(--green);
  color:#07150b;
  display:grid;
  place-items:center;
  z-index:900;
  font-size:25px;
  box-shadow:0 0 30px rgba(37,211,102,.35);
  animation:pulse 2s infinite;
}

@keyframes pulse {
  0%,100% {box-shadow:0 0 0 0 rgba(37,211,102,.35)}
  50% {box-shadow:0 0 0 12px rgba(37,211,102,0)}
}

/* REVEALS */

.reveal {
  opacity:0;
  transform:translateY(45px);
}

@media(max-width:900px) {
  .services-grid {grid-template-columns:repeat(2,1fr);}
  .about-grid {gap:35px;}
}

@media(max-width:650px) {
  body,a,button {cursor:auto;}
  nav {top:10px;padding:14px 17px;}
  .menu-toggle {display:block;}
  .nav-links {
    display:none;
    position:absolute;
    top:65px;
    left:0;
    width:100%;
    background:#111116;
    padding:25px;
    border:1px solid var(--line);
    border-radius:12px;
    flex-direction:column;
    align-items:flex-start;
  }
  .nav-links.open {display:flex;}
  .nav-cta {display:none;}
  .hero {padding-top:160px;}
  .hero h1 {letter-spacing:-3px;}
  .hero-description {font-size:13px;}
  .hero-bottom {margin-top:70px;}
  .portfolio-header {display:block;}
  .portfolio-header p {margin-top:20px;}
  .video-grid {grid-template-columns:1fr;gap:20px;}
  .services-grid {grid-template-columns:1fr 1fr;gap:10px;}
  .service-card {padding:20px 15px;min-height:245px;}
  .service-card h3 {font-size:14px;}
  .about-grid {grid-template-columns:1fr;}
  .about-visual {min-height:350px;}
  .section {padding:85px 0;}
  .contact-section {padding:100px 0;}
  .contact-section h2 {letter-spacing:-3px;}
  .footer-content {flex-direction:column;text-align:center;}
}

@media(max-width:380px) {
  .services-grid {grid-template-columns:1fr;}
  .hero-actions .btn {width:100%;}
}
</style>
</head>

<body>

<div class="cursor"><span>PLAY</span></div>
<div class="ambient orb-one"></div>
<div class="ambient orb-two"></div>

<!-- NAVIGATION -->
<nav>
  <a href="#home" class="logo">ADESH<span>.</span></a>

  <ul class="nav-links" id="navLinks">
    <li><a href="#home">Home</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>

  <a class="nav-cta magnetic" href="https://wa.me/917978328713" target="_blank">LET'S TALK ↗</a>
  <button class="menu-toggle" id="menuToggle" aria-label="Toggle navigation">☰</button>
</nav>

<!-- HERO -->
<section class="hero container" id="home">
  <div class="hero-content">

    <div class="availability hero-anim">
      <i></i> AVAILABLE FOR CREATIVE PROJECTS
    </div>

    <h1 class="hero-anim">
      ADESH<br>
      <span class="outline">SINGH</span><br>
      <span class="accent">— Crafting</span>
      Visual Stories That Captivate &amp; Convert.
    </h1>

    <p class="hero-description hero-anim">
      Transforming raw footage into high-retention edits, cinematic narratives, and scroll-stopping social content.
    </p>

    <div class="hero-actions hero-anim">
      <a href="#work" class="btn btn-primary magnetic">
        ▶ WATCH SHOWREEL
      </a>

      <a href="https://wa.me/917978328713" target="_blank" class="btn btn-glass magnetic chat-hover">
        ↗ CHAT ON WHATSAPP
      </a>
    </div>

    <div class="hero-bottom hero-anim">
      <span>VIDEO EDITOR / VISUAL STORYTELLER</span>
      <div class="scroll-indicator">
        SCROLL TO EXPLORE <span class="scroll-line"></span>
      </div>
      <span>INDIA · 2026</span>
    </div>
  </div>
</section>

<!-- SOFTWARE MARQUEE -->
<section class="marquee-section">
  <div class="marquee">
    <span><b>✳</b> PREMIERE PRO</span>
    <span><b>✳</b> AFTER EFFECTS</span>
    <span><b>✳</b> DAVINCI RESOLVE</span>
    <span><b>✳</b> SOUND DESIGN</span>
    <span><b>✳</b> COLOR GRADING</span>
    <span><b>✳</b> PREMIERE PRO</span>
    <span><b>✳</b> AFTER EFFECTS</span>
    <span><b>✳</b> DAVINCI RESOLVE</span>
    <span><b>✳</b> SOUND DESIGN</span>
    <span><b>✳</b> COLOR GRADING</span>
  </div>
</section>

<!-- PORTFOLIO -->
<section class="section container" id="work">
  <div class="portfolio-header reveal">
    <div>
      <div class="eyebrow">SELECTED PROJECTS / 01</div>
      <h2 class="section-title">THE<br><span>SHOWREEL.</span></h2>
    </div>
    <p>A selection of visual stories designed to capture attention, create emotion and leave a lasting impression.</p>
  </div>

  <div class="video-grid">

    <article class="video-card reveal" data-video="ScMzIvxBSi4">
      <div class="video-image tilt">
        <img src="https://images.unsplash.com/photo-1492619375914-88005aa9e8fb?w=1000" alt="Cinematic video editing showcase">
        <span class="video-number">01 / CINEMATIC</span>
        <div class="video-overlay"><div class="play-circle">▶</div></div>
      </div>
      <div class="video-info">
        <div>
          <h3>Cinematic Storytelling</h3>
          <p>VISUAL NARRATIVE · FILM EDITING</p>
        </div>
        <span class="video-arrow">↗</span>
      </div>
    </article>

    <article class="video-card reveal" data-video="ScMzIvxBSi4">
      <div class="video-image tilt">
        <img src="https://images.unsplash.com/photo-1536240478700-b869070f9279?w=1000" alt="Social media video editing showcase">
        <span class="video-number">02 / SOCIAL</span>
        <div class="video-overlay"><div class="play-circle">▶</div></div>
      </div>
      <div class="video-info">
        <div>
          <h3>Social Media Edits</h3>
          <p>REELS · SHORTS · RETENTION</p>
        </div>
        <span class="video-arrow">↗</span>
      </div>
    </article>

    <article class="video-card reveal" data-video="ScMzIvxBSi4">
      <div class="video-image tilt">
        <img src="https://images.unsplash.com/photo-1485846234645-a62644f84728?w=1000" alt="Commercial video production">
        <span class="video-number">03 / COMMERCIAL</span>
        <div class="video-overlay"><div class="play-circle">▶</div></div>
      </div>
      <div class="video-in
