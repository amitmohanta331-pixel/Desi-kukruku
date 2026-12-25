[index (2).html](https://github.com/user-attachments/files/36835953/index.2.html)
<!DOCTYPE html>
<html lang="en"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Desi Kukrukuk — Free-Range Live Desi Poultry Farm</title>
  <meta name="description" content="Kukrukuk — 100% free-range live desi murga, murgi, kadaknath, fresh desi brown eggs (anda), and healthy desi chicks (chuze) directly from our village farm.">
  <meta property="og:title" content="Kukrukuk — Free-Range Live Desi Poultry Farm">
  <meta property="og:description" content="Healthy, active free-range live desi birds, fresh daily brown eggs &amp; vaccinated chicks directly from Kukrukuk.">
  <meta property="og:type" content="website">
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%2064%2064%22%3E%3Crect%20width%3D%2264%22%20height%3D%2264%22%20rx%3D%2218%22%20fill%3D%22%23C2410C%22%2F%3E%3Cpath%20d%3D%22M17%2043c0-11%209-17%2017-11%204-8%2012-7%2012%201%204%204%201%2013-9%2016-10%203-20-1-20-6z%22%20fill%3D%22%23FFF9F0%22%2F%3E%3Cpath%20d%3D%22M35%2026c1-8%208-9%209-3%203-3%208%200%205%206z%22%20fill%3D%22%23F59E0B%22%2F%3E%3Cpolygon%20points%3D%2247%2C28%2056%2C31%2047%2C34%22%20fill%3D%22%23F59E0B%22%2F%3E%3Ccircle%20cx%3D%2242%22%20cy%3D%2228%22%20r%3D%222%22%20fill%3D%22%23291C12%22%2F%3E%3C%2Fsvg%3E">

  <style>
    /* =====================================================================
       DESIGN SYSTEM — WARM INDIAN VILLAGE FARM PALETTE (ZERO EXTERNAL URLs)
    ====================================================================== */
    :root {
      --font-sans: system-ui, -apple-system, 'Segoe UI', Roboto, 'Noto Sans Oriya', 'Nirmala UI', Helvetica, Arial, sans-serif;
      --font-serif: Georgia, 'Times New Roman', 'Noto Sans Oriya', serif;

      --bg: #FFF9F0;
      --bg-warm: #F5EBDD;
      --surface: #FFFFFF;
      --surface-soft: #FFFCF7;

      --border: #E8D9C5;
      --border-strong: #D6BFA3;

      --terracotta: #C2410C;
      --terracotta-dark: #9A3412;
      --terracotta-soft: #FFEDD5;

      --amber: #B45309;
      --gold: #F59E0B;
      --gold-soft: #FEF3C7;

      --forest: #15803D;
      --forest-dark: #166534;
      --forest-soft: #DCFCE7;

      --espresso: #291C12;
      --espresso-mid: #4E3929;
      --muted: #6E5949;

      --radius-sm: 12px;
      --radius-md: 18px;
      --radius-lg: 26px;

      --shadow-sm: 0 2px 10px rgba(41, 28, 18, 0.05);
      --shadow-md: 0 12px 28px -10px rgba(41, 28, 18, 0.14);
      --shadow-lg: 0 20px 44px -14px rgba(194, 65, 12, 0.22);
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html {
      scroll-behavior: smooth;
      font-family: var(--font-sans);
      background-color: var(--bg);
      color: var(--espresso);
      -webkit-font-smoothing: antialiased;
    }

    body {
      line-height: 1.5;
      overflow-x: hidden;
      padding-bottom: 84px;
    }
    @media (min-width: 768px) { body { padding-bottom: 0; } }

    img { display: block; max-width: 100%; }
    button, input, select, textarea { font-family: inherit; font-size: 15px; color: inherit; }
    button { cursor: pointer; border: none; background: none; touch-action: manipulation; }
    a { color: inherit; text-decoration: none; }

    .container {
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 14px;
    }
    @media (min-width: 640px) { .container { padding: 0 22px; } }

    /* =====================================================================
       1. STICKY HEADER
    ====================================================================== */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 249, 240, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 1.5px solid var(--border);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 0;
    }

    .brand-link { display: flex; align-items: center; gap: 9px; min-width: 0; }
    .brand-emblem {
      width: 40px; height: 40px;
      border-radius: 12px;
      overflow: hidden;
      flex-shrink: 0;
      border: 2px solid var(--terracotta);
      box-shadow: 0 4px 10px rgba(194, 65, 12, 0.22);
      background: #fff;
    }
    .brand-name {
      font-family: var(--font-serif);
      font-size: 18px; font-weight: 700;
      color: var(--espresso); line-height: 1.08;
      white-space: nowrap;
    }
    .brand-sub {
      font-size: 10.5px; font-weight: 800;
      color: var(--forest); letter-spacing: 0.02em;
      white-space: nowrap;
    }

    .header-right { display: flex; align-items: center; gap: 8px; }

    .lang-switcher {
      display: inline-flex;
      background: var(--bg-warm);
      border: 1px solid var(--border-strong);
      padding: 2px; border-radius: 999px;
      flex-shrink: 0;
    }
    .lang-btn {
      font-size: 11px; font-weight: 800;
      padding: 6px 9px; border-radius: 999px;
      color: var(--espresso-mid);
      transition: all 0.15s ease;
    }
    .lang-btn.active {
      background: var(--terracotta); color: #fff;
      box-shadow: 0 2px 6px rgba(194, 65, 12, 0.3);
    }

    .hdr-order-btn {
      display: none;
      align-items: center; gap: 6px;
      min-height: 36px; padding: 0 14px;
      border-radius: 999px;
      background: var(--forest); color: #fff;
      font-size: 12.5px; font-weight: 800;
      box-shadow: 0 4px 12px rgba(21, 128, 61, 0.24);
    }
    .hdr-order-btn:hover { background: var(--forest-dark); }
    @media (min-width: 640px) {
      .hdr-order-btn { display: inline-flex; }
      .lang-btn { font-size: 12px; padding: 6px 12px; }
    }

    /* =====================================================================
       2. HERO SECTION
    ====================================================================== */
    .hero-section { padding: 16px 0 18px; }

    .hero-card {
      background: linear-gradient(135deg, #FFFCF7 0%, #FEF3C7 55%, #FFEDD5 100%);
      border: 1.5px solid var(--border-strong);
      border-radius: var(--radius-lg);
      padding: 20px 16px;
      box-shadow: var(--shadow-lg);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 20px;
      align-items: center;
    }
    @media (min-width: 820px) {
      .hero-card { padding: 34px; }
      .hero-grid { grid-template-columns: 1.08fr 0.92fr; gap: 30px; }
    }

    .hero-pill {
      display: inline-flex; align-items: center; gap: 6px;
      background: var(--forest); color: #fff;
      font-size: 11px; font-weight: 800;
      letter-spacing: 0.04em; text-transform: uppercase;
      padding: 5px 12px; border-radius: 999px;
      margin-bottom: 12px;
    }

    .hero-headline {
      font-family: var(--font-serif);
      font-size: clamp(27px, 5.6vw, 44px);
      font-weight: 700; color: var(--espresso);
      line-height: 1.12; margin-bottom: 10px;
    }

    .hero-subtitle {
      font-size: 15px; color: var(--espresso-mid);
      margin-bottom: 14px; max-width: 540px;
    }

    .chip-row {
      display: flex; flex-wrap: wrap; gap: 8px;
      margin-bottom: 18px;
    }
    .meta-chip {
      display: inline-flex; align-items: center; gap: 5px;
      background: rgba(255, 255, 255, 0.88);
      border: 1px solid var(--border-strong);
      color: var(--espresso);
      font-size: 12px; font-weight: 700;
      padding: 5px 11px; border-radius: 999px;
    }

    .hero-ctas { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 10px; }

    .btn-wa {
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
      min-height: 48px; padding: 0 20px; border-radius: 14px;
      background: var(--forest); color: #fff;
      font-size: 14.5px; font-weight: 800;
      box-shadow: 0 8px 20px rgba(21, 128, 61, 0.28);
      transition: background 0.15s ease, transform 0.15s ease;
    }
    .btn-wa:hover { background: var(--forest-dark); }
    .btn-wa:active { transform: scale(0.98); }

    .btn-outline {
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      min-height: 48px; padding: 0 18px; border-radius: 14px;
      background: #fff; border: 2px solid var(--terracotta);
      color: var(--terracotta-dark); font-size: 14px; font-weight: 800;
      transition: background 0.15s ease;
    }
    .btn-outline:hover { background: var(--terracotta-soft); }

    .hero-note { font-size: 11.5px; font-weight: 700; color: var(--amber); }

    .hero-frame {
      position: relative;
      border-radius: 22px; overflow: hidden;
      border: 4px solid #fff;
      box-shadow: var(--shadow-md);
      background: var(--espresso);
      aspect-ratio: 4 / 3; width: 100%;
    }
    .hero-frame img { width: 100%; height: 100%; object-fit: cover; }

    .hero-float-pill {
      position: absolute; left: 10px; right: 10px; bottom: 10px;
      background: rgba(41, 28, 18, 0.86);
      backdrop-filter: blur(4px);
      color: #FEF3C7; font-size: 12px; font-weight: 700;
      padding: 7px 12px; border-radius: 12px;
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
    }

    /* =====================================================================
       SECTIONS & HEADERS
    ====================================================================== */
    .section { padding: 22px 0; }
    .sec-head {
      display: flex; flex-wrap: wrap;
      align-items: flex-end; justify-content: space-between;
      gap: 8px; margin-bottom: 14px;
    }
    .sec-kicker {
      font-size: 11.5px; font-weight: 900;
      letter-spacing: 0.06em; text-transform: uppercase;
      color: var(--terracotta); margin-bottom: 2px;
    }
    .sec-title {
      font-family: var(--font-serif);
      font-size: clamp(22px, 4.4vw, 30px);
      font-weight: 700; color: var(--espresso); line-height: 1.15;
    }
    .sec-tag {
      font-size: 11.5px; font-weight: 800;
      color: var(--forest-dark); background: var(--forest-soft);
      padding: 5px 11px; border-radius: 999px;
    }

    /* =====================================================================
       3. LIVE RATE LIST / CATALOG GRID
    ====================================================================== */
    .catalog-grid {
      display: grid; grid-template-columns: 1fr; gap: 14px;
    }
    @media (min-width: 560px) { .catalog-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
    @media (min-width: 920px) { .catalog-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; } }

    .prod-card {
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: var(--radius-md);
      overflow: hidden;
      display: flex; flex-direction: column;
      box-shadow: var(--shadow-sm);
      transition: transform 0.16s ease, box-shadow 0.16s ease;
    }
    .prod-card:hover { transform: translateY(-2px); box-shadow: var(--shadow-md); }

    .prod-img-wrap {
      position: relative; aspect-ratio: 4 / 3;
      background: var(--espresso); overflow: hidden; cursor: pointer;
    }
    .prod-img-wrap img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.25s ease; }
    .prod-img-wrap:hover img { transform: scale(1.04); }

    .status-pill {
      position: absolute; top: 10px; left: 10px;
      display: inline-flex; align-items: center; gap: 5px;
      font-size: 10.5px; font-weight: 800;
      padding: 4px 10px; border-radius: 999px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.18);
    }
    .status-available { background: #DCFCE7; color: #166534; }
    .status-limited { background: #FEF3C7; color: #92400E; }
    .status-out_of_stock { background: #E7E5E4; color: #57534E; }
    .status-dot { width: 7px; height: 7px; border-radius: 50%; background: currentColor; }

    .prod-price-badge {
      position: absolute; bottom: 10px; right: 10px;
      background: rgba(41, 28, 18, 0.92); color: #FEF3C7;
      font-size: 13.5px; font-weight: 900;
      padding: 5px 11px; border-radius: 10px;
    }

    .prod-body { padding: 14px; display: flex; flex-direction: column; gap: 6px; flex: 1; }
    .prod-name { font-family: var(--font-serif); font-size: 17px; font-weight: 700; color: var(--espresso); }
    .prod-sub { font-size: 12px; font-weight: 700; color: var(--terracotta); }
    .prod-desc { font-size: 12.5px; color: var(--muted); flex: 1; }

    .prod-btn-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    .btn-pick {
      min-height: 42px; padding: 0 10px; border-radius: 11px;
      background: var(--gold-soft); border: 1.5px solid #FCD34D;
      color: #78350F; font-size: 12.5px; font-weight: 800;
    }
    .btn-card-wa {
      min-height: 42px; padding: 0 10px; border-radius: 11px;
      background: var(--forest-soft); border: 1.5px solid #86EFAC;
      color: var(--forest-dark); font-size: 12.5px; font-weight: 800;
      display: inline-flex; align-items: center; justify-content: center; gap: 4px;
    }
    .btn-card-wa:hover { background: #BBF7D0; }

    /* =====================================================================
       4. INTERACTIVE WHATSAPP ORDER CALCULATOR
    ====================================================================== */
    .calc-card {
      background: var(--surface);
      border: 2px solid var(--border-strong);
      border-radius: var(--radius-lg);
      padding: 18px 16px;
      box-shadow: var(--shadow-md);
      display: flex; flex-direction: column; gap: 16px;
    }
    @media (min-width: 640px) { .calc-card { padding: 26px; } }

    .step-label {
      display: block; font-size: 11.5px; font-weight: 900;
      text-transform: uppercase; letter-spacing: 0.05em;
      color: var(--terracotta-dark); margin-bottom: 8px;
    }

    .pill-group { display: flex; flex-wrap: wrap; gap: 8px; }
    .sel-pill {
      min-height: 40px; padding: 6px 13px; border-radius: 12px;
      background: var(--surface-soft); border: 1.5px solid var(--border-strong);
      color: var(--espresso-mid); font-size: 13px; font-weight: 700;
      transition: all 0.14s ease;
    }
    .sel-pill.active {
      background: var(--terracotta); border-color: var(--terracotta); color: #fff;
      box-shadow: 0 4px 12px rgba(194, 65, 12, 0.25);
    }
    .sel-pill.forest.active {
      background: var(--forest); border-color: var(--forest);
      box-shadow: 0 4px 12px rgba(21, 128, 61, 0.25);
    }

    .stepper-row { display: flex; flex-wrap: wrap; align-items: center; gap: 10px; margin-top: 8px; }
    .stepper-box {
      display: inline-flex; align-items: center;
      border: 1.5px solid var(--border-strong);
      border-radius: 12px; overflow: hidden; background: var(--surface-soft);
    }
    .step-btn { width: 42px; height: 40px; font-size: 18px; font-weight: 900; color: var(--terracotta-dark); background: #fff; }
    .step-btn:hover { background: var(--terracotta-soft); }
    .step-val { min-width: 78px; text-align: center; font-size: 14px; font-weight: 800; padding: 0 8px; }

    .input-grid { display: grid; grid-template-columns: 1fr; gap: 10px; }
    @media (min-width: 600px) { .input-grid { grid-template-columns: 1fr 1fr; } }

    .field {
      width: 100%; min-height: 44px; padding: 10px 13px;
      border-radius: 12px; border: 1.5px solid var(--border-strong);
      background: var(--surface-soft); color: var(--espresso); outline: none;
    }
    .field:focus { border-color: var(--terracotta); box-shadow: 0 0 0 3px rgba(194, 65, 12, 0.14); background: #fff; }

    .total-bar {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
      gap: 10px; background: var(--gold-soft); border: 1.5px solid var(--gold);
      border-radius: 14px; padding: 12px 15px;
    }
    .total-sub { font-size: 11.5px; font-weight: 700; color: var(--amber); }
    .total-amt { font-family: var(--font-serif); font-size: 25px; font-weight: 700; color: var(--espresso); line-height: 1.1; }

    .msg-preview-box {
      background: var(--forest-soft); border: 1.5px dashed var(--forest);
      border-radius: 12px; padding: 11px 13px; font-size: 12.5px;
      color: var(--forest-dark); white-space: pre-wrap; word-break: break-word;
    }

    .calc-actions { display: grid; grid-template-columns: 1fr; gap: 8px; }
    @media (min-width: 520px) { .calc-actions { grid-template-columns: 1fr auto; } }
    .btn-copy {
      min-height: 48px; padding: 0 18px; border-radius: 14px;
      background: #fff; border: 1.5px solid var(--border-strong);
      color: var(--espresso); font-size: 13.5px; font-weight: 800;
    }
    .btn-copy:hover { background: var(--bg-warm); }

    /* =====================================================================
       5. WHY KUKRUKUK (TRUST STRIP)
    ====================================================================== */
    .trust-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
    @media (min-width: 780px) { .trust-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; } }
    .trust-card {
      background: var(--surface); border: 1.5px solid var(--border);
      border-radius: var(--radius-md); padding: 14px;
      display: flex; flex-direction: column; gap: 6px; box-shadow: var(--shadow-sm);
    }
    .trust-icon {
      width: 38px; height: 38px; border-radius: 11px;
      background: var(--gold-soft); color: var(--terracotta-dark);
      display: flex; align-items: center; justify-content: center; font-size: 18px;
    }
    .trust-title { font-size: 13.5px; font-weight: 800; color: var(--espresso); line-height: 1.25; }
    .trust-desc { font-size: 12px; color: var(--muted); line-height: 1.35; }

    /* =====================================================================
       6. FARM PHOTO GALLERY
    ====================================================================== */
    .gallery-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
    @media (min-width: 768px) { .gallery-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; } }
    .gal-tile {
      position: relative; border-radius: 16px; overflow: hidden;
      border: 1.5px solid var(--border); background: var(--espresso);
      aspect-ratio: 4 / 3; padding: 0;
    }
    .gal-tile img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.25s ease; }
    .gal-tile:hover img { transform: scale(1.05); }
    .gal-cap {
      position: absolute; inset-inline: 0; bottom: 0;
      padding: 20px 10px 8px;
      background: linear-gradient(to top, rgba(41, 28, 18, 0.86), transparent);
      color: #fff; font-size: 12px; font-weight: 700; text-align: left;
    }

    /* =====================================================================
       7. FAQ ACCORDION
    ====================================================================== */
    .faq-list { display: flex; flex-direction: column; gap: 10px; }
    .faq-item {
      background: var(--surface); border: 1.5px solid var(--border);
      border-radius: var(--radius-md); overflow: hidden;
    }
    .faq-q {
      width: 100%; text-align: left; padding: 14px 16px;
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; font-size: 14.5px; font-weight: 800; color: var(--espresso);
    }
    .faq-a {
      display: none; padding: 10px 16px 14px;
      font-size: 13.5px; color: var(--muted);
      border-top: 1px solid var(--bg-warm);
    }
    .faq-item.open .faq-a { display: block; }
    .faq-item.open .faq-chev { transform: rotate(180deg); }
    .faq-chev { transition: transform 0.2s ease; color: var(--terracotta); }

    /* =====================================================================
       8. FOOTER
    ====================================================================== */
    .site-footer {
      margin-top: 28px; background: var(--espresso); color: #F5EBDD;
      padding: 28px 0 32px; text-align: center;
    }
    .footer-emblem {
      width: 52px; height: 52px; border-radius: 14px; overflow: hidden;
      margin: 0 auto 10px; border: 2px solid var(--gold); background: #fff;
    }
    .footer-brand { font-family: var(--font-serif); font-size: 21px; font-weight: 700; color: #FEF3C7; margin-bottom: 4px; }
    .footer-meta { font-size: 13px; color: #D6BFA3; margin-bottom: 12px; }
    .footer-links { display: flex; justify-content: center; flex-wrap: wrap; gap: 14px; font-size: 12.5px; font-weight: 700; color: #FDE68A; margin-bottom: 14px; }
    .btn-owner-subtle {
      margin-top: 14px; display: inline-flex; align-items: center; gap: 6px;
      padding: 8px 14px; border-radius: 999px;
      background: rgba(255, 255, 255, 0.08);
      border: 1px dashed rgba(254, 243, 199, 0.45);
      color: #FEF3C7; font-size: 12px; font-weight: 700;
    }
    .btn-owner-subtle:hover { background: rgba(255, 255, 255, 0.16); }

    /* =====================================================================
       9. FLOATING WHATSAPP & MOBILE STICKY BAR
    ====================================================================== */
    .wa-fab {
      display: none; position: fixed; right: 20px; bottom: 20px; z-index: 45;
      width: 58px; height: 58px; border-radius: 50%;
      background: var(--forest); color: #fff;
      align-items: center; justify-content: center;
      border: 3px solid #fff;
      box-shadow: 0 10px 26px rgba(21, 128, 61, 0.45);
      transition: transform 0.16s ease;
    }
    .wa-fab:hover { transform: scale(1.08); }

    .mobile-bar {
      position: fixed; left: 0; right: 0; bottom: 0; z-index: 45;
      background: rgba(255, 255, 255, 0.96); backdrop-filter: blur(8px);
      border-top: 1.5px solid var(--border-strong);
      padding: 8px 12px; display: grid; grid-template-columns: 1fr 1fr; gap: 8px;
    }
    @media (min-width: 768px) {
      .wa-fab { display: flex; }
      .mobile-bar { display: none; }
    }

    /* =====================================================================
       10. MODALS (Lightbox, Safe WhatsApp Fallback, Owner Studio)
    ====================================================================== */
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 80;
      background: rgba(41, 28, 18, 0.82); backdrop-filter: blur(4px);
      display: none; align-items: center; justify-content: center; padding: 12px;
    }
    .modal-backdrop.open { display: flex; }

    .modal-card {
      background: #fff; width: 100%; max-width: 680px; max-height: 92vh;
      border-radius: 22px; overflow: hidden;
      display: flex; flex-direction: column;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
    }
    .modal-head {
      padding: 14px 18px; background: var(--surface-soft);
      border-bottom: 1.5px solid var(--border);
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
    }
    .modal-head h2 { font-family: var(--font-serif); font-size: 18px; font-weight: 700; color: var(--espresso); }
    .btn-close { width: 36px; height: 36px; border-radius: 10px; background: var(--bg-warm); color: var(--espresso); font-size: 16px; font-weight: 900; }
    .modal-body { padding: 16px 18px; overflow-y: auto; display: flex; flex-direction: column; gap: 12px; }
    .modal-foot {
      padding: 12px 18px; border-top: 1.5px solid var(--border);
      background: var(--surface-soft);
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px;
    }

    .owner-tabs {
      display: flex; gap: 4px; overflow-x: auto;
      padding: 10px 18px 0; background: var(--surface-soft);
      border-bottom: 1.5px solid var(--border);
    }
    .owner-tab-btn {
      padding: 8px 12px; font-size: 12.5px; font-weight: 800;
      color: var(--muted); border-bottom: 3px solid transparent; white-space: nowrap;
    }
    .owner-tab-btn.active { color: var(--terracotta); border-bottom-color: var(--terracotta); }

    .owner-row {
      background: var(--surface-soft); border: 1.5px solid var(--border);
      border-radius: 14px; padding: 12px;
      display: flex; flex-direction: column; gap: 8px;
    }
    .thumb-preview {
      width: 64px; height: 48px; border-radius: 8px;
      object-fit: cover; border: 1px solid var(--border-strong); flex-shrink: 0;
    }
    .btn-sm-dark {
      display: inline-flex; align-items: center; justify-content: center;
      min-height: 36px; padding: 0 11px; border-radius: 9px;
      background: var(--espresso); color: #FEF3C7;
      font-size: 11.5px; font-weight: 800; cursor: pointer;
    }
    .btn-sm-outline {
      display: inline-flex; align-items: center; justify-content: center;
      min-height: 36px; padding: 0 11px; border-radius: 9px;
      background: #fff; border: 1.5px solid var(--border-strong);
      color: var(--espresso); font-size: 11.5px; font-weight: 800;
    }

    .lightbox-inner {
      width: 100%; max-width: 720px;
      display: flex; flex-direction: column; align-items: center; gap: 10px;
    }
    .lightbox-inner img {
      width: 100%; max-height: 74vh; object-fit: contain;
      border-radius: 16px; border: 3px solid rgba(255, 255, 255, 0.35); background: var(--espresso);
    }
    .lightbox-nav {
      width: 100%; display: flex; align-items: center; justify-content: space-between;
      gap: 10px; color: #fff; font-size: 14px; font-weight: 700;
    }

    .toast {
      position: fixed; top: 72px; right: 14px; z-index: 100;
      background: var(--espresso); color: #FEF3C7;
      padding: 10px 15px; border-radius: 12px;
      font-size: 12.5px; font-weight: 700;
      border-left: 4px solid var(--gold);
      box-shadow: var(--shadow-md); display: none;
    }
    .toast.show { display: block; }
  </style>
</head>
<body>

  <!-- =====================================================================
       1. STICKY HEADER
  ====================================================================== -->
  <header class="site-header">
    <div class="container header-inner">
      <a href="#top" class="brand-link" aria-label="Kukrukuk Home">
        <div class="brand-emblem" id="hdrLogo"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20120%20120%22%3E%20%3Crect%20width%3D%22120%22%20height%3D%22120%22%20rx%3D%2228%22%20fill%3D%22%23C2410C%22%2F%3E%20%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%22104%22%20height%3D%22104%22%20rx%3D%2222%22%20fill%3D%22none%22%20stroke%3D%22%23FEF3C7%22%20stroke-width%3D%223%22%20stroke-dasharray%3D%226%204%22%2F%3E%20%3Cpath%20d%3D%22M30%2078%20C30%2050%2C%2052%2042%2C%2067%2054%20C75%2040%2C%2088%2043%2C%2088%2055%20C96%2062%2C%2090%2080%2C%2072%2086%20C54%2090%2C%2034%2086%2C%2030%2078%20Z%22%20fill%3D%22%23FFF9F0%22%2F%3E%20%3Cpath%20d%3D%22M68%2042%20C70%2028%2C%2082%2026%2C%2085%2037%20C91%2031%2C%2098%2037%2C%2092%2048%20Z%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Cpolygon%20points%3D%2289%2C48%20103%2C54%2089%2C59%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%2280%22%20cy%3D%2247%22%20r%3D%223.2%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E" alt="Desi Kukrukuk"></div>
        <div>
          <div class="brand-name" id="hdrBrandName">Desi Kukrukuk</div>
          <div class="brand-sub" id="hdrSub">Live Desi Farm</div>
        </div>
      </a>

      <div class="header-right">
        <div class="lang-switcher" role="group" aria-label="Language">
          <button type="button" class="lang-btn active" data-lang="hinglish">Hinglish</button>
          <button type="button" class="lang-btn" data-lang="en">English</button>
          <button type="button" class="lang-btn" data-lang="or">ଓଡ଼ିଆ</button>
        </div>
        <button type="button" class="hdr-order-btn" id="hdrWaBtn">💬 <span id="hdrWaLabel">Order</span></button>
      </div>
    </div>
  </header>

  <main id="top">
    <!-- ===================================================================
         2. HERO SECTION
    ==================================================================== -->
    <section class="hero-section">
      <div class="container">
        <div class="hero-card">
          <div class="hero-grid">
            <div>
              <div class="hero-pill" id="heroPill">100% Free-Range • Live Farm Only</div>
              <h1 class="hero-headline" id="heroHeadline">Kukrukuk — Gaon Ke Taaza Live Desi Murga, Anda Aur Chuze</h1>
              <p class="hero-subtitle" id="heroSubtitle">Khule mein pale swasth desi birds, rozana taaze brown ande aur vaccinated chuze — seedhe farm se.</p>

              <div class="chip-row">
                <span class="meta-chip" id="heroChip1">🌿 100% Free-Range</span>
                <span class="meta-chip" id="heroChip2">🐓 Healthy &amp; Active Birds</span>
                <span class="meta-chip" id="heroChip3">⚖️ Live Weighing</span>
              </div>

              <div class="hero-ctas">
                <button type="button" class="btn-wa" id="heroWaBtn">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                    <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38c1.45.79 3.08 1.21 4.74 1.21 5.46 0 9.91-4.45 9.91-9.91S17.5 2 12.04 2zm5.82 14.08c-.24.68-1.42 1.3-1.95 1.38-.5.08-1.13.11-1.82-.11-.42-.14-.96-.31-1.65-.61-2.9-1.25-4.79-4.17-4.94-4.37-.14-.2-1.18-1.57-1.18-2.99 0-1.43.75-2.13 1.01-2.42.27-.29.59-.36.79-.36.2 0 .4 0 .57.01.18.01.43-.07.67.51.25.6.84 2.05.91 2.2.07.15.12.32.02.52-.1.2-.15.32-.3.49-.15.17-.31.39-.44.52-.15.15-.3.31-.13.6.17.3.76 1.25 1.63 2.03 1.12 1 2.06 1.31 2.36 1.46.3.15.47.12.64-.07.17-.2.74-.86.94-1.16.2-.3.4-.25.67-.15.27.1 1.73.82 2.02.97.3.15.49.22.57.34.07.13.07.72-.17 1.4z"></path>
                  </svg>
                  <span id="heroWaLabel">Order on WhatsApp</span>
                </button>
                <a href="#rates" class="btn-outline" id="heroRatesBtn">Rate List ↓</a>
              </div>
              <div class="hero-note" id="heroNote">*Illustrative live farm rates — Owner kabhi bhi update kar sakte hain.</div>
            </div>

            <div class="hero-frame">
              <img id="heroImg" alt="Kukrukuk Free-Range Desi Murga" src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22mSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23EA580C%22%2F%3E%3Cstop%20offset%3D%2248%25%22%20stop-color%3D%22%23FBBF24%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23FEF3C7%22%2F%3E%20%3C%2FlinearGradient%3E%20%3ClinearGradient%20id%3D%22mBody%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%221%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23B45309%22%2F%3E%3Cstop%20offset%3D%2255%25%22%20stop-color%3D%22%239A3412%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23451A03%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23mSky)%22%2F%3E%20%3Ccircle%20cx%3D%22490%22%20cy%3D%22115%22%20r%3D%2278%22%20fill%3D%22%23FFFBEB%22%20opacity%3D%220.72%22%2F%3E%20%3Cpath%20d%3D%22M0%20325%20Q180%20270%20380%20315%20T640%20295%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2365A30D%22%2F%3E%20%3Cpath%20d%3D%22M0%20355%20Q240%20325%20460%20350%20T640%20335%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2315803D%22%2F%3E%20%3Cg%20stroke%3D%22%2378350F%22%20stroke-width%3D%228%22%20opacity%3D%220.5%22%3E%20%3Cline%20x1%3D%2265%22%20y1%3D%22265%22%20x2%3D%2265%22%20y2%3D%22345%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22265%22%20x2%3D%22165%22%20y2%3D%22345%22%2F%3E%20%3Cline%20x1%3D%220%22%20y1%3D%22286%22%20x2%3D%22640%22%20y2%3D%22286%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%22316%22%20x2%3D%22640%22%20y2%3D%22316%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22410%22%20rx%3D%22135%22%20ry%3D%2218%22%20fill%3D%22%23052E16%22%20opacity%3D%220.4%22%2F%3E%20%3Cpath%20d%3D%22M248%20258%20C142%20172%2C%20114%2078%2C%20206%2072%20C158%20118%2C%20174%20190%2C%20264%20246%20Z%22%20fill%3D%22%23065F46%22%2F%3E%20%3Cpath%20d%3D%22M236%20274%20C112%20218%2C%2088%20126%2C%20172%20108%20C136%20154%2C%20158%20218%2C%20254%20264%20Z%22%20fill%3D%22%230F766E%22%2F%3E%20%3Cg%20stroke%3D%22%23D97706%22%20stroke-width%3D%2211%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22308%22%20y1%3D%22338%22%20x2%3D%22300%22%20y2%3D%22406%22%2F%3E%3Cline%20x1%3D%22348%22%20y1%3D%22338%22%20x2%3D%22358%22%20y2%3D%22406%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22316%22%20cy%3D%22282%22%20rx%3D%2292%22%20ry%3D%2268%22%20transform%3D%22rotate(-10%20316%20282)%22%20fill%3D%22url(%23mBody)%22%2F%3E%20%3Cpath%20d%3D%22M342%20238%20C352%20172%2C%20372%20134%2C%20402%20132%20C422%20132%2C%20430%20168%2C%20416%20238%20C402%20276%2C%20356%20282%2C%20342%20238%20Z%22%20fill%3D%22%23EA580C%22%2F%3E%20%3Cpath%20d%3D%22M372%20136%20C368%20102%2C%20390%2090%2C%20400%20116%20C408%2086%2C%20432%2088%2C%20432%20118%20C446%2098%2C%20462%20112%2C%20448%20138%20Z%22%20fill%3D%22%23DC2626%22%2F%3E%20%3Cpolygon%20points%3D%22426%2C140%20462%2C150%20426%2C162%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%22412%22%20cy%3D%22140%22%20r%3D%227.5%22%20fill%3D%22%23FEF08A%22%2F%3E%3Ccircle%20cx%3D%22414%22%20cy%3D%22140%22%20r%3D%223.8%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E">
              <div class="hero-float-pill">
                <span id="heroFloatText">Live Healthy Birds</span>
                <span id="heroFloatBrand">Desi Kukrukuk</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         3. LIVE RATE LIST / CATALOG CARDS
    ==================================================================== -->
    <section class="section" id="rates">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-kicker" id="ratesKicker">Seedhe Farm Se</div>
            <h2 class="sec-title" id="ratesTitle">Live Rate List</h2>
          </div>
          <span class="sec-tag" id="ratesTag">Live Birds, Eggs &amp; Chicks Only</span>
        </div>
        <div class="catalog-grid" id="catalogGrid"><article class="prod-card"><div class="prod-img-wrap"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22mSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23EA580C%22%2F%3E%3Cstop%20offset%3D%2248%25%22%20stop-color%3D%22%23FBBF24%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23FEF3C7%22%2F%3E%20%3C%2FlinearGradient%3E%20%3ClinearGradient%20id%3D%22mBody%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%221%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23B45309%22%2F%3E%3Cstop%20offset%3D%2255%25%22%20stop-color%3D%22%239A3412%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23451A03%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23mSky)%22%2F%3E%20%3Ccircle%20cx%3D%22490%22%20cy%3D%22115%22%20r%3D%2278%22%20fill%3D%22%23FFFBEB%22%20opacity%3D%220.72%22%2F%3E%20%3Cpath%20d%3D%22M0%20325%20Q180%20270%20380%20315%20T640%20295%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2365A30D%22%2F%3E%20%3Cpath%20d%3D%22M0%20355%20Q240%20325%20460%20350%20T640%20335%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2315803D%22%2F%3E%20%3Cg%20stroke%3D%22%2378350F%22%20stroke-width%3D%228%22%20opacity%3D%220.5%22%3E%20%3Cline%20x1%3D%2265%22%20y1%3D%22265%22%20x2%3D%2265%22%20y2%3D%22345%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22265%22%20x2%3D%22165%22%20y2%3D%22345%22%2F%3E%20%3Cline%20x1%3D%220%22%20y1%3D%22286%22%20x2%3D%22640%22%20y2%3D%22286%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%22316%22%20x2%3D%22640%22%20y2%3D%22316%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22410%22%20rx%3D%22135%22%20ry%3D%2218%22%20fill%3D%22%23052E16%22%20opacity%3D%220.4%22%2F%3E%20%3Cpath%20d%3D%22M248%20258%20C142%20172%2C%20114%2078%2C%20206%2072%20C158%20118%2C%20174%20190%2C%20264%20246%20Z%22%20fill%3D%22%23065F46%22%2F%3E%20%3Cpath%20d%3D%22M236%20274%20C112%20218%2C%2088%20126%2C%20172%20108%20C136%20154%2C%20158%20218%2C%20254%20264%20Z%22%20fill%3D%22%230F766E%22%2F%3E%20%3Cg%20stroke%3D%22%23D97706%22%20stroke-width%3D%2211%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22308%22%20y1%3D%22338%22%20x2%3D%22300%22%20y2%3D%22406%22%2F%3E%3Cline%20x1%3D%22348%22%20y1%3D%22338%22%20x2%3D%22358%22%20y2%3D%22406%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22316%22%20cy%3D%22282%22%20rx%3D%2292%22%20ry%3D%2268%22%20transform%3D%22rotate(-10%20316%20282)%22%20fill%3D%22url(%23mBody)%22%2F%3E%20%3Cpath%20d%3D%22M342%20238%20C352%20172%2C%20372%20134%2C%20402%20132%20C422%20132%2C%20430%20168%2C%20416%20238%20C402%20276%2C%20356%20282%2C%20342%20238%20Z%22%20fill%3D%22%23EA580C%22%2F%3E%20%3Cpath%20d%3D%22M372%20136%20C368%20102%2C%20390%2090%2C%20400%20116%20C408%2086%2C%20432%2088%2C%20432%20118%20C446%2098%2C%20462%20112%2C%20448%20138%20Z%22%20fill%3D%22%23DC2626%22%2F%3E%20%3Cpolygon%20points%3D%22426%2C140%20462%2C150%20426%2C162%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%22412%22%20cy%3D%22140%22%20r%3D%227.5%22%20fill%3D%22%23FEF08A%22%2F%3E%3Ccircle%20cx%3D%22414%22%20cy%3D%22140%22%20r%3D%223.8%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E" alt="Live Desi Murga"><span class="status-pill status-limited"><span class="status-dot"></span><span>Limited</span></span><span class="prod-price-badge">Custom Bulk</span></div><div class="prod-body"><h3 class="prod-name">Live Desi Murga</h3><div class="prod-sub">Free-Range Rooster</div><p class="prod-desc">Active, grain-fed free-range live desi rooster.</p><div class="prod-btn-row"><button type="button" class="btn-pick">Select to Order</button><button type="button" class="btn-card-wa">💬 Enquire</button></div></div></article><article class="prod-card"><div class="prod-img-wrap"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22hnSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FDE68A%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23E7E5E4%22%2F%3E%20%3C%2FlinearGradient%3E%20%3ClinearGradient%20id%3D%22hnBody%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%221%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23B45309%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23451A03%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23hnSky)%22%2F%3E%20%3Ccircle%20cx%3D%22515%22%20cy%3D%2295%22%20r%3D%2252%22%20fill%3D%22%23FACC15%22%20opacity%3D%220.78%22%2F%3E%20%3Cpath%20d%3D%22M0%20320%20Q240%20285%20480%20320%20T640%20305%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%234D7C0F%22%2F%3E%20%3Crect%20x%3D%220%22%20y%3D%22345%22%20width%3D%22640%22%20height%3D%22135%22%20fill%3D%22%233F6212%22%2F%3E%20%3Cellipse%20cx%3D%22315%22%20cy%3D%22402%22%20rx%3D%22125%22%20ry%3D%2217%22%20fill%3D%22%231A2E05%22%20opacity%3D%220.45%22%2F%3E%20%3Cg%20stroke%3D%22%23D97706%22%20stroke-width%3D%2210%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22294%22%20y1%3D%22332%22%20x2%3D%22288%22%20y2%3D%22396%22%2F%3E%3Cline%20x1%3D%22336%22%20y1%3D%22332%22%20x2%3D%22342%22%20y2%3D%22396%22%2F%3E%20%3C%2Fg%3E%20%3Cpath%20d%3D%22M236%20270%20C172%20226%2C%20174%20176%2C%20226%20186%20C216%20220%2C%20232%20244%2C%20264%20258%20Z%22%20fill%3D%22%2378350F%22%2F%3E%20%3Cellipse%20cx%3D%22312%22%20cy%3D%22286%22%20rx%3D%2298%22%20ry%3D%2272%22%20fill%3D%22url(%23hnBody)%22%2F%3E%20%3Cg%20fill%3D%22%23FEF3C7%22%20opacity%3D%220.65%22%3E%20%3Ccircle%20cx%3D%22282%22%20cy%3D%22286%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22306%22%20cy%3D%22276%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22330%22%20cy%3D%22288%22%20r%3D%225%22%2F%3E%20%3Ccircle%20cx%3D%22298%22%20cy%3D%22306%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22324%22%20cy%3D%22310%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22348%22%20cy%3D%22298%22%20r%3D%225%22%2F%3E%20%3C%2Fg%3E%20%3Cpath%20d%3D%22M354%20252%20C366%20196%2C%20386%20168%2C%20412%20170%20C432%20172%2C%20438%20208%2C%20420%20260%20Z%22%20fill%3D%22%23C2410C%22%2F%3E%20%3Cpath%20d%3D%22M390%20172%20C392%20152%2C%20408%20150%2C%20412%20166%20C420%20152%2C%20434%20156%2C%20428%20174%20Z%22%20fill%3D%22%23DC2626%22%2F%3E%20%3Cpolygon%20points%3D%22430%2C186%20456%2C194%20428%2C204%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%22416%22%20cy%3D%22186%22%20r%3D%226.5%22%20fill%3D%22%23FDE047%22%2F%3E%3Ccircle%20cx%3D%22418%22%20cy%3D%22186%22%20r%3D%223.2%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E" alt="Live Desi Murgi"><span class="status-pill status-available"><span class="status-dot"></span><span>Available</span></span><span class="prod-price-badge">₹420 / kg</span></div><div class="prod-body"><h3 class="prod-name">Live Desi Murgi</h3><div class="prod-sub">Adult Country Hen</div><p class="prod-desc">Healthy adult desi hen raised on natural farm feed.</p><div class="prod-btn-row"><button type="button" class="btn-pick">Select to Order</button><button type="button" class="btn-card-wa">💬 Enquire</button></div></div></article><article class="prod-card"><div class="prod-img-wrap"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22eBg%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FEF3C7%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23D97706%22%2F%3E%20%3C%2FlinearGradient%3E%20%3CradialGradient%20id%3D%22eggR%22%20cx%3D%2235%25%22%20cy%3D%2230%25%22%20r%3D%2270%25%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FED7AA%22%2F%3E%3Cstop%20offset%3D%2255%25%22%20stop-color%3D%22%23C2410C%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%237C2D12%22%2F%3E%20%3C%2FradialGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23eBg)%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22414%22%20rx%3D%22205%22%20ry%3D%2226%22%20fill%3D%22%23451A03%22%20opacity%3D%220.28%22%2F%3E%20%3Cg%20stroke%3D%22%23FBBF24%22%20stroke-width%3D%226%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22120%22%20y1%3D%22242%22%20x2%3D%22520%22%20y2%3D%22232%22%2F%3E%3Cline%20x1%3D%22138%22%20y1%3D%22230%22%20x2%3D%22498%22%20y2%3D%22250%22%2F%3E%20%3C%2Fg%3E%20%3Cg%3E%20%3Cellipse%20cx%3D%22235%22%20cy%3D%22212%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(-14%20235%20212)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22192%22%20rx%3D%2246%22%20ry%3D%2262%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22405%22%20cy%3D%22212%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(14%20405%20212)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22190%22%20cy%3D%22242%22%20rx%3D%2242%22%20ry%3D%2254%22%20transform%3D%22rotate(-24%20190%20242)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22278%22%20cy%3D%22238%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(-5%20278%20238)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22364%22%20cy%3D%22238%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(6%20364%20238)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22450%22%20cy%3D%22242%22%20rx%3D%2242%22%20ry%3D%2254%22%20transform%3D%22rotate(24%20450%20242)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3C%2Fg%3E%20%3Cpath%20d%3D%22M116%20250%20L524%20250%20L468%20402%20Q320%20426%20172%20402%20Z%22%20fill%3D%22%2392400E%22%2F%3E%20%3Cg%20stroke%3D%22%23F59E0B%22%20stroke-width%3D%224%22%20opacity%3D%220.55%22%3E%20%3Cline%20x1%3D%22134%22%20y1%3D%22290%22%20x2%3D%22506%22%20y2%3D%22290%22%2F%3E%3Cline%20x1%3D%22150%22%20y1%3D%22330%22%20x2%3D%22490%22%20y2%3D%22330%22%2F%3E%3Cline%20x1%3D%22166%22%20y1%3D%22370%22%20x2%3D%22474%22%20y2%3D%22370%22%2F%3E%20%3C%2Fg%3E%20%3Crect%20x%3D%22104%22%20y%3D%22236%22%20width%3D%22432%22%20height%3D%2226%22%20rx%3D%2213%22%20fill%3D%22%23D97706%22%20stroke%3D%22%23FDE68A%22%20stroke-width%3D%222%22%2F%3E%20%3C%2Fsvg%3E" alt="Fresh Desi Brown Eggs (Anda)"><span class="status-pill status-out_of_stock"><span class="status-dot"></span><span>Out of Stock</span></span><span class="prod-price-badge">₹12 / egg</span></div><div class="prod-body"><h3 class="prod-name">Fresh Desi Brown Eggs (Anda)</h3><div class="prod-sub">Collected Daily</div><p class="prod-desc">Fresh organic brown country eggs from free-range hens.</p><div class="prod-btn-row"><button type="button" class="btn-pick">Select to Order</button><button type="button" class="btn-card-wa">💬 Enquire</button></div></div></article></div>
      </div>
    </section>

    <!-- ===================================================================
         4. INTERACTIVE WHATSAPP ORDER CALCULATOR
    ==================================================================== -->
    <section class="section" id="order">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-kicker" id="orderKicker">Direct Farm Booking</div>
            <h2 class="sec-title" id="orderTitle">WhatsApp Order Calculator</h2>
          </div>
          <span class="sec-tag" id="orderTag">Honest Live Weighing</span>
        </div>

        <div class="calc-card">
          <div>
            <span class="step-label" id="lblStep1">1. Item Chunein</span>
            <div class="pill-group" id="calcProductPills"><button type="button" class="sel-pill active">Live Desi Murga</button><button type="button" class="sel-pill ">Live Desi Murgi</button><button type="button" class="sel-pill ">Fresh Desi Brown Eggs (Anda)</button></div>
          </div>

          <div>
            <span class="step-label" id="lblStep2">2. Quantity / Unit Chunein</span>
            <div class="pill-group" id="calcQtyPills"><button type="button" class="sel-pill ">5+ birds</button><button type="button" class="sel-pill ">10+ birds</button><button type="button" class="sel-pill ">20+ birds</button><button type="button" class="sel-pill ">50+ birds</button></div>
            <div class="stepper-row">
              <div class="stepper-box">
                <button type="button" class="step-btn" id="btnStepDec" aria-label="Decrease">−</button>
                <span class="step-val" id="stepValLabel">1+ birds</span>
                <button type="button" class="step-btn" id="btnStepInc" aria-label="Increase">+</button>
              </div>
              <span style="font-size:12px;color:var(--muted);font-weight:700;" id="stepHelperNote">Live bird count ke hisaab se quote.</span>
            </div>
          </div>

          <div>
            <span class="step-label" id="lblStep3">3. Handover Mode</span>
            <div class="pill-group" id="calcModePills"><button type="button" class="sel-pill forest active">Farm Pickup</button><button type="button" class="sel-pill forest ">Local Delivery</button></div>
          </div>

          <div class="input-grid">
            <input type="text" id="custName" class="field" placeholder="Aapka Naam (Optional)">
            <input type="text" id="custNote" class="field" placeholder="Landmark / Note / Preferred Time">
          </div>

          <div class="total-bar">
            <div>
              <div class="total-sub" id="lblTotalSub">Estimated Total (Final on Live Weighing)</div>
              <div class="total-amt" id="lblTotalAmt">Custom Bulk</div>
            </div>
            <span class="sec-tag" id="lblSelectedBadge">Live Desi Murga</span>
          </div>

          <div class="msg-preview-box" id="waPreviewBox">Namaste Desi Kukrukuk!
Mujhe 1+ birds Live Desi Murga chahiye.
Estimated Total: Custom Bulk
Mode: Farm Pickup
Kripya confirm live rate aur availability batayein.</div>

          <div class="calc-actions">
            <button type="button" class="btn-wa" id="btnSendCalcWa" style="min-height:50px;">
              <span id="lblSendCalcWa">Send Order on WhatsApp</span>
            </button>
            <button type="button" class="btn-copy" id="btnCopyCalcMsg">Copy Order Message</button>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         5. WHY KUKRUKUK (TRUST STRIP)
    ==================================================================== -->
    <section class="section" id="why">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-kicker" id="whyKicker">Farm Promise</div>
            <h2 class="sec-title" id="whyTitle">Why Kukrukuk</h2>
          </div>
        </div>
        <div class="trust-grid" id="trustGrid"><div class="trust-card"><div class="trust-icon">🌾</div><div class="trust-title">Free-Range Grain Fed</div><div class="trust-desc">Khule gaon mein natural dana khate hue swasth birds.</div></div><div class="trust-card"><div class="trust-icon">🐓</div><div class="trust-title">Active &amp; Healthy Stock</div><div class="trust-desc">Sirf tandurust aur active live murga, murgi aur chuze.</div></div><div class="trust-card"><div class="trust-icon">⚖️</div><div class="trust-title">Honest Live Weighing</div><div class="trust-desc">Aapke saamne zinda bird ka sahi weight aur clear rate.</div></div><div class="trust-card"><div class="trust-icon">🥚</div><div class="trust-title">Fresh Daily Eggs</div><div class="trust-desc">Rozana subah collect kiye gaye organic desi brown ande.</div></div></div>
      </div>
    </section>

    <!-- ===================================================================
         6. FARM PHOTO GALLERY WITH LIGHTBOX
    ==================================================================== -->
    <section class="section" id="gallery">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-kicker" id="galKicker">Our Village Farm</div>
            <h2 class="sec-title" id="galTitle">Farm Photo Gallery</h2>
          </div>
          <span class="sec-tag" id="galHint">Tap Photo to Zoom</span>
        </div>
        <div class="gallery-grid" id="galleryGrid"><button type="button" class="gal-tile"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22mSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23EA580C%22%2F%3E%3Cstop%20offset%3D%2248%25%22%20stop-color%3D%22%23FBBF24%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23FEF3C7%22%2F%3E%20%3C%2FlinearGradient%3E%20%3ClinearGradient%20id%3D%22mBody%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%221%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23B45309%22%2F%3E%3Cstop%20offset%3D%2255%25%22%20stop-color%3D%22%239A3412%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23451A03%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23mSky)%22%2F%3E%20%3Ccircle%20cx%3D%22490%22%20cy%3D%22115%22%20r%3D%2278%22%20fill%3D%22%23FFFBEB%22%20opacity%3D%220.72%22%2F%3E%20%3Cpath%20d%3D%22M0%20325%20Q180%20270%20380%20315%20T640%20295%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2365A30D%22%2F%3E%20%3Cpath%20d%3D%22M0%20355%20Q240%20325%20460%20350%20T640%20335%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2315803D%22%2F%3E%20%3Cg%20stroke%3D%22%2378350F%22%20stroke-width%3D%228%22%20opacity%3D%220.5%22%3E%20%3Cline%20x1%3D%2265%22%20y1%3D%22265%22%20x2%3D%2265%22%20y2%3D%22345%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22265%22%20x2%3D%22165%22%20y2%3D%22345%22%2F%3E%20%3Cline%20x1%3D%220%22%20y1%3D%22286%22%20x2%3D%22640%22%20y2%3D%22286%22%2F%3E%3Cline%20x1%3D%220%22%20y1%3D%22316%22%20x2%3D%22640%22%20y2%3D%22316%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22410%22%20rx%3D%22135%22%20ry%3D%2218%22%20fill%3D%22%23052E16%22%20opacity%3D%220.4%22%2F%3E%20%3Cpath%20d%3D%22M248%20258%20C142%20172%2C%20114%2078%2C%20206%2072%20C158%20118%2C%20174%20190%2C%20264%20246%20Z%22%20fill%3D%22%23065F46%22%2F%3E%20%3Cpath%20d%3D%22M236%20274%20C112%20218%2C%2088%20126%2C%20172%20108%20C136%20154%2C%20158%20218%2C%20254%20264%20Z%22%20fill%3D%22%230F766E%22%2F%3E%20%3Cg%20stroke%3D%22%23D97706%22%20stroke-width%3D%2211%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22308%22%20y1%3D%22338%22%20x2%3D%22300%22%20y2%3D%22406%22%2F%3E%3Cline%20x1%3D%22348%22%20y1%3D%22338%22%20x2%3D%22358%22%20y2%3D%22406%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22316%22%20cy%3D%22282%22%20rx%3D%2292%22%20ry%3D%2268%22%20transform%3D%22rotate(-10%20316%20282)%22%20fill%3D%22url(%23mBody)%22%2F%3E%20%3Cpath%20d%3D%22M342%20238%20C352%20172%2C%20372%20134%2C%20402%20132%20C422%20132%2C%20430%20168%2C%20416%20238%20C402%20276%2C%20356%20282%2C%20342%20238%20Z%22%20fill%3D%22%23EA580C%22%2F%3E%20%3Cpath%20d%3D%22M372%20136%20C368%20102%2C%20390%2090%2C%20400%20116%20C408%2086%2C%20432%2088%2C%20432%20118%20C446%2098%2C%20462%20112%2C%20448%20138%20Z%22%20fill%3D%22%23DC2626%22%2F%3E%20%3Cpolygon%20points%3D%22426%2C140%20462%2C150%20426%2C162%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%22412%22%20cy%3D%22140%22%20r%3D%227.5%22%20fill%3D%22%23FEF08A%22%2F%3E%3Ccircle%20cx%3D%22414%22%20cy%3D%22140%22%20r%3D%223.8%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E" alt="Free-Range Desi Murga"><span class="gal-cap">Free-Range Desi Murga</span></button><button type="button" class="gal-tile"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22hnSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FDE68A%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23E7E5E4%22%2F%3E%20%3C%2FlinearGradient%3E%20%3ClinearGradient%20id%3D%22hnBody%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%221%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23B45309%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23451A03%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23hnSky)%22%2F%3E%20%3Ccircle%20cx%3D%22515%22%20cy%3D%2295%22%20r%3D%2252%22%20fill%3D%22%23FACC15%22%20opacity%3D%220.78%22%2F%3E%20%3Cpath%20d%3D%22M0%20320%20Q240%20285%20480%20320%20T640%20305%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%234D7C0F%22%2F%3E%20%3Crect%20x%3D%220%22%20y%3D%22345%22%20width%3D%22640%22%20height%3D%22135%22%20fill%3D%22%233F6212%22%2F%3E%20%3Cellipse%20cx%3D%22315%22%20cy%3D%22402%22%20rx%3D%22125%22%20ry%3D%2217%22%20fill%3D%22%231A2E05%22%20opacity%3D%220.45%22%2F%3E%20%3Cg%20stroke%3D%22%23D97706%22%20stroke-width%3D%2210%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22294%22%20y1%3D%22332%22%20x2%3D%22288%22%20y2%3D%22396%22%2F%3E%3Cline%20x1%3D%22336%22%20y1%3D%22332%22%20x2%3D%22342%22%20y2%3D%22396%22%2F%3E%20%3C%2Fg%3E%20%3Cpath%20d%3D%22M236%20270%20C172%20226%2C%20174%20176%2C%20226%20186%20C216%20220%2C%20232%20244%2C%20264%20258%20Z%22%20fill%3D%22%2378350F%22%2F%3E%20%3Cellipse%20cx%3D%22312%22%20cy%3D%22286%22%20rx%3D%2298%22%20ry%3D%2272%22%20fill%3D%22url(%23hnBody)%22%2F%3E%20%3Cg%20fill%3D%22%23FEF3C7%22%20opacity%3D%220.65%22%3E%20%3Ccircle%20cx%3D%22282%22%20cy%3D%22286%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22306%22%20cy%3D%22276%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22330%22%20cy%3D%22288%22%20r%3D%225%22%2F%3E%20%3Ccircle%20cx%3D%22298%22%20cy%3D%22306%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22324%22%20cy%3D%22310%22%20r%3D%225%22%2F%3E%3Ccircle%20cx%3D%22348%22%20cy%3D%22298%22%20r%3D%225%22%2F%3E%20%3C%2Fg%3E%20%3Cpath%20d%3D%22M354%20252%20C366%20196%2C%20386%20168%2C%20412%20170%20C432%20172%2C%20438%20208%2C%20420%20260%20Z%22%20fill%3D%22%23C2410C%22%2F%3E%20%3Cpath%20d%3D%22M390%20172%20C392%20152%2C%20408%20150%2C%20412%20166%20C420%20152%2C%20434%20156%2C%20428%20174%20Z%22%20fill%3D%22%23DC2626%22%2F%3E%20%3Cpolygon%20points%3D%22430%2C186%20456%2C194%20428%2C204%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%22416%22%20cy%3D%22186%22%20r%3D%226.5%22%20fill%3D%22%23FDE047%22%2F%3E%3Ccircle%20cx%3D%22418%22%20cy%3D%22186%22%20r%3D%223.2%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E" alt="Live Adult Desi Murgi"><span class="gal-cap">Live Adult Desi Murgi</span></button><button type="button" class="gal-tile"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3CradialGradient%20id%3D%22kBg%22%20cx%3D%2250%25%22%20cy%3D%2246%25%22%20r%3D%2260%25%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23881337%22%2F%3E%3Cstop%20offset%3D%2265%25%22%20stop-color%3D%22%234C0519%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%2309090B%22%2F%3E%20%3C%2FradialGradient%3E%20%3ClinearGradient%20id%3D%22kTail%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%221%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%230F766E%22%2F%3E%3Cstop%20offset%3D%2255%25%22%20stop-color%3D%22%23581C87%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%2309090B%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23kBg)%22%2F%3E%20%3Ccircle%20cx%3D%22320%22%20cy%3D%22240%22%20r%3D%22175%22%20fill%3D%22none%22%20stroke%3D%22%23F59E0B%22%20stroke-width%3D%224%22%20opacity%3D%220.55%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22408%22%20rx%3D%22130%22%20ry%3D%2216%22%20fill%3D%22%23000%22%20opacity%3D%220.5%22%2F%3E%20%3Cpath%20d%3D%22M250%20256%20C154%20176%2C%20134%2094%2C%20218%2082%20C174%20126%2C%20188%20192%2C%20266%20244%20Z%22%20fill%3D%22url(%23kTail)%22%2F%3E%20%3Cg%20stroke%3D%22%2327272A%22%20stroke-width%3D%2211%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22308%22%20y1%3D%22334%22%20x2%3D%22302%22%20y2%3D%22404%22%2F%3E%3Cline%20x1%3D%22348%22%20y1%3D%22334%22%20x2%3D%22358%22%20y2%3D%22404%22%2F%3E%20%3C%2Fg%3E%20%3Cellipse%20cx%3D%22318%22%20cy%3D%22280%22%20rx%3D%2290%22%20ry%3D%2266%22%20transform%3D%22rotate(-10%20318%20280)%22%20fill%3D%22%2318181B%22%20stroke%3D%22%23F59E0B%22%20stroke-width%3D%222.5%22%2F%3E%20%3Cpath%20d%3D%22M342%20238%20C354%20174%2C%20372%20138%2C%20402%20136%20C424%20136%2C%20430%20172%2C%20416%20238%20C402%20276%2C%20356%20282%2C%20342%20238%20Z%22%20fill%3D%22%2318181B%22%20stroke%3D%22%23A855F7%22%20stroke-width%3D%222%22%2F%3E%20%3Cpath%20d%3D%22M374%20140%20C370%20108%2C%20392%2094%2C%20402%20120%20C410%2090%2C%20434%2092%2C%20434%20122%20C448%20102%2C%20462%20116%2C%20450%20142%20Z%22%20fill%3D%22%234C1D95%22%2F%3E%20%3Cpolygon%20points%3D%22426%2C144%20460%2C152%20426%2C164%22%20fill%3D%22%2352525B%22%2F%3E%20%3Ccircle%20cx%3D%22412%22%20cy%3D%22144%22%20r%3D%227%22%20fill%3D%22%23FACC15%22%2F%3E%3Ccircle%20cx%3D%22414%22%20cy%3D%22144%22%20r%3D%223.2%22%20fill%3D%22%2309090B%22%2F%3E%20%3C%2Fsvg%3E" alt="Live Kadaknath Special"><span class="gal-cap">Live Kadaknath Special</span></button><button type="button" class="gal-tile"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22eBg%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FEF3C7%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23D97706%22%2F%3E%20%3C%2FlinearGradient%3E%20%3CradialGradient%20id%3D%22eggR%22%20cx%3D%2235%25%22%20cy%3D%2230%25%22%20r%3D%2270%25%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FED7AA%22%2F%3E%3Cstop%20offset%3D%2255%25%22%20stop-color%3D%22%23C2410C%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%237C2D12%22%2F%3E%20%3C%2FradialGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23eBg)%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22414%22%20rx%3D%22205%22%20ry%3D%2226%22%20fill%3D%22%23451A03%22%20opacity%3D%220.28%22%2F%3E%20%3Cg%20stroke%3D%22%23FBBF24%22%20stroke-width%3D%226%22%20stroke-linecap%3D%22round%22%3E%20%3Cline%20x1%3D%22120%22%20y1%3D%22242%22%20x2%3D%22520%22%20y2%3D%22232%22%2F%3E%3Cline%20x1%3D%22138%22%20y1%3D%22230%22%20x2%3D%22498%22%20y2%3D%22250%22%2F%3E%20%3C%2Fg%3E%20%3Cg%3E%20%3Cellipse%20cx%3D%22235%22%20cy%3D%22212%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(-14%20235%20212)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22192%22%20rx%3D%2246%22%20ry%3D%2262%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22405%22%20cy%3D%22212%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(14%20405%20212)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22190%22%20cy%3D%22242%22%20rx%3D%2242%22%20ry%3D%2254%22%20transform%3D%22rotate(-24%20190%20242)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22278%22%20cy%3D%22238%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(-5%20278%20238)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22364%22%20cy%3D%22238%22%20rx%3D%2244%22%20ry%3D%2258%22%20transform%3D%22rotate(6%20364%20238)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3Cellipse%20cx%3D%22450%22%20cy%3D%22242%22%20rx%3D%2242%22%20ry%3D%2254%22%20transform%3D%22rotate(24%20450%20242)%22%20fill%3D%22url(%23eggR)%22%2F%3E%20%3C%2Fg%3E%20%3Cpath%20d%3D%22M116%20250%20L524%20250%20L468%20402%20Q320%20426%20172%20402%20Z%22%20fill%3D%22%2392400E%22%2F%3E%20%3Cg%20stroke%3D%22%23F59E0B%22%20stroke-width%3D%224%22%20opacity%3D%220.55%22%3E%20%3Cline%20x1%3D%22134%22%20y1%3D%22290%22%20x2%3D%22506%22%20y2%3D%22290%22%2F%3E%3Cline%20x1%3D%22150%22%20y1%3D%22330%22%20x2%3D%22490%22%20y2%3D%22330%22%2F%3E%3Cline%20x1%3D%22166%22%20y1%3D%22370%22%20x2%3D%22474%22%20y2%3D%22370%22%2F%3E%20%3C%2Fg%3E%20%3Crect%20x%3D%22104%22%20y%3D%22236%22%20width%3D%22432%22%20height%3D%2226%22%20rx%3D%2213%22%20fill%3D%22%23D97706%22%20stroke%3D%22%23FDE68A%22%20stroke-width%3D%222%22%2F%3E%20%3C%2Fsvg%3E" alt="Fresh Desi Brown Eggs"><span class="gal-cap">Fresh Desi Brown Eggs</span></button><button type="button" class="gal-tile"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22cSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23FEF08A%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23FB923C%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23cSky)%22%2F%3E%20%3Cpath%20d%3D%22M0%20315%20Q320%20250%20640%20315%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%234D7C0F%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22362%22%20rx%3D%22235%22%20ry%3D%2274%22%20fill%3D%22%2378350F%22%2F%3E%20%3Cellipse%20cx%3D%22320%22%20cy%3D%22348%22%20rx%3D%22210%22%20ry%3D%2252%22%20fill%3D%22%23D97706%22%2F%3E%20%3Cg%3E%20%3Ccircle%20cx%3D%22230%22%20cy%3D%22300%22%20r%3D%2248%22%20fill%3D%22%23FACC15%22%2F%3E%3Ccircle%20cx%3D%22262%22%20cy%3D%22258%22%20r%3D%2234%22%20fill%3D%22%23FDE047%22%2F%3E%20%3Cpolygon%20points%3D%22292%2C254%20314%2C262%20292%2C270%22%20fill%3D%22%23EA580C%22%2F%3E%3Ccircle%20cx%3D%22274%22%20cy%3D%22254%22%20r%3D%224.2%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fg%3E%20%3Cg%3E%20%3Ccircle%20cx%3D%22410%22%20cy%3D%22308%22%20r%3D%2244%22%20fill%3D%22%23F59E0B%22%2F%3E%3Ccircle%20cx%3D%22378%22%20cy%3D%22270%22%20r%3D%2230%22%20fill%3D%22%23FBBF24%22%2F%3E%20%3Cpolygon%20points%3D%22350%2C266%20330%2C274%20350%2C282%22%20fill%3D%22%23EA580C%22%2F%3E%3Ccircle%20cx%3D%22366%22%20cy%3D%22266%22%20r%3D%224%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fg%3E%20%3Cg%3E%20%3Ccircle%20cx%3D%22320%22%20cy%3D%22326%22%20r%3D%2240%22%20fill%3D%22%23FDE047%22%2F%3E%3Ccircle%20cx%3D%22320%22%20cy%3D%22288%22%20r%3D%2228%22%20fill%3D%22%23FEF08A%22%2F%3E%20%3Cpolygon%20points%3D%22344%2C286%20362%2C292%20344%2C298%22%20fill%3D%22%23EA580C%22%2F%3E%3Ccircle%20cx%3D%22332%22%20cy%3D%22284%22%20r%3D%223.6%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fg%3E%20%3C%2Fsvg%3E" alt="Healthy Desi Chicks"><span class="gal-cap">Healthy Desi Chicks</span></button><button type="button" class="gal-tile"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20640%20480%22%3E%20%3Cdefs%3E%20%3ClinearGradient%20id%3D%22fSky%22%20x1%3D%220%22%20y1%3D%220%22%20x2%3D%220%22%20y2%3D%221%22%3E%20%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%23F59E0B%22%2F%3E%3Cstop%20offset%3D%2250%25%22%20stop-color%3D%22%23FED7AA%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23FEF3C7%22%2F%3E%20%3C%2FlinearGradient%3E%20%3C%2Fdefs%3E%20%3Crect%20width%3D%22640%22%20height%3D%22480%22%20fill%3D%22url(%23fSky)%22%2F%3E%20%3Ccircle%20cx%3D%22515%22%20cy%3D%2295%22%20r%3D%2256%22%20fill%3D%22%23FFFBEB%22%20opacity%3D%220.8%22%2F%3E%20%3Cpath%20d%3D%22M0%20280%20Q180%20220%20360%20265%20T640%20245%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2384CC16%22%2F%3E%20%3Cpath%20d%3D%22M0%20325%20Q260%20295%20640%20330%20L640%20480%20L0%20480%20Z%22%20fill%3D%22%2315803D%22%2F%3E%20%3Cg%20transform%3D%22translate(80%2C%20165)%20scale(0.6)%22%3E%20%3Cellipse%20cx%3D%22200%22%20cy%3D%22280%22%20rx%3D%2275%22%20ry%3D%2252%22%20fill%3D%22%239A3412%22%2F%3E%20%3Cpath%20d%3D%22M240%20250%20C255%20190%2C%20275%20170%2C%20295%20175%20C308%20180%2C%20305%20220%2C%20285%20260%20Z%22%20fill%3D%22%23EA580C%22%2F%3E%20%3Cpolygon%20points%3D%22302%2C182%20325%2C188%20302%2C196%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Cline%20x1%3D%22185%22%20y1%3D%22325%22%20x2%3D%22180%22%20y2%3D%22375%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%2210%22%2F%3E%20%3Cline%20x1%3D%22220%22%20y1%3D%22325%22%20x2%3D%22225%22%20y2%3D%22375%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%2210%22%2F%3E%20%3C%2Fg%3E%20%3Cg%20transform%3D%22translate(240%2C%20185)%20scale(0.54)%22%3E%20%3Cellipse%20cx%3D%22200%22%20cy%3D%22280%22%20rx%3D%2278%22%20ry%3D%2255%22%20fill%3D%22%23B45309%22%2F%3E%20%3Cpolygon%20points%3D%22306%2C204%20328%2C210%20306%2C218%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Cline%20x1%3D%22185%22%20y1%3D%22325%22%20x2%3D%22182%22%20y2%3D%22375%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%2210%22%2F%3E%20%3Cline%20x1%3D%22220%22%20y1%3D%22325%22%20x2%3D%22224%22%20y2%3D%22375%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%2210%22%2F%3E%20%3C%2Fg%3E%20%3Cg%20transform%3D%22translate(380%2C%20175)%20scale(0.58)%22%3E%20%3Cellipse%20cx%3D%22200%22%20cy%3D%22280%22%20rx%3D%2272%22%20ry%3D%2250%22%20fill%3D%22%2318181B%22%20stroke%3D%22%23F59E0B%22%20stroke-width%3D%223%22%2F%3E%20%3Cpolygon%20points%3D%22298%2C190%20322%2C196%20298%2C204%22%20fill%3D%22%2352525B%22%2F%3E%20%3Cline%20x1%3D%22185%22%20y1%3D%22325%22%20x2%3D%22180%22%20y2%3D%22375%22%20stroke%3D%22%2327272A%22%20stroke-width%3D%2210%22%2F%3E%20%3Cline%20x1%3D%22220%22%20y1%3D%22325%22%20x2%3D%22225%22%20y2%3D%22375%22%20stroke%3D%22%2327272A%22%20stroke-width%3D%2210%22%2F%3E%20%3C%2Fg%3E%20%3C%2Fsvg%3E" alt="Morning Village Farm Flock"><span class="gal-cap">Morning Village Farm Flock</span></button></div>
      </div>
    </section>

    <!-- ===================================================================
         7. FAQ ACCORDION
    ==================================================================== -->
    <section class="section" id="faq">
      <div class="container">
        <div class="sec-head">
          <div>
            <div class="sec-kicker" id="faqKicker">Sawal Jawab</div>
            <h2 class="sec-title" id="faqTitle">Frequently Asked Questions</h2>
          </div>
        </div>
        <div class="faq-list" id="faqList"><div class="faq-item open"><button type="button" class="faq-q"><span>Kya Kukrukuk par sirf live (zinda) birds milte hain?</span><span class="faq-chev">▼</span></button><div class="faq-a">Haan, Kukrukuk sirf live desi birds (murga, murgi, kadaknath), fresh desi brown eggs aur healthy chicks hi bechta hai.</div></div><div class="faq-item "><button type="button" class="faq-q"><span>Desi ande kitne taaze hote hain?</span><span class="faq-chev">▼</span></button><div class="faq-a">Sabhi brown eggs rozana subah farm se collect kiye jate hain taaki aapko bilkul taaze organic ande milein.</div></div><div class="faq-item "><button type="button" class="faq-q"><span>Chicks (chuze) ke liye pre-booking karni hoti hai kya?</span><span class="faq-chev">▼</span></button><div class="faq-a">Haan, vaccinated desi chicks batch ke hisaab se milte hain, isliye advance WhatsApp booking best rehti hai.</div></div><div class="faq-item "><button type="button" class="faq-q"><span>Live weighing pickup par kaise hoti hai?</span><span class="faq-chev">▼</span></button><div class="faq-a">Farm pickup ya local delivery par aapke saamne zinda bird ka sahi weight karke final price bataya jata hai.</div></div><div class="faq-item "><button type="button" class="faq-q"><span>Local delivery ka timing kya rehta hai?</span><span class="faq-chev">▼</span></button><div class="faq-a">Subah aur shaam farm timing ke andar local delivery slot WhatsApp par confirm kiya jata hai.</div></div></div>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       8. FOOTER
  ====================================================================== -->
  <footer class="site-footer">
    <div class="container">
      <div class="footer-emblem" id="ftrLogo"><img src="data:image/svg+xml;charset=utf-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20120%20120%22%3E%20%3Crect%20width%3D%22120%22%20height%3D%22120%22%20rx%3D%2228%22%20fill%3D%22%23C2410C%22%2F%3E%20%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%22104%22%20height%3D%22104%22%20rx%3D%2222%22%20fill%3D%22none%22%20stroke%3D%22%23FEF3C7%22%20stroke-width%3D%223%22%20stroke-dasharray%3D%226%204%22%2F%3E%20%3Cpath%20d%3D%22M30%2078%20C30%2050%2C%2052%2042%2C%2067%2054%20C75%2040%2C%2088%2043%2C%2088%2055%20C96%2062%2C%2090%2080%2C%2072%2086%20C54%2090%2C%2034%2086%2C%2030%2078%20Z%22%20fill%3D%22%23FFF9F0%22%2F%3E%20%3Cpath%20d%3D%22M68%2042%20C70%2028%2C%2082%2026%2C%2085%2037%20C91%2031%2C%2098%2037%2C%2092%2048%20Z%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Cpolygon%20points%3D%2289%2C48%20103%2C54%2089%2C59%22%20fill%3D%22%23F59E0B%22%2F%3E%20%3Ccircle%20cx%3D%2280%22%20cy%3D%2247%22%20r%3D%223.2%22%20fill%3D%22%23291C12%22%2F%3E%20%3C%2Fsvg%3E" alt="Desi Kukrukuk"></div>
      <div class="footer-brand" id="ftrBrandName">Desi Kukrukuk</div>
      <div class="footer-meta" id="ftrMeta">near bhuasuni • 6:00 AM – 7:00 PM</div>
      <div class="footer-links">
        <a href="#rates" id="ftrLinkRates">Rate List</a>
        <a href="#order" id="ftrLinkOrder">Order Calculator</a>
        <a href="#gallery" id="ftrLinkGal">Gallery</a>
        <a href="#faq" id="ftrLinkFaq">FAQ</a>
      </div>
      <div>
        <button type="button" class="btn-wa" id="ftrWaBtn" style="min-height:44px;margin:0 auto;">
          <span id="ftrWaLabel">Order on WhatsApp</span>
        </button>
      </div>
      <div style="margin-top:14px;font-size:12px;color:#C4AE96;" id="ftrCopy">© 2026 Desi Kukrukuk • Live Desi Birds, Fresh Eggs &amp; Chicks Only.</div>
      <div>
        <button type="button" class="btn-owner-subtle" id="btnOpenOwner">
          ⚙️ Owner: Edit &amp; Download Website
        </button>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       9. FLOATING WHATSAPP & MOBILE STICKY BAR
  ====================================================================== -->
  <button type="button" class="wa-fab" id="fabWaBtn" aria-label="Chat on WhatsApp">
    <svg width="28" height="28" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
      <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38c1.45.79 3.08 1.21 4.74 1.21 5.46 0 9.91-4.45 9.91-9.91S17.5 2 12.04 2zm5.82 14.08c-.24.68-1.42 1.3-1.95 1.38-.5.08-1.13.11-1.82-.11-.42-.14-.96-.31-1.65-.61-2.9-1.25-4.79-4.17-4.94-4.37-.14-.2-1.18-1.57-1.18-2.99 0-1.43.75-2.13 1.01-2.42.27-.29.59-.36.79-.36.2 0 .4 0 .57.01.18.01.43-.07.67.51.25.6.84 2.05.91 2.2.07.15.12.32.02.52-.1.2-.15.32-.3.49-.15.17-.31.39-.44.52-.15.15-.3.31-.13.6.17.3.76 1.25 1.63 2.03 1.12 1 2.06 1.31 2.36 1.46.3.15.47.12.64-.07.17-.2.74-.86.94-1.16.2-.3.4-.25.67-.15.27.1 1.73.82 2.02.97.3.15.49.22.57.34.07.13.07.72-.17 1.4z"></path>
    </svg>
  </button>

  <div class="mobile-bar">
    <button type="button" class="btn-wa" id="mobWaBtn" style="min-height:44px;font-size:13px;padding:0 10px;">
      💬 <span id="mobWaLabel">Order on WhatsApp</span>
    </button>
    <a href="#order" class="btn-outline" style="min-height:44px;font-size:13px;padding:0 10px;">
      🧮 <span id="mobCalcLabel">Order Calculator</span>
    </a>
  </div>

  <!-- LIGHTBOX MODAL -->
  <div id="lightboxModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-label="Gallery Zoom">
    <div class="lightbox-inner">
      <button type="button" class="btn-close" id="btnCloseLb" style="align-self:flex-end;" aria-label="Close">✕</button>
      <img id="lbImg" alt="Kukrukuk Farm Preview">
      <div class="lightbox-nav">
        <button type="button" class="btn-sm-outline" id="btnLbPrev">← Prev</button>
        <span id="lbCap" style="text-align:center;"></span>
        <button type="button" class="btn-sm-outline" id="btnLbNext">Next →</button>
      </div>
    </div>
  </div>

  <!-- SAFE WHATSAPP FALLBACK MODAL -->
  <div id="noNumModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="noNumTitle">
    <div class="modal-card" style="max-width:480px;">
      <div class="modal-head">
        <h2 id="noNumTitle">Order Message Ready</h2>
        <button type="button" class="btn-close" id="btnCloseNoNum" aria-label="Close">✕</button>
      </div>
      <div class="modal-body">
        <p id="noNumDesc" style="font-size:13px;color:var(--espresso-mid);"></p>
        <div class="msg-preview-box" id="noNumMsgBox"></div>
        <div style="display:flex;flex-wrap:wrap;gap:8px;">
          <button type="button" class="btn-wa" id="btnCopyNoNum" style="flex:1;min-height:44px;">Copy Message</button>
          <button type="button" class="btn-outline" id="btnOpenOwnerFromHelper" style="min-height:44px;">Owner Settings</button>
        </div>
      </div>
    </div>
  </div>

  <!-- OWNER STUDIO MODAL -->
  <div id="ownerModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="ownerTitle">
    <div class="modal-card">
      <div class="modal-head">
        <h2 id="ownerTitle">⚙️ Owner: Edit &amp; Download Website</h2>
        <button type="button" class="btn-close" id="btnCloseOwner" aria-label="Close">✕</button>
      </div>
      <div class="owner-tabs" role="tablist">
        <button type="button" class="owner-tab-btn" data-otab="shop">Shop &amp; WhatsApp</button>
        <button type="button" class="owner-tab-btn active" data-otab="rates">Rates &amp; Stock</button>
        <button type="button" class="owner-tab-btn" data-otab="photos">Photos</button>
        <button type="button" class="owner-tab-btn" data-otab="bio">Bio &amp; Export</button>
      </div>
      <div class="modal-body" id="ownerBody"><div class="owner-row"><div style="display: flex; gap: 8px; align-items: center;"><input class="field" style="min-height: 38px;"><button type="button" class="btn-sm-outline" style="color: rgb(185, 28, 28);">Delete</button></div><div style="display: flex; flex-wrap: wrap; gap: 8px;"><input type="number" class="field" style="max-width: 110px; min-height: 38px;"><select class="field" style="max-width: 110px; min-height: 38px;"><option value="kg">kg</option><option value="egg">egg</option><option value="chick">chick</option><option value="bulk">bulk</option></select><select class="field" style="max-width: 135px; min-height: 38px;"><option value="available">Available</option><option value="limited">Limited</option><option value="out_of_stock">Out of Stock</option></select></div></div><div class="owner-row"><div style="display: flex; gap: 8px; align-items: center;"><input class="field" style="min-height: 38px;"><button type="button" class="btn-sm-outline" style="color: rgb(185, 28, 28);">Delete</button></div><div style="display: flex; flex-wrap: wrap; gap: 8px;"><input type="number" class="field" style="max-width: 110px; min-height: 38px;"><select class="field" style="max-width: 110px; min-height: 38px;"><option value="kg">kg</option><option value="egg">egg</option><option value="chick">chick</option><option value="bulk">bulk</option></select><select class="field" style="max-width: 135px; min-height: 38px;"><option value="available">Available</option><option value="limited">Limited</option><option value="out_of_stock">Out of Stock</option></select></div></div><div class="owner-row"><div style="display: flex; gap: 8px; align-items: center;"><input class="field" style="min-height: 38px;"><button type="button" class="btn-sm-outline" style="color: rgb(185, 28, 28);">Delete</button></div><div style="display: flex; flex-wrap: wrap; gap: 8px;"><input type="number" class="field" style="max-width: 110px; min-height: 38px;"><select class="field" style="max-width: 110px; min-height: 38px;"><option value="kg">kg</option><option value="egg">egg</option><option value="chick">chick</option><option value="bulk">bulk</option></select><select class="field" style="max-width: 135px; min-height: 38px;"><option value="available">Available</option><option value="limited">Limited</option><option value="out_of_stock">Out of Stock</option></select></div></div><button type="button" class="btn-sm-dark" style="align-self: flex-start;">+ Add Live Item</button></div>
      <div class="modal-foot">
        <button type="button" class="btn-sm-outline" id="btnOwnerSave">💾 Save Preview</button>
        <button type="button" class="btn-wa" id="btnOwnerDownload" style="min-height:42px;font-size:13.5px;">⬇️ Download Ready index.html</button>
      </div>
    </div>
  </div>

  <div id="toast" class="toast">Preview saved!</div>

  <!-- =====================================================================
       SAFE JSON CONFIG EMBED (DEFAULT WHATSAPP IS EMPTY "")
  ====================================================================== -->
  <script id="kk-config" type="application/json">
  {
  "brandName": "Desi Kukrukuk",
  "tagline": "Gaon Ke Taaza Live Desi Murga, Anda Aur Chuze — Seedhe Farm Se",
  "location": "near bhuasuni",
  "hours": "6:00 AM – 7:00 PM",
  "whatsapp": "8114958691",
  "defaultLang": "hinglish",
  "heroCustomImg": "",
  "galleryCustomImgs": {},
  "products": [
    {
      "id": "murga",
      "name": "Live Desi Murga",
      "sub": "Free-Range Rooster",
      "desc": "Active, grain-fed free-range live desi rooster.",
      "price": 1000,
      "unit": "bulk",
      "status": "limited",
      "imgKey": "murga",
      "customImg": ""
    },
    {
      "id": "murgi",
      "name": "Live Desi Murgi",
      "sub": "Adult Country Hen",
      "desc": "Healthy adult desi hen raised on natural farm feed.",
      "price": 420,
      "unit": "kg",
      "status": "available",
      "imgKey": "murgi",
      "customImg": ""
    },
    {
      "id": "eggs",
      "name": "Fresh Desi Brown Eggs (Anda)",
      "sub": "Collected Daily",
      "desc": "Fresh organic brown country eggs from free-range hens.",
      "price": 12,
      "unit": "egg",
      "status": "out_of_stock",
      "imgKey": "eggs",
      "customImg": ""
    }
  ]
}
  </script>

  <script>
    /* =====================================================================
       1. 6 RICHLY ILLUSTRATED INLINE SVG ARTWORKS (100% Offline-Ready)
    ====================================================================== */
    function toSvgUri(raw) {
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(raw.replace(/\s+/g, " ").trim());
    }

    const SVG_ART = {
      emblem: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120">
          <rect width="120" height="120" rx="28" fill="#C2410C"/>
          <rect x="8" y="8" width="104" height="104" rx="22" fill="none" stroke="#FEF3C7" stroke-width="3" stroke-dasharray="6 4"/>
          <path d="M30 78 C30 50, 52 42, 67 54 C75 40, 88 43, 88 55 C96 62, 90 80, 72 86 C54 90, 34 86, 30 78 Z" fill="#FFF9F0"/>
          <path d="M68 42 C70 28, 82 26, 85 37 C91 31, 98 37, 92 48 Z" fill="#F59E0B"/>
          <polygon points="89,48 103,54 89,59" fill="#F59E0B"/>
          <circle cx="80" cy="47" r="3.2" fill="#291C12"/>
        </svg>
      `),
      /* 1. Hero / Free-Range Desi Murga in morning village sunlight */
      murga: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
          <defs>
            <linearGradient id="mSky" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#EA580C"/><stop offset="48%" stop-color="#FBBF24"/><stop offset="100%" stop-color="#FEF3C7"/>
            </linearGradient>
            <linearGradient id="mBody" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#B45309"/><stop offset="55%" stop-color="#9A3412"/><stop offset="100%" stop-color="#451A03"/>
            </linearGradient>
          </defs>
          <rect width="640" height="480" fill="url(#mSky)"/>
          <circle cx="490" cy="115" r="78" fill="#FFFBEB" opacity="0.72"/>
          <path d="M0 325 Q180 270 380 315 T640 295 L640 480 L0 480 Z" fill="#65A30D"/>
          <path d="M0 355 Q240 325 460 350 T640 335 L640 480 L0 480 Z" fill="#15803D"/>
          <g stroke="#78350F" stroke-width="8" opacity="0.5">
            <line x1="65" y1="265" x2="65" y2="345"/><line x1="165" y1="265" x2="165" y2="345"/>
            <line x1="0" y1="286" x2="640" y2="286"/><line x1="0" y1="316" x2="640" y2="316"/>
          </g>
          <ellipse cx="320" cy="410" rx="135" ry="18" fill="#052E16" opacity="0.4"/>
          <path d="M248 258 C142 172, 114 78, 206 72 C158 118, 174 190, 264 246 Z" fill="#065F46"/>
          <path d="M236 274 C112 218, 88 126, 172 108 C136 154, 158 218, 254 264 Z" fill="#0F766E"/>
          <g stroke="#D97706" stroke-width="11" stroke-linecap="round">
            <line x1="308" y1="338" x2="300" y2="406"/><line x1="348" y1="338" x2="358" y2="406"/>
          </g>
          <ellipse cx="316" cy="282" rx="92" ry="68" transform="rotate(-10 316 282)" fill="url(#mBody)"/>
          <path d="M342 238 C352 172, 372 134, 402 132 C422 132, 430 168, 416 238 C402 276, 356 282, 342 238 Z" fill="#EA580C"/>
          <path d="M372 136 C368 102, 390 90, 400 116 C408 86, 432 88, 432 118 C446 98, 462 112, 448 138 Z" fill="#DC2626"/>
          <polygon points="426,140 462,150 426,162" fill="#F59E0B"/>
          <circle cx="412" cy="140" r="7.5" fill="#FEF08A"/><circle cx="414" cy="140" r="3.8" fill="#291C12"/>
        </svg>
      `),
      /* 2. Live Adult Desi Murgi */
      murgi: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
          <defs>
            <linearGradient id="hnSky" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#FDE68A"/><stop offset="100%" stop-color="#E7E5E4"/>
            </linearGradient>
            <linearGradient id="hnBody" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#B45309"/><stop offset="100%" stop-color="#451A03"/>
            </linearGradient>
          </defs>
          <rect width="640" height="480" fill="url(#hnSky)"/>
          <circle cx="515" cy="95" r="52" fill="#FACC15" opacity="0.78"/>
          <path d="M0 320 Q240 285 480 320 T640 305 L640 480 L0 480 Z" fill="#4D7C0F"/>
          <rect x="0" y="345" width="640" height="135" fill="#3F6212"/>
          <ellipse cx="315" cy="402" rx="125" ry="17" fill="#1A2E05" opacity="0.45"/>
          <g stroke="#D97706" stroke-width="10" stroke-linecap="round">
            <line x1="294" y1="332" x2="288" y2="396"/><line x1="336" y1="332" x2="342" y2="396"/>
          </g>
          <path d="M236 270 C172 226, 174 176, 226 186 C216 220, 232 244, 264 258 Z" fill="#78350F"/>
          <ellipse cx="312" cy="286" rx="98" ry="72" fill="url(#hnBody)"/>
          <g fill="#FEF3C7" opacity="0.65">
            <circle cx="282" cy="286" r="5"/><circle cx="306" cy="276" r="5"/><circle cx="330" cy="288" r="5"/>
            <circle cx="298" cy="306" r="5"/><circle cx="324" cy="310" r="5"/><circle cx="348" cy="298" r="5"/>
          </g>
          <path d="M354 252 C366 196, 386 168, 412 170 C432 172, 438 208, 420 260 Z" fill="#C2410C"/>
          <path d="M390 172 C392 152, 408 150, 412 166 C420 152, 434 156, 428 174 Z" fill="#DC2626"/>
          <polygon points="430,186 456,194 428,204" fill="#F59E0B"/>
          <circle cx="416" cy="186" r="6.5" fill="#FDE047"/><circle cx="418" cy="186" r="3.2" fill="#291C12"/>
        </svg>
      `),
      /* 3. Live Kadaknath Special */
      kadaknath: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
          <defs>
            <radialGradient id="kBg" cx="50%" cy="46%" r="60%">
              <stop offset="0%" stop-color="#881337"/><stop offset="65%" stop-color="#4C0519"/><stop offset="100%" stop-color="#09090B"/>
            </radialGradient>
            <linearGradient id="kTail" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#0F766E"/><stop offset="55%" stop-color="#581C87"/><stop offset="100%" stop-color="#09090B"/>
            </linearGradient>
          </defs>
          <rect width="640" height="480" fill="url(#kBg)"/>
          <circle cx="320" cy="240" r="175" fill="none" stroke="#F59E0B" stroke-width="4" opacity="0.55"/>
          <ellipse cx="320" cy="408" rx="130" ry="16" fill="#000" opacity="0.5"/>
          <path d="M250 256 C154 176, 134 94, 218 82 C174 126, 188 192, 266 244 Z" fill="url(#kTail)"/>
          <g stroke="#27272A" stroke-width="11" stroke-linecap="round">
            <line x1="308" y1="334" x2="302" y2="404"/><line x1="348" y1="334" x2="358" y2="404"/>
          </g>
          <ellipse cx="318" cy="280" rx="90" ry="66" transform="rotate(-10 318 280)" fill="#18181B" stroke="#F59E0B" stroke-width="2.5"/>
          <path d="M342 238 C354 174, 372 138, 402 136 C424 136, 430 172, 416 238 C402 276, 356 282, 342 238 Z" fill="#18181B" stroke="#A855F7" stroke-width="2"/>
          <path d="M374 140 C370 108, 392 94, 402 120 C410 90, 434 92, 434 122 C448 102, 462 116, 450 142 Z" fill="#4C1D95"/>
          <polygon points="426,144 460,152 426,164" fill="#52525B"/>
          <circle cx="412" cy="144" r="7" fill="#FACC15"/><circle cx="414" cy="144" r="3.2" fill="#09090B"/>
        </svg>
      `),
      /* 4. Fresh Desi Brown Eggs in a woven bamboo basket with hay */
      eggs: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
          <defs>
            <linearGradient id="eBg" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#FEF3C7"/><stop offset="100%" stop-color="#D97706"/>
            </linearGradient>
            <radialGradient id="eggR" cx="35%" cy="30%" r="70%">
              <stop offset="0%" stop-color="#FED7AA"/><stop offset="55%" stop-color="#C2410C"/><stop offset="100%" stop-color="#7C2D12"/>
            </radialGradient>
          </defs>
          <rect width="640" height="480" fill="url(#eBg)"/>
          <ellipse cx="320" cy="414" rx="205" ry="26" fill="#451A03" opacity="0.28"/>
          <g stroke="#FBBF24" stroke-width="6" stroke-linecap="round">
            <line x1="120" y1="242" x2="520" y2="232"/><line x1="138" y1="230" x2="498" y2="250"/>
          </g>
          <g>
            <ellipse cx="235" cy="212" rx="44" ry="58" transform="rotate(-14 235 212)" fill="url(#eggR)"/>
            <ellipse cx="320" cy="192" rx="46" ry="62" fill="url(#eggR)"/>
            <ellipse cx="405" cy="212" rx="44" ry="58" transform="rotate(14 405 212)" fill="url(#eggR)"/>
            <ellipse cx="190" cy="242" rx="42" ry="54" transform="rotate(-24 190 242)" fill="url(#eggR)"/>
            <ellipse cx="278" cy="238" rx="44" ry="58" transform="rotate(-5 278 238)" fill="url(#eggR)"/>
            <ellipse cx="364" cy="238" rx="44" ry="58" transform="rotate(6 364 238)" fill="url(#eggR)"/>
            <ellipse cx="450" cy="242" rx="42" ry="54" transform="rotate(24 450 242)" fill="url(#eggR)"/>
          </g>
          <path d="M116 250 L524 250 L468 402 Q320 426 172 402 Z" fill="#92400E"/>
          <g stroke="#F59E0B" stroke-width="4" opacity="0.55">
            <line x1="134" y1="290" x2="506" y2="290"/><line x1="150" y1="330" x2="490" y2="330"/><line x1="166" y1="370" x2="474" y2="370"/>
          </g>
          <rect x="104" y="236" width="432" height="26" rx="13" fill="#D97706" stroke="#FDE68A" stroke-width="2"/>
        </svg>
      `),
      /* 5. Healthy Desi Chicks pecking on warm ground */
      chicks: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
          <defs>
            <linearGradient id="cSky" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#FEF08A"/><stop offset="100%" stop-color="#FB923C"/>
            </linearGradient>
          </defs>
          <rect width="640" height="480" fill="url(#cSky)"/>
          <path d="M0 315 Q320 250 640 315 L640 480 L0 480 Z" fill="#4D7C0F"/>
          <ellipse cx="320" cy="362" rx="235" ry="74" fill="#78350F"/>
          <ellipse cx="320" cy="348" rx="210" ry="52" fill="#D97706"/>
          <g>
            <circle cx="230" cy="300" r="48" fill="#FACC15"/><circle cx="262" cy="258" r="34" fill="#FDE047"/>
            <polygon points="292,254 314,262 292,270" fill="#EA580C"/><circle cx="274" cy="254" r="4.2" fill="#291C12"/>
          </g>
          <g>
            <circle cx="410" cy="308" r="44" fill="#F59E0B"/><circle cx="378" cy="270" r="30" fill="#FBBF24"/>
            <polygon points="350,266 330,274 350,282" fill="#EA580C"/><circle cx="366" cy="266" r="4" fill="#291C12"/>
          </g>
          <g>
            <circle cx="320" cy="326" r="40" fill="#FDE047"/><circle cx="320" cy="288" r="28" fill="#FEF08A"/>
            <polygon points="344,286 362,292 344,298" fill="#EA580C"/><circle cx="332" cy="284" r="3.6" fill="#291C12"/>
          </g>
        </svg>
      `),
      /* 6. Free-Range Village Farm Flock & morning sunrise */
      flock: toSvgUri(`
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
          <defs>
            <linearGradient id="fSky" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#F59E0B"/><stop offset="50%" stop-color="#FED7AA"/><stop offset="100%" stop-color="#FEF3C7"/>
            </linearGradient>
          </defs>
          <rect width="640" height="480" fill="url(#fSky)"/>
          <circle cx="515" cy="95" r="56" fill="#FFFBEB" opacity="0.8"/>
          <path d="M0 280 Q180 220 360 265 T640 245 L640 480 L0 480 Z" fill="#84CC16"/>
          <path d="M0 325 Q260 295 640 330 L640 480 L0 480 Z" fill="#15803D"/>
          <g transform="translate(80, 165) scale(0.6)">
            <ellipse cx="200" cy="280" rx="75" ry="52" fill="#9A3412"/>
            <path d="M240 250 C255 190, 275 170, 295 175 C308 180, 305 220, 285 260 Z" fill="#EA580C"/>
            <polygon points="302,182 325,188 302,196" fill="#F59E0B"/>
            <line x1="185" y1="325" x2="180" y2="375" stroke="#D97706" stroke-width="10"/>
            <line x1="220" y1="325" x2="225" y2="375" stroke="#D97706" stroke-width="10"/>
          </g>
          <g transform="translate(240, 185) scale(0.54)">
            <ellipse cx="200" cy="280" rx="78" ry="55" fill="#B45309"/>
            <polygon points="306,204 328,210 306,218" fill="#F59E0B"/>
            <line x1="185" y1="325" x2="182" y2="375" stroke="#D97706" stroke-width="10"/>
            <line x1="220" y1="325" x2="224" y2="375" stroke="#D97706" stroke-width="10"/>
          </g>
          <g transform="translate(380, 175) scale(0.58)">
            <ellipse cx="200" cy="280" rx="72" ry="50" fill="#18181B" stroke="#F59E0B" stroke-width="3"/>
            <polygon points="298,190 322,196 298,204" fill="#52525B"/>
            <line x1="185" y1="325" x2="180" y2="375" stroke="#27272A" stroke-width="10"/>
            <line x1="220" y1="325" x2="225" y2="375" stroke="#27272A" stroke-width="10"/>
          </g>
        </svg>
      `)
    };

    /* =====================================================================
       2. FULL TRANSLATIONS — HINGLISH (DEFAULT), ENGLISH, ODIA (100% LIVE)
    ====================================================================== */
    const I18N = {
      hinglish: {
        sub: "Live Desi Farm",
        hdrOrder: "Order",
        heroPill: "100% Free-Range • Live Farm Only",
        heroHeadline: "Kukrukuk — Gaon Ke Taaza Live Desi Murga, Anda Aur Chuze",
        heroSubtitle: "Khule mein pale swasth desi birds, rozana taaze brown ande aur vaccinated chuze — seedhe farm se.",
        chips: ["🌿 100% Free-Range", "🐓 Healthy & Active Birds", "⚖️ Live Weighing"],
        heroWa: "Order on WhatsApp",
        heroRates: "Rate List ↓",
        heroNote: "*Illustrative live farm rates — Owner kabhi bhi update kar sakte hain.",
        heroFloat: "Live Healthy Birds",
        ratesKicker: "Seedhe Farm Se",
        ratesTitle: "Live Rate List",
        ratesTag: "Live Birds, Eggs & Chicks Only",
        status: { available: "Available", limited: "Limited", out_of_stock: "Out of Stock" },
        btnPick: "Select to Order",
        btnEnquire: "Enquire",
        customQuote: "Custom Bulk",
        orderKicker: "Direct Farm Booking",
        orderTitle: "WhatsApp Order Calculator",
        orderTag: "Honest Live Weighing",
        step1: "1. Item Chunein",
        step2: "2. Quantity / Unit Chunein",
        step3: "3. Handover Mode",
        modes: ["Farm Pickup", "Local Delivery"],
        namePh: "Aapka Naam (Optional)",
        notePh: "Landmark / Note / Preferred Time",
        totalSub: "Estimated Total (Final on Live Weighing)",
        sendWa: "Send Order on WhatsApp",
        copyMsg: "Copy Order Message",
        copied: "Order message copy ho gaya!",
        stepHelp: { kg: "Live weighing pickup/delivery par hoga.", egg: "Fresh daily brown eggs.", chick: "Vaccinated desi chuze.", bulk: "Live bird count ke hisaab se quote." },
        waBody: (brand, item, qty, est, mode, name, note) =>
          `Namaste ${brand}!\nMujhe ${qty} ${item} chahiye.\nEstimated Total: ${est}\nMode: ${mode}${name ? `\nNaam: ${name}` : ""}${note ? `\nNote/Landmark: ${note}` : ""}\nKripya confirm live rate aur availability batayein.`,
        whyKicker: "Farm Promise",
        whyTitle: "Why Kukrukuk",
        trust: [
          { icon: "🌾", title: "Free-Range Grain Fed", desc: "Khule gaon mein natural dana khate hue swasth birds." },
          { icon: "🐓", title: "Active & Healthy Stock", desc: "Sirf tandurust aur active live murga, murgi aur chuze." },
          { icon: "⚖️", title: "Honest Live Weighing", desc: "Aapke saamne zinda bird ka sahi weight aur clear rate." },
          { icon: "🥚", title: "Fresh Daily Eggs", desc: "Rozana subah collect kiye gaye organic desi brown ande." }
        ],
        galKicker: "Our Village Farm",
        galTitle: "Farm Photo Gallery",
        galHint: "Tap Photo to Zoom",
        galCaps: ["Free-Range Desi Murga", "Live Adult Desi Murgi", "Live Kadaknath Special", "Fresh Desi Brown Eggs", "Healthy Desi Chicks", "Morning Village Farm Flock"],
        faqKicker: "Sawal Jawab",
        faqTitle: "Frequently Asked Questions",
        faqs: [
          { q: "Kya Kukrukuk par sirf live (zinda) birds milte hain?", a: "Haan, Kukrukuk sirf live desi birds (murga, murgi, kadaknath), fresh desi brown eggs aur healthy chicks hi bechta hai." },
          { q: "Desi ande kitne taaze hote hain?", a: "Sabhi brown eggs rozana subah farm se collect kiye jate hain taaki aapko bilkul taaze organic ande milein." },
          { q: "Chicks (chuze) ke liye pre-booking karni hoti hai kya?", a: "Haan, vaccinated desi chicks batch ke hisaab se milte hain, isliye advance WhatsApp booking best rehti hai." },
          { q: "Live weighing pickup par kaise hoti hai?", a: "Farm pickup ya local delivery par aapke saamne zinda bird ka sahi weight karke final price bataya jata hai." },
          { q: "Local delivery ka timing kya rehta hai?", a: "Subah aur shaam farm timing ke andar local delivery slot WhatsApp par confirm kiya jata hai." }
        ],
        noNumDesc: "Owner ne abhi tak apna 10-digit WhatsApp number add nahi kiya hai. Aap neeche se apna message copy kar sakte hain — ya agar aap owner hain toh Owner Settings mein jakar apna number add karein.",
        mobCalc: "Order Calculator",
        ftrLinks: { rates: "Rate List", order: "Order Calculator", gal: "Gallery", faq: "FAQ" }
      },
      en: {
        sub: "Live Desi Farm",
        hdrOrder: "Order",
        heroPill: "100% Free-Range • Live Farm Only",
        heroHeadline: "Kukrukuk — Fresh Village Live Desi Roosters, Eggs & Chicks",
        heroSubtitle: "Naturally raised free-range live birds, daily brown eggs, and vaccinated chicks directly from our farm.",
        chips: ["🌿 100% Free-Range", "🐓 Healthy & Active Birds", "⚖️ Live Weighing"],
        heroWa: "Order on WhatsApp",
        heroRates: "Rate List ↓",
        heroNote: "*Illustrative live farm rates — editable anytime by the owner.",
        heroFloat: "Live Healthy Birds",
        ratesKicker: "Direct From Farm",
        ratesTitle: "Live Rate List",
        ratesTag: "Live Birds, Eggs & Chicks Only",
        status: { available: "Available", limited: "Limited", out_of_stock: "Out of Stock" },
        btnPick: "Select to Order",
        btnEnquire: "Enquire",
        customQuote: "Custom Bulk",
        orderKicker: "Direct Farm Booking",
        orderTitle: "WhatsApp Order Calculator",
        orderTag: "Honest Live Weighing",
        step1: "1. Choose Item",
        step2: "2. Choose Quantity / Unit",
        step3: "3. Handover Mode",
        modes: ["Farm Pickup", "Local Delivery"],
        namePh: "Your Name (Optional)",
        notePh: "Landmark / Note / Preferred Time",
        totalSub: "Estimated Total (Final on Live Weighing)",
        sendWa: "Send Order on WhatsApp",
        copyMsg: "Copy Order Message",
        copied: "Order message copied!",
        stepHelp: { kg: "Live weighing done at pickup/delivery.", egg: "Fresh daily brown desi eggs.", chick: "Vaccinated healthy desi chicks.", bulk: "Quote based on live bird count." },
        waBody: (brand, item, qty, est, mode, name, note) =>
          `Namaste ${brand}!\nI would like to order ${qty} of ${item}.\nEstimated Total: ${est}\nMode: ${mode}${name ? `\nName: ${name}` : ""}${note ? `\nNote/Landmark: ${note}` : ""}\nPlease confirm live rate and availability.`,
        whyKicker: "Farm Promise",
        whyTitle: "Why Kukrukuk",
        trust: [
          { icon: "🌾", title: "Free-Range Grain Fed", desc: "Naturally raised birds foraging freely on grain." },
          { icon: "🐓", title: "Active & Healthy Stock", desc: "Strictly healthy, active live birds and chicks." },
          { icon: "⚖️", title: "Honest Live Weighing", desc: "Transparent live weight directly in front of you." },
          { icon: "🥚", title: "Fresh Daily Eggs", desc: "Brown desi eggs collected fresh every morning." }
        ],
        galKicker: "Our Village Farm",
        galTitle: "Farm Photo Gallery",
        galHint: "Tap Photo to Zoom",
        galCaps: ["Free-Range Desi Murga", "Live Adult Desi Murgi", "Live Kadaknath Special", "Fresh Desi Brown Eggs", "Healthy Desi Chicks", "Morning Village Farm Flock"],
        faqKicker: "Questions & Answers",
        faqTitle: "Frequently Asked Questions",
        faqs: [
          { q: "Does Kukrukuk sell live birds only?", a: "Yes, Kukrukuk strictly sells live desi birds, fresh desi brown eggs, and healthy chicks." },
          { q: "How fresh are the brown eggs?", a: "All brown eggs are collected fresh every morning from our free-range hens." },
          { q: "Is pre-booking required for desi chicks?", a: "Yes, vaccinated desi chicks are available in batches, so pre-booking via WhatsApp is recommended." },
          { q: "How does live weighing work at pickup?", a: "Each bird is weighed live in front of you at farm pickup or local delivery to confirm the final price." },
          { q: "When is local delivery available?", a: "Morning and evening local delivery slots are confirmed on WhatsApp within farm opening hours." }
        ],
        noNumDesc: "The farm owner has not added their 10-digit WhatsApp number yet. Copy your order message below — or open Owner Settings to add your number.",
        mobCalc: "Order Calculator",
        ftrLinks: { rates: "Rate List", order: "Order Calculator", gal: "Gallery", faq: "FAQ" }
      },
      or: {
        sub: "ଜୀବନ୍ତ ଦେଶୀ ଫାର୍ମ",
        hdrOrder: "ଅର୍ଡର",
        heroPill: "୧୦୦% ଫ୍ରି-ରେଞ୍ଜ • କେବଳ ଜୀବନ୍ତ ଫାର୍ମ",
        heroHeadline: "Kukrukuk — ଗାଁର ତାଜା ଜୀବନ୍ତ ଦେଶୀ ମୁର୍ଗା, ଅଣ୍ଡା ଓ ଚିଆଁ",
        heroSubtitle: "ଖୋଲା ପରିବେଶରେ ବଢ଼ିଥିବା ସୁସ୍ଥ ଜୀବନ୍ତ ଦେଶୀ ପକ୍ଷୀ, ତାଜା ବ୍ରାଉନ୍ ଅଣ୍ଡା ଓ ଟିକା ଦିଆ ଚିଆଁ।",
        chips: ["🌿 ୧୦୦% ଫ୍ରି-ରେଞ୍ଜ", "🐓 ସୁସ୍ଥ ଓ ଚଞ୍ଚଳ ପକ୍ଷୀ", "⚖️ ଜୀବନ୍ତ ଓଜନ"],
        heroWa: "WhatsApp ରେ ଅର୍ଡର",
        heroRates: "ରେଟ୍ ତାଲିକା ↓",
        heroNote: "*ଆନୁମାନିକ ଜୀବନ୍ତ ଫାର୍ମ ଦାମ୍ — ମାଲିକ ଯେକୌଣସି ସମୟରେ ବଦଳାଇ ପାରିବେ।",
        heroFloat: "ସୁସ୍ଥ ଜୀବନ୍ତ ପକ୍ଷୀ",
        ratesKicker: "ସିଧା ଫାର୍ମରୁ",
        ratesTitle: "ଜୀବନ୍ତ ରେଟ୍ ତାଲିକା",
        ratesTag: "କେବଳ ଜୀବନ୍ତ ପକ୍ଷୀ, ଅଣ୍ଡା ଓ ଚିଆଁ",
        status: { available: "Available", limited: "Limited", out_of_stock: "Out of Stock" },
        btnPick: "ବାଛନ୍ତୁ",
        btnEnquire: "ପଚାରନ୍ତୁ",
        customQuote: "Custom Bulk",
        orderKicker: "ସିଧା ଫାର୍ମ ବୁକିଂ",
        orderTitle: "WhatsApp ଅର୍ଡର କାଲକୁଲେଟର୍",
        orderTag: "ସଠିକ୍ ଜୀବନ୍ତ ଓଜନ",
        step1: "୧. ଆଇଟମ୍ ବାଛନ୍ତୁ",
        step2: "୨. ପରିମାଣ / ୟୁନିଟ୍ ବାଛନ୍ତୁ",
        step3: "୩. ନେବା ମାଧ୍ୟମ",
        modes: ["Farm Pickup", "Local Delivery"],
        namePh: "ଆପଣଙ୍କ ନାମ (ଇଚ୍ଛାଧୀନ)",
        notePh: "ଠିକଣା / ନୋଟ୍ / ସମୟ",
        totalSub: "ଆନୁମାନିକ ମୋଟ (ଜୀବନ୍ତ ଓଜନ ପରେ ଚୂଡ଼ାନ୍ତ)",
        sendWa: "WhatsApp ରେ ଅର୍ଡର ପଠାନ୍ତୁ",
        copyMsg: "ମେସେଜ୍ କପି",
        copied: "ଅର୍ଡର ମେସେଜ୍ କପି ହେଲା!",
        stepHelp: { kg: "ପିକଅପ୍ / ଡେଲିଭରି ସମୟରେ ଜୀବନ୍ତ ଓଜନ ହେବ।", egg: "ପ୍ରତିଦିନ ତାଜା ଦେଶୀ ଅଣ୍ଡା।", chick: "ଟିକା ଦିଆ ସୁସ୍ଥ ଚିଆଁ।", bulk: "ପକ୍ଷୀ ସଂଖ୍ୟା ଅନୁସାରେ ଦାମ୍।" },
        waBody: (brand, item, qty, est, mode, name, note) =>
          `Namaste ${brand}!\nମୋତେ ${qty} ${item} ଦରକାର।\nଆନୁମାନିକ ମୋଟ: ${est}\nମାଧ୍ୟମ: ${mode}${name ? `\nନାମ: ${name}` : ""}${note ? `\nନୋଟ୍/ଠିକଣା: ${note}` : ""}\nଦୟାକରି ଆଜିର ଜୀବନ୍ତ ଦାମ୍ ଓ ଉପଲବ୍ଧତା ଜଣାନ୍ତୁ।`,
        whyKicker: "ଫାର୍ମ ଭରସା",
        whyTitle: "କାହିଁକି Kukrukuk",
        trust: [
          { icon: "🌾", title: "ଫ୍ରି-ରେଞ୍ଜ ଦାନା ଖାଦ୍ୟ", desc: "ଖୋଲା ଗାଁରେ ପ୍ରାକୃତିକ ଦାନା ଖାଇ ବଢ଼ିଥିବା ପକ୍ଷୀ।" },
          { icon: "🐓", title: "ସୁସ୍ଥ ଓ ଚଞ୍ଚଳ ଷ୍ଟକ୍", desc: "କେବଳ ସୁସ୍ଥ ଓ ଚଞ୍ଚଳ ଜୀବନ୍ତ ପକ୍ଷୀ ଓ ଚିଆଁ।" },
          { icon: "⚖️", title: "ସଠିକ୍ ଜୀବନ୍ତ ଓଜନ", desc: "ଆପଣଙ୍କ ସାମ୍ନାରେ ଜୀବନ୍ତ ଓଜନ ଓ ସ୍ପଷ୍ଟ ଦାମ୍।" },
          { icon: "🥚", title: "ପ୍ରତିଦିନ ତାଜା ଅଣ୍ଡା", desc: "ପ୍ରତିଦିନ ସକାଳେ ସଂଗ୍ରହ କରାଯାଇଥିବା ଦେଶୀ ଅଣ୍ଡା।" }
        ],
        galKicker: "ଆମ ଗାଉଁଲି ଫାର୍ମ",
        galTitle: "ଫାର୍ମ ଫଟୋ ଗ୍ୟାଲେରୀ",
        galHint: "ବଡ଼ କରି ଦେଖନ୍ତୁ",
        galCaps: ["ଫ୍ରି-ରେଞ୍ଜ ଦେଶୀ ମୁର୍ଗା", "ଜୀବନ୍ତ ଦେଶୀ ମୁର୍ଗୀ", "ଜୀବନ୍ତ କଡ଼କନାଥ ସ୍ପେଶାଲ୍", "ତାଜା ଦେଶୀ ବ୍ରାଉନ୍ ଅଣ୍ଡା", "ସୁସ୍ଥ ଦେଶୀ ଚିଆଁ", "ସକାଳର ଗାଉଁଲି ଫାର୍ମ"],
        faqKicker: "ପ୍ରଶ୍ନ ଓ ଉତ୍ତର",
        faqTitle: "ବାରମ୍ବାର ପଚରାଯାଉଥିବା ପ୍ରଶ୍ନ",
        faqs: [
          { q: "Kukrukuk ରେ କେବଳ ଜୀବନ୍ତ ପକ୍ଷୀ ମିଳନ୍ତି କି?", a: "ହଁ, Kukrukuk କେବଳ ଜୀବନ୍ତ ଦେଶୀ ପକ୍ଷୀ, ତାଜା ବ୍ରାଉନ୍ ଅଣ୍ଡା ଓ ସୁସ୍ଥ ଚିଆଁ ବିକ୍ରି କରେ।" },
          { q: "ଦେଶୀ ଅଣ୍ଡା କେତେ ତାଜା?", a: "ପ୍ରତିଦିନ ସକାଳେ ଫାର୍ମରୁ ତାଜା ଦେଶୀ ଅଣ୍ଡା ସଂଗ୍ରହ କରାଯାଏ।" },
          { q: "ଚିଆଁ ପାଇଁ ଆଗୁଆ ବୁକିଂ ଦରକାର କି?", a: "ହଁ, ଟିକା ଦିଆ ଚିଆଁ ବ୍ୟାଚ୍ ଅନୁସାରେ ମିଳୁଥିବାରୁ WhatsApp ରେ ଆଗୁଆ ବୁକିଂ ଭଲ।" },
          { q: "ପିକଅପ୍ ସମୟରେ ଜୀବନ୍ତ ଓଜନ କିପରି ହୁଏ?", a: "ଆପଣଙ୍କ ସାମ୍ନାରେ ଜୀବନ୍ତ ପକ୍ଷୀର ଓଜନ କରି ଚୂଡ଼ାନ୍ତ ଦାମ୍ ସ୍ଥିର କରାଯାଏ।" },
          { q: "ଲୋକାଲ୍ ଡେଲିଭରି ସମୟ କେତେବେଳେ?", a: "ଫାର୍ମ ଖୋଲା ସମୟ ମଧ୍ୟରେ ସକାଳ ଓ ସନ୍ଧ୍ୟାରେ ଡେଲିଭରି ସ୍ଲଟ୍ WhatsApp ରେ ସ୍ଥିର ହୁଏ।" }
        ],
        noNumDesc: "ମାଲିକ ଏପର୍ଯ୍ୟନ୍ତ ତାଙ୍କର ୧୦-ଅଙ୍କ ବିଶିଷ୍ଟ WhatsApp ନମ୍ବର ଯୋଡ଼ି ନାହାନ୍ତି। ଆପଣ ତଳେ ଥିବା ମେସେଜ୍ କପି କରିପାରିବେ — କିମ୍ବା Owner Settings ରେ ନମ୍ବର ଯୋଡ଼ନ୍ତୁ।",
        mobCalc: "କାଲକୁଲେଟର୍",
        ftrLinks: { rates: "ରେଟ୍ ତାଲିକା", order: "କାଲକୁଲେଟର୍", gal: "ଗ୍ୟାଲେରୀ", faq: "ପ୍ରଶ୍ନୋତ୍ତର" }
      }
    };

    const QTY_PRESETS = {
      kg: [1, 1.5, 2, 3, 5],
      egg: [6, 10, 12, 30],
      chick: [5, 10, 20, 50],
      bulk: [5, 10, 20, 50]
    };

    /* =====================================================================
       3. STATE & STORAGE
    ====================================================================== */
    const STORAGE_KEY = "kukrukuk_config_v1";

    function loadEmbeddedConfig() {
      const el = document.getElementById("kk-config");
      try { return JSON.parse(el ? el.textContent : "{}"); }
      catch (e) { return {}; }
    }
    function cloneObj(o) { return JSON.parse(JSON.stringify(o)); }

    const DEFAULT_CFG = loadEmbeddedConfig();
    let CONFIG = cloneObj(DEFAULT_CFG);
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        const parsed = JSON.parse(saved);
        if (parsed && Array.isArray(parsed.products) && parsed.products.length > 0) {
          CONFIG = Object.assign(cloneObj(DEFAULT_CFG), parsed);
        }
      }
    } catch (e) {}

    let lang = I18N[CONFIG.defaultLang] ? CONFIG.defaultLang : "hinglish";
    let selProdId = CONFIG.products[0].id;
    let selQty = 1;
    let selModeIdx = 0;
    let lbIdx = 0;
    let ownerTab = "shop";

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg; t.classList.add("show");
      clearTimeout(t._id);
      t._id = setTimeout(() => t.classList.remove("show"), 2600);
    }

    function formatWaNumber(raw) {
      const d = String(raw || "").replace(/\D/g, "");
      if (d.length === 10) return "91" + d;
      if (d.length === 12 && d.startsWith("91")) return d;
      return d.length >= 10 ? d : "";
    }

    function getProduct(id) {
      return CONFIG.products.find(p => p.id === id) || CONFIG.products[0];
    }
    function getProdImg(p) {
      return (p && p.customImg && p.customImg.length > 20) ? p.customImg : (SVG_ART[p.imgKey] || SVG_ART.murga);
    }
    function getHeroImg() {
      return (CONFIG.heroCustomImg && CONFIG.heroCustomImg.length > 20) ? CONFIG.heroCustomImg : SVG_ART.murga;
    }
    function getGalImg(key, fallback) {
      const c = CONFIG.galleryCustomImgs && CONFIG.galleryCustomImgs[key];
      return (c && c.length > 20) ? c : fallback;
    }

    function formatQtyLabel(unit, val) {
      if (unit === "kg") return val >= 5 ? `${val} kg+` : `${val} kg`;
      if (unit === "egg") return val === 30 ? "30 pcs Tray" : `${val} eggs`;
      if (unit === "chick") return `${val} chicks`;
      return `${val}+ birds`;
    }

    function buildOrderData() {
      const L = I18N[lang];
      const prod = getProduct(selProdId);
      const qtyLbl = formatQtyLabel(prod.unit, selQty);
      const mode = L.modes[selModeIdx] || L.modes[0];
      const name = (document.getElementById("custName")?.value || "").trim();
      const note = (document.getElementById("custNote")?.value || "").trim();
      const isCustom = prod.unit === "bulk" || !prod.price || (prod.unit === "kg" && selQty >= 5);
      const est = isCustom ? L.customQuote : `~₹${Math.round(prod.price * selQty)}`;
      const msg = L.waBody(CONFIG.brandName, prod.name, qtyLbl, est, mode, name, note);
      return { prod, qtyLbl, est, mode, msg };
    }

    function triggerWhatsApp() {
      const msg = buildOrderData().msg;
      const wa = formatWaNumber(CONFIG.whatsapp);
      if (!wa) {
        document.getElementById("noNumDesc").textContent = I18N[lang].noNumDesc;
        document.getElementById("noNumMsgBox").textContent = msg;
        document.getElementById("noNumModal").classList.add("open");
        return;
      }
      window.open(`https://wa.me/${wa}?text=${encodeURIComponent(msg)}`, "_blank", "noopener,noreferrer");
    }

    function copyTextSafe(text) {
      try {
        const ta = document.createElement("textarea");
        ta.value = text; ta.style.position = "fixed"; ta.style.opacity = "0";
        document.body.appendChild(ta); ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        showToast(I18N[lang].copied);
      } catch (e) { showToast("Please copy manually."); }
    }

    /* =====================================================================
       4. RENDER UI
    ====================================================================== */
    function renderAll() {
      const L = I18N[lang];
      document.title = `${CONFIG.brandName} — Free-Range Live Desi Poultry Farm`;

      const hdrLogo = document.getElementById("hdrLogo");
      if (!hdrLogo.hasChildNodes()) {
        const im = document.createElement("img"); im.src = SVG_ART.emblem; im.alt = CONFIG.brandName; hdrLogo.appendChild(im);
      }
      document.getElementById("hdrBrandName").textContent = CONFIG.brandName;
      document.getElementById("hdrSub").textContent = L.sub;
      document.getElementById("hdrWaLabel").textContent = L.hdrOrder;
      document.querySelectorAll(".lang-btn").forEach(b => b.classList.toggle("active", b.dataset.lang === lang));

      document.getElementById("heroPill").textContent = L.heroPill;
      document.getElementById("heroHeadline").textContent = L.heroHeadline;
      document.getElementById("heroSubtitle").textContent = L.heroSubtitle;
      document.getElementById("heroChip1").textContent = L.chips[0];
      document.getElementById("heroChip2").textContent = L.chips[1];
      document.getElementById("heroChip3").textContent = L.chips[2];
      document.getElementById("heroWaLabel").textContent = L.heroWa;
      document.getElementById("heroRatesBtn").textContent = L.heroRates;
      document.getElementById("heroNote").textContent = L.heroNote;
      document.getElementById("heroImg").src = getHeroImg();
      document.getElementById("heroFloatText").textContent = L.heroFloat;
      document.getElementById("heroFloatBrand").textContent = CONFIG.brandName;

      // Rates Grid
      document.getElementById("ratesKicker").textContent = L.ratesKicker;
      document.getElementById("ratesTitle").textContent = L.ratesTitle;
      document.getElementById("ratesTag").textContent = L.ratesTag;
      const cg = document.getElementById("catalogGrid"); cg.innerHTML = "";
      CONFIG.products.forEach((p, idx) => {
        const card = document.createElement("article"); card.className = "prod-card";
        const wrap = document.createElement("div"); wrap.className = "prod-img-wrap";
        const img = document.createElement("img"); img.src = getProdImg(p); img.alt = p.name;
        const st = document.createElement("span"); st.className = `status-pill status-${p.status}`;
        const dot = document.createElement("span"); dot.className = "status-dot";
        const stTxt = document.createElement("span"); stTxt.textContent = L.status[p.status] || "Available";
        st.append(dot, stTxt);
        const pr = document.createElement("span"); pr.className = "prod-price-badge";
        pr.textContent = (p.unit === "bulk" || !p.price) ? L.customQuote : `₹${p.price} / ${p.unit}`;
        wrap.append(img, st, pr);
        wrap.addEventListener("click", () => openLightbox(idx));

        const body = document.createElement("div"); body.className = "prod-body";
        const h3 = document.createElement("h3"); h3.className = "prod-name"; h3.textContent = p.name;
        const sub = document.createElement("div"); sub.className = "prod-sub"; sub.textContent = p.sub;
        const desc = document.createElement("p"); desc.className = "prod-desc"; desc.textContent = p.desc;

        const row = document.createElement("div"); row.className = "prod-btn-row";
        const bPick = document.createElement("button"); bPick.type = "button"; bPick.className = "btn-pick"; bPick.textContent = L.btnPick;
        bPick.addEventListener("click", () => {
          selProdId = p.id; selQty = (QTY_PRESETS[p.unit] || [1])[0];
          renderCalculator();
          document.getElementById("order").scrollIntoView({ behavior: "smooth" });
        });
        const bWa = document.createElement("button"); bWa.type = "button"; bWa.className = "btn-card-wa"; bWa.textContent = `💬 ${L.btnEnquire}`;
        bWa.addEventListener("click", () => {
          selProdId = p.id; selQty = (QTY_PRESETS[p.unit] || [1])[0];
          renderCalculator(); triggerWhatsApp();
        });
        row.append(bPick, bWa);
        body.append(h3, sub, desc, row);
        card.append(wrap, body); cg.appendChild(card);
      });

      renderCalculator();

      // Why Kukrukuk
      document.getElementById("whyKicker").textContent = L.whyKicker;
      document.getElementById("whyTitle").textContent = L.whyTitle;
      const tg = document.getElementById("trustGrid"); tg.innerHTML = "";
      L.trust.forEach(item => {
        const c = document.createElement("div"); c.className = "trust-card";
        const ic = document.createElement("div"); ic.className = "trust-icon"; ic.textContent = item.icon;
        const ti = document.createElement("div"); ti.className = "trust-title"; ti.textContent = item.title;
        const de = document.createElement("div"); de.className = "trust-desc"; de.textContent = item.desc;
        c.append(ic, ti, de); tg.appendChild(c);
      });

      // Gallery
      document.getElementById("galKicker").textContent = L.galKicker;
      document.getElementById("galTitle").textContent = L.galTitle;
      document.getElementById("galHint").textContent = L.galHint;
      const gg = document.getElementById("galleryGrid"); gg.innerHTML = "";
      getGalleryList().forEach((item, idx) => {
        const btn = document.createElement("button"); btn.type = "button"; btn.className = "gal-tile";
        const img = document.createElement("img"); img.src = item.src; img.alt = item.cap;
        const cap = document.createElement("span"); cap.className = "gal-cap"; cap.textContent = item.cap;
        btn.append(img, cap);
        btn.addEventListener("click", () => openLightbox(idx));
        gg.appendChild(btn);
      });

      // FAQ
      document.getElementById("faqKicker").textContent = L.faqKicker;
      document.getElementById("faqTitle").textContent = L.faqTitle;
      const fl = document.getElementById("faqList"); fl.innerHTML = "";
      L.faqs.forEach((f, idx) => {
        const item = document.createElement("div"); item.className = `faq-item ${idx === 0 ? "open" : ""}`;
        const q = document.createElement("button"); q.type = "button"; q.className = "faq-q";
        const qt = document.createElement("span"); qt.textContent = f.q;
        const ch = document.createElement("span"); ch.className = "faq-chev"; ch.textContent = "▼";
        q.append(qt, ch);
        q.addEventListener("click", () => item.classList.toggle("open"));
        const a = document.createElement("div"); a.className = "faq-a"; a.textContent = f.a;
        item.append(q, a); fl.appendChild(item);
      });

      // Footer
      const flogo = document.getElementById("ftrLogo");
      if (!flogo.hasChildNodes()) {
        const fim = document.createElement("img"); fim.src = SVG_ART.emblem; fim.alt = CONFIG.brandName; flogo.appendChild(fim);
      }
      document.getElementById("ftrBrandName").textContent = CONFIG.brandName;
      document.getElementById("ftrMeta").textContent = `${CONFIG.location || "Your Village / Town"} • ${CONFIG.hours}`;
      document.getElementById("ftrLinkRates").textContent = L.ftrLinks.rates;
      document.getElementById("ftrLinkOrder").textContent = L.ftrLinks.order;
      document.getElementById("ftrLinkGal").textContent = L.ftrLinks.gal;
      document.getElementById("ftrLinkFaq").textContent = L.ftrLinks.faq;
      document.getElementById("ftrWaLabel").textContent = L.heroWa;
      document.getElementById("ftrCopy").textContent = `© 2026 ${CONFIG.brandName} • Live Desi Birds, Fresh Eggs & Chicks Only.`;
      document.getElementById("mobWaLabel").textContent = L.heroWa;
      document.getElementById("mobCalcLabel").textContent = L.mobCalc;
    }

    function getGalleryList() {
      const L = I18N[lang];
      return [
        { key: "g1", src: getGalImg("g1", getHeroImg()), cap: L.galCaps[0] },
        { key: "g2", src: getGalImg("g2", SVG_ART.murgi), cap: L.galCaps[1] },
        { key: "g3", src: getGalImg("g3", SVG_ART.kadaknath), cap: L.galCaps[2] },
        { key: "g4", src: getGalImg("g4", SVG_ART.eggs), cap: L.galCaps[3] },
        { key: "g5", src: getGalImg("g5", SVG_ART.chicks), cap: L.galCaps[4] },
        { key: "g6", src: getGalImg("g6", SVG_ART.flock), cap: L.galCaps[5] }
      ];
    }

    function renderCalculator() {
      const L = I18N[lang];
      const info = buildOrderData();

      document.getElementById("orderKicker").textContent = L.orderKicker;
      document.getElementById("orderTitle").textContent = L.orderTitle;
      document.getElementById("orderTag").textContent = L.orderTag;
      document.getElementById("lblStep1").textContent = L.step1;
      document.getElementById("lblStep2").textContent = L.step2;
      document.getElementById("lblStep3").textContent = L.step3;
      document.getElementById("custName").placeholder = L.namePh;
      document.getElementById("custNote").placeholder = L.notePh;
      document.getElementById("lblTotalSub").textContent = L.totalSub;
      document.getElementById("lblTotalAmt").textContent = info.est;
      document.getElementById("lblSelectedBadge").textContent = info.prod.name;
      document.getElementById("waPreviewBox").textContent = info.msg;
      document.getElementById("lblSendCalcWa").textContent = L.sendWa;
      document.getElementById("btnCopyCalcMsg").textContent = L.copyMsg;
      document.getElementById("stepValLabel").textContent = info.qtyLbl;
      document.getElementById("stepHelperNote").textContent = L.stepHelp[info.prod.unit] || "";

      const pp = document.getElementById("calcProductPills"); pp.innerHTML = "";
      CONFIG.products.forEach(p => {
        const b = document.createElement("button");
        b.type = "button"; b.className = `sel-pill ${p.id === selProdId ? "active" : ""}`;
        b.textContent = p.name;
        b.addEventListener("click", () => { selProdId = p.id; selQty = (QTY_PRESETS[p.unit] || [1])[0]; renderCalculator(); });
        pp.appendChild(b);
      });

      const qp = document.getElementById("calcQtyPills"); qp.innerHTML = "";
      (QTY_PRESETS[info.prod.unit] || [1, 2, 3]).forEach(v => {
        const b = document.createElement("button");
        b.type = "button"; b.className = `sel-pill ${v === selQty ? "active" : ""}`;
        b.textContent = formatQtyLabel(info.prod.unit, v);
        b.addEventListener("click", () => { selQty = v; renderCalculator(); });
        qp.appendChild(b);
      });

      const mp = document.getElementById("calcModePills"); mp.innerHTML = "";
      L.modes.forEach((m, i) => {
        const b = document.createElement("button");
        b.type = "button"; b.className = `sel-pill forest ${i === selModeIdx ? "active" : ""}`;
        b.textContent = m;
        b.addEventListener("click", () => { selModeIdx = i; renderCalculator(); });
        mp.appendChild(b);
      });
    }

    function openLightbox(idx) {
      const list = getGalleryList();
      lbIdx = (idx + list.length) % list.length;
      document.getElementById("lbImg").src = list[lbIdx].src;
      document.getElementById("lbCap").textContent = list[lbIdx].cap;
      document.getElementById("lightboxModal").classList.add("open");
    }

    /* =====================================================================
       5. OWNER STUDIO MODAL & EXPORT
    ====================================================================== */
    function downscalePhoto(file, cb) {
      if (!file || !file.type.startsWith("image/")) return;
      const r = new FileReader();
      r.onload = ev => {
        const img = new Image();
        img.onload = () => {
          const maxW = 800;
          let w = img.width, h = img.height;
          if (w > maxW) { h = Math.round((h * maxW) / w); w = maxW; }
          const c = document.createElement("canvas"); c.width = w; c.height = h;
          c.getContext("2d").drawImage(img, 0, 0, w, h);
          cb(c.toDataURL("image/jpeg", 0.78));
        };
        img.src = ev.target.result;
      };
      r.readAsDataURL(file);
    }

    function renderOwnerBody() {
      document.querySelectorAll(".owner-tab-btn").forEach(b => b.classList.toggle("active", b.dataset.otab === ownerTab));
      const body = document.getElementById("ownerBody"); body.innerHTML = "";

      if (ownerTab === "shop") {
        const waFmt = formatWaNumber(CONFIG.whatsapp);
        body.innerHTML = `
          <div class="owner-row">
            <label style="font-size:12px;font-weight:800;">Brand Name</label>
            <input id="owBrand" class="field" />
          </div>
          <div class="owner-row">
            <label style="font-size:12px;font-weight:800;">WhatsApp Number (10-digit Indian mobile — auto adds 91)</label>
            <input id="owWa" type="tel" class="field" placeholder="e.g. 9876543210" />
            <span id="owWaHint" style="font-size:11.5px;font-weight:700;color:${waFmt ? "var(--forest)" : "var(--terracotta)"};">
              ${waFmt ? `Active WhatsApp link: https://wa.me/${waFmt}` : "Empty — add your 10-digit mobile number."}
            </span>
          </div>
          <div class="input-grid">
            <div class="owner-row">
              <label style="font-size:12px;font-weight:800;">Location / Village</label>
              <input id="owLoc" class="field" placeholder="Your Village / Town" />
            </div>
            <div class="owner-row">
              <label style="font-size:12px;font-weight:800;">Timings</label>
              <input id="owHrs" class="field" placeholder="6:00 AM – 7:00 PM" />
            </div>
          </div>
          <div class="owner-row">
            <label style="font-size:12px;font-weight:800;">Default Language</label>
            <select id="owLang" class="field">
              <option value="hinglish">Hinglish</option>
              <option value="en">English</option>
              <option value="or">ଓଡ଼ିଆ (Odia)</option>
            </select>
          </div>
        `;
        document.getElementById("owBrand").value = CONFIG.brandName;
        document.getElementById("owWa").value = CONFIG.whatsapp;
        document.getElementById("owLoc").value = CONFIG.location;
        document.getElementById("owHrs").value = CONFIG.hours;
        document.getElementById("owLang").value = CONFIG.defaultLang;

        document.getElementById("owBrand").addEventListener("input", e => { CONFIG.brandName = e.target.value; renderAll(); });
        document.getElementById("owWa").addEventListener("input", e => {
          CONFIG.whatsapp = e.target.value;
          const f = formatWaNumber(CONFIG.whatsapp);
          const hint = document.getElementById("owWaHint");
          hint.style.color = f ? "var(--forest)" : "var(--terracotta)";
          hint.textContent = f ? `Active WhatsApp link: https://wa.me/${f}` : "Enter a valid 10-digit Indian mobile number.";
        });
        document.getElementById("owLoc").addEventListener("input", e => { CONFIG.location = e.target.value; renderAll(); });
        document.getElementById("owHrs").addEventListener("input", e => { CONFIG.hours = e.target.value; renderAll(); });
        document.getElementById("owLang").addEventListener("change", e => { CONFIG.defaultLang = e.target.value; lang = e.target.value; renderAll(); });
      } else if (ownerTab === "rates") {
        CONFIG.products.forEach((p, idx) => {
          const row = document.createElement("div"); row.className = "owner-row";
          const top = document.createElement("div"); top.style.display = "flex"; top.style.gap = "8px"; top.style.alignItems = "center";
          const nInp = document.createElement("input"); nInp.className = "field"; nInp.style.minHeight = "38px"; nInp.value = p.name;
          nInp.addEventListener("input", e => { CONFIG.products[idx].name = e.target.value; renderAll(); });
          top.appendChild(nInp);
          if (CONFIG.products.length > 1) {
            const del = document.createElement("button"); del.type = "button"; del.className = "btn-sm-outline"; del.style.color = "#B91C1C"; del.textContent = "Delete";
            del.addEventListener("click", () => {
              CONFIG.products.splice(idx, 1);
              if (selProdId === p.id) selProdId = CONFIG.products[0].id;
              renderAll(); renderOwnerBody();
            });
            top.appendChild(del);
          }

          const ctrl = document.createElement("div"); ctrl.style.display = "flex"; ctrl.style.flexWrap = "wrap"; ctrl.style.gap = "8px";
          const pInp = document.createElement("input"); pInp.type = "number"; pInp.className = "field"; pInp.style.maxWidth = "110px"; pInp.style.minHeight = "38px"; pInp.value = p.price;
          pInp.addEventListener("input", e => { CONFIG.products[idx].price = Number(e.target.value) || 0; renderAll(); });

          const uSel = document.createElement("select"); uSel.className = "field"; uSel.style.maxWidth = "110px"; uSel.style.minHeight = "38px";
          ["kg", "egg", "chick", "bulk"].forEach(u => {
            const o = document.createElement("option"); o.value = u; o.textContent = u;
            if (p.unit === u) o.selected = true; uSel.appendChild(o);
          });
          uSel.addEventListener("change", e => { CONFIG.products[idx].unit = e.target.value; renderAll(); });

          const sSel = document.createElement("select"); sSel.className = "field"; sSel.style.maxWidth = "135px"; sSel.style.minHeight = "38px";
          ["available", "limited", "out_of_stock"].forEach(s => {
            const o = document.createElement("option"); o.value = s; o.textContent = I18N.en.status[s];
            if (p.status === s) o.selected = true; sSel.appendChild(o);
          });
          sSel.addEventListener("change", e => { CONFIG.products[idx].status = e.target.value; renderAll(); });

          ctrl.append(pInp, uSel, sSel);
          row.append(top, ctrl); body.appendChild(row);
        });

        const addBtn = document.createElement("button"); addBtn.type = "button"; addBtn.className = "btn-sm-dark"; addBtn.style.alignSelf = "flex-start";
        addBtn.textContent = "+ Add Live Item";
        addBtn.addEventListener("click", () => {
          CONFIG.products.push({
            id: "item_" + Date.now(), name: "New Live Desi Bird", sub: "Free-Range",
            desc: "Healthy live bird raised naturally.", price: 450, unit: "kg",
            status: "available", imgKey: "murga", customImg: ""
          });
          renderAll(); renderOwnerBody();
        });
        body.appendChild(addBtn);
      } else if (ownerTab === "photos") {
        const addSlot = (label, currentSrc, onUpload, onReset) => {
          const row = document.createElement("div"); row.className = "owner-row";
          row.style.flexDirection = "row"; row.style.alignItems = "center"; row.style.flexWrap = "wrap";
          const im = document.createElement("img"); im.src = currentSrc; im.className = "thumb-preview"; im.alt = label;
          const info = document.createElement("div"); info.style.flex = "1"; info.style.minWidth = "120px"; info.style.fontWeight = "800"; info.style.fontSize = "13px"; info.textContent = label;
          const ul = document.createElement("label"); ul.className = "btn-sm-dark"; ul.textContent = "📷 Upload";
          const fi = document.createElement("input"); fi.type = "file"; fi.accept = "image/*"; fi.style.display = "none";
          fi.addEventListener("change", e => downscalePhoto(e.target.files[0], url => { onUpload(url); renderAll(); renderOwnerBody(); showToast("Photo updated!"); }));
          ul.appendChild(fi);
          const rs = document.createElement("button"); rs.type = "button"; rs.className = "btn-sm-outline"; rs.textContent = "Reset SVG";
          rs.addEventListener("click", () => { onReset(); renderAll(); renderOwnerBody(); });
          row.append(im, info, ul, rs); body.appendChild(row);
        };
        addSlot("Hero Artwork", getHeroImg(), u => { CONFIG.heroCustomImg = u; }, () => { CONFIG.heroCustomImg = ""; });
        CONFIG.products.forEach((p, idx) => addSlot(p.name, getProdImg(p), u => { CONFIG.products[idx].customImg = u; }, () => { CONFIG.products[idx].customImg = ""; }));
        ["g1", "g2", "g3", "g4", "g5", "g6"].forEach((k, i) => addSlot(`Gallery: ${I18N.en.galCaps[i]}`, getGalImg(k, SVG_ART.flock), u => { CONFIG.galleryCustomImgs[k] = u; }, () => { delete CONFIG.galleryCustomImgs[k]; }));
      } else {
        const bio = `🐓 ${CONFIG.brandName} — Free-Range Live Desi Poultry Farm\nLive Desi Murga, Murgi, Kadaknath, Fresh Brown Eggs & Healthy Chicks.\n🕒 ${CONFIG.hours}${CONFIG.location ? `\n📍 ${CONFIG.location}` : ""}\nSuggested domain to check: kukrukuk.in`;
        body.innerHTML = `
          <div class="owner-row">
            <label style="font-size:12.5px;font-weight:900;color:var(--forest);">WhatsApp Bio Helper (Kukrukuk)</label>
            <div class="msg-preview-box" id="owBioBox"></div>
            <button type="button" class="btn-sm-dark" id="owCopyBio" style="align-self:flex-start;">Copy Bio</button>
          </div>
          <div class="owner-row">
            <div style="font-size:12.5px;font-weight:900;">Free Hosting Steps</div>
            <ul style="padding-left:18px;font-size:12.5px;color:var(--espresso-mid);display:flex;flex-direction:column;gap:5px;">
              <li><strong>Download Ready index.html</strong> using the green button below.</li>
              <li>Upload to <strong>tiiny.host</strong> or <strong>GitHub Pages</strong> for a free live link.</li>
            </ul>
          </div>
          <button type="button" class="btn-sm-outline" id="owResetAll" style="color:#B91C1C;border-color:#FCA5A5;align-self:flex-start;">↺ Reset to Defaults</button>
        `;
        document.getElementById("owBioBox").textContent = bio;
        document.getElementById("owCopyBio").addEventListener("click", () => copyTextSafe(bio));
        document.getElementById("owResetAll").addEventListener("click", () => {
          CONFIG = cloneObj(DEFAULT_CFG);
          try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}
          lang = CONFIG.defaultLang; selProdId = CONFIG.products[0].id;
          renderAll(); renderOwnerBody(); showToast("Reset to defaults!");
        });
      }
    }

    function exportReadyHtml() {
      const clone = document.documentElement.cloneNode(true);
      clone.querySelectorAll(".modal-backdrop").forEach(m => m.classList.remove("open"));
      clone.querySelector("#toast")?.classList.remove("show");
      const cfgTag = clone.querySelector("#kk-config");
      if (cfgTag) {
        cfgTag.textContent = "\n  " + JSON.stringify(CONFIG, null, 2).replace(/<\//g, "<\\/") + "\n  ";
      }
      const html = "<!DOCTYPE html>\n" + clone.outerHTML;
      const blob = new Blob([html], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a"); a.href = url; a.download = "index.html";
      document.body.appendChild(a); a.click(); document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast("Ready index.html downloaded!");
    }

    /* =====================================================================
       6. INITIALIZE & BIND EVENTS
    ====================================================================== */
    document.addEventListener("DOMContentLoaded", () => {
      renderAll();

      document.querySelectorAll(".lang-btn").forEach(b => b.addEventListener("click", () => { lang = b.dataset.lang; renderAll(); }));

      ["hdrWaBtn", "heroWaBtn", "ftrWaBtn", "fabWaBtn", "mobWaBtn", "btnSendCalcWa"].forEach(id => {
        document.getElementById(id).addEventListener("click", triggerWhatsApp);
      });
      document.getElementById("btnCopyCalcMsg").addEventListener("click", () => copyTextSafe(buildOrderData().msg));
      document.getElementById("custName").addEventListener("input", renderCalculator);
      document.getElementById("custNote").addEventListener("input", renderCalculator);

      document.getElementById("btnStepDec").addEventListener("click", () => {
        const u = getProduct(selProdId).unit;
        const step = u === "kg" ? 0.5 : (u === "egg" ? 2 : 5);
        const min = (QTY_PRESETS[u] || [1])[0];
        selQty = Math.max(min, Number((selQty - step).toFixed(1)));
        renderCalculator();
      });
      document.getElementById("btnStepInc").addEventListener("click", () => {
        const u = getProduct(selProdId).unit;
        const step = u === "kg" ? 0.5 : (u === "egg" ? 2 : 5);
        selQty = Number((selQty + step).toFixed(1));
        renderCalculator();
      });

      // Lightbox
      document.getElementById("btnCloseLb").addEventListener("click", () => document.getElementById("lightboxModal").classList.remove("open"));
      document.getElementById("btnLbPrev").addEventListener("click", () => openLightbox(lbIdx - 1));
      document.getElementById("btnLbNext").addEventListener("click", () => openLightbox(lbIdx + 1));
      document.getElementById("lightboxModal").addEventListener("click", e => { if (e.target.id === "lightboxModal") e.target.classList.remove("open"); });

      // Fallback WhatsApp Modal
      document.getElementById("btnCloseNoNum").addEventListener("click", () => document.getElementById("noNumModal").classList.remove("open"));
      document.getElementById("btnCopyNoNum").addEventListener("click", () => copyTextSafe(document.getElementById("noNumMsgBox").textContent));
      document.getElementById("btnOpenOwnerFromHelper").addEventListener("click", () => {
        document.getElementById("noNumModal").classList.remove("open");
        ownerTab = "shop"; renderOwnerBody();
        document.getElementById("ownerModal").classList.add("open");
      });

      // Owner Studio
      document.getElementById("btnOpenOwner").addEventListener("click", () => { ownerTab = "shop"; renderOwnerBody(); document.getElementById("ownerModal").classList.add("open"); });
      document.getElementById("btnCloseOwner").addEventListener("click", () => document.getElementById("ownerModal").classList.remove("open"));
      document.getElementById("ownerModal").addEventListener("click", e => { if (e.target.id === "ownerModal") e.target.classList.remove("open"); });
      document.querySelectorAll(".owner-tab-btn").forEach(b => b.addEventListener("click", () => { ownerTab = b.dataset.otab; renderOwnerBody(); }));
      document.getElementById("btnOwnerSave").addEventListener("click", () => {
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(CONFIG)); showToast("Preview saved!"); }
        catch (e) { showToast("Storage full — use Download."); }
      });
      document.getElementById("btnOwnerDownload").addEventListener("click", exportReadyHtml);

      document.addEventListener("keydown", e => {
        if (e.key === "Escape") document.querySelectorAll(".modal-backdrop").forEach(m => m.classList.remove("open"));
      });
    });
  </script>


</body></html>
