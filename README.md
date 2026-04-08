# DEMO2
THIS IS MY 2ND DEMO
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Location — Jai Ganesh Tata</title>
  <link rel="stylesheet" href="../css/main.css"/>
  <style>
    .loc-section {
      padding: 100px 80px 80px;
      min-height: 100vh;
      background: var(--dark);
    }
    .loc-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      margin-top: 60px;
      align-items: start;
    }
    .map-embed {
      border-radius: 20px;
      overflow: hidden;
      border: 1px solid rgba(0,180,255,0.2);
      box-shadow: var(--shadow-blue);
      height: 500px;
    }
    .map-embed iframe { width: 100%; height: 100%; border: none; filter: hue-rotate(200deg) saturate(0.7) brightness(0.8); }
    .info-cards { display: flex; flex-direction: column; gap: 20px; }
    .info-card {
      background: var(--dark-card);
      border: 1px solid rgba(0,180,255,0.12);
      border-radius: 18px;
      padding: 28px;
      transition: all 0.3s ease;
    }
    .info-card:hover { border-color: rgba(0,180,255,0.4); transform: translateX(6px); box-shadow: var(--shadow-blue); }
    .info-card-header { display: flex; align-items: center; gap: 16px; margin-bottom: 16px; }
    .info-card-icon { width: 48px; height: 48px; border-radius: 12px; background: rgba(0,180,255,0.12); display: flex; align-items: center; justify-content: center; font-size: 22px; flex-shrink: 0; }
    .info-card-title { font-family: var(--font-heading); font-size: 16px; font-weight: 700; color: white; }
    .info-card-sub { font-size: 12px; color: var(--blue-electric); letter-spacing: 1px; text-transform: uppercase; margin-top: 2px; }
    .info-card-body { font-size: 15px; color: var(--grey-mid); line-height: 1.8; }
    .info-card-body a { color: var(--blue-electric); text-decoration: none; }
    .hours-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px 24px; }
    .hours-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-bottom: 1px solid rgba(0,180,255,0.06); font-size: 14px; }
    .hours-row:last-child { border-bottom: none; }
    .hours-day { color: var(--grey-mid); }
    .hours-time { color: white; font-family: var(--font-heading); font-weight: 600; }
    .open-badge { display: inline-flex; align-items: center; gap: 6px; background: rgba(37,211,102,0.15); border: 1px solid rgba(37,211,102,0.3); color: #25d366; padding: 4px 12px; border-radius: 100px; font-size: 12px; font-family: var(--font-heading); }
    .open-dot { width: 6px; height: 6px; border-radius: 50%; background: #25d366; animation: blink 1.5s ease infinite; }
    .cta-row { display: flex; gap: 16px; flex-wrap: wrap; margin-top: 28px; }
    @media(max-width:900px){ .loc-grid{grid-template-columns:1fr;} .loc-section{padding:100px 24px 60px;} }
  </style>
</head>
<body>
<div class="cursor-dot"></div>
<div class="cursor-ring"></div>
<div class="fab-container">
  <a href="https://wa.me/919876543210" target="_blank" class="fab fab-whatsapp"><span class="fab-label">WhatsApp</span>💬</a>
  <a href="tel:+919876543210" class="fab fab-call"><span class="fab-label">Call Now</span>📞</a>
</div>
<nav class="navbar" id="navbar">
  <a href="../index.html" class="nav-brand">
    <div class="nav-logo-circle">JG</div>
    <div class="nav-brand-text">
      <span class="nav-brand-name">Jai Ganesh Tata</span>
      <span class="nav-brand-sub">Official Dealership</span>
    </div>
  </a>
  <div class="nav-links" id="navLinks">
    <a href="../index.html" class="nav-link">Home</a>
    <a href="../models/index.html" class="nav-link">Models</a>
    <a href="../test-drive/index.html" class="nav-link">Test Drive</a>
    <a href="index.html" class="nav-link active">Location</a>
    <a href="../contact/index.html" class="nav-link">Contact</a>
    <a href="../test-drive/index.html" class="nav-link nav-cta">Book Now →</a>
  </div>
  <button class="hamburger" id="hamburger"><span></span><span></span><span></span></button>
</nav>

<section class="loc-section">
  <div class="breadcrumb"><a href="../index.html">Home</a> <span>/</span> <span>Location</span></div>
  <div class="section-badge">Find Us</div>
  <h1 class="section-title reveal">Visit Our <span>Showroom</span></h1>
  <p class="section-subtitle reveal reveal-delay-1">Come experience the Tata lineup in person. We're conveniently located in the heart of Rajkot.</p>

  <div class="loc-grid">
    <div class="map-embed reveal">
      <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d14728.356!2d70.7922!3d22.3039!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3959c98ac71cdf0f%3A0x76dd10fe3a3a7279!2sRajkot%2C%20Gujarat!5e0!3m2!1sen!2sin!4v1699000000000!5m2!1sen!2sin" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
    </div>
    <div class="info-cards">
      <div class="info-card reveal">
        <div class="info-card-header">
          <div class="info-card-icon">📍</div>
          <div>
            <div class="info-card-title">Showroom Address</div>
            <div class="info-card-sub">Main Location</div>
          </div>
        </div>
        <div class="info-card-body">Survey No. 123, Near Kalawad Road,<br/>Rajkot, Gujarat — 360005<br/><br/>
          <a href="https://maps.google.com/?q=Rajkot+Gujarat" target="_blank">📌 Open in Google Maps →</a>
        </div>
      </div>

      <div class="info-card reveal reveal-delay-1">
        <div class="info-card-header">
          <div class="info-card-icon">🕐</div>
          <div>
            <div class="info-card-title">Working Hours</div>
            <div class="info-card-sub"><span class="open-badge"><span class="open-dot"></span> Open Now</span></div>
          </div>
        </div>
        <div class="hours-grid">
          <div class="hours-row"><span class="hours-day">Monday</span><span class="hours-time">9:00 AM – 7:00 PM</span></div>
          <div class="hours-row"><span class="hours-day">Tuesday</span><span class="hours-time">9:00 AM – 7:00 PM</span></div>
          <div class="hours-row"><span class="hours-day">Wednesday</span><span class="hours-time">9:00 AM – 7:00 PM</span></div>
          <div class="hours-row"><span class="hours-day">Thursday</span><span class="hours-time">9:00 AM – 7:00 PM</span></div>
          <div class="hours-row"><span class="hours-day">Friday</span><span class="hours-time">9:00 AM – 7:00 PM</span></div>
          <div class="hours-row"><span class="hours-day">Saturday</span><span class="hours-time">9:00 AM – 6:00 PM</span></div>
          <div class="hours-row"><span class="hours-day">Sunday</span><span class="hours-time" style="color:#ff6b6b;">Closed</span></div>
        </div>
      </div>

      <div class="info-card reveal reveal-delay-2">
        <div class="info-card-header">
          <div class="info-card-icon">📞</div>
          <div>
            <div class="info-card-title">Contact Numbers</div>
            <div class="info-card-sub">Sales & Service</div>
          </div>
        </div>
        <div class="info-card-body">
          Sales: <a href="tel:+919876543210">+91 98765 43210</a><br/>
          Service: <a href="tel:+919876543211">+91 98765 43211</a><br/>
          Finance: <a href="tel:+919876543212">+91 98765 43212</a>
        </div>
      </div>

      <div class="cta-row reveal reveal-delay-3">
        <a href="https://maps.google.com/?q=Rajkot+Gujarat" target="_blank" class="btn btn-primary">🗺️ Get Directions</a>
        <a href="../test-drive/index.html" class="btn btn-outline">🚗 Book Visit</a>
      </div>
    </div>
  </div>
</section>

<footer class="footer">
  <div class="footer-bottom" style="border-top:none; padding-top:0;">
    <div class="footer-bottom-text">© 2024 Jai Ganesh Tata. All rights reserved.</div>
    <a href="../index.html" class="btn btn-outline" style="font-size:13px; padding:10px 24px;">← Back to Home</a>
  </div>
</footer>

<script>
const dot = document.querySelector('.cursor-dot'), ring = document.querySelector('.cursor-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px';});
(function ac(){rx+=(mx-rx)*.12;ry+=(my-ry)*.12;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(ac);})();
const navbar=document.querySelector('.navbar');
window.addEventListener('scroll',()=>navbar.classList.toggle('scrolled',scrollY>60));
const hamburger=document.querySelector('.hamburger'),navLinks=document.querySelector('.nav-links');
hamburger?.addEventListener('click',()=>{navLinks.classList.toggle('open');});
const ro=new IntersectionObserver(e=>e.forEach(x=>{if(x.isIntersecting)x.target.classList.add('visible');}),{threshold:.1});
document.querySelectorAll('.reveal').forEach(el=>ro.observe(el));
</script>
</body>
</html>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@300;400;500;600;700&family=Exo+2:ital,wght@0,100..900;1,100..900&family=Orbitron:wght@400;500;600;700;800;900&display=swap');

:root {
  --blue-deep: #003087;
  --blue-mid: #0057b8;
  --blue-bright: #0080ff;
  --blue-electric: #00b4ff;
  --blue-light: #e8f4ff;
  --white: #ffffff;
  --white-off: #f5f9ff;
  --grey-light: #dce8f7;
  --grey-mid: #8aabcc;
  --dark: #020d1a;
  --dark-card: #071828;
  --accent-gold: #f5a623;
  --gradient-main: linear-gradient(135deg, #003087 0%, #0057b8 50%, #00b4ff 100%);
  --gradient-hero: linear-gradient(160deg, #020d1a 0%, #003087 60%, #0057b8 100%);
  --shadow-blue: 0 8px 32px rgba(0, 80, 184, 0.3);
  --shadow-glow: 0 0 40px rgba(0, 180, 255, 0.4);
  --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  --font-display: 'Orbitron', sans-serif;
  --font-heading: 'Rajdhani', sans-serif;
  --font-body: 'Exo 2', sans-serif;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; font-size: 16px; }

body {
  font-family: var(--font-body);
  background: var(--dark);
  color: var(--white);
  overflow-x: hidden;
  cursor: none;
}

/* ── CUSTOM CURSOR ── */
.cursor-dot, .cursor-ring {
  position: fixed; border-radius: 50%; pointer-events: none;
  z-index: 9999; transform: translate(-50%, -50%);
  transition: transform 0.1s ease;
}
.cursor-dot { width: 8px; height: 8px; background: var(--blue-electric); }
.cursor-ring {
  width: 36px; height: 36px;
  border: 2px solid rgba(0, 180, 255, 0.5);
  transition: width 0.3s, height 0.3s, border-color 0.3s;
}
body:hover .cursor-ring { border-color: var(--blue-electric); }

/* ── SCROLLBAR ── */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: var(--dark); }
::-webkit-scrollbar-thumb { background: var(--blue-mid); border-radius: 3px; }

/* ── NAVBAR ── */
.navbar {
  position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
  padding: 0 48px;
  display: flex; align-items: center; justify-content: space-between;
  height: 72px;
  background: rgba(2, 13, 26, 0.85);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(0, 180, 255, 0.15);
  transition: var(--transition);
}
.navbar.scrolled {
  background: rgba(2, 13, 26, 0.98);
  box-shadow: 0 4px 30px rgba(0, 48, 135, 0.4);
}
.nav-brand {
  display: flex; align-items: center; gap: 14px; text-decoration: none;
}
.nav-logo-circle {
  width: 44px; height: 44px; border-radius: 50%;
  background: var(--gradient-main);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display); font-size: 15px; font-weight: 700;
  color: white; letter-spacing: 1px;
  box-shadow: var(--shadow-glow);
  animation: pulse-logo 3s ease-in-out infinite;
}
@keyframes pulse-logo {
  0%, 100% { box-shadow: 0 0 20px rgba(0,180,255,0.4); }
  50% { box-shadow: 0 0 40px rgba(0,180,255,0.8); }
}
.nav-brand-text { display: flex; flex-direction: column; }
.nav-brand-name {
  font-family: var(--font-heading); font-size: 18px; font-weight: 700;
  color: white; line-height: 1; letter-spacing: 1px;
}
.nav-brand-sub {
  font-size: 10px; color: var(--blue-electric); letter-spacing: 3px;
  text-transform: uppercase;
}
.nav-links { display: flex; gap: 8px; align-items: center; }
.nav-link {
  font-family: var(--font-heading); font-size: 13px; font-weight: 600;
  letter-spacing: 1.5px; text-transform: uppercase;
  color: var(--grey-mid); text-decoration: none;
  padding: 8px 16px; border-radius: 6px;
  position: relative; transition: var(--transition);
}
.nav-link::after {
  content: ''; position: absolute; bottom: 4px; left: 16px; right: 16px;
  height: 2px; background: var(--blue-electric);
  transform: scaleX(0); transition: transform 0.3s ease;
  border-radius: 1px;
}
.nav-link:hover { color: var(--white); }
.nav-link:hover::after { transform: scaleX(1); }
.nav-link.active { color: var(--blue-electric); }
.nav-cta {
  background: var(--gradient-main); color: white !important;
  border-radius: 8px; font-weight: 700 !important;
  box-shadow: var(--shadow-blue);
}
.nav-cta::after { display: none; }
.nav-cta:hover { transform: translateY(-2px); box-shadow: var(--shadow-glow); }
.hamburger { display: none; cursor: pointer; }
.hamburger span {
  display: block; width: 26px; height: 2px;
  background: var(--blue-electric); margin: 5px 0;
  transition: var(--transition); border-radius: 1px;
}

/* ── FLOATING ACTION BUTTONS ── */
.fab-container {
  position: fixed; bottom: 32px; right: 32px; z-index: 999;
  display: flex; flex-direction: column; gap: 14px; align-items: flex-end;
}
.fab {
  width: 56px; height: 56px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  text-decoration: none; font-size: 22px;
  cursor: pointer; border: none;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative; overflow: visible;
}
.fab-label {
  position: absolute; right: 68px; top: 50%;
  transform: translateY(-50%) translateX(8px);
  background: rgba(2, 13, 26, 0.9); color: white;
  padding: 6px 12px; border-radius: 6px; font-size: 12px;
  font-family: var(--font-heading); letter-spacing: 1px; white-space: nowrap;
  opacity: 0; pointer-events: none;
  transition: all 0.25s ease;
  border: 1px solid rgba(0,180,255,0.2);
}
.fab:hover .fab-label { opacity: 1; transform: translateY(-50%) translateX(0); }
.fab-whatsapp { background: linear-gradient(135deg, #25d366, #128c7e); box-shadow: 0 4px 20px rgba(37,211,102,0.4); }
.fab-call { background: var(--gradient-main); box-shadow: var(--shadow-blue); }
.fab:hover { transform: scale(1.15) translateY(-4px); }
.fab-whatsapp:hover { box-shadow: 0 8px 30px rgba(37,211,102,0.6); }
.fab-call:hover { box-shadow: var(--shadow-glow); }

/* ── HERO ── */
.hero {
  min-height: 100vh; position: relative;
  display: flex; align-items: center;
  background: var(--gradient-hero);
  overflow: hidden;
}
.hero-bg-grid {
  position: absolute; inset: 0;
  background-image:
    linear-gradient(rgba(0,180,255,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,180,255,0.04) 1px, transparent 1px);
  background-size: 60px 60px;
  animation: grid-shift 20s linear infinite;
}
@keyframes grid-shift { to { transform: translateY(60px); } }

.hero-orbs {
  position: absolute; inset: 0; overflow: hidden; pointer-events: none;
}
.hero-orb {
  position: absolute; border-radius: 50%;
  filter: blur(80px); opacity: 0.25;
  animation: orb-float 8s ease-in-out infinite;
}
.hero-orb-1 { width: 600px; height: 600px; background: var(--blue-mid); top: -200px; right: -100px; animation-delay: 0s; }
.hero-orb-2 { width: 400px; height: 400px; background: var(--blue-electric); bottom: -100px; left: -50px; animation-delay: 3s; }
.hero-orb-3 { width: 300px; height: 300px; background: var(--blue-bright); top: 40%; left: 40%; animation-delay: 6s; }
@keyframes orb-float {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(20px, -30px) scale(1.1); }
}

.hero-content {
  position: relative; z-index: 2; padding: 120px 80px 80px;
  max-width: 720px;
}
.hero-badge {
  display: inline-flex; align-items: center; gap: 8px;
  background: rgba(0, 180, 255, 0.12);
  border: 1px solid rgba(0, 180, 255, 0.3);
  padding: 8px 18px; border-radius: 100px;
  font-size: 11px; font-family: var(--font-heading);
  letter-spacing: 3px; text-transform: uppercase; color: var(--blue-electric);
  margin-bottom: 28px;
  animation: fade-up 0.8s ease both;
}
.hero-badge-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--blue-electric); animation: blink 1.5s ease infinite; }
@keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }

.hero-title {
  font-family: var(--font-display); font-size: clamp(40px, 6vw, 78px);
  font-weight: 800; line-height: 1.05; letter-spacing: -1px;
  margin-bottom: 12px;
  animation: fade-up 0.8s 0.15s ease both;
}
.hero-title-top { color: var(--white); display: block; }
.hero-title-brand {
  display: block;
  background: linear-gradient(135deg, var(--blue-electric), var(--blue-bright), var(--white));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: shimmer 3s linear infinite;
  background-size: 200%;
}
@keyframes shimmer { to { background-position: 200% center; } }

.hero-subtitle {
  font-family: var(--font-heading); font-size: clamp(14px, 1.5vw, 18px);
  color: var(--grey-mid); line-height: 1.7; margin-bottom: 44px;
  max-width: 520px;
  animation: fade-up 0.8s 0.3s ease both;
}
.hero-actions { display: flex; gap: 16px; flex-wrap: wrap; animation: fade-up 0.8s 0.45s ease both; }
.btn {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 16px 32px; border-radius: 10px;
  font-family: var(--font-heading); font-size: 14px; font-weight: 700;
  letter-spacing: 1.5px; text-transform: uppercase;
  text-decoration: none; cursor: pointer; border: none;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.btn-primary { background: var(--gradient-main); color: white; box-shadow: var(--shadow-blue); }
.btn-primary:hover { transform: translateY(-4px); box-shadow: var(--shadow-glow); }
.btn-outline {
  background: transparent; color: var(--blue-electric);
  border: 2px solid rgba(0, 180, 255, 0.4);
}
.btn-outline:hover { background: rgba(0, 180, 255, 0.1); border-color: var(--blue-electric); transform: translateY(-4px); }

.hero-car {
  position: absolute; right: 0; bottom: 0; width: 62%;
  z-index: 1; animation: car-float 4s ease-in-out infinite;
}
.hero-car img { width: 100%; object-fit: contain; filter: drop-shadow(0 20px 60px rgba(0, 87, 184, 0.6)); }
@keyframes car-float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-18px); }
}
.hero-stats {
  position: absolute; bottom: 48px; left: 80px; z-index: 2;
  display: flex; gap: 48px;
  animation: fade-up 0.8s 0.6s ease both;
}
.hero-stat-item { text-align: left; }
.hero-stat-num {
  font-family: var(--font-display); font-size: 32px; font-weight: 700;
  color: var(--blue-electric); line-height: 1;
}
.hero-stat-label { font-size: 11px; color: var(--grey-mid); letter-spacing: 2px; text-transform: uppercase; margin-top: 4px; }

/* ── SECTION COMMON ── */
section { padding: 100px 80px; }
.section-badge {
  display: inline-flex; align-items: center; gap: 8px;
  font-family: var(--font-heading); font-size: 11px; letter-spacing: 3px;
  text-transform: uppercase; color: var(--blue-electric);
  margin-bottom: 16px;
}
.section-badge::before { content: ''; display: block; width: 30px; height: 2px; background: var(--blue-electric); }
.section-title {
  font-family: var(--font-display); font-size: clamp(28px, 4vw, 48px);
  font-weight: 700; color: var(--white); line-height: 1.1; margin-bottom: 16px;
}
.section-title span { color: var(--blue-electric); }
.section-subtitle { color: var(--grey-mid); font-size: 16px; line-height: 1.7; max-width: 600px; }

/* ── MODELS SECTION ── */
.models-section { background: var(--dark); }
.models-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 24px; margin-top: 60px; }
.model-card {
  background: var(--dark-card);
  border: 1px solid rgba(0, 180, 255, 0.1);
  border-radius: 20px; overflow: hidden;
  cursor: pointer; text-decoration: none; color: inherit;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
}
.model-card::before {
  content: ''; position: absolute; inset: 0;
  background: var(--gradient-main); opacity: 0;
  transition: opacity 0.4s ease;
  border-radius: 20px;
}
.model-card:hover { transform: translateY(-8px) scale(1.02); border-color: var(--blue-electric); box-shadow: var(--shadow-glow); }
.model-card:hover::before { opacity: 0.07; }
.model-card-img { width: 100%; height: 200px; object-fit: cover; transition: transform 0.4s ease; }
.model-card:hover .model-card-img { transform: scale(1.05); }
.model-card-body { padding: 24px; }
.model-card-name { font-family: var(--font-heading); font-size: 22px; font-weight: 700; color: white; }
.model-card-price { font-family: var(--font-display); font-size: 14px; color: var(--blue-electric); margin-top: 6px; }
.model-card-tag {
  display: inline-block; margin-top: 12px;
  background: rgba(0, 180, 255, 0.12); border: 1px solid rgba(0, 180, 255, 0.2);
  color: var(--blue-electric); padding: 4px 12px; border-radius: 100px;
  font-size: 11px; font-family: var(--font-heading); letter-spacing: 2px; text-transform: uppercase;
}
.model-card-arrow {
  position: absolute; top: 20px; right: 20px;
  width: 36px; height: 36px; border-radius: 50%;
  background: rgba(0, 180, 255, 0.15); border: 1px solid rgba(0, 180, 255, 0.3);
  display: flex; align-items: center; justify-content: center;
  font-size: 14px; transition: all 0.3s ease;
}
.model-card:hover .model-card-arrow { background: var(--blue-electric); color: white; transform: rotate(45deg); }

/* ── SIERRA CONCEPT SECTION ── */
.sierra-section {
  position: relative; overflow: hidden;
  background: linear-gradient(160deg, var(--dark) 0%, #001d4a 100%);
  padding: 0;
}
.sierra-inner {
  display: grid; grid-template-columns: 1fr 1fr;
  min-height: 600px; align-items: center;
}
.sierra-text { padding: 80px; }
.sierra-concept-badge {
  display: inline-block; background: linear-gradient(135deg, var(--accent-gold), #ff8c00);
  color: var(--dark); padding: 6px 16px; border-radius: 100px;
  font-family: var(--font-heading); font-size: 11px; font-weight: 700;
  letter-spacing: 3px; text-transform: uppercase; margin-bottom: 24px;
}
.sierra-img-wrap { position: relative; height: 600px; overflow: hidden; }
.sierra-img-wrap img { width: 100%; height: 100%; object-fit: cover; }
.sierra-img-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(90deg, #001d4a 0%, transparent 100%);
}

/* ── VIDEO SECTION ── */
.video-section { padding: 0; position: relative; min-height: 60vh; overflow: hidden; }
.video-bg { width: 100%; height: 60vh; object-fit: cover; display: block; }
.video-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to right, rgba(2,13,26,0.9) 0%, rgba(0,48,135,0.6) 50%, rgba(2,13,26,0.5) 100%);
  display: flex; align-items: center; padding: 80px;
}
.video-content { max-width: 600px; }
.play-btn {
  width: 80px; height: 80px; border-radius: 50%;
  background: rgba(255, 255, 255, 0.15);
  border: 2px solid rgba(255, 255, 255, 0.5);
  display: flex; align-items: center; justify-content: center;
  font-size: 28px; cursor: pointer; transition: var(--transition);
  backdrop-filter: blur(10px); margin-bottom: 24px;
  animation: ripple-btn 2s ease infinite;
}
@keyframes ripple-btn {
  0% { box-shadow: 0 0 0 0 rgba(0, 180, 255, 0.4); }
  70% { box-shadow: 0 0 0 30px rgba(0, 180, 255, 0); }
  100% { box-shadow: 0 0 0 0 rgba(0, 180, 255, 0); }
}
.play-btn:hover { background: var(--blue-electric); border-color: var(--blue-electric); transform: scale(1.1); }

/* ── WHY US ── */
.why-us { background: var(--dark-card); }
.why-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; margin-top: 60px; }
.why-card {
  padding: 36px 28px; border-radius: 16px;
  background: var(--dark); border: 1px solid rgba(0, 180, 255, 0.08);
  transition: var(--transition); position: relative; overflow: hidden;
}
.why-card::after {
  content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 3px;
  background: var(--gradient-main); transform: scaleX(0); transition: transform 0.4s ease;
}
.why-card:hover { border-color: rgba(0, 180, 255, 0.3); transform: translateY(-6px); }
.why-card:hover::after { transform: scaleX(1); }
.why-icon {
  width: 56px; height: 56px; border-radius: 14px;
  background: rgba(0, 180, 255, 0.12); border: 1px solid rgba(0, 180, 255, 0.2);
  display: flex; align-items: center; justify-content: center;
  font-size: 24px; margin-bottom: 20px;
}
.why-card-title { font-family: var(--font-heading); font-size: 18px; font-weight: 700; color: white; margin-bottom: 10px; }
.why-card-text { font-size: 14px; color: var(--grey-mid); line-height: 1.7; }

/* ── TESTIMONIALS ── */
.testimonials { background: var(--dark); }
.test-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; margin-top: 60px; }
.test-card {
  padding: 36px; border-radius: 20px;
  background: var(--dark-card); border: 1px solid rgba(0, 180, 255, 0.1);
  position: relative; overflow: hidden; transition: var(--transition);
}
.test-card:hover { transform: translateY(-6px); border-color: rgba(0,180,255,0.3); box-shadow: var(--shadow-blue); }
.test-quote { font-size: 48px; color: var(--blue-electric); opacity: 0.3; font-family: serif; line-height: 1; margin-bottom: 16px; }
.test-text { font-size: 15px; color: var(--grey-mid); line-height: 1.8; margin-bottom: 24px; }
.test-author { display: flex; align-items: center; gap: 14px; }
.test-avatar {
  width: 48px; height: 48px; border-radius: 50%;
  background: var(--gradient-main);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-heading); font-weight: 700; font-size: 16px;
}
.test-name { font-family: var(--font-heading); font-weight: 600; color: white; }
.test-stars { color: var(--accent-gold); font-size: 12px; margin-top: 2px; }

/* ── FOOTER ── */
.footer {
  background: #010a14;
  border-top: 1px solid rgba(0, 180, 255, 0.12);
  padding: 80px 80px 40px;
}
.footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 60px; margin-bottom: 60px; }
.footer-brand { }
.footer-logo {
  width: 56px; height: 56px; border-radius: 50%;
  background: var(--gradient-main);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display); font-size: 16px; font-weight: 700;
  color: white; margin-bottom: 20px;
  box-shadow: var(--shadow-glow);
}
.footer-brand-name { font-family: var(--font-heading); font-size: 22px; font-weight: 700; color: white; }
.footer-brand-sub { color: var(--blue-electric); font-size: 11px; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 20px; }
.footer-desc { color: var(--grey-mid); font-size: 14px; line-height: 1.8; max-width: 300px; }
.footer-heading { font-family: var(--font-heading); font-size: 14px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: white; margin-bottom: 24px; }
.footer-links { list-style: none; display: flex; flex-direction: column; gap: 12px; }
.footer-links a { color: var(--grey-mid); text-decoration: none; font-size: 14px; transition: color 0.2s; }
.footer-links a:hover { color: var(--blue-electric); }
.footer-contact-item { display: flex; align-items: flex-start; gap: 12px; margin-bottom: 16px; }
.footer-contact-icon { font-size: 18px; margin-top: 2px; }
.footer-contact-text { color: var(--grey-mid); font-size: 14px; line-height: 1.6; }
.footer-bottom { border-top: 1px solid rgba(0, 180, 255, 0.08); padding-top: 32px; display: flex; align-items: center; justify-content: space-between; }
.footer-bottom-text { color: var(--grey-mid); font-size: 13px; }
.footer-socials { display: flex; gap: 12px; }
.footer-social {
  width: 38px; height: 38px; border-radius: 10px;
  background: rgba(0, 180, 255, 0.1); border: 1px solid rgba(0, 180, 255, 0.2);
  display: flex; align-items: center; justify-content: center;
  font-size: 16px; text-decoration: none; transition: var(--transition);
}
.footer-social:hover { background: var(--blue-mid); border-color: var(--blue-electric); transform: translateY(-3px); }

/* ── ANIMATIONS ── */
@keyframes fade-up {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}
.reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.7s ease, transform 0.7s ease; }
.reveal.visible { opacity: 1; transform: translateY(0); }
.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.2s; }
.reveal-delay-3 { transition-delay: 0.3s; }
.reveal-delay-4 { transition-delay: 0.4s; }

/* ── RESPONSIVE ── */
@media (max-width: 1100px) {
  section { padding: 80px 40px; }
  .navbar { padding: 0 24px; }
  .hero-content { padding: 120px 40px 80px; }
  .why-grid { grid-template-columns: repeat(2, 1fr); }
  .footer-grid { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 768px) {
  section { padding: 60px 24px; }
  .nav-links { display: none; }
  .nav-links.open { display: flex; flex-direction: column; position: fixed; inset: 72px 0 0 0; background: rgba(2,13,26,0.98); padding: 32px 24px; gap: 4px; z-index: 999; backdrop-filter: blur(20px); }
  .hamburger { display: block; }
  .hero-car { width: 100%; position: relative; opacity: 0.4; }
  .hero-content { max-width: 100%; }
  .hero-stats { left: 24px; bottom: 24px; gap: 28px; }
  .sierra-inner { grid-template-columns: 1fr; }
  .sierra-img-wrap { height: 300px; }
  .why-grid { grid-template-columns: 1fr; }
  .test-grid { grid-template-columns: 1fr; }
  .footer-grid { grid-template-columns: 1fr; gap: 40px; }
  .footer-bottom { flex-direction: column; gap: 20px; text-align: center; }
}
