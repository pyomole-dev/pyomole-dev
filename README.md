<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>에덴의 잔재 (Remnants of Eden) — 공식 아카이브</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700;900&family=JetBrains+Mono:wght@400;500;700&family=Noto+Sans+KR:wght@300;400;500;600;700&family=Noto+Serif+KR:wght@400;600;700;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            obsidian: '#09090d',
            panel: '#121218',
            panelAlt: '#191922',
            gold: '#c9a45c',
            goldLight: '#e6c884',
            ivory: '#efeae0',
            parchment: '#a9a192',
            crimson: '#dc2626',
            crimsonSoft: '#f87171',
            terminal: '#060507'
          },
          fontFamily: {
            cinzel: ['Cinzel', 'serif'],
            serif: ['Noto Serif KR', 'serif'],
            sans: ['Noto Sans KR', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace']
          }
        }
      }
    };
  </script>
  <style>
    html, body {
      background-color: #09090d;
      color: #efeae0;
      font-family: 'Noto Sans KR', sans-serif;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }
    body.corrupted-open {
      background-color: #060507;
      overflow: hidden;
    }

    /* ======================== 1. FIXED TOP HEADER (100% CLICK GUARANTEED) ======================== */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 350;
      isolation: isolate;
      pointer-events: auto;
      background: rgba(9, 9, 13, 0.96);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(201, 164, 92, 0.28);
    }
    .site-header::before,
    .site-header::after,
    .site-header nav::before,
    .site-header nav::after,
    .hero-surface::before,
    .hero-surface::after,
    .frame-ornament,
    .scanlines-overlay,
    #ash-canvas {
      pointer-events: none !important;
    }
    .site-header nav button,
    .site-header nav a {
      position: relative;
      z-index: 351;
      pointer-events: auto;
      cursor: pointer;
    }

    /* Surface & Cards */
    .eden-card {
      background: linear-gradient(155deg, rgba(25, 25, 34, 0.95) 0%, rgba(14, 14, 20, 0.98) 100%);
      border: 1px solid rgba(201, 164, 92, 0.24);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
    }

    /* Views */
    .app-view { display: none; animation: viewFade 0.24s ease-out; }
    .app-view.active { display: block; }
    @keyframes viewFade {
      from { opacity: 0; transform: translateY(5px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Standard Aspect Ratios */
    .frame-land { aspect-ratio: 1216 / 832; }
    .frame-port { aspect-ratio: 832 / 1216; }
    .frame-sq { aspect-ratio: 1 / 1; }

    .asset-frame {
      position: relative;
      width: 100%;
      overflow: hidden;
      background:
        radial-gradient(circle at 50% 42%, rgba(201, 164, 92, 0.08) 0%, rgba(14, 14, 20, 0.96) 72%),
        linear-gradient(180deg, #121218 0%, #09090d 100%);
    }
    .asset-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .frame-ornament {
      position: absolute;
      inset: 10px;
      border: 1px solid rgba(201, 164, 92, 0.16);
    }
    body.eden-is-admin .admin-uploadable { cursor: pointer; }
    body.eden-is-admin .admin-uploadable:hover {
      box-shadow: inset 0 0 0 2px rgba(201, 164, 92, 0.72);
    }

    /* Hero */
    .hero-surface {
      background:
        radial-gradient(circle at 50% 24%, rgba(165, 34, 42, 0.34) 0%, rgba(76, 14, 20, 0.16) 35%, transparent 65%),
        radial-gradient(circle at 50% 85%, rgba(201, 164, 92, 0.12) 0%, transparent 50%),
        linear-gradient(180deg, #09080c 0%, #141016 58%, #09090d 100%);
    }
    .hero-moon {
      width: 180px;
      height: 180px;
      border-radius: 9999px;
      background: radial-gradient(circle at 38% 34%, #d14848 0%, #7d1b22 52%, #29090d 100%);
      box-shadow: 0 0 70px rgba(185, 42, 50, 0.45), 0 0 130px rgba(120, 20, 28, 0.25);
    }

    /* ======================== 3. CONTINENTAL MAP (Pixel-Zoom & Zero-Jitter Pins) ======================== */
    .map-viewport {
      position: relative;
      width: 100%;
      aspect-ratio: 1216 / 832;
      overflow: hidden;
      touch-action: none;
      user-select: none;
      background-color: #13110e;
      cursor: grab;
    }
    .map-viewport.is-dragging { cursor: grabbing; }
    .map-viewport.is-placing { cursor: crosshair; }
    .map-canvas {
      position: absolute;
      top: 0;
      left: 0;
    }
    .map-parchment-bg {
      position: absolute;
      inset: 0;
      background:
        radial-gradient(ellipse at 50% 48%, rgba(201, 164, 92, 0.16) 0%, rgba(68, 52, 34, 0.24) 42%, rgba(18, 15, 12, 0.96) 85%),
        linear-gradient(135deg, #1b1713 0%, #100e0b 50%, #181410 100%);
    }
    .map-grid-lines {
      position: absolute;
      inset: 0;
      background-image:
        linear-gradient(to right, rgba(201, 164, 92, 0.08) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(201, 164, 92, 0.08) 1px, transparent 1px);
      background-size: 10% 10%;
      pointer-events: none;
    }
    .map-pin {
      position: absolute;
      transform: translate(-50%, -50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      background: transparent;
      border: none;
      padding: 6px;
      cursor: pointer;
      z-index: 20;
      pointer-events: auto;
    }
    .map-pin-dot {
      width: 16px;
      height: 16px;
      border-radius: 9999px;
      background-color: #211b14;
      border: 2px solid #c9a45c;
      box-shadow: 0 0 0 4px rgba(9, 9, 13, 0.65), 0 0 12px rgba(0, 0, 0, 0.85);
      transition: background-color 0.15s ease, border-color 0.15s ease;
    }
    .map-pin:hover .map-pin-dot,
    .map-pin.is-selected .map-pin-dot {
      background-color: #e6c884;
      border-color: #fff;
    }
    .map-pin.is-danger .map-pin-dot { border-color: #dc2626; }
    .map-pin.is-danger:hover .map-pin-dot,
    .map-pin.is-danger.is-selected .map-pin-dot {
      background-color: #dc2626;
      border-color: #fecaca;
    }
    .map-pin-label {
      margin-top: 5px;
      padding: 2px 8px;
      border-radius: 6px;
      background-color: rgba(9, 9, 13, 0.9);
      border: 1px solid rgba(201, 164, 92, 0.4);
      color: #efeae0;
      font-family: 'Noto Serif KR', serif;
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
    }
    .map-pin.is-selected .map-pin-label {
      border-color: #e6c884;
      color: #e6c884;
    }

    /* ======================== 4. PER-CATEGORY DETAIL BOX ======================== */
    .eden-cat-detail-box {
      margin-top: 12px;
      padding: 13px 15px;
      border-radius: 12px;
      background: rgba(14, 13, 18, 0.92);
      border: 1px solid rgba(201, 164, 92, 0.36);
      border-left: 3px solid #c9a45c;
    }

    /* ======================== 6. CORRUPTED ARCHIVE (SCROLL GUARANTEED) ======================== */
    #corrupted-archive {
      position: fixed;
      inset: 0;
      z-index: 420;
      overflow-y: auto !important;
      overflow-x: hidden !important;
      max-height: 100vh !important;
      touch-action: pan-y !important;
      -webkit-overflow-scrolling: touch !important;
      background-color: #060507;
    }
    .scanlines-overlay {
      position: fixed;
      inset: 0;
      background: repeating-linear-gradient(
        to bottom,
        rgba(255, 255, 255, 0) 0px,
        rgba(255, 255, 255, 0) 2px,
        rgba(220, 38, 38, 0.05) 3px,
        rgba(0, 0, 0, 0.28) 4px
      );
      pointer-events: none;
      z-index: 1;
    }

    /* Glitch Animation */
    .glitch-flash { animation: glitchBurst 1.05s steps(2, end) forwards; }
    @keyframes glitchBurst {
      0% { filter: none; transform: translate(0, 0); }
      20% { filter: hue-rotate(42deg) contrast(195%); transform: translate(-5px, 2px); }
      45% { filter: invert(16%) contrast(220%); transform: translate(5px, -3px); }
      70% { filter: hue-rotate(-36deg) contrast(190%); transform: translate(-4px, -1px); }
      100% { filter: none; transform: translate(0, 0); }
    }
    .countdown-fill {
      height: 2px;
      width: 0%;
      background: linear-gradient(90deg, #dc2626 0%, #f87171 100%);
      transition: width 5s linear;
    }
    .countdown-fill.running { width: 100%; }

    /* ======================== 7. ADMIN-ONLY UI & LIVE EDIT BAR ======================== */
    .admin-only-flex { display: none !important; }
    body.eden-is-admin .admin-only-flex { display: flex !important; }

    #eden-live-edit-bar {
      position: fixed;
      right: 16px;
      bottom: 76px;
      z-index: 410;
      display: none;
      align-items: center;
      gap: 8px;
      background: rgba(16, 16, 22, 0.96);
      border: 1px solid #c9a45c;
      border-radius: 999px;
      padding: 6px 12px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.6);
    }
    @media (min-width: 1024px) {
      #eden-live-edit-bar { bottom: 20px; }
    }
    body.eden-is-admin #eden-live-edit-bar { display: flex; }

    body.eden-is-admin.eden-live-edit-on [data-live-editable="1"] {
      outline: 1px dashed rgba(230, 200, 132, 0.8);
      outline-offset: 2px;
      cursor: text !important;
      user-select: text !important;
    }
    body.eden-is-admin.eden-live-edit-on [data-live-editable="1"]:focus {
      outline: 2px solid #e6c884;
      background-color: rgba(20, 18, 14, 0.92);
      border-radius: 4px;
    }

    /* Slider */
    .eden-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 6px;
      border-radius: 999px;
      background: linear-gradient(90deg, #3c1e22 0%, #c9a45c 100%);
      outline: none;
    }
    .eden-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: #e6c884;
      border: 2px solid #09090d;
      cursor: pointer;
    }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="min-h-screen antialiased">

  <!-- Hidden File Input (Admin Only) -->
  <input id="global-admin-file-input" type="file" accept="image/*" class="hidden" />
  <!-- Injected HTML Slots (Admin Code Editor) -->
  <div id="custom-html-top"></div>

  <!-- ======================== DESKTOP HEADER (z-index: 350, isolation: isolate) ======================== -->
  <header class="site-header hidden lg:block">
    <div class="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
      <button type="button" data-action="brand-tap" class="flex items-center gap-3 text-left">
        <span class="w-9 h-9 rounded-full border border-gold/60 bg-panel flex items-center justify-center">
          <svg class="w-4 h-4 text-gold" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <circle cx="12" cy="12" r="4"></circle>
            <path d="M12 2v3M12 19v3M2 12h3M19 12h3"></path>
          </svg>
        </span>
        <div class="leading-tight">
          <span class="font-cinzel text-[10px] tracking-[0.22em] text-gold font-bold block">REMNANTS OF EDEN</span>
          <span class="font-serif text-sm text-ivory font-semibold">에덴의 잔재 공식 아카이브</span>
        </div>
      </button>
      <nav class="flex items-center gap-1.5" aria-label="주요 메뉴">
        <button type="button" data-nav="main" class="desktop-nav-btn px-4 py-2 rounded-lg text-sm font-medium text-gold bg-gold/10 border border-gold/40">메인</button>
        <button type="button" data-nav="world" class="desktop-nav-btn px-4 py-2 rounded-lg text-sm font-medium text-parchment hover:text-ivory border border-transparent">세계관</button>
        <button type="button" data-nav="map" class="desktop-nav-btn px-4 py-2 rounded-lg text-sm font-medium text-parchment hover:text-ivory border border-transparent">대륙 지도</button>
        <button type="button" data-nav="generator" class="desktop-nav-btn px-4 py-2 rounded-lg text-sm font-medium text-parchment hover:text-ivory border border-transparent">캐릭터 생성</button>
        <button type="button" data-nav="heroines" class="desktop-nav-btn px-4 py-2 rounded-lg text-sm font-medium text-parchment hover:text-ivory border border-transparent">히로인</button>
        <button type="button" data-nav="simulation" class="desktop-nav-btn px-4 py-2 rounded-lg text-sm font-semibold text-obsidian bg-goldLight hover:bg-gold border border-gold">호감도 체험</button>
      </nav>
    </div>
  </header>

  <!-- ======================== MOBILE TOP HEADER ======================== -->
  <header class="site-header lg:hidden px-4 h-14 flex items-center justify-between">
    <button type="button" data-action="brand-tap" class="flex items-center gap-2.5 text-left">
      <span class="w-7 h-7 rounded-full border border-gold/60 bg-panel flex items-center justify-center">
        <svg class="w-3.5 h-3.5 text-gold" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
          <circle cx="12" cy="12" r="4"></circle>
          <path d="M12 2v3M12 19v3M2 12h3M19 12h3"></path>
        </svg>
      </span>
      <span class="font-serif text-sm font-bold text-ivory">에덴의 잔재</span>
    </button>
    <span class="font-cinzel text-[10px] tracking-[0.2em] text-gold/80">EDEN 412</span>
  </header>

  <!-- ======================== ADMIN ACTIVE BADGE ======================== -->
  <div class="admin-only-flex fixed top-20 right-4 z-[360] items-center gap-2 px-3 py-1.5 rounded-full bg-[#1a0b0e]/95 border border-crimson/70 shadow-lg text-[11px]">
    <span class="w-2 h-2 rounded-full bg-crimson animate-pulse"></span>
    <span class="font-mono font-semibold text-crimsonSoft">관리자</span>
    <button type="button" data-action="open-admin" class="px-2.5 py-1 rounded-full bg-gold text-obsidian font-bold">콘솔 열기</button>
    <button type="button" data-action="lock-admin" class="px-2.5 py-1 rounded-full bg-panel border border-crimson/60 text-crimsonSoft">잠금</button>
  </div>

  <!-- ======================== ADMIN-ONLY LIVE TEXT EDIT BAR ======================== -->
  <div id="eden-live-edit-bar">
    <button type="button" id="eden-live-edit-toggle" class="px-3 py-1.5 rounded-full bg-panelAlt border border-gold/50 text-goldLight text-xs font-semibold">실시간 편집 OFF</button>
    <button type="button" id="eden-live-edit-reset" class="px-3 py-1.5 rounded-full bg-panel border border-crimson/50 text-crimsonSoft text-xs font-semibold">편집 초기화</button>
  </div>

  <!-- ======================== MAIN APP VIEWS ======================== -->
  <main class="pb-24 lg:pb-12">

    <!-- VIEW 1: 메인 -->
    <section id="view-main" class="app-view active">
      <div class="relative hero-surface min-h-[68vh] flex flex-col justify-between overflow-hidden border-b border-gold/20">
        <canvas id="ash-canvas" class="absolute inset-0 w-full h-full z-10"></canvas>
        <div class="absolute inset-0 flex items-center justify-center pb-28 pointer-events-none">
          <div class="hero-moon"></div>
        </div>

        <div class="relative z-20 max-w-4xl mx-auto px-5 pt-14 lg:pt-20 pb-8 text-center my-auto">
          <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-gold/40 bg-obsidian/70 mb-5">
            <span class="w-1.5 h-1.5 rounded-full bg-crimson"></span>
            <span class="font-cinzel text-[11px] tracking-[0.26em] text-goldLight uppercase">Eden Year 412</span>
          </div>
          <h1 class="font-serif text-4xl sm:text-5xl lg:text-7xl font-black text-ivory tracking-tight">에덴의 잔재</h1>
          <p class="font-cinzel text-xs sm:text-sm tracking-[0.36em] text-gold mt-3 uppercase">Remnants of Eden</p>
          <p class="font-serif text-sm sm:text-base text-ivory/90 max-w-xl mx-auto mt-5 leading-relaxed">
            빛과 위선의 제국에서 마지막 잔재를 마주하는 선택의 기록입니다.
          </p>
          <div class="mt-7 flex flex-wrap items-center justify-center gap-3">
            <button type="button" data-nav="world" class="px-6 py-3 rounded-xl bg-gradient-to-r from-gold to-[#a9833d] text-obsidian font-serif font-bold text-sm">세계관 열람</button>
            <button type="button" data-nav="map" class="px-6 py-3 rounded-xl bg-obsidian/85 text-ivory font-serif font-semibold text-sm border border-gold/45">대륙 지도</button>
          </div>
        </div>

        <!-- Main Key Visual (1216x832) -->
        <div class="relative z-20 max-w-4xl mx-auto w-full px-4 sm:px-6 pb-8">
          <div class="eden-card rounded-2xl overflow-hidden">
            <div class="asset-frame frame-land admin-uploadable" data-upload-slot="main_kv">
              <img id="img-main_kv" class="hidden" alt="에덴의 잔재 메인 키 비주얼" />
              <div id="ph-main_kv" class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center pointer-events-none">
                <span class="font-cinzel text-[10px] tracking-[0.26em] text-gold/60 uppercase">Archive Key Visual</span>
                <span class="text-xs text-parchment/75 mt-1">공식 키 비주얼 슬롯 (1216×832)</span>
              </div>
              <div class="frame-ornament"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- World Pillars -->
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-8 grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="eden-card rounded-2xl p-6">
          <h2 class="font-serif text-lg font-bold text-gold mb-2">성흔 (Stigmata)</h2>
          <p class="text-sm text-parchment leading-relaxed">
            에덴의 핵이 붕괴하며 대륙에 퍼진 빛과 질서의 마력입니다. 신성 왕국 엘드리치에서는 타고난 성흔의 크기가 신분과 작위를 결정짓는 척도로 작용합니다.
          </p>
        </div>
        <div class="eden-card rounded-2xl p-6">
          <h2 class="font-serif text-lg font-bold text-crimsonSoft mb-2">마기 (Miasma)</h2>
          <p class="text-sm text-parchment leading-relaxed">
            대륙 외곽의 균열에서 스며 나오는 침식의 힘입니다. 성흔과의 균형이 무너져 과도하게 노출되면 육체가 변이하거나 이성을 잃는 침식 상태에 빠집니다.
          </p>
        </div>
      </div>

      <!-- Footer Glitch Trigger + Admin Button -->
      <footer class="max-w-6xl mx-auto px-4 sm:px-6 pb-8">
        <div id="glitch-footer-box" role="button" tabindex="0" class="rounded-2xl border border-gold/25 bg-panel overflow-hidden cursor-pointer hover:border-crimson/70 transition-colors">
          <div id="glitch-countdown-bar" class="countdown-fill"></div>
          <div class="p-6 text-center">
            <p class="font-mono text-[11px] tracking-[0.22em] text-parchment">ARCHIVE RECORD // EDEN-0412</p>
            <p class="text-xs text-ivory/85 mt-2">신성 왕국 엘드리치 공식 기록 보관소의 마지막 구역입니다.</p>
            <p id="glitch-status-line" class="font-mono text-[11px] text-gold/80 mt-2">신호 불안정 구역이 감지되었습니다. 5초 후 자동 전환되며 클릭 시 즉시 확인합니다.</p>
          </div>
        </div>
        <div class="mt-4 flex flex-col sm:flex-row items-center justify-between gap-2 px-1 text-[11px] text-parchment/75">
          <span>© Remnants of Eden Official Archive</span>
          <button type="button" data-action="open-auth" class="px-3 py-1.5 rounded-lg border border-gold/25 text-parchment hover:text-gold hover:border-gold flex items-center gap-1.5">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="11" rx="2"></rect>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
            </svg>
            <span>관리</span>
          </button>
        </div>
      </footer>
    </section>

    <!-- VIEW 2: 세계관 (연대기 / 세력 / 경제) -->
    <section id="view-world" class="app-view max-w-6xl mx-auto px-4 sm:px-6 py-8">
      <div class="text-center mb-6">
        <span class="font-cinzel text-[11px] tracking-[0.28em] text-gold uppercase">World Archive</span>
        <h2 class="font-serif text-3xl font-bold text-ivory mt-1">세계관 기록</h2>
      </div>
      <div class="flex flex-wrap justify-center gap-2 mb-7">
        <button type="button" data-wtab="eras" class="world-subtab-btn px-5 py-2.5 rounded-xl text-sm font-serif font-bold bg-gold text-obsidian">연대기</button>
        <button type="button" data-wtab="factions" class="world-subtab-btn px-5 py-2.5 rounded-xl text-sm font-serif font-semibold bg-panel text-parchment border border-gold/25">세력 및 권력</button>
        <button type="button" data-wtab="economy" class="world-subtab-btn px-5 py-2.5 rounded-xl text-sm font-serif font-semibold bg-panel text-parchment border border-gold/25">생활 및 화폐</button>
      </div>

      <div id="wpanel-eras" class="world-panel">
        <div class="flex items-center justify-between mb-3">
          <span class="text-xs text-parchment">좌우 버튼으로 4개 연대기 기록을 전환합니다.</span>
          <div class="flex gap-2">
            <button type="button" id="era-prev" class="w-9 h-9 rounded-full border border-gold/35 bg-panel text-gold">‹</button>
            <button type="button" id="era-next" class="w-9 h-9 rounded-full border border-gold/35 bg-panel text-gold">›</button>
          </div>
        </div>
        <div id="era-carousel" class="flex gap-4 overflow-x-auto snap-x snap-mandatory scroll-smooth no-scrollbar pb-2"></div>
      </div>

      <div id="wpanel-factions" class="world-panel hidden">
        <div id="factions-grid" class="grid grid-cols-1 lg:grid-cols-2 gap-5"></div>
      </div>

      <div id="wpanel-economy" class="world-panel hidden grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="eden-card rounded-2xl p-5">
          <h3 class="font-serif font-bold text-ivory text-base mb-1">동화 (코퍼)</h3>
          <span class="text-[11px] font-mono text-parchment block mb-3">기초 생활 화폐</span>
          <p class="text-xs text-parchment leading-relaxed">평민의 일용품과 여관 숙박, 주점 식사 등 일상 거래에 폭넓게 사용됩니다.</p>
        </div>
        <div class="eden-card rounded-2xl p-5">
          <h3 class="font-serif font-bold text-ivory text-base mb-1">은화 (실버)</h3>
          <span class="text-[11px] font-mono text-parchment block mb-3">1실버 = 100코퍼</span>
          <p class="text-xs text-parchment leading-relaxed">하급 용병의 보수와 무기 수리비, 변경 기사단 준기사의 급여 단위입니다.</p>
        </div>
        <div class="eden-card rounded-2xl p-5">
          <h3 class="font-serif font-bold text-ivory text-base mb-1">금화 (골드)</h3>
          <span class="text-[11px] font-mono text-parchment block mb-3">1골드 = 100실버</span>
          <p class="text-xs text-parchment leading-relaxed">귀족의 사교 경비와 고급 마력석, 정식 기사단의 작전 자금으로 유통됩니다.</p>
        </div>
        <div class="eden-card rounded-2xl p-5">
          <h3 class="font-serif font-bold text-goldLight text-base mb-1">성흔석</h3>
          <span class="text-[11px] font-mono text-crimsonSoft block mb-3">희귀 전략 자산</span>
          <p class="text-xs text-parchment leading-relaxed">화폐 이상의 가치를 지닌 고대 마력 결정체로 암시장과 성황청에서 거래됩니다.</p>
        </div>
      </div>
    </section>

    <!-- VIEW 3: 대륙 지도 (Pixel Zoom + Zero-Jitter Pins + Quick Chips + #map-detail-panel) -->
    <section id="view-map" class="app-view max-w-6xl mx-auto px-4 sm:px-6 py-8">
      <div class="text-center mb-5">
        <span class="font-cinzel text-[11px] tracking-[0.28em] text-gold uppercase">Continental Map</span>
        <h2 class="font-serif text-3xl font-bold text-ivory mt-1">에덴 대륙 지도</h2>
      </div>

      <div id="map-quick-chips" class="flex flex-wrap justify-center gap-2 mb-5"></div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <div class="lg:col-span-8 eden-card rounded-2xl p-3 sm:p-4">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <span id="map-zoom-label" class="font-mono text-xs text-goldLight">배율 100%</span>
            <div class="flex items-center gap-1.5">
              <button type="button" id="map-zoom-out" class="px-3 py-1.5 rounded-lg bg-obsidian border border-gold/30 text-ivory text-xs">축소 (-)</button>
              <button type="button" id="map-zoom-in" class="px-3 py-1.5 rounded-lg bg-obsidian border border-gold/30 text-ivory text-xs">확대 (+)</button>
              <button type="button" id="map-zoom-reset" class="px-3 py-1.5 rounded-lg bg-obsidian border border-gold/30 text-gold text-xs">초기화</button>
            </div>
          </div>
          <div id="map-viewport" class="map-viewport rounded-xl border border-gold/35">
            <div id="map-canvas" class="map-canvas">
              <div class="map-parchment-bg"></div>
              <div class="map-grid-lines"></div>
              <img id="img-map_bg" class="hidden absolute inset-0 w-full h-full object-cover pointer-events-none" alt="에덴 대륙 지도" />
              <div id="map-pins-layer" class="absolute inset-0"></div>
            </div>
          </div>
        </div>
        <aside id="map-detail-panel" class="lg:col-span-4 eden-card rounded-2xl p-5 sm:p-6 lg:sticky lg:top-20"></aside>
      </div>
    </section>

    <!-- VIEW 4: 캐릭터 생성 (8 Categories × 10 Options, Per-Category Detail Box ONLY) -->
    <section id="view-generator" class="app-view max-w-6xl mx-auto px-4 sm:px-6 py-8">
      <div class="text-center mb-6">
        <span class="font-cinzel text-[11px] tracking-[0.28em] text-gold uppercase">Character Origin</span>
        <h2 class="font-serif text-3xl font-bold text-ivory mt-1">캐릭터 생성</h2>
        <p class="text-xs sm:text-sm text-parchment mt-1.5">각 카테고리 항목을 클릭하면 해당 카테고리 바로 아래에 상세 설정 설명이 표시됩니다.</p>
      </div>
      <div class="flex flex-wrap justify-center gap-3 mb-7">
        <button type="button" id="btn-roll-origins" class="px-7 py-3 rounded-xl bg-gradient-to-r from-[#8f1d24] to-[#b91c1c] text-ivory font-serif font-bold text-sm border border-gold/50">무작위 조합 굴리기</button>
        <button type="button" id="btn-copy-origin-top" class="px-5 py-3 rounded-xl bg-gold text-obsidian font-serif font-bold text-sm">선택 키워드 복사</button>
      </div>

      <div id="origin-categories-grid" class="grid grid-cols-1 lg:grid-cols-2 gap-5 mb-7"></div>

      <div class="eden-card rounded-2xl p-5">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <h3 class="font-serif text-lg font-bold text-gold">선택 키워드 조합</h3>
          <button type="button" id="btn-copy-origin-box" class="px-4 py-2 rounded-lg bg-gold text-obsidian text-xs font-bold">복사하기</button>
        </div>
        <textarea id="origin-copy-textarea" readonly rows="8" class="w-full rounded-xl bg-obsidian border border-gold/30 p-4 font-mono text-xs sm:text-sm text-ivory leading-relaxed"></textarea>
      </div>
    </section>

    <!-- VIEW 5: 히로인 4인 (2×2 Grid, Standalone Quotes) -->
    <section id="view-heroines" class="app-view max-w-4xl mx-auto px-4 sm:px-6 py-8">
      <div class="text-center mb-7">
        <span class="font-cinzel text-[11px] tracking-[0.28em] text-gold uppercase">Main Heroines</span>
        <h2 class="font-serif text-3xl font-bold text-ivory mt-1">공식 주요 인물</h2>
      </div>
      <div id="heroines-grid" class="max-w-[780px] mx-auto grid grid-cols-1 sm:grid-cols-2 gap-5"></div>
    </section>

    <!-- VIEW 6: 호감도 체험 -->
    <section id="view-simulation" class="app-view max-w-5xl mx-auto px-4 sm:px-6 py-8">
      <div class="text-center mb-6">
        <span class="font-cinzel text-[11px] tracking-[0.28em] text-gold uppercase">Affinity Experience</span>
        <h2 class="font-serif text-3xl font-bold text-ivory mt-1">호감도 체험</h2>
      </div>
      <div id="sim-selector-bar" class="flex flex-wrap justify-center gap-2 mb-6"></div>
      <div class="eden-card rounded-2xl p-5 grid grid-cols-1 md:grid-cols-12 gap-6 items-start">
        <div class="md:col-span-5">
          <div class="asset-frame frame-port rounded-xl border border-gold/25 admin-uploadable" id="sim-portrait-frame">
            <img id="sim-portrait-img" class="hidden" alt="인물 반응 이미지" />
            <div id="ph-sim-portrait" class="absolute inset-0 flex items-center justify-center p-4 text-center pointer-events-none">
              <span class="text-xs text-parchment/70">인물 반응 이미지 슬롯 (832×1216)</span>
            </div>
            <div class="frame-ornament"></div>
          </div>
        </div>
        <div class="md:col-span-7 space-y-4">
          <div class="flex items-center justify-between">
            <span id="sim-hero-name" class="font-serif text-xl font-bold text-gold"></span>
            <span id="sim-score-readout" class="font-mono text-sm text-ivory">40 / 200</span>
          </div>
          <div class="w-full h-2.5 rounded-full bg-obsidian border border-gold/30 overflow-hidden">
            <div id="sim-score-bar" class="h-full bg-gradient-to-r from-[#8f1d24] to-gold transition-all duration-300" style="width: 20%;"></div>
          </div>
          <div class="p-4 rounded-xl bg-obsidian/85 border border-gold/20">
            <p id="sim-scenario-text" class="text-sm text-ivory leading-relaxed"></p>
          </div>
          <div id="sim-choices-container" class="space-y-2.5"></div>
          <div id="sim-reaction-panel" class="hidden p-4 rounded-xl bg-panelAlt border border-gold/35 space-y-2">
            <div class="flex items-center justify-between">
              <span id="sim-reaction-speaker" class="font-serif font-bold text-sm text-gold"></span>
              <span id="sim-reaction-badge" class="font-mono text-[11px] px-2.5 py-0.5 rounded bg-obsidian border border-gold/30"></span>
            </div>
            <p id="sim-reaction-action" class="text-xs text-parchment italic"></p>
            <p id="sim-reaction-dialogue" class="text-sm text-ivory leading-relaxed"></p>
            <p id="sim-status-note" class="text-[11px] text-parchment pt-2 border-t border-gold/15"></p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ======================== MOBILE BOTTOM NAV ======================== -->
  <nav class="lg:hidden fixed bottom-0 left-0 right-0 z-[340] bg-obsidian/96 border-t border-gold/25">
    <div class="grid grid-cols-6 h-16">
      <button type="button" data-nav="main" class="mobile-nav-btn flex flex-col items-center justify-center text-[10px] text-gold">메인</button>
      <button type="button" data-nav="world" class="mobile-nav-btn flex flex-col items-center justify-center text-[10px] text-parchment">세계관</button>
      <button type="button" data-nav="map" class="mobile-nav-btn flex flex-col items-center justify-center text-[10px] text-parchment">지도</button>
      <button type="button" data-nav="generator" class="mobile-nav-btn flex flex-col items-center justify-center text-[10px] text-parchment">생성</button>
      <button type="button" data-nav="heroines" class="mobile-nav-btn flex flex-col items-center justify-center text-[10px] text-parchment">히로인</button>
      <button type="button" data-nav="simulation" class="mobile-nav-btn flex flex-col items-center justify-center text-[10px] text-parchment">호감도</button>
    </div>
  </nav>

  <!-- ======================== CORRUPTED ARCHIVE (SCROLL GUARANTEED) ======================== -->
  <section id="corrupted-archive" class="hidden font-mono">
    <div class="scanlines-overlay"></div>
    <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 py-8 pb-20">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-5 mb-6 border-b border-red-900/80">
        <div>
          <span class="text-[11px] text-crimson font-bold tracking-widest">[SYSTEM ERROR // UNAUTHORIZED ARCHIVE]</span>
          <h2 class="text-2xl font-bold text-red-100 mt-1">비인가 개체 기록 보관소</h2>
        </div>
        <button type="button" id="btn-exit-corrupted" class="px-4 py-2 rounded-lg border border-gold/60 text-gold hover:bg-gold hover:text-obsidian text-xs font-bold">공식 아카이브 복귀</button>
      </div>

      <!-- Rachel von Crimson -->
      <div class="rounded-2xl border border-red-800/80 bg-[#110507]/95 p-5 mb-6 grid grid-cols-1 sm:grid-cols-12 gap-5 items-start">
        <div class="sm:col-span-4 max-w-[260px] mx-auto w-full">
          <div class="asset-frame frame-port rounded-xl border border-red-900/80 admin-uploadable" data-upload-slot="npc_rachel">
            <img id="img-npc_rachel" class="hidden" alt="레이첼 폰 크림슨" />
            <div id="ph-npc_rachel" class="absolute inset-0 flex items-center justify-center p-4 text-center pointer-events-none">
              <span class="text-xs text-crimsonSoft font-bold">[LOCKED VISUAL]</span>
            </div>
          </div>
        </div>
        <div class="sm:col-span-8 space-y-3">
          <span class="inline-block px-2.5 py-0.5 rounded bg-red-900/70 text-red-100 text-[10px] font-bold">EXPOSED RECORD // NPC-01</span>
          <h3 class="font-serif text-2xl font-bold text-red-100">레이첼 폰 크림슨</h3>
          <p class="text-xs text-red-200/90 leading-relaxed">
            21세 준기사. 짧고 역동적인 붉은 단발머리와 먹이를 노리는 듯 날카로운 오렌지빛 눈매를 지녔다. 탄탄하고 다부진 체격에 오래된 전투 흉터와 굳은살이 섞인 손으로 짧은 검을 쥔다.
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
            <div class="p-3 rounded-lg bg-black/60 border border-red-900/70"><span class="text-crimson font-bold block">소속</span>북부 변경 벨마르 · 변경 기사단 3번대</div>
            <div class="p-3 rounded-lg bg-black/60 border border-red-900/70"><span class="text-crimson font-bold block">호감도 로그</span><span class="text-crimsonSoft font-bold">30 / 200 [고정 오류]</span></div>
          </div>
        </div>
      </div>

      <h3 class="text-sm font-bold text-crimsonSoft tracking-wider mb-4">[REDACTED ARCHIVE // 미공개 개체 3인]</h3>
      <div id="redacted-npcs-grid" class="grid grid-cols-1 sm:grid-cols-3 gap-4"></div>
    </div>
  </section>

  <!-- ======================== GLITCH WARNING MODAL ======================== -->
  <div id="glitch-warning-modal" class="hidden fixed inset-0 z-[430] flex items-center justify-center bg-black/90 p-4">
    <div class="w-full max-w-md rounded-xl border-2 border-crimson bg-terminal p-6 font-mono">
      <p class="text-xs font-bold text-crimson tracking-widest mb-3">[SYSTEM WARNING]</p>
      <p class="text-sm text-red-100 leading-relaxed mb-5">비인가 개체 기록이 감지되었습니다. 강제 동기화를 진행할까요?</p>
      <div class="flex flex-col gap-2">
        <button type="button" id="btn-enter-corrupted" class="w-full py-3 rounded-lg bg-crimson text-white text-xs font-bold">비인가 기록 열기</button>
        <button type="button" id="btn-cancel-glitch" class="w-full py-2 text-[11px] text-red-300">취소</button>
      </div>
    </div>
  </div>

  <!-- ======================== ADMIN AUTH MODAL (STRICTLY "관계자 외 출입 금지") ======================== -->
  <div id="admin-auth-modal" class="hidden fixed inset-0 z-[440] flex items-center justify-center bg-black/88 p-4">
    <div class="w-full max-w-sm rounded-2xl eden-card p-6 border-crimson/50">
      <h3 class="font-serif text-lg font-bold text-gold mb-2">관리자 인증</h3>
      <p class="text-xs text-crimsonSoft font-semibold mb-4">관계자 외 출입 금지</p>
      <input id="admin-pw-input" type="password" autocomplete="off" placeholder="비밀번호" class="w-full rounded-xl bg-obsidian border border-gold/35 px-4 py-2.5 text-sm font-mono text-ivory mb-2 focus:outline-none focus:border-gold" />
      <p id="admin-pw-error" class="hidden text-xs text-crimsonSoft mb-3">관계자 외 출입 금지</p>
      <div class="flex gap-2 mt-3">
        <button type="button" id="btn-submit-auth" class="flex-1 py-2.5 rounded-xl bg-gold text-obsidian font-bold text-xs">확인</button>
        <button type="button" id="btn-cancel-auth" class="px-4 py-2.5 rounded-xl bg-panel border border-gold/25 text-parchment text-xs">취소</button>
      </div>
    </div>
  </div>

  <!-- ======================== ADMIN CONSOLE (4 TABS — NO '텍스트 편집' TAB) ======================== -->
  <div id="admin-console-modal" class="hidden fixed inset-0 z-[450] flex items-center justify-center bg-black/88 p-3 sm:p-6">
    <div class="w-full max-w-5xl max-h-[90vh] flex flex-col rounded-2xl eden-card border-crimson/50 overflow-hidden">
      <div class="px-5 py-4 bg-[#17090b] border-b border-crimson/40 flex flex-wrap items-center justify-between gap-3">
        <div>
          <span class="font-mono text-[10px] tracking-[0.22em] text-crimsonSoft uppercase">Admin Console</span>
          <h3 class="font-serif text-lg font-bold text-ivory">에덴의 잔재 통합 관리 콘솔</h3>
        </div>
        <div class="flex flex-wrap items-center gap-1.5">
          <button type="button" data-atab="images" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-gold text-obsidian">이미지 일괄 관리</button>
          <button type="button" data-atab="map" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-obsidian text-parchment border border-gold/25">지도 좌표 관리</button>
          <button type="button" data-atab="code" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-obsidian text-parchment border border-gold/25">코드 편집</button>
          <button type="button" data-atab="security" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-obsidian text-parchment border border-gold/25">보안·백업·초기 복구</button>
          <button type="button" id="btn-close-admin" class="px-3 py-1.5 rounded-lg bg-panel border border-gold/30 text-ivory text-xs">닫기</button>
        </div>
      </div>
      <div class="p-5 overflow-y-auto flex-1 space-y-5">
        <div id="apanel-images" class="admin-panel space-y-5"></div>
        <div id="apanel-map" class="admin-panel hidden space-y-4"></div>
        <div id="apanel-code" class="admin-panel hidden space-y-4"></div>
        <div id="apanel-security" class="admin-panel hidden space-y-4"></div>
      </div>
    </div>
  </div>

  <!-- Factory Reset Confirm Modal -->
  <div id="reset-confirm-modal" class="hidden fixed inset-0 z-[460] flex items-center justify-center bg-black/90 p-4">
    <div class="w-full max-w-sm rounded-2xl eden-card border-crimson p-6 space-y-4">
      <h4 class="font-serif text-lg font-bold text-crimsonSoft">공장 초기화 확인</h4>
      <p class="text-xs text-parchment leading-relaxed">저장된 이미지, 지도 좌표, 코드 스냅샷, 실시간 텍스트 편집 기록, 비밀번호가 모두 초기 상태로 복구됩니다. 계속할까요?</p>
      <div class="flex gap-2">
        <button type="button" id="btn-confirm-factory-reset" class="flex-1 py-2.5 rounded-xl bg-crimson text-white font-bold text-xs">초기 복구 실행</button>
        <button type="button" id="btn-cancel-factory-reset" class="px-4 py-2.5 rounded-xl bg-panel border border-gold/30 text-ivory text-xs">취소</button>
      </div>
    </div>
  </div>

  <div id="custom-html-bottom"></div>
  <div id="toast" class="hidden fixed bottom-24 lg:bottom-8 left-1/2 -translate-x-1/2 z-[470] px-5 py-2.5 rounded-full bg-gold text-obsidian text-xs font-bold shadow-xl whitespace-nowrap"></div>

  <script>
    (() => {
      /* ======================== 8. GLOBAL CLEANUP REGISTRY ======================== */
      const REG_KEY = '__edenCleanRegistry';
      if (window[REG_KEY] && typeof window[REG_KEY].disposeAll === 'function') {
        window[REG_KEY].disposeAll();
      }
      const registry = {
        cleanups: [],
        on(target, type, fn, opts) {
          target.addEventListener(type, fn, opts);
          this.cleanups.push(() => target.removeEventListener(type, fn, opts));
        },
        disposeAll() {
          this.cleanups.forEach((fn) => { try { fn(); } catch {} });
          this.cleanups = [];
        }
      };
      window[REG_KEY] = registry;

      /* ======================== STORAGE KEYS ======================== */
      const LS_PW = 'eden_admin_pw_v6';
      const LS_REGIONS = 'eden_regions_v6';
      const LS_FOCALS = 'eden_focals_v6';
      const LS_SIM = 'eden_sim_state_v6';
      const LS_SNAPS = 'eden_code_snapshots_v6';
      const LS_DRAFT = 'eden_code_draft_v6';
      const LS_LIVE_TEXT = 'eden_live_texts_v6';
      const DEFAULT_PW = '0412';

      /* ======================== DATA ======================== */
      const ERAS = [
        { id: 'myth', badge: '신화의 시대', title: '신화의 시대 대붕괴', desc: '하늘을 떠받치던 백색 신전과 고대 아치들이 붉은 폭풍 구름 아래에서 무너져 내린 파멸의 서막입니다.' },
        { id: 'year0', badge: '에덴력 0년', title: '태양의 성배 강림', desc: '검은 분지 한가운데 황금빛 빛기둥과 함께 성배가 강림하며 신성 왕국 엘드리치가 건국되었습니다.' },
        { id: 'year407', badge: '에덴력 407년', title: '북방 대균열', desc: '북부 설원 협곡이 찢어지며 칠흑과 보랏빛 심연의 균열이 열렸고, 대륙의 질서가 흔들리기 시작했습니다.' },
        { id: 'year412', badge: '에덴력 412년', title: '현재, 재활성화', desc: '잠잠하던 균열이 대륙 전역에서 다시 열리며 모든 세력이 마지막 선택을 앞두고 있습니다.' }
      ];

      const FACTIONS = [
        { id: 'eldritch', name: '신성 왕국 엘드리치', desc: '대륙 중앙의 질서와 평화를 수호하는 절대 왕권 국가이나, 3대 대귀족이 군권과 재정을 장악하고 있습니다.' },
        { id: 'church', name: '성황청', desc: '치유와 정화를 담당하는 초국가적 교단이지만, 이면에서는 이단 심문과 성흔석 회수를 강행합니다.' },
        { id: 'abyss', name: '심연의 균열', desc: '대륙 외곽의 균열에서 번져 나오는 마족과 변이체 무리로, 고대 에덴의 그림자와 연결되어 있습니다.' },
        { id: 'alliance', name: '변경 자유 연맹 및 용병단', desc: '혈통보다 실력과 정보, 암시장 거래를 우선하는 변경 지역의 현실주의 연합입니다.' }
      ];

      const DEFAULT_REGIONS = {
        aurea: { id: 'aurea', name: '중앙 왕도 아우레아', x: 50, y: 48, faction: '신성 왕국 엘드리치 · 성황청', danger: '★☆☆☆☆', isDanger: false, summary: '대륙의 정치와 종교 중심지', desc: '3대 대귀족과 왕실, 성황청 본산이 모인 황금빛 거대 도시입니다. 화려한 겉모습 뒤로 권력 암투가 짙게 깔려 있습니다.' },
        belmar: { id: 'belmar', name: '북부 변경 도시 벨마르', x: 50, y: 20, faction: '변경 기사단 · 모험가 길드', danger: '★★★★☆', isDanger: true, summary: '안개와 찬비의 최전선 군사 도시', desc: '북방 대균열 참사 이후 가장 잦은 마수 침공이 벌어지는 최전선입니다.' },
        calion: { id: 'calion', name: '서부 항구도시 칼리온', x: 20, y: 52, faction: '변경 자유 연맹 · 해상 상단', danger: '★★★☆☆', isDanger: false, summary: '무법과 거래가 공존하는 자유 항구', desc: '해상 무역과 암시장의 중심지로 은화와 정보만 있다면 무엇이든 구할 수 있습니다.' },
        mountains: { id: 'mountains', name: '동부 설산', x: 80, y: 36, faction: '추방된 마법 학도 · 고대 수호자', danger: '★★★★☆', isDanger: false, summary: '눈보라 속 고대 유적지', desc: '신화 시대 에덴의 파편이 가장 많이 잠들어 있으며 이단 마법사들이 숨어 연구를 이어갑니다.' },
        desert: { id: 'desert', name: '남부 잿빛 사막', x: 52, y: 80, faction: '심연의 균열 · 고위 마족', danger: '★★★★★', isDanger: true, summary: '마기에 오염된 최상위 위험 구역', desc: '대규모 균열과 고위 마족의 전초기지가 자리 잡아 생명이 사라져 가는 황무지입니다.' }
      };

      const ORIGIN_CATEGORIES = [
        { key: 'race', label: '인종', options: [
          ['인간', '성흔 적응력은 평범하나 모든 계급과 환경에 무난하게 융화됩니다. 제국 내 가장 많은 수를 차지해 어떤 권역에서도 의심을 덜 받습니다.'],
          ['엘프', '마력 친화력과 수명이 뛰어나나 왕국 내 배타적 시선을 받기 쉽습니다. 고대 유적과 성흔 해석에서 강점을 발휘합니다.'],
          ['다크엘프', '암시야와 침식 저항력이 높으나 빛의 교단으로부터 기피당합니다. 어둠과 지하 통로에서 생존력이 뛰어납니다.'],
          ['드워프', '강인한 체력과 대장·세공 기술에 특화되었으며 마기 내성이 강합니다. 장비 개량과 내구도 관리에 유리합니다.'],
          ['수인', '감각과 신체 능력이 탁월하나 중앙 왕도에서는 하층민 취급을 받습니다. 변경의 추적과 기습전에서 활약합니다.'],
          ['하프엘프', '인간과 엘프 양쪽의 재능을 지녔으나 어느 사회에도 온전히 속하지 못합니다. 유연한 적응력이 무기입니다.'],
          ['하프마족', '압도적 전투력과 마기 저항력을 지녔으나 성황청의 심문 표적이 됩니다. 정체를 숨기는 판단력이 필수입니다.'],
          ['호문쿨루스', '고통과 피로를 덜 느끼나 마력 공급이 불안정하면 쇠약해집니다. 감정이 무뎌 냉철한 판단에 능합니다.'],
          ['아라크네 혼혈', '독성과 민첩성이 뛰어나나 특징을 드러내면 배척당합니다. 사막과 어두운 실내에서 기동력이 극대화됩니다.'],
          ['성흔의 아이', '미지의 에덴 파편을 몸에 품고 태어난 희귀 혈통입니다. 여러 권력 세력의 추적을 동시에 받게 됩니다.']
        ]},
        { key: 'origin', label: '출신 권역', options: [
          ['중앙 왕도 아우레아', '귀족 사교계와 정치 암투에 익숙한 화려한 도시 출신입니다. 권력자들의 언어와 예법에 밝습니다.'],
          ['아우레아 빈민가', '화려한 수도의 그늘 아래에서 생존과 절도를 배운 밑바닥 출신입니다. 뒷골목의 위험을 본능적으로 감지합니다.'],
          ['북부 변경 벨마르', '안개와 마수가 들끓는 최전선 군사 도시 출신입니다. 거친 날씨와 실전 규율에 익숙합니다.'],
          ['벨마르 외곽 폐허', '균열이 빈번히 열리는 위험 지대에서 홀로 살아남은 출신입니다. 마수의 습성을 누구보다 잘 압니다.'],
          ['서부 항구 칼리온', '해상 무역과 정보, 돈의 흐름에 밝은 자유 항구 출신입니다. 협상과 시세 파악에 뛰어납니다.'],
          ['칼리온 암시장', '밀수와 암거래, 뒷세계의 규칙에 통달한 무법지대 출신입니다. 위조 신분과 은닉에 능합니다.'],
          ['동부 설산 유적', '눈보라와 마법 유적이 공존하는 고립된 산악 출신입니다. 혹한과 고대 마법에 익숙합니다.'],
          ['동부 변경 고원', '척박한 자연과 고대 전승을 간직한 마을 출신입니다. 끈기와 공동체 의식이 강합니다.'],
          ['남부 사막 오아시스', '마기 오염을 피해 생존자들이 모인 폐쇄 요새 출신입니다. 물자와 독 관리에 철저합니다.'],
          ['남부 사막 추방자 캠프', '왕국과 교단에서 버려진 죄수·유랑민의 무법 지대 출신입니다. 어떤 수단도 마다하지 않습니다.']
        ]},
        { key: 'status', label: '신분', options: [
          ['몰락 귀족 서자', '예법과 검술 기초는 익혔으나 뒷배가 없어 스스로 증명해야 합니다. 가문의 이름을 되찾거나 버릴 갈림길에 섭니다.'],
          ['변경 견습 기사', '공식 최하단 계급으로 보급은 보장되나 사지로 내몰리기 쉽습니다. 동료와의 결속이 생존의 열쇠입니다.'],
          ['자유 용병', '오직 실력과 의뢰금으로만 움직이는 실전파입니다. 소속에 얽매이지 않고 이익이 큰 쪽을 선택합니다.'],
          ['견습 신관', '치유와 신성력 기초를 다루나 교단의 위선과 비밀을 목격했습니다. 신앙과 현실 사이에서 흔들립니다.'],
          ['이단 심문 후보', '마기와 금기를 추적하도록 훈련받은 냉혹한 집행자입니다. 사람의 거짓말과 두려움을 간파합니다.'],
          ['추방 마법 학도', '아카데미에서 쫓겨나 금지된 마법에 손을 댄 지식인입니다. 진실을 위해서라면 위험을 감수합니다.'],
          ['뒷골목 정보상', '대륙의 소문과 밀수 루트, 에덴 파편 시세에 정통합니다. 칼보다 정보로 판을 뒤집습니다.'],
          ['상단 호위무사', '여러 권역을 오가며 다양한 무력과 협상 기술을 익혔습니다. 지역별 문화와 금기에 밝습니다.'],
          ['전쟁 고아', '밑바닥에서 굴러온 생존 전문가로 경계심이 극도로 강합니다. 쉽게 등을 맡기지 않습니다.'],
          ['파문 대장장이 제자', '무기 구조와 마력석 세공에 능한 기술자 출신입니다. 장비의 약점을 한눈에 알아봅니다.']
        ]},
        { key: 'combat', label: '전투 스타일', options: [
          ['정통 기사 검술', '공방의 균형이 완벽한 정면 돌파형 전투법입니다. 어떤 적을 상대로도 안정적으로 버텨냅니다.'],
          ['귀족 세검술', '빠른 찌르기와 급소 공략에 특화된 유연한 전투법입니다. 1대1 결투에서 압도적입니다.'],
          ['중무장 전위', '최전선에서 마수의 공격을 막아내는 방어형 전위입니다. 동료의 안전을 최우선으로 합니다.'],
          ['은신·암살', '기동성과 기습, 독을 활용해 적을 단숨에 무력화합니다. 어둠과 지형지물을 적극 이용합니다.'],
          ['원소 광역 마법', '화염·빙결·뇌격으로 다수의 적을 제압합니다. 마력 소모 관리가 관건입니다.'],
          ['금기·흑마법', '마기와 저주를 다루어 적을 침식시키는 위험한 방식입니다. 사용할수록 이성의 경계가 흔들립니다.'],
          ['원거리 저격', '안개 낀 전장이나 외곽 숲에서 거리를 유지하며 급소를 노립니다. 시야 확보가 중요합니다.'],
          ['신성 치유·보조', '아군 회복과 마기 정화에 특화된 지원형입니다. 장기전에서 팀의 중심이 됩니다.'],
          ['장병기 제압', '긴 리치로 다수의 마수를 견제하며 거리를 지배합니다. 좁은 협곡과 성벽에서 강합니다.'],
          ['마력 공학·연금', '폭발물, 독약, 마력 함정으로 판을 뒤집는 전술가입니다. 사전 준비가 승패를 가릅니다.']
        ]},
        { key: 'weapon', label: '무기', options: [
          ['장검', '균형 잡힌 길이와 무게로 모든 상황에 대응하는 표준 무기입니다.'],
          ['레이피어', '날렵한 칼날로 갑옷의 틈새와 급소를 정확히 찌르는 세검입니다.'],
          ['대검과 방패', '묵직한 일격과 견고한 방어를 동시에 책임지는 전선용 무구입니다.'],
          ['쌍단검', '빠른 연격과 기습에 최적화된 경량 암살 무기입니다.'],
          ['마법 지팡이', '성흔의 마력을 증폭해 원소 술식을 안정적으로 발현합니다.'],
          ['금기 마도서', '고대의 저주와 마기 술식이 기록된 위험한 촉매입니다.'],
          ['장궁·석궁', '원거리에서 소리 없이 적을 제압하는 사격 무기입니다.'],
          ['황동 성표', '신성력을 집중해 치유와 정화를 일으키는 성직자의 무기입니다.'],
          ['할버드', '베기와 찌르기를 모두 구사하며 다수의 적을 밀어내는 장병기입니다.'],
          ['연금 폭탄 키트', '화염병, 연막탄, 해독제를 조합해 전술적 변수를 만듭니다.']
        ]},
        { key: 'alignment', label: '성향', options: [
          ['질서 선', '규율과 명예를 지키며 약자를 보호하는 이상주의자입니다.'],
          ['중립 선', '법이나 관습보다 눈앞의 생명을 구하는 데 가치를 둡니다.'],
          ['혼돈 선', '부패한 제도를 거부하고 자신만의 방식으로 정의를 실현합니다.'],
          ['질서 중립', '질서와 계약, 규율의 유지를 최우선으로 판단합니다.'],
          ['완전 중립', '어떤 세력에도 치우치지 않고 상황의 균형을 따집니다.'],
          ['혼돈 중립', '오직 자신의 자유와 직감에 따라 움직이는 방랑자입니다.'],
          ['질서 악', '제도와 계약을 무기로 삼아 냉정하게 이득과 권력을 챙깁니다.'],
          ['중립 악', '생존과 목적을 위해서라면 배신도 서슴지 않는 현실주의자입니다.'],
          ['혼돈 악', '혼란과 파괴 속에서 쾌감과 힘을 찾는 위험한 인물입니다.'],
          ['침묵의 관찰자', '선악을 재단하지 않고 모든 사건의 결말을 냉정히 기록합니다.']
        ]},
        { key: 'past', label: '과거사', options: [
          ['대균열의 목격자', '5년 전 북방 대균열이 열리던 순간의 진실을 직접 목격하고 살아남았습니다.'],
          ['배신당한 생존자', '과거 소속 부대나 가문에게 버림받고 홀로 지옥에서 기어 나왔습니다.'],
          ['이단자의 제자', '성황청에 처형당한 금지된 마법사의 마지막 유산을 물려받았습니다.'],
          ['왕실 사생아 의혹', '얼굴과 성흔 반응에 왕가와 닮은 흔적이 남아 감시받습니다.'],
          ['잊힌 맹세', '어린 시절 이름 모를 대귀족의 자제와 목숨을 건 약속을 나눴습니다.'],
          ['성흔석 밀수책', '암시장에 넘기지 못한 고위 에덴 파편 하나를 몰래 지니고 있습니다.'],
          ['심연의 속삭임', '잠들 때마다 고대 마족이나 에덴의 목소리가 머릿속을 울립니다.'],
          ['성녀의 옛 인연', '성황청에 들어가기 전의 성녀와 스쳐 지나간 기억을 품고 있습니다.'],
          ['용병 여왕의 빚', '칼리온의 용병 여왕에게 과거의 목숨값이나 큰 빚을 지고 있습니다.'],
          ['비인가 변수', '세계관 시스템조차 출처를 파악하지 못한 이질적인 전이자입니다.']
        ]},
        { key: 'goal', label: '목표', options: [
          ['가문 복권', '몰락하거나 빼앗긴 이름과 영지를 되찾아 중앙 귀족들에게 복수합니다.'],
          ['대균열 봉인', '북방과 남부에서 번지는 균열을 닫아 대륙의 붕괴를 막습니다.'],
          ['진실 규명', '신화 시대 에덴 붕괴의 숨겨진 원인과 성황청의 위선을 폭로합니다.'],
          ['생존과 은퇴', '험한 전쟁터에서 큰 은화를 벌어 안전한 땅에 정착하는 것이 꿈입니다.'],
          ['절대 권력', '왕국과 교단을 넘어 에덴의 잔재 전체를 자신의 손에 쥐려 합니다.'],
          ['금기의 완성', '추방당한 마법의 끝을 보고 신화의 기적을 재현하고자 합니다.'],
          ['소중한 인연 보호', '혼란스러운 대륙에서 단 한 사람의 안위만을 끝까지 지켜냅니다.'],
          ['자유 연맹 독립', '왕국과 성황청의 간섭 없이 변경을 진정한 자유의 땅으로 만듭니다.'],
          ['마기 완전 정화', '몸과 대륙을 좀먹는 침식의 힘을 완전히 소멸시킬 방법을 찾습니다.'],
          ['운명의 해방', '미리 정해진 비인가 코드와 예언의 굴레를 스스로 끊어냅니다.']
        ]}
      ];

      const HEROINES = [
        {
          id: 'saint', name: '왕국의 성녀', affiliation: '성황청', region: '중앙 왕도 아우레아',
          bio: '대륙이 떠받드는 구원의 상징이나, 정치적 도구로 소모되는 피로와 서늘한 냉소를 속으로 감추고 있습니다.',
          quote: '교단은 제 피 한 방울까지 기적으로 포장하려 들 겁니다. 그러니 적어도 당신만큼은 제게 기도하지 마세요. 오늘 하루가 너무 고단했다고, 그냥 그렇게 먼저 안아 주시면 됩니다.',
          scenario: '자정의 성황청 별관 복도. 심야 정화 의식 직후 무거운 황동 성표조차 내려놓지 못한 채 차가운 대리석 기둥에 기대어 숨을 고르고 있습니다.',
          choices: [
            { label: '성표를 옆으로 치워 두고 미지근한 물 한 잔을 건넵니다.', delta: 20, action: '컵의 온기를 감싸 쥔 채 꾸밈없고 따뜻한 미소를 짓습니다.', reply: '제 손에서 이걸 먼저 빼앗아 준 건 당신이 처음이군요. 오 분만 이대로 있을게요.' },
            { label: '내일 일정 조정을 교단에 건의하겠다고 말합니다.', delta: 5, action: '금세 익숙한 공적 미소를 씌우며 제복 주름을 쓸어내립니다.', reply: '마음은 고맙습니다만 소란스러워질 뿐입니다. 괜찮습니다. 저는 원래 이런 용도니까요.' },
            { label: '대륙을 위해 버텨야 하는 성녀의 책무를 강조합니다.', delta: -10, action: '황동 성표 테두리를 꽉 쥔 채 싸늘하게 가라앉은 눈으로 마주합니다.', reply: '예. 아주 모범적인 말씀이시네요. 덕분에 제가 어디에서 쓰러지면 안 되는지 잘 기억했습니다.' }
          ]
        },
        {
          id: 'knight', name: '왕립 기사단장', affiliation: '신성 왕국 엘드리치', region: '중앙 왕도 아우레아',
          bio: '군더더기 없는 단호한 규율의 무인이나, 부패한 상부 명령과 백성 사이에서 깊이 고뇌하고 있습니다.',
          quote: '왕국을 지키는 칼로 사는 동안 누구에게도 등 뒤를 맡기지 않았습니다. 당신이 이곳을 떠나야 하는 날이 온다면, 제 규율보다 먼저 당신의 길을 열겠습니다.',
          scenario: '비가 젖어 드는 야간 연병장. 무리한 병력 차출 명령에 항의하고 돌아온 직후 홀로 목검을 휘두르다 호흡이 흐트러집니다.',
          choices: [
            { label: '말없이 대련을 청해 감정을 털어놓게 합니다.', delta: 20, action: '빗물 맺힌 턱선을 들고 시원하고 진솔한 옅은 미소를 보입니다.', reply: '설명하지 않아도 알아채는 건 반칙 아닙니까. 덕분에 머리가 좀 맑아졌습니다.' },
            { label: '대안을 문서로 정리해 함께 보고하자고 제안합니다.', delta: 5, action: '목검을 내리고 잠시 생각하다가 짧게 고개를 끄덕입니다.', reply: '현실적인 판단이군요. 당신의 시각이 들어가면 빈틈이 줄어들겠지요.' },
            { label: '기사단장이라면 감정을 드러내지 말고 복종해야 한다고 말합니다.', delta: -10, action: '목검을 거치대에 꽂고 얼어붙은 시선으로 정면을 응시합니다.', reply: '규율을 다잡으라는 조언으로 듣겠습니다. 다만 제 복종의 대가를 누가 피로 치르는지는 지켜보십시오.' }
          ]
        },
        {
          id: 'mage', name: '이단의 대마법사', affiliation: '무소속', region: '동부 설산 유적',
          bio: '천재 특유의 매니악한 몰입감과 새침한 태도를 지녔으며, 관찰과 결계로 상대를 독점하려는 집착을 보입니다.',
          quote: '이제 너는 내 실험체도 변수도 아니야. 그냥 내 거야. 밖으로 나가고 싶다면 말리지는 않을게. 대신 내 마력 실이 전부 보고 있으니까 사라질 생각은 꿈도 꾸지 마.',
          scenario: '마력 실험 실패 직후의 서재. 유리 플라스크가 깨지고 그을린 왼손을 신경 쓰지도 않은 채 벽면 가득 수식을 적고 있습니다.',
          choices: [
            { label: '수식의 아름다움을 인정해 준 뒤 그을린 손등부터 치료합니다.', delta: 20, action: '새침하게 시선을 피하면서도 손은 빼지 않고 더 가까이 붙잡습니다.', reply: '흥, 이제야 내 천재성을 알아보네. 오늘 밤 여기서 나가지 마. 네 체온이 생각보다 괜찮으니까.' },
            { label: '빗나간 마력진의 오차를 짚어 주고 기록 정리를 돕겠다고 합니다.', delta: 5, action: '눈동자가 즐겁게 휘어지며 팔짱을 끼고 턱을 치켜듭니다.', reply: '오, 제법이네? 오늘부터 내 전속 조수는 너로 정했어. 거부권은 없어.' },
            { label: '당장 멈추지 않으면 성황청에 알리겠다고 경고합니다.', delta: -10, action: '웃음기가 사라지고 보랏빛 마력 번개가 바닥에서 튀어 오릅니다.', reply: '고자질이라도 하시겠다? 지금 내 앞에서 그딴 입을 놀린 대가는 결계 안에서 톡톡히 치를 거야.' }
          ]
        },
        {
          id: 'mercenary', name: '변경의 용병 여왕', affiliation: '변경 자유 연맹', region: '서부 칼리온 · 북부 벨마르',
          bio: '능글맞고 여유로운 반말과 다정한 애칭으로 거리를 좁히는 현실주의자이며, 버려진 기억 뒤에 진득한 애착을 숨겼습니다.',
          quote: '달링, 이제 도망갈 생각은 접는 게 좋을걸. 칼리온 항구 전체를 걸고 하는 내기라면 언제든 질 각오도 하지만, 자기야만큼은 죽어도 남한테 넘길 생각이 없거든.',
          scenario: '밀수 실패 후의 안가 창고. 함정을 겨우 빠져나와 팔뚝에 긁힌 상처를 달고도 은화를 세며 여유롭게 웃고 있습니다.',
          choices: [
            { label: '돈 계산은 나중에 하고 상처부터 보라며 붕대를 꺼내 듭니다.', delta: 20, action: '장난기 넘치는 눈웃음을 지으며 순순히 팔뚝을 내밉니다.', reply: '이럴 때마다 심장에 아주 안 좋다니까, 자기야. 남들은 다 은화만 보는데 당신만 내 상처를 보네.' },
            { label: '손해를 메울 다른 거래 경로를 함께 짜 보자고 맞장구칩니다.', delta: 5, action: '지도 위로 손을 짚으며 현실적인 미소로 눈을 빛냅니다.', reply: '오호, 머리 잘 돌아가네? 그 정보 진짜 돈이 되면 오늘 밤 몫은 반으로 나눠 줄게.' },
            { label: '위험한 뒷거래 대신 정당한 일자리를 찾으라고 충고합니다.', delta: -10, action: '웃음기 아래 눈빛이 싸늘하게 식으며 단검 손잡이에 엄지를 올립니다.', reply: '어이쿠, 자기야도 참 순진하네. 그런 설교는 왕도 귀족들한테 가서 하렴.' }
          ]
        }
      ];

      const REDACTED_NPCS = [
        { id: 'npc_02', code: 'NPC-02', label: '대장장이', status: '[ACCESS DENIED]', desc: '기록 접근 권한이 차단되었습니다.' },
        { id: 'npc_03', code: 'NPC-03', label: '노예', status: '[FILE CORRUPTED]', desc: '데이터 블록이 손상되어 복구할 수 없습니다.' },
        { id: 'npc_04', code: 'NPC-04', label: '수녀', status: '[미확인 개체]', desc: '공식 데이터베이스에서 존재가 확인되지 않습니다.' }
      ];

      /* ======================== RUNTIME STATE ======================== */
      let isAdmin = false;
      let currentView = 'main';
      let currentEraIdx = 0;
      let brandTaps = 0;
      let brandTapTimer = null;
      let pendingUploadKey = null;

      let regionsState = JSON.parse(JSON.stringify(DEFAULT_REGIONS));
      let selectedRegionId = 'aurea';
      let isPlacingPin = false;
      let focalsState = {};
      let originSelection = {};
      let currentSimIdx = 0;
      let simState = {
        saint: { score: 40, completed: [false, false, false], active: null },
        knight: { score: 40, completed: [false, false, false], active: null },
        mage: { score: 40, completed: [false, false, false], active: null },
        mercenary: { score: 40, completed: [false, false, false], active: null }
      };

      /* IndexedDB */
      let idb = null;
      let memoryImages = {};
      const openDB = () => new Promise((resolve) => {
        if (!('indexedDB' in window)) return resolve(null);
        const req = indexedDB.open('eden_remnants_assets_v6', 1);
        req.onupgradeneeded = (e) => {
          if (!e.target.result.objectStoreNames.contains('images')) {
            e.target.result.createObjectStore('images');
          }
        };
        req.onsuccess = (e) => { idb = e.target.result; resolve(idb); };
        req.onerror = () => resolve(null);
      });
      const idbPut = (k, v) => {
        memoryImages[k] = v;
        return new Promise((res) => {
          if (!idb) return res(false);
          const tx = idb.transaction('images', 'readwrite');
          tx.objectStore('images').put(v, k);
          tx.oncomplete = () => res(true);
          tx.onerror = () => res(false);
        });
      };
      const idbDel = (k) => {
        delete memoryImages[k];
        return new Promise((res) => {
          if (!idb) return res(false);
          const tx = idb.transaction('images', 'readwrite');
          tx.objectStore('images').delete(k);
          tx.oncomplete = () => res(true);
          tx.onerror = () => res(false);
        });
      };
      const idbAll = () => new Promise((res) => {
        if (!idb) return res({});
        const out = {};
        const req = idb.transaction('images', 'readonly').objectStore('images').openCursor();
        req.onsuccess = (e) => {
          const c = e.target.result;
          if (c) { out[c.key] = c.value; c.continue(); } else res(out);
        };
        req.onerror = () => res({});
      });

      /* Storage helpers */
      const lsGet = (k, fb) => {
        try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : fb; } catch { return fb; }
      };
      const lsSet = (k, v) => {
        try { localStorage.setItem(k, JSON.stringify(v)); } catch {}
      };
      const getPasscode = () => {
        try { return localStorage.getItem(LS_PW) || DEFAULT_PW; } catch { return DEFAULT_PW; }
      };

      /* Toast */
      let toastTimer = null;
      const showToast = (msg) => {
        const el = document.getElementById('toast');
        el.textContent = msg;
        el.classList.remove('hidden');
        if (toastTimer) clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.classList.add('hidden'), 2200);
      };

      const copySafe = (text, msg) => {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); showToast(msg); } catch { showToast('복사에 실패했습니다.'); }
        document.body.removeChild(ta);
      };

      /* ======================== NAVIGATION ======================== */
      const switchView = (viewId) => {
        currentView = viewId;
        document.querySelectorAll('.app-view').forEach((v) => v.classList.remove('active'));
        const target = document.getElementById(`view-${viewId}`);
        if (target) target.classList.add('active');

        document.querySelectorAll('.desktop-nav-btn').forEach((btn) => {
          const active = btn.dataset.nav === viewId;
          btn.className = active
            ? 'desktop-nav-btn px-4 py-2 rounded-lg text-sm font-semibold text-gold bg-gold/10 border border-gold/40'
            : (btn.dataset.nav === 'simulation'
              ? 'desktop-nav-btn px-4 py-2 rounded-lg text-sm font-semibold text-obsidian bg-goldLight hover:bg-gold border border-gold'
              : 'desktop-nav-btn px-4 py-2 rounded-lg text-sm font-medium text-parchment hover:text-ivory border border-transparent');
        });
        document.querySelectorAll('.mobile-nav-btn').forEach((btn) => {
          btn.classList.toggle('text-gold', btn.dataset.nav === viewId);
          btn.classList.toggle('text-parchment', btn.dataset.nav !== viewId);
        });

        if (viewId === 'map') requestAnimationFrame(updateMapLayout);
        window.scrollTo({ top: 0, behavior: 'smooth' });
      };

      /* ======================== WORLDVIEW ======================== */
      const renderEras = () => {
        const box = document.getElementById('era-carousel');
        box.innerHTML = ERAS.map((e) => `
          <article class="snap-center shrink-0 w-full lg:w-[76%] eden-card rounded-2xl overflow-hidden grid grid-cols-1 md:grid-cols-12">
            <div class="md:col-span-6">
              <div class="asset-frame frame-land admin-uploadable" data-upload-slot="era_${e.id}">
                <img id="img-era_${e.id}" class="hidden" alt="${e.title}" />
                <div id="ph-era_${e.id}" class="absolute inset-0 flex items-center justify-center p-4 text-xs text-parchment/70 pointer-events-none">1216×832</div>
                <div class="frame-ornament"></div>
              </div>
            </div>
            <div class="md:col-span-6 p-6 flex flex-col justify-center">
              <span class="font-mono text-[11px] text-gold mb-2">${e.badge}</span>
              <h3 class="font-serif text-xl font-bold text-ivory mb-2">${e.title}</h3>
              <p class="text-sm text-parchment leading-relaxed">${e.desc}</p>
            </div>
          </article>
        `).join('');
      };

      const renderFactions = () => {
        document.getElementById('factions-grid').innerHTML = FACTIONS.map((f) => `
          <article class="eden-card rounded-2xl overflow-hidden grid grid-cols-1 sm:grid-cols-12">
            <div class="sm:col-span-5">
              <div class="asset-frame frame-sq admin-uploadable" data-upload-slot="fac_${f.id}">
                <img id="img-fac_${f.id}" class="hidden" alt="${f.name}" />
                <div id="ph-fac_${f.id}" class="absolute inset-0 flex items-center justify-center text-[10px] font-cinzel tracking-widest text-gold/50 pointer-events-none">1024×1024</div>
              </div>
            </div>
            <div class="sm:col-span-7 p-5 flex flex-col justify-center">
              <h3 class="font-serif text-lg font-bold text-goldLight mb-2">${f.name}</h3>
              <p class="text-xs sm:text-sm text-parchment leading-relaxed">${f.desc}</p>
            </div>
          </article>
        `).join('');
      };

      /* ======================== MAP (Pixel Zoom + Zero-Jitter + NO setPointerCapture on pins) ======================== */
      let mapZoom = 1, mapOffX = 0, mapOffY = 0;
      let dragging = false, dragMoved = false, dStartX = 0, dStartY = 0, dInitX = 0, dInitY = 0;

      const updateMapLayout = () => {
        const vp = document.getElementById('map-viewport');
        const canvas = document.getElementById('map-canvas');
        if (!vp || !canvas) return;
        const vw = vp.clientWidth, vh = vp.clientHeight;
        if (!vw || !vh) return;
        const cw = Math.round(vw * mapZoom), ch = Math.round(vh * mapZoom);
        mapOffX = Math.min(0, Math.max(vw - cw, mapOffX));
        mapOffY = Math.min(0, Math.max(vh - ch, mapOffY));
        canvas.style.width = `${cw}px`;
        canvas.style.height = `${ch}px`;
        canvas.style.left = `${Math.round(mapOffX)}px`;
        canvas.style.top = `${Math.round(mapOffY)}px`;
        document.getElementById('map-zoom-label').textContent = `배율 ${Math.round(mapZoom * 100)}%`;
      };

      const adjustZoom = (delta) => {
        mapZoom = Math.min(3.5, Math.max(1, Number((mapZoom + delta).toFixed(2))));
        updateMapLayout();
      };

      const renderMapUI = () => {
        const chips = document.getElementById('map-quick-chips');
        const layer = document.getElementById('map-pins-layer');
        const list = Object.values(regionsState);
        if (!regionsState[selectedRegionId] && list.length) selectedRegionId = list[0].id;

        chips.innerHTML = list.map((r) => `
          <button type="button" data-region-select="${r.id}" class="px-3.5 py-1.5 rounded-full text-xs font-serif border transition-colors ${r.id === selectedRegionId ? 'bg-gold text-obsidian border-gold font-bold' : 'bg-panel text-parchment border-gold/25 hover:text-ivory'}">${r.name}</button>
        `).join('');

        layer.innerHTML = list.map((r) => `
          <button type="button" data-pin-id="${r.id}" class="map-pin ${r.id === selectedRegionId ? 'is-selected' : ''} ${r.isDanger ? 'is-danger' : ''}" style="left:${r.x}%; top:${r.y}%;">
            <span class="map-pin-dot"></span>
            <span class="map-pin-label">${r.name}</span>
          </button>
        `).join('');

        const r = regionsState[selectedRegionId];
        if (r) {
          document.getElementById('map-detail-panel').innerHTML = `
            <span class="font-cinzel text-[10px] tracking-[0.26em] text-gold uppercase">Region Detail</span>
            <h3 class="font-serif text-2xl font-bold text-ivory mt-1 mb-1">${r.name}</h3>
            <p class="text-xs text-goldLight mb-4">${r.summary || ''}</p>
            <div class="space-y-2 text-xs mb-4">
              <div class="flex justify-between gap-2 p-2.5 rounded-lg bg-obsidian border border-gold/15"><span class="text-parchment">세력</span><span class="text-ivory text-right">${r.faction}</span></div>
              <div class="flex justify-between gap-2 p-2.5 rounded-lg bg-obsidian border border-gold/15"><span class="text-parchment">위험도</span><span class="text-goldLight font-semibold">${r.danger}</span></div>
            </div>
            <p class="text-sm text-parchment leading-relaxed">${r.desc}</p>
          `;
        }
      };

      /* ======================== CHARACTER GENERATOR (Per-Category Detail Box ONLY) ======================== */
      const rollOrigins = () => {
        ORIGIN_CATEGORIES.forEach((cat) => {
          originSelection[cat.key] = cat.options[Math.floor(Math.random() * cat.options.length)];
        });
        renderOrigins();
      };

      const renderOrigins = () => {
        const grid = document.getElementById('origin-categories-grid');
        grid.innerHTML = ORIGIN_CATEGORIES.map((cat) => {
          const current = originSelection[cat.key] || cat.options[0];
          const [curLabel, curDesc] = current;
          return `
            <article class="eden-card rounded-2xl p-5 flex flex-col">
              <div class="flex items-center justify-between mb-3">
                <h3 class="font-serif text-base font-bold text-gold">${cat.label}</h3>
                <span class="font-mono text-[11px] text-goldLight">${curLabel}</span>
              </div>
              <div class="flex flex-wrap gap-1.5">
                ${cat.options.map(([optLabel]) => `
                  <button type="button" data-origin-cat="${cat.key}" data-origin-opt="${optLabel}" class="px-2.5 py-1.5 rounded-lg text-xs border transition-colors ${optLabel === curLabel ? 'bg-gold text-obsidian border-gold font-bold' : 'bg-obsidian text-parchment border-gold/20 hover:text-ivory hover:border-gold/50'}">${optLabel}</button>
                `).join('')}
              </div>
              <div class="eden-cat-detail-box">
                <strong class="block text-xs font-serif text-goldLight mb-1">${cat.label} — ${curLabel}</strong>
                <p class="text-xs text-parchment leading-relaxed">${curDesc}</p>
              </div>
            </article>
          `;
        }).join('');

        document.getElementById('origin-copy-textarea').value = ORIGIN_CATEGORIES.map((c) => `${c.label}: ${(originSelection[c.key] || c.options[0])[0]}`).join('\n');
      };

      /* ======================== HEROINES (2×2 Grid, Standalone Quotes) ======================== */
      const renderHeroines = () => {
        document.getElementById('heroines-grid').innerHTML = HEROINES.map((h) => `
          <article class="eden-card rounded-2xl overflow-hidden flex flex-col">
            <div class="asset-frame frame-port border-b border-gold/20 admin-uploadable" data-upload-slot="hero_${h.id}">
              <img id="img-hero_${h.id}" class="hidden" alt="${h.name}" />
              <div id="ph-hero_${h.id}" class="absolute inset-0 flex items-center justify-center text-xs text-parchment/70 pointer-events-none">832×1216</div>
              <div class="frame-ornament"></div>
            </div>
            <div class="p-4 flex-1 flex flex-col">
              <div class="flex justify-between text-[10px] mb-1">
                <span class="text-gold font-semibold">${h.affiliation}</span>
                <span class="text-parchment">${h.region}</span>
              </div>
              <h3 class="font-serif text-lg font-bold text-ivory mb-1.5">${h.name}</h3>
              <p class="text-xs text-parchment leading-relaxed mb-3 flex-1">${h.bio}</p>
              <div class="p-3 rounded-xl bg-obsidian border border-gold/20 text-xs text-ivory/95 leading-relaxed">${h.quote}</div>
            </div>
          </article>
        `).join('');
      };

      /* ======================== AFFINITY SIMULATION ======================== */
      const renderSim = () => {
        document.getElementById('sim-selector-bar').innerHTML = HEROINES.map((h, i) => `
          <button type="button" data-sim-idx="${i}" class="px-4 py-2 rounded-full text-xs font-serif font-semibold border ${i === currentSimIdx ? 'bg-gold text-obsidian border-gold' : 'bg-panel text-parchment border-gold/25'}">${h.name}</button>
        `).join('');
        const h = HEROINES[currentSimIdx];
        const st = simState[h.id];
        document.getElementById('sim-hero-name').textContent = h.name;
        document.getElementById('sim-score-readout').textContent = `${st.score} / 200`;
        document.getElementById('sim-score-bar').style.width = `${(st.score / 200) * 100}%`;
        document.getElementById('sim-scenario-text').textContent = h.scenario;
        document.getElementById('sim-choices-container').innerHTML = h.choices.map((c, idx) => `
          <button type="button" data-sim-choice="${idx}" class="w-full text-left p-3.5 rounded-xl border text-xs sm:text-sm transition-colors ${st.active === idx ? 'bg-panelAlt border-gold text-ivory' : 'bg-panel border-gold/25 text-ivory hover:border-gold/60'}">
            <div class="flex justify-between gap-2">
              <span>${idx + 1}. ${c.label}</span>
              ${st.completed[idx] ? '<span class="text-[10px] font-mono text-goldLight shrink-0">확인 완료</span>' : ''}
            </div>
          </button>
        `).join('');

        const panel = document.getElementById('sim-reaction-panel');
        if (st.active !== null) {
          const c = h.choices[st.active];
          document.getElementById('sim-reaction-speaker').textContent = h.name;
          document.getElementById('sim-reaction-badge').textContent = c.delta >= 0 ? `+${c.delta}` : `${c.delta}`;
          document.getElementById('sim-reaction-action').textContent = c.action;
          document.getElementById('sim-reaction-dialogue').textContent = c.reply;
          document.getElementById('sim-status-note').textContent = st.completed.every(Boolean)
            ? '모든 선택지 확인 완료 · 호감도 고정'
            : '선택지별 최초 1회만 호감도가 반영됩니다.';
          panel.classList.remove('hidden');
        } else {
          panel.classList.add('hidden');
        }
        syncImages();
      };

      /* ======================== CORRUPTED ARCHIVE ======================== */
      const renderRedacted = () => {
        document.getElementById('redacted-npcs-grid').innerHTML = REDACTED_NPCS.map((n) => `
          <article class="rounded-xl border border-red-900/70 bg-black/80 overflow-hidden">
            <div class="asset-frame frame-port border-b border-red-900/70 admin-uploadable" data-upload-slot="${n.id}">
              <img id="img-${n.id}" class="hidden" alt="${n.label}" />
              <div id="ph-${n.id}" class="absolute inset-0 flex items-center justify-center p-4 text-center pointer-events-none">
                <span class="font-mono text-xs font-bold text-crimson">${n.status}</span>
              </div>
            </div>
            <div class="p-4">
              <span class="text-[10px] font-bold text-crimson">${n.code} · ${n.label}</span>
              <h4 class="font-serif text-base font-bold text-red-200 mt-0.5">${n.status}</h4>
              <p class="text-[11px] text-red-400/85 mt-1">${n.desc}</p>
            </div>
          </article>
        `).join('');
      };

      /* ======================== IMAGE SYNC (30 STANDARD SLOTS) ======================== */
      const applySlot = (key, imgId, phId) => {
        const img = document.getElementById(imgId);
        const ph = phId ? document.getElementById(phId) : null;
        if (!img) return;
        const src = memoryImages[key];
        const f = focalsState[key] || { x: 50, y: 20 };
        if (src) {
          img.src = src;
          img.style.objectPosition = `${f.x}% ${f.y}%`;
          img.classList.remove('hidden');
          if (ph) ph.classList.add('hidden');
        } else {
          img.removeAttribute('src');
          img.classList.add('hidden');
          if (ph) ph.classList.remove('hidden');
        }
      };

      const syncImages = () => {
        applySlot('main_kv', 'img-main_kv', 'ph-main_kv');
        applySlot('map_bg', 'img-map_bg', null);
        ERAS.forEach((e) => applySlot(`era_${e.id}`, `img-era_${e.id}`, `ph-era_${e.id}`));
        FACTIONS.forEach((f) => applySlot(`fac_${f.id}`, `img-fac_${f.id}`, `ph-fac_${f.id}`));
        HEROINES.forEach((h) => applySlot(`hero_${h.id}`, `img-hero_${h.id}`, `ph-hero_${h.id}`));
        applySlot('npc_rachel', 'img-npc_rachel', 'ph-npc_rachel');
        REDACTED_NPCS.forEach((n) => applySlot(n.id, `img-${n.id}`, `ph-${n.id}`));

        const h = HEROINES[currentSimIdx];
        const st = simState[h.id];
        const key = (st.active !== null && memoryImages[`react_${h.id}_${st.active}`]) ? `react_${h.id}_${st.active}` : `hero_${h.id}`;
        applySlot(key, 'sim-portrait-img', 'ph-sim-portrait');
      };

      /* ======================== ADMIN: CODE SNAPSHOTS & LIVE EDIT ======================== */
      const applySnapshot = (snap) => {
        if (snap.css) {
          const s = document.createElement('style');
          s.dataset.edenSnapId = snap.id;
          s.textContent = snap.css;
          document.head.appendChild(s);
        }
        if (snap.htmlTop) document.getElementById('custom-html-top').innerHTML = snap.htmlTop;
        if (snap.htmlBottom) document.getElementById('custom-html-bottom').innerHTML = snap.htmlBottom;
        if (snap.js) {
          try { (new Function(snap.js))(); } catch (err) { console.warn('[패치 오류]', err); }
        }
      };

      const restoreAllSnapshots = () => {
        const list = lsGet(LS_SNAPS, []);
        list.slice().reverse().forEach(applySnapshot);
      };

      /* Live Inline Text Editing (Admin Only) */
      const getEditableNodes = () => Array.from(document.querySelectorAll('h1, h2, h3, h4, p, li, dt, dd, span, a, button'))
        .filter((el) => {
          if (el.closest('#admin-console-modal, #admin-auth-modal, #eden-live-edit-bar, #reset-confirm-modal, script, style')) return false;
          return Array.from(el.childNodes).some((n) => n.nodeType === 3 && n.nodeValue.trim().length > 0);
        });

      const restoreLiveTexts = () => {
        const saved = lsGet(LS_LIVE_TEXT, {});
        getEditableNodes().forEach((el, idx) => {
          const key = el.dataset.liveKey || `t_${el.tagName}_${idx}`;
          el.dataset.liveKey = key;
          if (Object.prototype.hasOwnProperty.call(saved, key)) {
            el.textContent = saved[key];
          }
        });
      };

      const setLiveEditMode = (on) => {
        if (on && !isAdmin) return;
        document.body.classList.toggle('eden-live-edit-on', on);
        const nodes = getEditableNodes();
        nodes.forEach((el, idx) => {
          const key = el.dataset.liveKey || `t_${el.tagName}_${idx}`;
          el.dataset.liveKey = key;
          if (on) {
            el.setAttribute('data-live-editable', '1');
            el.setAttribute('contenteditable', 'true');
            el.setAttribute('spellcheck', 'false');
            if (!el.__liveBound) {
              el.__liveBound = true;
              el.addEventListener('input', () => {
                const d = lsGet(LS_LIVE_TEXT, {});
                d[key] = el.textContent;
                lsSet(LS_LIVE_TEXT, d);
              });
            }
          } else {
            el.removeAttribute('data-live-editable');
            el.removeAttribute('contenteditable');
          }
        });
        const btn = document.getElementById('eden-live-edit-toggle');
        if (btn) {
          btn.textContent = on ? `실시간 편집 ON (${nodes.length})` : '실시간 편집 OFF';
          btn.className = on
            ? 'px-3 py-1.5 rounded-full bg-gold text-obsidian text-xs font-bold'
            : 'px-3 py-1.5 rounded-full bg-panelAlt border border-gold/50 text-goldLight text-xs font-semibold';
        }
      };

      /* ======================== ADMIN CONSOLE TABS (4 TABS) ======================== */
      const openAdminTab = (tab) => {
        if (!isAdmin) return;
        document.getElementById('admin-console-modal').classList.remove('hidden');
        document.querySelectorAll('.admin-panel').forEach((p) => p.classList.add('hidden'));
        document.getElementById(`apanel-${tab}`).classList.remove('hidden');
        document.querySelectorAll('.admin-tab-btn').forEach((b) => {
          b.className = b.dataset.atab === tab
            ? 'admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-gold text-obsidian'
            : 'admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-obsidian text-parchment border border-gold/25';
        });
        if (tab === 'images') renderAdminImages();
        if (tab === 'map') renderAdminMap();
        if (tab === 'code') renderAdminCode();
        if (tab === 'security') renderAdminSecurity();
      };

      const renderAdminImages = () => {
        const slots = [
          ['main_kv', '메인 키 비주얼', '1216×832'],
          ['map_bg', '대륙 지도 배경', '1216×832'],
          ...ERAS.map((e) => [`era_${e.id}`, `연대기: ${e.title}`, '1216×832']),
          ...FACTIONS.map((f) => [`fac_${f.id}`, `세력 문장: ${f.name}`, '1024×1024']),
          ...HEROINES.map((h) => [`hero_${h.id}`, `히로인 프로필: ${h.name}`, '832×1216']),
          ...HEROINES.flatMap((h) => [0, 1, 2].map((i) => [`react_${h.id}_${i}`, `반응(${['긍정','중립','경계'][i]}): ${h.name}`, '832×1216'])),
          ['npc_rachel', '비인가: 레이첼 폰 크림슨', '832×1216'],
          ...REDACTED_NPCS.map((n) => [n.id, `미공개: ${n.label}`, '832×1216'])
        ];
        document.getElementById('apanel-images').innerHTML = `
          <p class="text-xs text-parchment">총 30개 표준 규격 슬롯을 IndexedDB에 저장합니다.</p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            ${slots.map(([key, label, spec]) => {
              const f = focalsState[key] || { x: 50, y: 20 };
              const has = !!memoryImages[key];
              return `
                <div class="p-3 rounded-xl bg-obsidian border border-gold/20 space-y-2 text-xs">
                  <div class="flex items-center justify-between gap-2">
                    <div class="min-w-0">
                      <p class="text-ivory font-semibold truncate">${label}</p>
                      <p class="text-[10px] font-mono text-parchment">${spec} · ${has ? '등록됨' : '미등록'}</p>
                    </div>
                    <div class="flex gap-1 shrink-0">
                      <button type="button" data-admin-upload="${key}" class="px-2.5 py-1 rounded bg-gold text-obsidian font-bold text-[11px]">업로드</button>
                      ${has ? `<button type="button" data-admin-del="${key}" class="px-2 py-1 rounded bg-red-950 border border-crimson/50 text-crimsonSoft text-[11px]">삭제</button>` : ''}
                    </div>
                  </div>
                  <div class="grid grid-cols-2 gap-2 text-[10px] text-parchment">
                    <label>X 초점 ${f.x}%<input type="range" min="0" max="100" value="${f.x}" data-focal-key="${key}" data-focal-axis="x" class="eden-slider mt-1" /></label>
                    <label>Y 초점 ${f.y}%<input type="range" min="0" max="100" value="${f.y}" data-focal-key="${key}" data-focal-axis="y" class="eden-slider mt-1" /></label>
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        `;
      };

      const renderAdminMap = () => {
        document.getElementById('apanel-map').innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2">
            <p class="text-xs text-parchment">권역 핀 좌표(X/Y %)를 수정하거나 새 핀을 추가할 수 있습니다.</p>
            <div class="flex gap-2">
              <button type="button" id="btn-toggle-pin-place" class="px-3 py-1.5 rounded-lg text-xs border ${isPlacingPin ? 'bg-crimson text-white border-crimson' : 'bg-panel border-gold/40 text-gold'}">${isPlacingPin ? '지도 클릭 배치 ON' : '지도 클릭 배치 OFF'}</button>
              <button type="button" id="btn-add-map-pin" class="px-3 py-1.5 rounded-lg bg-gold text-obsidian text-xs font-bold">+ 새 핀 추가</button>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            ${Object.values(regionsState).map((r) => `
              <div class="p-3.5 rounded-xl bg-obsidian border border-gold/20 space-y-2 text-xs">
                <div class="flex justify-between items-center">
                  <strong class="font-serif text-goldLight">${r.name}</strong>
                  <button type="button" data-del-pin="${r.id}" class="text-[10px] text-crimsonSoft hover:underline">삭제</button>
                </div>
                <label class="block">X: ${r.x}%<input type="range" min="2" max="98" value="${r.x}" data-pin-coord="${r.id}" data-axis="x" class="eden-slider mt-1" /></label>
                <label class="block">Y: ${r.y}%<input type="range" min="2" max="98" value="${r.y}" data-pin-coord="${r.id}" data-axis="y" class="eden-slider mt-1" /></label>
              </div>
            `).join('')}
          </div>
        `;
      };

      const renderAdminCode = () => {
        const snaps = lsGet(LS_SNAPS, []);
        document.getElementById('apanel-code').innerHTML = `
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-3">
            <label class="block text-xs text-goldLight">CSS 즉시 수정
              <textarea id="code-css-input" rows="5" placeholder="적용할 CSS 입력..." class="mt-1 w-full rounded-xl bg-obsidian border border-gold/30 p-3 font-mono text-xs text-ivory"></textarea>
            </label>
            <label class="block text-xs text-goldLight">JS 패치 실행 (try/catch 보호)
              <textarea id="code-js-input" rows="5" placeholder="실행할 JS 입력..." class="mt-1 w-full rounded-xl bg-obsidian border border-gold/30 p-3 font-mono text-xs text-ivory"></textarea>
            </label>
            <label class="block text-xs text-parchment">HTML 삽입 (상단)
              <textarea id="code-html-top-input" rows="2" placeholder="상단 HTML..." class="mt-1 w-full rounded-xl bg-obsidian border border-gold/25 p-2.5 font-mono text-xs text-ivory"></textarea>
            </label>
            <label class="block text-xs text-parchment">HTML 삽입 (하단)
              <textarea id="code-html-bottom-input" rows="2" placeholder="하단 HTML..." class="mt-1 w-full rounded-xl bg-obsidian border border-gold/25 p-2.5 font-mono text-xs text-ivory"></textarea>
            </label>
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" id="btn-apply-code" class="px-5 py-2.5 rounded-xl bg-gold text-obsidian text-xs font-bold">적용 및 실행 (단계별 저장 후 입력창 비우기)</button>
            <button type="button" id="btn-save-draft" class="px-4 py-2.5 rounded-xl bg-panel border border-gold/40 text-goldLight text-xs">코드 임시 저장</button>
            <button type="button" id="btn-load-draft" class="px-4 py-2.5 rounded-xl bg-panel border border-gold/30 text-ivory text-xs">임시 저장 불러오기</button>
          </div>
          <pre id="code-feedback-log" class="rounded-xl bg-terminal border border-gold/20 p-3 font-mono text-[11px] text-goldLight min-h-[44px] whitespace-pre-wrap">실행 대기 중</pre>
          <div class="rounded-xl bg-obsidian border border-gold/20 p-4 space-y-2">
            <h4 class="font-serif text-sm font-bold text-gold">단계별 저장 기록 (입력창을 지워도 적용 상태 유지)</h4>
            <div class="space-y-1.5 max-h-48 overflow-y-auto">
              ${snaps.length ? snaps.map((s) => `
                <div class="flex items-center justify-between gap-2 p-2 rounded-lg bg-panel border border-gold/15 text-xs">
                  <span>${s.step}단계 · ${s.time}</span>
                  <div class="flex gap-1.5">
                    <button type="button" data-snap-load="${s.id}" class="px-2.5 py-1 rounded bg-panelAlt border border-gold/30 text-goldLight text-[11px]">불러오기</button>
                    <button type="button" data-snap-del="${s.id}" class="px-2.5 py-1 rounded bg-red-950 border border-crimson/50 text-crimsonSoft text-[11px]">삭제</button>
                  </div>
                </div>
              `).join('') : '<p class="text-xs text-parchment">저장된 단계가 없습니다.</p>'}
            </div>
          </div>
        `;
      };

      const renderAdminSecurity = () => {
        document.getElementById('apanel-security').innerHTML = `
          <div class="p-4 rounded-xl bg-obsidian border border-gold/20 space-y-3">
            <h4 class="font-serif text-sm font-bold text-gold">관리자 인증 키(비밀번호) 변경</h4>
            <div class="flex flex-wrap gap-2">
              <input id="pw-cur-input" type="password" autocomplete="off" placeholder="현재 비밀번호" class="flex-1 min-w-[140px] rounded-lg bg-panel border border-gold/30 px-3 py-2 text-xs font-mono text-ivory" />
              <input id="pw-new-input" type="password" autocomplete="off" placeholder="새 비밀번호 (4자 이상)" class="flex-1 min-w-[140px] rounded-lg bg-panel border border-gold/30 px-3 py-2 text-xs font-mono text-ivory" />
              <button type="button" id="btn-change-pw" class="px-4 py-2 rounded-lg bg-gold text-obsidian font-bold text-xs">변경 저장</button>
            </div>
          </div>
          <div class="p-4 rounded-xl bg-obsidian border border-gold/20 space-y-3">
            <h4 class="font-serif text-sm font-bold text-gold">백업 및 배포</h4>
            <div class="flex flex-wrap gap-2">
              <button type="button" id="btn-export-json" class="px-4 py-2 rounded-lg bg-panel border border-gold/40 text-goldLight text-xs font-semibold">JSON 백업 내보내기</button>
              <button type="button" id="btn-import-json-trigger" class="px-4 py-2 rounded-lg bg-panel border border-gold/40 text-ivory text-xs font-semibold">JSON 백업 불러오기</button>
              <input id="import-json-file" type="file" accept=".json,application/json" class="hidden" />
              <button type="button" id="btn-export-html" class="px-4 py-2 rounded-lg bg-gold text-obsidian text-xs font-bold">전체 HTML 내보내기</button>
            </div>
          </div>
          <div class="p-4 rounded-xl bg-[#160709] border border-crimson/50 space-y-2">
            <h4 class="font-serif text-sm font-bold text-crimsonSoft">공장 초기화 (초기 복구)</h4>
            <p class="text-xs text-parchment">모든 로컬 저장 데이터와 이미지를 초기 상태로 되돌립니다.</p>
            <button type="button" id="btn-open-reset-modal" class="px-4 py-2 rounded-lg bg-crimson text-white text-xs font-bold">초기 복구 실행</button>
          </div>
        `;
      };

      /* ======================== SINGLE DELEGATED EVENT HANDLERS ======================== */
      registry.on(document, 'click', (e) => {
        const t = e.target;
        if (!t || !t.closest) return;

        // Live Edit Click Guard
        if (isAdmin && document.body.classList.contains('eden-live-edit-on')) {
          const editable = t.closest('[data-live-editable="1"]');
          if (editable && !t.closest('#eden-live-edit-bar, #admin-console-modal, #admin-auth-modal')) {
            if (editable.tagName === 'A' || editable.tagName === 'BUTTON') {
              e.preventDefault();
              e.stopPropagation();
            }
            editable.focus();
            return;
          }
        }

        // Brand 5x Tap
        if (t.closest('[data-action="brand-tap"]')) {
          brandTaps++;
          clearTimeout(brandTapTimer);
          brandTapTimer = setTimeout(() => { brandTaps = 0; }, 1500);
          if (brandTaps >= 5) {
            brandTaps = 0;
            if (isAdmin) openAdminTab('images');
            else document.getElementById('admin-auth-modal').classList.remove('hidden');
          } else {
            switchView('main');
          }
          return;
        }

        // Main Navigation
        const navBtn = t.closest('[data-nav]');
        if (navBtn) { switchView(navBtn.dataset.nav); return; }

        // World Subtabs
        const wtab = t.closest('[data-wtab]');
        if (wtab) {
          document.querySelectorAll('.world-panel').forEach((p) => p.classList.add('hidden'));
          document.getElementById(`wpanel-${wtab.dataset.wtab}`).classList.remove('hidden');
          document.querySelectorAll('.world-subtab-btn').forEach((b) => {
            b.className = b === wtab
              ? 'world-subtab-btn px-5 py-2.5 rounded-xl text-sm font-serif font-bold bg-gold text-obsidian'
              : 'world-subtab-btn px-5 py-2.5 rounded-xl text-sm font-serif font-semibold bg-panel text-parchment border border-gold/25';
          });
          return;
        }

        // Era Carousel
        if (t.closest('#era-prev') || t.closest('#era-next')) {
          const dir = t.closest('#era-next') ? 1 : -1;
          currentEraIdx = Math.max(0, Math.min(ERAS.length - 1, currentEraIdx + dir));
          const box = document.getElementById('era-carousel');
          if (box.children[currentEraIdx]) box.scrollTo({ left: box.children[currentEraIdx].offsetLeft, behavior: 'smooth' });
          return;
        }

        // Map Controls & Pins
        if (t.closest('#map-zoom-in')) { adjustZoom(0.35); return; }
        if (t.closest('#map-zoom-out')) { adjustZoom(-0.35); return; }
        if (t.closest('#map-zoom-reset')) { mapZoom = 1; mapOffX = 0; mapOffY = 0; updateMapLayout(); return; }
        const regSel = t.closest('[data-region-select]');
        if (regSel) { selectedRegionId = regSel.dataset.regionSelect; renderMapUI(); return; }
        const pinBtn = t.closest('[data-pin-id]');
        if (pinBtn && !dragMoved) { selectedRegionId = pinBtn.dataset.pinId; renderMapUI(); return; }

        // Character Generator
        if (t.closest('#btn-roll-origins')) { rollOrigins(); return; }
        if (t.closest('#btn-copy-origin-top') || t.closest('#btn-copy-origin-box')) {
          copySafe(document.getElementById('origin-copy-textarea').value, '선택 키워드가 복사되었습니다.');
          return;
        }
        const optBtn = t.closest('[data-origin-cat]');
        if (optBtn) {
          const cat = ORIGIN_CATEGORIES.find((c) => c.key === optBtn.dataset.originCat);
          const found = cat && cat.options.find(([lbl]) => lbl === optBtn.dataset.originOpt);
          if (found) { originSelection[cat.key] = found; renderOrigins(); }
          return;
        }

        // Simulation
        const simIdxBtn = t.closest('[data-sim-idx]');
        if (simIdxBtn) { currentSimIdx = Number(simIdxBtn.dataset.simIdx); renderSim(); return; }
        const simChoiceBtn = t.closest('[data-sim-choice]');
        if (simChoiceBtn) {
          const idx = Number(simChoiceBtn.dataset.simChoice);
          const h = HEROINES[currentSimIdx];
          const st = simState[h.id];
          st.active = idx;
          if (!st.completed[idx]) {
            st.score = Math.max(0, Math.min(200, st.score + h.choices[idx].delta));
            st.completed[idx] = true;
            lsSet(LS_SIM, simState);
          }
          renderSim();
          return;
        }

        // Glitch & Corrupted Archive
        if (t.closest('#glitch-footer-box')) { triggerGlitch(); return; }
        if (t.closest('#btn-cancel-glitch')) { document.getElementById('glitch-warning-modal').classList.add('hidden'); return; }
        if (t.closest('#btn-enter-corrupted')) {
          document.getElementById('glitch-warning-modal').classList.add('hidden');
          document.body.classList.add('corrupted-open');
          document.getElementById('corrupted-archive').classList.remove('hidden');
          return;
        }
        if (t.closest('#btn-exit-corrupted')) {
          document.body.classList.remove('corrupted-open');
          document.getElementById('corrupted-archive').classList.add('hidden');
          switchView('main');
          return;
        }

        // Admin Auth & Console Controls
        if (t.closest('[data-action="open-auth"]')) {
          if (isAdmin) openAdminTab('images');
          else document.getElementById('admin-auth-modal').classList.remove('hidden');
          return;
        }
        if (t.closest('[data-action="open-admin"]')) { openAdminTab('images'); return; }
        if (t.closest('[data-action="lock-admin"]')) {
          isAdmin = false;
          setLiveEditMode(false);
          document.body.classList.remove('eden-is-admin');
          document.getElementById('admin-console-modal').classList.add('hidden');
          showToast('관리자 모드가 잠겼습니다.');
          return;
        }
        if (t.closest('#btn-cancel-auth')) { document.getElementById('admin-auth-modal').classList.add('hidden'); return; }
        if (t.closest('#btn-submit-auth')) {
          const pw = document.getElementById('admin-pw-input').value.trim();
          if (pw === getPasscode()) {
            isAdmin = true;
            document.body.classList.add('eden-is-admin');
            document.getElementById('admin-auth-modal').classList.add('hidden');
            document.getElementById('admin-pw-input').value = '';
            document.getElementById('admin-pw-error').classList.add('hidden');
            showToast('관리자 모드가 활성화되었습니다.');
          } else {
            document.getElementById('admin-pw-error').classList.remove('hidden');
            document.getElementById('admin-pw-input').value = '';
          }
          return;
        }
        if (t.closest('#btn-close-admin')) { document.getElementById('admin-console-modal').classList.add('hidden'); return; }
        const atab = t.closest('[data-atab]');
        if (atab) { openAdminTab(atab.dataset.atab); return; }

        // Live Edit Bar
        if (t.closest('#eden-live-edit-toggle')) {
          setLiveEditMode(!document.body.classList.contains('eden-live-edit-on'));
          return;
        }
        if (t.closest('#eden-live-edit-reset')) {
          localStorage.removeItem(LS_LIVE_TEXT);
          location.reload();
          return;
        }

        // Admin Image Upload / Delete
        const upBtn = t.closest('[data-admin-upload]') || (isAdmin ? t.closest('[data-upload-slot]') : null);
        if (upBtn) {
          pendingUploadKey = upBtn.dataset.adminUpload || upBtn.dataset.uploadSlot;
          const inp = document.getElementById('global-admin-file-input');
          inp.value = '';
          inp.click();
          return;
        }
        const delBtn = t.closest('[data-admin-del]');
        if (delBtn) {
          idbDel(delBtn.dataset.adminDel).then(() => { syncImages(); renderAdminImages(); showToast('삭제되었습니다.'); });
          return;
        }

        // Admin Map CRUD
        if (t.closest('#btn-toggle-pin-place')) {
          isPlacingPin = !isPlacingPin;
          document.getElementById('map-viewport').classList.toggle('is-placing', isPlacingPin);
          renderAdminMap();
          return;
        }
        if (t.closest('#btn-add-map-pin')) {
          const id = `pin_${Date.now()}`;
          regionsState[id] = { id, name: '새 권역', x: 50, y: 50, faction: '미정', danger: '★★☆☆☆', isDanger: false, summary: '신규 추가 권역', desc: '설명 입력 예정입니다.' };
          lsSet(LS_REGIONS, regionsState);
          renderMapUI();
          renderAdminMap();
          return;
        }
        const delPin = t.closest('[data-del-pin]');
        if (delPin) {
          delete regionsState[delPin.dataset.delPin];
          lsSet(LS_REGIONS, regionsState);
          renderMapUI();
          renderAdminMap();
          return;
        }

        // Admin Code Editor (Snapshot + Auto Clear Inputs + Keep Live Edit Alive)
        if (t.closest('#btn-apply-code')) {
          const cssEl = document.getElementById('code-css-input');
          const jsEl = document.getElementById('code-js-input');
          const topEl = document.getElementById('code-html-top-input');
          const botEl = document.getElementById('code-html-bottom-input');
          const css = cssEl.value.trim(), js = jsEl.value.trim(), htmlTop = topEl.value.trim(), htmlBottom = botEl.value.trim();
          if (css || js || htmlTop || htmlBottom) {
            const snaps = lsGet(LS_SNAPS, []);
            const now = new Date();
            const snap = {
              id: `snap_${Date.now()}`,
              step: (snaps[0]?.step || 0) + 1,
              time: `${String(now.getHours()).padStart(2,'0')}:${String(now.getMinutes()).padStart(2,'0')}:${String(now.getSeconds()).padStart(2,'0')}`,
              css, js, htmlTop, htmlBottom
            };
            applySnapshot(snap);
            snaps.unshift(snap);
            lsSet(LS_SNAPS, snaps.slice(0, 20));
            cssEl.value = ''; jsEl.value = ''; topEl.value = ''; botEl.value = '';
            renderAdminCode();
            showToast('코드가 적용 및 단계별 저장되었습니다.');
          }
          return;
        }
        if (t.closest('#btn-save-draft')) {
          lsSet(LS_DRAFT, {
            css: document.getElementById('code-css-input').value,
            js: document.getElementById('code-js-input').value,
            htmlTop: document.getElementById('code-html-top-input').value,
            htmlBottom: document.getElementById('code-html-bottom-input').value
          });
          showToast('임시 저장되었습니다.');
          return;
        }
        if (t.closest('#btn-load-draft')) {
          const d = lsGet(LS_DRAFT, null);
          if (d) {
            document.getElementById('code-css-input').value = d.css || '';
            document.getElementById('code-js-input').value = d.js || '';
            document.getElementById('code-html-top-input').value = d.htmlTop || '';
            document.getElementById('code-html-bottom-input').value = d.htmlBottom || '';
            showToast('임시 저장을 불러왔습니다.');
          }
          return;
        }
        const snapLoad = t.closest('[data-snap-load]');
        if (snapLoad) {
          const s = lsGet(LS_SNAPS, []).find((x) => x.id === snapLoad.dataset.snapLoad);
          if (s) {
            document.getElementById('code-css-input').value = s.css || '';
            document.getElementById('code-js-input').value = s.js || '';
            document.getElementById('code-html-top-input').value = s.htmlTop || '';
            document.getElementById('code-html-bottom-input').value = s.htmlBottom || '';
          }
          return;
        }
        const snapDel = t.closest('[data-snap-del]');
        if (snapDel) {
          const next = lsGet(LS_SNAPS, []).filter((x) => x.id !== snapDel.dataset.snapDel);
          lsSet(LS_SNAPS, next);
          document.querySelectorAll(`style[data-eden-snap-id="${snapDel.dataset.snapDel}"]`).forEach((n) => n.remove());
          renderAdminCode();
          return;
        }

        // Security / Backup / Factory Reset
        if (t.closest('#btn-change-pw')) {
          const cur = document.getElementById('pw-cur-input').value.trim();
          const nw = document.getElementById('pw-new-input').value.trim();
          if (cur !== getPasscode()) return showToast('현재 비밀번호가 일치하지 않습니다.');
          if (nw.length < 4) return showToast('새 비밀번호는 4자 이상이어야 합니다.');
          localStorage.setItem(LS_PW, nw);
          document.getElementById('pw-cur-input').value = '';
          document.getElementById('pw-new-input').value = '';
          showToast('비밀번호가 변경되었습니다.');
          return;
        }
        if (t.closest('#btn-export-json')) {
          const blob = new Blob([JSON.stringify({ regions: regionsState, focals: focalsState, sim: simState, snaps: lsGet(LS_SNAPS, []), images: memoryImages })], { type: 'application/json' });
          const a = document.createElement('a');
          a.href = URL.createObjectURL(blob);
          a.download = 'eden_remnants_backup.json';
          a.click();
          showToast('백업 파일이 저장되었습니다.');
          return;
        }
        if (t.closest('#btn-import-json-trigger')) { document.getElementById('import-json-file').click(); return; }
        if (t.closest('#btn-export-html')) {
          const blob = new Blob(['<!DOCTYPE html>\n' + document.documentElement.outerHTML], { type: 'text/html' });
          const a = document.createElement('a');
          a.href = URL.createObjectURL(blob);
          a.download = 'index.html';
          a.click();
          showToast('HTML 파일이 내보내졌습니다.');
          return;
        }
        if (t.closest('#btn-open-reset-modal')) { document.getElementById('reset-confirm-modal').classList.remove('hidden'); return; }
        if (t.closest('#btn-cancel-factory-reset')) { document.getElementById('reset-confirm-modal').classList.add('hidden'); return; }
        if (t.closest('#btn-confirm-factory-reset')) {
          localStorage.clear();
          if (idb) {
            const tx = idb.transaction('images', 'readwrite');
            tx.objectStore('images').clear();
            tx.oncomplete = () => location.reload();
          } else location.reload();
        }
      });

      /* Range & File Inputs */
      registry.on(document, 'input', (e) => {
        const el = e.target;
        if (el.dataset.focalKey) {
          const k = el.dataset.focalKey;
          focalsState[k] = focalsState[k] || { x: 50, y: 20 };
          focalsState[k][el.dataset.focalAxis] = Number(el.value);
          lsSet(LS_FOCALS, focalsState);
          syncImages();
        }
        if (el.dataset.pinCoord) {
          regionsState[el.dataset.pinCoord][el.dataset.axis] = Number(el.value);
          lsSet(LS_REGIONS, regionsState);
          renderMapUI();
        }
      });

      registry.on(document, 'change', (e) => {
        if (e.target.id === 'global-admin-file-input' && isAdmin && pendingUploadKey) {
          const f = e.target.files[0];
          if (!f) return;
          const r = new FileReader();
          r.onload = async (ev) => {
            await idbPut(pendingUploadKey, ev.target.result);
            syncImages();
            if (!document.getElementById('admin-console-modal').classList.contains('hidden')) renderAdminImages();
            showToast('이미지가 저장되었습니다.');
          };
          r.readAsDataURL(f);
        }
        if (e.target.id === 'import-json-file') {
          const f = e.target.files[0];
          if (!f) return;
          const r = new FileReader();
          r.onload = async (ev) => {
            try {
              const d = JSON.parse(ev.target.result);
              if (d.regions) { regionsState = d.regions; lsSet(LS_REGIONS, regionsState); }
              if (d.focals) { focalsState = d.focals; lsSet(LS_FOCALS, focalsState); }
              if (d.sim) { simState = d.sim; lsSet(LS_SIM, simState); }
              if (d.snaps) lsSet(LS_SNAPS, d.snaps);
              if (d.images) { for (const [k, v] of Object.entries(d.images)) await idbPut(k, v); }
              syncImages(); renderMapUI(); renderSim();
              showToast('백업을 복원했습니다.');
            } catch { showToast('올바르지 않은 백업 파일입니다.'); }
          };
          r.readAsText(f);
        }
      });

      /* Keyboard Shortcuts */
      registry.on(document, 'keydown', (e) => {
        if ((e.ctrlKey || e.metaKey) && e.shiftKey && e.key.toLowerCase() === 'd') {
          e.preventDefault();
          if (isAdmin) openAdminTab('images');
          else document.getElementById('admin-auth-modal').classList.remove('hidden');
        }
        if (e.key === 'Enter' && document.activeElement?.id === 'admin-pw-input') {
          document.getElementById('btn-submit-auth').click();
        }
      });

      /* Map Dragging (NO setPointerCapture so pin clicks always fire!) */
      const mapVp = document.getElementById('map-viewport');
      registry.on(mapVp, 'wheel', (e) => { e.preventDefault(); adjustZoom(e.deltaY < 0 ? 0.25 : -0.25); }, { passive: false });
      registry.on(mapVp, 'pointerdown', (e) => {
        if (e.target.closest('.map-pin')) return;
        dragging = true; dragMoved = false;
        dStartX = e.clientX; dStartY = e.clientY;
        dInitX = mapOffX; dInitY = mapOffY;
        mapVp.classList.add('is-dragging');
      });
      registry.on(window, 'pointermove', (e) => {
        if (!dragging) return;
        const dx = e.clientX - dStartX, dy = e.clientY - dStartY;
        if (Math.hypot(dx, dy) > 6) dragMoved = true;
        mapOffX = dInitX + dx; mapOffY = dInitY + dy;
        updateMapLayout();
      });
      registry.on(window, 'pointerup', (e) => {
        if (dragging && !dragMoved && isPlacingPin && isAdmin && e.target.closest('#map-viewport')) {
          const rect = document.getElementById('map-canvas').getBoundingClientRect();
          const px = Math.max(2, Math.min(98, Math.round(((e.clientX - rect.left) / rect.width) * 100)));
          const py = Math.max(2, Math.min(98, Math.round(((e.clientY - rect.top) / rect.height) * 100)));
          if (regionsState[selectedRegionId]) {
            regionsState[selectedRegionId].x = px;
            regionsState[selectedRegionId].y = py;
            lsSet(LS_REGIONS, regionsState);
            renderMapUI(); renderAdminMap();
            showToast(`좌표 이동: ${px}%, ${py}%`);
          }
        }
        dragging = false;
        mapVp.classList.remove('is-dragging');
        setTimeout(() => { dragMoved = false; }, 50);
      });
      registry.on(window, 'resize', () => { if (currentView === 'map') updateMapLayout(); });

      /* Glitch 1-Time Transition */
      let glitchDone = false, glitchTimer = null;
      const triggerGlitch = () => {
        if (glitchDone) { document.getElementById('glitch-warning-modal').classList.remove('hidden'); return; }
        glitchDone = true;
        clearTimeout(glitchTimer);
        document.body.classList.add('glitch-flash');
        setTimeout(() => {
          document.body.classList.remove('glitch-flash');
          document.getElementById('glitch-warning-modal').classList.remove('hidden');
        }, 1050);
      };
      const footerBox = document.getElementById('glitch-footer-box');
      if (footerBox && 'IntersectionObserver' in window) {
        const obs = new IntersectionObserver((entries) => {
          if (glitchDone) return obs.disconnect();
          if (entries[0].isIntersecting && currentView === 'main') {
            document.getElementById('glitch-countdown-bar').classList.add('running');
            glitchTimer = setTimeout(triggerGlitch, 5000);
          } else {
            clearTimeout(glitchTimer);
            document.getElementById('glitch-countdown-bar').classList.remove('running');
          }
        }, { threshold: 0.35 });
        obs.observe(footerBox);
      }

      /* Bootstrap */
      window.onload = async () => {
        // 시작 시 항상 일반 유저 모드로 초기화
        isAdmin = false;
        document.body.classList.remove('eden-is-admin', 'eden-live-edit-on', 'corrupted-open');
        const adminConsole = document.getElementById('admin-console-modal');
        const adminAuth = document.getElementById('admin-auth-modal');
        if (adminConsole) adminConsole.classList.add('hidden');
        if (adminAuth) adminAuth.classList.add('hidden');

        regionsState = lsGet(LS_REGIONS, JSON.parse(JSON.stringify(DEFAULT_REGIONS)));
        focalsState = lsGet(LS_FOCALS, {});
        simState = lsGet(LS_SIM, simState);
        await openDB();
        memoryImages = await idbAll();

        renderEras();
        renderFactions();
        renderMapUI();
        rollOrigins();
        renderHeroines();
        renderSim();
        renderRedacted();
        syncImages();
        restoreLiveTexts();
        restoreAllSnapshots();
      };
    })();
  </script>
</body>
</html>
