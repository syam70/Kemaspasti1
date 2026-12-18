# Kemaspasti1
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f7f6ef">
  <meta name="description" content="Panduan praktis memilih kemasan food-grade untuk usaha kuliner, katering, dan frozen food.">
  <title>KemasPasti — Kemasan tepat, usaha makin siap</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #20352c;
      --muted: #64736a;
      --green: #245c43;
      --green-dark: #194531;
      --lime: #d7ed9c;
      --cream: #f7f6ef;
      --paper: #fffefa;
      --line: #e6e8df;
      --orange: #e49358;
      --shadow: 0 18px 50px rgba(32, 53, 44, .08);
      --radius: 22px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 90px; }
    body {
      margin: 0;
      background: var(--cream);
      color: var(--ink);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    a { color: inherit; }
    button, input, select { font: inherit; }
    .container { width: min(1120px, calc(100% - 40px)); margin-inline: auto; }
    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      margin: 0 0 14px;
      color: var(--green);
      font-size: .76rem;
      font-weight: 800;
      letter-spacing: .12em;
      text-transform: uppercase;
    }
    .eyebrow::before { width: 20px; height: 2px; background: var(--orange); content: ""; }
    h1, h2, h3, p { margin-top: 0; }
    h1, h2, h3 { line-height: 1.13; letter-spacing: -.035em; }
    h2 { margin-bottom: 14px; font-size: clamp(2rem, 4vw, 3.2rem); }
    .section-intro { max-width: 630px; margin-bottom: 36px; color: var(--muted); }
    .section { padding: 88px 0; }
    .button {
      min-height: 48px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 12px 19px;
      border: 1px solid transparent;
      border-radius: 999px;
      background: var(--green);
      color: white;
      font-weight: 750;
      text-decoration: none;
      transition: background .2s ease, transform .2s ease, box-shadow .2s ease;
    }
    .button:hover { background: var(--green-dark); box-shadow: 0 8px 20px #19453126; transform: translateY(-2px); }
    .button:focus-visible, a:focus-visible, button:focus-visible, input:focus-visible, select:focus-visible, summary:focus-visible {
      outline: 3px solid #e49358;
      outline-offset: 3px;
    }
    .button-light { border-color: #dce5da; background: transparent; color: var(--ink); }
    .button-light:hover { background: white; color: var(--ink); }
    .button-small { min-height: 42px; padding: 9px 15px; font-size: .9rem; }

    /* Header */
    .site-header {
      position: sticky;
      z-index: 20;
      top: 0;
      border-bottom: 1px solid #e6e8dfcc;
      background: #f7f6efed;
      backdrop-filter: blur(14px);
    }
    .nav-wrap { min-height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 22px; }
    .brand { display: inline-flex; align-items: center; gap: 10px; text-decoration: none; font-size: 1.2rem; font-weight: 850; letter-spacing: -.04em; }
    .brand-mark {
      width: 36px; height: 36px; display: grid; place-items: center;
      border-radius: 12px; background: var(--green); color: var(--lime);
    }
    .brand-mark svg { width: 22px; height: 22px; }
    .nav-links { display: flex; align-items: center; gap: clamp(16px, 2.4vw, 30px); }
    .nav-links a { color: #43564a; font-size: .9rem; font-weight: 650; text-decoration: none; }
    .nav-links a:hover { color: var(--green); }
    .nav-cta { white-space: nowrap; }
    .menu-toggle {
      display: none; width: 44px; height: 44px; border: 1px solid var(--line);
      border-radius: 50%; background: var(--paper); color: var(--ink); cursor: pointer;
    }

    /* Hero */
    .hero { position: relative; overflow: hidden; padding: 76px 0 82px; }
    .hero::after {
      position: absolute; z-index: -1; top: -150px; right: -110px;
      width: 500px; height: 500px; border: 1px solid #dfe6d7; border-radius: 50%;
      box-shadow: 0 0 0 45px #edf0e7, 0 0 0 90px #f0f1e9; content: "";
    }
    .hero-grid { display: grid; grid-template-columns: 1.08fr .92fr; align-items: center; gap: 46px; }
    .hero h1 { max-width: 700px; margin-bottom: 20px; font-size: clamp(2.7rem, 6vw, 5rem); }
    .hero h1 span { color: var(--green); }
    .hero-copy { max-width: 570px; margin-bottom: 27px; color: var(--muted); font-size: 1.08rem; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; }
    .hero-note { display: flex; align-items: center; gap: 9px; margin: 22px 0 0; color: var(--muted); font-size: .87rem; }
    .hero-note svg { flex: 0 0 auto; color: var(--green); }
    .hero-art {
      min-height: 410px; position: relative; display: grid; place-items: center;
      border-radius: 44% 56% 48% 52% / 50% 43% 57% 50%;
      background: #e8eddf;
    }
    .hero-art::before, .hero-art::after { position: absolute; border-radius: 50%; content: ""; }
    .hero-art::before { width: 250px; height: 250px; background: #d9e7bd; }
    .hero-art::after { top: 38px; right: 41px; width: 58px; height: 58px; background: #e9a36e; }
    .package-illustration { position: relative; z-index: 1; width: min(85%, 390px); filter: drop-shadow(0 26px 18px #49604425); }
    .art-label {
      position: absolute; z-index: 2; right: 2%; bottom: 14%;
      padding: 12px 16px; border: 1px solid #ffffff; border-radius: 15px;
      background: #fffefaed; box-shadow: var(--shadow); font-size: .83rem; font-weight: 750;
    }
    .art-label span { display: block; color: var(--muted); font-size: .73rem; font-weight: 500; }
    .proof-row { display: flex; flex-wrap: wrap; gap: 22px; margin-top: 40px; }
    .proof-item { display: flex; align-items: center; gap: 10px; }
    .proof-icon { width: 38px; height: 38px; display: grid; place-items: center; border-radius: 12px; background: #e8eddf; color: var(--green); }
    .proof-item strong { display: block; font-size: .88rem; }
    .proof-item span:last-child { display: block; color: var(--muted); font-size: .75rem; }

    /* Problem cards */
    .problem-section { padding-top: 32px; }
    .problem-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
    .problem-card { padding: 25px; border: 1px solid var(--line); border-radius: var(--radius); background: var(--paper); }
    .number { display: inline-grid; width: 38px; height: 38px; place-items: center; margin-bottom: 22px; border-radius: 12px; background: #f7eadc; color: #a45d2b; font-size: .84rem; font-weight: 850; }
    .problem-card h3 { margin-bottom: 9px; font-size: 1.12rem; }
    .problem-card p { margin-bottom: 0; color: var(--muted); font-size: .92rem; }

    /* Catalog */
    .catalog-section { background: #eef0e7; }
    .category-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
    .category-card {
      display: flex; flex-direction: column; min-height: 310px; padding: 23px;
      border: 1px solid #e2e5da; border-radius: var(--radius); background: var(--paper);
    }
    .category-icon { width: 54px; height: 54px; display: grid; place-items: center; margin-bottom: 28px; border-radius: 17px; background: #eaf0df; color: var(--green); }
    .category-icon svg { width: 29px; height: 29px; }
    .category-card h3 { margin-bottom: 10px; font-size: 1.2rem; }
    .category-card p { flex: 1; margin-bottom: 21px; color: var(--muted); font-size: .9rem; }
    .category-card .button { align-self: flex-start; }

    /* Size guide */
    .size-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin-top: 34px; }
    .size-card { position: relative; overflow: hidden; padding: 25px; border: 1px solid var(--line); border-radius: var(--radius); background: var(--paper); }
    .size-card::after { position: absolute; right: -18px; bottom: -34px; width: 108px; height: 108px; border: 14px solid #edf1e6; border-radius: 50%; content: ""; }
    .size-card:nth-child(2)::after { width: 130px; height: 130px; }
    .size-card:nth-child(3)::after { width: 155px; height: 155px; }
    .size-tag { display: inline-block; margin-bottom: 23px; padding: 6px 11px; border-radius: 999px; background: #edf1e6; color: var(--green); font-size: .77rem; font-weight: 800; }
    .size-card h3 { margin-bottom: 9px; font-size: 1.3rem; }
    .size-card p { position: relative; z-index: 1; max-width: 240px; margin: 0; color: var(--muted); font-size: .92rem; }
    .size-cta { margin-top: 28px; }

    /* Calculator */
    .calculator-section { padding: 76px 0; }
    .calculator {
      display: grid; grid-template-columns: .9fr 1.1fr; overflow: hidden;
      border-radius: 30px; background: var(--green); color: white; box-shadow: var(--shadow);
    }
    .calc-copy { padding: 42px; }
    .calc-copy .eyebrow { color: var(--lime); }
    .calc-copy h2 { font-size: clamp(2rem, 3vw, 2.7rem); }
    .calc-copy p { margin-bottom: 0; color: #d5e0d8; }
    .calc-panel { padding: 34px; background: #fffefa; color: var(--ink); }
    .calc-fields { display: grid; grid-template-columns: 1fr 1fr; gap: 17px; }
    .field { display: flex; flex-direction: column; gap: 7px; }
    .field-period { grid-column: 1 / -1; }
    .field label { color: #44574b; font-size: .85rem; font-weight: 750; }
    .field input, .field select {
      width: 100%; min-height: 48px; padding: 10px 12px;
      border: 1px solid #dfe4dc; border-radius: 11px; background: white; color: var(--ink);
    }
    .results { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 21px 0; }
    .result-box { padding: 15px; border-radius: 14px; background: #f0f3ea; }
    .result-box span { display: block; color: var(--muted); font-size: .78rem; }
    .result-box strong { display: block; margin-top: 3px; font-size: 1.5rem; letter-spacing: -.03em; }
    .calc-panel .button { width: 100%; }
    .calc-footnote { margin: 12px 0 0; color: var(--muted); font-size: .76rem; }

    /* Steps and FAQ */
    .steps-section { background: #eef0e7; }
    .steps-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 34px; }
    .step-card { padding: 24px; border-radius: var(--radius); background: var(--paper); }
    .step-card .number { background: var(--green); color: white; }
    .step-card h3 { margin-bottom: 8px; font-size: 1.1rem; }
    .step-card p { margin: 0; color: var(--muted); font-size: .9rem; }
    .faq-wrap { display: grid; grid-template-columns: .72fr 1.28fr; gap: 60px; align-items: start; }
    .faq-wrap .section-intro { margin-bottom: 0; }
    .faq-list { border-top: 1px solid var(--line); }
    .faq-list details { border-bottom: 1px solid var(--line); }
    .faq-list summary { position: relative; padding: 19px 36px 19px 0; cursor: pointer; font-weight: 750; list-style: none; }
    .faq-list summary::-webkit-details-marker { display: none; }
    .faq-list summary::after { position: absolute; right: 5px; content: "+"; color: var(--green); font-size: 1.4rem; line-height: 1; }
    .faq-list details[open] summary::after { content: "−"; }
    .faq-list details p { margin: -4px 30px 19px 0; color: var(--muted); font-size: .92rem; }

    /* Footer */
    .site-footer { padding: 34px 0; background: #20352c; color: #f8f8f0; }
    .footer-top { display: flex; align-items: center; justify-content: space-between; gap: 24px; padding-bottom: 25px; }
    .footer-top .brand-mark { background: #d7ed9c; color: var(--green); }
    .footer-top .brand { color: white; }
    .footer-link { color: var(--lime); font-weight: 700; text-decoration: none; }
    .footer-note { margin: 0; padding-top: 20px; border-top: 1px solid #ffffff26; color: #cfdbd1; font-size: .82rem; }

    @media (max-width: 900px) {
      .hero-grid { gap: 20px; }
      .hero-art { min-height: 340px; }
      .category-grid { grid-template-columns: repeat(2, 1fr); }
      .faq-wrap { grid-template-columns: 1fr; gap: 30px; }
    }
    @media (max-width: 700px) {
      .container { width: min(100% - 32px, 540px); }
      .section { padding: 66px 0; }
      .nav-wrap { min-height: 68px; }
      .menu-toggle { display: grid; place-items: center; }
      .nav-cta { display: none; }
      .nav-links {
        position: absolute; top: calc(100% + 1px); left: 0; right: 0; display: none;
        align-items: stretch; gap: 0; padding: 8px 20px 18px; border-bottom: 1px solid var(--line);
        background: var(--cream); box-shadow: 0 12px 20px #20352c0a;
      }
      .nav-links.is-open { display: flex; flex-direction: column; }
      .nav-links a { padding: 12px 4px; }
      .hero { padding: 54px 0 64px; }
      .hero-grid { grid-template-columns: 1fr; }
      .hero h1 { font-size: clamp(2.6rem, 13vw, 4rem); }
      .hero-art { min-height: 290px; margin-top: 22px; }
      .package-illustration { width: min(80%, 310px); }
      .proof-row { gap: 14px 20px; margin-top: 29px; }
      .problem-section { padding-top: 10px; }
      .problem-grid, .steps-grid, .size-grid { grid-template-columns: 1fr; }
      .problem-card { padding: 21px; }
      .number { margin-bottom: 15px; }
      .category-card { min-height: 300px; padding: 19px; }
      .category-icon { margin-bottom: 21px; }
      .calculator-section { padding: 58px 0; }
      .calculator { grid-template-columns: 1fr; }
      .calc-copy { padding: 30px 25px; }
      .calc-panel { padding: 25px; }
      .footer-top { align-items: flex-start; flex-direction: column; }
    }
    @media (max-width: 420px) {
      .category-grid { grid-template-columns: 1fr; }
      .category-card { min-height: auto; }
      .category-card p { min-height: 0; }
      .calc-fields { grid-template-columns: 1fr; }
      .field-period { grid-column: auto; }
      .results { grid-template-columns: 1fr 1fr; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container nav-wrap">
      <a class="brand" href="#beranda" aria-label="KemasPasti, ke beranda">
        <span class="brand-mark" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none"><path d="m4 8 8-4 8 4v9l-8 4-8-4V8Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/><path d="m4.5 8.2 7.5 4 7.5-4M12 12.2V21" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/></svg>
        </span>
        KemasPasti
      </a>
      <nav class="nav-links" id="site-nav" aria-label="Navigasi utama">
        <a href="#kategori">Kategori</a>
        <a href="#panduan">Panduan ukuran</a>
        <a href="#kalkulator">Kalkulator</a>
        <a href="#faq">FAQ</a>
      </nav>
      <a class="button button-small nav-cta" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Lihat katalog resmi <span aria-hidden="true">↗</span></a>
      <button class="menu-toggle" type="button" aria-label="Buka menu navigasi" aria-expanded="false" aria-controls="site-nav">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" aria-hidden="true"><path d="M3 5h14M3 10h14M3 15h14" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
      </button>
    </div>
  </header>

  <main>
    <section class="hero" id="beranda">
      <div class="container hero-grid">
        <div>
          <p class="eyebrow">Teman usaha kuliner</p>
          <h1>Kemasan tepat, makanan aman sampai <span>tujuan.</span></h1>
          <p class="hero-copy">Temukan referensi kemasan food-grade untuk makanan dan minuman—praktis untuk pengiriman ojol, nyaman dipakai, dan efisien untuk operasional usaha kuliner Anda.</p>
          <div class="hero-actions">
            <a class="button" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Jelajahi katalog resmi <span aria-hidden="true">↗</span></a>
            <a class="button button-light" href="#panduan">Lihat panduan ukuran <span aria-hidden="true">↓</span></a>
          </div>
          <p class="hero-note">
            <svg width="18" height="18" viewBox="0 0 20 20" fill="none" aria-hidden="true"><path d="m4 10 4 4 8-8" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            Katalog panduan & referensi; transaksi melalui kanal resmi.
          </p>
          <div class="proof-row" aria-label="Keunggulan">
            <div class="proof-item"><span class="proof-icon" aria-hidden="true">⌁</span><div><strong>Banyak pilihan</strong><span>Varian untuk berbagai menu</span></div></div>
            <div class="proof-item"><span class="proof-icon" aria-hidden="true">⌖</span><div><strong>Dukungan distribusi</strong><span>Jaringan cabang Triguna Jaya Sentosa</span></div></div>
          </div>
        </div>
        <div class="hero-art" aria-label="Ilustrasi kemasan makanan" role="img">
          <svg class="package-illustration" viewBox="0 0 420 340" fill="none" aria-hidden="true">
            <ellipse cx="215" cy="296" rx="151" ry="19" fill="#9BAE8A" opacity=".3"/>
            <path d="m84 131 124-50 128 50-124 53-128-53Z" fill="#F9F5E9" stroke="#315A43" stroke-width="4" stroke-linejoin="round"/>
            <path d="m84 131 128 53v104L84 230V131Z" fill="#E8D8B8" stroke="#315A43" stroke-width="4" stroke-linejoin="round"/>
            <path d="m212 184 124-53v99l-124 58V184Z" fill="#D6E4C2" stroke="#315A43" stroke-width="4" stroke-linejoin="round"/>
            <path d="m99 130 109-43 110 43-107 46-112-46Z" fill="#FFFDF6" stroke="#315A43" stroke-width="3" stroke-linejoin="round"/>
            <path d="M153 115c16-16 34-23 54-24 20 1 39 8 56 24-12 15-30 23-55 23-24 0-42-8-55-23Z" fill="#6F9B56"/>
            <circle cx="181" cy="112" r="8" fill="#E99557"/><circle cx="207" cy="101" r="8" fill="#E6B750"/><circle cx="231" cy="114" r="8" fill="#D98459"/>
            <path d="M162 200h35v8h-35zM162 216h66v7h-66z" fill="#315A43" opacity=".55"/>
            <path d="M249 205h54" stroke="#315A43" stroke-width="4" stroke-linecap="round" opacity=".45"/>
            <path d="M250 220h38" stroke="#315A43" stroke-width="4" stroke-linecap="round" opacity=".3"/>
            <path d="M102 121 213 76l112 45" stroke="#315A43" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <div class="art-label">Siap untuk perjalanan <span>Kemasan pilihan usaha</span></div>
        </div>
      </div>
    </section>

    <section class="section problem-section" aria-labelledby="problem-title">
      <div class="container">
        <p class="eyebrow">Tantangan sehari-hari</p>
        <h2 id="problem-title">Masalah kecil, dampaknya terasa.</h2>
        <p class="section-intro">Kemasan yang pas membantu menjaga pengalaman pelanggan sekaligus membuat operasional lebih terencana.</p>
        <div class="problem-grid">
          <article class="problem-card"><span class="number">01</span><h3>Bocor atau kurang rapat</h3><p>Kuah dan saus berisiko tumpah saat perjalanan. Pilih bentuk dan penutup yang sesuai jenis menu.</p></article>
          <article class="problem-card"><span class="number">02</span><h3>Ukuran tak sebanding porsi</h3><p>Kemasan terlalu besar atau kecil bisa memengaruhi tampilan menu dan perhitungan HPP per porsi.</p></article>
          <article class="problem-card"><span class="number">03</span><h3>Repeat order harus konsisten</h3><p>Stok dan spesifikasi kemasan yang konsisten memudahkan usaha menjaga standar penyajian.</p></article>
        </div>
      </div>
    </section>

    <section class="section catalog-section" id="kategori" aria-labelledby="catalog-title">
      <div class="container">
        <p class="eyebrow">Kenali pilihan kemasan</p>
        <h2 id="catalog-title">Pilih kategori sesuai menu.</h2>
        <p class="section-intro">Gunakan panduan kecocokan ini sebagai titik awal. Cek spesifikasi dan pilihan ukuran terkini di katalog resmi.</p>
        <div class="category-grid">
          <article class="category-card">
            <span class="category-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none"><rect x="4" y="7" width="24" height="18" rx="4" stroke="currentColor" stroke-width="2"/><path d="M4 12h24M9 17h8" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
            <h3>Thinwall</h3><p>Varian persegi panjang dan bulat untuk lauk, salad, dessert, sambal, hingga makanan berkuah.</p>
            <a class="button button-light button-small" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Cek pilihan thinwall <span aria-hidden="true">↗</span></a>
          </article>
          <article class="category-card">
            <span class="category-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none"><path d="M6 10h20l-2 16H8L6 10Z" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><path d="M5 8h22M11 14h10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
            <h3>Paper Bowl & Lunch Box</h3><p>Praktis untuk rice bowl, mi, salad, menu harian, dan sajian siap bawa.</p>
            <a class="button button-light button-small" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Cek paper bowl & box <span aria-hidden="true">↗</span></a>
          </article>
          <article class="category-card">
            <span class="category-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none"><path d="M8 8h16l-2 20H10L8 8Z" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><path d="M7 6h18M16 3v3M12 14h8" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
            <h3>Gelas Plastik / Cup Injection</h3><p>Untuk minuman dingin, kopi susu, jus, serta dessert atau camilan dalam cup.</p>
            <a class="button button-light button-small" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Cek pilihan cup <span aria-hidden="true">↗</span></a>
          </article>
          <article class="category-card">
            <span class="category-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none"><path d="M8 5h16l3 4v18H5V9l3-4Z" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><path d="M5 10h22M11 15h10M11 19h7" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
            <h3>Standing Pouch & Mika</h3><p>Pas untuk frozen food, camilan, kue, pastry, dan produk yang perlu terlihat rapi.</p>
            <a class="button button-light button-small" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Cek pouch & mika <span aria-hidden="true">↗</span></a>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="panduan" aria-labelledby="size-title">
      <div class="container">
        <p class="eyebrow">Panduan cepat</p>
        <h2 id="size-title">Mulai dari porsi, bukan tebakan.</h2>
        <p class="section-intro">Kapasitas bisa berbeda antarproduk. Cocokkan ukuran dengan volume menu dan ruang untuk lauk atau topping.</p>
        <div class="size-grid">
          <article class="size-card"><span class="size-tag">Porsi kecil</span><h3>Ringkas & praktis</h3><p>Sambal, topping, saus, snack, atau pelengkap menu.</p></article>
          <article class="size-card"><span class="size-tag">Porsi menengah</span><h3>Untuk menu reguler</h3><p>Porsi reguler rice bowl, menu harian, salad, atau dessert.</p></article>
          <article class="size-card"><span class="size-tag">Porsi besar</span><h3>Lebih leluasa</h3><p>Paket kombo, lauk terpisah, porsi keluarga, atau katering.</p></article>
        </div>
        <div class="size-cta"><a class="button" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Bandingkan ukuran di katalog <span aria-hidden="true">↗</span></a></div>
      </div>
    </section>

    <section class="calculator-section" id="kalkulator" aria-labelledby="calc-title">
      <div class="container">
        <div class="calculator">
          <div class="calc-copy">
            <p class="eyebrow">Biar stok lebih terencana</p>
            <h2 id="calc-title">Hitung estimasi kebutuhan.</h2>
            <p>Masukkan jumlah porsi harian dan isi per pack/dus untuk memperkirakan kebutuhan kemasan. Angka ini membantu perencanaan, bukan pengganti stok aktual.</p>
          </div>
          <div class="calc-panel">
            <div class="calc-fields">
              <div class="field">
                <label for="daily-portions">Porsi per hari</label>
                <input id="daily-portions" type="number" min="0" step="1" value="50" inputmode="numeric">
              </div>
              <div class="field">
                <label for="pack-size">Isi pcs per pack/dus</label>
                <input id="pack-size" type="number" min="1" step="1" value="50" inputmode="numeric">
              </div>
              <div class="field field-period">
                <label for="period">Periode kebutuhan</label>
                <select id="period">
                  <option value="7">7 hari</option>
                  <option value="30">30 hari</option>
                </select>
              </div>
            </div>
            <div class="results" aria-live="polite" aria-atomic="true">
              <div class="result-box"><span>Estimasi total kemasan</span><strong id="total-pcs">350 pcs</strong></div>
              <div class="result-box"><span>Estimasi pack/dus</span><strong id="total-packs">7 pack</strong></div>
            </div>
            <a class="button" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Cari kemasan di katalog <span aria-hidden="true">↗</span></a>
            <p class="calc-footnote" id="calc-message">Dibulatkan ke atas agar kebutuhan terpenuhi. Sisihkan stok cadangan sesuai pola penjualan.</p>
          </div>
        </div>
      </div>
    </section>

    <section class="section steps-section" aria-labelledby="steps-title">
      <div class="container">
        <p class="eyebrow">Sederhana saja</p>
        <h2 id="steps-title">Dari cari sampai siap pesan.</h2>
        <div class="steps-grid">
          <article class="step-card"><span class="number">01</span><h3>Tentukan kebutuhan</h3><p>Kenali jenis menu, ukuran porsi, dan kebutuhan penyajian atau pengiriman.</p></article>
          <article class="step-card"><span class="number">02</span><h3>Bandingkan pilihan</h3><p>Gunakan kategori dan panduan di sini, lalu cocokkan dengan detail di katalog resmi.</p></article>
          <article class="step-card"><span class="number">03</span><h3>Lanjut ke kanal resmi</h3><p>Cek stok, harga, dan detail transaksi langsung melalui tautan Triguna Jaya Sentosa.</p></article>
        </div>
      </div>
    </section>

    <section class="section" id="faq" aria-labelledby="faq-title">
      <div class="container faq-wrap">
        <div>
          <p class="eyebrow">Pertanyaan umum</p>
          <h2 id="faq-title">Yang perlu diketahui.</h2>
          <p class="section-intro">Informasi singkat sebelum Anda memilih kemasan.</p>
        </div>
        <div class="faq-list">
          <details>
            <summary>Apakah KemasPasti menjual atau memproses pesanan?</summary>
            <p>Tidak. KemasPasti adalah katalog panduan dan referensi produk. Pemesanan dan transaksi dilakukan melalui tautan resmi Triguna Jaya Sentosa.</p>
          </details>
          <details>
            <summary>Bagaimana cara memastikan ukuran yang cocok?</summary>
            <p>Sesuaikan kapasitas dengan porsi dan jenis menu, lalu periksa ukuran serta spesifikasi produk pada katalog resmi. Kebutuhan tiap menu bisa berbeda.</p>
          </details>
          <details>
            <summary>Apakah stok dan harga selalu sama seperti di panduan?</summary>
            <p>Informasi stok, harga, ketersediaan varian, dan detail transaksi dapat berubah. Gunakan kanal resmi Triguna Jaya Sentosa untuk informasi terkini.</p>
          </details>
          <details>
            <summary>Apakah tautan katalog ini merupakan tautan afiliasi?</summary>
            <p>Ya. KemasPasti dapat memperoleh komisi dari pembelian melalui tautan afiliasi, tanpa mengubah harga yang ditampilkan oleh penjual. Detail transaksi tetap mengikuti kanal resmi.</p>
          </details>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <div class="footer-top">
        <a class="brand" href="#beranda">
          <span class="brand-mark" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none"><path d="m4 8 8-4 8 4v9l-8 4-8-4V8Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/><path d="m4.5 8.2 7.5 4 7.5-4M12 12.2V21" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/></svg></span>
          KemasPasti
        </a>
        <a class="footer-link" href="https://shorturl.at/vr5Qs" target="_blank" rel="noopener noreferrer">Buka katalog resmi Triguna Jaya Sentosa ↗</a>
      </div>
      <p class="footer-note">Transparansi afiliasi: halaman ini merupakan katalog panduan dan referensi produk, bukan toko atau pihak pemroses pesanan. KemasPasti dapat menerima komisi melalui tautan afiliasi. Pemesanan, stok, harga, dan seluruh detail transaksi merujuk ke tautan resmi Triguna Jaya Sentosa.</p>
    </div>
  </footer>

  <script>
    (() => {
      const portionsInput = document.getElementById("daily-portions");
      const packInput = document.getElementById("pack-size");
      const periodSelect = document.getElementById("period");
      const totalPcs = document.getElementById("total-pcs");
      const totalPacks = document.getElementById("total-packs");
      const calcMessage = document.getElementById("calc-message");
      const menuToggle = document.querySelector(".menu-toggle");
      const nav = document.getElementById("site-nav");
      const numberFormat = new Intl.NumberFormat("id-ID");

      function updateEstimate() {
        const portions = Number(portionsInput.value);
        const packSize = Number(packInput.value);
        const days = Number(periodSelect.value);

        if (!Number.isFinite(portions) || portions < 0 || !Number.isInteger(portions) ||
            !Number.isFinite(packSize) || packSize < 1 || !Number.isInteger(packSize)) {
          totalPcs.textContent = "—";
          totalPacks.textContent = "—";
          calcMessage.textContent = "Masukkan porsi harian berupa bilangan bulat minimal 0 dan isi pack/dus minimal 1.";
          return;
        }

        const pcs = portions * days;
        const packs = Math.ceil(pcs / packSize);
        totalPcs.textContent = `${numberFormat.format(pcs)} pcs`;
        totalPacks.textContent = `${numberFormat.format(packs)} pack`;
        calcMessage.textContent = `Estimasi untuk ${numberFormat.format(days)} hari. Dibulatkan ke atas agar kebutuhan terpenuhi; sisihkan stok cadangan sesuai pola penjualan.`;
      }

      [portionsInput, packInput, periodSelect].forEach((input) => {
        input.addEventListener("input", updateEstimate);
        input.addEventListener("change", updateEstimate);
      });

      menuToggle.addEventListener("click", () => {
        const isOpen = menuToggle.getAttribute("aria-expanded") === "true";
        menuToggle.setAttribute("aria-expanded", String(!isOpen));
        menuToggle.setAttribute("aria-label", isOpen ? "Buka menu navigasi" : "Tutup menu navigasi");
        nav.classList.toggle("is-open", !isOpen);
      });

      nav.querySelectorAll("a").forEach((link) => {
        link.addEventListener("click", () => {
          nav.classList.remove("is-open");
          menuToggle.setAttribute("aria-expanded", "false");
          menuToggle.setAttribute("aria-label", "Buka menu navigasi");
        });
      });

      updateEstimate();
    })();
  </script>
</body>
</html>
