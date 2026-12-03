<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="description" content="Portofolio pribadi Muhammad Rossi Reyhan, siswa SMA IT Istiqamah." />
<meta name="author" content="Muhammad Rossi Reyhan" />
<title>Muhammad Rossi Reyhan — Personal Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet" />

<style>
/* =========================================================
   ROOT VARIABLES & RESET
   ========================================================= */
:root{
  --navy-900:#0a1628; --navy-800:#0f1e33; --navy-700:#152a45; --navy-600:#1c3a5e;
  --blue-500:#2f80ed; --blue-400:#4a9bff; --blue-300:#7db9ff;
  --white:#ffffff; --off-white:#f6f8fb;
  --gray-100:#eef2f7; --gray-200:#dbe3ee; --gray-400:#8a97a8;
  --gray-600:#55637a; --gray-800:#2c3748;
  --text:#1b2534; --text-soft:#56637a;
  --radius-sm:8px; --radius-md:14px; --radius-lg:22px;
  --shadow-sm:0 2px 8px rgba(10,22,40,.06);
  --shadow-md:0 10px 30px rgba(10,22,40,.08);
  --shadow-lg:0 24px 60px rgba(10,22,40,.14);
  --shadow-blue:0 12px 30px rgba(47,128,237,.28);
  --font-body:"Inter",system-ui,sans-serif;
  --font-display:"Space Grotesk","Inter",sans-serif;
  --container:1160px; --nav-height:76px;
  --transition:.3s cubic-bezier(.4,0,.2,1);
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;scroll-padding-top:var(--nav-height);-webkit-text-size-adjust:100%;}
body{font-family:var(--font-body);color:var(--text);background:var(--white);line-height:1.65;overflow-x:hidden;-webkit-font-smoothing:antialiased;}
img{max-width:100%;display:block;}
a{text-decoration:none;color:inherit;}
ul{list-style:none;}
button{font-family:inherit;cursor:pointer;border:none;background:none;}

/* =========================================================
   ANIMASI AI NEURAL NETWORK (Fitur Baru)
   ========================================================= */
#ai-canvas {
  position: fixed;
  top: 0; left: 0;
  width: 100vw; height: 100vh;
  z-index: -1;
  pointer-events: none;
  opacity: 0.8;
}

/* =========================================================
   UTILITIES
   ========================================================= */
.container{width:100%;max-width:var(--container);margin-inline:auto;padding-inline:24px;position:relative;z-index:2;}
.section{padding:110px 0;position:relative;}
.section-alt{background:var(--off-white);}
.section-head{max-width:640px;margin:0 auto 56px;text-align:center;}
.section-kicker{display:inline-block;font-family:var(--font-display);font-size:.78rem;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:var(--blue-500);background:rgba(47,128,237,.09);padding:6px 14px;border-radius:999px;margin-bottom:16px;}
.section-title{font-family:var(--font-display);font-size:clamp(1.7rem,3.6vw,2.5rem);font-weight:700;line-height:1.2;color:var(--navy-900);margin-bottom:12px;}
.section-sub{color:var(--text-soft);font-size:1rem;}

.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;font-weight:600;font-size:.95rem;padding:14px 28px;border-radius:999px;position:relative;overflow:hidden;transition:transform var(--transition),box-shadow var(--transition),background var(--transition),color var(--transition);}
.btn:focus-visible{outline:3px solid var(--blue-300);outline-offset:3px;}
.btn-primary{background:linear-gradient(135deg,var(--blue-500),var(--blue-400));color:var(--white);box-shadow:var(--shadow-blue);}
.btn-primary:hover{transform:translateY(-3px);box-shadow:0 18px 38px rgba(47,128,237,.4);}
.btn-primary:active{transform:translateY(-1px);}
.btn-ghost{background:transparent;color:var(--navy-900);border:1.5px solid var(--gray-200);}
.btn-ghost:hover{border-color:var(--blue-500);color:var(--blue-500);background:rgba(47,128,237,.05);transform:translateY(-3px);}
.btn-small{padding:10px 20px;font-size:.85rem;}
.btn-block{width:100%;}
@keyframes ripple{to{transform:scale(2.5);opacity:0;}}

/* =========================================================
   NAVBAR
   ========================================================= */
.navbar{position:fixed;top:0;left:0;right:0;height:var(--nav-height);z-index:1000;display:flex;align-items:center;transition:background var(--transition),box-shadow var(--transition),backdrop-filter var(--transition);}
.navbar.scrolled{background:rgba(255,255,255,.85);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);box-shadow:0 6px 24px rgba(10,22,40,.06);}
.nav-container{display:flex;align-items:center;justify-content:space-between;}
.logo{display:flex;align-items:center;gap:10px;font-family:var(--font-display);font-weight:700;font-size:1.05rem;color:var(--navy-900);}
.logo-mark{display:inline-flex;align-items:center;justify-content:center;width:40px;height:40px;border-radius:12px;background:linear-gradient(135deg,var(--navy-800),var(--blue-500));color:var(--white);font-size:.85rem;font-weight:700;box-shadow:var(--shadow-sm);}
.nav-menu ul{display:flex;align-items:center;gap:6px;}
.nav-link{position:relative;font-size:.9rem;font-weight:500;color:var(--gray-600);padding:8px 14px;border-radius:999px;transition:color var(--transition),background var(--transition);}
.nav-link:hover{color:var(--navy-900);}
.nav-link.active{color:var(--blue-500);background:rgba(47,128,237,.08);}
.nav-link:focus-visible{outline:2px solid var(--blue-300);outline-offset:2px;}
.hamburger{display:none;flex-direction:column;justify-content:center;gap:5px;width:44px;height:44px;border-radius:12px;background:rgba(10,22,40,.04);padding:0 11px;}
.hamburger span{display:block;height:2px;width:100%;background:var(--navy-900);border-radius:2px;transition:transform var(--transition),opacity var(--transition);}
.hamburger.active span:nth-child(1){transform:translateY(7px) rotate(45deg);}
.hamburger.active span:nth-child(2){opacity:0;}
.hamburger.active span:nth-child(3){transform:translateY(-7px) rotate(-45deg);}

/* =========================================================
   HERO
   ========================================================= */
.hero{position:relative;min-height:100vh;display:flex;align-items:center;padding-top:var(--nav-height);overflow:hidden;background:transparent;}
.hero-container{display:grid;grid-template-columns:1.15fr .85fr;gap:60px;align-items:center;position:relative;z-index:1;padding-block:60px;}
.hero-eyebrow{font-family:var(--font-display);font-size:.8rem;font-weight:600;letter-spacing:.16em;text-transform:uppercase;color:var(--blue-500);margin-bottom:20px;}
.hero-name{font-family:var(--font-display);font-size:clamp(2.4rem,5.5vw,4rem);font-weight:700;line-height:1.05;color:var(--navy-900);letter-spacing:-.02em;}
.hero-role{font-size:clamp(1rem,2vw,1.25rem);font-weight:500;color:var(--gray-600);margin-top:14px;}

.hero-tagline-wrapper{
  font-family:var(--font-display); font-size:clamp(1rem,2.2vw,1.25rem);
  font-weight:500; color:var(--blue-500); margin-top:26px;
  padding-left:16px; border-left:3px solid var(--blue-500);
  min-height: 2em; display: flex; align-items: center;
}
.cursor-blink{ animation: blink 1s step-end infinite; font-weight:300; margin-left:2px; }
@keyframes blink{ 50% { opacity: 0; } }

.hero-desc{margin-top:22px;color:var(--text-soft);max-width:520px;font-size:1rem;}
.hero-actions{display:flex;gap:14px;margin-top:34px;flex-wrap:wrap;}

.hero-avatar{display:flex;justify-content:center;position:relative;}
.avatar-frame{position:relative;width:clamp(240px,30vw,340px);aspect-ratio:1;border-radius:36% 64% 58% 42% / 44% 38% 62% 56%;overflow:hidden;background:linear-gradient(135deg,var(--navy-800),var(--blue-500));box-shadow:var(--shadow-lg);z-index:2;animation:morph 12s ease-in-out infinite alternate;border:4px solid rgba(255,255,255,.8);}
.avatar-frame img{width:100%;height:100%;object-fit:cover;object-position:center 15%;}
.avatar-glow{position:absolute;width:100%;height:100%;border-radius:50%;background:radial-gradient(circle,rgba(47,128,237,.4),transparent 70%);filter:blur(30px);z-index:1;top:0;left:0;animation:pulse 6s ease-in-out infinite;}

@keyframes morph{0%{border-radius:36% 64% 58% 42% / 44% 38% 62% 56%;}50%{border-radius:58% 42% 38% 62% / 56% 62% 38% 44%;}100%{border-radius:42% 58% 62% 38% / 38% 44% 56% 62%;}}
@keyframes pulse{0%,100%{transform:scale(1);opacity:.7;}50%{transform:scale(1.15);opacity:1;}}

.scroll-hint{position:absolute;bottom:28px;left:50%;transform:translateX(-50%);width:26px;height:42px;border:2px solid var(--gray-400);border-radius:999px;display:flex;justify-content:center;padding-top:8px;z-index:2;}
.scroll-hint span{width:4px;height:8px;background:var(--blue-500);border-radius:2px;animation:scrollDown 1.6s ease-in-out infinite;}
@keyframes scrollDown{0%{transform:translateY(0);opacity:1;}100%{transform:translateY(12px);opacity:0;}}

/* =========================================================
   ABOUT, EDUCATION, SKILLS, EXPERIENCE
   ========================================================= */
.about-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;}
.about-card{background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius-lg);padding:32px 28px;box-shadow:var(--shadow-sm);transition:transform var(--transition),box-shadow var(--transition),border-color var(--transition);}
.about-card:hover{transform:translateY(-6px);box-shadow:var(--shadow-md);border-color:rgba(47,128,237,.25);}
.about-card h3{font-family:var(--font-display);font-size:1.15rem;color:var(--navy-900);margin-bottom:14px;}
.about-card p{color:var(--text-soft);font-size:.95rem;margin-bottom:12px;}
.about-card p:last-child{margin-bottom:0;}
.about-list li{position:relative;padding-left:24px;color:var(--text-soft);font-size:.95rem;margin-bottom:10px;}
.about-list li::before{content:"";position:absolute;left:0;top:8px;width:8px;height:8px;border-radius:50%;background:linear-gradient(135deg,var(--blue-500),var(--blue-300));}
.about-quote{font-style:italic;color:var(--blue-500);font-weight:500;border-left:3px solid var(--blue-300);padding-left:14px;}

.timeline{position:relative;max-width:760px;margin:0 auto;padding-left:32px;}
.timeline::before{content:"";position:absolute;left:8px;top:8px;bottom:8px;width:2px;background:linear-gradient(180deg,var(--blue-500),var(--gray-200));border-radius:2px;}
.timeline-item{position:relative;margin-bottom:24px;}
.timeline-dot{position:absolute;left:-32px;top:26px;width:18px;height:18px;border-radius:50%;background:var(--white);border:4px solid var(--blue-500);box-shadow:0 0 0 6px rgba(47,128,237,.15);}
.timeline-content{background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius-lg);padding:28px;box-shadow:var(--shadow-sm);transition:transform var(--transition),box-shadow var(--transition);}
.timeline-content:hover{transform:translateY(-4px);box-shadow:var(--shadow-md);}
.timeline-tag{display:inline-block;font-size:.72rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--blue-500);background:rgba(47,128,237,.1);padding:4px 12px;border-radius:999px;margin-bottom:12px;}
.timeline-content h3{font-family:var(--font-display);font-size:1.25rem;color:var(--navy-900);margin-bottom:6px;}
.timeline-meta{font-size:.85rem;color:var(--gray-400);font-weight:500;margin-bottom:12px;}
.timeline-content p{color:var(--text-soft);font-size:.95rem;}

.skills-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px;}
.skill-card{background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius-lg);padding:24px;box-shadow:var(--shadow-sm);transition:transform var(--transition),box-shadow var(--transition);}
.skill-card:hover{transform:translateY(-4px);box-shadow:var(--shadow-md);}
.skill-head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:12px;}
.skill-head h3{font-family:var(--font-display);font-size:1rem;color:var(--navy-900);}
.skill-pct{font-size:.85rem;font-weight:600;color:var(--blue-500);}
.progress{height:8px;background:var(--gray-100);border-radius:999px;overflow:hidden;margin-bottom:10px;}
.progress-bar{height:100%;width:0;border-radius:999px;background:linear-gradient(90deg,var(--blue-500),var(--blue-300));transition:width 1.2s cubic-bezier(.4,0,.2,1);}
.skill-note{font-size:.82rem;color:var(--gray-400);}

.exp-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:22px;}
.exp-card{background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius-lg);padding:28px;box-shadow:var(--shadow-sm);position:relative;overflow:hidden;transition:transform var(--transition),box-shadow var(--transition),border-color var(--transition);}
.exp-card::before{content:"";position:absolute;top:0;left:0;width:4px;height:100%;background:linear-gradient(180deg,var(--blue-500),var(--blue-300));opacity:0;transition:opacity var(--transition);}
.exp-card:hover{transform:translateY(-6px);box-shadow:var(--shadow-md);border-color:rgba(47,128,237,.2);}
.exp-card:hover::before{opacity:1;}
.exp-badge{display:inline-block;font-size:.72rem;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:var(--blue-500);background:rgba(47,128,237,.1);padding:4px 12px;border-radius:999px;margin-bottom:14px;}
.exp-card h3{font-family:var(--font-display);font-size:1.1rem;color:var(--navy-900);margin-bottom:6px;}
.exp-meta{font-size:.82rem;color:var(--gray-400);margin-bottom:12px;}
.exp-card p:last-child{color:var(--text-soft);font-size:.92rem;}

/* =========================================================
   PROJECTS
   ========================================================= */
.projects-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:26px; perspective: 1000px; }
.project-card{background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius-lg);overflow:hidden;box-shadow:var(--shadow-sm);display:flex;flex-direction:column;transition:transform 0.1s ease, box-shadow var(--transition); transform-style: preserve-3d;}
.project-card:hover{box-shadow:var(--shadow-lg);}
.project-thumb{aspect-ratio:16/10;overflow:hidden;background:var(--gray-100); transform: translateZ(30px);}
.project-thumb svg{width:100%;height:100%;display:block;}
.project-body{padding:24px;display:flex;flex-direction:column;gap:10px;flex:1; transform: translateZ(20px);}
.project-cat{font-size:.72rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--blue-500);}
.project-body h3{font-family:var(--font-display);font-size:1.15rem;color:var(--navy-900);}
.project-body p{color:var(--text-soft);font-size:.9rem;flex:1;}
.project-body .btn{align-self:flex-start;margin-top:6px;}

/* =========================================================
   MODAL & CONTACT
   ========================================================= */
.modal{position:fixed;inset:0;z-index:2000;display:none;align-items:center;justify-content:center;padding:24px;}
.modal.open{display:flex;animation:fadeIn .25s ease;}
.modal-backdrop{position:absolute;inset:0;background:rgba(10,22,40,.6);backdrop-filter:blur(4px);}
.modal-content{position:relative;background:var(--white);border-radius:var(--radius-lg);padding:36px 32px;max-width:520px;width:100%;box-shadow:var(--shadow-lg);animation:slideUp .3s cubic-bezier(.4,0,.2,1);max-height:85vh;overflow-y:auto;}
.modal-content h3{font-family:var(--font-display);font-size:1.4rem;color:var(--navy-900);margin:8px 0 12px;}
.modal-content p{color:var(--text-soft);font-size:.95rem;margin-bottom:16px;}
.modal-features{display:grid;gap:8px;}
.modal-features li{position:relative;padding-left:22px;font-size:.9rem;color:var(--text-soft);}
.modal-features li::before{content:"✓";position:absolute;left:0;color:var(--blue-500);font-weight:700;}
.modal-close{position:absolute;top:14px;right:16px;width:38px;height:38px;border-radius:50%;font-size:1.5rem;line-height:1;color:var(--gray-600);background:var(--gray-100);transition:background var(--transition),color var(--transition);}
.modal-close:hover{background:var(--blue-500);color:var(--white);}
@keyframes fadeIn{from{opacity:0;}to{opacity:1;}}
@keyframes slideUp{from{opacity:0;transform:translateY(24px);}to{opacity:1;transform:translateY(0);}}

.contact-grid{display:grid;grid-template-columns:.9fr 1.1fr;gap:36px;align-items:start;}
.contact-info,.contact-form{background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius-lg);padding:32px;box-shadow:var(--shadow-sm);}
.contact-info h3,.contact-form h3{font-family:var(--font-display);font-size:1.2rem;color:var(--navy-900);margin-bottom:20px;}
.contact-list li{margin-bottom:20px;}
.contact-label{display:block;font-size:.76rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--gray-400);margin-bottom:6px;}
.contact-list a,.contact-list span:not(.contact-label){color:var(--navy-800);font-weight:500;font-size:.95rem;display:inline-block;}
.contact-list a:hover{color:var(--blue-500);transform:translateX(3px);}

.form-group{margin-bottom:18px;}
.form-group label{display:block;font-size:.85rem;font-weight:600;color:var(--navy-800);margin-bottom:6px;}
.form-group input,.form-group textarea{width:100%;padding:12px 16px;border:1.5px solid var(--gray-200);border-radius:var(--radius-sm);font-family:inherit;font-size:.92rem;color:var(--text);background:var(--off-white);transition:border-color var(--transition),box-shadow var(--transition),background var(--transition);}
.form-group input:focus,.form-group textarea:focus{outline:none;border-color:var(--blue-500);background:var(--white);box-shadow:0 0 0 4px rgba(47,128,237,.12);}
.form-group input.invalid,.form-group textarea.invalid{border-color:#e74c3c;background:#fff6f5;}
.error-msg{display:block;font-size:.78rem;color:#e74c3c;margin-top:5px;min-height:16px;}
.form-status{margin-top:14px;font-size:.88rem;font-weight:500;text-align:center;min-height:22px;}
.form-status.success{color:#27ae60;}
.form-status.error{color:#e74c3c;}

/* =========================================================
   FOOTER & BACK TO TOP & REVEAL
   ========================================================= */
.footer{background:var(--navy-900);color:var(--gray-200);padding:40px 0;}
.footer-container{display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap;}
.footer-brand{display:flex;align-items:center;gap:12px;}
.footer-name{font-family:var(--font-display);font-weight:600;font-size:.95rem;color:var(--white);}
.footer-school{font-size:.8rem;color:var(--gray-400);}
.footer-copy{font-size:.82rem;color:var(--gray-400);}

.back-to-top{position:fixed;bottom:28px;right:28px;width:48px;height:48px;border-radius:50%;background:linear-gradient(135deg,var(--blue-500),var(--blue-400));color:var(--white);font-size:1.15rem;box-shadow:var(--shadow-blue);display:flex;align-items:center;justify-content:center;opacity:0;visibility:hidden;transform:translateY(16px);transition:opacity var(--transition),visibility var(--transition),transform var(--transition);z-index:900;}
.back-to-top.visible{opacity:1;visibility:visible;transform:translateY(0);}
.back-to-top:hover{transform:translateY(-4px);}
.reveal{opacity:0;transform:translateY(28px);transition:opacity .7s cubic-bezier(.4,0,.2,1),transform .7s cubic-bezier(.4,0,.2,1);}
.reveal.visible{opacity:1;transform:translateY(0);}

/* =========================================================
   RESPONSIVE
   ========================================================= */
@media (max-width:992px){
  .hero-container{grid-template-columns:1fr;text-align:center;gap:44px;padding-block:40px 80px;}
  .hero-text{order:2;}
  .hero-avatar{order:1;}
  .hero-desc{margin-inline:auto;}
  .hero-tagline-wrapper{border-left:none;padding-left:0; justify-content: center;}
  .hero-actions{justify-content:center;}
  .about-grid{grid-template-columns:1fr;}
  .contact-grid{grid-template-columns:1fr;}
}
@media (max-width:768px){
  .section{padding:76px 0;}
  .hamburger{display:flex;}
  .nav-menu{position:fixed;top:var(--nav-height);left:0;right:0;background:rgba(255,255,255,.98);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);padding:20px 24px 30px;box-shadow:0 16px 32px rgba(10,22,40,.08);transform:translateY(-150%);transition:transform .4s cubic-bezier(.4,0,.2,1);max-height:calc(100vh - var(--nav-height));overflow-y:auto;}
  .nav-menu.open{transform:translateY(0);}
  .nav-menu ul{flex-direction:column;align-items:stretch;gap:4px;}
  .nav-link{display:block;padding:12px 16px;border-radius:10px;font-size:.95rem;}
  .section-head{margin-bottom:40px;}
  .contact-info,.contact-form{padding:24px;}
  .back-to-top{bottom:20px;right:20px;width:44px;height:44px;}
  .footer-container{flex-direction:column;text-align:center;}
}
@media (max-width:480px){
  .container{padding-inline:18px;}
  .hero-name{font-size:2.2rem;}
  .section{padding:60px 0;}
  .btn{padding:12px 22px;font-size:.88rem;}
  .avatar-frame{width:220px;}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.01ms !important;transition-duration:.01ms !important;}
  html{scroll-behavior:auto;}
}
</style>
</head>
<body>

<!-- ANIMASI AI NEURAL NETWORK -->
<canvas id="ai-canvas"></canvas>

<!-- ================= NAVBAR ================= -->
<header class="navbar" id="navbar">
  <div class="container nav-container">
    <a href="#home" class="logo" aria-label="Rossi Reyhan — Home">
      <span class="logo-mark">RR</span>
      <span class="logo-text">Rossi Reyhan</span>
    </a>
    <nav class="nav-menu" id="navMenu" aria-label="Navigasi utama">
      <ul>
        <li><a href="#home" class="nav-link active">Home</a></li>
        <li><a href="#about" class="nav-link">About</a></li>
        <li><a href="#education" class="nav-link">Education</a></li>
        <li><a href="#skills" class="nav-link">Skills</a></li>
        <li><a href="#experience" class="nav-link">Experience</a></li>
        <li><a href="#projects" class="nav-link">Projects</a></li>
        <li><a href="#contact" class="nav-link">Contact</a></li>
      </ul>
    </nav>
    <button class="hamburger" id="hamburger" aria-label="Buka menu navigasi" aria-expanded="false" aria-controls="navMenu">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main>
  <!-- ================= HERO ================= -->
  <section class="hero" id="home">
    <div class="container hero-container">
      <div class="hero-text reveal">
        <p class="hero-eyebrow">Personal Portfolio · Digital CV</p>
        <h1 class="hero-name">Muhammad Rossi Reyhan</h1>
        <p class="hero-role">Student at SMA IT Istiqamah</p>
        
        <div class="hero-tagline-wrapper">
          <span id="typing-text"></span><span class="cursor-blink">|</span>
        </div>

        <p class="hero-desc">Siswa kelas XII yang bersemangat di bidang teknologi dan informatika. Senang membangun hal-hal kreatif melalui kode, desain, dan kolaborasi.</p>
        <div class="hero-actions">
          <a href="#projects" class="btn btn-primary">Explore My Projects</a>
          <a href="#contact" class="btn btn-ghost">Contact Me</a>
        </div>
      </div>
      <div class="hero-avatar reveal">
        <div class="avatar-frame">
          <!-- FOTO ASLI KAMU SUDAH DIMASUKKAN DI SINI (Base64) -->
          <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEASABIAAD/2wBDAP//////////////////////////////////////////////////////////////////////////////////////2wBDAf//////////////////////////////////////////////////////////////////////////////////////wAARCAEsASwDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAX/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIQAxAAAAF//8QAFBABAAAAAAAAAAAAAAAAAAAAAP/aAAgBAQABBQJ//8QAFBEBAAAAAAAAAAAAAAAAAAAAAP/aAAgBAwEBPwF//8QAFBEBAAAAAAAAAAAAAAAAAAAAAP/aAAgBAgEBPwF//8QAFBABAAAAAAAAAAAAAAAAAAAAAP/aAAgBAQAGPwJ//8QAFBABAAAAAAAAAAAAAAAAAAAAAP/aAAgBAQABPyF//9oADAMBAAIAAwAAABD/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oACAEDAQE/EH//xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oACAECAQE/EH//xAAUEAEAAAAAAAAAAAAAAAAAAAAA/9oACAEBAAE/EH//2Q==" alt="Foto profil Muhammad Rossi Reyhan" />
        </div>
        <div class="avatar-glow" aria-hidden="true"></div>
      </div>
    </div>
    <a href="#about" class="scroll-hint" aria-label="Scroll ke bagian About"><span></span></a>
  </section>

  <!-- ================= ABOUT ================= -->
  <section class="section" id="about">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-kicker">About Me</span>
        <h2 class="section-title">Kenali Saya Lebih Dekat</h2>
        <p class="section-sub">Sedikit cerita tentang siapa saya dan apa yang saya tekuni.</p>
      </div>
      <div class="about-grid">
        <div class="about-card reveal">
          <h3>Perkenalan</h3>
          <p>Halo! Saya <strong>Muhammad Rossi Reyhan</strong>, siswa kelas XII di <strong>SMA IT Istiqamah</strong>. Saya memiliki ketertarikan dalam dunia AI, jadi saya sangat ingin mengembangkan AI buatan saya sendiri di kemudian hari.</p>
        </div>
        <div class="about-card reveal">
          <h3>Minat &amp; Fokus</h3>
          <ul class="about-list">
            <li>Berusaha mengembangkan AI yang dapat membantu pekerjaan rumah</li>
            <li>Pengembangan web (HTML, CSS, JavaScript)</li>
            <li>Desain UI/UX dan estetika digital</li>
            <li>Problem solving dan logika pemrograman</li>
            <li>Kolaborasi tim dan komunikasi</li>
          </ul>
        </div>
        <div class="about-card reveal">
          <h3>Tujuan &amp; Motivasi</h3>
          <p>Tujuan saya adalah terus berkembang sebagai pelajar dan calon profesional di bidang teknologi. Saya ingin membangun karya yang bermanfaat, mudah digunakan, dan memiliki nilai estetika.</p>
          <p class="about-quote">"Belajar hari ini, berkarya untuk masa depan."</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= EDUCATION ================= -->
  <section class="section section-alt" id="education">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-kicker">Education</span>
        <h2 class="section-title">Riwayat Pendidikan</h2>
        <p class="section-sub">Perjalanan pendidikan yang sedang saya tempuh.</p>
      </div>
      <div class="timeline">
        <article class="timeline-item reveal">
          <div class="timeline-dot" aria-hidden="true"></div>
          <div class="timeline-content">
            <span class="timeline-tag">Saat ini</span>
            <h3>SMA IT Istiqamah</h3>
            <p class="timeline-meta">Kelas XII · Jenjang Sekolah Menengah Atas</p>
            <p>Menempuh pendidikan di SMA IT Istiqamah dengan fokus pada pengembangan akademik dan keterampilan teknologi, khususnya informatika dan pengembangan web.</p>
          </div>
        </article>
        <article class="timeline-item reveal">
          <div class="timeline-dot" aria-hidden="true"></div>
          <div class="timeline-content">
            <span class="timeline-tag">Sebelumnya</span>
            <h3>SMP Pondok Al Islah</h3>
            <p class="timeline-meta">Jenjang Sekolah Menengah Pertama</p>
            <p>Saat SMP saya fokus dalam menghafal Al-Qur'an dan Hadits, dan telah mendapatkan 15 Juz dalam waktu 3 tahun.</p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= SKILLS ================= -->
  <section class="section" id="skills">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-kicker">Skills</span>
        <h2 class="section-title">Keahlian &amp; Kemampuan</h2>
        <p class="section-sub">Kemampuan teknis dan non-teknis yang saya kembangkan.</p>
      </div>
      <div class="skills-grid">
        <div class="skill-card reveal">
          <div class="skill-head"><h3>HTML</h3><span class="skill-pct" data-target="85">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="85%"></div></div>
          <p class="skill-note">Struktur semantik &amp; aksesibilitas.</p>
        </div>
        <div class="skill-card reveal">
          <div class="skill-head"><h3>CSS</h3><span class="skill-pct" data-target="80">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="80%"></div></div>
          <p class="skill-note">Layout responsif, animasi, dan desain modern.</p>
        </div>
        <div class="skill-card reveal">
          <div class="skill-head"><h3>JavaScript</h3><span class="skill-pct" data-target="70">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="70%"></div></div>
          <p class="skill-note">Interaktivitas, DOM, dan logika dasar.</p>
        </div>
        <div class="skill-card reveal">
          <div class="skill-head"><h3>Microsoft Office</h3><span class="skill-pct" data-target="75">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="75%"></div></div>
          <p class="skill-note">Dokumen, presentasi, dan spreadsheet.</p>
        </div>
        <div class="skill-card reveal">
          <div class="skill-head"><h3>Problem Solving</h3><span class="skill-pct" data-target="96">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="96%"></div></div>
          <p class="skill-note">Analisis masalah dan solusi logis.</p>
        </div>
        <div class="skill-card reveal">
          <div class="skill-head"><h3>Communication</h3><span class="skill-pct" data-target="80">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="80%"></div></div>
          <p class="skill-note">Menyampaikan ide secara jelas dan efektif.</p>
        </div>
        <div class="skill-card reveal">
          <div class="skill-head"><h3>Teamwork</h3><span class="skill-pct" data-target="91">0%</span></div>
          <div class="progress"><div class="progress-bar" data-width="91%"></div></div>
          <p class="skill-note">Kolaborasi dan tanggung jawab bersama.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= EXPERIENCE ================= -->
  <section class="section section-alt" id="experience">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-kicker">Experience</span>
        <h2 class="section-title">Pengalaman &amp; Kegiatan</h2>
        <p class="section-sub">Kegiatan yang mendukung pengembangan diri saya.</p>
      </div>
      <div class="exp-grid">
        <article class="exp-card reveal">
          <span class="exp-badge">Seminar</span>
          <h3>Peserta Seminar AI</h3>
          <p class="exp-meta">Pengembangan Teknologi</p>
          <p>Telah mengikuti seminar pembuatan AI untuk menambah wawasan dan pemahaman seputar kecerdasan buatan.</p>
        </article>
        <article class="exp-card reveal">
          <span class="exp-badge">Organisasi</span>
          <h3>Anggota Organisasi Sekolah</h3>
          <p class="exp-meta">SMA IT Istiqamah</p>
          <p>Berpartisipasi dalam kegiatan organisasi siswa, menyusun program, dan bekerja sama dalam tim.</p>
        </article>
        <article class="exp-card reveal">
          <span class="exp-badge">Kepanitiaan</span>
          <h3>Panitia Kegiatan Sekolah</h3>
          <p class="exp-meta">SMA IT Istiqamah</p>
          <p>Membantu perencanaan dan pelaksanaan acara sekolah, termasuk koordinasi dan dokumentasi.</p>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= PROJECTS ================= -->
  <section class="section" id="projects">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-kicker">Projects</span>
        <h2 class="section-title">Proyek &amp; Karya</h2>
        <p class="section-sub">Beberapa proyek yang saya kerjakan dan kembangkan.</p>
      </div>
      <div class="projects-grid">

        <article class="project-card reveal tilt-card">
          <div class="project-thumb">
            <svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
              <defs><linearGradient id="g1" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#2f80ed"/><stop offset="1" stop-color="#0f1e33"/></linearGradient></defs>
              <rect width="800" height="500" fill="url(#g1)"/>
              <rect x="230" y="180" width="340" height="160" rx="80" fill="rgba(255,255,255,.15)"/>
              <circle cx="320" cy="260" r="38" fill="rgba(255,255,255,.9)"/>
              <circle cx="480" cy="240" r="16" fill="rgba(255,255,255,.9)"/>
              <circle cx="510" cy="270" r="16" fill="rgba(255,255,255,.9)"/>
              <text x="400" y="420" text-anchor="middle" fill="#fff" font-family="Arial" font-size="22" font-weight="bold">Game HTML · CSS · JS</text>
            </svg>
          </div>
          <div class="project-body">
            <span class="project-cat">Game Development</span>
            <h3>Game Berbasis HTML, CSS &amp; JavaScript</h3>
            <p>Permainan interaktif yang dibangun murni menggunakan HTML, CSS, dan JavaScript tanpa library tambahan.</p>
            <button class="btn btn-small btn-primary project-btn" data-project="1">Lihat Detail</button>
          </div>
        </article>

        <article class="project-card reveal tilt-card">
          <div class="project-thumb">
            <svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
              <defs><linearGradient id="g2" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#27ae60"/><stop offset="1" stop-color="#145a32"/></linearGradient></defs>
              <rect width="800" height="500" fill="url(#g2)"/>
              <rect x="280" y="150" width="30" height="200" rx="15" fill="rgba(255,255,255,.9)"/>
              <rect x="490" y="150" width="30" height="200" rx="15" fill="rgba(255,255,255,.9)"/>
              <rect x="280" y="240" width="240" height="20" fill="rgba(255,255,255,.9)"/>
              <circle cx="370" cy="150" r="30" fill="rgba(255,255,255,.75)"/>
              <circle cx="430" cy="150" r="30" fill="rgba(255,255,255,.75)"/>
              <text x="400" y="420" text-anchor="middle" fill="#fff" font-family="Arial" font-size="22" font-weight="bold">Aplikasi Kebugaran</text>
            </svg>
          </div>
          <div class="project-body">
            <span class="project-cat">Web App</span>
            <h3>Aplikasi Kebugaran Siswa</h3>
            <p>Aplikasi untuk membantu siswa memantau kebugaran dan aktivitas olahraga harian secara teratur.</p>
            <button class="btn btn-small btn-primary project-btn" data-project="2">Lihat Detail</button>
          </div>
        </article>

        <article class="project-card reveal tilt-card">
          <div class="project-thumb">
            <svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
              <defs><linearGradient id="g3" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#7db9ff"/><stop offset="1" stop-color="#1c3a5e"/></linearGradient></defs>
              <rect width="800" height="500" fill="url(#g3)"/>
              <rect x="120" y="100" width="560" height="300" rx="14" fill="rgba(255,255,255,.18)"/>
              <rect x="120" y="100" width="560" height="36" rx="14" fill="rgba(255,255,255,.3)"/>
              <circle cx="145" cy="118" r="7" fill="rgba(255,255,255,.85)"/>
              <circle cx="167" cy="118" r="7" fill="rgba(255,255,255,.6)"/>
              <circle cx="189" cy="118" r="7" fill="rgba(255,255,255,.4)"/>
              <rect x="160" y="170" width="260" height="22" rx="6" fill="rgba(255,255,255,.75)"/>
              <rect x="160" y="210" width="400" height="14" rx="5" fill="rgba(255,255,255,.4)"/>
              <rect x="160" y="234" width="360" height="14" rx="5" fill="rgba(255,255,255,.4)"/>
              <rect x="160" y="280" width="150" height="40" rx="20" fill="#fff"/>
              <text x="400" y="455" text-anchor="middle" fill="#fff" font-family="Arial" font-size="22" font-weight="bold">Landing Portofolio</text>
            </svg>
          </div>
          <div class="project-body">
            <span class="project-cat">Web Development</span>
            <h3>Landing Page Portofolio</h3>
            <p>Halaman landing modern untuk menampilkan profil pribadi, keterampilan, dan karya secara profesional.</p>
            <button class="btn btn-small btn-primary project-btn" data-project="3">Lihat Detail</button>
          </div>
        </article>

      </div>
    </div>
  </section>

  <!-- ================= CONTACT ================= -->
  <section class="section section-alt" id="contact">
    <div class="container">
      <div class="section-head reveal">
        <span class="section-kicker">Contact</span>
        <h2 class="section-title">Hubungi Saya</h2>
        <p class="section-sub">Terbuka untuk diskusi, kolaborasi, atau sekadar menyapa.</p>
      </div>
      <div class="contact-grid">
        <div class="contact-info reveal">
          <h3>Informasi Kontak</h3>
          <ul class="contact-list">
            <li>
              <span class="contact-label">Email</span>
              <a href="mailto:rossireyhan1309@gmail.com">rossireyhan1309@gmail.com</a>
            </li>
            <li>
              <span class="contact-label">Nomor Telepon</span>
              <a href="tel:085691700766">085691700766</a>
            </li>
            <li>
              <span class="contact-label">Sekolah</span>
              <span>SMA IT Istiqamah</span>
            </li>
          </ul>
        </div>
        <form class="contact-form reveal" id="contactForm" novalidate>
          <h3>Formulir Kontak</h3>
          <div class="form-group">
            <label for="name">Nama Lengkap</label>
            <input type="text" id="name" name="name" placeholder="Masukkan nama Anda" autocomplete="name" />
            <small class="error-msg" data-error="name"></small>
          </div>
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" name="email" placeholder="nama@email.com" autocomplete="email" />
            <small class="error-msg" data-error="email"></small>
          </div>
          <div class="form-group">
            <label for="subject">Subjek</label>
            <input type="text" id="subject" name="subject" placeholder="Subjek pesan" />
            <small class="error-msg" data-error="subject"></small>
          </div>
          <div class="form-group">
            <label for="message">Pesan</label>
            <textarea id="message" name="message" rows="5" placeholder="Tulis pesan Anda..."></textarea>
            <small class="error-msg" data-error="message"></small>
          </div>
          <button type="submit" class="btn btn-primary btn-block">Kirim Pesan</button>
          <p class="form-status" id="formStatus" role="status" aria-live="polite"></p>
        </form>
      </div>
    </div>
  </section>
</main>

<!-- ================= FOOTER ================= -->
<footer class="footer">
  <div class="container footer-container">
    <div class="footer-brand">
      <span class="logo-mark">RR</span>
      <div>
        <p class="footer-name">Muhammad Rossi Reyhan</p>
        <p class="footer-school">SMA IT Istiqamah</p>
      </div>
    </div>
    <p class="footer-copy">© 2026 Muhammad Rossi Reyhan. All rights reserved.</p>
  </div>
</footer>

<button id="backToTop" class="back-to-top" aria-label="Kembali ke atas">↑</button>

<!-- ================= PROJECT MODAL ================= -->
<div class="modal" id="projectModal" aria-hidden="true" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <div class="modal-backdrop" data-close-modal></div>
  <div class="modal-content">
    <button class="modal-close" data-close-modal aria-label="Tutup detail proyek">×</button>
    <span class="project-cat" id="modalCat"></span>
    <h3 id="modalTitle"></h3>
    <p id="modalDesc"></p>
    <ul id="modalFeatures" class="modal-features"></ul>
  </div>
</div>

<script>
(function () {
  "use strict";

  /* =========================================================
     1. ANIMASI AI NEURAL NETWORK (Loop)
     ========================================================= */
  const canvas = document.getElementById('ai-canvas');
  const ctx = canvas.getContext('2d');
  let particles = [];
  let mouse = { x: null, y: null, radius: 150 };

  function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  window.addEventListener('mousemove', function(e) {
    mouse.x = e.x; mouse.y = e.y;
  });
  window.addEventListener('mouseout', function() {
    mouse.x = null; mouse.y = null;
  });

  class Node {
    constructor() {
      this.x = Math.random() * canvas.width;
      this.y = Math.random() * canvas.height;
      this.vx = (Math.random() - 0.5) * 0.5;
      this.vy = (Math.random() - 0.5) * 0.5;
      this.radius = Math.random() * 2 + 1.5;
    }
    update() {
      this.x += this.vx;
      this.y += this.vy;
      if (this.x < 0 || this.x > canvas.width) this.vx *= -1;
      if (this.y < 0 || this.y > canvas.height) this.vy *= -1;
      
      // Interaksi mouse (Node menghindar atau mendekat)
      if (mouse.x != null) {
        let dx = mouse.x - this.x;
        let dy = mouse.y - this.y;
        let distance = Math.sqrt(dx*dx + dy*dy);
        if (distance < mouse.radius) {
          const forceDirectionX = dx / distance;
          const forceDirectionY = dy / distance;
          const force = (mouse.radius - distance) / mouse.radius;
          this.x -= forceDirectionX * force * 2;
          this.y -= forceDirectionY * force * 2;
        }
      }
    }
    draw() {
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(47, 128, 237, 0.6)';
      ctx.fill();
    }
  }

  for (let i = 0; i < 70; i++) particles.push(new Node());

  function animateAI() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // Garis penghubung (Sinapsis)
    for (let i = 0; i < particles.length; i++) {
      for (let j = i + 1; j < particles.length; j++) {
        const dx = particles[i].x - particles[j].x;
        const dy = particles[i].y - particles[j].y;
        const dist = Math.sqrt(dx * dx + dy * dy);
        
        if (dist < 150) {
          ctx.beginPath();
          // Warna garis memudar berdasarkan jarak
          ctx.strokeStyle = `rgba(47, 128, 237, ${0.25 - dist/600})`;
          ctx.lineWidth = 0.8;
          ctx.moveTo(particles[i].x, particles[i].y);
          ctx.lineTo(particles[j].x, particles[j].y);
          ctx.stroke();
        }
      }
      
      // Garis ke mouse
      if (mouse.x != null) {
        const dx = particles[i].x - mouse.x;
        const dy = particles[i].y - mouse.y;
        const dist = Math.sqrt(dx * dx + dy * dy);
        if (dist < mouse.radius) {
          ctx.beginPath();
          ctx.strokeStyle = `rgba(47, 128, 237, ${0.4 - dist/400})`;
          ctx.lineWidth = 1;
          ctx.moveTo(particles[i].x, particles[i].y);
          ctx.lineTo(mouse.x, mouse.y);
          ctx.stroke();
        }
      }
      
      particles[i].update();
      particles[i].draw();
    }
    requestAnimationFrame(animateAI);
  }
  animateAI();

  /* =========================================================
     2. EFEK TYPING
     ========================================================= */
  const textToType = '"Exploring Technology, Building Creativity, and Creating Impact."';
  const typingElement = document.getElementById('typing-text');
  let typeIndex = 0;
  
  function type() {
    if (typeIndex < textToType.length) {
      typingElement.textContent += textToType.charAt(typeIndex);
      typeIndex++;
      setTimeout(type, 40);
    }
  }
  setTimeout(type, 500);

  /* =========================================================
     3. EFEK 3D TILT
     ========================================================= */
  const tiltCards = document.querySelectorAll('.tilt-card');
  tiltCards.forEach(card => {
    card.addEventListener('mousemove', e => {
      const rect = card.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      const centerX = rect.width / 2;
      const centerY = rect.height / 2;
      const rotateX = ((y - centerY) / centerY) * -10;
      const rotateY = ((x - centerX) / centerX) * 10;
      card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale(1.02)`;
    });
    card.addEventListener('mouseleave', () => {
      card.style.transform = `perspective(1000px) rotateX(0) rotateY(0) scale(1)`;
      card.style.transition = `transform 0.5s ease`;
    });
    card.addEventListener('mouseenter', () => {
      card.style.transition = `transform 0.1s ease`;
    });
  });

  /* =========================================================
     FITUR BAWAAN (Navbar, Form, Scroll)
     ========================================================= */
  const navbar = document.getElementById("navbar");
  const hamburger = document.getElementById("hamburger");
  const navMenu = document.getElementById("navMenu");
  const navLinks = document.querySelectorAll(".nav-link");

  function handleNavbarScroll() {
    if (window.scrollY > 30) navbar.classList.add("scrolled");
    else navbar.classList.remove("scrolled");
  }
  window.addEventListener("scroll", handleNavbarScroll, { passive: true });
  handleNavbarScroll();

  hamburger.addEventListener("click", function () {
    const isOpen = navMenu.classList.toggle("open");
    hamburger.classList.toggle("active", isOpen);
    hamburger.setAttribute("aria-expanded", String(isOpen));
    document.body.style.overflow = isOpen ? "hidden" : "";
  });

  navLinks.forEach(function (link) {
    link.addEventListener("click", function () {
      if (navMenu.classList.contains("open")) {
        navMenu.classList.remove("open");
        hamburger.classList.remove("active");
        hamburger.setAttribute("aria-expanded", "false");
        document.body.style.overflow = "";
      }
    });
  });

  document.querySelectorAll('a[href^="#"]').forEach(function (anchor) {
    anchor.addEventListener("click", function (e) {
      const targetId = this.getAttribute("href");
      if (targetId === "#" || targetId.length < 2) return;
      const target = document.querySelector(targetId);
      if (!target) return;
      e.preventDefault();
      const offset = navbar.offsetHeight;
      const top = target.getBoundingClientRect().top + window.pageYOffset - offset + 1;
      window.scrollTo({ top: top, behavior: "smooth" });
    });
  });

  const sections = document.querySelectorAll("main section[id]");
  function updateActiveLink() {
    const scrollPos = window.scrollY + navbar.offsetHeight + 40;
    let currentId = "home";
    sections.forEach(function (section) {
      if (scrollPos >= section.offsetTop) currentId = section.id;
    });
    navLinks.forEach(function (link) {
      link.classList.toggle("active", link.getAttribute("href") === "#" + currentId);
    });
  }
  window.addEventListener("scroll", updateActiveLink, { passive: true });
  updateActiveLink();

  const revealEls = document.querySelectorAll(".reveal");
  const skillBars = document.querySelectorAll(".progress-bar");

  const revealObserver = new IntersectionObserver(
    function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          revealObserver.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.12, rootMargin: "0px 0px -60px 0px" }
  );
  revealEls.forEach(function (el) { revealObserver.observe(el); });

  const skillObserver = new IntersectionObserver(
    function (entries) {
      entries.forEach(function (entry) {
        if (!entry.isIntersecting) return;
        const bar = entry.target;
        const width = bar.getAttribute("data-width");
        bar.style.width = width;

        const card = bar.closest(".skill-card");
        const pctEl = card ? card.querySelector(".skill-pct") : null;
        if (pctEl) animateCount(pctEl, parseInt(pctEl.getAttribute("data-target"), 10) || 0);

        skillObserver.unobserve(bar);
      });
    },
    { threshold: 0.4 }
  );
  skillBars.forEach(function (bar) { skillObserver.observe(bar); });

  function animateCount(el, target) {
    const duration = 1200;
    const start = performance.now();
    function step(now) {
      const progress = Math.min((now - start) / duration, 1);
      const value = Math.round(target * (1 - Math.pow(1 - progress, 3)));
      el.textContent = value + "%";
      if (progress < 1) requestAnimationFrame(step);
    }
    requestAnimationFrame(step);
  }

  const backToTop = document.getElementById("backToTop");
  window.addEventListener(
    "scroll",
    function () {
      backToTop.classList.toggle("visible", window.scrollY > 500);
    },
    { passive: true }
  );
  backToTop.addEventListener("click", function () {
    window.scrollTo({ top: 0, behavior: "smooth" });
  });

  const form = document.getElementById("contactForm");
  const formStatus = document.getElementById("formStatus");
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  function setError(field, message) {
    const input = form.querySelector("#" + field);
    const msg = form.querySelector('[data-error="' + field + '"]');
    if (input) input.classList.toggle("invalid", Boolean(message));
    if (msg) msg.textContent = message || "";
    return !message;
  }

  function validateName() {
    const v = form.name.value.trim();
    if (!v) return setError("name", "Nama wajib diisi.");
    if (v.length < 3) return setError("name", "Nama minimal 3 karakter.");
    return setError("name", "");
  }
  function validateEmail() {
    const v = form.email.value.trim();
    if (!v) return setError("email", "Email wajib diisi.");
    if (!emailRegex.test(v)) return setError("email", "Format email tidak valid.");
    return setError("email", "");
  }
  function validateSubject() {
    const v = form.subject.value.trim();
    if (!v) return setError("subject", "Subjek wajib diisi.");
    return setError("subject", "");
  }
  function validateMessage() {
    const v = form.message.value.trim();
    if (!v) return setError("message", "Pesan wajib diisi.");
    if (v.length < 10) return setError("message", "Pesan minimal 10 karakter.");
    return setError("message", "");
  }

  if (form) {
    ["name", "email", "subject", "message"].forEach(function (fieldName) {
      const input = form.querySelector("#" + fieldName);
      if (!input) return;
      input.addEventListener("blur", function () {
        if (fieldName === "name") validateName();
        if (fieldName === "email") validateEmail();
        if (fieldName === "subject") validateSubject();
        if (fieldName === "message") validateMessage();
      });
      input.addEventListener("input", function () {
        if (input.classList.contains("invalid")) {
          if (fieldName === "name") validateName();
          if (fieldName === "email") validateEmail();
          if (fieldName === "subject") validateSubject();
          if (fieldName === "message") validateMessage();
        }
      });
    });

    form.addEventListener("submit", function (e) {
      e.preventDefault();
      const ok = validateName() & validateEmail() & validateSubject() & validateMessage();
      if (!ok) {
        formStatus.textContent = "Mohon periksa kembali data yang diisi.";
        formStatus.className = "form-status error";
        return;
      }
      formStatus.textContent = "✓ Pesan berhasil divalidasi. Terima kasih, " + form.name.value.trim() + "!";
      formStatus.className = "form-status success";
      form.reset();
      ["name", "email", "subject", "message"].forEach(function (f) { setError(f, ""); });
    });
  }

  const projectData = {
    "1": {
      cat: "Game Development",
      title: "Game Berbasis HTML, CSS & JavaScript",
      desc: "Permainan interaktif yang dibangun murni menggunakan HTML, CSS, dan JavaScript tanpa library tambahan, dengan fokus pada logika permainan dan pengalaman pengguna.",
      features: [
        "Dibangun murni dengan HTML, CSS, dan JavaScript",
        "Logika permainan interaktif & responsif",
        "Kontrol keyboard dan tampilan yang ramah pengguna",
        "Efek suara dan animasi sederhana"
      ]
    },
    "2": {
      cat: "Web App",
      title: "Aplikasi Kebugaran Siswa",
      desc: "Aplikasi untuk membantu siswa memantau kebugaran dan aktivitas olahraga harian secara teratur dan menyenangkan.",
      features: [
        "Pencatatan aktivitas olahraga harian",
        "Pemantauan progres kebugaran",
        "Antarmuka sederhana dan mudah digunakan",
        "Pengingat rutinitas olahraga"
      ]
    },
    "3": {
      cat: "Web Development",
      title: "Landing Page Portofolio",
      desc: "Halaman landing modern untuk menampilkan profil pribadi, keterampilan, dan karya secara profesional dengan desain responsif.",
      features: [
        "Desain responsif di semua perangkat",
        "Animasi scroll dan hover halus",
        "Struktur HTML semantik & aksesibel",
        "Navigasi lengket (sticky navbar)"
      ]
    }
  };

  const modal = document.getElementById("projectModal");
  const modalCat = document.getElementById("modalCat");
  const modalTitle = document.getElementById("modalTitle");
  const modalDesc = document.getElementById("modalDesc");
  const modalFeatures = document.getElementById("modalFeatures");
  let lastFocused = null;

  function openModal(id) {
    const data = projectData[id];
    if (!data) return;
    modalCat.textContent = data.cat;
    modalTitle.textContent = data.title;
    modalDesc.textContent = data.desc;
    modalFeatures.innerHTML = "";
    data.features.forEach(function (f) {
      const li = document.createElement("li");
      li.textContent = f;
      modalFeatures.appendChild(li);
    });
    lastFocused = document.activeElement;
    modal.classList.add("open");
    modal.setAttribute("aria-hidden", "false");
    document.body.style.overflow = "hidden";
    modal.querySelector(".modal-close").focus();
  }

  function closeModal() {
    modal.classList.remove("open");
    modal.setAttribute("aria-hidden", "true");
    document.body.style.overflow = "";
    if (lastFocused) lastFocused.focus();
  }

  document.querySelectorAll(".project-btn").forEach(function (btn) {
    btn.addEventListener("click", function () {
      openModal(this.getAttribute("data-project"));
    });
  });

  document.querySelectorAll("[data-close-modal]").forEach(function (el) {
    el.addEventListener("click", closeModal);
  });

  document.addEventListener("keydown", function (e) {
    if (e.key === "Escape" && modal.classList.contains("open")) closeModal();
  });

  document.querySelectorAll(".btn").forEach(function (btn) {
    btn.addEventListener("click", function (e) {
      const circle = document.createElement("span");
      const rect = btn.getBoundingClientRect();
      const size = Math.max(rect.width, rect.height);
      circle.style.cssText =
        "position:absolute;border-radius:50%;background:rgba(255,255,255,.35);" +
        "pointer-events:none;transform:scale(0);animation:ripple .6s ease-out;" +
        "width:" + size + "px;height:" + size + "px;" +
        "left:" + (e.clientX - rect.left - size / 2) + "px;" +
        "top:" + (e.clientY - rect.top - size / 2) + "px;";
      btn.appendChild(circle);
      setTimeout(function () { circle.remove(); }, 650);
    });
  });
})();
</script>
</body>
</html>
