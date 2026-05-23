# frozen-food-for-baby
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FrostyBites — Makanan Beku untuk Bayi</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;600;700;800&family=Nunito:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --mint: #d6f5ec;
    --mint-mid: #5dcaa5;
    --mint-dark: #0f6e56;
    --peach: #faece7;
    --peach-mid: #f0997b;
    --peach-dark: #993c1d;
    --lavender: #eeedfe;
    --lav-mid: #7f77dd;
    --lav-dark: #3c3489;
    --yellow: #faeeda;
    --yellow-mid: #ef9f27;
    --yellow-dark: #854f0b;
    --bg: #fffbf6;
    --text: #2c2c2a;
    --text-muted: #5f5e5a;
    --white: #ffffff;
    --radius: 20px;
    --radius-lg: 32px;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: sticky; top: 0; z-index: 100;
    background: rgba(255,251,246,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1.5px solid #f0e8dc;
    padding: 0 5%;
    display: flex; align-items: center; justify-content: space-between;
    height: 68px;
  }

  .nav-logo {
    font-family: 'Baloo 2', cursive;
    font-size: 1.6rem; font-weight: 800;
    color: var(--mint-dark);
    text-decoration: none;
    display: flex; align-items: center; gap: 8px;
  }

  .nav-logo span { color: var(--peach-mid); }

  .nav-links {
    display: flex; align-items: center; gap: 2rem;
    list-style: none;
  }

  .nav-links a {
    font-weight: 600; font-size: 0.95rem;
    color: var(--text-muted);
    text-decoration: none;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--mint-dark); }

  .btn {
    display: inline-flex; align-items: center; gap: 6px;
    font-family: 'Nunito', sans-serif; font-weight: 700;
    border: none; cursor: pointer; text-decoration: none;
    transition: transform 0.18s, box-shadow 0.18s;
  }

  .btn:hover { transform: translateY(-2px); }
  .btn:active { transform: translateY(0); }

  .btn-primary {
    background: var(--mint-dark);
    color: #fff;
    padding: 12px 28px; border-radius: 50px;
    font-size: 1rem;
    box-shadow: 0 4px 18px rgba(15,110,86,0.25);
  }

  .btn-primary:hover { box-shadow: 0 8px 28px rgba(15,110,86,0.35); }

  .btn-outline {
    background: transparent;
    border: 2px solid var(--mint-dark);
    color: var(--mint-dark);
    padding: 10px 24px; border-radius: 50px;
    font-size: 0.95rem;
  }

  /* HERO */
  .hero {
    min-height: calc(100vh - 68px);
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    padding: 5% 5% 5% 7%;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(ellipse 70% 60% at 75% 50%, #d6f5ec 0%, transparent 70%),
                radial-gradient(ellipse 40% 40% at 15% 80%, #faece7 0%, transparent 65%);
    pointer-events: none;
  }

  .hero-text { position: relative; z-index: 1; }

  .hero-badge {
    display: inline-flex; align-items: center; gap: 6px;
    background: var(--mint);
    color: var(--mint-dark);
    font-weight: 700; font-size: 0.82rem;
    padding: 6px 16px; border-radius: 50px;
    margin-bottom: 1.5rem;
    text-transform: uppercase; letter-spacing: 0.06em;
  }

  .hero-badge::before { content: '❄️'; font-size: 1rem; }

  .hero h1 {
    font-family: 'Baloo 2', cursive;
    font-size: clamp(2.4rem, 5vw, 3.8rem);
    font-weight: 800;
    line-height: 1.12;
    color: var(--text);
    margin-bottom: 1.25rem;
  }

  .hero h1 em { font-style: normal; color: var(--mint-dark); }

  .hero p {
    font-size: 1.1rem;
    color: var(--text-muted);
    line-height: 1.75;
    max-width: 460px;
    margin-bottom: 2rem;
  }

  .hero-cta { display: flex; align-items: center; gap: 1rem; flex-wrap: wrap; }

  .hero-trust {
    margin-top: 2.5rem;
    display: flex; align-items: center; gap: 1.5rem; flex-wrap: wrap;
  }

  .trust-item {
    display: flex; align-items: center; gap: 6px;
    font-size: 0.85rem; font-weight: 600;
    color: var(--text-muted);
  }

  .trust-icon {
    width: 28px; height: 28px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.9rem;
  }

  .trust-icon.green { background: var(--mint); }
  .trust-icon.peach { background: var(--peach); }
  .trust-icon.lav { background: var(--lavender); }

  .hero-visual {
    position: relative;
    display: flex; align-items: center; justify-content: center;
    z-index: 1;
  }

  .hero-blob {
    width: 440px; height: 440px;
    background: var(--mint);
    border-radius: 60% 40% 70% 30% / 50% 60% 40% 50%;
    display: flex; align-items: center; justify-content: center;
    position: relative;
    animation: blobMorph 8s ease-in-out infinite;
  }

  @keyframes blobMorph {
    0%, 100% { border-radius: 60% 40% 70% 30% / 50% 60% 40% 50%; }
    33% { border-radius: 40% 60% 30% 70% / 60% 40% 60% 40%; }
    66% { border-radius: 70% 30% 50% 50% / 30% 70% 50% 50%; }
  }

  .hero-emoji-main {
    font-size: 8rem;
    filter: drop-shadow(0 8px 24px rgba(0,0,0,0.1));
    animation: float 3.5s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-14px); }
  }

  .floating-badge {
    position: absolute;
    background: var(--white);
    border-radius: 16px;
    padding: 10px 16px;
    font-weight: 700; font-size: 0.85rem;
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
    display: flex; align-items: center; gap: 8px;
    animation: floatBadge 4s ease-in-out infinite;
  }

  @keyframes floatBadge {
    0%, 100% { transform: translateY(0) rotate(-2deg); }
    50% { transform: translateY(-8px) rotate(1deg); }
  }

  .floating-badge.top-right { top: 20px; right: -10px; animation-delay: 0.5s; }
  .floating-badge.bottom-left { bottom: 40px; left: -20px; animation-delay: 1.2s; }
  .floating-badge.mid-left { top: 50%; left: -40px; transform: translateY(-50%); animation-delay: 0.8s; }

  .badge-dot { width: 8px; height: 8px; border-radius: 50%; }
  .dot-green { background: var(--mint-mid); }
  .dot-peach { background: var(--peach-mid); }
  .dot-lav { background: var(--lav-mid); }

  /* SECTION SHARED */
  section { padding: 90px 7%; }

  .section-label {
    font-size: 0.82rem; font-weight: 700;
    text-transform: uppercase; letter-spacing: 0.1em;
    color: var(--mint-mid);
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Baloo 2', cursive;
    font-size: clamp(1.8rem, 3.5vw, 2.8rem);
    font-weight: 800;
    line-height: 1.2;
    margin-bottom: 1rem;
  }

  .section-sub {
    font-size: 1.05rem;
    color: var(--text-muted);
    line-height: 1.75;
    max-width: 540px;
  }

  /* KEUNGGULAN */
  .why { background: var(--white); }
  .why-header { text-align: center; margin-bottom: 4rem; }
  .why-header .section-sub { margin: 0 auto; }

  .why-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem;
  }

  .why-card {
    background: var(--bg);
    border-radius: var(--radius-lg);
    padding: 2rem 1.75rem;
    text-align: center;
    transition: transform 0.25s, box-shadow 0.25s;
    border: 1.5px solid transparent;
  }

  .why-card:hover { transform: translateY(-6px); box-shadow: 0 16px 40px rgba(0,0,0,0.07); }
  .why-card:nth-child(1) { border-color: #b5d4f4; background: #f0f8ff; }
  .why-card:nth-child(2) { border-color: #9fe1cb; background: var(--mint); }
  .why-card:nth-child(3) { border-color: #f5c4b3; background: var(--peach); }
  .why-card:nth-child(4) { border-color: #fac775; background: var(--yellow); }

  .why-icon { font-size: 2.8rem; margin-bottom: 1rem; }

  .why-card h3 {
    font-family: 'Baloo 2', cursive;
    font-size: 1.2rem; font-weight: 700;
    margin-bottom: 0.5rem;
  }

  .why-card p { font-size: 0.92rem; color: var(--text-muted); line-height: 1.65; }

  /* MENU / KATEGORI */
  .menu-tabs {
    display: flex; gap: 12px; flex-wrap: wrap;
    margin-bottom: 3rem;
  }

  .menu-tab {
    font-family: 'Baloo 2', cursive;
    font-size: 1rem; font-weight: 700;
    padding: 10px 26px;
    border-radius: 50px;
    border: 2px solid #e0d8ce;
    background: transparent;
    color: var(--text-muted);
    cursor: pointer;
    transition: all 0.2s;
    display: flex; align-items: center; gap: 8px;
  }

  .menu-tab:hover, .menu-tab.active {
    background: var(--mint-dark);
    border-color: var(--mint-dark);
    color: #fff;
    box-shadow: 0 4px 16px rgba(15,110,86,0.2);
  }

  .menu-section { display: none; }
  .menu-section.active { display: block; }

  .menu-category-title {
    font-family: 'Baloo 2', cursive;
    font-size: 1.5rem; font-weight: 800;
    margin-bottom: 0.4rem;
    color: var(--text);
    display: flex; align-items: center; gap: 10px;
  }

  .menu-category-desc {
    font-size: 0.95rem; color: var(--text-muted);
    margin-bottom: 2rem;
    line-height: 1.6;
  }

  .products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 1.5rem;
    margin-bottom: 3rem;
  }

  .product-card {
    background: var(--white);
    border-radius: var(--radius-lg);
    overflow: hidden;
    border: 1.5px solid #f0e8dc;
    transition: transform 0.25s, box-shadow 0.25s;
    cursor: pointer;
  }

  .product-card:hover { transform: translateY(-6px); box-shadow: 0 20px 50px rgba(0,0,0,0.09); }

  .product-img {
    height: 180px;
    display: flex; align-items: center; justify-content: center;
    font-size: 5rem;
    position: relative;
  }

  .product-tag {
    position: absolute; top: 14px; left: 14px;
    font-size: 0.72rem; font-weight: 700;
    padding: 4px 12px; border-radius: 50px;
    text-transform: uppercase; letter-spacing: 0.05em;
  }

  .tag-baru { background: var(--lav-mid); color: #fff; }
  .tag-favorit { background: var(--peach-mid); color: #fff; }
  .tag-organik { background: var(--mint-mid); color: #fff; }

  .product-body { padding: 1.25rem; }

  .product-age {
    font-size: 0.75rem; font-weight: 700;
    color: var(--mint-dark);
    text-transform: uppercase; letter-spacing: 0.06em;
    margin-bottom: 0.3rem;
  }

  .product-name {
    font-family: 'Baloo 2', cursive;
    font-size: 1.1rem; font-weight: 700;
    margin-bottom: 0.4rem;
  }

  .product-desc {
    font-size: 0.88rem;
    color: var(--text-muted);
    line-height: 1.6;
    margin-bottom: 1rem;
  }

  .product-footer {
    display: flex; align-items: center; justify-content: space-between;
  }

  .product-price {
    font-family: 'Baloo 2', cursive;
    font-size: 1.3rem; font-weight: 800;
    color: var(--mint-dark);
  }

  .add-btn {
    width: 36px; height: 36px; border-radius: 50%;
    background: var(--mint-dark);
    color: #fff; border: none;
    font-size: 1.3rem; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: transform 0.18s, background 0.18s;
  }

  .add-btn:hover { transform: scale(1.12); background: var(--mint-mid); }

  /* CARA ORDER */
  .how { background: var(--mint); }

  .how-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 2rem;
    margin-top: 3.5rem;
  }

  .how-step { text-align: center; padding: 2rem 1.5rem; }

  .step-number {
    width: 52px; height: 52px;
    background: var(--mint-dark); color: #fff;
    border-radius: 50%;
    font-family: 'Baloo 2', cursive;
    font-size: 1.4rem; font-weight: 800;
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 1rem;
  }

  .step-emoji { font-size: 3rem; margin-bottom: 1rem; }

  .how-step h3 {
    font-family: 'Baloo 2', cursive;
    font-size: 1.15rem; font-weight: 700;
    margin-bottom: 0.5rem; color: var(--mint-dark);
  }

  .how-step p { font-size: 0.92rem; color: #085041; line-height: 1.65; }

  /* TESTIMONI */
  .testimonials { background: var(--white); }
  .testi-header { text-align: center; margin-bottom: 3.5rem; }
  .stars { color: var(--yellow-mid); font-size: 1.1rem; margin-bottom: 0.5rem; }

  .testi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }

  .testi-card {
    background: var(--bg);
    border-radius: var(--radius-lg);
    padding: 1.75rem;
    border: 1.5px solid #f0e8dc;
  }

  .testi-card .stars { font-size: 0.95rem; }

  .testi-quote {
    font-size: 1rem; line-height: 1.7;
    color: var(--text); margin-bottom: 1.25rem;
    font-style: italic;
  }

  .testi-author { display: flex; align-items: center; gap: 10px; }

  .testi-avatar {
    width: 40px; height: 40px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem; font-weight: 700;
    font-family: 'Baloo 2', cursive;
  }

  .av-mint { background: var(--mint); color: var(--mint-dark); }
  .av-peach { background: var(--peach); color: var(--peach-dark); }
  .av-lav { background: var(--lavender); color: var(--lav-dark); }

  .testi-name { font-weight: 700; font-size: 0.9rem; }
  .testi-sub { font-size: 0.8rem; color: var(--text-muted); }

  /* CTA */
  .cta-banner {
    background: var(--mint-dark); color: #fff;
    text-align: center; padding: 80px 7%;
    position: relative; overflow: hidden;
  }

  .cta-banner::before {
    content: '❄️ 🍼 ❄️';
    position: absolute; top: 16px; left: 50%;
    transform: translateX(-50%);
    font-size: 1.5rem; opacity: 0.3; letter-spacing: 1rem;
  }

  .cta-banner h2 {
    font-family: 'Baloo 2', cursive;
    font-size: clamp(1.8rem, 4vw, 3rem);
    font-weight: 800; margin-bottom: 1rem;
  }

  .cta-banner p {
    font-size: 1.1rem; opacity: 0.85;
    margin-bottom: 2.5rem; max-width: 480px;
    margin-left: auto; margin-right: auto; line-height: 1.7;
  }

  .btn-white {
    background: #fff; color: var(--mint-dark);
    padding: 14px 36px; border-radius: 50px;
    font-family: 'Nunito', sans-serif;
    font-size: 1.05rem; font-weight: 700;
    box-shadow: 0 4px 20px rgba(0,0,0,0.15);
    text-decoration: none; display: inline-block;
    transition: transform 0.18s, box-shadow 0.18s;
  }

  .btn-white:hover { transform: translateY(-3px); box-shadow: 0 10px 32px rgba(0,0,0,0.2); }

  /* FOOTER */
  footer {
    background: #1a2e27; color: #a8c5be;
    padding: 60px 7% 30px;
  }

  .footer-top {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 3rem; margin-bottom: 3rem;
  }

  .footer-brand .nav-logo { color: #d6f5ec; margin-bottom: 1rem; font-size: 1.4rem; }
  .footer-brand p { font-size: 0.9rem; line-height: 1.7; max-width: 240px; }

  .footer-col h4 {
    font-family: 'Baloo 2', cursive;
    color: #d6f5ec; font-size: 1rem; font-weight: 700;
    margin-bottom: 1rem;
  }

  .footer-col ul { list-style: none; }
  .footer-col li { margin-bottom: 0.5rem; }
  .footer-col a { color: #a8c5be; text-decoration: none; font-size: 0.9rem; transition: color 0.2s; }
  .footer-col a:hover { color: #d6f5ec; }

  .footer-divider { border: none; border-top: 1px solid rgba(255,255,255,0.1); margin-bottom: 1.5rem; }

  .footer-bottom {
    display: flex; align-items: center; justify-content: space-between;
    font-size: 0.82rem; flex-wrap: wrap; gap: 0.5rem;
  }

  /* RESPONSIVE */
  @media (max-width: 860px) {
    .hero { grid-template-columns: 1fr; text-align: center; padding: 10% 6%; }
    .hero p { margin-left: auto; margin-right: auto; }
    .hero-cta, .hero-trust { justify-content: center; }
    .hero-visual { margin-top: 3rem; }
    .hero-blob { width: 300px; height: 300px; }
    .hero-emoji-main { font-size: 5.5rem; }
    .floating-badge.mid-left { display: none; }
    .footer-top { grid-template-columns: 1fr 1fr; }
    nav .btn-outline { display: none; }
    .nav-links { gap: 1.2rem; }
  }

  @media (max-width: 560px) {
    .footer-top { grid-template-columns: 1fr; }
    .nav-links { display: none; }
  }

  .fade-in { opacity: 0; transform: translateY(24px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .fade-in.visible { opacity: 1; transform: none; }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#">🧊 Frosty<span>Bites</span></a>
  <ul class="nav-links">
    <li><a href="#menu">Menu</a></li>
    <li><a href="#cara-pesan">Cara Pesan</a></li>
    <li><a href="#ulasan">Ulasan</a></li>
  </ul>
  <div style="display:flex; gap:12px; align-items:center;">
    <a href="#" class="btn btn-outline">Masuk</a>
    <a href="#menu" class="btn btn-primary">Pesan Sekarang 🛒</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-text">
    <div class="hero-badge">Disetujui Ahli Gizi Anak</div>
    <h1>
      Makanan <em>Beku</em><br>
      Lezat & Bergizi<br>
      untuk Si Kecil 🍼
    </h1>
    <p>
      Nugget, sosis, dan bubur lezat yang dibekukan untuk menjaga nutrisi terbaik. Praktis untuk Mama, enak untuk bayi!
    </p>
    <div class="hero-cta">
      <a href="#menu" class="btn btn-primary">Lihat Menu</a>
      <a href="#cara-pesan" class="btn btn-outline">Cara Pesan</a>
    </div>
    <div class="hero-trust">
      <div class="trust-item">
        <div class="trust-icon green">✅</div>
        Tanpa pengawet
      </div>
      <div class="trust-item">
        <div class="trust-icon peach">🌱</div>
        Bahan organik
      </div>
      <div class="trust-item">
        <div class="trust-icon lav">⭐</div>
        Rating 4.9 / 5
      </div>
    </div>
  </div>

  <div class="hero-visual">
    <div class="hero-blob">
      <div class="hero-emoji-main">🥣</div>
    </div>
    <div class="floating-badge top-right">
      <div class="badge-dot dot-green"></div>
      Gratis ongkir!
    </div>
    <div class="floating-badge mid-left">
      <div class="badge-dot dot-peach"></div>
      30+ menu pilihan
    </div>
    <div class="floating-badge bottom-left">
      <div class="badge-dot dot-lav"></div>
      Usia 6 bl – 2 th
    </div>
  </div>
</section>

<!-- KEUNGGULAN -->
<section class="why fade-in">
  <div class="why-header">
    <div class="section-label">Keunggulan Kami</div>
    <h2 class="section-title">Dibuat dengan cinta, dibekukan dengan teknologi</h2>
    <p class="section-sub">Kami percaya nutrisi terbaik tidak harus rumit. Semua menu dimasak segar lalu dibekukan cepat untuk menjaga vitamin dan mineral.</p>
  </div>
  <div class="why-grid">
    <div class="why-card">
      <div class="why-icon">🥦</div>
      <h3>Bahan Alami 100%</h3>
      <p>Tanpa pewarna, perisa buatan, atau pengawet. Hanya bahan segar pilihan dari petani terpercaya.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">❄️</div>
      <h3>Beku Kilat</h3>
      <p>Dibekukan dalam 2 jam setelah dimasak agar nutrisi, rasa, dan teksturnya tetap terjaga sempurna.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">👩‍⚕️</div>
      <h3>Dirancang Ahli Gizi</h3>
      <p>Setiap resep dibuat bersama ahli gizi anak untuk mendukung tumbuh kembang si kecil.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">♻️</div>
      <h3>Kemasan Ramah Lingkungan</h3>
      <p>Kemasan 100% dapat didaur ulang. Baik untuk si kecil, baik untuk bumi kita.</p>
    </div>
  </div>
</section>

<!-- MENU -->
<section id="menu" style="padding: 90px 7%;">
  <div class="fade-in" style="margin-bottom: 1rem;">
    <div class="section-label">Menu Kami</div>
    <h2 class="section-title">Pilihan menu untuk si kecil</h2>
    <p class="section-sub">Tiga kategori utama yang jadi favorit para orang tua. Tinggal hangatkan, langsung sajikan!</p>
  </div>

  <div class="menu-tabs" style="margin-top:2rem;">
    <button class="menu-tab active" onclick="switchMenu('nugget', this)">🍗 Nugget</button>
    <button class="menu-tab" onclick="switchMenu('sosis', this)">🌭 Sosis</button>
    <button class="menu-tab" onclick="switchMenu('bubur', this)">🥣 Bubur</button>
  </div>

  <!-- NUGGET -->
  <div class="menu-section active" id="menu-nugget">
    <div class="menu-category-title">🍗 Nugget Bayi</div>
    <p class="menu-category-desc">Nugget lembut tanpa MSG, digoreng ringan dengan minyak biji bunga matahari. Cocok untuk bayi yang baru belajar finger food!</p>
    <div class="products-grid" id="grid-nugget"></div>
  </div>

  <!-- SOSIS -->
  <div class="menu-section" id="menu-sosis">
    <div class="menu-category-title">🌭 Sosis Bayi</div>
    <p class="menu-category-desc">Sosis mini rendah sodium, tanpa nitrat, tekstur lembut yang mudah digigit si kecil. Kaya protein dan zat besi.</p>
    <div class="products-grid" id="grid-sosis"></div>
  </div>

  <!-- BUBUR -->
  <div class="menu-section" id="menu-bubur">
    <div class="menu-category-title">🥣 Bubur Bayi</div>
    <p class="menu-category-desc">Bubur halus hingga kasar sesuai usia, dimasak dengan kaldu asli dan sayuran segar. MPASI yang menyenangkan setiap hari!</p>
    <div class="products-grid" id="grid-bubur"></div>
  </div>
</section>

<!-- CARA PESAN -->
<section id="cara-pesan" class="how fade-in">
  <div style="text-align:center;">
    <div class="section-label">Cara Pesan</div>
    <h2 class="section-title">Dari dapur kami ke meja makan si kecil</h2>
    <p class="section-sub" style="margin: 0 auto;">Mudah, cepat, dan terpercaya — setiap saat.</p>
  </div>
  <div class="how-grid">
    <div class="how-step">
      <div class="step-emoji">🛒</div>
      <div class="step-number">1</div>
      <h3>Pilih Menu</h3>
      <p>Pilih menu berdasarkan usia dan kebutuhan gizi bayi. Bisa dikombinasikan bebas!</p>
    </div>
    <div class="how-step">
      <div class="step-emoji">👩‍🍳</div>
      <div class="step-number">2</div>
      <h3>Kami Masak Segar</h3>
      <p>Chef kami memasak dengan bahan segar lalu langsung dibekukan dalam hitungan jam.</p>
    </div>
    <div class="how-step">
      <div class="step-emoji">📦</div>
      <div class="step-number">3</div>
      <h3>Dikirim Dingin</h3>
      <p>Dikemas dalam kotak insulasi ramah lingkungan, tiba di rumah tetap beku sempurna.</p>
    </div>
    <div class="how-step">
      <div class="step-emoji">🥣</div>
      <div class="step-number">4</div>
      <h3>Hangatkan & Sajikan</h3>
      <p>Cukup dikukus atau microwave beberapa menit. Bayi happy, Mama tenang!</p>
    </div>
  </div>
</section>

<!-- TESTIMONI -->
<section id="ulasan" class="testimonials fade-in">
  <div class="testi-header">
    <div class="section-label">Ulasan Orang Tua</div>
    <h2 class="section-title">Dipercaya ribuan keluarga Indonesia</h2>
    <div class="stars">★★★★★</div>
    <p class="section-sub" style="margin: 0 auto;">Lebih dari 10.000 keluarga bahagia di seluruh Indonesia.</p>
  </div>
  <div class="testi-grid">
    <div class="testi-card">
      <div class="stars">★★★★★</div>
      <p class="testi-quote">"Nugget ayam wortelnya enak banget! Anak saya yang 9 bulan langsung suka, langsung habis satu porsi. Bahan-bahannya terpercaya, Mama jadi tenang."</p>
      <div class="testi-author">
        <div class="testi-avatar av-peach">SR</div>
        <div>
          <div class="testi-name">Sari Rahayu</div>
          <div class="testi-sub">Ibu dari 1 anak, Jakarta</div>
        </div>
      </div>
    </div>
    <div class="testi-card">
      <div class="stars">★★★★★</div>
      <p class="testi-quote">"Buburnya teksturnya pas banget untuk usia bayi saya. Sosis mininya juga jadi bekal MPASI favorit. Praktis banget, tinggal kukus!"</p>
      <div class="testi-author">
        <div class="testi-avatar av-mint">DP</div>
        <div>
          <div class="testi-name">Dewi Puspita</div>
          <div class="testi-sub">Ibu dari 2 anak, Surabaya</div>
        </div>
      </div>
    </div>
    <div class="testi-card">
      <div class="stars">★★★★★</div>
      <p class="testi-quote">"Sudah 4 bulan langganan FrostyBites. Dokter anak kami pun bilang perkembangan nutrisi si kecil sangat baik. Harganya juga worth it!"</p>
      <div class="testi-author">
        <div class="testi-avatar av-lav">RN</div>
        <div>
          <div class="testi-name">Rina Novita</div>
          <div class="testi-sub">Ibu dari anak kembar, Bandung</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA BANNER -->
<section class="cta-banner">
  <h2>Mulai petualangan rasa<br>si kecil hari ini! 🌟</h2>
  <p>Dapatkan kotak pertama dengan diskon 20%. Tanpa komitmen, bisa batal kapan saja.</p>
  <a href="#menu" class="btn-white">Pesan Sekarang — Diskon 20%</a>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <a class="nav-logo" href="#">🧊 FrostyBites</a>
      <p>Makanan beku berkualitas untuk tumbuh kembang optimal si kecil sejak suapan pertama.</p>
    </div>
    <div class="footer-col">
      <h4>Menu</h4>
      <ul>
        <li><a href="#">Nugget Bayi</a></li>
        <li><a href="#">Sosis Bayi</a></li>
        <li><a href="#">Bubur Bayi</a></li>
        <li><a href="#">Paket Bundling</a></li>
        <li><a href="#">Hampers Bayi</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Perusahaan</h4>
      <ul>
        <li><a href="#">Tentang Kami</a></li>
        <li><a href="#">Bahan & Sumber</a></li>
        <li><a href="#">Karir</a></li>
        <li><a href="#">Blog Parenting</a></li>
        <li><a href="#">Sertifikasi</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Bantuan</h4>
      <ul>
        <li><a href="#">FAQ</a></li>
        <li><a href="#">Info Pengiriman</a></li>
        <li><a href="#">Retur & Refund</a></li>
        <li><a href="#">Hubungi Kami</a></li>
        <li><a href="#">Panduan MPASI</a></li>
      </ul>
    </div>
  </div>
  <hr class="footer-divider">
  <div class="footer-bottom">
    <span>© 2026 FrostyBites Indonesia. Hak cipta dilindungi.</span>
    <span>Kebijakan Privasi · Syarat & Ketentuan · Halal MUI 🌙 · BPOM RI ✅</span>
  </div>
</footer>

<script>
  const nuggets = [
    { name: "Nugget Ayam Wortel", desc: "Nugget lembut ayam kampung dengan wortel manis. Kaya protein dan beta-karoten untuk mata si kecil.", emoji: "🍗", price: "Rp 35.000", age: "9 bulan+", tag: "favorit", bg: "#fff5e6" },
    { name: "Nugget Ikan Tuna", desc: "Ikan tuna kaya omega-3 dicampur kentang lembut. Baik untuk perkembangan otak si kecil.", emoji: "🐟", price: "Rp 38.000", age: "9 bulan+", tag: "baru", bg: "#e8f2ff" },
    { name: "Nugget Sayuran", desc: "Perpaduan brokoli, bayam, dan jagung manis. Sempurna untuk si kecil yang susah makan sayur.", emoji: "🥦", price: "Rp 33.000", age: "9 bulan+", tag: "organik", bg: "#eef9f0" },
    { name: "Nugget Ayam Keju", desc: "Ayam fillet lembut dengan lelehan keju cheddar. Favorit anak-anak segala usia!", emoji: "🧀", price: "Rp 37.000", age: "12 bulan+", tag: "favorit", bg: "#fffde7" },
  ];

  const sosis = [
    { name: "Sosis Ayam Mini", desc: "Sosis mini rendah sodium dari ayam kampung segar. Ukuran pas untuk jari-jari mungil bayi.", emoji: "🌭", price: "Rp 32.000", age: "9 bulan+", tag: "favorit", bg: "#fdeaea" },
    { name: "Sosis Sapi Wortel", desc: "Daging sapi pilihan dipadukan wortel dan seledri. Kaya zat besi untuk cegah anemia.", emoji: "🥩", price: "Rp 36.000", age: "10 bulan+", tag: "baru", bg: "#fff0f0" },
    { name: "Sosis Ikan Salmon", desc: "Sosis premium dari salmon atlantik dengan bayam hijau. Omega-3 tinggi untuk kecerdasan.", emoji: "🐠", price: "Rp 40.000", age: "9 bulan+", tag: "organik", bg: "#e8f2ff" },
    { name: "Sosis Ayam Jagung", desc: "Manis alami dari jagung manis dicampur ayam lembut. Tekstur mudah dikunyah bayi.", emoji: "🌽", price: "Rp 34.000", age: "12 bulan+", tag: null, bg: "#fffde7" },
  ];

  const bubur = [
    { name: "Bubur Beras Ayam Sayur", desc: "Bubur beras putih dengan kaldu ayam asli dan sayuran segar. MPASI pertama yang sempurna.", emoji: "🍚", price: "Rp 28.000", age: "6 bulan+", tag: "favorit", bg: "#f0f8ff" },
    { name: "Bubur Labu Kuning", desc: "Labu kuning manis dihaluskan dengan ASI/sufor. Kaya vitamin A untuk imunitas si kecil.", emoji: "🎃", price: "Rp 26.000", age: "6 bulan+", tag: "organik", bg: "#fff8e1" },
    { name: "Bubur Tim Ikan", desc: "Nasi lembek dengan ikan kembung segar dan bayam. Sempurna untuk bayi 8 bulan ke atas.", emoji: "🐟", price: "Rp 30.000", age: "8 bulan+", tag: "baru", bg: "#e8f9f2" },
    { name: "Bubur Hati Ayam Tempe", desc: "Perpaduan hati ayam dan tempe lokal kaya protein nabati dan zat besi tinggi.", emoji: "🥣", price: "Rp 29.000", age: "8 bulan+", tag: null, bg: "#faece7" },
    { name: "Bubur Quinoa Brokoli", desc: "Quinoa super food dengan brokoli organik. Lengkap asam amino untuk tumbuh kembang optimal.", emoji: "🥗", price: "Rp 34.000", age: "9 bulan+", tag: "organik", bg: "#eef9f0" },
    { name: "Bubur Nasi Daging Sapi", desc: "Daging sapi cincang halus dimasak dengan kaldu sayuran dan wortel manis.", emoji: "🍖", price: "Rp 32.000", age: "10 bulan+", tag: "favorit", bg: "#fdf0e0" },
  ];

  function renderGrid(containerId, data) {
    const grid = document.getElementById(containerId);
    grid.innerHTML = data.map(p => `
      <div class="product-card">
        <div class="product-img" style="background:${p.bg}">
          ${p.tag ? `<span class="product-tag tag-${p.tag}">${p.tag}</span>` : ''}
          <span style="font-size:4.5rem">${p.emoji}</span>
        </div>
        <div class="product-body">
          <div class="product-age">Usia ${p.age}</div>
          <div class="product-name">${p.name}</div>
          <p class="product-desc">${p.desc}</p>
          <div class="product-footer">
            <span class="product-price">${p.price}</span>
            <button class="add-btn" onclick="tambahKeranjang(this)" title="Tambah ke keranjang">+</button>
          </div>
        </div>
      </div>
    `).join('');
  }

  function switchMenu(tab, btn) {
    document.querySelectorAll('.menu-tab').forEach(b => b.classList.remove('active'));
    document.querySelectorAll('.menu-section').forEach(s => s.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('menu-' + tab).classList.add('active');
  }

  function tambahKeranjang(btn) {
    btn.textContent = '✓';
    btn.style.background = '#ef9f27';
    setTimeout(() => { btn.textContent = '+'; btn.style.background = ''; }, 1400);
  }

  renderGrid('grid-nugget', nuggets);
  renderGrid('grid-sosis', sosis);
  renderGrid('grid-bubur', bubur);

  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.12 });

  document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
</script>
</body>
</html>