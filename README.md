<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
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
            obsidian: '#09090c',
            panel: '#111116',
            panelSoft: '#0c0c10',
            gold: '#d4af37',
            goldLight: '#e6c665',
            ivory: '#ede8de',
            warmGray: '#b8b2a6',
            crimson: '#9e2a2b',
            crimsonLight: '#d94f4f'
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
      height: 100%;
      background-color: #09090c;
      color: #ede8de;
      font-family: 'Noto Sans KR', sans-serif;
    }

    /* Subtle dark gothic placeholder grid */
    .slot-placeholder-grid {
      background-color: #0c0c10;
      background-image:
        linear-gradient(rgba(212, 175, 55, 0.045) 1px, transparent 1px),
        linear-gradient(90deg, rgba(212, 175, 55, 0.045) 1px, transparent 1px);
      background-size: 24px 24px;
    }

    .slot-placeholder-crimson {
      background-color: #0e0708;
      background-image:
        linear-gradient(rgba(217, 79, 79, 0.06) 1px, transparent 1px),
        linear-gradient(90deg, rgba(217, 79, 79, 0.06) 1px, transparent 1px);
      background-size: 24px 24px;
    }

    /* Unified dossier card elevation */
    .dossier-card {
      background-color: #111116;
      border: 1px solid rgba(212, 175, 55, 0.25);
      box-shadow: 0 18px 44px rgba(0, 0, 0, 0.55);
    }

    .dossier-card-crimson {
      background-color: #13090b;
      border: 1px solid rgba(158, 42, 43, 0.5);
      box-shadow: 0 18px 44px rgba(0, 0, 0, 0.65);
    }

    /* Smooth window fade transition */
    @keyframes viewFade {
      from {
        opacity: 0;
        transform: translateY(6px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .view-active {
      animation: viewFade 0.22s ease-out forwards;
    }

    /* Clean thin scrollbar for compact stage */
    .stage-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .stage-scroll::-webkit-scrollbar-track {
      background: #09090c;
    }
    .stage-scroll::-webkit-scrollbar-thumb {
      background: rgba(212, 175, 55, 0.28);
      border-radius: 9999px;
    }
    .stage-scroll::-webkit-scrollbar-thumb:hover {
      background: rgba(230, 198, 101, 0.55);
    }

    /* Exact centered map pin marker dot */
    .map-pin-dot {
      width: 15px;
      height: 15px;
      border-radius: 9999px;
      background-color: #111116;
      border: 2px solid #d4af37;
      box-shadow: 0 0 0 3px rgba(9, 9, 12, 0.9), 0 0 12px rgba(212, 175, 55, 0.45);
      transition: transform 0.16s ease, background-color 0.16s ease, border-color 0.16s ease;
    }
    .map-pin-btn:hover .map-pin-dot,
    .map-pin-btn.is-active .map-pin-dot {
      background-color: #e6c665;
      border-color: #ffffff;
      transform: scale(1.25);
    }
    .map-pin-btn.is-active .map-pin-label {
      border-color: #e6c665;
      color: #e6c665;
    }

    /* Subtle crimson scanline overlay for redacted view */
    .redacted-scanline {
      background: repeating-linear-gradient(
        to bottom,
        rgba(255, 255, 255, 0) 0px,
        rgba(255, 255, 255, 0) 2px,
        rgba(158, 42, 43, 0.08) 3px,
        rgba(0, 0, 0, 0.22) 4px
      );
      pointer-events: none;
    }

    @keyframes softPulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.55; }
    }
    .signal-dot {
      animation: softPulse 1.8s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-obsidian text-ivory antialiased selection:bg-gold/30 selection:text-goldLight">

  <!-- ==================== APP SHELL ==================== -->
  <div class="h-screen min-h-screen flex flex-col overflow-hidden">

    <!-- ==================== COMPACT STICKY TOP NAV ==================== -->
    <header class="shrink-0 z-40 bg-obsidian/95 backdrop-blur-md border-b border-gold/25">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-14 sm:h-15 flex items-center justify-between gap-3">
        <!-- Brand / Home Trigger -->
        <button type="button" data-page-target="home" class="flex items-center gap-2.5 shrink-0 text-left group focus:outline-none">
          <span class="w-8 h-8 rounded-full border border-gold/55 bg-panel flex items-center justify-center group-hover:border-goldLight transition-colors">
            <svg class="w-4 h-4 text-gold" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
              <circle cx="12" cy="12" r="4"></circle>
              <path d="M12 2v3M12 19v3M2 12h3M19 12h3"></path>
            </svg>
          </span>
          <span class="font-serif text-sm sm:text-base font-bold text-ivory tracking-tight group-hover:text-goldLight transition-colors">에덴의 잔재</span>
        </button>

        <!-- Desktop 6 Tab Buttons -->
        <nav class="hidden md:flex items-center gap-1" aria-label="아카이브 메뉴">
          <button type="button" data-page-target="home" class="nav-tab px-3 py-1.5 rounded-lg text-xs font-medium border border-transparent transition-colors">메인</button>
          <button type="button" data-page-target="map" class="nav-tab px-3 py-1.5 rounded-lg text-xs font-medium border border-transparent transition-colors">대륙 지도</button>
          <button type="button" data-page-target="chronicle" class="nav-tab px-3 py-1.5 rounded-lg text-xs font-medium border border-transparent transition-colors">연대기</button>
          <button type="button" data-page-target="factions" class="nav-tab px-3 py-1.5 rounded-lg text-xs font-medium border border-transparent transition-colors">세력</button>
          <button type="button" data-page-target="heroines" class="nav-tab px-3 py-1.5 rounded-lg text-xs font-medium border border-transparent transition-colors">히로인</button>
          <button type="button" data-page-target="sim" class="nav-tab px-3 py-1.5 rounded-lg text-xs font-medium border border-transparent transition-colors">시뮬레이터</button>
        </nav>
      </div>

      <!-- Mobile Horizontal Tabs -->
      <div class="md:hidden flex items-center gap-1.5 overflow-x-auto px-4 pb-2.5 text-xs whitespace-nowrap">
        <button type="button" data-page-target="home" class="nav-tab px-3 py-1 rounded-full border border-gold/25">메인</button>
        <button type="button" data-page-target="map" class="nav-tab px-3 py-1 rounded-full border border-gold/25">대륙 지도</button>
        <button type="button" data-page-target="chronicle" class="nav-tab px-3 py-1 rounded-full border border-gold/25">연대기</button>
        <button type="button" data-page-target="factions" class="nav-tab px-3 py-1 rounded-full border border-gold/25">세력</button>
        <button type="button" data-page-target="heroines" class="nav-tab px-3 py-1 rounded-full border border-gold/25">히로인</button>
        <button type="button" data-page-target="sim" class="nav-tab px-3 py-1 rounded-full border border-gold/25">시뮬레이터</button>
      </div>
    </header>

    <!-- ==================== SINGLE-WINDOW STAGE ==================== -->
    <main id="viewport-stage" class="stage-scroll flex-1 min-h-0 overflow-y-auto overflow-x-hidden">
      <div class="min-h-full flex flex-col justify-center px-4 sm:px-6 py-4 sm:py-6">

        <!-- ==================== WINDOW 1: HOME (메인) ==================== -->
        <section id="page-home" class="archive-page hidden max-w-5xl w-full mx-auto">
          <div class="dossier-card rounded-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Left: Main Key Visual -->
            <!-- 이미지 넣는 곳 -->
            <div class="lg:w-[56%] shrink-0 bg-panelSoft lg:border-r border-b lg:border-b-0 border-gold/20">
              <div id="slot-main_kv" class="relative w-full aspect-[1216/832] overflow-hidden bg-panelSoft"></div>
            </div>

            <!-- Right: Title, Lore & Quick Navigation -->
            <div class="flex-1 p-6 md:p-7 flex flex-col justify-center gap-4">
              <div class="space-y-1.5">
                <span class="font-mono text-[11px] tracking-[0.2em] text-gold font-medium uppercase">OFFICIAL ARCHIVE · EDEN 412</span>
                <h1 class="font-serif text-3xl sm:text-4xl font-black text-ivory tracking-tight">에덴의 잔재</h1>
                <p class="font-cinzel text-xs sm:text-sm tracking-[0.22em] text-warmGray uppercase">Remnants of Eden</p>
              </div>

              <div class="w-12 h-px bg-gold/55"></div>

              <p class="text-[14.5px] md:text-[15.5px] leading-[1.72] text-ivory max-w-[60ch]">
                에덴력 412년. 태양의 성배 강림 이후 혈통과 성흔이 모든 계급을 가르는 에덴 대륙은 눈부신 질서 아래 서 있습니다.
                그러나 북방 대균열에서 깨어난 심연의 파동이 다시 번져가며, 왕국과 성황청, 자유 연맹 사이의 균열은 더 이상 봉합할 수 없는 지점에 이르렀습니다.
              </p>

              <div class="grid grid-cols-2 sm:grid-cols-3 gap-2 pt-1">
                <button type="button" data-page-target="map" class="px-3 py-2 rounded-lg bg-gold hover:bg-goldLight text-obsidian font-serif text-xs font-bold transition-colors text-center">대륙 지도</button>
                <button type="button" data-page-target="chronicle" class="px-3 py-2 rounded-lg bg-panelSoft hover:bg-gold/15 border border-gold/30 text-ivory font-serif text-xs font-bold transition-colors text-center">연대기</button>
                <button type="button" data-page-target="factions" class="px-3 py-2 rounded-lg bg-panelSoft hover:bg-gold/15 border border-gold/30 text-ivory font-serif text-xs font-bold transition-colors text-center">세력</button>
                <button type="button" data-page-target="heroines" class="px-3 py-2 rounded-lg bg-panelSoft hover:bg-gold/15 border border-gold/30 text-ivory font-serif text-xs font-bold transition-colors text-center">히로인</button>
                <button type="button" data-page-target="sim" class="col-span-2 sm:col-span-2 px-3 py-2 rounded-lg bg-gold/15 hover:bg-gold hover:text-obsidian border border-gold/45 text-goldLight font-serif text-xs font-bold transition-colors text-center">호감도 시뮬레이터</button>
              </div>
            </div>
          </div>

          <!-- Compact SIGNAL UNSTABLE Strip (5s hover OR click) -->
          <div class="mt-3">
            <button
              type="button"
              id="btn-signal-unstable"
              class="w-full rounded-xl border border-crimson/45 bg-panel hover:border-crimsonLight px-4 py-2.5 text-left transition-colors focus:outline-none"
              aria-label="신호 불안정 비인가 기록 보관소 진입"
            >
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 min-w-0">
                  <span class="w-2 h-2 rounded-full bg-crimsonLight signal-dot shrink-0"></span>
                  <span class="font-mono text-xs font-bold text-red-300 truncate">신호 불안정 // 제한 구역 신호 감지</span>
                </div>
                <span id="signal-timer-label" class="font-mono text-[11px] text-red-300/90 shrink-0">호버 5초 · 클릭 즉시 이동</span>
              </div>
              <div class="mt-2 h-1.5 w-full rounded-full bg-obsidian overflow-hidden border border-crimson/35">
                <div id="signal-progress-bar" class="h-full bg-gradient-to-r from-crimson via-crimsonLight to-amber-400 transition-all duration-75" style="width: 0%;"></div>
              </div>
            </button>
          </div>
        </section>

        <!-- ==================== WINDOW 2: MAP (대륙 지도) ==================== -->
        <section id="page-map" class="archive-page hidden max-w-5xl w-full mx-auto">
          <div class="dossier-card rounded-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Left: Map Stage with Centered 5 Pins -->
            <!-- 이미지 넣는 곳 -->
            <div class="lg:w-[62%] shrink-0 bg-panelSoft lg:border-r border-b lg:border-b-0 border-gold/20">
              <div class="relative w-full aspect-[1216/832] overflow-hidden bg-panelSoft">
                <div id="slot-map_bg" class="absolute inset-0 w-full h-full"></div>
                <div class="absolute inset-0 bg-gradient-to-t from-obsidian/45 via-transparent to-obsidian/20 pointer-events-none"></div>
                <div id="map-pins-layer" class="absolute inset-0 z-20"></div>
              </div>
            </div>

            <!-- Right: Selected Region Dossier (tightly paired) -->
            <div id="map-detail-panel" class="flex-1 p-5 md:p-6 flex flex-col justify-start gap-3"></div>
          </div>
        </section>

        <!-- ==================== WINDOW 3: CHRONICLE (연대기 - 4개 시대) ==================== -->
        <section id="page-chronicle" class="archive-page hidden max-w-5xl w-full mx-auto">
          <!-- Top 4-Era Switcher Bar -->
          <div id="chronicle-top-tabs" class="mb-3 grid grid-cols-2 md:grid-cols-4 gap-2"></div>

          <!-- Unified Split Dossier Card -->
          <div class="dossier-card rounded-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Left: Race-Free Fixed Landscape Frame -->
            <!-- 이미지 넣는 곳 -->
            <div class="lg:w-[54%] shrink-0 bg-panelSoft lg:border-r border-b lg:border-b-0 border-gold/20">
              <div id="slot-era_active" class="relative w-full aspect-[1216/832] overflow-hidden bg-panelSoft"></div>
            </div>

            <!-- Right: Era Details (top-aligned, tight reading flow) -->
            <div id="chronicle-detail-panel" class="flex-1 p-5 md:p-6 flex flex-col justify-start gap-3"></div>
          </div>

          <!-- Bottom Compact 4-Thumbnail Index Strip -->
          <div id="chronicle-thumb-strip" class="mt-3 grid grid-cols-4 gap-2"></div>
        </section>

        <!-- ==================== WINDOW 4: FACTIONS (세력 — 시뮬레이터 동일 분할 UI) ==================== -->
        <section id="page-factions" class="archive-page hidden max-w-5xl w-full mx-auto">
          <!-- Top 4-Faction Switcher Bar -->
          <div id="factions-top-tabs" class="mb-3 grid grid-cols-2 md:grid-cols-4 gap-2"></div>

          <!-- Unified Split Dossier Card -->
          <div class="dossier-card rounded-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Left: Emblem Chamber -->
            <!-- 이미지 넣는 곳 -->
            <div class="lg:w-[340px] shrink-0 p-5 flex flex-col items-center justify-center bg-panelSoft lg:border-r border-b lg:border-b-0 border-gold/20 gap-3">
              <div id="slot-fac_active" class="relative aspect-square w-full max-w-[280px] rounded-xl overflow-hidden border border-gold/30 bg-obsidian"></div>
              <span class="font-mono text-[11px] text-warmGray tracking-wide">문장 아카이브 · 1024×1024</span>
            </div>

            <!-- Right: Faction Details -->
            <div id="factions-detail-panel" class="flex-1 p-5 md:p-6 flex flex-col justify-start gap-3.5"></div>
          </div>
        </section>

        <!-- ==================== WINDOW 5: HEROINES (히로인 — 시뮬레이터 동일 분할 UI) ==================== -->
        <section id="page-heroines" class="archive-page hidden max-w-5xl w-full mx-auto">
          <!-- Top 4-Heroine Switcher Bar -->
          <div id="heroines-top-tabs" class="mb-3 grid grid-cols-2 md:grid-cols-4 gap-2"></div>

          <!-- Unified Split Dossier Card -->
          <div class="dossier-card rounded-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Left: Portrait Frame -->
            <!-- 이미지 넣는 곳 -->
            <div class="lg:w-[320px] shrink-0 bg-panelSoft lg:border-r border-b lg:border-b-0 border-gold/20 flex flex-col">
              <div id="slot-hero_active" class="relative w-full aspect-[832/1216] overflow-hidden bg-panelSoft"></div>
            </div>

            <!-- Right: Heroine Details -->
            <div id="heroines-detail-panel" class="flex-1 p-5 md:p-6 flex flex-col justify-start gap-3.5"></div>
          </div>
        </section>

        <!-- ==================== WINDOW 6: SIMULATOR (호감도 시뮬레이터) ==================== -->
        <section id="page-sim" class="archive-page hidden max-w-5xl w-full mx-auto">
          <!-- Top 4-Heroine Switcher Bar -->
          <div id="sim-top-tabs" class="mb-3 grid grid-cols-2 md:grid-cols-4 gap-2"></div>

          <!-- Unified Split Dossier Card -->
          <div class="dossier-card rounded-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Left: Reaction Portrait + Compact Affinity Strip -->
            <!-- 이미지 넣는 곳 -->
            <div class="lg:w-[320px] shrink-0 bg-panelSoft lg:border-r border-b lg:border-b-0 border-gold/20 flex flex-col">
              <div id="slot-sim_portrait" class="relative w-full aspect-[832/1216] overflow-hidden bg-panelSoft"></div>
              <div class="px-4 py-3 border-t border-gold/15 bg-panelSoft space-y-2">
                <div class="flex items-center justify-between gap-2">
                  <span id="sim-rank-badge" class="font-mono text-[11px] font-bold px-2 py-0.5 rounded border"></span>
                  <span id="sim-score-text" class="font-mono text-xs font-bold text-goldLight">50 / 100</span>
                </div>
                <div class="h-2 w-full rounded-full bg-obsidian border border-gold/25 overflow-hidden">
                  <div id="sim-score-bar" class="h-full transition-all duration-300" style="width: 50%;"></div>
                </div>
              </div>
            </div>

            <!-- Right: Controls, Dialogue & Choices -->
            <div class="flex-1 p-5 md:p-6 flex flex-col justify-start gap-3.5">
              <!-- Header row -->
              <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-gold/20">
                <div>
                  <span id="sim-hero-affil" class="font-mono text-[11px] text-gold font-medium block"></span>
                  <h2 id="sim-hero-name" class="font-serif text-2xl font-bold text-ivory"></h2>
                </div>
                <div class="flex items-center gap-2">
                  <span id="sim-state-badge" class="font-mono text-[11px] px-2.5 py-1 rounded-full bg-gold/10 border border-gold/35 text-goldLight"></span>
                  <button type="button" id="btn-sim-reset" class="px-2.5 py-1 rounded-lg border border-crimson/50 bg-crimson/20 hover:bg-crimson text-red-100 font-mono text-[11px] font-bold transition-colors">초기화</button>
                </div>
              </div>

              <!-- Dialogue Box -->
              <div class="rounded-xl bg-panelSoft border border-gold/20 border-l-2 border-l-gold p-4 space-y-1.5">
                <p id="sim-action-text" class="text-xs text-warmGray italic leading-relaxed"></p>
                <p id="sim-dialogue-text" class="font-serif text-[15px] md:text-base text-ivory leading-[1.7]"></p>
              </div>

              <!-- 3 Stacked Choice Buttons -->
              <div id="sim-choices" class="space-y-2.5"></div>

              <!-- Status & Fallback Notice -->
              <div class="space-y-1 pt-0.5">
                <p id="sim-status-line" class="font-mono text-xs text-warmGray"></p>
                <p id="sim-fallback-note" class="hidden font-mono text-[11px] text-gold/90"></p>
              </div>
            </div>
          </div>
        </section>

        <!-- ==================== WINDOW 7: REDACTED (비인가 기록 보관소) ==================== -->
        <section id="page-redacted" class="archive-page hidden max-w-5xl w-full mx-auto relative">
          <div class="redacted-scanline fixed inset-0 z-0 opacity-70"></div>

          <!-- Warning Banner -->
          <div class="relative z-10 dossier-card-crimson rounded-2xl px-5 py-3.5 mb-4 flex flex-wrap items-center justify-between gap-3">
            <div>
              <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-[0.18em] block">RESTRICTED ARCHIVE // ERROR</span>
              <h2 class="font-serif text-lg sm:text-xl font-bold text-red-100">비인가 접근 감지 — 제한 구역 기록 열람 중</h2>
            </div>
            <button type="button" data-page-target="home" class="px-4 py-2 rounded-lg bg-crimson hover:bg-crimsonLight text-white font-mono text-xs font-bold transition-colors">
              메인으로 복귀
            </button>
          </div>

          <!-- 4-Card Grid -->
          <div class="relative z-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
            <!-- Card 1: Rachel -->
            <article id="card-npc_rachel" class="dossier-card-crimson rounded-2xl overflow-hidden flex flex-col cursor-pointer hover:border-crimsonLight transition-colors" role="button" tabindex="0" aria-label="레이첼 폰 크림슨 상세 보기">
              <!-- 이미지 넣는 곳 -->
              <div id="slot-npc_rachel" class="relative w-full aspect-[832/1216] overflow-hidden bg-[#0e0708] border-b border-crimson/40"></div>
              <div class="p-4 space-y-1">
                <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-wider">EXPOSED RECORD</span>
                <h3 class="font-serif text-base font-bold text-red-100">레이첼 폰 크림슨</h3>
                <p class="text-xs text-red-200/80">변경 기사단 3번대 말단 기사</p>
              </div>
            </article>

            <!-- Card 2: npc_02 -->
            <article data-missing-key="npc_02" class="dossier-card-crimson rounded-2xl overflow-hidden flex flex-col cursor-pointer hover:border-crimsonLight transition-colors" role="button" tabindex="0" aria-label="NOT FOUND">
              <!-- 이미지 넣는 곳 -->
              <div id="slot-npc_02" class="relative w-full aspect-[832/1216] overflow-hidden bg-[#0e0708] border-b border-crimson/40"></div>
              <div class="p-4 space-y-1">
                <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-wider">NOT FOUND</span>
                <h3 class="font-mono text-base font-bold text-red-100 tracking-wide">NOT FOUND</h3>
                <p class="text-xs text-red-200/80">해당 인물을 찾을 수 없습니다.</p>
              </div>
            </article>

            <!-- Card 3: npc_03 -->
            <article data-missing-key="npc_03" class="dossier-card-crimson rounded-2xl overflow-hidden flex flex-col cursor-pointer hover:border-crimsonLight transition-colors" role="button" tabindex="0" aria-label="NOT FOUND">
              <!-- 이미지 넣는 곳 -->
              <div id="slot-npc_03" class="relative w-full aspect-[832/1216] overflow-hidden bg-[#0e0708] border-b border-crimson/40"></div>
              <div class="p-4 space-y-1">
                <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-wider">NOT FOUND</span>
                <h3 class="font-mono text-base font-bold text-red-100 tracking-wide">NOT FOUND</h3>
                <p class="text-xs text-red-200/80">해당 인물을 찾을 수 없습니다.</p>
              </div>
            </article>

            <!-- Card 4: npc_04 -->
            <article data-missing-key="npc_04" class="dossier-card-crimson rounded-2xl overflow-hidden flex flex-col cursor-pointer hover:border-crimsonLight transition-colors" role="button" tabindex="0" aria-label="NOT FOUND">
              <!-- 이미지 넣는 곳 -->
              <div id="slot-npc_04" class="relative w-full aspect-[832/1216] overflow-hidden bg-[#0e0708] border-b border-crimson/40"></div>
              <div class="p-4 space-y-1">
                <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-wider">NOT FOUND</span>
                <h3 class="font-mono text-base font-bold text-red-100 tracking-wide">NOT FOUND</h3>
                <p class="text-xs text-red-200/80">해당 인물을 찾을 수 없습니다.</p>
              </div>
            </article>
          </div>
        </section>

      </div>
    </main>

    <!-- ==================== COMPACT BOTTOM FOOTER ==================== -->
    <footer class="shrink-0 z-40 bg-obsidian/95 border-t border-gold/25">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-12 sm:h-13 flex items-center justify-between gap-3">
        <button type="button" id="btn-prev-page" class="px-3 py-1.5 rounded-lg border border-gold/30 bg-panel hover:border-goldLight text-ivory text-xs font-medium transition-colors">
          ← 이전 기록
        </button>

        <div class="flex items-center gap-2.5 text-center">
          <span id="footer-page-index" class="font-mono text-xs font-bold text-gold">01 / 06</span>
          <span class="text-gold/40">|</span>
          <span id="footer-page-label" class="font-serif text-xs sm:text-sm font-bold text-ivory">메인</span>
          <span class="hidden sm:inline font-mono text-[11px] text-warmGray/75 ml-2">(← / →)</span>
        </div>

        <button type="button" id="btn-next-page" class="px-3 py-1.5 rounded-lg border border-gold/30 bg-panel hover:border-goldLight text-ivory text-xs font-medium transition-colors">
          다음 기록 →
        </button>
      </div>
    </footer>

  </div>

  <!-- ==================== MODAL: RACHEL DETAIL ==================== -->
  <div id="rachel-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="rachel-modal-title">
    <div class="dossier-card-crimson rounded-2xl max-w-2xl w-full overflow-hidden flex flex-col sm:flex-row relative">
      <button type="button" id="btn-close-rachel" class="absolute top-3 right-3 z-20 w-8 h-8 rounded-full bg-obsidian/90 border border-crimson/60 text-red-200 hover:bg-crimson hover:text-white font-bold flex items-center justify-center transition-colors" aria-label="닫기">×</button>
      <!-- 이미지 넣는 곳 -->
      <div class="sm:w-[240px] shrink-0 bg-[#0e0708] sm:border-r border-b sm:border-b-0 border-crimson/40">
        <div id="slot-rachel_modal" class="relative w-full aspect-[832/1216] overflow-hidden bg-[#0e0708]"></div>
      </div>
      <div class="flex-1 p-6 flex flex-col justify-center gap-3">
        <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-[0.18em]">EXPOSED RECORD // UNVERIFIED</span>
        <h3 id="rachel-modal-title" class="font-serif text-2xl font-bold text-red-100">레이첼 폰 크림슨</h3>
        <div class="grid grid-cols-2 gap-2 text-xs">
          <div class="p-2.5 rounded-lg bg-obsidian/70 border border-crimson/35">
            <span class="text-red-300/75 block text-[11px]">소속</span>
            <span class="text-red-100 font-medium">변경 기사단 3번대</span>
          </div>
          <div class="p-2.5 rounded-lg bg-obsidian/70 border border-crimson/35">
            <span class="text-red-300/75 block text-[11px]">신분</span>
            <span class="text-red-100 font-medium">말단 기사 · 서녀</span>
          </div>
        </div>
        <p class="text-[14.5px] leading-[1.72] text-red-100/90">
          크림슨 가문의 서녀로 태어나 변경 기사단 3번대에 배치된 말단 기사... 공식 아카이브에는 누락된 채 제한 구역에만 기록이 남아 있다.
        </p>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: COMMON NOT FOUND ==================== -->
  <div id="missing-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="missing-modal-title">
    <div class="dossier-card-crimson rounded-2xl max-w-2xl w-full overflow-hidden flex flex-col sm:flex-row relative">
      <button type="button" id="btn-close-missing" class="absolute top-3 right-3 z-20 w-8 h-8 rounded-full bg-obsidian/90 border border-crimson/60 text-red-200 hover:bg-crimson hover:text-white font-bold flex items-center justify-center transition-colors" aria-label="닫기">×</button>
      <!-- 이미지 넣는 곳 -->
      <div class="sm:w-[240px] shrink-0 bg-[#0e0708] sm:border-r border-b sm:border-b-0 border-crimson/40">
        <div id="slot-missing_modal" class="relative w-full aspect-[832/1216] overflow-hidden bg-[#0e0708]"></div>
      </div>
      <div class="flex-1 p-6 flex flex-col justify-center gap-3">
        <span class="font-mono text-[11px] font-bold text-crimsonLight tracking-[0.18em]">STATUS // NOT FOUND</span>
        <h3 id="missing-modal-title" class="font-mono text-2xl font-bold text-red-100 tracking-wide">NOT FOUND</h3>
        <div class="w-12 h-px bg-crimson/60"></div>
        <p class="text-[14.5px] leading-[1.72] text-red-100/90">
          해당 인물을 찾을 수 없습니다. 요청한 개체 기록이 아카이브에 존재하지 않거나 열람이 제한된 상태입니다.
        </p>
      </div>
    </div>
  </div>

  <script>
    (() => {
      /* =====================================================================
         DEFAULT_IMAGES — 전체 30개 이미지 경로 (.png)
         GitHub 저장소의 ./images/ 폴더에 파일명을 맞춰 업로드하세요.
      ===================================================================== */
      const DEFAULT_IMAGES = {
        // 이미지 넣는 곳
        main_kv: './images/main_kv.png',
        // 이미지 넣는 곳
        map_bg: './images/map_bg.png',
        // 이미지 넣는 곳
        era_myth: './images/era_myth.png',
        // 이미지 넣는 곳
        era_year0: './images/era_year0.png',
        // 이미지 넣는 곳
        era_year407: './images/era_year407.png',
        // 이미지 넣는 곳
        era_year412: './images/era_year412.png',
        // 이미지 넣는 곳
        fac_eldritch: './images/fac_eldritch.png',
        // 이미지 넣는 곳
        fac_church: './images/fac_church.png',
        // 이미지 넣는 곳
        fac_abyss: './images/fac_abyss.png',
        // 이미지 넣는 곳
        fac_alliance: './images/fac_alliance.png',
        // 이미지 넣는 곳
        hero_saint: './images/hero_saint.png',
        // 이미지 넣는 곳
        hero_knight: './images/hero_knight.png',
        // 이미지 넣는 곳
        hero_mage: './images/hero_mage.png',
        // 이미지 넣는 곳
        hero_mercenary: './images/hero_mercenary.png',
        // 이미지 넣는 곳
        react_saint_0: './images/react_saint_0.png',
        // 이미지 넣는 곳
        react_saint_1: './images/react_saint_1.png',
        // 이미지 넣는 곳
        react_saint_2: './images/react_saint_2.png',
        // 이미지 넣는 곳
        react_knight_0: './images/react_knight_0.png',
        // 이미지 넣는 곳
        react_knight_1: './images/react_knight_1.png',
        // 이미지 넣는 곳
        react_knight_2: './images/react_knight_2.png',
        // 이미지 넣는 곳
        react_mage_0: './images/react_mage_0.png',
        // 이미지 넣는 곳
        react_mage_1: './images/react_mage_1.png',
        // 이미지 넣는 곳
        react_mage_2: './images/react_mage_2.png',
        // 이미지 넣는 곳
        react_mercenary_0: './images/react_mercenary_0.png',
        // 이미지 넣는 곳
        react_mercenary_1: './images/react_mercenary_1.png',
        // 이미지 넣는 곳
        react_mercenary_2: './images/react_mercenary_2.png',
        // 이미지 넣는 곳
        npc_rachel: './images/npc_rachel.png',
        // 이미지 넣는 곳
        npc_02: './images/npc_02.png',
        // 이미지 넣는 곳
        npc_03: './images/npc_03.png',
        // 이미지 넣는 곳
        npc_04: './images/npc_04.png'
      };

      /* ======================== STATIC ARCHIVE DATA ======================== */
      const PAGES = [
        { id: 'home', label: '메인' },
        { id: 'map', label: '대륙 지도' },
        { id: 'chronicle', label: '연대기' },
        { id: 'factions', label: '세력' },
        { id: 'heroines', label: '히로인' },
        { id: 'sim', label: '시뮬레이터' }
      ];

      const REGIONS = [
        {
          id: 'aurea',
          index: '01',
          name: '중앙 왕도 아우레아',
          x: 50,
          y: 50,
          faction: '신성 왕국 엘드리치 · 성황청',
          desc: '황금빛 대성당과 왕궁, 귀족원의 권력이 맞물려 돌아가는 대륙의 심장부입니다. 빛의 교리와 혈통 중심 질서가 가장 엄격하게 집행되는 곳입니다.',
          tags: ['아우레아 대성당', '왕립 기사단 본부', '성녀', '왕립 기사단장']
        },
        {
          id: 'belmar',
          index: '02',
          name: '북부 벨마르',
          x: 50,
          y: 20,
          faction: '변경 자유 연맹 · 북방 수비대',
          desc: '북방 대균열과 가장 가까이 맞닿은 최전선 요새 도시입니다. 끊임없는 마수 방어전과 암시장 정보 거래가 공존합니다.',
          tags: ['최전선 성채', '대균열 감시탑', '변경의 용병 여왕']
        },
        {
          id: 'calion',
          index: '03',
          name: '서부 항구도시 칼리온',
          x: 20,
          y: 50,
          faction: '변경 자유 연맹',
          desc: '외해 물류와 자유 무역, 용병 계약이 모여드는 서부의 관문입니다. 왕실과 교단의 간섭이 닿지 않는 현실주의자들의 거점입니다.',
          tags: ['자유 무역항', '용병 계약소', '변경의 용병 여왕']
        },
        {
          id: 'snow_ruins',
          index: '04',
          name: '동부 설산 및 고대 유적지',
          x: 80,
          y: 50,
          faction: '무소속 (출입 통제)',
          desc: '만년설 아래 고대 에덴 문명의 잔해와 금기 술식이 잠든 고립된 권역입니다. 성황청이 출입을 엄금하고 있습니다.',
          tags: ['고대 아치 유적', '설산 결계', '이단의 대마법사']
        },
        {
          id: 'south_frontier',
          index: '05',
          name: '남부 변경 전선',
          x: 50,
          y: 80,
          faction: '변경 자유 연맹 · 경계 지대',
          desc: '황량한 모래와 재로 덮인 남부 전선으로, 균열 재활성화 징후와 생존 자치 연합의 방어선이 맞부딪히는 위험 권역입니다.',
          tags: ['남부 방어선', '침식 경계지', '전선 보급로']
        }
      ];

      const ERAS = [
        {
          key: 'era_myth',
          num: '01',
          period: '신화의 시대',
          shortTitle: '핵 붕괴와 대붕괴',
          title: '신화의 시대 — 핵 붕괴와 대붕괴',
          desc: '하늘을 떠받치던 고대 신전과 찬란한 에덴 문명이 중심 핵 붕괴와 함께 하루아침에 무너져 내린 파멸의 서막입니다. 이 대붕괴 이후 대륙에는 해석할 수 없는 성흔과 뒤틀린 마기의 잔재만이 남았습니다.',
          highlights: ['고대 문명 중심 핵 붕괴', '성흔 및 마기 잔재 확산', '신화 시대의 종말']
        },
        {
          key: 'era_year0',
          num: '02',
          period: '에덴력 0년',
          shortTitle: '태양의 성배 강림',
          title: '에덴력 0년 — 태양의 성배 강림',
          desc: '폐허 한가운데 황금빛 빛기둥과 함께 태양의 성배가 강림하며 새로운 역사가 시작되었습니다. 성배의 빛 아래 신성 왕국 엘드리치가 건국되고, 성황청의 교리가 대륙 중앙의 질서를 세웠습니다.',
          highlights: ['에덴력 기원 선포', '신성 왕국 엘드리치 건국', '아우레아 대성당 착공']
        },
        {
          key: 'era_year407',
          num: '03',
          period: '에덴력 407년',
          shortTitle: '북방 대균열 발생',
          title: '에덴력 407년 — 북방 대균열 발생',
          desc: '북부 설원 협곡이 거대한 굉음과 함께 갈라지며 심연의 균열이 열렸습니다. 마수와 오염이 변경을 덮쳤고, 수백 년간 유지되던 대륙의 평화와 권력 구도가 크게 흔들리기 시작했습니다.',
          highlights: ['북부 대형 심연 균열 개방', '변경 자유 연맹 · 수비대 결성', '성흔석 통제 강화']
        },
        {
          key: 'era_year412',
          num: '04',
          period: '에덴력 412년',
          shortTitle: '현재, 전이와 재활성화',
          title: '에덴력 412년 — 현재, 전이와 재활성화',
          desc: '잠잠해졌던 균열이 대륙 전역에서 전이와 재활성화를 일으키기 시작한 현재 시점입니다. 신성 왕국, 성황청, 변경 자유 연맹 모두 돌이킬 수 없는 선택의 문턱에 서 있습니다.',
          highlights: ['남부 전선 재활성화 징후', '왕도 귀족 · 교단 갈등 격화', '에덴의 잔재 재부상']
        }
      ];

      const FACTIONS = [
        {
          key: 'fac_eldritch',
          num: '01',
          classification: '중앙 왕권',
          name: '신성 왕국 엘드리치',
          en: 'Holy Kingdom of Eldritch',
          territory: '중앙 왕도 아우레아',
          stance: '혈통 · 명예 · 중앙 질서',
          motto: '왕관의 무게는 혈통으로 이어지고, 명예는 검으로 증명된다.',
          desc: '혈통과 명예를 중시하는 중앙 왕권 국가입니다. 왕도 아우레아를 중심으로 대륙의 질서를 유지하지만, 내부의 귀족 파벌 다툼과 엄격한 신분 제도가 그림자를 드리우고 있습니다.',
          traits: ['왕립 기사단', '귀족원 회의', '혈통 기반 계급']
        },
        {
          key: 'fac_church',
          num: '02',
          classification: '신권 교단',
          name: '성황청',
          en: 'The Sanctum See',
          territory: '아우레아 대성당 · 각지 성소',
          stance: '교리 · 정화 · 엄격한 통제',
          motto: '태양의 성배 아래 모든 그림자는 정화되거나 봉인되어야 한다.',
          desc: '태양의 성배 교리를 수호하는 신권 조직입니다. 치유와 구원의 빛을 내세우지만, 그 이면에서는 이단 심문과 성흔석 회수를 통해 대륙 전체를 엄격하게 통제합니다.',
          traits: ['성녀 의례', '이단 심문국', '성흔석 관리']
        },
        {
          key: 'fac_abyss',
          num: '03',
          classification: '적대 영역',
          name: '심연의 균열',
          en: 'The Abyssal Rift',
          territory: '북방 대균열 너머 · 침식 지대',
          stance: '오염 · 마수 · 전이와 재활성화',
          motto: '닫히지 않은 틈새로 오래된 재와 침묵이 다시 스며든다.',
          desc: '북방 대균열 너머에서 마수와 오염을 뿜어내는 미지의 위협입니다. 고대 에덴의 붕괴와 맞닿아 있는 것으로 추정되나 정확한 기원은 밝혀지지 않았습니다.',
          traits: ['마수 침공', '마기 오염', '재활성화 징후'],
          isCrimson: true
        },
        {
          key: 'fac_alliance',
          num: '04',
          classification: '자치 연합',
          name: '변경 자유 연맹',
          en: 'Frontier Free Alliance',
          territory: '서부 칼리온 · 북부 벨마르 · 남부',
          stance: '이익 · 생존 · 자율 연대',
          motto: '명예로 배가 부르진 않는다. 살아남는 쪽이 규칙을 쓴다.',
          desc: '칼리온과 변경을 거점으로 이익과 생존을 우선시하는 자율 연합입니다. 혈통보다 실력과 정보의 가치를 높게 치며 왕실과 교단의 간섭을 거부합니다.',
          traits: ['자유 무역항', '용병 계약단', '변경 정보망']
        }
      ];

      const HEROINES = [
        {
          id: 'saint',
          key: 'hero_saint',
          num: '01',
          name: '성녀',
          role: '구원의 상징 · 의례 집행자',
          affiliation: '성황청',
          hub: '중앙 왕도 아우레아',
          keywords: '온화한 공적 미소 · 지독한 피로 · 냉소',
          narrativePos: '교단 정점 / 내부 균열',
          quote: '괜찮습니다. 저는 원래 빛나는 자리에 놓이기 위해 만들어진 사람이니까요.',
          bio: '성황청과 백성이 우러러보는 성녀이지만, 끝없는 정치적 이용과 의례 속에서 스스로를 소모해 가고 있습니다. 공적인 미소 아래 차갑게 가라앉은 본심이 숨겨져 있습니다.',
          greetingAction: '조용한 성소 창가에서 빛을 등진 채 조심스럽게 고개를 돌립니다.',
          greetingLine: '이 시간까지 찾아오실 줄은 몰랐습니다. 용건이 있으신가요?',
          choices: [
            { idx: 0, tone: '긍정 반응', delta: 15, label: '따뜻한 차를 건네며 잠시 쉬게 한다', action: '컵의 온기를 두 손으로 감싸 쥔 채 꾸밈없는 미소를 짓습니다.', line: '제 손에서 이걸 먼저 빼앗아 준 건 당신이 처음이군요. 오 분만 이대로 있을게요.' },
            { idx: 1, tone: '중립 반응', delta: 5, label: '일정을 묻고 예의 있게 거리를 둔다', action: '익숙한 공적 미소를 씌우며 제복 주름을 차분히 정리합니다.', line: '마음은 고맙습니다만 소란스러워질 뿐입니다. 예정된 일정대로 움직이지요.' },
            { idx: 2, tone: '경계 반응', delta: -10, label: '성녀로서 의무를 다하라고 요구한다', action: '황동 성표 테두리를 꽉 쥔 채 싸늘하게 가라앉은 눈으로 마주합니다.', line: '예, 아주 모범적인 말씀이시네요. 어디에서 쓰러지면 안 되는지 잘 기억했습니다.' }
          ]
        },
        {
          id: 'knight',
          key: 'hero_knight',
          num: '02',
          name: '왕립 기사단장',
          role: '왕국의 검 · 제1기사단 지휘관',
          affiliation: '신성 왕국 엘드리치',
          hub: '중앙 왕도 아우레아',
          keywords: '단호한 규율 · 무거운 책임감 · 원칙주의',
          narrativePos: '왕권 수호 / 명령과 양심',
          quote: '제 검은 왕실의 장식이 아니라, 성벽 뒤의 평온을 지키기 위해 존재합니다.',
          bio: '신성 왕국의 검으로 군더더기 없는 무예를 펼치지만, 부패한 상부의 명령과 백성의 안전 사이에서 깊이 고뇌하고 있습니다.',
          greetingAction: '훈련장 거치대에 검을 내려놓고 단정한 자세로 시선을 맞춥니다.',
          greetingLine: '보고 사항이 있다면 간결하게 말씀해 주십시오. 듣고 있습니다.',
          choices: [
            { idx: 0, tone: '긍정 반응', delta: 15, label: '백성들의 안전을 먼저 챙기자고 제안한다', action: '굳었던 표정이 풀리며 시원하고 진솔한 옅은 미소를 보입니다.', line: '설명하지 않아도 알아채는 건 반칙 아닙니까. 덕분에 머리가 좀 맑아졌습니다.' },
            { idx: 1, tone: '중립 반응', delta: 5, label: '현실적인 병력 배치안을 건넨다', action: '전술 지도를 짚으며 잠시 생각하다가 짧게 고개를 끄덕입니다.', line: '현실적인 판단이군요. 당신의 시각이 들어가면 빈틈이 줄어들겠지요.' },
            { idx: 2, tone: '경계 반응', delta: -10, label: '상부 명령에 무조건 복종하라고 말한다', action: '검을 거치대에 꽂고 얼어붙은 시선으로 정면을 응시합니다.', line: '규율을 다잡으라는 조언으로 듣겠습니다. 다만 그 대가는 누가 치르는지 지켜보십시오.' }
          ]
        },
        {
          id: 'mage',
          key: 'hero_mage',
          num: '03',
          name: '이단의 대마법사',
          role: '고대 술식 연구자 · 은둔자',
          affiliation: '무소속',
          hub: '동부 설산 및 고대 유적지',
          keywords: '천재적 몰입 · 새침함 · 강한 호기심',
          narrativePos: '금기 지식 / 진실의 열쇠',
          quote: '이단이니 뭐니 시끄럽네. 내 눈앞의 법칙이 정답인 걸 어쩌겠어?',
          bio: '교단이 금기시한 고대 에덴 술식을 독학으로 재현한 대마법사입니다. 설산 유적지에 은거하며 대붕괴의 진실을 탐구하고 있습니다.',
          greetingAction: '마법진 위로 띄운 기록석에서 눈을 떼고 흥미로운 표정으로 바라봅니다.',
          greetingLine: '여길 제 발로 찾아오다니, 제법 배짱이 좋네. 볼일이 뭐야?',
          choices: [
            { idx: 0, tone: '긍정 반응', delta: 15, label: '고대 술식의 정교함을 진심으로 칭찬한다', action: '새침하게 시선을 피하면서도 손은 빼지 않고 더 가까이 붙잡습니다.', line: '흥, 이제야 내 천재성을 알아보네. 오늘 여기서 나가지 마. 네 체온이 괜찮으니까.' },
            { idx: 1, tone: '중립 반응', delta: 5, label: '연구를 돕는 임시 조수가 되겠다고 한다', action: '눈동자가 즐겁게 휘어지며 팔짱을 끼고 턱을 치켜듭니다.', line: '오, 제법이네? 오늘부터 내 임시 조수는 너로 정했어. 거부권은 없어.' },
            { idx: 2, tone: '경계 반응', delta: -10, label: '성황청에 신고하겠다고 경고한다', action: '웃음기가 사라지고 보랏빛 마력 불꽃이 바닥에서 튀어 오릅니다.', line: '고자질이라도 하시겠다? 내 앞에서 그런 입을 놀린 대가는 결계 안에서 치를 거야.' }
          ]
        },
        {
          id: 'mercenary',
          key: 'hero_mercenary',
          num: '04',
          name: '변경의 용병 여왕',
          role: '자유 연맹 실세 · 계약 지휘관',
          affiliation: '변경 자유 연맹',
          hub: '서부 칼리온 / 북부 벨마르',
          keywords: '여유로운 능글맞음 · 빠른 계산 · 현실주의',
          narrativePos: '변경 실세 / 정보와 거래',
          quote: '명예로 배가 부르진 않잖아? 살아남고 싶으면 내 조건부터 잘 들어.',
          bio: '수많은 전장과 암시장을 누빈 끝에 자유 연맹의 실세가 되었습니다. 은화와 실리를 따지지만 자신이 인정한 사람에게는 집요합니다.',
          greetingAction: '탁자에 걸터앉아 단검을 손가락으로 돌리며 여유롭게 눈을 맞춥니다.',
          greetingLine: '어이쿠, 귀한 손님이네. 거래라면 언제든 환영이야.',
          choices: [
            { idx: 0, tone: '긍정 반응', delta: 15, label: '다친 팔뚝을 먼저 치료해 준다', action: '장난기 넘치는 눈웃음을 지으며 순순히 다친 팔뚝을 내밉니다.', line: '이럴 때마다 심장에 안 좋다니까. 남들은 다 은화만 보는데 당신만 내 상처를 보네.' },
            { idx: 1, tone: '중립 반응', delta: 5, label: '수익 배분 조건을 냉정하게 협상한다', action: '지도 위로 손을 짚으며 현실적인 미소로 눈을 빛냅니다.', line: '오호, 머리 잘 돌아가네? 그 정보 진짜 돈이 되면 오늘 몫은 반으로 나눠 줄게.' },
            { idx: 2, tone: '경계 반응', delta: -10, label: '용병단의 방식이 비열하다고 비난한다', action: '웃음기 아래 눈빛이 싸늘하게 식으며 단검 손잡이에 엄지를 올립니다.', line: '어이쿠, 참 순진하네. 그런 설교는 왕도 귀족들한테 가서 하렴.' }
          ]
        }
      ];

      /* ======================== IN-MEMORY STATE ONLY ======================== */
      let currentPage = 'home';
      let selectedRegionId = 'aurea';
      let activeEraIdx = 0;
      let activeFactionIdx = 0;
      let activeHeroineIdx = 0;

      // Simulator state (0~100, start 50)
      let simHeroIdx = 0;
      let simScores = [50, 50, 50, 50];
      let simActiveChoice = [-1, -1, -1, -1]; // -1 = default greeting
      let simRecorded = [
        [false, false, false],
        [false, false, false],
        [false, false, false],
        [false, false, false]
      ];
      let simStatusMsg = ['', '', '', ''];

      let imgLoadSeq = 0;
      let signalHoverTimer = null;

      /* ======================== RACE-FREE IMAGE LOADER ======================== */
      function ensureSlotLayers(containerEl, isCrimsonPlaceholder) {
        let placeholder = containerEl.querySelector(':scope > [data-role="slot-placeholder"]');
        let img = containerEl.querySelector(':scope > [data-role="slot-img"]');

        if (!placeholder) {
          placeholder = document.createElement('div');
          placeholder.dataset.role = 'slot-placeholder';
          placeholder.className = `absolute inset-0 z-0 flex flex-col items-center justify-center p-3 text-center transition-opacity duration-200 opacity-100 ${
            isCrimsonPlaceholder ? 'slot-placeholder-crimson border border-crimson/25' : 'slot-placeholder-grid'
          }`;

          const labelEl = document.createElement('span');
          labelEl.dataset.role = 'ph-label';
          labelEl.className = isCrimsonPlaceholder
            ? 'font-mono text-xs sm:text-sm font-bold tracking-[0.18em] text-crimsonLight'
            : 'font-serif text-xs sm:text-sm font-bold text-goldLight';

          const subEl = document.createElement('span');
          subEl.dataset.role = 'ph-sub';
          subEl.className = isCrimsonPlaceholder
            ? 'font-mono text-[11px] text-red-200/80 mt-1 break-all'
            : 'font-mono text-[11px] text-warmGray mt-1 break-all';

          placeholder.appendChild(labelEl);
          placeholder.appendChild(subEl);
          containerEl.appendChild(placeholder);
        }

        if (!img) {
          img = document.createElement('img');
          img.dataset.role = 'slot-img';
          img.className = 'absolute inset-0 z-10 w-full h-full object-cover opacity-0 transition-opacity duration-200 pointer-events-none select-none';
          containerEl.appendChild(img);
        }

        return { placeholder, img };
      }

      /**
       * Preloads via detached Image() with a monotonic token so rapid clicks
       * never flash broken icons, stale images, or layout jumps.
       */
      function loadSlotImage(containerEl, primarySrc, altText, objectPosClass, fallbackSrc, placeholderLabel, options = {}) {
        if (!containerEl) return;

        const isCrimson = Boolean(options.isCrimson);
        const onComplete = typeof options.onComplete === 'function' ? options.onComplete : null;
        const { placeholder, img } = ensureSlotLayers(containerEl, isCrimson);

        const token = String(++imgLoadSeq);
        containerEl.dataset.loadToken = token;

        // Immediately hide image and display placeholder cleanly
        img.classList.remove('opacity-100');
        img.classList.add('opacity-0');
        placeholder.classList.remove('opacity-0');
        placeholder.classList.add('opacity-100');

        const phLabel = placeholder.querySelector('[data-role="ph-label"]');
        const phSub = placeholder.querySelector('[data-role="ph-sub"]');
        if (phLabel) phLabel.textContent = placeholderLabel || altText || 'IMAGE';
        if (phSub) phSub.textContent = options.placeholderSub || primarySrc || '';

        if (!primarySrc) {
          img.removeAttribute('src');
          if (onComplete) onComplete({ status: 'placeholder', usedFallback: false });
          return;
        }

        const attempt = (url, allowFallback, isFallbackAttempt) => {
          const loader = new Image();
          loader.onload = () => {
            if (containerEl.dataset.loadToken !== token) return;
            img.alt = altText || '';
            img.className = `absolute inset-0 z-10 w-full h-full object-cover ${objectPosClass || 'object-center'} opacity-100 transition-opacity duration-200 pointer-events-none select-none`;
            img.src = url;
            placeholder.classList.remove('opacity-100');
            placeholder.classList.add('opacity-0');
            if (onComplete) onComplete({ status: 'loaded', usedFallback: isFallbackAttempt });
          };
          loader.onerror = () => {
            if (containerEl.dataset.loadToken !== token) return;
            if (allowFallback && fallbackSrc && fallbackSrc !== url) {
              attempt(fallbackSrc, false, true);
            } else {
              img.removeAttribute('src');
              img.classList.remove('opacity-100');
              img.classList.add('opacity-0');
              placeholder.classList.remove('opacity-0');
              placeholder.classList.add('opacity-100');
              if (onComplete) onComplete({ status: 'placeholder', usedFallback: isFallbackAttempt });
            }
          };
          loader.src = url;
        };

        attempt(primarySrc, true, false);
      }

      /* ======================== PAGE SWITCHER ======================== */
      function showPage(pageId) {
        currentPage = pageId;

        document.querySelectorAll('.archive-page').forEach((el) => {
          el.classList.add('hidden');
          el.classList.remove('view-active');
        });

        const target = document.getElementById(`page-${pageId}`);
        if (target) {
          target.classList.remove('hidden');
          void target.offsetWidth;
          target.classList.add('view-active');
        }

        const stage = document.getElementById('viewport-stage');
        if (stage) stage.scrollTop = 0;

        document.querySelectorAll('.nav-tab').forEach((btn) => {
          const active = btn.dataset.pageTarget === pageId;
          btn.classList.toggle('bg-gold/15', active);
          btn.classList.toggle('text-goldLight', active);
          btn.classList.toggle('border-gold/50', active);
          btn.classList.toggle('text-ivory/80', !active);
          if (window.innerWidth >= 768) {
            btn.classList.toggle('border-transparent', !active);
          }
        });

        const idx = PAGES.findIndex((p) => p.id === pageId);
        const indexEl = document.getElementById('footer-page-index');
        const labelEl = document.getElementById('footer-page-label');

        if (pageId === 'redacted') {
          if (indexEl) indexEl.textContent = 'XX / 06';
          if (labelEl) labelEl.textContent = '제한 구역';
        } else if (idx !== -1) {
          if (indexEl) indexEl.textContent = `0${idx + 1} / 06`;
          if (labelEl) labelEl.textContent = PAGES[idx].label;
        }
      }

      /* ======================== 1. HOME ======================== */
      function renderHome() {
        loadSlotImage(
          document.getElementById('slot-main_kv'),
          DEFAULT_IMAGES.main_kv,
          '에덴의 잔재 메인 키 비주얼',
          'object-center',
          '',
          '메인 키 비주얼 (1216×832)'
        );
      }

      /* ======================== 2. MAP ======================== */
      function renderMap() {
        loadSlotImage(
          document.getElementById('slot-map_bg'),
          DEFAULT_IMAGES.map_bg,
          '에덴 대륙 지도',
          'object-center',
          '',
          '에덴 대륙 지도 (1216×832)'
        );

        const pinsLayer = document.getElementById('map-pins-layer');
        const detail = document.getElementById('map-detail-panel');
        if (!pinsLayer || !detail) return;

        pinsLayer.innerHTML = REGIONS.map((r) => `
          <button
            type="button"
            data-region-id="${r.id}"
            class="map-pin-btn ${r.id === selectedRegionId ? 'is-active' : ''} absolute focus:outline-none z-20"
            style="left: ${r.x}%; top: ${r.y}%; transform: translate(-50%, -50%);"
            aria-label="${r.name}"
          >
            <div class="map-pin-dot"></div>
            <span class="map-pin-label absolute top-full mt-1.5 left-1/2 -translate-x-1/2 whitespace-nowrap pointer-events-none px-2 py-0.5 rounded bg-obsidian/92 border border-gold/40 font-serif text-[11px] font-bold text-ivory shadow-md">
              ${r.name}
            </span>
          </button>
        `).join('');

        const active = REGIONS.find((r) => r.id === selectedRegionId) || REGIONS[0];
        detail.innerHTML = `
          <div class="flex items-center justify-between gap-2 pb-2 border-b border-gold/20">
            <span class="font-mono text-xs font-bold text-gold">${active.index} / 05</span>
            <span class="font-mono text-[11px] text-warmGray">X: ${active.x}% · Y: ${active.y}%</span>
          </div>
          <div class="space-y-1">
            <h2 class="font-serif text-2xl font-bold text-ivory leading-snug">${active.name}</h2>
            <span class="inline-block font-mono text-[11px] px-2.5 py-0.5 rounded bg-gold/10 border border-gold/30 text-goldLight">${active.faction}</span>
          </div>
          <p class="text-[14.5px] md:text-[15px] leading-[1.72] text-ivory max-w-[60ch]">${active.desc}</p>
          <div class="flex flex-wrap gap-1.5 pt-1">
            ${active.tags.map((t) => `<span class="text-xs px-2.5 py-1 rounded-md bg-panelSoft border border-gold/20 text-warmGray">${t}</span>`).join('')}
          </div>
          <div class="pt-3 border-t border-gold/15 space-y-2">
            <span class="font-mono text-[11px] text-warmGray block">지역 빠른 전환</span>
            <div class="flex flex-wrap gap-1.5">
              ${REGIONS.map((r) => `
                <button
                  type="button"
                  data-region-pill="${r.id}"
                  class="px-2.5 py-1 rounded-lg text-xs font-medium border transition-colors ${
                    r.id === selectedRegionId
                      ? 'bg-gold/15 border-goldLight text-goldLight'
                      : 'bg-panelSoft border-gold/20 text-ivory/80 hover:border-gold/50'
                  }"
                >${r.index} ${r.name.split(' ')[0]}</button>
              `).join('')}
            </div>
          </div>
        `;

        pinsLayer.querySelectorAll('[data-region-id]').forEach((btn) => {
          btn.addEventListener('click', () => {
            selectedRegionId = btn.dataset.regionId;
            renderMap();
          });
        });
        detail.querySelectorAll('[data-region-pill]').forEach((btn) => {
          btn.addEventListener('click', () => {
            selectedRegionId = btn.dataset.regionPill;
            renderMap();
          });
        });
      }

      /* ======================== 3. CHRONICLE (4 ERAS) ======================== */
      function initChronicleThumbs() {
        const strip = document.getElementById('chronicle-thumb-strip');
        if (!strip) return;

        strip.innerHTML = ERAS.map((era, idx) => `
          <button
            type="button"
            data-era-thumb="${idx}"
            class="rounded-xl overflow-hidden text-left border transition-colors bg-panel ${
              idx === activeEraIdx ? 'border-goldLight ring-1 ring-gold/50' : 'border-gold/20 hover:border-gold/55 opacity-80 hover:opacity-100'
            }"
          >
            <div id="slot-thumb_${era.key}" class="relative w-full h-14 overflow-hidden bg-panelSoft"></div>
            <div class="px-2.5 py-1.5 flex items-center gap-1.5">
              <span class="font-mono text-[11px] font-bold text-gold shrink-0">${era.num}</span>
              <span class="font-serif text-[11px] text-ivory truncate">${era.period}</span>
            </div>
          </button>
        `).join('');

        ERAS.forEach((era) => {
          loadSlotImage(
            document.getElementById(`slot-thumb_${era.key}`),
            DEFAULT_IMAGES[era.key],
            era.title,
            'object-center',
            '',
            era.num,
            { placeholderSub: era.period }
          );
        });

        strip.querySelectorAll('[data-era-thumb]').forEach((btn) => {
          btn.addEventListener('click', () => switchEra(Number(btn.dataset.eraThumb)));
        });
      }

      function switchEra(idx) {
        activeEraIdx = ((idx % ERAS.length) + ERAS.length) % ERAS.length;
        renderChronicle();
      }

      function renderChronicle() {
        const topTabs = document.getElementById('chronicle-top-tabs');
        const detail = document.getElementById('chronicle-detail-panel');
        const strip = document.getElementById('chronicle-thumb-strip');
        if (!topTabs || !detail) return;

        const era = ERAS[activeEraIdx];

        topTabs.innerHTML = ERAS.map((item, idx) => {
          const active = idx === activeEraIdx;
          return `
            <button
              type="button"
              data-era-tab="${idx}"
              class="px-3 py-2 rounded-xl border text-left transition-colors ${
                active
                  ? 'bg-gold/15 border-goldLight text-goldLight'
                  : 'bg-panel border-gold/20 text-ivory/85 hover:border-gold/50'
              }"
            >
              <span class="font-mono text-[11px] font-bold ${active ? 'text-goldLight' : 'text-gold'} block">${item.num} · ${item.period}</span>
              <span class="font-serif text-xs sm:text-sm font-bold truncate block mt-0.5">${item.shortTitle}</span>
            </button>
          `;
        }).join('');

        loadSlotImage(
          document.getElementById('slot-era_active'),
          DEFAULT_IMAGES[era.key],
          era.title,
          'object-center',
          '',
          `${era.num} · ${era.period}`
        );

        detail.innerHTML = `
          <div class="flex items-center justify-between gap-2 pb-2.5 border-b border-gold/20">
            <div class="flex items-center gap-2">
              <span class="font-mono text-xs font-bold px-2.5 py-0.5 rounded bg-gold/10 border border-gold/35 text-goldLight">${era.num} / 04</span>
              <span class="font-mono text-xs text-warmGray">${era.period}</span>
            </div>
            <div class="flex items-center gap-1.5">
              <button type="button" id="btn-era-prev" class="px-2.5 py-1 rounded-lg border border-gold/30 bg-panelSoft hover:border-goldLight text-xs text-ivory transition-colors">이전 시대</button>
              <button type="button" id="btn-era-next" class="px-2.5 py-1 rounded-lg border border-gold/30 bg-panelSoft hover:border-goldLight text-xs text-ivory transition-colors">다음 시대</button>
            </div>
          </div>
          <h2 class="font-serif text-2xl sm:text-[26px] font-bold text-ivory leading-snug">${era.title}</h2>
          <div class="w-12 h-px bg-gold/60"></div>
          <p class="text-[15px] leading-[1.72] text-ivory max-w-[60ch]">${era.desc}</p>
          <div class="flex flex-wrap gap-1.5 pt-1">
            ${era.highlights.map((h) => `<span class="text-xs px-2.5 py-1 rounded-md bg-panelSoft border border-gold/25 text-goldLight">${h}</span>`).join('')}
          </div>
        `;

        if (strip) {
          strip.querySelectorAll('[data-era-thumb]').forEach((btn) => {
            const active = Number(btn.dataset.eraThumb) === activeEraIdx;
            btn.classList.toggle('border-goldLight', active);
            btn.classList.toggle('ring-1', active);
            btn.classList.toggle('ring-gold/50', active);
            btn.classList.toggle('opacity-100', active);
            btn.classList.toggle('border-gold/20', !active);
            btn.classList.toggle('opacity-80', !active);
          });
        }

        topTabs.querySelectorAll('[data-era-tab]').forEach((btn) => {
          btn.addEventListener('click', () => switchEra(Number(btn.dataset.eraTab)));
        });
        document.getElementById('btn-era-prev')?.addEventListener('click', () => switchEra(activeEraIdx - 1));
        document.getElementById('btn-era-next')?.addEventListener('click', () => switchEra(activeEraIdx + 1));
      }

      /* ======================== 4. FACTIONS (SIMULATOR SPLIT UI) ======================== */
      function renderFactions() {
        const topTabs = document.getElementById('factions-top-tabs');
        const detail = document.getElementById('factions-detail-panel');
        if (!topTabs || !detail) return;

        const fac = FACTIONS[activeFactionIdx];

        topTabs.innerHTML = FACTIONS.map((item, idx) => {
          const active = idx === activeFactionIdx;
          return `
            <button
              type="button"
              data-fac-tab="${idx}"
              class="px-3 py-2 rounded-xl border text-left transition-colors ${
                active
                  ? (item.isCrimson ? 'bg-crimson/20 border-crimsonLight text-red-200' : 'bg-gold/15 border-goldLight text-goldLight')
                  : 'bg-panel border-gold/20 text-ivory/85 hover:border-gold/50'
              }"
            >
              <span class="font-mono text-[11px] font-bold ${item.isCrimson ? 'text-crimsonLight' : 'text-gold'} block">${item.num} · ${item.classification}</span>
              <span class="font-serif text-xs sm:text-sm font-bold truncate block mt-0.5">${item.name}</span>
            </button>
          `;
        }).join('');

        loadSlotImage(
          document.getElementById('slot-fac_active'),
          DEFAULT_IMAGES[fac.key],
          `${fac.name} 문장`,
          'object-center',
          '',
          `${fac.name} 문장`,
          { isCrimson: fac.isCrimson }
        );

        const accentBorder = fac.isCrimson ? 'border-l-crimsonLight' : 'border-l-gold';
        const chipCls = fac.isCrimson
          ? 'bg-crimson/15 border-crimson/45 text-red-200'
          : 'bg-gold/10 border-gold/35 text-goldLight';

        detail.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-gold/20">
            <div class="flex items-center gap-2">
              <span class="font-mono text-xs font-bold px-2.5 py-0.5 rounded border ${chipCls}">${fac.num} / 04</span>
              <span class="font-mono text-xs text-warmGray">${fac.classification}</span>
            </div>
            <span class="font-cinzel text-[11px] text-warmGray uppercase tracking-wider">${fac.en}</span>
          </div>

          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-ivory">${fac.name}</h2>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs">
            <div class="p-2.5 rounded-lg bg-panelSoft border border-gold/20">
              <span class="text-warmGray block text-[11px]">주요 거점</span>
              <span class="text-ivory font-medium">${fac.territory}</span>
            </div>
            <div class="p-2.5 rounded-lg bg-panelSoft border border-gold/20">
              <span class="text-warmGray block text-[11px]">핵심 기조</span>
              <span class="${fac.isCrimson ? 'text-red-200' : 'text-goldLight'} font-medium">${fac.stance}</span>
            </div>
          </div>

          <div class="rounded-xl bg-panelSoft border border-gold/20 border-l-2 ${accentBorder} p-3.5">
            <p class="font-serif text-[14.5px] md:text-[15px] text-ivory italic leading-[1.68]">"${fac.motto}"</p>
          </div>

          <p class="text-[14.5px] md:text-[15px] leading-[1.72] text-ivory max-w-[60ch]">${fac.desc}</p>

          <div class="flex flex-wrap gap-1.5">
            ${fac.traits.map((t) => `<span class="text-xs px-2.5 py-1 rounded-md bg-panelSoft border border-gold/25 text-warmGray">${t}</span>`).join('')}
          </div>

          <div class="pt-3 border-t border-gold/15 flex items-center gap-2">
            <button type="button" id="btn-fac-prev" class="px-3.5 py-1.5 rounded-lg border border-gold/30 bg-panelSoft hover:border-goldLight text-xs text-ivory transition-colors">← 이전 세력</button>
            <button type="button" id="btn-fac-next" class="px-3.5 py-1.5 rounded-lg border border-gold/30 bg-panelSoft hover:border-goldLight text-xs text-ivory transition-colors">다음 세력 →</button>
          </div>
        `;

        topTabs.querySelectorAll('[data-fac-tab]').forEach((btn) => {
          btn.addEventListener('click', () => {
            activeFactionIdx = Number(btn.dataset.facTab);
            renderFactions();
          });
        });
        document.getElementById('btn-fac-prev')?.addEventListener('click', () => {
          activeFactionIdx = (activeFactionIdx - 1 + FACTIONS.length) % FACTIONS.length;
          renderFactions();
        });
        document.getElementById('btn-fac-next')?.addEventListener('click', () => {
          activeFactionIdx = (activeFactionIdx + 1) % FACTIONS.length;
          renderFactions();
        });
      }

      /* ======================== 5. HEROINES (SIMULATOR SPLIT UI) ======================== */
      function renderHeroines() {
        const topTabs = document.getElementById('heroines-top-tabs');
        const detail = document.getElementById('heroines-detail-panel');
        if (!topTabs || !detail) return;

        const h = HEROINES[activeHeroineIdx];

        topTabs.innerHTML = HEROINES.map((item, idx) => {
          const active = idx === activeHeroineIdx;
          return `
            <button
              type="button"
              data-hero-tab="${idx}"
              class="px-3 py-2 rounded-xl border text-left transition-colors ${
                active
                  ? 'bg-gold/15 border-goldLight text-goldLight'
                  : 'bg-panel border-gold/20 text-ivory/85 hover:border-gold/50'
              }"
            >
              <span class="font-mono text-[11px] font-bold text-gold block">${item.num} · ${item.affiliation}</span>
              <span class="font-serif text-xs sm:text-sm font-bold truncate block mt-0.5">${item.name}</span>
            </button>
          `;
        }).join('');

        loadSlotImage(
          document.getElementById('slot-hero_active'),
          DEFAULT_IMAGES[h.key],
          h.name,
          'object-[50%_20%]',
          '',
          `${h.name} (832×1216)`
        );

        detail.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-gold/20">
            <div class="flex items-center gap-2">
              <span class="font-mono text-xs font-bold px-2.5 py-0.5 rounded bg-gold/10 border border-gold/35 text-goldLight">${h.num} / 04</span>
              <span class="font-mono text-xs text-warmGray">${h.affiliation}</span>
            </div>
            <span class="text-xs text-warmGray">${h.role}</span>
          </div>

          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-ivory">${h.name}</h2>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs">
            <div class="p-2.5 rounded-lg bg-panelSoft border border-gold/20">
              <span class="text-warmGray block text-[11px]">소속 세력</span>
              <span class="text-ivory font-medium">${h.affiliation}</span>
            </div>
            <div class="p-2.5 rounded-lg bg-panelSoft border border-gold/20">
              <span class="text-warmGray block text-[11px]">주요 거점</span>
              <span class="text-ivory font-medium">${h.hub}</span>
            </div>
            <div class="p-2.5 rounded-lg bg-panelSoft border border-gold/20">
              <span class="text-warmGray block text-[11px]">성향 키워드</span>
              <span class="text-goldLight font-medium">${h.keywords}</span>
            </div>
            <div class="p-2.5 rounded-lg bg-panelSoft border border-gold/20">
              <span class="text-warmGray block text-[11px]">서사 위치</span>
              <span class="text-ivory font-medium">${h.narrativePos}</span>
            </div>
          </div>

          <div class="rounded-xl bg-panelSoft border border-gold/20 border-l-2 border-l-gold p-3.5">
            <p class="font-serif text-[14.5px] md:text-[15px] text-ivory italic leading-[1.68]">"${h.quote}"</p>
          </div>

          <p class="text-[14.5px] md:text-[15px] leading-[1.72] text-ivory max-w-[60ch]">${h.bio}</p>

          <div class="pt-3 border-t border-gold/15 flex flex-wrap items-center gap-2">
            <button type="button" id="btn-hero-prev" class="px-3.5 py-2 rounded-lg border border-gold/30 bg-panelSoft hover:border-goldLight text-xs text-ivory transition-colors">← 이전 히로인</button>
            <button type="button" id="btn-hero-next" class="px-3.5 py-2 rounded-lg border border-gold/30 bg-panelSoft hover:border-goldLight text-xs text-ivory transition-colors">다음 히로인 →</button>
            <button type="button" id="btn-hero-to-sim" class="sm:ml-auto px-4 py-2 rounded-lg bg-gold hover:bg-goldLight text-obsidian font-serif text-xs font-bold transition-colors">
              호감도 시뮬레이터에서 대화하기 →
            </button>
          </div>
        `;

        topTabs.querySelectorAll('[data-hero-tab]').forEach((btn) => {
          btn.addEventListener('click', () => {
            activeHeroineIdx = Number(btn.dataset.heroTab);
            renderHeroines();
          });
        });
        document.getElementById('btn-hero-prev')?.addEventListener('click', () => {
          activeHeroineIdx = (activeHeroineIdx - 1 + HEROINES.length) % HEROINES.length;
          renderHeroines();
        });
        document.getElementById('btn-hero-next')?.addEventListener('click', () => {
          activeHeroineIdx = (activeHeroineIdx + 1) % HEROINES.length;
          renderHeroines();
        });
        document.getElementById('btn-hero-to-sim')?.addEventListener('click', () => {
          simHeroIdx = activeHeroineIdx;
          renderSim();
          showPage('sim');
        });
      }

      /* ======================== 6. SIMULATOR ======================== */
      function getSimRank(score) {
        if (score < 35) return { label: '경계', cls: 'border-crimson/70 bg-crimson/20 text-red-200', bar: '#9e2a2b' };
        if (score < 60) return { label: '중립', cls: 'border-gold/30 bg-panel text-ivory', bar: '#b8b2a6' };
        if (score < 85) return { label: '우호', cls: 'border-gold/60 bg-gold/15 text-goldLight', bar: '#d4af37' };
        return { label: '신뢰', cls: 'border-goldLight bg-gold text-obsidian', bar: '#e6c665' };
      }

      function renderSim() {
        const topTabs = document.getElementById('sim-top-tabs');
        const choicesEl = document.getElementById('sim-choices');
        if (!topTabs || !choicesEl) return;

        topTabs.innerHTML = HEROINES.map((item, idx) => {
          const active = idx === simHeroIdx;
          return `
            <button
              type="button"
              data-sim-tab="${idx}"
              class="px-3 py-2 rounded-xl border text-left transition-colors ${
                active
                  ? 'bg-gold/15 border-goldLight text-goldLight'
                  : 'bg-panel border-gold/20 text-ivory/85 hover:border-gold/50'
              }"
            >
              <span class="font-mono text-[11px] font-bold text-gold block">${item.num} · ${item.affiliation}</span>
              <span class="font-serif text-xs sm:text-sm font-bold truncate block mt-0.5">${item.name}</span>
            </button>
          `;
        }).join('');

        const h = HEROINES[simHeroIdx];
        const score = simScores[simHeroIdx];
        const rank = getSimRank(score);
        const choiceIdx = simActiveChoice[simHeroIdx];
        const choice = choiceIdx >= 0 ? h.choices[choiceIdx] : null;

        document.getElementById('sim-hero-affil').textContent = `${h.affiliation} · ${h.hub}`;
        document.getElementById('sim-hero-name').textContent = h.name;
        document.getElementById('sim-state-badge').textContent = choice ? choice.tone : '기본 대기';
        document.getElementById('sim-score-text').textContent = `${score} / 100`;

        const rankBadge = document.getElementById('sim-rank-badge');
        rankBadge.textContent = rank.label;
        rankBadge.className = `font-mono text-[11px] font-bold px-2 py-0.5 rounded border ${rank.cls}`;

        const bar = document.getElementById('sim-score-bar');
        bar.style.width = `${Math.max(0, Math.min(100, score))}%`;
        bar.style.backgroundColor = rank.bar;

        document.getElementById('sim-action-text').textContent = `* ${choice ? choice.action : h.greetingAction}`;
        document.getElementById('sim-dialogue-text').textContent = `"${choice ? choice.line : h.greetingLine}"`;
        document.getElementById('sim-status-line').textContent = simStatusMsg[simHeroIdx] || '선택지를 눌러 반응을 확인하세요. (각 선택지 최초 1회 호감도 반영)';

        const fallbackNote = document.getElementById('sim-fallback-note');
        if (fallbackNote) fallbackNote.classList.add('hidden');

        const primaryKey = choice ? `react_${h.id}_${choiceIdx}` : h.key;
        const primarySrc = DEFAULT_IMAGES[primaryKey];
        const fallbackSrc = choice ? DEFAULT_IMAGES[h.key] : '';

        loadSlotImage(
          document.getElementById('slot-sim_portrait'),
          primarySrc,
          choice ? `${h.name} ${choice.tone}` : h.name,
          'object-[50%_20%]',
          fallbackSrc,
          choice ? `${h.name} (${choice.tone})` : h.name,
          {
            onComplete: (res) => {
              if (!fallbackNote) return;
              if (choice && res.usedFallback && res.status === 'loaded') {
                fallbackNote.textContent = '반응 이미지가 없어 기본 프로필 이미지로 표시 중입니다.';
                fallbackNote.classList.remove('hidden');
              } else {
                fallbackNote.classList.add('hidden');
              }
            }
          }
        );

        choicesEl.innerHTML = h.choices.map((c, idx) => {
          const isRecorded = simRecorded[simHeroIdx][idx];
          const isCurrent = choiceIdx === idx;
          const deltaStr = c.delta >= 0 ? `+${c.delta}` : `${c.delta}`;
          const deltaColor = c.delta >= 0 ? 'text-goldLight' : 'text-crimsonLight';
          return `
            <button
              type="button"
              data-sim-choice="${idx}"
              class="w-full p-3 rounded-xl border text-left transition-colors ${
                isCurrent
                  ? 'bg-gold/15 border-goldLight text-ivory'
                  : 'bg-panelSoft hover:bg-gold/10 border-gold/25 text-ivory/90'
              }"
            >
              <div class="flex items-center justify-between gap-2 mb-1">
                <span class="font-mono text-[11px] font-bold text-gold">${c.tone}</span>
                <div class="flex items-center gap-1.5">
                  ${isRecorded
                    ? '<span class="font-mono text-[11px] px-1.5 py-0.5 rounded bg-obsidian border border-gold/30 text-warmGray">기록됨</span>'
                    : `<span class="font-mono text-[11px] font-bold ${deltaColor}">${deltaStr}</span>`
                  }
                </div>
              </div>
              <span class="text-sm font-medium block leading-snug">${c.label}</span>
            </button>
          `;
        }).join('');

        topTabs.querySelectorAll('[data-sim-tab]').forEach((btn) => {
          btn.addEventListener('click', () => {
            simHeroIdx = Number(btn.dataset.simTab);
            renderSim();
          });
        });

        choicesEl.querySelectorAll('[data-sim-choice]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const cIdx = Number(btn.dataset.simChoice);
            const selected = h.choices[cIdx];
            simActiveChoice[simHeroIdx] = cIdx;

            if (!simRecorded[simHeroIdx][cIdx]) {
              simRecorded[simHeroIdx][cIdx] = true;
              simScores[simHeroIdx] = Math.max(0, Math.min(100, simScores[simHeroIdx] + selected.delta));
              const sign = selected.delta >= 0 ? `+${selected.delta}` : `${selected.delta}`;
              simStatusMsg[simHeroIdx] = `호감도 ${sign} 반영되었습니다. (${selected.tone})`;
            } else {
              simStatusMsg[simHeroIdx] = '이미 기록된 선택지입니다. 반응 이미지와 대사만 다시 표시합니다.';
            }
            renderSim();
          });
        });
      }

      /* ======================== 7. REDACTED ======================== */
      function renderRedacted() {
        loadSlotImage(
          document.getElementById('slot-npc_rachel'),
          DEFAULT_IMAGES.npc_rachel,
          '레이첼 폰 크림슨',
          'object-[50%_20%]',
          '',
          '레이첼 폰 크림슨',
          { isCrimson: true }
        );
        loadSlotImage(
          document.getElementById('slot-rachel_modal'),
          DEFAULT_IMAGES.npc_rachel,
          '레이첼 폰 크림슨',
          'object-[50%_20%]',
          '',
          '레이첼 폰 크림슨',
          { isCrimson: true }
        );

        ['npc_02', 'npc_03', 'npc_04'].forEach((key) => {
          loadSlotImage(
            document.getElementById(`slot-${key}`),
            DEFAULT_IMAGES[key],
            'NOT FOUND',
            'object-[50%_20%]',
            '',
            'NOT FOUND',
            { isCrimson: true, placeholderSub: '해당 인물을 찾을 수 없습니다.' }
          );
        });
      }

      /* ======================== EVENTS ======================== */
      function bindEvents() {
        // Primary SPA nav links
        document.querySelectorAll('[data-page-target]').forEach((btn) => {
          btn.addEventListener('click', () => showPage(btn.dataset.pageTarget));
        });

        // Bottom Prev / Next page controls
        document.getElementById('btn-prev-page')?.addEventListener('click', () => {
          const idx = PAGES.findIndex((p) => p.id === currentPage);
          const prevIdx = idx === -1 ? 0 : (idx - 1 + PAGES.length) % PAGES.length;
          showPage(PAGES[prevIdx].id);
        });
        document.getElementById('btn-next-page')?.addEventListener('click', () => {
          const idx = PAGES.findIndex((p) => p.id === currentPage);
          const nextIdx = idx === -1 ? 0 : (idx + 1) % PAGES.length;
          showPage(PAGES[nextIdx].id);
        });

        // Simulator Reset
        document.getElementById('btn-sim-reset')?.addEventListener('click', () => {
          simScores = [50, 50, 50, 50];
          simActiveChoice = [-1, -1, -1, -1];
          simRecorded = [
            [false, false, false],
            [false, false, false],
            [false, false, false],
            [false, false, false]
          ];
          simStatusMsg = ['', '', '', ''];
          renderSim();
        });

        // Modals
        const rachelModal = document.getElementById('rachel-modal');
        const missingModal = document.getElementById('missing-modal');
        const closeModals = () => {
          rachelModal?.classList.add('hidden');
          missingModal?.classList.add('hidden');
        };

        const openRachel = () => rachelModal?.classList.remove('hidden');
        const rachelCard = document.getElementById('card-npc_rachel');
        rachelCard?.addEventListener('click', openRachel);
        rachelCard?.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            openRachel();
          }
        });
        document.getElementById('btn-close-rachel')?.addEventListener('click', closeModals);
        rachelModal?.addEventListener('click', (e) => {
          if (e.target === rachelModal) closeModals();
        });

        document.querySelectorAll('[data-missing-key]').forEach((card) => {
          const openMissing = () => {
            const key = card.dataset.missingKey;
            loadSlotImage(
              document.getElementById('slot-missing_modal'),
              DEFAULT_IMAGES[key],
              'NOT FOUND',
              'object-[50%_20%]',
              '',
              'NOT FOUND',
              { isCrimson: true, placeholderSub: '해당 인물을 찾을 수 없습니다.' }
            );
            missingModal?.classList.remove('hidden');
          };
          card.addEventListener('click', openMissing);
          card.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              openMissing();
            }
          });
        });
        document.getElementById('btn-close-missing')?.addEventListener('click', closeModals);
        missingModal?.addEventListener('click', (e) => {
          if (e.target === missingModal) closeModals();
        });

        // Keyboard navigation (ArrowLeft / ArrowRight + Escape for modals)
        document.addEventListener('keydown', (e) => {
          if (e.key === 'Escape') {
            closeModals();
            return;
          }
          if (!rachelModal?.classList.contains('hidden') || !missingModal?.classList.contains('hidden')) return;
          const tag = document.activeElement?.tagName;
          if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return;
          if (currentPage === 'redacted') return;
          const idx = PAGES.findIndex((p) => p.id === currentPage);
          if (idx === -1) return;
          if (e.key === 'ArrowLeft') showPage(PAGES[(idx - 1 + PAGES.length) % PAGES.length].id);
          if (e.key === 'ArrowRight') showPage(PAGES[(idx + 1) % PAGES.length].id);
        });

        // SIGNAL UNSTABLE strip (5s hover OR immediate click)
        const signalBtn = document.getElementById('btn-signal-unstable');
        const signalBar = document.getElementById('signal-progress-bar');
        const signalLabel = document.getElementById('signal-timer-label');

        const resetSignal = () => {
          if (signalHoverTimer) {
            clearInterval(signalHoverTimer);
            signalHoverTimer = null;
          }
          if (signalBar) signalBar.style.width = '0%';
          if (signalLabel) signalLabel.textContent = '호버 5초 · 클릭 즉시 이동';
        };

        if (signalBtn) {
          signalBtn.addEventListener('click', () => {
            resetSignal();
            showPage('redacted');
          });
          signalBtn.addEventListener('mouseenter', () => {
            if (signalHoverTimer) return;
            const start = Date.now();
            const duration = 5000;
            signalHoverTimer = setInterval(() => {
              const elapsed = Date.now() - start;
              const pct = Math.min(100, (elapsed / duration) * 100);
              const remain = Math.max(0, Math.ceil((duration - elapsed) / 1000));
              if (signalBar) signalBar.style.width = `${pct}%`;
              if (signalLabel) signalLabel.textContent = `제한 구역 접속 중... ${remain}초`;
              if (elapsed >= duration) {
                resetSignal();
                showPage('redacted');
              }
            }, 60);
          });
          signalBtn.addEventListener('mouseleave', resetSignal);
        }
      }

      /* ======================== INIT ======================== */
      window.addEventListener('DOMContentLoaded', () => {
        renderHome();
        renderMap();
        initChronicleThumbs();
        renderChronicle();
        renderFactions();
        renderHeroines();
        renderSim();
        renderRedacted();
        bindEvents();
        showPage('home');
      });
    })();
  </script>
</body>
</html>
