<!DOCTYPE html>
<html lang="tr" data-theme="light" data-contrast="normal">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Seslerin Ötesinde — Türk İşaret Dili ve Erişilebilir İletişim Platformu</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://unpkg.com/lucide@latest" defer></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js" defer></script>
  <script src="https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js" defer></script>
  <style>
    :root {
      --bg-cream: #fbf8f3;
      --bg-surface: #ffffff;
      --bg-soft: #f2ebff;
      --ink-main: #18132d;
      --ink-muted: #524c70;
      --border-subtle: rgba(24, 19, 45, 0.12);
      --purple: #7c4dff;
      --lavender: #b794f6;
      --turquoise: #00b4b6;
      --coral: #ff6b6b;
      --peach: #ff9f68;
      --mint: #12b886;
      --gold: #f59f00;
      --grad-hero: linear-gradient(135deg, #6936f5 0%, #00b4b6 52%, #ff6b6b 100%);
      --grad-soft-1: linear-gradient(135deg, rgba(124,77,255,0.12), rgba(183,148,246,0.22));
      --grad-soft-2: linear-gradient(135deg, rgba(0,180,182,0.12), rgba(124,77,255,0.12));
      --grad-soft-3: linear-gradient(135deg, rgba(255,107,107,0.12), rgba(255,159,104,0.22));
      --shadow-sm: 0 8px 24px rgba(42, 24, 98, 0.07);
      --shadow-md: 0 16px 40px rgba(42, 24, 98, 0.14);
      --shadow-lg: 0 26px 68px rgba(42, 24, 98, 0.2);
      --radius-sm: 12px;
      --radius-md: 20px;
      --radius-lg: 28px;
      --radius-pill: 999px;
      --font-scale: 1;
      --ease: cubic-bezier(0.22, 1, 0.36, 1);
    }

    [data-theme="dark"] {
      --bg-cream: #080e23;
      --bg-surface: #111b3a;
      --bg-soft: #18254d;
      --ink-main: #f5f7ff;
      --ink-muted: #b5c0e0;
      --border-subtle: rgba(245, 247, 255, 0.16);
      --grad-hero: linear-gradient(135deg, #4322a3 0%, #077480 52%, #ad3b4c 100%);
      --shadow-sm: 0 8px 24px rgba(0, 0, 0, 0.34);
      --shadow-md: 0 16px 40px rgba(0, 0, 0, 0.48);
      --shadow-lg: 0 26px 68px rgba(0, 0, 0, 0.64);
    }

    [data-contrast="high"] {
      --bg-cream: #ffffff;
      --bg-surface: #ffffff;
      --bg-soft: #eef2ff;
      --ink-main: #000000;
      --ink-muted: #111827;
      --border-subtle: #000000;
    }

    [data-theme="dark"][data-contrast="high"] {
      --bg-cream: #000000;
      --bg-surface: #040712;
      --bg-soft: #101730;
      --ink-main: #ffffff;
      --ink-muted: #f3f4f6;
      --border-subtle: #ffffff;
    }

    *, *::before, *::after { box-sizing: border-box; }
    html { font-size: calc(16px * var(--font-scale)); scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: "Plus Jakarta Sans", system-ui, -apple-system, sans-serif;
      background: var(--bg-cream);
      color: var(--ink-main);
      line-height: 1.7;
      overflow-x: hidden;
      transition: background-color 0.3s var(--ease), color 0.3s var(--ease);
    }

    :focus-visible { outline: 3px solid var(--turquoise); outline-offset: 3px; }
    .container { width: min(1240px, 92vw); margin-inline: auto; }

    /* Erişilebilirlik Çubuğu */
    .a11y-bar {
      background: var(--bg-soft); border-bottom: 1px solid var(--border-subtle);
      padding: 6px 0; font-size: 0.82rem;
    }
    .a11y-inner { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px; }
    .a11y-controls { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
    .a11y-btn {
      background: var(--bg-surface); color: var(--ink-main); border: 1px solid var(--border-subtle);
      border-radius: var(--radius-pill); padding: 4px 10px; font-size: 0.78rem; font-weight: 700;
      cursor: pointer; display: inline-flex; align-items: center; gap: 4px; transition: 0.2s var(--ease);
    }
    .a11y-btn:hover, .a11y-btn[aria-pressed="true"] { background: var(--purple); color: #fff; border-color: transparent; }

    /* Üst Menü */
    .navbar {
      position: sticky; top: 0; z-index: 100;
      backdrop-filter: blur(14px);
      background: color-mix(in srgb, var(--bg-surface) 86%, transparent);
      border-bottom: 1px solid var(--border-subtle);
    }
    .nav-inner { display: flex; align-items: center; justify-content: space-between; min-height: 72px; gap: 12px; }
    .brand {
      display: inline-flex; align-items: center; gap: 10px; color: var(--ink-main);
      font-weight: 800; cursor: pointer; background: none; border: none; padding: 0; text-align: left;
    }
    .brand-logo {
      width: 44px; height: 44px; border-radius: 14px; background: var(--grad-hero);
      display: grid; place-items: center; color: #fff; box-shadow: var(--shadow-sm);
      animation: floatGentle 4.5s ease-in-out infinite;
    }
    .brand-title { font-size: 1.02rem; display: block; }
    .brand-sub { font-size: 0.72rem; color: var(--ink-muted); font-weight: 600; display: block; }

    .nav-tabs { display: flex; flex-wrap: wrap; align-items: center; gap: 4px; }
    .nav-tab {
      background: transparent; border: none; color: var(--ink-main); font-weight: 700;
      font-size: 0.84rem; padding: 8px 11px; border-radius: var(--radius-pill); cursor: pointer;
      transition: background 0.2s var(--ease), color 0.2s var(--ease), transform 0.2s var(--ease);
    }
    .nav-tab:hover { background: var(--bg-soft); color: var(--purple); transform: translateY(-1px); }
    .nav-tab.active { background: var(--grad-hero); color: #fff; box-shadow: var(--shadow-sm); }

    .xp-badge {
      background: linear-gradient(135deg, var(--purple), var(--coral));
      color: #fff; padding: 6px 14px; border-radius: var(--radius-pill);
      font-weight: 800; font-size: 0.84rem; display: inline-flex; align-items: center; gap: 6px;
      border: none; cursor: pointer; white-space: nowrap;
    }

    .menu-toggle {
      display: none; background: var(--bg-soft); border: 1px solid var(--border-subtle);
      color: var(--ink-main); border-radius: var(--radius-sm); padding: 8px 10px; cursor: pointer;
    }

    /* Sayfalar & Animasyonlar */
    .page-view { display: none; animation: pageEnter 0.42s var(--ease); padding: 32px 0 64px; }
    .page-view.active { display: block; }

    @keyframes pageEnter {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes floatGentle {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-5px); }
    }
    @keyframes handWave {
      0%, 100% { transform: rotate(-10deg) scale(1); }
      50% { transform: rotate(12deg) scale(1.07); }
    }
    @keyframes pulseRing {
      0% { transform: scale(0.75); opacity: 0.85; }
      100% { transform: scale(1.7); opacity: 0; }
    }
    @keyframes blobDrift {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(28px, -18px) scale(1.1); }
    }

    .hero-box {
      position: relative; overflow: hidden; border-radius: var(--radius-lg);
      padding: 36px; background: var(--bg-surface); border: 1px solid var(--border-subtle);
      box-shadow: var(--shadow-lg); margin-bottom: 26px;
    }
    .blob {
      position: absolute; border-radius: 50%; filter: blur(55px); opacity: 0.36; pointer-events: none;
      animation: blobDrift 11s ease-in-out infinite alternate;
    }
    .blob-1 { width: 290px; height: 290px; background: var(--lavender); top: -70px; left: -60px; }
    .blob-2 { width: 330px; height: 330px; background: var(--turquoise); bottom: -80px; right: -50px; animation-delay: 2s; }
    .blob-3 { width: 230px; height: 230px; background: var(--peach); top: 20%; left: 48%; animation-delay: 4s; }

    .hero-grid { position: relative; z-index: 1; display: grid; grid-template-columns: 1.25fr 0.92fr; gap: 28px; align-items: center; }

    .pill-tag {
      display: inline-flex; align-items: center; gap: 6px; padding: 6px 13px;
      border-radius: var(--radius-pill); font-size: 0.78rem; font-weight: 800;
      background: var(--bg-soft); color: var(--purple); border: 1px solid var(--border-subtle);
    }
    .grad-text { background: var(--grad-hero); -webkit-background-clip: text; background-clip: text; color: transparent; }
    h1 { font-size: clamp(2rem, 4.3vw, 3.3rem); line-height: 1.12; margin: 12px 0; letter-spacing: -0.03em; }
    h2 { font-size: clamp(1.5rem, 2.8vw, 2.2rem); margin: 6px 0; letter-spacing: -0.02em; }
    h3 { margin: 8px 0 6px; font-size: 1.15rem; }

    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
      border: none; border-radius: var(--radius-pill); padding: 11px 20px; font-weight: 700;
      font-size: 0.92rem; cursor: pointer; transition: transform 0.22s var(--ease), box-shadow 0.22s var(--ease);
    }
    .btn:hover { transform: translateY(-2px); box-shadow: var(--shadow-md); }
    .btn-primary { background: linear-gradient(135deg, var(--purple), var(--coral)); color: #fff; }
    .btn-teal { background: linear-gradient(135deg, var(--turquoise), var(--purple)); color: #fff; }
    .btn-peach { background: linear-gradient(135deg, var(--peach), var(--coral)); color: #fff; }
    .btn-ghost { background: var(--bg-surface); color: var(--ink-main); border: 1px solid var(--border-subtle); }
    .btn-sm { padding: 7px 14px; font-size: 0.84rem; }

    .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
    .grid-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }

    .card {
      background: var(--bg-surface); border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md); padding: 22px; box-shadow: var(--shadow-sm);
      transition: transform 0.25s var(--ease), box-shadow 0.25s var(--ease);
      position: relative; overflow: hidden;
    }
    .card:hover { transform: translateY(-4px); box-shadow: var(--shadow-md); }
    .card-purple { background: var(--grad-soft-1), var(--bg-surface); border-top: 4px solid var(--purple); }
    .card-teal { background: var(--grad-soft-2), var(--bg-surface); border-top: 4px solid var(--turquoise); }
    .card-coral { background: var(--grad-soft-3), var(--bg-surface); border-top: 4px solid var(--coral); }
    .card-peach { background: var(--grad-soft-3), var(--bg-surface); border-top: 4px solid var(--peach); }

    .manifesto-card {
      background: linear-gradient(135deg, rgba(124,77,255,0.1), rgba(0,180,182,0.1), rgba(255,107,107,0.1)), var(--bg-surface);
      border: 1px solid var(--border-subtle); border-left: 6px solid var(--turquoise);
      border-radius: var(--radius-md); padding: 22px 24px; margin: 18px 0;
    }

    /* Animasyonlu Hareket Sahnesi & Medya Kutusu */
    .anim-sign-box {
      border-radius: var(--radius-md); background: var(--grad-hero); color: #fff;
      padding: 16px; margin: 12px 0; position: relative; overflow: hidden;
    }
    .anim-ring {
      position: absolute; width: 92px; height: 92px; border: 2px solid rgba(255,255,255,0.42);
      border-radius: 50%; animation: pulseRing 2.6s infinite;
    }
    .waving-hand {
      width: 54px; height: 54px; border-radius: 18px; background: rgba(255,255,255,0.22);
      display: grid; place-items: center; animation: handWave 2.2s ease-in-out infinite;
      position: relative; z-index: 1;
    }
    .motion-pill {
      display: inline-block; margin-top: 8px; padding: 5px 11px; border-radius: var(--radius-pill);
      background: rgba(0, 0, 0, 0.25); font-size: 0.78rem; font-weight: 700; position: relative; z-index: 1;
    }
    video.sign-video {
      width: 100%; max-height: 180px; border-radius: var(--radius-sm);
      background: #0d1326; margin-top: 10px; display: block;
    }

    .warn-chip {
      display: inline-flex; align-items: center; gap: 5px; font-size: 0.75rem; font-weight: 700;
      padding: 4px 10px; border-radius: var(--radius-pill);
      background: rgba(255, 107, 107, 0.16); color: var(--coral);
    }
    .ok-chip {
      display: inline-flex; align-items: center; gap: 5px; font-size: 0.75rem; font-weight: 700;
      padding: 4px 10px; border-radius: var(--radius-pill);
      background: rgba(18, 184, 134, 0.16); color: var(--mint);
    }

    .chip-row { display: flex; flex-wrap: wrap; gap: 8px; margin: 14px 0 20px; }
    .chip {
      background: var(--bg-surface); color: var(--ink-main); border: 1px solid var(--border-subtle);
      padding: 7px 14px; border-radius: var(--radius-pill); font-size: 0.84rem; font-weight: 700;
      cursor: pointer; transition: 0.2s var(--ease);
    }
    .chip.active { background: var(--purple); color: #fff; border-color: transparent; }

    input[type="text"] {
      width: 100%; padding: 11px 14px; border-radius: var(--radius-sm);
      border: 1px solid var(--border-subtle); background: var(--bg-surface); color: var(--ink-main);
      font-family: inherit; font-size: 0.92rem;
    }

    .scene-banner {
      border-radius: var(--radius-md); padding: 22px; color: #fff;
      background: var(--grad-hero); margin-bottom: 18px;
    }
    .scene-badge-anim {
      width: 58px; height: 58px; border-radius: 18px; background: rgba(255,255,255,0.22);
      display: grid; place-items: center; flex-shrink: 0; animation: floatGentle 3.2s ease-in-out infinite;
    }
    .feedback-box {
      border-radius: var(--radius-md); padding: 18px; margin-top: 16px;
      border: 1px solid var(--border-subtle); background: var(--bg-soft);
    }

    .memory-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-top: 14px; }
    .mem-card {
      min-height: 110px; border-radius: var(--radius-sm); border: 2px solid var(--border-subtle);
      background: var(--grad-hero); color: #fff; font-weight: 800; font-size: 0.9rem;
      cursor: pointer; display: flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 4px; padding: 10px; text-align: center; transition: transform 0.25s var(--ease);
    }
    .mem-card.revealed { background: var(--bg-surface); color: var(--ink-main); border-color: var(--turquoise); }
    .mem-card.matched { background: rgba(18, 184, 134, 0.16); color: var(--ink-main); border-color: var(--mint); }

    .badge-pill {
      display: inline-flex; align-items: center; gap: 6px; padding: 7px 14px;
      border-radius: var(--radius-pill); background: var(--bg-soft); border: 1px solid var(--border-subtle);
      font-weight: 700; font-size: 0.85rem; margin: 4px;
    }

    .toast {
      position: fixed; bottom: 22px; right: 22px; z-index: 300;
      background: var(--ink-main); color: var(--bg-cream); padding: 12px 18px;
      border-radius: var(--radius-pill); font-weight: 700; font-size: 0.88rem;
      box-shadow: var(--shadow-lg); opacity: 0; transform: translateY(14px);
      pointer-events: none; transition: 0.28s var(--ease);
    }
    .toast.show { opacity: 1; transform: translateY(0); }

    footer {
      background: var(--bg-soft); border-top: 1px solid var(--border-subtle);
      padding: 28px 0; font-size: 0.86rem; color: var(--ink-muted);
    }

    @media (max-width: 980px) {
      .hero-grid, .grid-3, .grid-2 { grid-template-columns: 1fr; }
      .grid-4 { grid-template-columns: repeat(2, 1fr); }
      .menu-toggle { display: inline-flex; }
      .nav-tabs {
        display: none; position: absolute; top: 72px; left: 0; right: 0;
        background: var(--bg-surface); padding: 14px; border-bottom: 1px solid var(--border-subtle);
        box-shadow: var(--shadow-md);
      }
      .nav-tabs.open { display: flex; }
    }
    @media (max-width: 560px) {
      .grid-4, .memory-grid { grid-template-columns: 1fr 1fr; }
    }
  </style>
</head>
<body>
  <!-- Erişilebilirlik Çubuğu -->
  <div class="a11y-bar" aria-label="Erişilebilirlik ve tema ayarları">
    <div class="container a11y-inner">
      <span><strong>Seslerin Ötesinde</strong> — Her işaret bir anlam, her iletişim bir köprü.</span>
      <div class="a11y-controls">
        <button id="themeBtn" class="a11y-btn" type="button" aria-pressed="false">
          <i data-lucide="moon"></i> Gece Modu
        </button>
        <button id="contrastBtn" class="a11y-btn" type="button" aria-pressed="false">
          <i data-lucide="contrast"></i> Yüksek Kontrast
        </button>
        <button class="a11y-btn" type="button" onclick="setFontScale(-0.1)">A-</button>
        <button class="a11y-btn" type="button" onclick="setFontScale(0)">A</button>
        <button class="a11y-btn" type="button" onclick="setFontScale(0.1)">A+</button>
      </div>
    </div>
  </div>

  <!-- Üst Menü -->
  <header class="navbar">
    <div class="container nav-inner">
      <button type="button" class="brand" onclick="openPage('home')">
        <div class="brand-logo" aria-hidden="true"><i data-lucide="hand"></i></div>
        <div>
          <span class="brand-title">Seslerin Ötesinde</span>
          <span class="brand-sub">TİD &amp; Erişilebilir İletişim</span>
        </div>
      </button>

      <button id="menuBtn" class="menu-toggle" type="button" aria-expanded="false" aria-label="Menüyü aç">
        <i data-lucide="menu"></i>
      </button>

      <nav id="navTabs" class="nav-tabs" aria-label="Bölümler">
        <button type="button" class="nav-tab active" data-page="home" onclick="openPage('home')">Ana Sayfa</button>
        <button type="button" class="nav-tab" data-page="academy" onclick="openPage('academy')">TİD Akademisi</button>
        <button type="button" class="nav-tab" data-page="scenarios" onclick="openPage('scenarios')">Senaryolar</button>
        <button type="button" class="nav-tab" data-page="games" onclick="openPage('games')">Oyunlar</button>
        <button type="button" class="nav-tab" data-page="comm" onclick="openPage('comm')">İletişim</button>
        <button type="button" class="nav-tab" data-page="aware" onclick="openPage('aware')">Farkındalık</button>
        <button type="button" class="nav-tab" data-page="library" onclick="openPage('library')">Kütüphane</button>
        <button type="button" class="nav-tab" data-page="dashboard" onclick="openPage('dashboard')">Panelim</button>
        <button type="button" class="nav-tab" data-page="about" onclick="openPage('about')">Hakkımızda</button>
      </nav>

      <button type="button" class="xp-badge" onclick="openPage('dashboard')">
        <i data-lucide="sparkles"></i>
        <span id="navXp">120 Puan</span>
      </button>
    </div>
  </header>

  <main class="container">
    <!-- ==================== A. ANA SAYFA ==================== -->
    <section id="page-home" class="page-view active">
      <div class="hero-box">
        <div class="blob blob-1"></div>
        <div class="blob blob-2"></div>
        <div class="blob blob-3"></div>
        <div class="hero-grid">
          <div>
            <span class="pill-tag"><i data-lucide="sparkles"></i> Üniversite Düzeyi Erişilebilirlik &amp; TİD Platformu</span>
            <h1>Her işaret bir anlam, <span class="grad-text">her iletişim bir köprü.</span></h1>
            <p style="color:var(--ink-muted);margin-bottom:18px;">
              Türk İşaret Dili (TİD) temelli öğrenme kartları, gerçek hayat iletişim senaryoları, 8 interaktif oyun, indirilebilir PDF kaynaklar ve kişisel gelişim paneliyle erişilebilir yaşamı güçlendirelim.
            </p>
            <div style="display:flex;flex-wrap:wrap;gap:10px;">
              <button type="button" class="btn btn-primary" onclick="openPage('academy')">
                <i data-lucide="graduation-cap"></i> TİD Akademisi
              </button>
              <button type="button" class="btn btn-teal" onclick="openPage('scenarios')">
                <i data-lucide="message-circle-heart"></i> Senaryoları Başlat
              </button>
              <button type="button" class="btn btn-peach" onclick="openPage('games')">
                <i data-lucide="gamepad-2"></i> 8 Oyun Merkezi
              </button>
            </div>
          </div>

          <div class="card card-purple">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
              <span class="pill-tag"><i data-lucide="calendar-heart"></i> Günün İşareti</span>
              <span class="warn-chip"><i data-lucide="shield-alert"></i> Video Doğrulama Slotlu</span>
            </div>
            <div class="anim-sign-box" style="min-height:175px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;">
              <div class="anim-ring"></div>
              <div class="waving-hand"><i data-lucide="hand-metal" style="width:28px;height:28px;"></i></div>
              <strong style="font-size:1.25rem;margin-top:10px;position:relative;z-index:1;">ANLAMAK &amp; PAYLAŞMAK</strong>
              <span class="motion-pill">Hareket &amp; Yüz İfadesi: Açık, odaklanmış bakış + akıcı el hareketi</span>
            </div>
            <p style="font-size:0.88rem;color:var(--ink-muted);margin:0 0 12px;">
              Gerçek TİD video dosyalarını <code>assets/videos/</code> içine ekleyerek oynatıcıyı aktif hale getirebilirsin; doğrulama bekleyen hareketlerde el duruşu ve mimik kılavuzu açıkça gösterilir.
            </p>
            <button type="button" class="btn btn-primary btn-sm" style="width:100%;" onclick="addXP(15, 'Günün işareti incelendi')">
              <i data-lucide="check"></i> Günün İşaretini Kaydet (+15 Puan)
            </button>
          </div>
        </div>
      </div>

      <div class="manifesto-card">
        <div class="pill-tag" style="margin-bottom:8px;"><i data-lucide="feather"></i> Seslerin Ötesinde — Motto &amp; Çağrı</div>
        <p style="margin:0;font-size:0.98rem;">
          <strong>Her işaret bir anlam, her iletişim bir köprü.</strong> Seslerin ötesinde; yalnızca kelimelerin değil, bakışların, yüz ifadelerinin, beden dilinin ve gönülden uzanan ellerin kurduğu canlı bir dünya var. İşaret dili bir eksikliğin telafisi değil; kendi kuralları, kültürü ve şiirselliği olan yaşayan bir dildir. İletişim tek taraflı bir sesleniş değil, karşılıklı anlama ve saygı çabasıdır. Bu köprüyü kurduğumuzda eşit katılım, erişilebilirlik, eğitim ve çocuk hakları gündelik hayatın gerçek bir parçasına dönüşür.
        </p>
      </div>

      <div class="grid-4" style="margin:24px 0;">
        <div class="card card-purple">
          <div style="font-size:1.9rem;font-weight:800;color:var(--purple);">12</div>
          <strong>TİD Kategorisi</strong>
          <p style="margin:4px 0 0;font-size:0.85rem;color:var(--ink-muted);">Parmak alfabesinden sağlığa kadar.</p>
        </div>
        <div class="card card-teal">
          <div style="font-size:1.9rem;font-weight:800;color:var(--turquoise);">8</div>
          <strong>Yaşam Senaryosu</strong>
          <p style="margin:4px 0 0;font-size:0.85rem;color:var(--ink-muted);">Günlük ortamlarda etkileşimli hikâyeler.</p>
        </div>
        <div class="card card-coral">
          <div style="font-size:1.9rem;font-weight:800;color:var(--coral);">8</div>
          <strong>İnteraktif Oyun</strong>
          <p style="margin:4px 0 0;font-size:0.85rem;color:var(--ink-muted);">Puanlı testler, hafıza ve yarışmalar.</p>
        </div>
        <div class="card card-peach">
          <div id="homeXpStat" style="font-size:1.9rem;font-weight:800;color:var(--peach);">120 Puan</div>
          <strong>Güncel Puanın</strong>
          <p style="margin:4px 0 0;font-size:0.85rem;color:var(--ink-muted);">LocalStorage ile tarayıcıda kayıtlı.</p>
        </div>
      </div>
    </section>

    <!-- ==================== B. TÜRK İŞARET DİLİ AKADEMİSİ ==================== -->
    <section id="page-academy" class="page-view">
      <div class="pill-tag"><i data-lucide="graduation-cap"></i> Türk İşaret Dili (TİD) Akademisi</div>
      <h2>12 Kategorili TİD Öğrenme Alanı</h2>
      <p style="color:var(--ink-muted);max-width:860px;">
        Bu bölümde yalnızca Türk İşaret Dili (TİD) esas alınır. Gerçek video dosyalarını <code>assets/videos/</code> klasörüne koyduğunda oynatıcı doğrudan çalışır; doğrulanmamış veya video eklenmemiş kartlarda <strong>doğrulama gerektiği</strong> belirtilir ve <strong>hareket yönü + el duruşu + yüz ifadesi</strong> kılavuzu animasyonlu sahneyle sunulur.
      </p>

      <div class="grid-2" style="margin:16px 0 10px;">
        <input id="academySearch" type="text" placeholder="Kelime, kategori veya hareket açıklaması ara..." oninput="renderAcademy()" />
        <button type="button" id="favOnlyBtn" class="btn btn-ghost" onclick="toggleFavFilter()">
          <i data-lucide="heart"></i> Yalnızca Favorilerim (<span id="favCountLabel">0</span>)
        </button>
      </div>

      <div id="categoryChips" class="chip-row"></div>
      <div id="academyGrid" class="grid-3"></div>
    </section>

    <!-- ==================== C. GERÇEK HAYAT SENARYOLARI ==================== -->
    <section id="page-scenarios" class="page-view">
      <div class="pill-tag"><i data-lucide="theater"></i> Gerçek Hayat Senaryoları</div>
      <h2>8 Ortamda Etkileşimli İletişim Hikâyeleri</h2>
      <p style="color:var(--ink-muted);">Ortamı seç, durumu değerlendir; seçiminden sonra iletişim yaklaşımını, kaçınılması gerekenleri ve önerilen işaretlerin hareket/animasyon kartlarını gör.</p>

      <div id="scenarioEnvChips" class="chip-row"></div>
      <div id="scenarioStage" class="card card-teal"></div>
    </section>

    <!-- ==================== D. İNTERAKTİF OYUN MERKEZİ ==================== -->
    <section id="page-games" class="page-view">
      <div class="pill-tag"><i data-lucide="gamepad-2"></i> İnteraktif Oyun Merkezi</div>
      <h2>8 Farklı Oyunla Öğrenmeni Pekiştir</h2>
      <p style="color:var(--ink-muted);">Kartlarda ve sorularda yalnızca düz metin değil, hareket kılavuzu ve animasyonlu işaret sahneleri yer alır.</p>

      <div class="grid-4" style="margin-bottom:20px;">
        <button type="button" class="btn btn-primary btn-sm" onclick="startGame('guess')">1. Kelime Tahmin</button>
        <button type="button" class="btn btn-teal btn-sm" onclick="startGame('memory')">2. Hafıza Kartları</button>
        <button type="button" class="btn btn-peach btn-sm" onclick="startGame('find')">3. Doğru Cevabı Bul</button>
        <button type="button" class="btn btn-primary btn-sm" onclick="startGame('match')">4. Kelime Eşleştirme</button>
        <button type="button" class="btn btn-teal btn-sm" onclick="startGame('quiz')">5. Çoktan Seçmeli TİD</button>
        <button type="button" class="btn btn-peach btn-sm" onclick="startGame('timed')">6. Süreli Yarışma</button>
        <button type="button" class="btn btn-primary btn-sm" onclick="startGame('scramble')">7. Karışık Kelimeler</button>
        <button type="button" class="btn btn-teal btn-sm" onclick="startGame('daily')">8. Günün Sorusu</button>
      </div>

      <div id="gameContainer" class="card card-purple"></div>
    </section>

    <!-- ==================== E. DOĞRU İLETİŞİM REHBERİ ==================== -->
    <section id="page-comm" class="page-view">
      <div class="pill-tag"><i data-lucide="ear"></i> Doğru İletişim Rehberi</div>
      <h2>İşitme Engelli Bireylerle Saygılı, Kapsayıcı ve Bilinçli İletişim</h2>
      <p style="color:var(--ink-muted);max-width:860px;">
        İletişim yalnızca kelimeleri art arda sıralamak değildir; karşımızdaki insanın alanına, diline, kimliğine ve rahat hissedeceği iletişime alan açmaktır. Aşağıdaki ilkeler gündelik hayatta güven ve eşitlik kurmanın temel adımlarıdır.
      </p>

      <div class="grid-2" style="margin-top:18px;">
        <div class="card card-purple">
          <h3>1. Dikkat Çekmenin Uygun Yolları</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            İşiten birine seslenir gibi arkadan aniden dokunmak veya sarsmak yerine, kişinin görüş alanındayken hafifçe el sallamak, bulunduğu masaya/zemine nazikçe dokunmak ya da ortam ışığını dikkat çekici ama rahatsız etmeyen biçimde kullanmak en sağlıklı yaklaşımdır. Görüş alanına girerken aceleci ve sert hareketlerden kaçınmak güven verir.
          </p>
        </div>
        <div class="card card-teal">
          <h3>2. İletişim Tercihini Sormak</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            İşitme engelli her bireyin iletişim geçmişi, işaret dili kullanma düzeyi, dudak okuma alışkanlığı veya yazılı iletişimi tercih etme biçimi farklı olabilir. Varsayımda bulunmak yerine "Nasıl iletişim kurmayı tercih edersiniz?" diye sormak, kişinin kendi deneyimine saygı duymanın en açık göstergesidir.
          </p>
        </div>
        <div class="card card-coral">
          <h3>3. Yazılı İletişimin Kullanılması</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Yazılı not veya telefon ekranı kullanırken gereksiz karmaşık ifadeler yerine kısa, net ve anlaşılır cümleler kurmak önemlidir. Karşımızdaki kişiye yazıyı okuması ve yanıt vermesi için acele ettirmeden zaman tanımak, iletişimdeki gerilimi azaltır.
          </p>
        </div>
        <div class="card card-peach">
          <h3>4. İşaret Dili Tercümanının Rolü</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Ortama bir işaret dili tercümanı eşlik ediyorsa muhatabınız yine işitme engelli bireydir. Tercümana dönüp "Ona söyle ki..." demek yerine doğrudan karşınızdaki kişinin gözlerinin içine bakarak konuşmak, tercümanın yalnızca iletişim köprüsü olarak görev yapmasını sağlar.
          </p>
        </div>
        <div class="card card-purple">
          <h3>5. Yüz İfadeleri ve Beden Dilinin Önemi</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Türk İşaret Dili'nde yüz ifadeleri, kaş duruşu ve baş/beden hareketleri yalnızca süs değil, cümlenin anlamını ve duygu tonunu taşıyan dilbilgisel ve ifade edici unsurlardır. Bu nedenle konuşurken yüzünüzün görünür olması, gölgeli veya karanlık ortamlardan kaçınılması çok önemlidir.
          </p>
        </div>
        <div class="card card-teal">
          <h3>6. Yaygın İletişim Hataları ve Toplumsal Erişilebilirlik</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Yüksek sesle bağırmak, ağzı abartılı açarak hecelemek veya iletişim kurmaktan çekinip geçiştirmek sık yapılan hatalardandır. Toplumsal erişilebilirlik ise yalnızca bireysel nezaketle sınırlı kalmaz; okullarda, hastanelerde, belediyelerde ve kamusal duyurularda görsel/altyazılı ve işaret dili erişiminin kalıcı hale gelmesiyle güçlenir.
          </p>
        </div>
      </div>
    </section>

    <!-- ==================== F. FARKINDALIK MERKEZİ ==================== -->
    <section id="page-aware" class="page-view">
      <div class="pill-tag"><i data-lucide="heart-handshake"></i> Farkındalık &amp; Haklar Merkezi</div>
      <h2>Erişilebilirlik, Eşit Katılım, Çocuk &amp; Eğitim Hakları</h2>
      <p style="color:var(--ink-muted);max-width:860px;">
        Farkındalık, yalnızca bir gün hatırlanan sembolik mesajlar değil; hak temelli bir bakış açısıyla yaşamın her alanını herkes için açık ve adil kılma sorumluluğudur.
      </p>

      <div class="grid-2" style="margin-top:18px;">
        <div class="card card-purple">
          <h3>Erişilebilirlik ve Eşit Katılım</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Bir bireyin toplumsal yaşama katılımını sınırlayan çoğu engel, tek başına bedensel özelliklerden değil; bilgiye, mekâna, eğitime ve iletişime erişememekten kaynaklanır. Erişilebilirlik sağlandığında işitme engelli bireyler yalnızca "yardım alan" konumunda değil; üreten, karar alan, paylaşan ve eşit yurttaş olarak toplumun tam merkezinde yer alır.
          </p>
        </div>
        <div class="card card-coral">
          <h3>Çocuk Hakları ve Eğitim Hakkı</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Her çocuğun oyun oynama, kendini ifade etme, sevgi ve güven içinde büyüme ile nitelikli eğitime erişme hakkı vardır. İşitme engelli çocuklar için erken dönemde başlayan dil desteği, anlaşılır sınıf ortamı ve kapsayıcı yaklaşım; çocuğun özgüvenini, öğrenme sevincini ve akran ilişkilerini doğrudan besler.
          </p>
        </div>
        <div class="card card-teal">
          <h3>Sosyal Hizmet ve Toplumsal Destek</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Sosyal hizmet yaklaşımı, insanı çevresiyle birlikte değerlendirir; aile içi iletişimi güçlendiren, okullar ve kamu kurumları arasında köprü kuran, ayrımcılığı görünür kılıp hak temelli çözümler üreten bütüncül bir bakış sunar. Toplumsal dayanışma güçlendiğinde hiçbir birey ve hiçbir aile kendini yalnız hissetmez.
          </p>
        </div>
        <div class="card card-peach">
          <h3>İşaret Dilinin Kültürel ve Toplumsal Önemi</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Türk İşaret Dili, kendi söz varlığı, mekânsal anlatımı, mizahı ve kültürel belleğiyle yaşayan zengin bir dildir. İşiten bireylerin temel işaret dilini öğrenmeye ve doğru iletişim kurmaya istekli olması, toplumdaki görünmez duvarları incelten en insani adımlardan biridir.
          </p>
        </div>
      </div>
    </section>

    <!-- ==================== G. DİJİTAL KÜTÜPHANE (GERÇEK PDF) ==================== -->
    <section id="page-library" class="page-view">
      <div class="pill-tag"><i data-lucide="file-down"></i> Dijital Kütüphane</div>
      <h2>İndirilebilir PDF Kaynaklar (jsPDF)</h2>
      <p style="color:var(--ink-muted);">6 kaynağın tamamını tarayıcı üzerinden anında PDF olarak indirebilirsin.</p>

      <div class="grid-3" style="margin-top:18px;">
        <div class="card card-purple">
          <h3>TİD Başlangıç Rehberi</h3>
          <p style="color:var(--ink-muted);font-size:0.9rem;">Temel kavramlar, doğrulama ilkeleri ve başlangıç çalışma notları.</p>
          <button type="button" class="btn btn-primary btn-sm" onclick="downloadPdfGuide('TID Baslangic Rehberi', 'Seslerin Otesinde platformu icin Turk Isaret Dili (TID) baslangic rehberi. Iletisimde saygi, goz temasi ve dogrulanmis kaynak esastir.')">
            <i data-lucide="download"></i> PDF İndir
          </button>
        </div>
        <div class="card card-teal">
          <h3>Günlük İletişim Rehberi</h3>
          <p style="color:var(--ink-muted);font-size:0.9rem;">Dikkat çekme, tercih sorma ve yazılı iletişim önerileri.</p>
          <button type="button" class="btn btn-teal btn-sm" onclick="downloadPdfGuide('Gunluk Iletisim Rehberi', 'Isitme engelli bireylerle gunluk yasamda saygili iletisim ilkeleri: once dikkat cekme, iletisim tercihini sorma ve acik ifade.')">
            <i data-lucide="download"></i> PDF İndir
          </button>
        </div>
        <div class="card card-coral">
          <h3>İşaret Dili Çalışma Sayfaları</h3>
          <p style="color:var(--ink-muted);font-size:0.9rem;">Haftalık pratik planı ve kişisel çalışma notları sayfası.</p>
          <button type="button" class="btn btn-peach btn-sm" onclick="downloadPdfGuide('Isaret Dili Calisma Sayfalari', 'Haftalik calisma plani: 1) Kategori secimi 2) Kaynak kontrolu 3) Gunluk pratik tekrari.')">
            <i data-lucide="download"></i> PDF İndir
          </button>
        </div>
        <div class="card card-peach">
          <h3>Günlük Yaşam Senaryoları PDF'i</h3>
          <p style="color:var(--ink-muted);font-size:0.9rem;">8 günlük yaşam ortamının özet iletişim notları.</p>
          <button type="button" class="btn btn-primary btn-sm" onclick="downloadPdfGuide('Gunluk Yasam Senaryolari', 'Manav, restoran, hastane, okul, toplu tasima, belediye, alisveris merkezi ve banka ortamlarinda kapsayici iletisim ozeti.')">
            <i data-lucide="download"></i> PDF İndir
          </button>
        </div>
        <div class="card card-purple">
          <h3>Mini Test Kitapçığı</h3>
          <p style="color:var(--ink-muted);font-size:0.9rem;">Öz değerlendirme soruları ve farkındalık kontrol listesi.</p>
          <button type="button" class="btn btn-teal btn-sm" onclick="downloadPdfGuide('Mini Test Kitapcigi', 'Kendi kendini degerlendirme notlari: Iletisimde empatici yaklasim, tercuman kullanimi ve erisilebilirlik sorulari.')">
            <i data-lucide="download"></i> PDF İndir
          </button>
        </div>
        <div class="card card-teal">
          <h3>Farkındalık Rehberi</h3>
          <p style="color:var(--ink-muted);font-size:0.9rem;">Erişilebilirlik, eşit katılım, çocuk ve eğitim hakları özeti.</p>
          <button type="button" class="btn btn-peach btn-sm" onclick="downloadPdfGuide('Farkindalik Rehberi', 'Erisilebilirlik, esit katilim, cocuk haklari, egitim hakki ve sosyal hizmet perspektifi ozet dokumani.')">
            <i data-lucide="download"></i> PDF İndir
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== H & I. KİŞİSEL GELİŞİM PANELİ & BAŞARI BELGESİ ==================== -->
    <section id="page-dashboard" class="page-view">
      <div class="pill-tag"><i data-lucide="layout-dashboard"></i> Kişisel Gelişim Paneli &amp; Başarı Belgesi</div>
      <h2>Öğrenme Yolculuğun ve Kişisel Belgen</h2>

      <div class="card card-purple" style="margin:16px 0 20px;">
        <div class="grid-2" style="align-items:end;">
          <div>
            <label for="userNameInput" style="display:block;font-weight:700;margin-bottom:6px;">Adın ve Soyadın (Panel ve Başarı Belgesi İçin)</label>
            <input id="userNameInput" type="text" placeholder="Adını ve soyadını yaz..." />
          </div>
          <div style="display:flex;gap:10px;flex-wrap:wrap;">
            <button type="button" class="btn btn-primary" onclick="saveProfileName()">
              <i data-lucide="save"></i> Adı Kaydet
            </button>
            <button type="button" class="btn btn-teal" onclick="downloadCertificatePdf()">
              <i data-lucide="award"></i> Başarı Belgesi İndir (PDF)
            </button>
          </div>
        </div>
        <p style="margin:10px 0 0;font-size:0.82rem;color:var(--ink-muted);">
          Not: Bu belge platform içi etkinlik katılım/gelişim belgesidir; resmî eğitim sertifikası yerine geçmez.
        </p>
      </div>

      <div class="grid-4" style="margin-bottom:20px;">
        <div class="card card-purple"><strong id="dashWords">0</strong><div style="font-size:0.85rem;color:var(--ink-muted);">Öğrenilen Kelime</div></div>
        <div class="card card-teal"><strong id="dashGames">0</strong><div style="font-size:0.85rem;color:var(--ink-muted);">Tamamlanan Oyun/Test</div></div>
        <div class="card card-coral"><strong id="dashXp">0</strong><div style="font-size:0.85rem;color:var(--ink-muted);">Toplam Puan</div></div>
        <div class="card card-peach"><strong id="dashScenarios">0</strong><div style="font-size:0.85rem;color:var(--ink-muted);">Tamamlanan Senaryo</div></div>
      </div>

      <div class="grid-2">
        <div class="card card-teal">
          <h3>Haftalık Aktivite Grafiği</h3>
          <canvas id="progressChart" height="170"></canvas>
        </div>
        <div class="card card-purple">
          <h3>Kazanılan Rozetler ve Favoriler</h3>
          <div id="badgesList" style="margin-bottom:14px;"></div>
          <div style="font-weight:700;font-size:0.9rem;margin-bottom:6px;">Favori Kelimeler:</div>
          <div id="favsList" style="font-size:0.88rem;color:var(--ink-muted);">Henüz favori kelime yok.</div>
        </div>
      </div>
    </section>

    <!-- ==================== J. HAKKIMIZDA & KAYNAKÇA ==================== -->
    <section id="page-about" class="page-view">
      <div class="pill-tag"><i data-lucide="info"></i> Hakkımızda &amp; Kaynakça</div>
      <h2>Proje Vizyonu, Kişisel Tanıtım ve Güvenilir Kaynaklar</h2>
      <div class="grid-2" style="margin-top:16px;">
        <div class="card card-purple">
          <h3>Sosyal Hizmet ve Erişilebilir İletişim Vizyonu</h3>
          <p style="color:var(--ink-muted);font-size:0.93rem;">
            Ben bir <strong>Sosyal Hizmet lisans öğrencisi</strong> olarak, insan hakları, eşit katılım ve kapsayıcı toplum ilkelerinin gündelik yaşamda karşılık bulmasını önemsiyorum. <strong>Türk İşaret Dili (TİD)</strong> öğrenmeye devam ederken bu platformu; işiten ve işitme engelli bireyler arasında empati, doğru bilgi ve saygı temelli bir köprü kurmaya katkı sunmak amacıyla geliştirdim.
          </p>
        </div>
        <div class="card card-teal">
          <h3>Kaynakça ve Doğrulama Notları</h3>
          <ul style="margin:0;padding-left:18px;color:var(--ink-muted);font-size:0.9rem;">
            <li>Aile ve Sosyal Hizmetler Bakanlığı — Türk İşaret Dili (TİD) kaynakları ve engelli hakları mevzuatı.</li>
            <li>Millî Eğitim Bakanlığı (MEB) — Türk İşaret Dili öğretim materyalleri ve sözlük referansları.</li>
            <li>Türk Dil Kurumu (TDK) — Türk İşaret Dili Sözlüğü.</li>
            <li>BM Engelli Hakları Sözleşmesi (CRPD) &amp; BM Çocuk Haklarına Dair Sözleşme (CRC) — Erişilebilirlik ve eğitim hakkı ilkeleri.</li>
          </ul>
        </div>
      </div>
    </section>
  </main>

  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <footer>
    <div class="container" style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:12px;">
      <span><strong>Seslerin Ötesinde</strong> — Her işaret bir anlam, her iletişim bir köprü.</span>
      <span>GitHub Pages Uyumlu Statik Platform • Yerel Kayıt (LocalStorage)</span>
    </div>
  </footer>

  <script>
    const CATEGORIES = [
      "Tümü", "Parmak Alfabesi", "Sayılar", "Selamlaşma", "Aile Bireyleri",
      "Hayvanlar", "Yiyecek ve İçecekler", "Okul ve Eğitim", "Meslekler",
      "Günlük Yaşam", "Zaman İfadeleri", "Duygular", "Sağlık ve Hastane"
    ];

    const SIGNS = [
      { id: 1, word: "Merhaba", cat: "Selamlaşma", motion: "Açık el ile samimi selamlama hareketi + gülümseyen, açık yüz ifadesi", video: "assets/videos/merhaba.mp4", desc: "Karşılama ve selamlaşmada kullanılan temel TİD ifadesi.", source: "TDK / MEB TİD Sözlüğü", verified: true },
      { id: 2, word: "Teşekkür ederim", cat: "Selamlaşma", motion: "Parmaklar bir arada çene/ağız bölgesinden öne doğru nazik açılım + sıcak ifade", video: "assets/videos/tesekkur.mp4", desc: "Minnet ve nezaket bildiren temel günlük ifade.", source: "TDK / MEB TİD Sözlüğü", verified: true },
      { id: 3, word: "Anne", cat: "Aile Bireyleri", motion: "El/parmak konumunun çene-yanak hattında yumuşak teması + sakin ifade", video: "assets/videos/anne.mp4", desc: "Aile bireyleri kategorisinde temel akrabalık işareti.", source: "TİD Sözlük Kaynağı", verified: true },
      { id: 4, word: "Baba", cat: "Aile Bireyleri", motion: "Yüz bölgesinde belirgin ve dengeli el konumu + doğal ifade", video: "assets/videos/baba.mp4", desc: "Aile bireyleri kategorisinde temel akrabalık işareti.", source: "TİD Sözlük Kaynağı", verified: true },
      { id: 5, word: "A harfi (Parmak Alfabesi)", cat: "Parmak Alfabesi", motion: "Parmakların kapalı, başparmağın yan konumda net tutuşu", video: "assets/videos/harf-a.mp4", desc: "Türk alfabesine özgü parmak alfabesi harf çalışması.", source: "MEB TİD Parmak Alfabesi", verified: true },
      { id: 6, word: "1 - 5 Sayıları", cat: "Sayılar", motion: "Başparmak ve parmakların sırayla açılımı; bağlama göre sayı formu korunur", video: "assets/videos/sayilar-1-5.mp4", desc: "Temel sayma ifadeleri.", source: "TİD Temel Sayılar", verified: true },
      { id: 7, word: "Kedi", cat: "Hayvanlar", motion: "Bıyık/yanak bölgesine yönelik hafif hareket (Doğrulama & video eklenecek)", video: "", desc: "Günlük konuşmalarda sık geçen hayvan isimlerinden biri.", source: "Doğrulama / Video Eklenecek", verified: false },
      { id: 8, word: "Su", cat: "Yiyecek ve İçecekler", motion: "İçme/sıvı ifadesine eşlik eden net el hareketi", video: "assets/videos/su.mp4", desc: "Temel ihtiyaç ve ikram ifadelerinde kullanılan kelime.", source: "TİD Temel Sözlük", verified: true },
      { id: 9, word: "Okul / Öğrenmek", cat: "Okul ve Eğitim", motion: "Öğrenme/bilgi alma hareketi (Doğrulama & video eklenecek)", video: "", desc: "Eğitim ve öğrenme süreçlerine dair temel kavram.", source: "Doğrulama / Video Eklenecek", verified: false },
      { id: 10, word: "Öğretmen / Sosyal Hizmet", cat: "Meslekler", motion: "Kurumsal video doğrulaması için alan ayrılmıştır", video: "", desc: "Meslekler kategorisi; doğrulama ve video eklendiğinde güncellenecektir.", source: "Doğrulama / Video Eklenecek", verified: false },
      { id: 11, word: "Yardım / Anlamak", cat: "Günlük Yaşam", motion: "Destek ve anlama ifadesine eşlik eden açık beden ve yüz yönelimi", video: "assets/videos/yardim.mp4", desc: "Günlük iletişimde destek isteme ve anlama ifadesi.", source: "TİD Günlük İletişim", verified: true },
      { id: 12, word: "Bugün / Yarın", cat: "Zaman İfadeleri", motion: "Zaman zarfı yönelimi (Doğrulama & video eklenecek)", video: "", desc: "Zaman ifadelerinde yüz ve beden yönelimi önemlidir.", source: "Doğrulama / Video Eklenecek", verified: false },
      { id: 13, word: "Mutlu / Heyecanlı", cat: "Duygular", motion: "Canlı duygu ifadesi + duyguya uygun yüz ve kaş hareketi", video: "assets/videos/mutlu.mp4", desc: "Duygu ifadelerinde yüz ifadesi anlamı belirginleştirir.", source: "TİD Duygular", verified: true },
      { id: 14, word: "Hastane / Doktor", cat: "Sağlık ve Hastane", motion: "Sağlık bağlamı doğrulaması için alan ayrılmıştır", video: "", desc: "Sağlık hizmetlerinde erişilebilir iletişim için kritik kavramlar.", source: "Doğrulama / Video Eklenecek", verified: false }
    ];

    const SCENARIOS = {
      "Restoran": {
        icon: "utensils",
        story: "Bir restorandasın. İşitme engelli bir müşteri masaya oturdu ve menüdeki seçeneklerle ilgili soru sormak istiyor.",
        options: [
          { text: "Göz teması kurup gülümseyerek, istersen menüyü gösterip yazılı ya da işaret dili tercihini nazikçe sormak", ok: true, why: "Saygılı ve kapsayıcıdır; kişinin kendi iletişim tercihine alan tanır.", avoid: "Arkanı dönüp uzaklaşmak veya sabırsız tavır takınmak.", signs: ["Merhaba", "Yardım / Anlamak", "Teşekkür ederim"] },
          { text: "Yüksek sesle ve çok yavaş konuşarak kelimeleri abartmak", ok: false, why: "Sesin yüksekliği işitme engelini gidermez; dudak okuma herkes için tek başına yeterli değildir.", avoid: "Bağırarak konuşmak.", signs: ["Yardım / Anlamak"] },
          { text: "Hiç yaklaşmadan başını sallayıp geçiştirmek", ok: false, why: "İletişimden kaçınmak dışlanma hissi yaratır.", avoid: "Görmezden gelmek.", signs: ["Merhaba"] }
        ]
      },
      "Manav": {
        icon: "shopping-basket",
        story: "Manavda meyve seçen bir kişi tartı ve fiyat bilgisi hakkında net bilgi almak istiyor.",
        options: [
          { text: "Etiket/fiyatı net göstermek, gerekirse kısa yazılı not kullanmak ve sabırla eşlik etmek", ok: true, why: "Somut bilgi ve yazılı destek günlük alışverişi kolaylaştırır.", avoid: "Etiketi gizlemek veya acele ettirmek.", signs: ["Teşekkür ederim", "Yardım / Anlamak"] },
          { text: "Omuz silkip poşeti uzatmak", ok: false, why: "Bilgi paylaşımı yapılmadan süreç tamamlanmış olur.", avoid: "Açıklamasız geçiştirmek.", signs: ["Yardım / Anlamak"] }
        ]
      },
      "Hastane": {
        icon: "stethoscope",
        story: "Hastanede muayene sırası bekleyen bir kişi, doktorun veya danışmanın ne söylediğini tam anlayamadığını belirtiyor.",
        options: [
          { text: "Sağlık hakkı ve mahremiyeti gözeterek yazılı bilgilendirme, net yönlendirme veya varsa tercüman desteği talep etmek", ok: true, why: "Sağlıkta doğru anlama hayati ve hak temelli bir gerekliliktir.", avoid: "Tıbbi bilgileri eksik veya özensiz aktarmak.", signs: ["Hastane / Doktor", "Yardım / Anlamak"] },
          { text: "Refakatçiye sormadan geçiştirmek", ok: false, why: "Bilgi doğrudan danışan/hastaya anlaşılır biçimde sunulmalıdır.", avoid: "Kişiyi sürecin dışında bırakmak.", signs: ["Yardım / Anlamak"] }
        ]
      },
      "Okul": {
        icon: "school",
        story: "Üniversite kampüsünde grup çalışması sırasında bir arkadaşın, sunum akışının görsel notlarını paylaşmanı rica ediyor.",
        options: [
          { text: "Sunum özetini ve önemli noktaları yazılı/görsel olarak paylaşmak ve konuşurken yüzünü dönmek", ok: true, why: "Eğitimde eşit katılım ve ekip içi dayanışmayı güçlendirir.", avoid: "Notları paylaşmamak veya sırtın dönük konuşmak.", signs: ["Okul / Öğrenmek", "Teşekkür ederim"] },
          { text: "Derse geçince anlatırım deyip unutmamak için not almamak", ok: false, why: "Erişilebilirlik ertelemeye değil düzenli paylaşmaya dayanır.", avoid: "Söz verip paylaşmamak.", signs: ["Yardım / Anlamak"] }
        ]
      },
      "Toplu Taşıma": {
        icon: "bus",
        story: "Metro veya otobüste bir yolcu hangi yöne giden aracın geldiğini soruyor.",
        options: [
          { text: "Güzergâh ekranını/haritasını işaret ederek ve kısa net ifadelerle yönü göstermek", ok: true, why: "Görsel yönlendirme ve sade iletişim hızlı ve saygılı bir çözümdür.", avoid: "Kalabalıkta itmek veya karışık tarif vermek.", signs: ["Bugün / Yarın", "Teşekkür ederim"] },
          { text: "Kapı kapanırken eliyle 'bilmiyorum' işareti yapıp koşmak", ok: false, why: "Kısa bir yönlendirme bile büyük kolaylık sağlayabilir.", avoid: "İlgisiz kalmak.", signs: ["Yardım / Anlamak"] }
        ]
      },
      "Belediye": {
        icon: "building-2",
        story: "Belediye danışma masasında başvuru adımları hakkında bilgi almak isteyen bir vatandaş var.",
        options: [
          { text: "Adım adım yazılı kontrol listesi sunmak ve iletişim tercihini sormak", ok: true, why: "Kurumsal hizmetlerde açık bilgi erişilebilirliği artırır.", avoid: "Kafa karıştırıcı bürokratik dille geçiştirmek.", signs: ["Yardım / Anlamak"] },
          { text: "Sadece broşür uzatıp soruyu dinlememek", ok: false, why: "Kişinin özel sorusuna yanıt verilmemiş olur.", avoid: "Dinlemeden materyal vermek.", signs: ["Merhaba"] }
        ]
      },
      "Alışveriş Merkezi": {
        icon: "store",
        story: "AVM'de beden değişimi yapmak isteyen bir müşteri değişim süresini soruyor.",
        options: [
          { text: "Fiş/değişim kuralını açık ve kısa cümlelerle veya yazılı olarak belirtmek", ok: true, why: "Netlik yanlış anlamaları önler ve güven oluşturur.", avoid: "Kuralı eksik söylemek.", signs: ["Teşekkür ederim"] },
          { text: "Kasiyere dönüp göz devirmek", ok: false, why: "Saygısız beden dili iletişimi zedeler.", avoid: "Sabırsız mimikler.", signs: ["Mutlu / Heyecanlı"] }
        ]
      },
      "Banka": {
        icon: "landmark",
        story: "Banka şubesinde sıra numarası ve işlem adımı konusunda destek gereken bir kişi bulunuyor.",
        options: [
          { text: "Mahremiyete dikkat ederek sade, yazılı ve saygılı biçimde adım adım bilgi vermek", ok: true, why: "Finansal işlemlerde netlik ve mahremiyet birlikte korunmalıdır.", avoid: "Kalabalık içinde yüksek sesle özel bilgi paylaşmak.", signs: ["Yardım / Anlamak", "Teşekkür ederim"] },
          { text: "Kısa not yazmadan karmaşık terimler kullanmak", ok: false, why: "Teknik terimler anlaşılmasını zorlaştırır.", avoid: "Anlaşılmaz kısaltmalar.", signs: ["Yardım / Anlamak"] }
        ]
      }
    };

    const STORE_KEY = "seslerinOtesindeV2_v1";
    const defaultData = {
      userName: "Gülşah Sevil",
      xp: 120,
      learned: ["Merhaba", "Teşekkür ederim"],
      favorites: ["Merhaba"],
      scenariosDone: [],
      gamesDone: [],
      theme: "light",
      contrast: false,
      fontScale: 1,
      badges: ["İlk Adım"],
      weekly: { Pzt: 20, Sal: 30, Çar: 25, Per: 40, Cum: 35, Cmt: 55, Paz: 30 }
    };

    let state = loadData();
    function loadData() {
      try {
        const raw = localStorage.getItem(STORE_KEY);
        return raw ? { ...structuredClone(defaultData), ...JSON.parse(raw) } : structuredClone(defaultData);
      } catch {
        return structuredClone(defaultData);
      }
    }

    function saveData() {
      localStorage.setItem(STORE_KEY, JSON.stringify(state));
      refreshAllUI();
    }

    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(window.__t);
      window.__t = setTimeout(() => el.classList.remove("show"), 3000);
    }

    function addXP(pts, label = "Etkinlik") {
      state.xp = (state.xp || 0) + pts;
      const days = ["Paz", "Pzt", "Sal", "Çar", "Per", "Cum", "Cmt"];
      const d = days[new Date().getDay()];
      state.weekly[d] = (state.weekly[d] || 0) + pts;
      if (state.xp >= 200 && !state.badges.includes("Köprü Kurucu")) {
        state.badges.push("Köprü Kurucu");
        showToast("Yeni rozet kazandın: Köprü Kurucu!");
      }
      if (state.learned.length >= 6 && !state.badges.includes("TİD Kaşifi")) {
        state.badges.push("TİD Kaşifi");
        showToast("Yeni rozet kazandın: TİD Kaşifi!");
      }
      saveData();
      showToast(`+${pts} Puan — ${label}`);
    }

    function openPage(pageId) {
      document.querySelectorAll(".page-view").forEach(p => p.classList.remove("active"));
      document.getElementById(`page-${pageId}`)?.classList.add("active");
      document.querySelectorAll(".nav-tab").forEach(t => t.classList.toggle("active", t.dataset.page === pageId));
      document.getElementById("navTabs")?.classList.remove("open");
      window.scrollTo({ top: 0, behavior: "smooth" });
      if (pageId === "dashboard") renderChart();
      if (window.lucide) window.lucide.createIcons();
    }

    function setFontScale(delta) {
      state.fontScale = delta === 0 ? 1 : Math.min(1.25, Math.max(0.9, Number(((state.fontScale || 1) + delta).toFixed(2))));
      saveData();
    }

    /* ================= AKADEMİ ================= */
    let activeCat = "Tümü";
    let favOnly = false;

    function renderChips() {
      const wrap = document.getElementById("categoryChips");
      wrap.innerHTML = CATEGORIES.map(c =>
        `<button type="button" class="chip ${activeCat === c ? "active" : ""}" onclick="selectCat('${c.replace(/'/g, "\\'")}')">${c}</button>`
      ).join("");
    }

    function selectCat(c) { activeCat = c; renderChips(); renderAcademy(); }
    function toggleFavFilter() { favOnly = !favOnly; document.getElementById("favOnlyBtn").classList.toggle("btn-primary", favOnly); renderAcademy(); }

    function toggleFav(word) {
      const idx = state.favorites.indexOf(word);
      if (idx >= 0) state.favorites.splice(idx, 1);
      else { state.favorites.push(word); addXP(5, `Favori: ${word}`); }
      saveData();
      renderAcademy();
    }

    function markLearned(word) {
      if (!state.learned.includes(word)) {
        state.learned.push(word);
        addXP(15, `Öğrenildi: ${word}`);
      } else {
        addXP(5, `Tekrar edildi: ${word}`);
      }
      renderAcademy();
    }

    function renderAcademy() {
      const q = (document.getElementById("academySearch")?.value || "").toLowerCase().trim();
      const list = SIGNS.filter(s => {
        const catOk = activeCat === "Tümü" || s.cat === activeCat;
        const favOk = !favOnly || state.favorites.includes(s.word);
        const qOk = !q || s.word.toLowerCase().includes(q) || s.cat.toLowerCase().includes(q) || s.desc.toLowerCase().includes(q) || s.motion.toLowerCase().includes(q);
        return catOk && favOk && qOk;
      });

      const grid = document.getElementById("academyGrid");
      grid.innerHTML = list.map(s => {
        const isFav = state.favorites.includes(s.word);
        const isLearned = state.learned.includes(s.word);
        return `
          <div class="card ${s.verified ? "card-teal" : "card-coral"}">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:6px;">
              <span class="pill-tag">${s.cat}</span>
              <span class="${s.verified ? "ok-chip" : "warn-chip"}">
                ${s.verified ? "Kaynak Notlu" : "Doğrulama Gerekli"}
              </span>
            </div>
            <h3>${s.word}</h3>

            <div class="anim-sign-box">
              <div style="display:flex;align-items:center;gap:12px;">
                <div class="waving-hand"><i data-lucide="hand-metal"></i></div>
                <div>
                  <div style="font-size:0.78rem;font-weight:800;opacity:0.9;">HAREKET &amp; MİMİK KILAVUZU</div>
                  <div style="font-size:0.86rem;font-weight:600;">${s.motion}</div>
                </div>
              </div>
              <video class="sign-video" controls preload="metadata" src="${s.video || ""}">
                Tarayıcınız video oynatmayı desteklemiyor.
              </video>
              <div style="font-size:0.74rem;opacity:0.9;margin-top:6px;">
                ${s.video ? `Video yolu: ${s.video} (dosya yüklenince oynatılır)` : "Henüz video eklenmedi — doğrulama sonrası eklenebilir"}
              </div>
            </div>

            <p style="font-size:0.88rem;color:var(--ink-muted);margin:0 0 8px;">${s.desc}</p>
            <div style="font-size:0.78rem;color:var(--ink-muted);margin-bottom:12px;"><strong>Kaynak:</strong> ${s.source}</div>
            <div style="display:flex;gap:8px;flex-wrap:wrap;">
              <button type="button" class="btn btn-primary btn-sm" onclick="markLearned('${s.word.replace(/'/g, "\\'")}')">
                ${isLearned ? "✓ Öğrenildi" : "+ Öğrendim"}
              </button>
              <button type="button" class="btn btn-ghost btn-sm" onclick="toggleFav('${s.word.replace(/'/g, "\\'")}')">
                ${isFav ? "♥ Favoride" : "♡ Favori"}
              </button>
            </div>
          </div>
        `;
      }).join("") || `<p>Arama kriterine uygun kart bulunamadı.</p>`;
      if (window.lucide) window.lucide.createIcons();
    }

    /* ================= SENARYOLAR ================= */
    const ENV_NAMES = Object.keys(SCENARIOS);
    let currentEnv = ENV_NAMES[0];

    function renderScenarioChips() {
      document.getElementById("scenarioEnvChips").innerHTML = ENV_NAMES.map(env =>
        `<button type="button" class="chip ${currentEnv === env ? "active" : ""}" onclick="selectEnv('${env}')">${env}</button>`
      ).join("");
    }

    function selectEnv(env) { currentEnv = env; renderScenarioChips(); renderScenarioStage(); }

    function renderScenarioStage() {
      const sc = SCENARIOS[currentEnv];
      document.getElementById("scenarioStage").innerHTML = `
        <div class="scene-banner">
          <div style="display:flex;align-items:center;gap:14px;">
            <div class="scene-badge-anim"><i data-lucide="${sc.icon}"></i></div>
            <div>
              <div style="font-size:0.8rem;opacity:0.92;font-weight:800;">CANLI SAHNE • ORTAM: ${currentEnv.toUpperCase()}</div>
              <h3 style="color:#fff;margin:2px 0 0;">${sc.story}</h3>
            </div>
          </div>
        </div>
        <div style="display:grid;gap:10px;">
          ${sc.options.map((op, i) =>
            `<button type="button" class="btn btn-ghost" style="justify-content:flex-start;text-align:left;border-radius:14px;" onclick="chooseScenarioOption(${i})">
              <strong>${i + 1}.</strong> ${op.text}
            </button>`
          ).join("")}
        </div>
        <div id="scenarioFeedback"></div>
      `;
      if (window.lucide) window.lucide.createIcons();
    }

    function chooseScenarioOption(idx) {
      const op = SCENARIOS[currentEnv].options[idx];
      if (!state.scenariosDone.includes(currentEnv)) state.scenariosDone.push(currentEnv);
      addXP(op.ok ? 25 : 10, `Senaryo (${currentEnv})`);

      const signCardsHtml = op.signs.map(w => {
        const found = SIGNS.find(x => x.word === w);
        return `
          <div class="anim-sign-box" style="margin:0;padding:12px;">
            <div style="display:flex;align-items:center;gap:10px;">
              <div class="waving-hand" style="width:40px;height:40px;"><i data-lucide="hand"></i></div>
              <div>
                <strong style="font-size:0.95rem;">${w}</strong>
                <div style="font-size:0.78rem;opacity:0.92;">${found ? found.motion : "Doğrulama & hareket kılavuzu eklenecek"}</div>
              </div>
            </div>
          </div>
        `;
      }).join("");

      document.getElementById("scenarioFeedback").innerHTML = `
        <div class="feedback-box">
          <div class="${op.ok ? "ok-chip" : "warn-chip"}" style="margin-bottom:8px;">
            ${op.ok ? "✓ Empatik ve Uygun Yaklaşım" : "! İletişimi Geliştirebiliriz"}
          </div>
          <p style="margin:0 0 6px;"><strong>Sonuç ve Yaklaşım:</strong> ${op.why}</p>
          <p style="margin:0 0 12px;"><strong>Kaçınılması Gereken:</strong> ${op.avoid}</p>
          <div style="font-weight:800;font-size:0.88rem;margin-bottom:8px;">Önerilen İfadelerin Animasyonlu Hareket Kartları:</div>
          <div class="grid-3">${signCardsHtml}</div>
        </div>
      `;
      if (window.lucide) window.lucide.createIcons();
    }

    /* ================= 8 OYUN MERKEZİ ================= */
    let timedTimer = null;

    function startGame(type) {
      clearInterval(timedTimer);
      const box = document.getElementById("gameContainer");
      if (!state.gamesDone.includes(type)) { state.gamesDone.push(type); saveData(); }

      if (type === "guess" || type === "find" || type === "quiz" || type === "daily") {
        const titles = {
          guess: "1. Kelime Tahmin Oyunu",
          find: "3. Doğru Cevabı Bul",
          quiz: "5. Çoktan Seçmeli TİD & Hareket Testi",
          daily: "8. Günün Sorusu"
        };
        const qItem = SIGNS[Math.floor(Math.random() * SIGNS.length)];
        const choices = [qItem, ...SIGNS.filter(x => x.id !== qItem.id).sort(() => 0.5 - Math.random()).slice(0, 2)].sort(() => 0.5 - Math.random());
        box.innerHTML = `
          <h3>${titles[type]}</h3>
          <div class="anim-sign-box">
            <div style="display:flex;align-items:center;gap:12px;">
              <div class="waving-hand"><i data-lucide="sparkles"></i></div>
              <div>
                <div style="font-size:0.78rem;font-weight:800;">HAREKET &amp; ANLAM İPUCU</div>
                <div style="font-size:0.92rem;font-weight:700;">${qItem.motion}</div>
                <div style="font-size:0.82rem;opacity:0.92;">${qItem.desc}</div>
              </div>
            </div>
          </div>
          <div class="grid-3" style="margin-top:12px;">
            ${choices.map(c => `
              <button type="button" class="btn btn-ghost" style="flex-direction:column;padding:14px;border-radius:16px;" onclick="checkChoice(${c.id === qItem.id}, '${qItem.word.replace(/'/g, "\\'")}', '${type}')">
                <i data-lucide="hand-metal"></i>
                <span>${c.word}</span>
              </button>
            `).join("")}
          </div>
          <div id="gameResult" style="margin-top:12px;font-weight:700;"></div>
        `;
      } else if (type === "memory") {
        const sample = SIGNS.slice(0, 4);
        const deck = [...sample, ...sample].sort(() => 0.5 - Math.random());
        window.__memOpen = [];
        box.innerHTML = `
          <h3>2. Hafıza Kartları (Hareket &amp; Kavram Eşleştirme)</h3>
          <div class="memory-grid">
            ${deck.map((item, idx) => `
              <button type="button" class="mem-card" data-idx="${idx}" data-word="${item.word}" data-motion="${item.motion}" onclick="flipMem(this)">
                <i data-lucide="hand"></i>
                <span>Kart ${idx + 1}</span>
              </button>
            `).join("")}
          </div>
        `;
      } else if (type === "match") {
        const item = SIGNS[Math.floor(Math.random() * SIGNS.length)];
        box.innerHTML = `
          <h3>4. Kelime &amp; Kategori Eşleştirme</h3>
          <div class="anim-sign-box">
            <div style="display:flex;align-items:center;gap:12px;">
              <div class="waving-hand"><i data-lucide="hand-metal"></i></div>
              <div>
                <strong>${item.word}</strong>
                <div style="font-size:0.84rem;">${item.motion}</div>
              </div>
            </div>
          </div>
          <div style="display:flex;flex-wrap:wrap;gap:8px;">
            ${[item.cat, "Hayvanlar", "Sayılar", "Duygular"].filter((v, i, a) => a.indexOf(v) === i).map(cat =>
              `<button type="button" class="btn btn-teal btn-sm" onclick="checkChoice(${cat === item.cat}, '${item.cat}', 'match')">${cat}</button>`
            ).join("")}
          </div>
          <div id="gameResult" style="margin-top:12px;font-weight:700;"></div>
        `;
      } else if (type === "timed") {
        let sec = 20;
        window.__tScore = 0;
        box.innerHTML = `
          <h3>6. Süreli Bilgi Yarışması</h3>
          <p>Kalan Süre: <strong id="tSec">${sec}</strong> sn | Tur Puanı: <strong id="tScore">0</strong></p>
          <button type="button" class="btn btn-primary" onclick="window.__tScore+=10;document.getElementById('tScore').textContent=window.__tScore;addXP(10,'Süreli yarışma')">
            <i data-lucide="zap"></i> Hızlı Doğru Cevap Ver (+10 Puan)
          </button>
        `;
        timedTimer = setInterval(() => {
          sec--;
          const el = document.getElementById("tSec");
          if (!el) { clearInterval(timedTimer); return; }
          el.textContent = sec;
          if (sec <= 0) { clearInterval(timedTimer); showToast("Süre doldu!"); }
        }, 1000);
      } else if (type === "scramble") {
        const target = "KÖPRÜ";
        const mixed = target.split("").sort(() => 0.5 - Math.random()).join(" • ");
        box.innerHTML = `
          <h3>7. Karışık Kelimeler</h3>
          <div class="anim-sign-box">
            <div style="display:flex;align-items:center;gap:12px;">
              <div class="waving-hand"><i data-lucide="sparkles"></i></div>
              <div>
                <div style="font-size:1.25rem;font-weight:800;">${mixed}</div>
                <div style="font-size:0.84rem;">İpucu: İletişimde kurduğumuz anlam ve bağ</div>
              </div>
            </div>
          </div>
          <div style="display:flex;gap:10px;max-width:360px;">
            <input id="scrambleAns" type="text" placeholder="Kelimeyi yaz..." />
            <button type="button" class="btn btn-primary btn-sm" onclick="checkScramble()">Kontrol</button>
          </div>
          <div id="gameResult" style="margin-top:12px;font-weight:700;"></div>
        `;
      }
      if (window.lucide) window.lucide.createIcons();
    }

    function checkChoice(isOk, ans, type) {
      const res = document.getElementById("gameResult");
      if (isOk) {
        res.innerHTML = `<span style="color:var(--mint);">✓ Doğru! Yanıt: ${ans}</span> <button type="button" class="btn btn-ghost btn-sm" onclick="startGame('${type}')">Tekrar Oyna</button>`;
        addXP(20, "Oyun doğru yanıt");
      } else {
        res.innerHTML = `<span style="color:var(--coral);">✕ Tam değil, doğru yanıt: ${ans}</span> <button type="button" class="btn btn-ghost btn-sm" onclick="startGame('${type}')">Tekrar Oyna</button>`;
      }
    }

    function checkScramble() {
      const val = (document.getElementById("scrambleAns")?.value || "").trim().toLocaleUpperCase("tr");
      const res = document.getElementById("gameResult");
      if (val === "KÖPRÜ") {
        res.innerHTML = `<span style="color:var(--mint);">✓ Tebrikler! Doğru kelime: KÖPRÜ</span> <button type="button" class="btn btn-ghost btn-sm" onclick="startGame('scramble')">Tekrar Oyna</button>`;
        addXP(20, "Karışık kelime çözüldü");
      } else {
        res.innerHTML = `<span style="color:var(--coral);">Tekrar dene (İpucu: KÖPRÜ).</span>`;
      }
    }

    function flipMem(btn) {
      if (btn.classList.contains("matched") || window.__memOpen.includes(btn)) return;
      btn.innerHTML = `<i data-lucide="hand-metal"></i><strong>${btn.dataset.word}</strong>`;
      btn.classList.add("revealed");
      if (window.lucide) window.lucide.createIcons();
      window.__memOpen.push(btn);
      if (window.__memOpen.length === 2) {
        const [a, b] = window.__memOpen;
        window.__memOpen = [];
        if (a.dataset.word === b.dataset.word) {
          a.classList.add("matched"); b.classList.add("matched");
          addXP(15, `Eşleşme: ${a.dataset.word}`);
        } else {
          setTimeout(() => {
            a.innerHTML = `<i data-lucide="hand"></i><span>Kart</span>`;
            b.innerHTML = `<i data-lucide="hand"></i><span>Kart</span>`;
            a.classList.remove("revealed"); b.classList.remove("revealed");
            if (window.lucide) window.lucide.createIcons();
          }, 700);
        }
      }
    }

    /* ================= PDF & PANEL ================= */
    function toAsciiPdfText(str) {
      return String(str)
        .replace(/ğ/g, "g").replace(/Ğ/g, "G")
        .replace(/ü/g, "u").replace(/Ü/g, "U")
        .replace(/ş/g, "s").replace(/Ş/g, "S")
        .replace(/ı/g, "i").replace(/İ/g, "I")
        .replace(/ö/g, "o").replace(/Ö/g, "O")
        .replace(/ç/g, "c").replace(/Ç/g, "C");
    }

    function downloadPdfGuide(title, bodyText) {
      if (!window.jspdf || !window.jspdf.jsPDF) { showToast("PDF kütüphanesi yükleniyor, tekrar dene."); return; }
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();
      doc.setFillColor(124, 77, 255);
      doc.rect(0, 0, 210, 28, "F");
      doc.setTextColor(255, 255, 255);
      doc.setFontSize(16);
      doc.text(toAsciiPdfText("SESLERIN OTESINDE - DIJITAL KUTUPHANE"), 14, 18);
      doc.setTextColor(24, 20, 45);
      doc.setFontSize(14);
      doc.text(toAsciiPdfText(title), 14, 42);
      doc.setFontSize(11);
      doc.text(doc.splitTextToSize(toAsciiPdfText(bodyText), 180), 14, 54);
      doc.save(`${toAsciiPdfText(title).toLowerCase().replace(/\s+/g, "-")}.pdf`);
      addXP(15, `PDF indirildi: ${title}`);
    }

    function downloadCertificatePdf() {
      if (!window.jspdf || !window.jspdf.jsPDF) { showToast("PDF kütüphanesi yükleniyor, tekrar dene."); return; }
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF({ orientation: "landscape" });
      doc.setDrawColor(124, 77, 255);
      doc.setLineWidth(3);
      doc.rect(10, 10, 277, 190);
      doc.setTextColor(124, 77, 255);
      doc.setFontSize(24);
      doc.text("SESLERIN OTESINDE — BASARI BELGESI", 148, 52, { align: "center" });
      doc.setTextColor(30, 30, 50);
      doc.setFontSize(13);
      doc.text("Her isaret bir anlam, her iletisim bir kopru.", 148, 66, { align: "center" });
      doc.setFontSize(20);
      doc.text(toAsciiPdfText(state.userName || "Katilimci"), 148, 96, { align: "center" });
      doc.setFontSize(12);
      doc.text(toAsciiPdfText(`Ogrenilen Kelime: ${state.learned.length} | Tamamlanan Senaryo: ${state.scenariosDone.length} | Toplam Puan: ${state.xp}`), 148, 120, { align: "center" });
      doc.text(`Tarih: ${new Date().toLocaleDateString("tr-TR")}`, 148, 138, { align: "center" });
      doc.setFontSize(10);
      doc.setTextColor(110, 110, 130);
      doc.text("Not: Bu belge platform ici gelisim/etkinlik belgesidir; resmi egitim sertifikasi yerine gecmez.", 148, 176, { align: "center" });
      doc.save("seslerin-otesinde-basari-belgesi.pdf");
      addXP(25, "Başarı Belgesi oluşturuldu");
    }

    let chartInstance = null;
    function saveProfileName() {
      const val = document.getElementById("userNameInput")?.value.trim();
      if (!val) { showToast("Lütfen bir ad yaz."); return; }
      state.userName = val;
      saveData();
      showToast("Adın güncellendi!");
    }

    function renderChart() {
      const ctx = document.getElementById("progressChart");
      if (!ctx || !window.Chart) return;
      if (chartInstance) chartInstance.destroy();
      chartInstance = new Chart(ctx, {
        type: "bar",
        data: {
          labels: Object.keys(state.weekly),
          datasets: [{
            label: "Haftalık Puan",
            data: Object.values(state.weekly),
            backgroundColor: ["#7c4dff", "#00b4b6", "#ff6b6b", "#ff9f68", "#7c4dff", "#00b4b6", "#ff6b6b"],
            borderRadius: 8
          }]
        },
        options: { responsive: true, plugins: { legend: { display: false } } }
      });
    }

    function refreshAllUI() {
      document.documentElement.setAttribute("data-theme", state.theme || "light");
      document.documentElement.setAttribute("data-contrast", state.contrast ? "high" : "normal");
      document.documentElement.style.setProperty("--font-scale", String(state.fontScale || 1));

      document.getElementById("navXp").textContent = `${state.xp} Puan`;
      document.getElementById("homeXpStat").textContent = `${state.xp} Puan`;
      document.getElementById("favCountLabel").textContent = String(state.favorites.length);

      const uInput = document.getElementById("userNameInput");
      if (uInput && document.activeElement !== uInput) uInput.value = state.userName || "";

      document.getElementById("dashWords").textContent = String(state.learned.length);
      document.getElementById("dashGames").textContent = String(state.gamesDone.length);
      document.getElementById("dashXp").textContent = String(state.xp);
      document.getElementById("dashScenarios").textContent = String(state.scenariosDone.length);

      document.getElementById("badgesList").innerHTML = state.badges
        .map(b => `<span class="badge-pill"><i data-lucide="award"></i> ${b}</span>`).join("");
      document.getElementById("favsList").textContent = state.favorites.length
        ? state.favorites.join(", ")
        : "Henüz favori kelime yok.";

      if (window.lucide) window.lucide.createIcons();
    }

    document.addEventListener("DOMContentLoaded", () => {
      document.getElementById("menuBtn")?.addEventListener("click", () => {
        document.getElementById("navTabs")?.classList.toggle("open");
      });
      document.getElementById("themeBtn")?.addEventListener("click", () => {
        state.theme = state.theme === "dark" ? "light" : "dark";
        saveData();
      });
      document.getElementById("contrastBtn")?.addEventListener("click", () => {
        state.contrast = !state.contrast;
        saveData();
      });

      renderChips();
      renderAcademy();
      renderScenarioChips();
      renderScenarioStage();
      startGame("guess");
      refreshAllUI();
    });
  </script>
</body>
</html>
