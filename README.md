<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Hilda Kathoni — Nairobi Real Estate</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,600;12..96,700;12..96,800&family=Hanken+Grotesk:wght@400;500;600&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet" />
<style>
  :root{
    --maroon:#6E1423;
    --maroon-deep:#4A0E18;
    --maroon-soft:#9B2D3B;
    --gold:#B8862B;
    --gold-soft:#E5C77A;
    --white:#FFFFFF;
    --blush:#FBF1F2;
    --blush2:#F6E7E9;
    --cream:#FBF7EF;
    --ink:#56131F;
    --muted:#9A6A70;
    --line:#ECD9DC;
    --radius:14px;
    --maxw:1180px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{margin:0;background:var(--white);color:var(--ink);font-family:"Hanken Grotesk",system-ui,sans-serif;font-size:17px;line-height:1.6;-webkit-font-smoothing:antialiased;}
  h1,h2,h3,h4{font-family:"Bricolage Grotesque",system-ui,sans-serif;font-weight:700;line-height:1.05;letter-spacing:-0.02em;margin:0;color:var(--maroon);}
  p{margin:0;}
  a{color:inherit;text-decoration:none;}
  .wrap{max-width:var(--maxw);margin:0 auto;padding:0 28px;}
  .mono{font-family:"Space Mono",monospace;}

  .eyebrow{font-family:"Space Mono",monospace;font-size:12px;letter-spacing:0.22em;text-transform:uppercase;color:var(--maroon-soft);display:inline-flex;align-items:center;gap:10px;}
  .eyebrow::before{content:"";width:26px;height:1px;background:var(--gold);}

  .btn{display:inline-flex;align-items:center;gap:9px;font-family:"Hanken Grotesk",sans-serif;font-weight:600;font-size:15px;padding:14px 24px;border-radius:100px;border:1.5px solid transparent;cursor:pointer;transition:transform .18s ease, background .18s ease, color .18s ease;}
  .btn-primary{background:var(--maroon);color:#fff;}
  .btn-primary:hover{transform:translateY(-2px);background:var(--maroon-soft);}
  .btn-outline{background:transparent;border-color:var(--maroon);color:var(--maroon);}
  .btn-outline:hover{transform:translateY(-2px);background:var(--maroon);color:#fff;}

  /* Nav */
  header.nav{position:sticky;top:0;z-index:50;background:rgba(255,255,255,.92);backdrop-filter:blur(10px);border-bottom:1px solid var(--line);}
  .nav-inner{display:flex;align-items:center;justify-content:space-between;height:70px;}
  .brand{display:flex;align-items:center;gap:12px;color:var(--maroon);}
  .brand .mark{width:34px;height:34px;border-radius:9px;background:var(--maroon);color:var(--cream);display:grid;place-items:center;font-family:"Bricolage Grotesque";font-weight:800;font-size:18px;}
  .brand b{font-family:"Bricolage Grotesque";font-weight:700;font-size:18px;letter-spacing:-0.01em;}
  .brand span{display:block;font-size:11px;letter-spacing:0.18em;text-transform:uppercase;color:var(--gold);font-family:"Space Mono",monospace;margin-top:1px;}
  .nav-links{display:flex;align-items:center;gap:28px;}
  .nav-links a{color:var(--ink);font-size:15px;font-weight:500;transition:color .15s;}
  .nav-links a:hover{color:var(--maroon-soft);}
  .nav-toggle{display:none;background:none;border:none;color:var(--maroon);cursor:pointer;}

  /* Hero */
  .hero{position:relative;overflow:hidden;background:radial-gradient(130% 110% at 82% -10%, var(--blush) 0%, #fff 58%);}
  .hero-inner{display:grid;grid-template-columns:1.05fr .95fr;gap:46px;align-items:center;padding:74px 0 86px;}
  .hero h1{font-size:clamp(42px,6.2vw,76px);letter-spacing:-0.03em;}
  .hero h1 em{font-style:normal;color:var(--maroon-soft);}
  .hero .lede{margin-top:24px;font-size:19px;color:#7c4a52;max-width:39ch;}
  .hero-cta{display:flex;gap:14px;margin-top:34px;flex-wrap:wrap;}
  .hero-stats{display:flex;gap:34px;margin-top:46px;flex-wrap:wrap;}
  .hero-stats div b{font-family:"Bricolage Grotesque";font-weight:700;font-size:30px;color:var(--maroon);display:block;}
  .hero-stats div span{font-size:13px;color:var(--muted);}

  .hero-photo{border-radius:20px;overflow:hidden;border:1px solid var(--line);box-shadow:0 30px 60px -38px rgba(110,20,35,.4);position:relative;background:#cfe2ee;}
  .hero-photo svg{display:block;width:100%;height:auto;}
  .hero-photo .cap{position:absolute;left:16px;bottom:16px;background:rgba(74,14,24,.82);color:var(--cream);font-family:"Space Mono",monospace;font-size:11px;letter-spacing:.12em;text-transform:uppercase;padding:6px 12px;border-radius:100px;}

  .block{padding:88px 0;}
  .block-head{max-width:60ch;margin-bottom:48px;}
  .block-head h2{font-size:clamp(30px,4vw,46px);margin-top:18px;}
  .block-head p.sub{margin-top:18px;color:var(--muted);font-size:18px;}

  /* Audiences */
  .aud-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;}
  .aud{background:var(--blush);border:1px solid var(--line);border-radius:var(--radius);padding:30px 28px;transition:transform .2s, box-shadow .2s, border-color .2s;}
  .aud:hover{transform:translateY(-4px);box-shadow:0 18px 40px -28px rgba(110,20,35,.4);border-color:var(--maroon-soft);}
  .aud .ico{width:46px;height:46px;border-radius:11px;background:var(--blush2);display:grid;place-items:center;margin-bottom:18px;color:var(--maroon);}
  .aud h3{font-size:22px;}
  .aud p{margin-top:10px;color:var(--muted);font-size:15.5px;}
  .aud ul{margin:16px 0 0;padding:0;list-style:none;}
  .aud li{font-size:14.5px;padding:6px 0 6px 22px;position:relative;color:var(--ink);}
  .aud li::before{content:"";position:absolute;left:0;top:13px;width:7px;height:7px;border-radius:2px;background:var(--gold);}

  /* Services */
  .svc-section{background:var(--blush);}
  .svc-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:0;border:1px solid var(--line);border-radius:18px;overflow:hidden;background:#fff;}
  .svc{padding:36px 32px;border-right:1px solid var(--line);}
  .svc:last-child{border-right:none;}
  .svc .num{font-family:"Space Mono",monospace;font-size:13px;color:var(--gold);}
  .svc h3{font-size:25px;margin-top:18px;}
  .svc p{margin-top:12px;color:var(--muted);font-size:15.5px;}
  .svc .tag{display:inline-block;margin-top:20px;font-family:"Space Mono",monospace;font-size:12px;color:var(--maroon);border:1px solid var(--line);border-radius:100px;padding:5px 12px;}

  /* Management */
  .manage{background:#fff;}
  .mtiles{display:grid;grid-template-columns:repeat(4,1fr);gap:20px;}
  .mtile{background:var(--blush);border:1px solid var(--line);border-radius:var(--radius);padding:26px 24px;transition:transform .2s, box-shadow .2s, border-color .2s;}
  .mtile:hover{transform:translateY(-4px);box-shadow:0 18px 40px -28px rgba(110,20,35,.4);border-color:var(--maroon-soft);}
  .mtile .mi{width:44px;height:44px;border-radius:11px;background:var(--blush2);display:grid;place-items:center;color:var(--maroon);margin-bottom:16px;}
  .mtile h3{font-size:18px;}
  .mtile p{margin-top:9px;color:var(--muted);font-size:14.5px;}
  .mcallout{margin-top:28px;display:flex;align-items:center;gap:22px;flex-wrap:wrap;background:var(--maroon);color:var(--cream);border-radius:18px;padding:28px 34px;}
  .mcallout .mc-text{flex:1;min-width:260px;}
  .mcallout .mc-text b{font-family:"Bricolage Grotesque";font-weight:700;font-size:21px;display:block;color:var(--gold-soft);}
  .mcallout .mc-text p{margin-top:8px;color:rgba(251,247,239,.85);font-size:15.5px;}
  .mcallout .mc-pill{font-family:"Space Mono",monospace;font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--maroon-deep);background:var(--gold-soft);padding:7px 16px;border-radius:100px;}

  /* Financing */
  .fin{background:var(--blush);}
  .fin-grid{display:grid;grid-template-columns:1fr 1.05fr;gap:48px;align-items:start;}
  .lenders{margin-top:26px;display:flex;flex-direction:column;gap:14px;}
  .lender{display:flex;align-items:center;gap:16px;background:#fff;border:1px solid var(--line);border-radius:12px;padding:16px 18px;}
  .lender .badge{width:52px;height:52px;border-radius:10px;display:grid;place-items:center;font-family:"Bricolage Grotesque";font-weight:800;color:#fff;flex:none;font-size:15px;}
  .lender h4{font-size:17px;color:var(--maroon);}
  .lender p{font-size:14px;color:var(--muted);margin-top:3px;}
  .fin-note{margin-top:22px;font-size:13px;color:var(--muted);line-height:1.5;}

  .calc{background:var(--maroon-deep);color:var(--cream);border-radius:20px;padding:34px 32px;box-shadow:0 28px 60px -34px rgba(74,14,24,.7);}
  .calc h3{font-size:22px;color:var(--cream);}
  .calc .calc-sub{font-size:14px;color:rgba(251,247,239,.72);margin-top:6px;}
  .field{margin-top:24px;}
  .field label{display:flex;justify-content:space-between;align-items:baseline;font-size:14px;color:rgba(251,247,239,.88);margin-bottom:10px;}
  .field label .val{font-family:"Space Mono",monospace;color:var(--gold-soft);font-size:16px;}
  input[type=range]{-webkit-appearance:none;appearance:none;width:100%;height:5px;border-radius:5px;background:rgba(251,247,239,.24);outline:none;cursor:pointer;}
  input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;appearance:none;width:22px;height:22px;border-radius:50%;background:var(--gold-soft);border:3px solid var(--maroon-deep);cursor:pointer;box-shadow:0 2px 8px rgba(0,0,0,.3);}
  input[type=range]::-moz-range-thumb{width:22px;height:22px;border-radius:50%;background:var(--gold-soft);border:3px solid var(--maroon-deep);cursor:pointer;}
  .term-toggle{display:flex;gap:8px;margin-top:10px;}
  .term-toggle button{flex:1;background:rgba(251,247,239,.08);border:1px solid rgba(251,247,239,.22);color:rgba(251,247,239,.82);font-family:"Space Mono",monospace;font-size:13px;padding:9px 0;border-radius:9px;cursor:pointer;transition:.15s;}
  .term-toggle button.active{background:var(--gold-soft);color:var(--maroon-deep);border-color:var(--gold-soft);font-weight:700;}
  .calc-out{margin-top:28px;display:grid;grid-template-columns:1fr 1fr;gap:14px;border-top:1px solid rgba(251,247,239,.18);padding-top:24px;}
  .calc-out .cell span{font-size:12px;color:rgba(251,247,239,.68);letter-spacing:.04em;text-transform:uppercase;font-family:"Space Mono",monospace;}
  .calc-out .cell b{display:block;font-family:"Bricolage Grotesque";font-weight:700;font-size:26px;color:var(--gold-soft);margin-top:6px;}
  .calc-out .cell.full{grid-column:1/-1;}
  .calc-flag{font-size:12.5px;color:rgba(251,247,239,.62);margin-top:18px;line-height:1.5;}

  /* Process */
  .steps{display:grid;grid-template-columns:repeat(4,1fr);gap:24px;}
  .step{position:relative;padding-top:26px;border-top:2px solid var(--line);}
  .step .n{font-family:"Space Mono",monospace;font-size:13px;color:var(--gold);}
  .step h3{font-size:19px;margin-top:14px;}
  .step p{font-size:14.5px;color:var(--muted);margin-top:8px;}

  /* Listings */
  .listings{background:var(--blush);}
  .list-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;}
  .card{background:#fff;border:1px solid var(--line);border-radius:16px;overflow:hidden;transition:transform .2s, box-shadow .2s;display:flex;flex-direction:column;}
  .card:hover{transform:translateY(-5px);box-shadow:0 22px 48px -30px rgba(110,20,35,.5);}
  .card .photo{height:188px;position:relative;overflow:hidden;}
  .card .photo svg{display:block;width:100%;height:100%;}
  .card .photo .type-pill{position:absolute;top:14px;left:14px;background:rgba(74,14,24,.85);color:var(--gold-soft);font-family:"Space Mono",monospace;font-size:11px;letter-spacing:.08em;text-transform:uppercase;padding:5px 12px;border-radius:100px;}
  .card .body{padding:20px 22px 24px;flex:1;display:flex;flex-direction:column;}
  .card h3{font-size:19px;}
  .card .loc{font-size:13.5px;color:var(--muted);margin-top:5px;}
  .card .price{margin-top:auto;padding-top:18px;font-family:"Space Mono",monospace;font-weight:700;font-size:21px;color:var(--maroon);}
  .card .price small{display:block;font-weight:400;font-size:11px;color:var(--muted);letter-spacing:.05em;text-transform:uppercase;margin-top:2px;}

  /* About */
  .about{background:#fff;}
  .about-grid{display:grid;grid-template-columns:.85fr 1.15fr;gap:50px;align-items:center;}
  .portrait{aspect-ratio:4/5;border-radius:20px;border:1px solid var(--line);background:linear-gradient(160deg,#8c2030,#4a0e18);display:grid;place-items:center;position:relative;overflow:hidden;box-shadow:0 30px 60px -38px rgba(110,20,35,.5);}
  .portrait .avatar{position:absolute;inset:0;width:100%;height:100%;display:block;}
  .portrait .pin{position:absolute;bottom:16px;left:16px;z-index:2;font-family:"Space Mono",monospace;font-size:12px;color:var(--gold-soft);letter-spacing:.08em;background:rgba(74,14,24,.6);padding:6px 12px;border-radius:100px;backdrop-filter:blur(3px);}
  .about h2{font-size:clamp(28px,3.6vw,42px);}
  .about .quote{font-size:20px;color:var(--maroon-soft);margin-top:22px;line-height:1.5;font-family:"Bricolage Grotesque";font-weight:500;}
  .about p.body{margin-top:18px;color:#7c4a52;font-size:16px;}
  .creds{display:flex;gap:26px;margin-top:28px;flex-wrap:wrap;}
  .creds div b{font-family:"Bricolage Grotesque";font-size:22px;color:var(--maroon);display:block;}
  .creds div span{font-size:13px;color:var(--muted);}

  /* Contact */
  .contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:start;}
  .contact h2{font-size:clamp(30px,4vw,46px);}
  .contact .sub{margin-top:18px;color:var(--muted);font-size:18px;max-width:42ch;}
  .channels{margin-top:32px;display:flex;flex-direction:column;gap:16px;}
  .channel{display:flex;align-items:center;gap:14px;font-size:16px;color:var(--ink);}
  .channel .ci{width:40px;height:40px;border-radius:10px;background:var(--blush2);display:grid;place-items:center;color:var(--maroon);flex:none;}
  .channel b{font-weight:600;}
  .channel span{display:block;font-size:13px;color:var(--muted);}

  .form{background:var(--blush);border:1px solid var(--line);border-radius:18px;padding:30px;}
  .form .row{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
  .form .group{margin-bottom:16px;}
  .form label{display:block;font-size:13px;font-weight:600;margin-bottom:7px;color:var(--maroon);}
  .form input,.form select,.form textarea{width:100%;padding:12px 14px;border:1px solid var(--line);border-radius:10px;font-family:inherit;font-size:15px;background:#fff;color:var(--ink);}
  .form input:focus,.form select:focus,.form textarea:focus{outline:2px solid var(--maroon);outline-offset:1px;border-color:var(--maroon);}
  .form textarea{resize:vertical;min-height:90px;}
  .form .btn{width:100%;justify-content:center;margin-top:6px;}
  .form-success{display:none;background:var(--blush2);border:1px solid var(--maroon);border-radius:12px;padding:18px;font-size:15px;color:var(--maroon);margin-top:14px;}

  /* Footer */
  footer.foot{background:var(--maroon-deep);color:rgba(251,247,239,.7);padding:54px 0 30px;}
  .foot-top{display:flex;justify-content:space-between;gap:30px;flex-wrap:wrap;align-items:flex-start;}
  .foot .brand,.foot .brand b{color:var(--cream);}
  .foot .brand .mark{background:var(--gold-soft);color:var(--maroon-deep);}
  .foot .brand span{color:var(--gold-soft);}
  .foot-links{display:flex;gap:60px;flex-wrap:wrap;}
  .foot-col h5{font-family:"Space Mono",monospace;font-size:12px;letter-spacing:.14em;text-transform:uppercase;color:var(--gold-soft);margin:0 0 14px;}
  .foot-col a{display:block;font-size:14.5px;color:rgba(251,247,239,.72);padding:4px 0;transition:.15s;}
  .foot-col a:hover{color:var(--gold-soft);}
  .foot-bottom{margin-top:40px;padding-top:22px;border-top:1px solid rgba(251,247,239,.16);display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap;font-size:13px;}

  @media (max-width:900px){
    .nav-links{display:none;}
    .nav-toggle{display:block;}
    .nav-links.open{display:flex;position:absolute;top:70px;left:0;right:0;flex-direction:column;gap:0;background:#fff;padding:10px 28px 20px;border-bottom:1px solid var(--line);}
    .nav-links.open a{padding:14px 0;border-bottom:1px solid var(--line);}
    .hero-inner{grid-template-columns:1fr;gap:34px;padding:52px 0 60px;}
    .aud-grid,.svc-grid,.list-grid,.steps{grid-template-columns:1fr;}
    .svc{border-right:none;border-bottom:1px solid var(--line);}
    .svc:last-child{border-bottom:none;}
    .mtiles{grid-template-columns:1fr 1fr;}
    .fin-grid,.about-grid,.contact-grid{grid-template-columns:1fr;gap:34px;}
    .form .row{grid-template-columns:1fr;}
    .block{padding:62px 0;}
  }
  @media (max-width:560px){
    .hero-stats{gap:22px;}
    .calc-out{grid-template-columns:1fr;}
    .mtiles{grid-template-columns:1fr;}
  }
  @media (prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important;}}
</style>
</head>
<body>

<!-- NAV -->
<header class="nav">
  <div class="wrap nav-inner">
    <a href="#top" class="brand">
      <div class="mark">HK</div>
      <div><b>Hilda Kathoni</b><span>Nairobi Real Estate</span></div>
    </a>
    <nav class="nav-links" id="navLinks">
      <a href="#audiences">Who I serve</a>
      <a href="#services">Services</a>
      <a href="#management">Management</a>
      <a href="#financing">Financing</a>
      <a href="#listings">Listings</a>
      <a href="#about">About</a>
      <a href="#contact" class="btn btn-primary" style="padding:10px 20px;">Book a consultation</a>
    </nav>
    <button class="nav-toggle" id="navToggle" aria-label="Open menu">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="4" y1="7" x2="20" y2="7"/><line x1="4" y1="12" x2="20" y2="12"/><line x1="4" y1="17" x2="20" y2="17"/></svg>
    </button>
  </div>
</header>

<!-- HERO -->
<section class="hero" id="top">
  <div class="wrap hero-inner">
    <div>
      <span class="eyebrow">Buy · Finance · Manage</span>
      <h1>Own a home in Nairobi — <em>from anywhere in the world.</em></h1>
      <p class="lede">I help local, diaspora and foreign buyers find, vet and secure property across Nairobi — and connect you to the lenders who finance it.</p>
      <div class="hero-cta">
        <a href="#contact" class="btn btn-primary">Book a free consultation →</a>
        <a href="#financing" class="btn btn-outline">Check what you can afford</a>
      </div>
      <div class="hero-stats">
        <div><b>5+</b><span>years in Nairobi property</span></div>
        <div><b>3</b><span>client types served</span></div>
        <div><b>KES&nbsp;10M</b><span>in loans I can connect you to</span></div>
      </div>
    </div>

    <div class="hero-photo">
      <svg viewBox="0 0 520 420" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Illustration of the Nairobi skyline">
        <defs>
          <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#F7E9EC"/><stop offset="100%" stop-color="#FBF4F0"/></linearGradient>
        </defs>
        <rect width="520" height="420" fill="url(#sky)"/>
        <circle cx="410" cy="96" r="46" fill="#E5C77A" opacity="0.5"/>
        <circle cx="410" cy="96" r="46" fill="none" stroke="#B8862B" stroke-width="1.4" opacity="0.6"/>
        <g fill="#fff" stroke="#6E1423" stroke-width="2">
          <rect x="40" y="250" width="60" height="120"/><rect x="110" y="200" width="56" height="170"/><rect x="360" y="230" width="54" height="140"/><rect x="424" y="195" width="58" height="175"/>
        </g>
        <g>
          <rect x="196" y="150" width="56" height="220" rx="28" fill="#fff" stroke="#6E1423" stroke-width="2.2"/>
          <ellipse cx="224" cy="150" rx="28" ry="9" fill="#fff" stroke="#6E1423" stroke-width="2.2"/>
          <path d="M196 138 Q224 116 252 138" fill="none" stroke="#B8862B" stroke-width="2.2"/>
          <line x1="224" y1="116" x2="224" y2="100" stroke="#B8862B" stroke-width="1.8"/>
          <circle cx="224" cy="97" r="3" fill="#B8862B"/>
        </g>
        <rect x="262" y="205" width="44" height="165" fill="#fff" stroke="#6E1423" stroke-width="2"/>
        <rect x="314" y="240" width="40" height="130" fill="#fff" stroke="#6E1423" stroke-width="2"/>
        <g stroke="#9B2D3B" stroke-width="1" opacity="0.55">
          <line x1="110" y1="226" x2="166" y2="226"/><line x1="110" y1="252" x2="166" y2="252"/><line x1="110" y1="278" x2="166" y2="278"/><line x1="110" y1="304" x2="166" y2="304"/><line x1="110" y1="330" x2="166" y2="330"/>
          <line x1="196" y1="185" x2="252" y2="185"/><line x1="196" y1="215" x2="252" y2="215"/><line x1="196" y1="245" x2="252" y2="245"/><line x1="196" y1="275" x2="252" y2="275"/><line x1="196" y1="305" x2="252" y2="305"/><line x1="196" y1="335" x2="252" y2="335"/>
          <line x1="424" y1="220" x2="482" y2="220"/><line x1="424" y1="248" x2="482" y2="248"/><line x1="424" y1="276" x2="482" y2="276"/><line x1="424" y1="304" x2="482" y2="304"/><line x1="424" y1="332" x2="482" y2="332"/>
        </g>
        <g stroke="#6E1423" stroke-width="2.4" fill="none">
          <path d="M150 372 L150 320"/><path d="M150 320 C150 308 134 304 120 302"/><path d="M150 320 C150 308 166 304 182 302"/>
        </g>
        <path d="M104 302 Q150 282 196 302" fill="#B8862B" opacity="0.25"/>
        <path d="M104 302 Q150 282 196 302" fill="none" stroke="#6E1423" stroke-width="2"/>
        <line x1="0" y1="372" x2="520" y2="372" stroke="#6E1423" stroke-width="2"/>
        <rect x="0" y="372" width="520" height="48" fill="#F1DDE0"/>
      </svg>
      <span class="cap">Nairobi · the green city in the sun</span>
    </div>
  </div>
</section>

<!-- AUDIENCES -->
<section class="block" id="audiences">
  <div class="wrap">
    <div class="block-head">
      <span class="eyebrow">Who I serve</span>
      <h2>Three kinds of buyers, one trusted guide on the ground.</h2>
      <p class="sub">Whether you're around the corner or across an ocean, you get the same local eyes, honest advice and end-to-end support.</p>
    </div>
    <div class="aud-grid">
      <div class="aud">
        <div class="ico"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 11l9-8 9 8"/><path d="M5 10v10h14V10"/><path d="M9 20v-6h6v6"/></svg></div>
        <h3>Domestic buyers</h3>
        <p>Living in Kenya and ready to buy your first home, upgrade, or invest in land close to home.</p>
        <ul><li>In-person viewings across Nairobi</li><li>First-time buyer guidance</li><li>Direct lender introductions</li></ul>
      </div>
      <div class="aud">
        <div class="ico"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><path d="M3 12h18"/><path d="M12 3a14 14 0 010 18 14 14 0 010-18z"/></svg></div>
        <h3>Diaspora buyers</h3>
        <p>Building a future back home from the UK, US, Gulf or beyond — without the worry of buying blind.</p>
        <ul><li>Video walkthroughs &amp; remote viewings</li><li>Title &amp; document due diligence</li><li>Trusted, transparent transfers</li></ul>
      </div>
      <div class="aud">
        <div class="ico"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 21h20"/><path d="M4 21V8l8-5 8 5v13"/><path d="M9 21v-6h6v6"/></svg></div>
        <h3>Foreign investors</h3>
        <p>International clients seeking returns in one of East Africa's fastest-growing property markets.</p>
        <ul><li>Market &amp; yield briefings</li><li>Ownership &amp; legal navigation</li><li>Full rental &amp; Airbnb management</li></ul>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="block svc-section" id="services">
  <div class="wrap">
    <div class="block-head">
      <span class="eyebrow">What I do</span>
      <h2>From a city apartment to an acre of land.</h2>
      <p class="sub">A focused practice in the three areas where buyers most need a guide they can trust.</p>
    </div>
    <div class="svc-grid">
      <div class="svc"><span class="num">01</span><h3>Apartment sales</h3><p>Move-in-ready and off-plan apartments across Kilimani, Westlands, Lavington, Kileleshwa and the wider city — sourced, shortlisted and viewed for you.</p><span class="tag">Studios → 4-bed</span></div>
      <div class="svc"><span class="num">02</span><h3>Bungalows &amp; homes</h3><p>Family bungalows and standalone homes in established and emerging neighbourhoods, matched to your budget, commute and lifestyle.</p><span class="tag">Gated &amp; standalone</span></div>
      <div class="svc"><span class="num">03</span><h3>Land procurement</h3><p>Verified plots for building or investment — with title searches, surveyor checks and a clear paper trail before a single shilling moves.</p><span class="tag">Title-verified plots</span></div>
    </div>
  </div>
</section>

<!-- MANAGEMENT -->
<section class="block manage" id="management">
  <div class="wrap">
    <div class="block-head">
      <span class="eyebrow">Property management</span>
      <h2>Bought a place? I'll run it for you.</h2>
      <p class="sub">Beyond buying, I manage Airbnb short-stays and long-term rentals end to end — so your property earns while you get on with life.</p>
    </div>
    <div class="mtiles">
      <div class="mtile"><div class="mi"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="18" height="14" rx="2"/><path d="M3 9h18"/><path d="M8 21h8"/><path d="M12 17v4"/></svg></div><h3>Listing &amp; setup</h3><p>Photos, pricing and polished listings on Airbnb, Booking.com and local channels.</p></div>
      <div class="mtile"><div class="mi"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M17 21v-2a4 4 0 00-4-4H6a4 4 0 00-4 4v2"/><circle cx="9.5" cy="7" r="4"/><path d="M22 21v-2a4 4 0 00-3-3.87"/></svg></div><h3>Guests &amp; tenants</h3><p>Bookings, check-ins, 24/7 guest support and careful tenant vetting.</p></div>
      <div class="mtile"><div class="mi"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 21v-4l11-11 4 4L7 21H3z"/><path d="M14 6l4 4"/></svg></div><h3>Cleaning &amp; upkeep</h3><p>Housekeeping, turnovers, restocking and trusted maintenance on call.</p></div>
      <div class="mtile"><div class="mi"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 1v22"/><path d="M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg></div><h3>Income &amp; reporting</h3><p>Rent and payouts collected, with clear monthly statements to your inbox.</p></div>
    </div>
    <div class="mcallout">
      <div class="mc-text"><b>Own a Nairobi property but live abroad?</b><p>This is built for you. I run your apartment or home as a hands-off income stream and keep you updated wherever you are — no agents to chase, no surprises.</p></div>
      <span class="mc-pill">Made for diaspora owners</span>
    </div>
  </div>
</section>

<!-- FINANCING -->
<section class="block fin" id="financing">
  <div class="wrap">
    <div class="fin-grid">
      <div>
        <span class="eyebrow">Financing</span>
        <h2 style="font-size:clamp(28px,3.6vw,42px);margin-top:18px;">You don't need the full amount up front.</h2>
        <p class="sub" style="color:var(--muted);margin-top:18px;font-size:18px;">I connect you directly to Kenya's leading mortgage lenders offering affordable housing loans of up to <b style="color:var(--maroon)">KES&nbsp;10 million</b> with a <b style="color:var(--maroon)">20% deposit</b>.</p>
        <div class="lenders">
          <div class="lender"><div class="badge" style="background:#E2231A;">EB</div><div><h4>Equity Bank</h4><p>Affordable housing &amp; mortgage financing for residents and the diaspora.</p></div></div>
          <div class="lender"><div class="badge" style="background:#006C35;">KCB</div><div><h4>KCB Bank</h4><p>Home loans and construction financing with flexible repayment terms.</p></div></div>
        </div>
        <p class="fin-note">I'll introduce you to the right lender and help prepare your application. Figures shown by the calculator are indicative estimates only — your actual rate, term and eligibility are set by the lender, not by me.</p>
      </div>
      <div class="calc" id="calc">
        <h3>What can you afford?</h3>
        <p class="calc-sub">Slide to a property price and see your deposit and estimated monthly repayment.</p>
        <div class="field"><label for="price">Property price <span class="val" id="priceVal">KES 8,000,000</span></label><input type="range" id="price" min="1000000" max="15000000" step="250000" value="8000000" /></div>
        <div class="field"><label for="rate">Interest rate (p.a.) <span class="val" id="rateVal">13.0%</span></label><input type="range" id="rate" min="9" max="18" step="0.5" value="13" /></div>
        <div class="field"><label>Repayment term</label>
          <div class="term-toggle" id="termToggle">
            <button data-term="10">10 yrs</button><button data-term="15">15 yrs</button><button data-term="20" class="active">20 yrs</button><button data-term="25">25 yrs</button>
          </div>
        </div>
        <div class="calc-out">
          <div class="cell"><span>20% deposit</span><b id="outDeposit">—</b></div>
          <div class="cell"><span>Loan amount</span><b id="outLoan">—</b></div>
          <div class="cell full"><span>Estimated monthly repayment</span><b id="outMonthly">—</b></div>
        </div>
        <p class="calc-flag" id="capFlag"></p>
      </div>
    </div>
  </div>
</section>

<!-- PROCESS -->
<section class="block" id="process">
  <div class="wrap">
    <div class="block-head"><span class="eyebrow">How it works</span><h2>A clear path — even when you're buying from abroad.</h2></div>
    <div class="steps">
      <div class="step"><span class="n">Step 01</span><h3>We talk</h3><p>A free call to understand your budget, goals and where you want to be.</p></div>
      <div class="step"><span class="n">Step 02</span><h3>I shortlist</h3><p>Curated properties with photos, video walkthroughs and honest notes.</p></div>
      <div class="step"><span class="n">Step 03</span><h3>We verify</h3><p>Title searches, surveyor checks and lender pre-approval before you commit.</p></div>
      <div class="step"><span class="n">Step 04</span><h3>You own it</h3><p>I manage transfer and paperwork through to the keys in your hand.</p></div>
    </div>
  </div>
</section>

<!-- LISTINGS -->
<section class="block listings" id="listings">
  <div class="wrap">
    <div class="block-head"><span class="eyebrow">Featured</span><h2>A taste of what's on the market.</h2><p class="sub">A small sample — ask me for current listings that match your budget and area.</p></div>
    <div class="list-grid">
      <div class="card">
        <div class="photo">
          <span class="type-pill">Apartment</span>
          <svg viewBox="0 0 400 240" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" aria-label="Illustration of an apartment building">
            <defs><linearGradient id="sky1" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#CBE2EF"/><stop offset="100%" stop-color="#EAF3F8"/></linearGradient></defs>
            <rect width="400" height="240" fill="url(#sky1)"/>
            <circle cx="330" cy="52" r="30" fill="#F4E4B8"/>
            <rect x="40" y="70" width="150" height="150" fill="#E9DEC8"/>
            <rect x="200" y="40" width="150" height="180" fill="#F3EAD7"/>
            <g fill="#A7C6D9" stroke="#6E1423" stroke-width="1.4">
              <rect x="58" y="92" width="28" height="22"/><rect x="98" y="92" width="28" height="22"/><rect x="138" y="92" width="28" height="22"/>
              <rect x="58" y="128" width="28" height="22"/><rect x="98" y="128" width="28" height="22"/><rect x="138" y="128" width="28" height="22"/>
              <rect x="58" y="164" width="28" height="22"/><rect x="98" y="164" width="28" height="22"/><rect x="138" y="164" width="28" height="22"/>
              <rect x="218" y="62" width="30" height="24"/><rect x="262" y="62" width="30" height="24"/><rect x="306" y="62" width="30" height="24"/>
              <rect x="218" y="102" width="30" height="24"/><rect x="262" y="102" width="30" height="24"/><rect x="306" y="102" width="30" height="24"/>
              <rect x="218" y="142" width="30" height="24"/><rect x="262" y="142" width="30" height="24"/><rect x="306" y="142" width="30" height="24"/>
              <rect x="218" y="182" width="30" height="24"/><rect x="262" y="182" width="30" height="24"/><rect x="306" y="182" width="30" height="24"/>
            </g>
            <rect x="0" y="220" width="400" height="20" fill="#8FA86E"/>
            <g stroke="#6E1423" stroke-width="2"><circle cx="372" cy="206" r="14" fill="#7E9A5E"/><line x1="372" y1="220" x2="372" y2="206"/></g>
          </svg>
        </div>
        <div class="body"><h3>2-Bed apartment</h3><p class="loc">📍 Kilimani, Nairobi</p><div class="price">KES 9,800,000<small>Off-plan · ready 2026</small></div></div>
      </div>

      <div class="card">
        <div class="photo">
          <span class="type-pill">Bungalow</span>
          <svg viewBox="0 0 400 240" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" aria-label="Illustration of a bungalow home">
            <defs><linearGradient id="sky2" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#CFE5EE"/><stop offset="100%" stop-color="#ECF4F7"/></linearGradient></defs>
            <rect width="400" height="240" fill="url(#sky2)"/>
            <circle cx="70" cy="50" r="26" fill="#F4E4B8"/>
            <rect x="0" y="188" width="400" height="52" fill="#90A86E"/>
            <rect x="118" y="120" width="200" height="80" fill="#F1E7D2"/>
            <polygon points="108,120 218,66 328,120" fill="#B5542F"/>
            <polygon points="218,66 328,120 328,112 222,62" fill="#9C4626"/>
            <rect x="198" y="150" width="40" height="50" fill="#6E1423"/>
            <circle cx="230" cy="176" r="2.6" fill="#E5C77A"/>
            <g fill="#A7C6D9" stroke="#6E1423" stroke-width="1.6"><rect x="140" y="142" width="38" height="34"/><rect x="262" y="142" width="38" height="34"/></g>
            <line x1="159" y1="142" x2="159" y2="176" stroke="#6E1423" stroke-width="1.2"/><line x1="140" y1="159" x2="178" y2="159" stroke="#6E1423" stroke-width="1.2"/>
            <line x1="281" y1="142" x2="281" y2="176" stroke="#6E1423" stroke-width="1.2"/><line x1="262" y1="159" x2="300" y2="159" stroke="#6E1423" stroke-width="1.2"/>
            <path d="M198 200 L238 200 L228 240 L208 240 Z" fill="#C9B79A"/>
            <g><rect x="70" y="150" width="7" height="40" fill="#7C4A2E"/><circle cx="73" cy="142" r="24" fill="#7E9A5E"/><circle cx="73" cy="142" r="24" fill="none" stroke="#6E1423" stroke-width="1.6"/></g>
          </svg>
        </div>
        <div class="body"><h3>3-Bed family bungalow</h3><p class="loc">📍 Kitengela, Kajiado</p><div class="price">KES 12,500,000<small>Gated · ½ acre</small></div></div>
      </div>

      <div class="card">
        <div class="photo">
          <span class="type-pill">Land</span>
          <svg viewBox="0 0 400 240" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" aria-label="Illustration of a land plot for sale">
            <defs><linearGradient id="sky3" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#D2E6EE"/><stop offset="100%" stop-color="#EEF5F7"/></linearGradient></defs>
            <rect width="400" height="240" fill="url(#sky3)"/>
            <circle cx="60" cy="48" r="24" fill="#F4E4B8"/>
            <rect x="0" y="150" width="400" height="90" fill="#A6BE84"/>
            <path d="M0 150 L400 150 L400 168 L0 176 Z" fill="#97B074"/>
            <g stroke="#6E1423" stroke-width="2" fill="none"><path d="M86 150 L86 120"/><path d="M86 120 C86 112 74 110 64 109"/><path d="M86 120 C86 112 98 110 110 109"/></g>
            <path d="M56 109 Q86 95 116 109" fill="#7E9A5E"/><path d="M56 109 Q86 95 116 109" fill="none" stroke="#6E1423" stroke-width="1.6"/>
            <g stroke="#9A6B3B" stroke-width="5" stroke-linecap="round"><line x1="150" y1="196" x2="150" y2="160"/><line x1="210" y1="196" x2="210" y2="158"/><line x1="270" y1="196" x2="270" y2="160"/><line x1="330" y1="196" x2="330" y2="162"/></g>
            <g stroke="#B07F4A" stroke-width="3"><line x1="150" y1="168" x2="330" y2="170"/><line x1="150" y1="184" x2="330" y2="186"/></g>
            <rect x="232" y="120" width="56" height="34" rx="3" fill="#6E1423"/>
            <text x="260" y="142" font-family="Space Mono, monospace" font-size="13" fill="#E5C77A" text-anchor="middle">PLOT</text>
            <rect x="258" y="154" width="4" height="42" fill="#6E1423"/>
            <path d="M150 240 L186 196 L214 196 L260 240 Z" fill="#C9B79A"/>
          </svg>
        </div>
        <div class="body"><h3>50×100 ft plot</h3><p class="loc">📍 Ruiru, Kiambu</p><div class="price">KES 3,200,000<small>Title-ready · electricity</small></div></div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="block about" id="about">
  <div class="wrap">
    <div class="about-grid">
      <div class="portrait">
        <svg class="avatar" viewBox="0 0 400 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Portrait of Hilda Kathoni">
  <defs>
    <radialGradient id="hk-bg" cx="50%" cy="28%" r="90%">
      <stop offset="0%" stop-color="#8C2030"/>
      <stop offset="60%" stop-color="#5A0E18"/>
      <stop offset="100%" stop-color="#38090F"/>
    </radialGradient>
    <radialGradient id="hk-halo" cx="50%" cy="26%" r="40%">
      <stop offset="0%" stop-color="#E5C77A" stop-opacity="0.30"/>
      <stop offset="100%" stop-color="#E5C77A" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="hk-skin" x1="22%" y1="6%" x2="84%" y2="98%">
      <stop offset="0%" stop-color="#A86E40"/>
      <stop offset="55%" stop-color="#8C5630"/>
      <stop offset="100%" stop-color="#6E4020"/>
    </linearGradient>
    <radialGradient id="hk-skinWarm" cx="42%" cy="40%" r="60%">
      <stop offset="0%" stop-color="#B97C49" stop-opacity="0.55"/>
      <stop offset="100%" stop-color="#B97C49" stop-opacity="0"/>
    </radialGradient>
    <radialGradient id="hk-eyeWhite" cx="50%" cy="45%" r="70%">
      <stop offset="0%" stop-color="#F4ECDC"/>
      <stop offset="100%" stop-color="#D7C7AE"/>
    </radialGradient>
    <radialGradient id="hk-iris" cx="50%" cy="42%" r="60%">
      <stop offset="0%" stop-color="#8A5A33"/>
      <stop offset="55%" stop-color="#502F18"/>
      <stop offset="100%" stop-color="#23120A"/>
    </radialGradient>
    <linearGradient id="hk-lipU" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#8E4133"/>
      <stop offset="100%" stop-color="#7A3329"/>
    </linearGradient>
    <linearGradient id="hk-lipL" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#B25E4B"/>
      <stop offset="100%" stop-color="#8F4233"/>
    </linearGradient>
    <linearGradient id="hk-teeth" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#F6F1E6"/>
      <stop offset="100%" stop-color="#E2D8C4"/>
    </linearGradient>
    <linearGradient id="hk-braid" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#160C07"/>
      <stop offset="40%" stop-color="#33201A"/>
      <stop offset="65%" stop-color="#23140E"/>
      <stop offset="100%" stop-color="#110803"/>
    </linearGradient>
    <linearGradient id="hk-hairTop" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#2C1C14"/>
      <stop offset="100%" stop-color="#150B07"/>
    </linearGradient>
    <radialGradient id="hk-bead" cx="38%" cy="32%" r="70%">
      <stop offset="0%" stop-color="#F4Dd9c"/>
      <stop offset="100%" stop-color="#B98A2E"/>
    </radialGradient>
    <linearGradient id="hk-blazer" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#CFA059"/>
      <stop offset="100%" stop-color="#9C7129"/>
    </linearGradient>
    <linearGradient id="hk-blouse" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#F6EFDF"/>
      <stop offset="100%" stop-color="#D9CCB2"/>
    </linearGradient>

    <filter id="hk-soft" x="-40%" y="-40%" width="180%" height="180%"><feGaussianBlur stdDeviation="5"/></filter>
    <filter id="hk-soft2" x="-60%" y="-60%" width="220%" height="220%"><feGaussianBlur stdDeviation="10"/></filter>
    <filter id="hk-fine"><feGaussianBlur stdDeviation="1.4"/></filter>
    <filter id="hk-braidShadow" x="-40%" y="-40%" width="180%" height="180%">
      <feDropShadow dx="2" dy="5" stdDeviation="5" flood-color="#0c0603" flood-opacity="0.45"/>
    </filter>

    <path id="hk-facePath" d="M200 122 C164 122 138 144 132 184 C129 206 132 230 140 254 C149 282 170 302 200 306 C230 302 251 282 260 254 C268 230 271 206 268 184 C262 144 236 122 200 122 Z"/>
    <clipPath id="hk-faceClip"><use href="#hk-facePath"/></clipPath>

    <!-- one braid, built around local origin -->
    <g id="hk-braidUnit">
      <rect x="-13" y="-8" width="26" height="200" rx="13" fill="url(#hk-braid)"/>
      <g fill="none" stroke="#0e0603" stroke-width="3.4" opacity="0.6" stroke-linecap="round">
        <path d="M-12 10 Q0 19 12 10"/><path d="M-12 34 Q0 43 12 34"/><path d="M-12 58 Q0 67 12 58"/>
        <path d="M-12 82 Q0 91 12 82"/><path d="M-12 106 Q0 115 12 106"/><path d="M-12 130 Q0 139 12 130"/>
        <path d="M-12 154 Q0 163 12 154"/><path d="M-12 178 Q0 186 12 178"/>
      </g>
      <g fill="none" stroke="#5b3b22" stroke-width="3" opacity="0.55" stroke-linecap="round">
        <path d="M-9 2 L8 16"/><path d="M9 26 L-8 40"/><path d="M-9 50 L8 64"/><path d="M9 74 L-8 88"/>
        <path d="M-9 98 L8 112"/><path d="M9 122 L-8 136"/><path d="M-9 146 L8 160"/><path d="M9 170 L-8 184"/>
      </g>
      <path d="M0 -6 L0 190" stroke="#7a5230" stroke-width="1.6" opacity="0.4"/>
      <circle cx="0" cy="194" r="5" fill="url(#hk-bead)"/>
    </g>
  </defs>

  <!-- background -->
  <rect width="400" height="500" fill="url(#hk-bg)"/>
  <ellipse cx="200" cy="160" rx="150" ry="150" fill="url(#hk-halo)"/>
  <rect width="400" height="500" fill="#000" opacity="0" />
  <radialGradient id="hk-vig" cx="50%" cy="46%" r="62%">
    <stop offset="70%" stop-color="#000" stop-opacity="0"/>
    <stop offset="100%" stop-color="#000" stop-opacity="0.34"/>
  </radialGradient>

  <!-- back hair volume -->
  <path d="M112 250 C100 146 150 86 200 86 C250 86 300 146 288 250 C294 308 290 336 282 356 L118 356 C110 336 106 308 112 250 Z" fill="url(#hk-hairTop)"/>
  <path d="M118 250 C108 158 150 96 200 96 C236 96 270 128 280 188" fill="none" stroke="#3a261b" stroke-width="6" opacity="0.5" filter="url(#hk-soft)"/>

  <!-- neck -->
  <path d="M174 282 L174 334 C174 356 226 356 226 334 L226 282 Z" fill="url(#hk-skin)"/>
  <!-- neck shadow under chin -->
  <path d="M176 286 C190 312 210 312 224 286 L224 312 C210 326 190 326 176 312 Z" fill="#3f2210" opacity="0.5" filter="url(#hk-soft)"/>

  <!-- blazer -->
  <path d="M30 500 C36 414 94 356 150 344 C170 340 174 338 174 332 L226 332 C226 338 230 340 250 344 C306 356 364 414 370 500 Z" fill="url(#hk-blazer)"/>
  <!-- blazer folds -->
  <path d="M150 360 C140 410 132 460 130 500" stroke="#7d5a1f" stroke-width="10" opacity="0.4" filter="url(#hk-soft)" fill="none"/>
  <path d="M250 360 C260 410 268 460 270 500" stroke="#7d5a1f" stroke-width="10" opacity="0.4" filter="url(#hk-soft)" fill="none"/>
  <path d="M174 332 C150 348 138 372 134 400" stroke="#e9c884" stroke-width="4" opacity="0.5" filter="url(#hk-fine)" fill="none"/>
  <!-- blouse V -->
  <path d="M174 332 L200 398 L226 332 C226 342 232 345 246 350 L200 440 L154 350 C168 345 174 342 174 332 Z" fill="url(#hk-blouse)"/>
  <path d="M200 398 L182 352 C176 344 174 338 174 332 Z" fill="#c4b491" opacity="0.5"/>
  <!-- lapels -->
  <path d="M174 332 L200 396 L152 366 C144 358 148 346 174 332 Z" fill="#b07e2c"/>
  <path d="M226 332 L200 396 L248 366 C256 358 252 346 226 332 Z" fill="#a9772a"/>
  <!-- necklace -->
  <path d="M180 350 Q200 378 220 350" fill="none" stroke="#e9c884" stroke-width="3"/>
  <path d="M180 350 Q200 378 220 350" fill="none" stroke="#fff4d0" stroke-width="1" opacity="0.7"/>
  <circle cx="200" cy="378" r="5" fill="url(#hk-bead)"/>

  <!-- ears -->
  <ellipse cx="128" cy="214" rx="11" ry="17" fill="url(#hk-skin)"/>
  <ellipse cx="272" cy="214" rx="11" ry="17" fill="url(#hk-skin)"/>
  <path d="M126 208 q6 6 0 14" fill="none" stroke="#5a3318" stroke-width="2.5" opacity="0.5"/>
  <path d="M274 208 q-6 6 0 14" fill="none" stroke="#5a3318" stroke-width="2.5" opacity="0.5"/>

  <!-- FACE base -->
  <use href="#hk-facePath" fill="url(#hk-skin)"/>

  <!-- face shading clipped -->
  <g clip-path="url(#hk-faceClip)">
    <use href="#hk-facePath" fill="url(#hk-skinWarm)"/>
    <!-- ambient right-side shadow (light from upper-left) -->
    <path d="M210 120 C260 130 280 180 274 230 C268 280 246 300 214 308 L290 320 L300 110 Z" fill="#4a2810" opacity="0.22" filter="url(#hk-soft2)"/>
    <!-- forehead highlight -->
    <ellipse cx="184" cy="160" rx="46" ry="30" fill="#C68A52" opacity="0.40" filter="url(#hk-soft)"/>
    <!-- cheek highlights -->
    <ellipse cx="160" cy="224" rx="24" ry="20" fill="#C2854E" opacity="0.42" filter="url(#hk-soft)"/>
    <ellipse cx="242" cy="226" rx="22" ry="18" fill="#B97C49" opacity="0.26" filter="url(#hk-soft)"/>
    <!-- nose bridge + tip highlight -->
    <path d="M196 176 C196 200 196 220 198 232 C200 238 208 238 208 232" fill="none" stroke="#C99056" stroke-width="9" opacity="0.45" filter="url(#hk-soft)" stroke-linecap="round"/>
    <ellipse cx="200" cy="236" rx="9" ry="7" fill="#CC9358" opacity="0.4" filter="url(#hk-fine)"/>
    <!-- chin highlight -->
    <ellipse cx="200" cy="290" rx="16" ry="11" fill="#BF8147" opacity="0.3" filter="url(#hk-soft)"/>
    <!-- contour shadows -->
    <path d="M150 246 C158 264 176 276 196 280" fill="none" stroke="#4f2c14" stroke-width="12" opacity="0.28" filter="url(#hk-soft2)" stroke-linecap="round"/>
    <path d="M250 246 C242 264 224 276 204 280" fill="none" stroke="#4f2c14" stroke-width="12" opacity="0.22" filter="url(#hk-soft2)" stroke-linecap="round"/>
    <!-- temples -->
    <ellipse cx="138" cy="176" rx="14" ry="30" fill="#4a2810" opacity="0.3" filter="url(#hk-soft2)"/>
    <ellipse cx="262" cy="176" rx="14" ry="30" fill="#4a2810" opacity="0.34" filter="url(#hk-soft2)"/>
    <!-- nose side shadows -->
    <path d="M192 186 C188 206 188 224 192 234" fill="none" stroke="#5a3318" stroke-width="6" opacity="0.30" filter="url(#hk-soft)"/>
    <path d="M208 186 C212 206 212 224 208 234" fill="none" stroke="#5a3318" stroke-width="6" opacity="0.38" filter="url(#hk-soft)"/>
    <!-- nostrils -->
    <ellipse cx="191" cy="238" rx="4.5" ry="3" fill="#3a200e" opacity="0.55" filter="url(#hk-fine)"/>
    <ellipse cx="209" cy="238" rx="4.5" ry="3" fill="#3a200e" opacity="0.55" filter="url(#hk-fine)"/>
    <path d="M186 236 Q183 244 190 246" fill="none" stroke="#5a3318" stroke-width="3" opacity="0.4" filter="url(#hk-fine)"/>
    <path d="M214 236 Q217 244 210 246" fill="none" stroke="#5a3318" stroke-width="3" opacity="0.45" filter="url(#hk-fine)"/>
    <!-- under-nose + philtrum shadow -->
    <ellipse cx="200" cy="248" rx="12" ry="4" fill="#5a3318" opacity="0.22" filter="url(#hk-soft)"/>
    <!-- eye socket soft shadow -->
    <ellipse cx="170" cy="198" rx="22" ry="12" fill="#4a2810" opacity="0.13" filter="url(#hk-soft2)"/>
    <ellipse cx="230" cy="198" rx="22" ry="12" fill="#4a2810" opacity="0.16" filter="url(#hk-soft2)"/>
    <!-- cheek blush -->
    <ellipse cx="158" cy="240" rx="16" ry="10" fill="#A8514A" opacity="0.16" filter="url(#hk-soft)"/>
    <ellipse cx="244" cy="242" rx="15" ry="9" fill="#A8514A" opacity="0.14" filter="url(#hk-soft)"/>
    <!-- under lower lip shadow -->
    <ellipse cx="200" cy="280" rx="18" ry="7" fill="#4f2c14" opacity="0.3" filter="url(#hk-soft)"/>
  </g>

  <!-- hairline cast shadow on forehead -->
  <path d="M132 168 C150 150 250 150 268 168" fill="none" stroke="#2a160c" stroke-width="14" opacity="0.3" filter="url(#hk-soft2)"/>

  <!-- EYEBROWS -->
  <g>
    <path d="M150 177 Q168 168 190 174 Q188 178 183 177 Q168 173 155 180 Q151 180 150 177 Z" fill="#33241a"/>
    <path d="M250 177 Q232 168 210 174 Q212 178 217 177 Q232 173 245 180 Q249 180 250 177 Z" fill="#2e2016"/>
    <g stroke="#3c2418" stroke-width="1.4" opacity="0.7" stroke-linecap="round">
      <path d="M152 178 l8 -4"/><path d="M162 175 l9 -3"/><path d="M174 174 l9 -1"/>
      <path d="M248 178 l-8 -4"/><path d="M238 175 l-9 -3"/><path d="M226 174 l-9 -1"/>
    </g>
  </g>

  <!-- LEFT EYE -->
  <g>
    <clipPath id="hk-eyeL"><path d="M150 200 Q170 186 192 196 Q172 210 150 200 Z"/></clipPath>
    <path d="M150 200 Q170 186 192 196 Q172 210 150 200 Z" fill="url(#hk-eyeWhite)"/>
    <g clip-path="url(#hk-eyeL)">
      <circle cx="171" cy="198" r="10" fill="url(#hk-iris)"/>
      <circle cx="171" cy="198" r="4.4" fill="#140a06"/>
      <circle cx="167.5" cy="194" r="2.4" fill="#fff" opacity="0.9"/>
      <circle cx="174" cy="201" r="1.2" fill="#fff" opacity="0.6"/>
      <path d="M150 191 Q170 184 192 191 L192 186 L150 188 Z" fill="#7a5535" opacity="0.5"/>
    </g>
    <path d="M149 199 Q170 185 193 195" fill="none" stroke="#1a0f0a" stroke-width="3.2" stroke-linecap="round"/>
    <path d="M151 202 Q170 210 190 203" fill="none" stroke="#3a2412" stroke-width="1.6" opacity="0.6" stroke-linecap="round"/>
    <g stroke="#160c07" stroke-width="1.6" stroke-linecap="round">
      <path d="M189 194 l5 -3"/><path d="M184 191 l4 -4"/><path d="M178 189 l2 -4"/>
    </g>
    <path d="M150 188 Q170 180 192 187" fill="none" stroke="#5a3318" stroke-width="1.6" opacity="0.4"/>
  </g>

  <!-- RIGHT EYE -->
  <g>
    <clipPath id="hk-eyeR"><path d="M250 200 Q230 186 208 196 Q228 210 250 200 Z"/></clipPath>
    <path d="M250 200 Q230 186 208 196 Q228 210 250 200 Z" fill="url(#hk-eyeWhite)"/>
    <g clip-path="url(#hk-eyeR)">
      <circle cx="229" cy="198" r="10" fill="url(#hk-iris)"/>
      <circle cx="229" cy="198" r="4.4" fill="#140a06"/>
      <circle cx="225.5" cy="194" r="2.4" fill="#fff" opacity="0.9"/>
      <circle cx="232" cy="201" r="1.2" fill="#fff" opacity="0.6"/>
      <path d="M250 191 Q230 184 208 191 L208 186 L250 188 Z" fill="#7a5535" opacity="0.5"/>
    </g>
    <path d="M251 199 Q230 185 207 195" fill="none" stroke="#1a0f0a" stroke-width="3.2" stroke-linecap="round"/>
    <path d="M249 202 Q230 210 210 203" fill="none" stroke="#3a2412" stroke-width="1.6" opacity="0.6" stroke-linecap="round"/>
    <g stroke="#160c07" stroke-width="1.6" stroke-linecap="round">
      <path d="M211 194 l-5 -3"/><path d="M216 191 l-4 -4"/><path d="M222 189 l-2 -4"/>
    </g>
    <path d="M250 188 Q230 180 208 187" fill="none" stroke="#5a3318" stroke-width="1.6" opacity="0.4"/>
  </g>

  <!-- LIPS / SMILE -->
  <g>
    <!-- mouth interior -->
    <path d="M173 256 Q200 264 227 256 Q221 281 200 284 Q179 281 173 256 Z" fill="#5e2620"/>
    <!-- teeth -->
    <clipPath id="hk-mouthClip"><path d="M173 256 Q200 264 227 256 Q221 281 200 284 Q179 281 173 256 Z"/></clipPath>
    <g clip-path="url(#hk-mouthClip)">
      <path d="M172 256 Q200 263 228 256 L228 271 Q200 276 172 271 Z" fill="url(#hk-teeth)"/>
      <g stroke="#cfc3aa" stroke-width="1" opacity="0.6"><path d="M188 257 V272"/><path d="M200 258 V274"/><path d="M212 257 V272"/></g>
      <path d="M172 256 Q200 264 228 256 L228 261 Q200 266 172 261 Z" fill="#3a1c18" opacity="0.45" filter="url(#hk-fine)"/>
    </g>
    <!-- upper lip -->
    <path d="M169 254 Q184 247 196 250 Q200 247 204 250 Q216 247 231 254 Q224 260 217 258 Q200 252 183 258 Q176 260 169 254 Z" fill="url(#hk-lipU)"/>
    <!-- lower lip -->
    <path d="M177 270 Q200 290 223 270 Q214 282 200 283 Q186 282 177 270 Z" fill="url(#hk-lipL)"/>
    <ellipse cx="200" cy="276" rx="13" ry="4" fill="#e08d72" opacity="0.4" filter="url(#hk-fine)"/>
    <!-- corner shadows -->
    <ellipse cx="173" cy="257" rx="4" ry="3" fill="#3a1c18" opacity="0.6" filter="url(#hk-fine)"/>
    <ellipse cx="227" cy="257" rx="4" ry="3" fill="#3a1c18" opacity="0.6" filter="url(#hk-fine)"/>
    <!-- philtrum highlight -->
    <path d="M196 248 L200 252 L204 248" fill="none" stroke="#C99056" stroke-width="2.5" opacity="0.4" filter="url(#hk-fine)"/>
  </g>

  <!-- FRONT HAIRLINE -->
  <path d="M124 208 C120 154 150 116 200 116 C250 116 280 154 276 208 C272 178 250 148 200 148 C150 148 128 178 124 208 Z" fill="url(#hk-hairTop)"/>
  <!-- center part -->
  <path d="M200 118 L200 150" stroke="#0e0603" stroke-width="2.4"/>
  <!-- cornrows with highlights -->
  <g fill="none" stroke-linecap="round">
    <g stroke="#0e0603" stroke-width="4" opacity="0.9">
      <path d="M196 148 Q174 116 166 92"/><path d="M186 150 Q154 122 148 100"/><path d="M176 154 Q140 134 132 114"/>
      <path d="M204 148 Q226 116 234 92"/><path d="M214 150 Q246 122 252 100"/><path d="M224 154 Q260 134 268 114"/>
      <path d="M200 146 L200 96"/>
    </g>
    <g stroke="#4a3122" stroke-width="1.4" opacity="0.8">
      <path d="M196 148 Q174 116 166 92"/><path d="M186 150 Q154 122 148 100"/><path d="M176 154 Q140 134 132 114"/>
      <path d="M204 148 Q226 116 234 92"/><path d="M214 150 Q246 122 252 100"/><path d="M224 154 Q260 134 268 114"/>
      <path d="M200 146 L200 96"/>
    </g>
  </g>
  <!-- flyaways -->
  <g stroke="#2c1c14" stroke-width="1" fill="none" opacity="0.6" stroke-linecap="round">
    <path d="M132 150 q-6 -6 -4 -14"/><path d="M268 150 q6 -6 4 -14"/><path d="M150 134 q-4 -8 0 -14"/>
  </g>

  <!-- HANGING BRAIDS with cast shadow -->
  <g filter="url(#hk-braidShadow)">
    <use href="#hk-braidUnit" transform="translate(118,150) rotate(-5)"/>
    <use href="#hk-braidUnit" transform="translate(150,152) rotate(-1.5)"/>
    <use href="#hk-braidUnit" transform="translate(282,150) rotate(5)"/>
    <use href="#hk-braidUnit" transform="translate(250,152) rotate(1.5)"/>
  </g>

  <!-- rim light on hair (upper-left) -->
  <path d="M120 230 C108 150 152 92 200 92" fill="none" stroke="#7a5a32" stroke-width="3" opacity="0.55" filter="url(#hk-fine)"/>

  <!-- vignette -->
  <rect width="400" height="500" fill="url(#hk-vig)"/>
</svg>
        <div class="pin">📍 Nairobi, Kenya</div>
      </div>
      <div>
        <span class="eyebrow">About</span>
        <h2 style="margin-top:18px;">Five years turning property questions into front-door keys.</h2>
        <p class="quote">"Buying property — especially from abroad — should feel safe, clear and human. That's the whole reason I do this."</p>
        <p class="body">I'm Hilda Kathoni, a Nairobi-based real estate consultant. For five years I've guided buyers through apartments, bungalows and land — pairing local knowledge with the kind of honest, patient communication that distance demands. Most of my clients never set foot in a property until the day they own it, and they trust me to be their eyes on the ground.</p>
        <div class="creds">
          <div><b>5+ yrs</b><span>Nairobi property experience</span></div>
          <div><b>Local + remote</b><span>buying handled end to end</span></div>
          <div><b>EB &amp; KCB</b><span>lender introductions</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="block contact" id="contact">
  <div class="wrap">
    <div class="contact-grid">
      <div>
        <span class="eyebrow">Get in touch</span>
        <h2 style="margin-top:18px;">Let's find your place in Nairobi.</h2>
        <p class="sub">Tell me a little about what you're looking for and I'll come back to you within one business day — wherever you are in the world.</p>
        <div class="channels">
          <div class="channel"><div class="ci"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.13 1 .37 1.94.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.87.33 1.81.57 2.81.7A2 2 0 0122 16.92z"/></svg></div><div><b>+254 7XX XXX XXX</b><span>Call or WhatsApp</span></div></div>
          <div class="channel"><div class="ci"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M22 6l-10 7L2 6"/></svg></div><div><b>hello@hildakathoni.co.ke</b><span>Email me anytime</span></div></div>
          <div class="channel"><div class="ci"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg></div><div><b>Westlands, Nairobi</b><span>By appointment</span></div></div>
        </div>
      </div>
      <div class="form">
        <div class="group"><label for="fname">Full name</label><input type="text" id="fname" placeholder="Your name" /></div>
        <div class="row">
          <div class="group"><label for="femail">Email</label><input type="email" id="femail" placeholder="you@email.com" /></div>
          <div class="group"><label for="floc">Where are you based?</label><input type="text" id="floc" placeholder="e.g. London, Nairobi" /></div>
        </div>
        <div class="row">
          <div class="group"><label for="ftype">I'm looking for</label>
            <select id="ftype"><option>An apartment</option><option>A bungalow / home</option><option>Land to buy</option><option>Rental / Airbnb management</option><option>Financing advice</option><option>Not sure yet</option></select>
          </div>
          <div class="group"><label for="fbudget">Budget (KES)</label>
            <select id="fbudget"><option>Under 5M</option><option>5M – 10M</option><option>10M – 15M</option><option>15M+</option></select>
          </div>
        </div>
        <div class="group"><label for="fmsg">Anything else?</label><textarea id="fmsg" placeholder="Tell me about your ideal home or plot…"></textarea></div>
        <button class="btn btn-primary" id="sendBtn">Send enquiry →</button>
        <div class="form-success" id="formSuccess"></div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer class="foot">
  <div class="wrap">
    <div class="foot-top">
      <div>
        <a href="#top" class="brand" style="margin-bottom:14px;display:inline-flex;"><div class="mark">HK</div><div><b>Hilda Kathoni</b><span>Nairobi Real Estate</span></div></a>
        <p style="max-width:30ch;font-size:14px;">Helping local, diaspora and foreign buyers own property in Nairobi — honestly, and end to end.</p>
      </div>
      <div class="foot-links">
        <div class="foot-col"><h5>Explore</h5><a href="#audiences">Who I serve</a><a href="#services">Services</a><a href="#management">Management</a><a href="#financing">Financing</a><a href="#listings">Listings</a></div>
        <div class="foot-col"><h5>Services</h5><a href="#services">Apartments</a><a href="#services">Bungalows</a><a href="#services">Land procurement</a><a href="#management">Rental &amp; Airbnb management</a></div>
        <div class="foot-col"><h5>Contact</h5><a href="#contact">+254 7XX XXX XXX</a><a href="#contact">hello@hildakathoni.co.ke</a><a href="#contact">Westlands, Nairobi</a></div>
      </div>
    </div>
    <div class="foot-bottom"><span>© 2026 Hilda Kathoni Real Estate. All rights reserved.</span><span>Lender introductions to Equity Bank &amp; KCB · figures are indicative only.</span></div>
  </div>
</footer>

<script>
  var navToggle=document.getElementById('navToggle'),navLinks=document.getElementById('navLinks');
  navToggle.addEventListener('click',function(){navLinks.classList.toggle('open');});
  navLinks.querySelectorAll('a').forEach(function(a){a.addEventListener('click',function(){navLinks.classList.remove('open');});});

  var priceEl=document.getElementById('price'),rateEl=document.getElementById('rate'),priceVal=document.getElementById('priceVal'),rateVal=document.getElementById('rateVal'),outDeposit=document.getElementById('outDeposit'),outLoan=document.getElementById('outLoan'),outMonthly=document.getElementById('outMonthly'),capFlag=document.getElementById('capFlag'),termToggle=document.getElementById('termToggle'),LOAN_CAP=10000000,term=20;
  function fmt(n){return 'KES '+Math.round(n).toLocaleString('en-KE');}
  function calc(){
    var price=+priceEl.value,annual=+rateEl.value;
    priceVal.textContent=fmt(price);rateVal.textContent=annual.toFixed(1)+'%';
    var deposit=price*0.20,loan=price-deposit,capped=false;
    if(loan>LOAN_CAP){loan=LOAN_CAP;capped=true;}
    var r=(annual/100)/12,n=term*12,monthly=r===0?loan/n:loan*(r*Math.pow(1+r,n))/(Math.pow(1+r,n)-1);
    outDeposit.textContent=fmt(deposit);outLoan.textContent=fmt(loan);outMonthly.textContent=fmt(monthly)+' /mo';
    capFlag.textContent=capped?'At this price the 80% loan exceeds the KES 10M affordable-housing cap, so the loan is held at KES 10M and the deposit shown covers the rest.':'Based on a 20% deposit over '+term+' years at '+annual.toFixed(1)+'% — an indicative estimate, not a loan offer.';
  }
  priceEl.addEventListener('input',calc);rateEl.addEventListener('input',calc);
  termToggle.querySelectorAll('button').forEach(function(b){b.addEventListener('click',function(){termToggle.querySelectorAll('button').forEach(function(x){x.classList.remove('active');});b.classList.add('active');term=+b.getAttribute('data-term');calc();});});
  calc();

  document.getElementById('sendBtn').addEventListener('click',function(){
    var name=document.getElementById('fname').value.trim(),email=document.getElementById('femail').value.trim(),s=document.getElementById('formSuccess');
    if(!name||!email){s.style.display='block';s.textContent='Please add your name and email so Hilda can reply to you.';return;}
    s.style.display='block';s.textContent='Thanks '+name+' — your enquiry is ready. Hilda will reply within one business day. (Demo form: connect this to your email or WhatsApp to receive messages.)';
  });
</script>
</body>
</html>
