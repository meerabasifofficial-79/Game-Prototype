<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Little World – 3-Age Psychology Mobile Game Prototype</title>

  <!-- Google Fonts for All 3 Distinct Age-Group GUIs -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;700;800&family=Fredoka:wght@500;600;700&family=Inter:wght@500;600;700;800&family=JetBrains+Mono:wght@600;700&family=Nunito:wght@600;700;800;900&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* ============================================================
       BASE STUDIO & 3-AGE PSYCHOLOGY THEME SYSTEM
       ============================================================ */
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: 'Inter', sans-serif;
      background:
        radial-gradient(circle at 10% 15%, rgba(186, 230, 253, 0.75) 0%, transparent 40%),
        radial-gradient(circle at 90% 20%, rgba(221, 214, 254, 0.65) 0%, transparent 42%),
        radial-gradient(circle at 50% 95%, rgba(167, 243, 208, 0.6) 0%, transparent 45%),
        linear-gradient(135deg, #F1F5F9 0%, #E2E8F0 100%);
      user-select: none;
      overflow-x: hidden;
      transition: background 0.45s ease;
    }

    body[data-studio-age="architects"] {
      background:
        radial-gradient(circle at 12% 18%, rgba(6, 182, 212, 0.22) 0%, transparent 42%),
        radial-gradient(circle at 88% 22%, rgba(168, 85, 247, 0.22) 0%, transparent 45%),
        linear-gradient(135deg, #0B1120 0%, #111827 55%, #090E1A 100%);
    }

    /* Typography Utility Classes per Age Group */
    .font-sprouts { font-family: 'Fredoka', sans-serif; }
    .font-builders-head { font-family: 'Baloo 2', sans-serif; }
    .font-builders-body { font-family: 'Nunito', sans-serif; }
    .font-arch-head { font-family: 'Space Grotesk', sans-serif; }
    .font-arch-body { font-family: 'Inter', sans-serif; }
    .font-arch-mono { font-family: 'JetBrains Mono', monospace; }

    /* ============================================================
       SMARTPHONE FRAME & EXPANDED MODE
       ============================================================ */
    .phone-frame {
      position: relative;
      width: 392px;
      max-width: 95vw;
      height: 800px;
      max-height: calc(100vh - 96px);
      min-height: 610px;
      background: linear-gradient(145deg, #1E293B 0%, #0F172A 60%, #334155 100%);
      border-radius: 52px;
      padding: 12px;
      box-shadow:
        0 30px 70px rgba(15, 23, 42, 0.34),
        0 10px 25px rgba(15, 23, 42, 0.2),
        inset 0 0 0 2px rgba(255, 255, 255, 0.18),
        inset 0 0 0 4px #020617;
      display: flex;
      flex-direction: column;
      transition: all 0.35s cubic-bezier(0.22, 1, 0.36, 1);
      flex-shrink: 0;
    }
    .phone-frame::before {
      content: '';
      position: absolute; left: -4px; top: 132px; width: 4px; height: 42px;
      background: #334155; border-radius: 4px 0 0 4px;
      box-shadow: 0 54px 0 #334155, 0 102px 0 #334155;
    }
    .phone-frame::after {
      content: '';
      position: absolute; right: -4px; top: 175px; width: 4px; height: 66px;
      background: #334155; border-radius: 0 4px 4px 0;
    }

    .phone-screen {
      position: relative;
      flex: 1;
      width: 100%;
      height: 100%;
      border-radius: 40px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: background 0.35s ease, color 0.35s ease;
    }

    body.expanded-mode .phone-frame {
      width: 540px;
      max-width: 98vw;
      height: calc(100vh - 82px);
      max-height: calc(100vh - 82px);
      border-radius: 26px;
      padding: 6px;
    }
    body.expanded-mode .phone-screen { border-radius: 20px; }
    body.expanded-mode .phone-frame::before,
    body.expanded-mode .phone-frame::after { display: none; }

    @media (max-width: 440px) {
      .phone-frame {
        width: 100vw; max-width: 100vw; height: calc(100vh - 110px);
        max-height: calc(100vh - 110px); border-radius: 0; padding: 0; box-shadow: none;
      }
      .phone-frame::before, .phone-frame::after, .phone-status-bar, .phone-home-bar { display: none; }
      .phone-screen { border-radius: 0; }
    }

    /* ============================================================
       AGE-SPECIFIC BUTTON STYLES (DISTINCT TACTILE PSYCHOLOGY)
       ============================================================ */
    /* 1-5 yrs: Pillowy, ultra-rounded, soft pastel 3D cushion */
    .btn-sprouts {
      font-family: 'Fredoka', sans-serif;
      border-radius: 26px;
      border: 4px solid #FFFFFF;
      box-shadow: 0 7px 0 rgba(0, 0, 0, 0.14), 0 10px 20px rgba(0, 0, 0, 0.08);
      transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.14s ease;
    }
    .btn-sprouts:active {
      transform: translateY(4px) scale(0.97);
      box-shadow: 0 2px 0 rgba(0, 0, 0, 0.14);
    }

    /* 5-10 yrs: Bold comic/adventure game outline + chunky 0 5px 0 shadow */
    .btn-builders {
      font-family: 'Baloo 2', sans-serif;
      border-radius: 18px;
      border: 2.5px solid #1E293B;
      box-shadow: 0 5px 0 #1E293B;
      transition: transform 0.12s ease, box-shadow 0.12s ease;
    }
    .btn-builders:hover { transform: translateY(-1px); }
    .btn-builders:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #1E293B;
    }
    .card-builders {
      border: 2.5px solid #1E293B;
      box-shadow: 0 4px 0 #1E293B;
    }

    /* 10-15 yrs: Sleek glassmorphism + thin neon glow border */
    .btn-architects {
      font-family: 'Space Grotesk', sans-serif;
      border-radius: 14px;
      border: 1px solid rgba(6, 182, 212, 0.55);
      box-shadow: 0 0 18px rgba(6, 182, 212, 0.22), inset 0 1px 0 rgba(255, 255, 255, 0.14);
      transition: all 0.18s ease;
    }
    .btn-architects:hover {
      border-color: rgba(6, 182, 212, 0.95);
      box-shadow: 0 0 24px rgba(6, 182, 212, 0.42);
      transform: translateY(-1px);
    }
    .btn-architects:active { transform: scale(0.98); }

    .glass-arch {
      background: rgba(17, 24, 39, 0.78);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(148, 163, 184, 0.22);
    }

    /* Futuristic Cyber Grid for 10-15 Metropolis */
    .cyber-grid-bg {
      background-color: #090E1A;
      background-image:
        linear-gradient(rgba(6, 182, 212, 0.11) 1px, transparent 1px),
        linear-gradient(90deg, rgba(6, 182, 212, 0.11) 1px, transparent 1px),
        radial-gradient(circle at 50% 45%, rgba(168, 85, 247, 0.18) 0%, transparent 65%);
      background-size: 28px 28px, 28px 28px, 100% 100%;
    }

    /* ============================================================
       ANIMATIONS & MICRO-INTERACTIONS
       ============================================================ */
    @keyframes screenFade {
      0% { opacity: 0; transform: translateY(8px) scale(0.99); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }
    .screen-anim { animation: screenFade 0.26s ease-out forwards; }

    @keyframes floatSoft {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float { animation: floatSoft 2.4s ease-in-out infinite; }

    @keyframes cloudDrift {
      0% { transform: translateX(-85px); }
      100% { transform: translateX(440px); }
    }
    .cloud-a { animation: cloudDrift 24s linear infinite; }
    .cloud-b { animation: cloudDrift 34s linear infinite; animation-delay: -14s; }

    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .spin-slow { transform-origin: center; animation: spinSlow 22s linear infinite; }
    .windmill-spin { transform-origin: 60px 44px; animation: spinSlow 4.5s linear infinite; }

    @keyframes pulseGold {
      0%, 100% { box-shadow: 0 0 0 0 rgba(250, 204, 21, 0.85); }
      50% { box-shadow: 0 0 0 11px rgba(250, 204, 21, 0); }
    }
    .glow-gold { animation: pulseGold 1.5s infinite; }

    @keyframes pulseNeon {
      0%, 100% { box-shadow: 0 0 0 0 rgba(6, 182, 212, 0.85), 0 0 14px rgba(6, 182, 212, 0.6); }
      50% { box-shadow: 0 0 0 10px rgba(6, 182, 212, 0), 0 0 22px rgba(168, 85, 247, 0.7); }
    }
    .glow-neon { animation: pulseNeon 1.6s infinite; }

    @keyframes popBuild {
      0% { transform: scale(0.2) translateY(20px); opacity: 0; }
      65% { transform: scale(1.16) translateY(-5px); opacity: 1; }
      100% { transform: scale(1) translateY(0); opacity: 1; }
    }
    .animate-pop-build { animation: popBuild 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) forwards; }

    @keyframes joyBounce {
      0%, 100% { transform: scale(1) translateY(0); }
      35% { transform: scale(1.12, 0.9) translateY(3px); }
      60% { transform: scale(0.95, 1.1) translateY(-10px); }
    }
    .animate-joy-bounce { animation: joyBounce 0.52s ease-in-out; }

    @keyframes softWiggle {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px); }
      50% { transform: translateX(6px); }
      75% { transform: translateX(-3px); }
    }
    .animate-wiggle { animation: softWiggle 0.36s ease-in-out; }

    @keyframes sheetSlide {
      0% { transform: translateY(100%); opacity: 0.5; }
      100% { transform: translateY(0); opacity: 1; }
    }
    .sheet-anim { animation: sheetSlide 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards; }

    .city-plot {
      position: absolute;
      transform: translate(-50%, -50%);
      cursor: pointer;
      transition: transform 0.16s ease;
    }
    .city-plot:active { transform: translate(-50%, -50%) scale(0.93); }

    .app-scroll::-webkit-scrollbar { width: 4px; }
    .app-scroll::-webkit-scrollbar-track { background: transparent; }
    .app-scroll::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.35); border-radius: 10px; }
  </style>
</head>
<body class="flex flex-col min-h-screen" data-studio-age="sprouts">

  <!-- =========================================================
       OUTER PRESENTATION STUDIO TOP CONTROL BAR
       ========================================================= -->
  <header id="studioHeader" class="w-full bg-white/85 backdrop-blur-md border-b border-slate-200/80 shadow-sm px-3 py-2 z-40 transition-colors">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">

      <!-- Prominent 3-Age GUI Switcher -->
      <div class="flex items-center gap-1.5 bg-slate-100 p-1 rounded-2xl border border-slate-200/80" id="ageSwitcherBar">
        <button onclick="switchAgeGroup('sprouts')" data-age-btn="sprouts"
          class="age-switch-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-xs font-extrabold transition flex items-center gap-1.5 whitespace-nowrap">
          <span>🐣</span><span>1–5 yrs: Sprouts</span>
        </button>
        <button onclick="switchAgeGroup('builders')" data-age-btn="builders"
          class="age-switch-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-xs font-extrabold transition flex items-center gap-1.5 whitespace-nowrap">
          <span>🚀</span><span>5–10 yrs: Builders</span>
        </button>
        <button onclick="switchAgeGroup('architects')" data-age-btn="architects"
          class="age-switch-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-xs font-extrabold transition flex items-center gap-1.5 whitespace-nowrap">
          <span>⚡</span><span>10–15 yrs: Architects</span>
        </button>
      </div>

      <!-- Quick Screen Jump Pills -->
      <div class="flex items-center gap-1 overflow-x-auto max-w-full">
        <button onclick="jumpScreen('splash')" data-jump="splash" class="jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600 hover:bg-sky-100 transition whitespace-nowrap">Splash</button>
        <button onclick="jumpScreen('city')" data-jump="city" class="jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600 hover:bg-sky-100 transition whitespace-nowrap">City Map</button>
        <button onclick="jumpScreen('missions')" data-jump="missions" class="jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600 hover:bg-sky-100 transition whitespace-nowrap">Missions</button>
        <button onclick="jumpScreen('awards')" data-jump="awards" class="jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600 hover:bg-sky-100 transition whitespace-nowrap">Awards</button>
        <button onclick="jumpScreen('parent')" data-jump="parent" class="jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-indigo-50 text-indigo-700 hover:bg-indigo-100 transition whitespace-nowrap">🔒 Parent Gate</button>
      </div>

      <!-- Studio Utility Toggles -->
      <div class="flex items-center gap-1.5">
        <button onclick="toggleSound()" class="sound-btn px-2.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition" title="Toggle Sound">🔊</button>
        <button onclick="toggleExpandedView()" id="expandBtn" class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-white transition flex items-center gap-1">
          <span>🖥️</span><span class="hidden sm:inline" id="expandBtnText">Expand</span>
        </button>
        <button onclick="togglePsychologyPanel()" id="psychToggleBtn" class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-700 text-white transition flex items-center gap-1">
          <span>🧠</span><span class="hidden sm:inline">UI Psychology</span>
        </button>
      </div>

    </div>
  </header>

  <!-- =========================================================
       MAIN STUDIO STAGE: SMARTPHONE FRAME + PSYCHOLOGY PANEL
       ========================================================= -->
  <main class="flex-1 flex flex-col lg:flex-row items-center lg:items-start justify-center gap-6 p-3 sm:p-5 max-w-7xl mx-auto w-full">

    <!-- SMARTPHONE DEVICE FRAME -->
    <div class="phone-frame" id="phoneFrame">
      <div class="phone-screen" id="phoneScreen" data-age="sprouts">

        <!-- Bounded Particle Confetti Canvas -->
        <canvas id="confettiCanvas" class="absolute inset-0 pointer-events-none z-50"></canvas>

        <!-- Realistic Status Bar + Dynamic Island -->
        <div id="phoneStatusBar" class="phone-status-bar relative z-30 h-9 px-6 flex items-center justify-between text-[11px] font-bold shrink-0 select-none">
          <span>9:41</span>
          <div class="w-24 h-5 bg-slate-950 rounded-full flex items-center justify-end pr-2 shadow-inner">
            <div class="w-2.5 h-2.5 rounded-full bg-slate-800 border border-slate-700"></div>
          </div>
          <div class="flex items-center gap-1.5"><span>📶</span><span>🔋</span></div>
        </div>

        <!-- DYNAMIC APP VIEWPORT (Transforms 100% per Age Group) -->
        <div id="appViewport" class="flex-1 flex flex-col overflow-hidden relative"></div>

        <!-- OVERLAY 1: BUILD LANDMARK BOTTOM SHEET -->
        <div id="buildSheetOverlay" class="hidden absolute inset-0 z-40 bg-slate-950/55 backdrop-blur-[2px] flex flex-col justify-end">
          <div id="buildSheetCard" class="sheet-anim rounded-t-[32px] p-5 pb-6 shadow-2xl text-center"></div>
        </div>

        <!-- OVERLAY 2: PLAYABLE MISSION SCREEN -->
        <div id="missionPlayOverlay" class="hidden absolute inset-0 z-40 flex flex-col screen-anim"></div>

        <!-- OVERLAY 3: PARENT SAFE-ZONE (MATH GATE + DASHBOARD) -->
        <div id="parentOverlay" class="hidden absolute inset-0 z-40 bg-white text-slate-800 flex flex-col screen-anim">
          <div class="px-4 py-3 bg-gradient-to-r from-indigo-600 to-violet-600 text-white flex items-center justify-between shrink-0">
            <div class="flex items-center gap-2">
              <span class="text-xl">🛡️</span>
              <div>
                <h3 class="font-bold text-base leading-tight">Parent Safe-Zone</h3>
                <p class="text-[10px] font-semibold text-indigo-100">Screen Safety &amp; Learning Insights</p>
              </div>
            </div>
            <button onclick="closeParentOverlay()" class="w-9 h-9 rounded-2xl bg-white/20 hover:bg-white/30 text-white font-black flex items-center justify-center">✕</button>
          </div>

          <!-- Parent Gate -->
          <div id="parentGatePane" class="flex-1 flex flex-col items-center justify-center p-6 text-center bg-slate-50">
            <div class="w-16 h-16 rounded-3xl bg-indigo-100 text-indigo-600 flex items-center justify-center text-3xl mb-3 shadow-sm">🔐</div>
            <h4 class="text-2xl font-extrabold text-slate-800 mb-1">Grown-Ups Only</h4>
            <p class="text-xs font-semibold text-slate-500 mb-5 max-w-[260px]">Solve this quick multiplication check to open parental controls.</p>
            <div class="bg-white border-2 border-indigo-200 rounded-3xl px-5 py-4 mb-3 flex items-center gap-3 shadow-sm">
              <span id="gateMathText" class="text-2xl font-extrabold text-indigo-700">7 × 6 =</span>
              <input id="gateMathInput" type="number" inputmode="numeric" placeholder="?"
                class="w-20 text-center text-2xl font-extrabold border-2 border-indigo-300 rounded-2xl py-1 px-2 focus:outline-none focus:border-indigo-500"/>
            </div>
            <p id="gateMathErr" class="text-rose-500 text-xs font-bold min-h-[18px] mb-3"></p>
            <button onclick="verifyParentMath()"
              class="w-full max-w-[260px] py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow-md mb-3 transition">
              Unlock Safe-Zone
            </button>
            <button onclick="unlockParentDash()"
              class="px-4 py-2 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-bold text-xs transition">
              Demo Skip (For Presentation) →
            </button>
          </div>

          <!-- Parent Dashboard -->
          <div id="parentDashPane" class="hidden flex-1 overflow-y-auto app-scroll p-4 space-y-3.5 bg-slate-50">
            <div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-3 flex items-start gap-2.5">
              <span class="text-2xl shrink-0">🛡️</span>
              <div>
                <div class="font-extrabold text-emerald-800 text-xs">100% Ad-Free &amp; Kid-Safe Shield Active</div>
                <p class="text-[11px] font-semibold text-emerald-700 leading-snug mt-0.5">
                  Zero external links, zero adult/harmful feeds. Redirects mobile time into age-calibrated learning.
                </p>
              </div>
            </div>

            <!-- Age Mode Switcher inside Parent Dashboard -->
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-sm">
              <div class="font-extrabold text-slate-800 text-xs mb-2">🎯 Active Child Age Interface</div>
              <div id="parentAgePills" class="grid grid-cols-3 gap-1.5"></div>
            </div>

            <!-- Live Learning Progress Bars -->
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-sm">
              <div class="flex items-center justify-between mb-2">
                <span class="font-extrabold text-slate-800 text-xs">📊 Live Learning Progress</span>
                <span id="parentTotalMissions" class="text-[10px] font-bold bg-sky-100 text-sky-700 px-2 py-0.5 rounded-full">0 Missions</span>
              </div>
              <div id="parentProgressBars" class="space-y-2.5"></div>
            </div>

            <!-- Screen-Time Limit & Safety Toggles -->
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-sm space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-extrabold text-slate-800 text-xs">⏱️ Daily Screen-Time Limit</span>
                <span id="parentLimitLabel" class="text-[11px] font-extrabold text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded-full">30 min</span>
              </div>
              <div id="parentTimePills" class="grid grid-cols-3 gap-1.5"></div>

              <div class="pt-2 border-t border-slate-100 flex items-center justify-between">
                <div>
                  <div class="font-bold text-slate-800 text-xs">🌙 Bedtime Lock (8 PM – 7 AM)</div>
                  <div class="text-[10px] text-slate-500">Auto-pauses app during sleep hours</div>
                </div>
                <button id="bedtimeToggle" onclick="toggleParentSetting('bedtimeLock')" class="w-11 h-6 rounded-full p-0.5 flex items-center transition-colors bg-slate-300">
                  <span class="w-5 h-5 rounded-full bg-white shadow transition-transform"></span>
                </button>
              </div>

              <div class="pt-2 border-t border-slate-100 flex items-center justify-between">
                <div>
                  <div class="font-bold text-slate-800 text-xs">🛡️ Safe Content Filter</div>
                  <div class="text-[10px] text-slate-500">Blocks external web views &amp; ads</div>
                </div>
                <button id="filterToggle" onclick="toggleParentSetting('safeFilter')" class="w-11 h-6 rounded-full p-0.5 flex items-center transition-colors bg-emerald-500">
                  <span class="w-5 h-5 rounded-full bg-white shadow transition-transform"></span>
                </button>
              </div>
            </div>

            <!-- Reset Demo -->
            <div class="bg-white rounded-2xl p-3 border border-slate-200 flex items-center justify-between">
              <span class="text-[11px] font-bold text-slate-500">Reset all 3 age demos?</span>
              <button onclick="resetAllDemoData()" class="px-3 py-1.5 rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-700 font-bold text-[11px] transition">
                🗑️ Reset Demo
              </button>
            </div>
          </div>
        </div>

        <!-- Phone Home Indicator -->
        <div class="phone-home-bar h-4 flex items-center justify-center shrink-0 pointer-events-none">
          <div id="homeIndicatorPill" class="w-28 h-1 rounded-full bg-slate-900/20"></div>
        </div>
      </div>
    </div>

    <!-- =========================================================
         LIVE CHILD PSYCHOLOGY & GUI BREAKDOWN PANEL (SIDE-BY-SIDE)
         ========================================================= -->
    <aside id="psychologyPanel" class="w-full lg:w-[410px] rounded-3xl p-5 shadow-xl border transition-all duration-300 shrink-0 bg-white/90 backdrop-blur-md border-white">
      <!-- Dynamically populated for Sprouts (1-5), Builders (5-10), or Architects (10-15) -->
    </aside>

  </main>

  <!-- =========================================================
       COMPLETE APPLICATION LOGIC: AUDIO, CONFETTI, SVGS & DATA
       ========================================================= -->
  <script>
    /* =========================================================
       1. AGE-ADAPTIVE WEB AUDIO API SYNTHESIZER
       ========================================================= */
    const SoundFX = (() => {
      let ctx = null;
      let enabled = true;

      function ensureCtx() {
        try {
          if (!ctx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (AC) ctx = new AC();
          }
          if (ctx && ctx.state === 'suspended') ctx.resume();
        } catch (e) {}
      }

      function tone(freq, dur, type = 'sine', offset = 0, vol = 0.13) {
        if (!enabled) return;
        ensureCtx();
        if (!ctx) return;
        try {
          const now = ctx.currentTime + offset;
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          gain.gain.setValueAtTime(0.001, now);
          gain.gain.exponentialRampToValueAtTime(vol, now + 0.02);
          gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now);
          osc.stop(now + dur + 0.02);
        } catch (e) {}
      }

      return {
        setEnabled(v) { enabled = !!v; },
        tap(age) {
          if (age === 'sprouts') { tone(587.33, 0.11, 'sine', 0, 0.13); } // Soft xylophone D5
          else if (age === 'builders') { tone(520, 0.07, 'triangle', 0, 0.12); tone(700, 0.06, 'sine', 0.03, 0.09); }
          else { tone(880, 0.06, 'sine', 0, 0.08); tone(1320, 0.05, 'triangle', 0.025, 0.06); } // Sleek sci-fi blip
        },
        correct(age) {
          if (age === 'sprouts') {
            tone(523.25, 0.15, 'sine', 0, 0.14);
            tone(659.25, 0.15, 'sine', 0.1, 0.14);
            tone(783.99, 0.25, 'sine', 0.2, 0.15);
          } else if (age === 'builders') {
            tone(523.25, 0.12, 'triangle', 0, 0.14);
            tone(659.25, 0.12, 'triangle', 0.08, 0.14);
            tone(1046.5, 0.24, 'triangle', 0.16, 0.15);
          } else {
            tone(440, 0.1, 'sine', 0, 0.1);
            tone(659.25, 0.12, 'sine', 0.07, 0.11);
            tone(880, 0.22, 'triangle', 0.14, 0.11);
          }
        },
        celebrate(age) {
          if (age === 'sprouts') {
            [523.25, 587.33, 659.25, 783.99, 1046.5].forEach((f, i) => tone(f, 0.22, 'sine', i * 0.08, 0.14));
          } else if (age === 'builders') {
            [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => tone(f, 0.2, 'triangle', i * 0.08, 0.15));
          } else {
            [330, 440, 659.25, 880, 1318.5].forEach((f, i) => tone(f, 0.18, 'sine', i * 0.06, 0.1));
          }
        },
        tryAgain() {
          tone(280, 0.12, 'sine', 0, 0.08);
          tone(235, 0.15, 'sine', 0.09, 0.07);
        }
      };
    })();

    /* =========================================================
       2. CONFETTI PARTICLE ENGINE (BOUNDED INSIDE PHONE SCREEN)
       ========================================================= */
    const Confetti = (() => {
      const canvas = document.getElementById('confettiCanvas');
      const screenEl = document.getElementById('phoneScreen');
      const ctx = canvas.getContext('2d');
      let parts = [];
      let raf = null;

      function syncSize() {
        canvas.width = screenEl.clientWidth || 368;
        canvas.height = screenEl.clientHeight || 776;
      }
      window.addEventListener('resize', syncSize);
      syncSize();

      const PALETTES = {
        sprouts: ['#FFD93D', '#FF6B6B', '#6EC6FF', '#6BCB77', '#FF9F43'],
        builders: ['#0EA5E9', '#22C55E', '#F59E0B', '#8B5CF6', '#EC4899'],
        architects: ['#06B6D4', '#A855F7', '#10B981', '#F59E0B', '#38BDF8']
      };

      function burst(count = 45, xRatio = 0.5, yRatio = 0.45, age = 'sprouts') {
        syncSize();
        const cols = PALETTES[age] || PALETTES.sprouts;
        const ox = canvas.width * xRatio;
        const oy = canvas.height * yRatio;
        for (let i = 0; i < count; i++) {
          const ang = Math.random() * Math.PI * 2;
          const spd = 3 + Math.random() * 7;
          parts.push({
            x: ox, y: oy,
            vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - 3.2,
            size: 5 + Math.random() * 6,
            color: cols[Math.floor(Math.random() * cols.length)],
            rot: Math.random() * 360, rSpd: (Math.random() - 0.5) * 14,
            life: 1, shape: Math.random() > 0.45 ? 'rect' : 'circle'
          });
        }
        if (!raf) tick();
      }

      function tick() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        for (let i = parts.length - 1; i >= 0; i--) {
          const p = parts[i];
          p.x += p.vx; p.y += p.vy; p.vy += 0.21; p.vx *= 0.99; p.rot += p.rSpd; p.life -= 0.018;
          if (p.life <= 0 || p.y > canvas.height + 20) { parts.splice(i, 1); continue; }
          ctx.save();
          ctx.globalAlpha = Math.max(0, p.life);
          ctx.translate(p.x, p.y);
          ctx.rotate((p.rot * Math.PI) / 180);
          ctx.fillStyle = p.color;
          if (p.shape === 'rect') ctx.fillRect(-p.size / 2, -p.size / 3, p.size, p.size * 0.65);
          else { ctx.beginPath(); ctx.arc(0, 0, p.size / 2, 0, Math.PI * 2); ctx.fill(); }
          ctx.restore();
        }
        if (parts.length > 0) raf = requestAnimationFrame(tick);
        else { raf = null; ctx.clearRect(0, 0, canvas.width, canvas.height); }
      }

      return { burst, syncSize };
    })();

    /* =========================================================
       3. PSYCHOLOGY BREAKDOWN METADATA FOR EACH AGE GROUP
       ========================================================= */
    const PSYCHOLOGY_DATA = {
      sprouts: {
        badge: 'Ages 1–5 • Toddler & Preschooler UI',
        title: 'Little Sprouts GUI Psychology',
        themeClass: 'bg-[#FFFDF2] border-amber-300 text-slate-800',
        swatches: [
          { hex: '#FFFDF2', name: 'Cream' },
          { hex: '#6EC6FF', name: 'Sky' },
          { hex: '#FFD93D', name: 'Sun' },
          { hex: '#FF6B6B', name: 'Berry' },
          { hex: '#6BCB77', name: 'Mint' }
        ],
        points: [
          { icon: '🎨', label: 'Color Psychology', text: 'Warm butter-cream backdrop with gentle high-contrast primaries prevents sensory overload while naturally drawing toddler curiosity.' },
          { icon: '🧸', label: 'Icon & Graphic Style', text: 'Giant smiling storybook SVGs with zero sharp edges create emotional warmth, familiarity, and instant visual recognition.' },
          { icon: '👆', label: 'Motor Skill & Typography', text: 'Oversized pillowy 3D touch targets, ultra-rounded Fredoka font, 1–2 word labels, and only 3 giant bottom tabs support developing fine motor skills.' },
          { icon: '🛡️', label: 'Why It Prevents Harmful Content', text: 'Replaces overstimulating auto-play videos with tactile tap-and-giggle rewards (gentle xylophone chimes + instant cottage building).' }
        ]
      },
      builders: {
        badge: 'Ages 5–10 • Elementary Adventure UI',
        title: 'Junior Builders GUI Psychology',
        themeClass: 'bg-white border-sky-300 text-slate-800',
        swatches: [
          { hex: '#0EA5E9', name: 'Cyan' },
          { hex: '#22C55E', name: 'Emerald' },
          { hex: '#F59E0B', name: 'Amber' },
          { hex: '#8B5CF6', name: 'Violet' },
          { hex: '#EC4899', name: 'Pink' }
        ],
        points: [
          { icon: '🎨', label: 'Color Psychology', text: 'Vibrant cartoon saturation paired with crisp white cards and bold 2.5px comic outlines evokes high-energy adventure games.' },
          { icon: '🗺️', label: 'Icon & Graphic Style', text: 'Tactile comic-book landmarks, XP progress bars, level badges, and 3-Day Streak banners tap into school-age mastery motivation.' },
          { icon: '👆', label: 'Motor Skill & Typography', text: 'Baloo 2 + Nunito deliver clear readability for emerging readers; 4-tab navigation and 4-option quests build structured problem solving.' },
          { icon: '🛡️', label: 'Why It Prevents Harmful Content', text: 'Channels kids’ love for progression loops (streaks, coins, unlocking a Zoo or Robo Workshop) into spelling, math, and smart screen habits.' }
        ]
      },
      architects: {
        badge: 'Ages 10–15 • Pre-Teen & Teen Tech UI',
        title: 'Young Architects GUI Psychology',
        themeClass: 'bg-[#111827] border-cyan-500/40 text-slate-100',
        swatches: [
          { hex: '#090E1A', name: 'Navy' },
          { hex: '#06B6D4', name: 'Cyan' },
          { hex: '#A855F7', name: 'Violet' },
          { hex: '#10B981', name: 'Emerald' },
          { hex: '#F59E0B', name: 'Amber' }
        ],
        points: [
          { icon: '🎨', label: 'Color Psychology', text: 'Sleek dark-mode midnight navy with neon cyan/violet glassmorphism feels mature and non-childish—so teens feel respected, not patronized.' },
          { icon: '🌐', label: 'Icon & Graphic Style', text: 'Minimalist neon vector Smart-City structures, blueprint grids, and live telemetry meters mirror modern strategy and sci-fi interfaces.' },
          { icon: '👆', label: 'Motor Skill & Typography', text: 'Space Grotesk + Inter + JetBrains Mono (for stats/credits) offer high information density, crisp hierarchy, and a floating glass dock.' },
          { icon: '🛡️', label: 'Why It Prevents Harmful Content', text: 'Directly trains teens via Cyber Safety & Digital Balance ops to spot phishing links, reject adult/harmful pop-ups, and protect privacy.' }
        ]
      }
    };

    /* =========================================================
       4. CUSTOM INLINE SVG BUILDINGS FOR ALL 3 AGE GROUPS
       ========================================================= */
    const LANDMARKS_BY_AGE = {
      /* ---------------- AGES 1-5: 6 GIANT STORYBOOK SVGS ---------------- */
      sprouts: [
        {
          id: 'cottage', name: 'Cozy Cottage', cost: 15, x: 26, y: 72,
          fact: 'Yay! A warm sunny house with a smiling door! 🏡✨',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow-md">
            <ellipse cx="60" cy="108" rx="44" ry="9" fill="#4ADE80" opacity="0.45"/>
            <rect x="22" y="54" width="76" height="50" rx="18" fill="#FFF3C4" stroke="#FF9F43" stroke-width="4"/>
            <path d="M12 60 Q60 10 108 60 Z" fill="#FF6B6B" stroke="#E11D48" stroke-width="4" stroke-linejoin="round"/>
            <rect x="46" y="72" width="28" height="32" rx="14" fill="#FF9F43" stroke="#FFF" stroke-width="3"/>
            <circle cx="55" cy="84" r="2.5" fill="#7C2D12"/><circle cx="65" cy="84" r="2.5" fill="#7C2D12"/>
            <path d="M55 91 Q60 96 65 91" fill="none" stroke="#7C2D12" stroke-width="2.5" stroke-linecap="round"/>
            <circle cx="34" cy="76" r="8" fill="#6EC6FF" stroke="#FFF" stroke-width="3"/>
            <circle cx="86" cy="76" r="8" fill="#6EC6FF" stroke="#FFF" stroke-width="3"/>
          </svg>`
        },
        {
          id: 'duckpond', name: 'Duck Pond', cost: 20, x: 75, y: 72,
          fact: 'Quack quack! Happy little ducks love splashing! 🦆💧',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow-md">
            <ellipse cx="60" cy="82" rx="50" ry="26" fill="#6EC6FF" stroke="#FFF" stroke-width="4"/>
            <ellipse cx="60" cy="84" rx="34" ry="14" fill="#BAE6FD" opacity="0.6"/>
            <ellipse cx="58" cy="72" rx="20" ry="14" fill="#FFD93D" stroke="#F59E0B" stroke-width="3"/>
            <circle cx="72" cy="54" r="14" fill="#FFD93D" stroke="#F59E0B" stroke-width="3"/>
            <ellipse cx="86" cy="56" rx="8" ry="4" fill="#FF9F43"/>
            <circle cx="75" cy="51" r="2.8" fill="#1E293B"/>
            <circle cx="76" cy="50" r="1" fill="#FFF"/>
          </svg>`
        },
        {
          id: 'slide', name: 'Rainbow Slide', cost: 25, x: 25, y: 47,
          fact: 'Wheee! Sliding down the bright rainbow is so fun! 🌈',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow-md">
            <path d="M18 92 A42 42 0 0 1 102 92" fill="none" stroke="#FF6B6B" stroke-width="10" stroke-linecap="round"/>
            <path d="M27 92 A33 33 0 0 1 93 92" fill="none" stroke="#FFD93D" stroke-width="10" stroke-linecap="round"/>
            <path d="M36 92 A24 24 0 0 1 84 92" fill="none" stroke="#6EC6FF" stroke-width="10" stroke-linecap="round"/>
            <circle cx="22" cy="94" r="12" fill="#FFF"/><circle cx="98" cy="94" r="12" fill="#FFF"/>
          </svg>`
        },
        {
          id: 'barn', name: 'Puppy Barn', cost: 30, x: 75, y: 47,
          fact: 'Woof woof! Being gentle to puppies makes them wag! 🐶',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow-md">
            <path d="M20 58 L42 26 H78 L100 58 V102 H20 Z" fill="#FF6B6B" stroke="#FFF" stroke-width="4" stroke-linejoin="round"/>
            <rect x="40" y="64" width="40" height="38" rx="10" fill="#FFF3C4"/>
            <circle cx="60" cy="82" r="13" fill="#D97706"/>
            <ellipse cx="47" cy="80" rx="5" ry="10" fill="#92400E"/>
            <ellipse cx="73" cy="80" rx="5" ry="10" fill="#92400E"/>
            <circle cx="56" cy="79" r="2.2" fill="#1E293B"/><circle cx="64" cy="79" r="2.2" fill="#1E293B"/>
            <circle cx="60" cy="84" r="2.5" fill="#1E293B"/>
          </svg>`
        },
        {
          id: 'icecream', name: 'Ice Cream Cart', cost: 35, x: 26, y: 24,
          fact: 'Yummy fruit scoops! Brush teeth after sweet treats! 🍦',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow-md">
            <rect x="24" y="58" width="72" height="36" rx="14" fill="#FBCFE8" stroke="#FFF" stroke-width="4"/>
            <circle cx="40" cy="98" r="11" fill="#FF9F43" stroke="#FFF" stroke-width="3"/>
            <circle cx="80" cy="98" r="11" fill="#FF9F43" stroke="#FFF" stroke-width="3"/>
            <polygon points="50,58 70,58 60,32" fill="#F59E0B"/>
            <circle cx="60" cy="28" r="14" fill="#FF6B6B" stroke="#FFF" stroke-width="3"/>
            <circle cx="50" cy="36" r="10" fill="#FFD93D" stroke="#FFF" stroke-width="2.5"/>
            <circle cx="70" cy="36" r="10" fill="#6EC6FF" stroke="#FFF" stroke-width="2.5"/>
          </svg>`
        },
        {
          id: 'startree', name: 'Star Tree', cost: 40, x: 75, y: 24,
          fact: 'Twinkle twinkle! Happy trees give us fresh air! 🌟🌳',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow-md">
            <rect x="50" y="74" width="20" height="32" rx="8" fill="#B45309" stroke="#FFF" stroke-width="3"/>
            <circle cx="60" cy="52" r="32" fill="#6BCB77" stroke="#FFF" stroke-width="4"/>
            <circle cx="40" cy="58" r="18" fill="#4ADE80"/>
            <circle cx="80" cy="58" r="18" fill="#4ADE80"/>
            <polygon points="60,26 65,40 79,40 68,48 72,62 60,54 48,62 52,48 41,40 55,40" fill="#FFD93D" stroke="#F59E0B" stroke-width="2"/>
          </svg>`
        }
      ],

      /* ---------------- AGES 5-10: 8 ADVENTURE LANDMARKS ---------------- */
      builders: [
        {
          id: 'treehouse', name: 'Treehouse HQ', cost: 15, x: 24, y: 74,
          fact: 'HQ Unlocked! Planning your day like a Junior Builder builds awesome habits!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <rect x="50" y="68" width="20" height="38" rx="4" fill="#92400E" stroke="#1E293B" stroke-width="3"/>
            <circle cx="60" cy="50" r="34" fill="#22C55E" stroke="#1E293B" stroke-width="3"/>
            <rect x="34" y="42" width="52" height="34" rx="6" fill="#F59E0B" stroke="#1E293B" stroke-width="3"/>
            <polygon points="28,44 60,20 92,44" fill="#EC4899" stroke="#1E293B" stroke-width="3" stroke-linejoin="round"/>
            <rect x="50" y="54" width="20" height="22" rx="4" fill="#FEF3C7" stroke="#1E293B" stroke-width="2.5"/>
          </svg>`
        },
        {
          id: 'advpark', name: 'Adventure Park', cost: 20, x: 76, y: 74,
          fact: 'Active outdoor play for 30 minutes boosts your memory and mood!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <ellipse cx="60" cy="102" rx="46" ry="10" fill="#16A34A" opacity="0.35"/>
            <line x1="26" y1="98" x2="38" y2="44" stroke="#0EA5E9" stroke-width="5" stroke-linecap="round"/>
            <line x1="66" y1="98" x2="54" y2="44" stroke="#0EA5E9" stroke-width="5" stroke-linecap="round"/>
            <line x1="34" y1="44" x2="58" y2="44" stroke="#1E293B" stroke-width="5" stroke-linecap="round"/>
            <rect x="38" y="76" width="16" height="6" rx="2" fill="#F59E0B" stroke="#1E293B" stroke-width="2"/>
            <path d="M74 56 C86 56, 90 90, 104 96" fill="none" stroke="#EC4899" stroke-width="9" stroke-linecap="round"/>
          </svg>`
        },
        {
          id: 'zoo', name: 'Safari Zoo', cost: 25, x: 22, y: 54,
          fact: 'Fun Fact: Giraffes have the exact same number of neck bones (7) as humans!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <rect x="20" y="64" width="80" height="38" rx="8" fill="#FEF3C7" stroke="#1E293B" stroke-width="3"/>
            <path d="M24 64 Q60 28 96 64" fill="#F59E0B" stroke="#1E293B" stroke-width="3"/>
            <circle cx="60" cy="78" r="14" fill="#F97316" stroke="#1E293B" stroke-width="2.5"/>
            <circle cx="55" cy="75" r="2.2" fill="#1E293B"/><circle cx="65" cy="75" r="2.2" fill="#1E293B"/>
            <path d="M55 83 Q60 87 65 83" fill="none" stroke="#1E293B" stroke-width="2.5" stroke-linecap="round"/>
          </svg>`
        },
        {
          id: 'library', name: 'Wonder Library', cost: 30, x: 78, y: 54,
          fact: 'Reading 15 minutes a day introduces over 1,000,000 words every year!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <rect x="22" y="48" width="76" height="54" rx="6" fill="#EDE9FE" stroke="#1E293B" stroke-width="3"/>
            <polygon points="16,50 60,20 104,50" fill="#8B5CF6" stroke="#1E293B" stroke-width="3" stroke-linejoin="round"/>
            <rect x="46" y="70" width="28" height="32" rx="14" fill="#F59E0B" stroke="#1E293B" stroke-width="3"/>
            <rect x="30" y="58" width="10" height="36" fill="#C4B5FD" stroke="#1E293B" stroke-width="2"/>
            <rect x="80" y="58" width="10" height="36" fill="#C4B5FD" stroke="#1E293B" stroke-width="2"/>
          </svg>`
        },
        {
          id: 'scilab', name: 'Science Lab', cost: 35, x: 50, y: 42,
          fact: 'Water is the only substance on Earth naturally found as solid, liquid, and gas!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <rect x="24" y="50" width="72" height="52" rx="10" fill="#E0F2FE" stroke="#1E293B" stroke-width="3"/>
            <path d="M52 24 H68 V44 L82 78 A6 6 0 0 1 76 86 H44 A6 6 0 0 1 38 78 L52 44 Z" fill="#0EA5E9" stroke="#1E293B" stroke-width="3"/>
            <circle cx="56" cy="70" r="4" fill="#FFF"/><circle cx="66" cy="74" r="3" fill="#FFF"/>
          </svg>`
        },
        {
          id: 'windmill', name: 'Eco Windmill', cost: 40, x: 22, y: 26,
          fact: 'Clean wind power creates electricity without polluting our sky!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <polygon points="48,104 54,44 66,44 72,104" fill="#FFF" stroke="#1E293B" stroke-width="3"/>
            <g class="windmill-spin">
              <path d="M60 44 L54 12 L66 12 Z" fill="#0EA5E9" stroke="#1E293B" stroke-width="2"/>
              <path d="M60 44 L92 38 L92 50 Z" fill="#22C55E" stroke="#1E293B" stroke-width="2"/>
              <path d="M60 44 L66 76 L54 76 Z" fill="#0EA5E9" stroke="#1E293B" stroke-width="2"/>
              <path d="M60 44 L28 50 L28 38 Z" fill="#22C55E" stroke="#1E293B" stroke-width="2"/>
              <circle cx="60" cy="44" r="7" fill="#F59E0B" stroke="#1E293B" stroke-width="2.5"/>
            </g>
          </svg>`
        },
        {
          id: 'soccer', name: 'Soccer Field', cost: 45, x: 78, y: 26,
          fact: 'Teamwork makes the dream work—passing the ball wins more games!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <rect x="16" y="34" width="88" height="58" rx="10" fill="#22C55E" stroke="#1E293B" stroke-width="3"/>
            <line x1="60" y1="34" x2="60" y2="92" stroke="#FFF" stroke-width="3"/>
            <circle cx="60" cy="63" r="12" fill="none" stroke="#FFF" stroke-width="3"/>
            <circle cx="60" cy="63" r="6" fill="#FFF" stroke="#1E293B" stroke-width="2"/>
          </svg>`
        },
        {
          id: 'robo', name: 'Robo Workshop', cost: 50, x: 50, y: 84,
          fact: 'Coding is like giving step-by-step instructions to build your own inventions!',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full drop-shadow">
            <rect x="28" y="42" width="64" height="56" rx="12" fill="#8B5CF6" stroke="#1E293B" stroke-width="3"/>
            <line x1="60" y1="42" x2="60" y2="24" stroke="#1E293B" stroke-width="3"/>
            <circle cx="60" cy="22" r="6" fill="#F59E0B" stroke="#1E293B" stroke-width="2.5"/>
            <rect x="38" y="54" width="44" height="20" rx="6" fill="#0F172A"/>
            <circle cx="50" cy="64" r="4" fill="#22D3EE"/><circle cx="70" cy="64" r="4" fill="#22D3EE"/>
          </svg>`
        }
      ],

      /* ---------------- AGES 10-15: 8 FUTURISTIC NEON VECTOR SVGS ---------------- */
      architects: [
        {
          id: 'solar', name: 'Solar Spire', cost: 15, x: 24, y: 74,
          fact: 'TELEMETRY: Perovskite solar towers convert >30% of sunlight into zero-carbon grid power.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <polygon points="60,14 82,98 38,98" fill="rgba(6,182,212,0.18)" stroke="#06B6D4" stroke-width="2.5"/>
            <line x1="60" y1="14" x2="60" y2="98" stroke="#06B6D4" stroke-width="1.5" stroke-dasharray="4 3"/>
            <circle cx="60" cy="36" r="10" fill="rgba(245,158,11,0.3)" stroke="#F59E0B" stroke-width="2.5"/>
            <line x1="28" y1="98" x2="92" y2="98" stroke="#06B6D4" stroke-width="3"/>
          </svg>`
        },
        {
          id: 'cyberhub', name: 'Cyber Shield Hub', cost: 20, x: 76, y: 74,
          fact: 'SECURITY LOG: Multi-factor authentication & zero-click awareness block 99% of phishing attacks.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <path d="M60 18 L94 34 V64 C94 84 78 96 60 104 C42 96 26 84 26 64 V34 Z" fill="rgba(16,185,129,0.18)" stroke="#10B981" stroke-width="2.8"/>
            <path d="M46 60 L56 70 L76 48" fill="none" stroke="#10B981" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>`
        },
        {
          id: 'quantumlib', name: 'Quantum Library', cost: 25, x: 22, y: 53,
          fact: 'DATA ARCHIVE: Quantum bits (qubits) can represent 0 and 1 simultaneously via superposition.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <rect x="26" y="42" width="68" height="56" rx="8" fill="rgba(168,85,247,0.16)" stroke="#A855F7" stroke-width="2.5"/>
            <ellipse cx="60" cy="70" rx="24" ry="9" fill="none" stroke="#06B6D4" stroke-width="2" transform="rotate(30 60 70)"/>
            <ellipse cx="60" cy="70" rx="24" ry="9" fill="none" stroke="#A855F7" stroke-width="2" transform="rotate(-30 60 70)"/>
            <circle cx="60" cy="70" r="4" fill="#F8FAFC"/>
          </svg>`
        },
        {
          id: 'biodome', name: 'Bio-Dome Park', cost: 30, x: 78, y: 53,
          fact: 'ECO METRIC: Urban vertical forests cut city temperatures by up to 4°C and filter PM2.5.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <path d="M20 88 A40 40 0 0 1 100 88 Z" fill="rgba(16,185,129,0.16)" stroke="#10B981" stroke-width="2.5"/>
            <path d="M40 88 A20 40 0 0 1 80 88" fill="none" stroke="#06B6D4" stroke-width="1.5"/>
            <line x1="60" y1="48" x2="60" y2="88" stroke="#10B981" stroke-width="2"/>
            <circle cx="60" cy="68" r="10" fill="rgba(16,185,129,0.4)" stroke="#34D399" stroke-width="2"/>
          </svg>`
        },
        {
          id: 'maglev', name: 'Maglev Transit', cost: 35, x: 50, y: 42,
          fact: 'PHYSICS NOTE: Magnetic levitation eliminates wheel friction, allowing trains to exceed 500 km/h.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <path d="M22 72 L36 48 H84 L98 72 Z" fill="rgba(6,182,212,0.2)" stroke="#06B6D4" stroke-width="2.5"/>
            <rect x="40" y="54" width="40" height="10" rx="3" fill="#38BDF8"/>
            <line x1="16" y1="84" x2="104" y2="84" stroke="#A855F7" stroke-width="3" stroke-dasharray="8 4"/>
          </svg>`
        },
        {
          id: 'fablab', name: 'Innovation FabLab', cost: 40, x: 22, y: 26,
          fact: 'STEM FACT: 3D printing & rapid prototyping let student engineers turn CAD models into real hardware.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <polygon points="60,20 94,40 94,80 60,100 26,80 26,40" fill="rgba(168,85,247,0.16)" stroke="#A855F7" stroke-width="2.5"/>
            <polygon points="60,38 78,49 78,71 60,82 42,71 42,49" fill="none" stroke="#06B6D4" stroke-width="2"/>
            <circle cx="60" cy="60" r="5" fill="#F59E0B"/>
          </svg>`
        },
        {
          id: 'hydro', name: 'Hydro Grid', cost: 45, x: 78, y: 26,
          fact: 'ENERGY GRID: Smart micro-grids balance renewable supply and demand in milliseconds.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <path d="M60 20 C60 20 88 54 88 74 A28 28 0 0 1 32 74 C32 54 60 20 60 20 Z" fill="rgba(6,182,212,0.2)" stroke="#06B6D4" stroke-width="2.8"/>
            <polyline points="56,56 48,72 62,72 56,88" fill="none" stroke="#F59E0B" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>`
        },
        {
          id: 'orbital', name: 'Orbital Observatory', cost: 50, x: 50, y: 84,
          fact: 'DEEP SPACE: Space telescopes orbit above Earth’s atmosphere to capture distortion-free galaxies.',
          svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
            <circle cx="60" cy="62" r="24" fill="rgba(168,85,247,0.2)" stroke="#A855F7" stroke-width="2.5"/>
            <ellipse cx="60" cy="62" rx="44" ry="12" fill="none" stroke="#06B6D4" stroke-width="2.2" transform="rotate(-22 60 62)"/>
            <circle cx="94" cy="48" r="5" fill="#F59E0B"/>
          </svg>`
        }
      ]
    };

    /* =========================================================
       5. 36 THOUGHTFUL QUESTIONS (3 PER CATEGORY × 4 × 3 AGES)
       ========================================================= */
    const QUESTIONS = {
      sprouts: {
        alphabet: [
          { visual: `<div class="w-24 h-24 rounded-full bg-rose-100 border-4 border-white shadow flex items-center justify-center text-6xl">🍎</div>`, prompt: 'Apple starts with...', options: ['A', 'B'], answer: 'A', praise: 'Yay! A is for Apple!' },
          { visual: `<div class="w-24 h-24 rounded-full bg-amber-100 border-4 border-white shadow flex items-center justify-center text-6xl">🐻</div>`, prompt: 'Bear starts with...', options: ['B', 'M'], answer: 'B', praise: 'Woohoo! B is for Bear!' },
          { visual: `<div class="w-24 h-24 rounded-full bg-sky-100 border-4 border-white shadow flex items-center justify-center text-6xl">🐱</div>`, prompt: 'Cat starts with...', options: ['C', 'S'], answer: 'C', praise: 'Meow! C is for Cat!' }
        ],
        numbers: [
          { visual: `<div class="flex gap-3 text-5xl bg-sky-50 px-5 py-3 rounded-3xl border-4 border-white shadow"><span>🦆</span><span>🦆</span><span>🦆</span></div>`, prompt: 'Count the ducks!', options: ['2 ••', '3 •••', '4 ••••'], answer: '3 •••', praise: 'Quack! 1, 2, 3 ducks!' },
          { visual: `<div class="flex gap-3 text-5xl bg-amber-50 px-5 py-3 rounded-3xl border-4 border-white shadow"><span>⭐</span><span>⭐</span></div>`, prompt: 'How many stars?', options: ['1 •', '2 ••', '3 •••'], answer: '2 ••', praise: 'Twinkle! 2 bright stars!' },
          { visual: `<div class="flex gap-2.5 text-5xl bg-rose-50 px-5 py-3 rounded-3xl border-4 border-white shadow"><span>🍓</span><span>🍓</span><span>🍓</span><span>🍓</span></div>`, prompt: 'Count the berries!', options: ['3 •••', '4 ••••', '5 •••••'], answer: '4 ••••', praise: 'Yummy! 4 sweet berries!' }
        ],
        colors: [
          { visual: `<div class="flex gap-3"><span class="w-16 h-16 rounded-full bg-[#FFD93D] border-4 border-white shadow flex items-center justify-center text-3xl">☀️</span><span class="w-16 h-16 rounded-full bg-[#6EC6FF] border-4 border-white shadow flex items-center justify-center text-3xl">💧</span><span class="w-16 h-16 rounded-full bg-[#6BCB77] border-4 border-white shadow flex items-center justify-center text-3xl">🐸</span></div>`, prompt: 'Tap YELLOW Sun!', options: ['💛 Yellow', '💙 Blue', '💚 Green'], answer: '💛 Yellow', praise: 'Sunny Yellow! Yay!' },
          { visual: `<div class="w-24 h-24 rounded-full bg-[#FF6B6B] border-4 border-white shadow flex items-center justify-center text-5xl">🚒</div>`, prompt: 'What color?', options: ['❤️ Red', '💛 Yellow', '💙 Blue'], answer: '❤️ Red', praise: 'Bright Red truck!' },
          { visual: `<div class="w-24 h-24 rounded-full bg-[#6BCB77] border-4 border-white shadow flex items-center justify-center text-5xl">🐸</div>`, prompt: 'Frog is...', options: ['💚 Green', '❤️ Red', '💛 Yellow'], answer: '💚 Green', praise: 'Hop hop! Lovely Green!' }
        ],
        habits: [
          { visual: `<div class="text-6xl">🌙 🪥</div>`, prompt: 'Before bedtime?', options: ['🪥 Brush Teeth', '🥾 Muddy Boots'], answer: '🪥 Brush Teeth', praise: 'Sparkling clean smile!' },
          { visual: `<div class="text-6xl">🧸 🤝</div>`, prompt: 'With friends?', options: ['🤝 Share Toys', '😤 Hide Toys'], answer: '🤝 Share Toys', praise: 'Super kind heart!' },
          { visual: `<div class="text-6xl">🧼 🍎</div>`, prompt: 'Before eating?', options: ['🧼 Wash Hands', '🐾 Muddy Hands'], answer: '🧼 Wash Hands', praise: 'Clean hands, happy tummy!' }
        ]
      },
      builders: {
        alphabet: [
          { visual: `<div class="font-builders-head text-3xl font-extrabold tracking-widest bg-sky-100 text-sky-900 px-5 py-2.5 rounded-2xl border-2 border-slate-800">P L A _ E T 🪐</div>`, prompt: 'Fill the missing letter to spell PLANET:', options: ['N', 'M', 'R', 'S'], answer: 'N', praise: 'Awesome spelling! P-L-A-N-E-T!' },
          { visual: `<div class="text-5xl">🐝 🍯</div>`, prompt: 'Which word rhymes with "BEE"?', options: ['Tree', 'Dog', 'Cup', 'Car'], answer: 'Tree', praise: 'Buzz-tastic! Bee rhymes with Tree!' },
          { visual: `<div class="font-builders-head text-3xl font-extrabold tracking-widest bg-amber-100 text-amber-900 px-5 py-2.5 rounded-2xl border-2 border-slate-800">F R I E N _ 🤝</div>`, prompt: 'Complete the word FRIEND:', options: ['D', 'T', 'B', 'K'], answer: 'D', praise: 'Great job! F-R-I-E-N-D!' }
        ],
        numbers: [
          { visual: `<div class="font-builders-head text-3xl font-extrabold bg-emerald-100 text-emerald-900 px-6 py-3 rounded-2xl border-2 border-slate-800">7 + 5 = ?</div>`, prompt: 'Solve this quick addition quest:', options: ['11', '12', '13', '14'], answer: '12', praise: 'Math Hero! 7 + 5 = 12!' },
          { visual: `<div class="font-builders-head text-3xl font-extrabold bg-violet-100 text-violet-900 px-6 py-3 rounded-2xl border-2 border-slate-800">4 × 3 = ?</div>`, prompt: '4 boxes with 3 stars each. Total stars?', options: ['7', '10', '12', '16'], answer: '12', praise: 'Multiplication master! 4 × 3 = 12!' },
          { visual: `<div class="font-builders-head text-3xl font-extrabold bg-pink-100 text-pink-900 px-6 py-3 rounded-2xl border-2 border-slate-800">20 − 6 = ?</div>`, prompt: 'You have 20 coins and spend 6. Left?', options: ['14', '15', '12', '16'], answer: '14', praise: 'Spot on! 14 coins left!' }
        ],
        colors: [
          { visual: `<div class="flex items-center gap-2"><span class="w-12 h-12 rounded-full bg-blue-500 border-2 border-slate-800"></span><span class="font-builders-head text-2xl font-extrabold">+</span><span class="w-12 h-12 rounded-full bg-yellow-400 border-2 border-slate-800"></span><span class="font-builders-head text-2xl font-extrabold">= ?</span></div>`, prompt: 'Mixing BLUE + YELLOW paint makes:', options: ['Green 💚', 'Orange 🧡', 'Purple 💜', 'Red ❤️'], answer: 'Green 💚', praise: 'Color Lab Pro! Blue + Yellow = Green!' },
          { visual: `<div class="flex items-center gap-2"><span class="w-12 h-12 rounded-full bg-red-500 border-2 border-slate-800"></span><span class="font-builders-head text-2xl font-extrabold">+</span><span class="w-12 h-12 rounded-full bg-yellow-400 border-2 border-slate-800"></span><span class="font-builders-head text-2xl font-extrabold">= ?</span></div>`, prompt: 'Mixing RED + YELLOW paint makes:', options: ['Orange 🧡', 'Green 💚', 'Purple 💜', 'Blue 💙'], answer: 'Orange 🧡', praise: 'Bright & bold! Orange!' },
          { visual: `<div class="flex items-center gap-2"><span class="w-12 h-12 rounded-full bg-red-500 border-2 border-slate-800"></span><span class="font-builders-head text-2xl font-extrabold">+</span><span class="w-12 h-12 rounded-full bg-blue-500 border-2 border-slate-800"></span><span class="font-builders-head text-2xl font-extrabold">= ?</span></div>`, prompt: 'Mixing RED + BLUE paint creates:', options: ['Purple 💜', 'Green 💚', 'Yellow 💛', 'Grey 🩶'], answer: 'Purple 💜', praise: 'Awesome! Red + Blue = Purple!' }
        ],
        habits: [
          { visual: `<div class="text-5xl">📱 ⏰</div>`, prompt: 'Your 30-min screen timer rings. Smart choice?', options: ['Take a break & play offline ⚽', 'Keep scrolling secretly', 'Get angry', 'Ignore parents'], answer: 'Take a break & play offline ⚽', praise: 'Healthy screen-time champion!' },
          { visual: `<div class="text-5xl">🚫 🌐</div>`, prompt: 'A strange pop-up site opens on a phone. What do you do?', options: ['Close it & tell a parent 🛡️', 'Click all the buttons', 'Type your name', 'Share with friends'], answer: 'Close it & tell a parent 🛡️', praise: 'Smart & safe digital hero!' },
          { visual: `<div class="text-5xl">🤝 📚</div>`, prompt: 'A classmate drops their books. Kindest action?', options: ['Help pick them up 🤝', 'Laugh and walk away', 'Ignore them', 'Take a video'], answer: 'Help pick them up 🤝', praise: 'True kindness leader!' }
        ]
      },
      architects: {
        alphabet: [
          { visual: `<div class="font-arch-mono text-xs px-4 py-2 rounded-xl bg-cyan-500/15 border border-cyan-400/40 text-cyan-300">BIO-STEM MODULE // DECRYPT</div>`, prompt: 'Process plants use to convert sunlight into chemical energy:', options: ['Photosynthesis', 'Evaporation', 'Osmosis', 'Combustion'], answer: 'Photosynthesis', praise: 'Decryption complete: Photosynthesis.' },
          { visual: `<div class="font-arch-mono text-xs px-4 py-2 rounded-xl bg-purple-500/15 border border-purple-400/40 text-purple-300">LEXICON // SEMANTICS</div>`, prompt: 'What does "RESILIENT" mean in personal growth?', options: ['Recovering strongly from setbacks', 'Avoiding all challenges', 'Acting impulsively', 'Ignoring feedback'], answer: 'Recovering strongly from setbacks', praise: 'Verified: Resilience builds mastery.' },
          { visual: `<div class="font-arch-mono text-xs px-4 py-2 rounded-xl bg-emerald-500/15 border border-emerald-400/40 text-emerald-300">ATMOSPHERE // TELEMETRY</div>`, prompt: 'Which gas forms ~78% of Earth’s atmosphere?', options: ['Nitrogen (N₂)', 'Oxygen (O₂)', 'Argon (Ar)', 'Carbon Dioxide'], answer: 'Nitrogen (N₂)', praise: 'Accurate! 78% Nitrogen, 21% Oxygen.' }
        ],
        numbers: [
          { visual: `<div class="font-arch-mono text-2xl font-bold text-cyan-300 bg-slate-900 px-6 py-3 rounded-xl border border-cyan-500/40">3x + 4 = 19</div>`, prompt: 'Solve the linear equation for x:', options: ['x = 4', 'x = 5', 'x = 6', 'x = 7'], answer: 'x = 5', praise: 'Matrix solved: 3(5) + 4 = 19.' },
          { visual: `<div class="font-arch-mono text-xl font-bold text-purple-300 bg-slate-900 px-5 py-3 rounded-xl border border-purple-500/40">2, 6, 12, 20, [ ? ]</div>`, prompt: 'Identify the next term in the sequence:', options: ['28', '30', '32', '26'], answer: '30', praise: 'Pattern verified (+4, +6, +8, +10 = 30).' },
          { visual: `<div class="font-arch-mono text-xl font-bold text-emerald-300 bg-slate-900 px-5 py-3 rounded-xl border border-emerald-500/40">BINARY: 0101 = ?</div>`, prompt: 'Convert binary 0101 to decimal:', options: ['3', '5', '6', '9'], answer: '5', praise: 'Binary decoded: 4 + 1 = 5.' }
        ],
        colors: [
          { visual: `<div class="font-arch-mono text-sm text-slate-200 bg-slate-900 px-4 py-2.5 rounded-xl border border-cyan-500/40">RGB(255, 255, 255)</div>`, prompt: 'In digital displays, maximum Red + Green + Blue light outputs:', options: ['Pure White (#FFFFFF)', 'Pure Black (#000000)', 'Neutral Grey', 'Cyan'], answer: 'Pure White (#FFFFFF)', praise: 'Display optics confirmed: #FFFFFF.' },
          { visual: `<div class="font-arch-mono text-lg text-amber-300 bg-slate-900 px-5 py-2.5 rounded-xl border border-amber-500/40">A1 → B2 → C3 → ?</div>`, prompt: 'Decode the coordinate progression:', options: ['D4', 'D3', 'E5', 'C4'], answer: 'D4', praise: 'Sequence locked: D4.' },
          { visual: `<div class="font-arch-mono text-sm text-purple-300 bg-slate-900 px-4 py-2.5 rounded-xl border border-purple-500/40">HEX: #00FF00</div>`, prompt: 'Which primary screen channel is active in #00FF00?', options: ['Green', 'Red', 'Blue', 'Magenta'], answer: 'Green', praise: 'Hex decoded: R=00, G=FF, B=00.' }
        ],
        habits: [
          { visual: `<div class="font-arch-mono text-xs px-4 py-2 rounded-xl bg-rose-500/15 border border-rose-400/50 text-rose-300">⚠️ ALERT: PHISHING POP-UP DETECTED</div>`, prompt: 'A sketchy pop-up offers "FREE REWARDS! Click now!" Best protocol?', options: ['Close immediately—never click untrusted links 🛡️', 'Click to inspect the prize', 'Enter your email & password', 'Forward to group chats'], answer: 'Close immediately—never click untrusted links 🛡️', praise: 'Threat neutralized! Cyber Shield +10%.' },
          { visual: `<div class="font-arch-mono text-xs px-4 py-2 rounded-xl bg-amber-500/15 border border-amber-400/50 text-amber-300">🛡️ CONTENT SAFETY PROTOCOL</div>`, prompt: 'If inappropriate or adult content appears in a social feed:', options: ['Exit immediately, block/report & stay focused ✅', 'Keep watching out of curiosity', 'Follow the account', 'Share the link'], answer: 'Exit immediately, block/report & stay focused ✅', praise: 'Strong self-control & digital maturity!' },
          { visual: `<div class="font-arch-mono text-xs px-4 py-2 rounded-xl bg-cyan-500/15 border border-cyan-400/50 text-cyan-300">🔒 PRIVACY FIREWALL</div>`, prompt: 'An online stranger asks for your school name or photo:', options: ['Refuse, block user & alert a trusted adult 🔒', 'Share only your city', 'Send a photo', 'Agree to meet'], answer: 'Refuse, block user & alert a trusted adult 🔒', praise: 'Personal data secured!' }
        ]
      }
    };

    const MISSION_META = {
      sprouts: [
        { id: 'alphabet', title: 'Big ABC',       icon: '🍎', bg: 'bg-[#FF6B6B] text-white' },
        { id: 'numbers',  title: 'Count Friends', icon: '🦆', bg: 'bg-[#6EC6FF] text-white' },
        { id: 'colors',   title: 'Color Match',   icon: '☀️', bg: 'bg-[#FFD93D] text-amber-950' },
        { id: 'habits',   title: 'Good Habits',   icon: '🪥', bg: 'bg-[#6BCB77] text-white' }
      ],
      builders: [
        { id: 'alphabet', title: 'Word & Spelling Quests',   icon: '🔤', bg: 'bg-[#EC4899] text-white' },
        { id: 'numbers',  title: 'Math Adventure',           icon: '🔢', bg: 'bg-[#0EA5E9] text-white' },
        { id: 'colors',   title: 'Color Mixing Lab',         icon: '🎨', bg: 'bg-[#F59E0B] text-slate-900' },
        { id: 'habits',   title: 'Kindness & Smart Choices', icon: '🌟', bg: 'bg-[#22C55E] text-white' }
      ],
      architects: [
        { id: 'alphabet', title: 'STEM & Vocab Decryption',   icon: '🧬', accent: 'border-cyan-500/50 text-cyan-300' },
        { id: 'numbers',  title: 'Logic & Algebra Matrix',    icon: '📐', accent: 'border-purple-500/50 text-purple-300' },
        { id: 'colors',   title: 'Pattern & Color Systems',   icon: '💠', accent: 'border-amber-500/50 text-amber-300' },
        { id: 'habits',   title: 'Cyber Safety & Balance',    icon: '🛡️', accent: 'border-emerald-500/50 text-emerald-300' }
      ]
    };

    /* =========================================================
       6. APP STATE (SEPARATE PROGRESS PER AGE GROUP!)
       ========================================================= */
    function makeFreshAgeState() {
      return {
        coins: 20, // Immediately buildable first landmark (15 coins/credits)!
        stars: 0,
        builtIds: [],
        missionsDone: { alphabet: 0, numbers: 0, colors: 0, habits: 0 }
      };
    }

    let appState = {
      age: 'sprouts',      // 'sprouts' | 'builders' | 'architects'
      screen: 'city',      // 'splash' | 'city' | 'missions' | 'awards' | 'profile'
      soundOn: true,
      screenLimit: 30,
      bedtimeLock: false,
      safeFilter: true,
      data: {
        sprouts: makeFreshAgeState(),
        builders: makeFreshAgeState(),
        architects: makeFreshAgeState()
      }
    };

    function curData() { return appState.data[appState.age]; }

    /* =========================================================
       7. OUTER PRESENTATION CONTROLS
       ========================================================= */
    function switchAgeGroup(newAge) {
      appState.age = newAge;
      if (newAge === 'sprouts' && appState.screen === 'profile') appState.screen = 'city';
      SoundFX.tap(newAge);
      closeBuildSheet();
      closeMissionPlay();
      renderAll();
    }

    function jumpScreen(target) {
      SoundFX.tap(appState.age);
      closeBuildSheet();
      closeMissionPlay();
      if (target === 'parent') {
        openParentGate();
        return;
      }
      closeParentOverlay();
      appState.screen = target;
      renderAll();
    }

    function toggleSound() {
      appState.soundOn = !appState.soundOn;
      SoundFX.setEnabled(appState.soundOn);
      if (appState.soundOn) SoundFX.tap(appState.age);
      document.querySelectorAll('.sound-btn').forEach(b => b.textContent = appState.soundOn ? '🔊' : '🔇');
    }

    function toggleExpandedView() {
      document.body.classList.toggle('expanded-mode');
      const exp = document.body.classList.contains('expanded-mode');
      document.getElementById('expandBtnText').textContent = exp ? 'Phone' : 'Expand';
      setTimeout(() => Confetti.syncSize(), 350);
    }

    function togglePsychologyPanel() {
      document.getElementById('psychologyPanel').classList.toggle('hidden');
    }

    /* =========================================================
       8. MASTER RENDERER (TRANSFORMS ENTIRE GUI PER AGE GROUP)
       ========================================================= */
    function renderAll(newlyBuiltId = null) {
      const age = appState.age;
      document.body.setAttribute('data-studio-age', age);
      const phoneScreen = document.getElementById('phoneScreen');
      phoneScreen.setAttribute('data-age', age);

      // Update Phone Chrome Status Bar & Background
      const statusBar = document.getElementById('phoneStatusBar');
      const homePill = document.getElementById('homeIndicatorPill');
      if (age === 'architects') {
        phoneScreen.style.background = '#090E1A';
        statusBar.className = 'phone-status-bar relative z-30 h-9 px-6 flex items-center justify-between text-[11px] font-bold text-slate-200 bg-[#090E1A] shrink-0 select-none';
        homePill.className = 'w-28 h-1 rounded-full bg-slate-200/30';
      } else if (age === 'builders') {
        phoneScreen.style.background = '#F0F9FF';
        statusBar.className = 'phone-status-bar relative z-30 h-9 px-6 flex items-center justify-between text-[11px] font-bold text-slate-800 bg-white shrink-0 select-none';
        homePill.className = 'w-28 h-1 rounded-full bg-slate-900/20';
      } else {
        phoneScreen.style.background = '#FFFDF2';
        statusBar.className = 'phone-status-bar relative z-30 h-9 px-6 flex items-center justify-between text-[11px] font-bold text-slate-700 bg-[#FFFDF2] shrink-0 select-none';
        homePill.className = 'w-28 h-1 rounded-full bg-amber-900/20';
      }

      // Highlight Top Demo Bar Buttons
      document.querySelectorAll('.age-switch-btn').forEach(btn => {
        const active = btn.dataset.ageBtn === age;
        if (active) {
          const col = age === 'sprouts' ? 'bg-[#FFD93D] text-amber-950 shadow'
                    : age === 'builders' ? 'bg-[#0EA5E9] text-white shadow'
                    : 'bg-[#090E1A] text-cyan-300 shadow border border-cyan-400/50';
          btn.className = `age-switch-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-xs font-extrabold transition flex items-center gap-1.5 whitespace-nowrap ${col}`;
        } else {
          btn.className = 'age-switch-btn px-2.5 sm:px-3 py-1.5 rounded-xl text-xs font-extrabold text-slate-600 hover:bg-white transition flex items-center gap-1.5 whitespace-nowrap';
        }
      });

      document.querySelectorAll('.jump-pill').forEach(btn => {
        const active = btn.dataset.jump === appState.screen;
        btn.className = active
          ? 'jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-sky-600 text-white shadow-sm transition whitespace-nowrap'
          : 'jump-pill px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600 hover:bg-sky-100 transition whitespace-nowrap';
      });

      // Render Side Psychology Panel
      renderPsychologyPanel();

      // Render Phone App Viewport
      const vp = document.getElementById('appViewport');
      if (appState.screen === 'splash') {
        vp.innerHTML = renderSplashHTML(age);
      } else {
        vp.innerHTML = `
          ${renderTopHUD(age)}
          <div class="flex-1 flex flex-col overflow-hidden relative">
            ${appState.screen === 'city' ? renderCityHTML(age, newlyBuiltId) : ''}
            ${appState.screen === 'missions' ? renderMissionsHTML(age) : ''}
            ${appState.screen === 'awards' ? renderAwardsHTML(age) : ''}
            ${appState.screen === 'profile' ? renderProfileHTML(age) : ''}
          </div>
          ${renderBottomNav(age)}
        `;
      }
    }

    /* ---------------- PSYCHOLOGY BREAKDOWN PANEL ---------------- */
    function renderPsychologyPanel() {
      const p = PSYCHOLOGY_DATA[appState.age];
      const panel = document.getElementById('psychologyPanel');
      const isDark = appState.age === 'architects';
      panel.className = `w-full lg:w-[410px] rounded-3xl p-5 shadow-xl border-2 transition-all duration-300 shrink-0 ${p.themeClass}`;

      panel.innerHTML = `
        <div class="flex items-center justify-between gap-2 mb-2">
          <span class="text-[11px] font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-full ${
            isDark ? 'bg-cyan-500/20 text-cyan-300 border border-cyan-400/30' : 'bg-sky-100 text-sky-800'
          }">${p.badge}</span>
          <span class="text-lg">🧠</span>
        </div>
        <h2 class="text-xl font-extrabold mb-3 ${isDark ? 'font-arch-head text-white' : 'text-slate-800'}">${p.title}</h2>

        <!-- Palette Swatches -->
        <div class="flex items-center gap-2 mb-4">
          ${p.swatches.map(s => `
            <div class="flex-1 text-center">
              <div class="h-7 rounded-xl border ${isDark ? 'border-white/20' : 'border-slate-300'} shadow-sm mb-1" style="background:${s.hex}"></div>
              <div class="text-[10px] font-bold ${isDark ? 'text-slate-400' : 'text-slate-500'}">${s.name}</div>
            </div>
          `).join('')}
        </div>

        <!-- 4 Psychology Cards -->
        <div class="space-y-2.5">
          ${p.points.map(pt => `
            <div class="rounded-2xl p-3 border ${
              isDark ? 'bg-slate-900/70 border-slate-700/80' : 'bg-white/80 border-slate-200/80'
            }">
              <div class="font-extrabold text-xs mb-0.5 flex items-center gap-1.5 ${isDark ? 'text-cyan-300' : 'text-slate-800'}">
                <span>${pt.icon}</span><span>${pt.label}</span>
              </div>
              <p class="text-[11.5px] leading-relaxed ${isDark ? 'text-slate-300' : 'text-slate-600'}">${pt.text}</p>
            </div>
          `).join('')}
        </div>
      `;
    }

    /* ---------------- SPLASH SCREEN (3 DISTINCT STYLES) ---------------- */
    function renderSplashHTML(age) {
      if (age === 'sprouts') {
        const cuteBunnySVG = `
          <svg viewBox="0 0 140 140" class="w-full h-full drop-shadow-md">
            <!-- Soft ground shadow -->
            <ellipse cx="70" cy="129" rx="38" ry="7" fill="#34D399" opacity="0.35"/>
            <!-- Fluffy tail -->
            <circle cx="97" cy="113" r="9" fill="#FFFFFF" stroke="#C8956C" stroke-width="2.8"/>
            <!-- Cute tall bunny ears with pastel pink insides -->
            <ellipse cx="48" cy="34" rx="13" ry="28" transform="rotate(-14 48 34)" fill="#FFFDF9" stroke="#C8956C" stroke-width="3.2"/>
            <ellipse cx="48" cy="36" rx="7" ry="18" transform="rotate(-14 48 36)" fill="#FBCFE8"/>
            <ellipse cx="92" cy="35" rx="13" ry="28" transform="rotate(16 92 35)" fill="#FFFDF9" stroke="#C8956C" stroke-width="3.2"/>
            <ellipse cx="92" cy="37" rx="7" ry="18" transform="rotate(16 92 37)" fill="#FBCFE8"/>
            <!-- Chubby bunny body -->
            <ellipse cx="70" cy="105" rx="27" ry="22" fill="#FFFDF9" stroke="#C8956C" stroke-width="3.2"/>
            <ellipse cx="70" cy="108" rx="15" ry="13" fill="#FEF3C7" opacity="0.85"/>
            <!-- Round fluffy head -->
            <ellipse cx="70" cy="68" rx="34" ry="28" fill="#FFFDF9" stroke="#C8956C" stroke-width="3.2"/>
            <!-- Little head fur tuft -->
            <path d="M64 41 Q70 33 76 41" fill="#FFFDF9" stroke="#C8956C" stroke-width="3" stroke-linecap="round"/>
            <!-- Big sparkling kawaii eyes -->
            <circle cx="55" cy="66" r="7.5" fill="#1E293B"/>
            <circle cx="52.5" cy="63.5" r="2.8" fill="#FFFFFF"/>
            <circle cx="57.5" cy="69" r="1.4" fill="#FFFFFF"/>
            <circle cx="85" cy="66" r="7.5" fill="#1E293B"/>
            <circle cx="82.5" cy="63.5" r="2.8" fill="#FFFFFF"/>
            <circle cx="87.5" cy="69" r="1.4" fill="#FFFFFF"/>
            <!-- Rosy cheeks -->
            <ellipse cx="44" cy="75" rx="6.5" ry="4" fill="#FDA4AF" opacity="0.72"/>
            <ellipse cx="96" cy="75" rx="6.5" ry="4" fill="#FDA4AF" opacity="0.72"/>
            <!-- Cute pink nose and sweet bunny smile -->
            <path d="M66 73 Q70 70 74 73 Q70 78 66 73 Z" fill="#FB7185"/>
            <path d="M62 80 Q66 84 70 80 Q74 84 78 80" fill="none" stroke="#78350F" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>
            <!-- Bright orange carrot held in paws -->
            <path d="M70 98 C66 91 61 93 65 99" fill="#4ADE80" stroke="#16A34A" stroke-width="1.8" stroke-linejoin="round"/>
            <path d="M70 98 C69 89 74 90 73 98" fill="#22C55E" stroke="#16A34A" stroke-width="1.8" stroke-linejoin="round"/>
            <path d="M70 98 C75 91 79 94 75 99" fill="#4ADE80" stroke="#16A34A" stroke-width="1.8" stroke-linejoin="round"/>
            <path d="M62 99 Q70 96 78 99 L72 119 Q70 122 68 119 Z" fill="#FB923C" stroke="#EA580C" stroke-width="2.2" stroke-linejoin="round"/>
            <line x1="65" y1="105" x2="71" y2="105" stroke="#FED7AA" stroke-width="1.8" stroke-linecap="round"/>
            <line x1="68" y1="111" x2="74" y2="111" stroke="#FED7AA" stroke-width="1.8" stroke-linecap="round"/>
            <!-- Little paws hugging the carrot -->
            <ellipse cx="57" cy="105" rx="8" ry="5.8" transform="rotate(20 57 105)" fill="#FFFDF9" stroke="#C8956C" stroke-width="2.8"/>
            <ellipse cx="83" cy="105" rx="8" ry="5.8" transform="rotate(-20 83 105)" fill="#FFFDF9" stroke="#C8956C" stroke-width="2.8"/>
            <!-- Cute round bunny feet -->
            <ellipse cx="53" cy="124" rx="10" ry="6.5" fill="#FFFDF9" stroke="#C8956C" stroke-width="2.8"/>
            <ellipse cx="53" cy="124.5" rx="4.5" ry="2.8" fill="#FBCFE8"/>
            <ellipse cx="87" cy="124" rx="10" ry="6.5" fill="#FFFDF9" stroke="#C8956C" stroke-width="2.8"/>
            <ellipse cx="87" cy="124.5" rx="4.5" ry="2.8" fill="#FBCFE8"/>
          </svg>
        `;
        return `
          <div class="flex-1 flex flex-col justify-between p-6 text-center bg-gradient-to-b from-[#6EC6FF] via-[#BAE6FD] to-[#6BCB77] font-sprouts screen-anim">
            <div class="flex justify-between items-center">
              <span class="bg-white/90 text-emerald-700 text-xs font-bold px-3 py-1 rounded-full shadow">🛡️ Kid-Safe</span>
              <button onclick="openParentGate()" class="w-10 h-10 rounded-full bg-white/85 text-slate-700 shadow flex items-center justify-center">🔒</button>
            </div>
            <div class="flex flex-col items-center">
              <div class="animate-float w-40 h-40 mb-2">${cuteBunnySVG}</div>
              <h1 class="text-4xl font-bold text-white drop-shadow-[0_4px_0_rgba(2,132,199,0.45)] mb-1">Little Sprouts</h1>
              <p class="text-base font-semibold text-sky-900 bg-white/85 px-4 py-1.5 rounded-full shadow-sm">Tap, Play &amp; Smile! 🌈</p>
            </div>
            <button onclick="jumpScreen('city')" class="btn-sprouts w-full py-5 bg-[#FFD93D] text-amber-950 text-2xl font-bold">
              ▶ Play!
            </button>
          </div>
        `;
      }
      if (age === 'builders') {
        return `
          <div class="flex-1 flex flex-col justify-between p-6 text-center bg-gradient-to-b from-[#0EA5E9] via-[#38BDF8] to-[#22C55E] font-builders-body screen-anim">
            <div class="flex justify-between items-center">
              <span class="bg-white border-2 border-slate-800 text-slate-900 text-xs font-extrabold px-3 py-1 rounded-full">🔥 3-Day Streak</span>
              <button onclick="openParentGate()" class="w-10 h-10 rounded-xl bg-white border-2 border-slate-800 flex items-center justify-center shadow">🔒</button>
            </div>
            <div class="flex flex-col items-center">
              <div class="animate-float w-36 h-36 mb-3">${LANDMARKS_BY_AGE.builders[0].svg}</div>
              <span class="bg-[#F59E0B] border-2 border-slate-800 text-slate-900 text-xs font-black px-3 py-0.5 rounded-full uppercase mb-1">Ages 5–10 Adventure</span>
              <h1 class="font-builders-head text-4xl font-extrabold text-white drop-shadow-[0_3px_0_#1E293B] mb-1">Junior Builders</h1>
              <p class="text-sm font-extrabold text-slate-900 bg-white/90 border-2 border-slate-800 px-4 py-1.5 rounded-2xl">Complete Quests &amp; Build Your Town! 🚀</p>
            </div>
            <button onclick="jumpScreen('city')" class="btn-builders w-full py-4 bg-[#F59E0B] text-slate-900 text-xl font-extrabold">
              🚀 ENTER ADVENTURE TOWN
            </button>
          </div>
        `;
      }
      return `
        <div class="flex-1 flex flex-col justify-between p-6 text-center cyber-grid-bg text-slate-100 font-arch-body screen-anim">
          <div class="flex justify-between items-center">
            <span class="font-arch-mono text-[10px] px-2.5 py-1 rounded-lg bg-emerald-500/15 border border-emerald-400/40 text-emerald-300">SHIELD: ACTIVE</span>
            <button onclick="openParentGate()" class="w-9 h-9 rounded-xl glass-arch text-slate-200 flex items-center justify-center">🔒</button>
          </div>
          <div class="flex flex-col items-center">
            <div class="animate-float w-36 h-36 mb-3">${LANDMARKS_BY_AGE.architects[0].svg}</div>
            <span class="font-arch-mono text-[10px] tracking-widest text-cyan-400 uppercase mb-1">SMART METROPOLIS // AGES 10–15</span>
            <h1 class="font-arch-head text-3xl font-bold text-white tracking-tight mb-2">Young Architects</h1>
            <p class="text-xs text-slate-300 max-w-[260px]">Engineer a sustainable cyber-safe metropolis through STEM, logic &amp; digital defense ops.</p>
          </div>
          <button onclick="jumpScreen('city')" class="btn-architects w-full py-3.5 bg-gradient-to-r from-cyan-500/30 to-purple-500/30 text-cyan-200 text-base font-bold tracking-wide">
            INITIALIZE METROPOLIS →
          </button>
        </div>
      `;
    }

    /* ---------------- TOP HUD (3 DISTINCT STYLES) ---------------- */
    function renderTopHUD(age) {
      const d = curData();
      if (age === 'sprouts') {
        return `
          <div class="px-3.5 py-2 bg-[#FFFDF2] border-b-4 border-amber-200/70 flex items-center justify-between font-sprouts shrink-0">
            <div class="flex items-center gap-2">
              <div class="flex items-center gap-1.5 bg-[#FFD93D] border-2 border-white px-3 py-1 rounded-full shadow-sm">
                <span class="text-lg">🪙</span>
                <span class="text-lg font-bold text-amber-950">${d.coins}</span>
              </div>
              <div class="flex items-center gap-1 bg-rose-100 border-2 border-white px-2.5 py-1 rounded-full shadow-sm">
                <span class="text-base">⭐</span>
                <span class="text-base font-bold text-rose-700">${d.stars}</span>
              </div>
            </div>
            <button onclick="openParentGate()" class="w-9 h-9 rounded-full bg-slate-100 text-slate-500 flex items-center justify-center text-sm" title="Parent Zone">🔒</button>
          </div>
        `;
      }
      if (age === 'builders') {
        const lvl = 1 + Math.floor(d.stars / 3);
        return `
          <div class="px-3 py-2 bg-white border-b-2 border-slate-800 flex items-center justify-between gap-1.5 font-builders-body shrink-0">
            <div class="flex items-center gap-1.5">
              <span class="bg-[#8B5CF6] text-white border-2 border-slate-800 font-builders-head font-extrabold text-xs px-2.5 py-0.5 rounded-xl">LVL ${lvl}</span>
              <span class="bg-[#FEF3C7] border-2 border-slate-800 text-amber-900 font-extrabold text-xs px-2 py-0.5 rounded-xl">🪙 ${d.coins}</span>
              <span class="bg-[#E0F2FE] border-2 border-slate-800 text-sky-900 font-extrabold text-xs px-2 py-0.5 rounded-xl">⭐ ${d.stars}</span>
            </div>
            <button onclick="openParentGate()" class="w-8 h-8 rounded-xl bg-indigo-100 border-2 border-slate-800 flex items-center justify-center text-xs" title="Parent Zone">🔒</button>
          </div>
        `;
      }
      const rank = 1 + Math.floor(d.stars / 3);
      return `
        <div class="px-3 py-2 bg-[#0D1424] border-b border-cyan-500/25 flex items-center justify-between gap-1.5 shrink-0">
          <div class="flex items-center gap-1.5 font-arch-mono text-[11px]">
            <span class="px-2 py-0.5 rounded-lg bg-purple-500/20 border border-purple-400/40 text-purple-300 font-bold">RNK ${rank}</span>
            <span class="px-2 py-0.5 rounded-lg bg-cyan-500/15 border border-cyan-400/40 text-cyan-300 font-bold">⚡ ${d.coins}</span>
            <span class="px-2 py-0.5 rounded-lg bg-amber-500/15 border border-amber-400/40 text-amber-300 font-bold">★ ${d.stars}</span>
          </div>
          <button onclick="openParentGate()" class="w-8 h-8 rounded-lg glass-arch text-slate-300 hover:text-cyan-300 flex items-center justify-center text-xs" title="Parent Zone">🔒</button>
        </div>
      `;
    }

    /* ---------------- CITY MAP (3 COMPLETELY DIFFERENT WORLDS) ---------------- */
    function renderCityHTML(age, newlyBuiltId) {
      const d = curData();
      const items = LANDMARKS_BY_AGE[age];
      const builtCount = d.builtIds.length;

      const plotsHTML = items.map(item => {
        const isBuilt = d.builtIds.includes(item.id);
        const canAfford = d.coins >= item.cost;
        const popAnim = newlyBuiltId === item.id ? 'animate-pop-build' : '';

        if (isBuilt) {
          const size = age === 'sprouts' ? 'w-[86px] h-[86px]' : 'w-[74px] h-[74px]';
          const pill = age === 'architects'
            ? 'bg-slate-900/90 text-cyan-300 border border-cyan-500/40 font-arch-mono text-[9px]'
            : age === 'builders'
            ? 'bg-white text-slate-900 border-2 border-slate-800 font-builders-head text-[10px]'
            : 'bg-white text-sky-900 border-2 border-amber-200 font-sprouts text-[11px]';
          return `
            <button onclick="tapBuiltLandmark('${item.id}')" class="city-plot focus:outline-none" style="left:${item.x}%; top:${item.y}%;">
              <div id="built-${item.id}" class="flex flex-col items-center ${popAnim}">
                <div class="${size}">${item.svg}</div>
                <span class="-mt-1 px-2 py-0.5 rounded-full shadow whitespace-nowrap font-bold ${pill}">${item.name}</span>
              </div>
            </button>
          `;
        }

        // Locked Plot Style per Age Group
        if (age === 'sprouts') {
          return `
            <button onclick="openBuildSheet('${item.id}')" class="city-plot focus:outline-none" style="left:${item.x}%; top:${item.y}%;">
              <div class="flex flex-col items-center">
                <div class="animate-float w-16 h-16 rounded-full border-4 border-white flex flex-col items-center justify-center font-sprouts ${
                  canAfford ? 'bg-[#FFD93D] text-amber-950 glow-gold' : 'bg-white/90 text-emerald-700 shadow'
                }">
                  <span class="text-2xl font-bold leading-none">+</span>
                  <span class="text-xs font-bold leading-none mt-0.5">🪙${item.cost}</span>
                </div>
                <span class="mt-1 bg-white/90 text-slate-700 font-sprouts text-[11px] font-bold px-2.5 py-0.5 rounded-full shadow-sm whitespace-nowrap">${item.name}</span>
              </div>
            </button>
          `;
        }
        if (age === 'builders') {
          return `
            <button onclick="openBuildSheet('${item.id}')" class="city-plot focus:outline-none" style="left:${item.x}%; top:${item.y}%;">
              <div class="flex flex-col items-center">
                <div class="animate-float w-13 h-13 px-2.5 py-1.5 rounded-2xl border-2 border-slate-800 flex flex-col items-center justify-center font-builders-head ${
                  canAfford ? 'bg-[#F59E0B] text-slate-900 glow-gold' : 'bg-white/90 text-slate-700 shadow'
                }">
                  <span class="text-base font-extrabold leading-none">+</span>
                  <span class="text-[10px] font-extrabold leading-none">🪙${item.cost}</span>
                </div>
                <span class="mt-0.5 bg-slate-900/80 text-white font-builders-body text-[9px] font-bold px-2 py-0.5 rounded-full whitespace-nowrap">${item.name}</span>
              </div>
            </button>
          `;
        }
        return `
          <button onclick="openBuildSheet('${item.id}')" class="city-plot focus:outline-none" style="left:${item.x}%; top:${item.y}%;">
            <div class="flex flex-col items-center">
              <div class="animate-float w-12 h-12 rounded-xl flex flex-col items-center justify-center font-arch-mono ${
                canAfford
                  ? 'bg-cyan-500/25 border border-cyan-400 text-cyan-200 glow-neon'
                  : 'bg-slate-900/80 border border-slate-600 text-slate-400'
              }">
                <span class="text-base font-bold leading-none">+</span>
                <span class="text-[9px] font-bold leading-none mt-0.5">⚡${item.cost}</span>
              </div>
              <span class="mt-1 bg-slate-900/90 border border-slate-700 text-slate-200 font-arch-mono text-[8.5px] px-1.5 py-0.5 rounded whitespace-nowrap">${item.name}</span>
            </div>
          </button>
        `;
      }).join('');

      if (age === 'sprouts') {
        return `
          <div class="flex-1 relative overflow-hidden bg-gradient-to-b from-[#6EC6FF] via-[#BAE6FD] to-[#6BCB77] screen-anim">
            <!-- Smiling Sun & Puffy Clouds -->
            <div class="absolute top-3 right-4 w-14 h-14 pointer-events-none">
              <svg viewBox="0 0 100 100" class="w-full h-full">
                <circle cx="50" cy="50" r="32" fill="#FFD93D" stroke="#FFF" stroke-width="5"/>
                <circle cx="40" cy="46" r="3.5" fill="#7C2D12"/><circle cx="60" cy="46" r="3.5" fill="#7C2D12"/>
                <path d="M40 57 Q50 66 60 57" fill="none" stroke="#7C2D12" stroke-width="3.5" stroke-linecap="round"/>
              </svg>
            </div>
            <svg class="cloud-a absolute top-5 left-0 w-24 opacity-95 pointer-events-none" viewBox="0 0 140 60">
              <path d="M25 50 H115 A18 18 0 0 0 115 16 A24 24 0 0 0 72 8 A22 22 0 0 0 32 18 A16 16 0 0 0 25 50Z" fill="#FFF"/>
            </svg>
            <!-- Soft Pastel Hills -->
            <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 400 600" preserveAspectRatio="none">
              <path d="M0 175 Q120 120 250 170 T400 155 L400 600 L0 600 Z" fill="#A7F3D0"/>
              <path d="M0 320 Q180 270 400 315 L400 600 L0 600 Z" fill="#6BCB77"/>
            </svg>
            <div class="absolute top-2.5 left-3 z-20 bg-white/95 px-3 py-1 rounded-full shadow font-sprouts text-xs font-bold text-emerald-700">
              🏡 ${builtCount}/${items.length} Built!
            </div>
            <div class="absolute inset-0 z-10">${plotsHTML}</div>
            <div id="factToast" class="hidden absolute bottom-3 left-3 right-3 z-30 bg-white border-4 border-[#FFD93D] rounded-3xl p-3 shadow-xl font-sprouts text-sm font-bold text-slate-800 text-center sheet-anim"></div>
          </div>
        `;
      }

      if (age === 'builders') {
        const xpPct = Math.min(100, ((d.stars % 3) / 3) * 100);
        return `
          <div class="flex-1 relative overflow-hidden bg-gradient-to-b from-[#38BDF8] via-[#7DD3FC] to-[#22C55E] screen-anim">
            <!-- Top Adventure XP & Streak Strip -->
            <div class="absolute top-2 left-2.5 right-2.5 z-20 flex items-center justify-between gap-2 pointer-events-none">
              <div class="bg-white/95 border-2 border-slate-800 rounded-2xl px-2.5 py-1 flex-1 shadow-sm">
                <div class="flex justify-between text-[9px] font-extrabold text-slate-700 mb-0.5">
                  <span>TOWN XP</span><span>${builtCount}/${items.length} Landmarks</span>
                </div>
                <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
                  <div class="h-full bg-gradient-to-r from-[#F59E0B] to-[#EC4899]" style="width:${Math.max(15, xpPct)}%"></div>
                </div>
              </div>
              <div class="bg-[#F59E0B] border-2 border-slate-800 text-slate-900 font-builders-head font-extrabold text-[10px] px-2.5 py-1.5 rounded-2xl shadow-sm shrink-0">
                🔥 3-Day
              </div>
            </div>
            <!-- Winding Adventure Path -->
            <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 400 600" preserveAspectRatio="none">
              <path d="M0 160 Q140 115 260 155 T400 140 L400 600 L0 600 Z" fill="#86EFAC"/>
              <path d="M0 290 Q170 245 400 285 L400 600 L0 600 Z" fill="#4ADE80"/>
              <path d="M195 155 C75 230, 325 310, 180 410 C80 480, 290 520, 200 605" fill="none" stroke="#FDE68A" stroke-width="32" stroke-linecap="round"/>
              <path d="M195 155 C75 230, 325 310, 180 410 C80 480, 290 520, 200 605" fill="none" stroke="#FFFBEB" stroke-width="14" stroke-dasharray="14 14" stroke-linecap="round"/>
            </svg>
            <div class="absolute inset-0 z-10">${plotsHTML}</div>
            <div id="factToast" class="hidden absolute bottom-3 left-3 right-3 z-30 bg-white border-2 border-slate-800 rounded-2xl p-3 shadow-xl font-builders-body text-xs font-extrabold text-slate-800 sheet-anim"></div>
          </div>
        `;
      }

      // AGES 10-15: FUTURISTIC SMART METROPOLIS BLUEPRINT
      const cleanEnergy = Math.min(100, 20 + builtCount * 10);
      const cyberShield = Math.min(100, 35 + d.missionsDone.habits * 20);
      const knowIndex = Math.min(100, 25 + (d.missionsDone.alphabet + d.missionsDone.numbers) * 15);
      return `
        <div class="flex-1 relative overflow-hidden cyber-grid-bg screen-anim">
          <!-- Telemetry HUD -->
          <div class="absolute top-2 left-2.5 right-2.5 z-20 glass-arch rounded-2xl p-2 grid grid-cols-3 gap-2 pointer-events-none">
            <div>
              <div class="font-arch-mono text-[8.5px] text-cyan-300 flex justify-between"><span>ENERGY</span><span>${cleanEnergy}%</span></div>
              <div class="h-1.5 bg-slate-800 rounded-full mt-0.5 overflow-hidden"><div class="h-full bg-cyan-400" style="width:${cleanEnergy}%"></div></div>
            </div>
            <div>
              <div class="font-arch-mono text-[8.5px] text-emerald-300 flex justify-between"><span>SHIELD</span><span>${cyberShield}%</span></div>
              <div class="h-1.5 bg-slate-800 rounded-full mt-0.5 overflow-hidden"><div class="h-full bg-emerald-400" style="width:${cyberShield}%"></div></div>
            </div>
            <div>
              <div class="font-arch-mono text-[8.5px] text-purple-300 flex justify-between"><span>KNOWLEDGE</span><span>${knowIndex}%</span></div>
              <div class="h-1.5 bg-slate-800 rounded-full mt-0.5 overflow-hidden"><div class="h-full bg-purple-400" style="width:${knowIndex}%"></div></div>
            </div>
          </div>
          <!-- Subtle Isometric Energy Lines -->
          <svg class="absolute inset-0 w-full h-full pointer-events-none opacity-40" viewBox="0 0 400 600" preserveAspectRatio="none">
            <polyline points="96,444 200,252 304,444" fill="none" stroke="#06B6D4" stroke-width="1.5" stroke-dasharray="6 4"/>
            <polyline points="88,156 200,252 312,156" fill="none" stroke="#A855F7" stroke-width="1.5" stroke-dasharray="6 4"/>
          </svg>
          <div class="absolute inset-0 z-10">${plotsHTML}</div>
          <div id="factToast" class="hidden absolute bottom-3 left-3 right-3 z-30 glass-arch border border-cyan-400/50 rounded-2xl p-3 shadow-2xl font-arch-mono text-[11px] text-cyan-200 sheet-anim"></div>
        </div>
      `;
    }

    /* ---------------- MISSIONS HUB (3 DISTINCT STYLES) ---------------- */
    function renderMissionsHTML(age) {
      const list = MISSION_META[age];
      const d = curData();

      if (age === 'sprouts') {
        return `
          <div class="flex-1 overflow-y-auto app-scroll p-4 bg-[#FFFDF2] font-sprouts screen-anim">
            <h2 class="text-2xl font-bold text-sky-900 text-center mb-3">Let's Play! 🎉</h2>
            <div class="grid grid-cols-2 gap-3.5">
              ${list.map(m => `
                <button onclick="startMission('${m.id}')" class="btn-sprouts ${m.bg} p-4 flex flex-col items-center justify-center text-center min-h-[145px]">
                  <span class="text-5xl mb-2">${m.icon}</span>
                  <span class="text-lg font-bold leading-tight">${m.title}</span>
                  <span class="mt-1.5 bg-white/30 text-xs px-2.5 py-0.5 rounded-full">+15 🪙</span>
                </button>
              `).join('')}
            </div>
          </div>
        `;
      }

      if (age === 'builders') {
        return `
          <div class="flex-1 overflow-y-auto app-scroll p-4 bg-[#F0F9FF] font-builders-body screen-anim">
            <div class="flex items-center justify-between mb-3">
              <h2 class="font-builders-head text-2xl font-extrabold text-slate-900">Adventure Quests</h2>
              <span class="bg-[#F59E0B] border-2 border-slate-800 text-slate-900 text-[10px] font-black px-2.5 py-0.5 rounded-full">+15 🪙 / Quest</span>
            </div>
            <div class="space-y-3">
              ${list.map(m => `
                <button onclick="startMission('${m.id}')" class="btn-builders w-full ${m.bg} p-3.5 flex items-center gap-3 text-left">
                  <span class="w-12 h-12 rounded-2xl bg-white/25 flex items-center justify-center text-3xl shrink-0">${m.icon}</span>
                  <div class="flex-1">
                    <div class="font-builders-head font-extrabold text-base leading-tight">${m.title}</div>
                    <div class="text-[11px] font-bold opacity-90">Completed: ${d.missionsDone[m.id]}× • +3 ⭐</div>
                  </div>
                  <span class="font-black text-lg">▶</span>
                </button>
              `).join('')}
            </div>
          </div>
        `;
      }

      return `
        <div class="flex-1 overflow-y-auto app-scroll p-4 cyber-grid-bg text-slate-100 font-arch-body screen-anim">
          <div class="flex items-center justify-between mb-3">
            <div>
              <div class="font-arch-mono text-[10px] text-cyan-400">STRATEGIC OPS // ACTIVE</div>
              <h2 class="font-arch-head text-xl font-bold text-white">Mission Modules</h2>
            </div>
            <span class="font-arch-mono text-[10px] px-2 py-1 rounded-lg bg-cyan-500/15 border border-cyan-400/40 text-cyan-300">+15 ⚡</span>
          </div>
          <div class="space-y-2.5">
            ${list.map(m => `
              <button onclick="startMission('${m.id}')" class="btn-architects w-full glass-arch ${m.accent} p-3.5 flex items-center gap-3 text-left">
                <span class="w-11 h-11 rounded-xl bg-slate-900/90 border border-white/10 flex items-center justify-center text-2xl shrink-0">${m.icon}</span>
                <div class="flex-1 min-w-0">
                  <div class="font-arch-head font-bold text-sm text-white leading-tight">${m.title}</div>
                  <div class="font-arch-mono text-[10px] text-slate-400 mt-0.5">RUNS: ${d.missionsDone[m.id]} // REWARD: +15⚡ +3★</div>
                </div>
                <span class="font-arch-mono text-xs text-cyan-300">EXEC →</span>
              </button>
            `).join('')}
          </div>
        </div>
      `;
    }

    /* ---------------- AWARDS / STICKERS / RANK ---------------- */
    function renderAwardsHTML(age) {
      const d = curData();
      const totalBuilt = d.builtIds.length;
      const totalLandmarks = LANDMARKS_BY_AGE[age].length;
      const badges = [
        { icon: '🏡', name: age === 'architects' ? 'Grid Pioneer' : 'First Builder', ok: totalBuilt >= 1 },
        { icon: '🔤', name: age === 'architects' ? 'STEM Analyst' : 'Word Star', ok: d.missionsDone.alphabet >= 1 },
        { icon: '🔢', name: age === 'architects' ? 'Logic Coder' : 'Math Hero', ok: d.missionsDone.numbers >= 1 },
        { icon: '🛡️', name: age === 'architects' ? 'Cyber Defender' : 'Kind Heart', ok: d.missionsDone.habits >= 1 }
      ];

      if (age === 'architects') {
        return `
          <div class="flex-1 overflow-y-auto app-scroll p-4 cyber-grid-bg text-slate-100 font-arch-body space-y-3 screen-anim">
            <div class="glass-arch rounded-2xl p-3.5 border border-cyan-500/30">
              <div class="font-arch-mono text-[10px] text-cyan-400">METROPOLIS COMPLETION</div>
              <div class="flex justify-between items-baseline mt-1 mb-1.5">
                <span class="font-arch-head text-lg font-bold">Architect Rank</span>
                <span class="font-arch-mono text-sm text-cyan-300">${totalBuilt}/${totalLandmarks} Nodes</span>
              </div>
              <div class="h-2 bg-slate-800 rounded-full overflow-hidden"><div class="h-full bg-gradient-to-r from-cyan-400 to-purple-500" style="width:${Math.round((totalBuilt/totalLandmarks)*100)}%"></div></div>
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              ${badges.map(b => `
                <div class="glass-arch rounded-2xl p-3 text-center border ${b.ok ? 'border-emerald-400/50' : 'border-slate-700 opacity-50'}">
                  <div class="text-3xl mb-1">${b.icon}</div>
                  <div class="font-arch-head text-xs font-bold text-white">${b.name}</div>
                  <div class="font-arch-mono text-[9px] mt-1 ${b.ok ? 'text-emerald-400' : 'text-slate-500'}">${b.ok ? 'UNLOCKED' : 'LOCKED'}</div>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      const isSprouts = age === 'sprouts';
      return `
        <div class="flex-1 overflow-y-auto app-scroll p-4 ${isSprouts ? 'bg-[#FFFDF2] font-sprouts' : 'bg-[#F0F9FF] font-builders-body'} space-y-3.5 screen-anim">
          <div class="bg-white rounded-3xl p-4 ${isSprouts ? 'border-4 border-amber-200' : 'card-builders'} text-center">
            <div class="text-3xl mb-1">${isSprouts ? '🌟' : '🏆'}</div>
            <div class="font-bold text-lg text-slate-800">${isSprouts ? 'My Stickers!' : 'Adventure Badges'}</div>
            <div class="text-xs font-bold text-slate-500">${totalBuilt} of ${totalLandmarks} Built</div>
          </div>
          <div class="grid grid-cols-2 gap-3">
            ${badges.map(b => `
              <div class="bg-white rounded-3xl p-3.5 text-center ${isSprouts ? 'border-4 border-sky-100' : 'card-builders'} ${b.ok ? '' : 'opacity-50 grayscale'}">
                <div class="text-4xl mb-1">${b.icon}</div>
                <div class="font-bold text-sm text-slate-800">${b.name}</div>
                <div class="text-[10px] font-extrabold mt-1 ${b.ok ? 'text-emerald-600' : 'text-slate-400'}">${b.ok ? '✓ Earned!' : 'Locked'}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    /* ---------------- PROFILE TAB (FOR 5-10 & 10-15) ---------------- */
    function renderProfileHTML(age) {
      const isArch = age === 'architects';
      return `
        <div class="flex-1 overflow-y-auto app-scroll p-4 ${isArch ? 'cyber-grid-bg text-slate-100 font-arch-body' : 'bg-[#F0F9FF] text-slate-800 font-builders-body'} space-y-3 screen-anim">
          <div class="${isArch ? 'glass-arch border border-cyan-500/30' : 'bg-white card-builders'} rounded-3xl p-4 flex items-center gap-3">
            <div class="w-14 h-14 rounded-2xl ${isArch ? 'bg-cyan-500/20 border border-cyan-400/40' : 'bg-amber-200 border-2 border-slate-800'} flex items-center justify-center text-3xl">
              ${isArch ? '🧑‍🚀' : '🦁'}
            </div>
            <div>
              <div class="font-extrabold text-lg">${isArch ? 'Architect_01' : 'Leo the Builder'}</div>
              <div class="text-xs ${isArch ? 'text-cyan-300 font-arch-mono' : 'text-sky-600 font-bold'}">${isArch ? 'AGES 10–15 // CYBER MODE' : 'Ages 5–10 • Adventure Mode'}</div>
            </div>
          </div>
          <div class="${isArch ? 'glass-arch' : 'bg-white card-builders'} rounded-3xl p-4 space-y-2">
            <div class="font-bold text-xs mb-1">Switch Age Interface</div>
            <button onclick="switchAgeGroup('sprouts')" class="w-full py-2 px-3 rounded-xl text-left text-xs font-bold ${isArch ? 'bg-slate-800 hover:bg-slate-700' : 'bg-amber-50 border border-amber-200'}">🐣 1–5 yrs: Little Sprouts</button>
            <button onclick="switchAgeGroup('builders')" class="w-full py-2 px-3 rounded-xl text-left text-xs font-bold ${isArch ? 'bg-slate-800 hover:bg-slate-700' : 'bg-sky-100 border border-sky-300'}">🚀 5–10 yrs: Junior Builders</button>
            <button onclick="switchAgeGroup('architects')" class="w-full py-2 px-3 rounded-xl text-left text-xs font-bold ${isArch ? 'bg-cyan-500/25 border border-cyan-400/50 text-cyan-200' : 'bg-slate-100 border border-slate-200'}">⚡ 10–15 yrs: Young Architects</button>
          </div>
        </div>
      `;
    }

    /* ---------------- BOTTOM NAVIGATION (3 DISTINCT STYLES) ---------------- */
    function renderBottomNav(age) {
      if (age === 'sprouts') {
        const tabs = [
          { id: 'city', icon: '🏡', label: 'City' },
          { id: 'missions', icon: '🎮', label: 'Play' },
          { id: 'awards', icon: '⭐', label: 'Stickers' }
        ];
        return `
          <nav class="px-3 py-2 bg-[#FFFDF2] border-t-4 border-amber-200/70 grid grid-cols-3 gap-2 font-sprouts shrink-0">
            ${tabs.map(t => `
              <button onclick="jumpScreen('${t.id}')" class="py-2 rounded-3xl flex flex-col items-center transition ${
                appState.screen === t.id ? 'bg-[#FFD93D] text-amber-950 scale-105 shadow' : 'bg-white text-slate-500 border-2 border-amber-100'
              }">
                <span class="text-2xl leading-none">${t.icon}</span>
                <span class="text-xs font-bold mt-0.5">${t.label}</span>
              </button>
            `).join('')}
          </nav>
        `;
      }

      if (age === 'builders') {
        const tabs = [
          { id: 'city', icon: '🏘️', label: 'Town' },
          { id: 'missions', icon: '🗺️', label: 'Quests' },
          { id: 'awards', icon: '🏆', label: 'Badges' },
          { id: 'profile', icon: '🦁', label: 'Profile' }
        ];
        return `
          <nav class="px-2 py-1.5 bg-white border-t-2 border-slate-800 grid grid-cols-4 gap-1 font-builders-head shrink-0">
            ${tabs.map(t => `
              <button onclick="jumpScreen('${t.id}')" class="py-1.5 rounded-2xl flex flex-col items-center transition ${
                appState.screen === t.id ? 'bg-[#0EA5E9] text-white border-2 border-slate-800' : 'text-slate-500'
              }">
                <span class="text-lg leading-none">${t.icon}</span>
                <span class="text-[11px] font-bold mt-0.5">${t.label}</span>
              </button>
            `).join('')}
          </nav>
        `;
      }

      const tabs = [
        { id: 'city', icon: '🌐', label: 'Metropolis' },
        { id: 'missions', icon: '⚡', label: 'Ops' },
        { id: 'awards', icon: '💠', label: 'Rank' },
        { id: 'profile', icon: '👤', label: 'Profile' }
      ];
      return `
        <div class="px-3 pb-2 pt-1 bg-[#090E1A] shrink-0">
          <nav class="glass-arch rounded-2xl px-1.5 py-1.5 grid grid-cols-4 gap-1 font-arch-mono">
            ${tabs.map(t => `
              <button onclick="jumpScreen('${t.id}')" class="py-1.5 rounded-xl flex flex-col items-center transition ${
                appState.screen === t.id ? 'bg-cyan-500/20 text-cyan-300 border border-cyan-400/40' : 'text-slate-400 hover:text-slate-200'
              }">
                <span class="text-base leading-none">${t.icon}</span>
                <span class="text-[9px] font-bold mt-0.5">${t.label}</span>
              </button>
            `).join('')}
          </nav>
        </div>
      `;
    }

    /* =========================================================
       9. BUILDING UNLOCK SHEET & TAP FUN FACTS
       ========================================================= */
    let selectedBuildId = null;

    function openBuildSheet(id) {
      const age = appState.age;
      SoundFX.tap(age);
      const item = LANDMARKS_BY_AGE[age].find(x => x.id === id);
      if (!item) return;
      selectedBuildId = id;
      const d = curData();
      const canAfford = d.coins >= item.cost;
      const isArch = age === 'architects';
      const unit = isArch ? '⚡ Credits' : '🪙 Coins';

      const card = document.getElementById('buildSheetCard');
      card.className = `sheet-anim rounded-t-[32px] p-5 pb-6 shadow-2xl text-center ${
        isArch ? 'bg-[#111827] border-t border-cyan-500/40 text-white font-arch-body'
               : age === 'builders' ? 'bg-white border-t-4 border-slate-800 text-slate-900 font-builders-body'
               : 'bg-[#FFFDF2] border-t-4 border-[#FFD93D] text-slate-800 font-sprouts'
      }`;

      const btnClass = isArch ? 'btn-architects bg-cyan-500/25 text-cyan-200'
                     : age === 'builders' ? 'btn-builders bg-[#22C55E] text-white'
                     : 'btn-sprouts bg-[#6BCB77] text-white';

      card.innerHTML = `
        <div class="w-12 h-1.5 bg-slate-400/40 rounded-full mx-auto mb-3"></div>
        <div class="w-28 h-28 mx-auto mb-2">${item.svg}</div>
        <h3 class="text-2xl font-extrabold mb-1">${item.name}</h3>
        <p class="text-xs opacity-75 mb-4">${canAfford ? `Ready to construct for ${item.cost} ${unit}!` : `Need ${item.cost - d.coins} more ${unit} from Missions!`}</p>
        ${
          canAfford
            ? `<button onclick="confirmBuild()" class="${btnClass} w-full py-3.5 text-base font-bold mb-2">Build Now! (${item.cost} ${unit})</button>`
            : `<button onclick="closeBuildSheet(); jumpScreen('missions');" class="${btnClass} w-full py-3.5 text-base font-bold mb-2">Play Missions to Earn ${unit} →</button>`
        }
        <button onclick="closeBuildSheet()" class="w-full py-2 text-xs font-bold opacity-60">Close</button>
      `;
      document.getElementById('buildSheetOverlay').classList.remove('hidden');
    }

    function closeBuildSheet() {
      document.getElementById('buildSheetOverlay').classList.add('hidden');
      selectedBuildId = null;
    }

    function confirmBuild() {
      const age = appState.age;
      const d = curData();
      const item = LANDMARKS_BY_AGE[age].find(x => x.id === selectedBuildId);
      if (!item || d.coins < item.cost || d.builtIds.includes(item.id)) return;

      d.coins -= item.cost;
      d.builtIds.push(item.id);
      closeBuildSheet();
      SoundFX.celebrate(age);
      renderAll(item.id);
      Confetti.burst(65, item.x / 100, item.y / 100, age);
      showFactToast(item.fact);
    }

    let toastTimer = null;
    function tapBuiltLandmark(id) {
      const age = appState.age;
      const item = LANDMARKS_BY_AGE[age].find(x => x.id === id);
      if (!item) return;
      SoundFX.correct(age);
      const el = document.getElementById(`built-${id}`);
      if (el) {
        el.classList.remove('animate-joy-bounce');
        void el.offsetWidth;
        el.classList.add('animate-joy-bounce');
      }
      showFactToast(item.fact);
    }

    function showFactToast(text) {
      const el = document.getElementById('factToast');
      if (!el) return;
      el.textContent = text;
      el.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => { if (el) el.classList.add('hidden'); }, 4500);
    }

    /* =========================================================
       10. PLAYABLE 3-QUESTION MISSION ENGINE (AGE-ADAPTIVE)
       ========================================================= */
    let activeMission = { catId: 'alphabet', step: 0, qs: [], locked: false };

    function startMission(catId) {
      const age = appState.age;
      SoundFX.tap(age);
      activeMission = { catId, step: 0, qs: [...QUESTIONS[age][catId]], locked: false };
      document.getElementById('missionPlayOverlay').classList.remove('hidden');
      renderMissionPlayStep();
    }

    function renderMissionPlayStep() {
      const age = appState.age;
      const isArch = age === 'architects';
      const q = activeMission.qs[activeMission.step];
      const meta = MISSION_META[age].find(m => m.id === activeMission.catId);
      activeMission.locked = false;

      const overlay = document.getElementById('missionPlayOverlay');
      overlay.className = `absolute inset-0 z-40 flex flex-col screen-anim ${
        isArch ? 'cyber-grid-bg text-white font-arch-body'
               : age === 'builders' ? 'bg-[#F0F9FF] text-slate-900 font-builders-body'
               : 'bg-[#FFFDF2] text-slate-800 font-sprouts'
      }`;

      const optBtnClass = isArch
        ? 'btn-architects glass-arch text-slate-100 py-3.5 px-3 text-sm font-bold'
        : age === 'builders'
        ? 'btn-builders bg-white text-slate-900 py-3.5 px-3 text-base font-extrabold'
        : 'btn-sprouts bg-white text-slate-800 py-4 px-3 text-xl font-bold';

      const gridCols = (age === 'sprouts' && q.options.length === 2) ? 'grid-cols-2'
                     : q.options.every(o => o.length <= 12) ? 'grid-cols-2' : 'grid-cols-1';

      overlay.innerHTML = `
        <div class="px-4 py-3 flex items-center justify-between border-b ${isArch ? 'border-cyan-500/30 bg-[#0D1424]' : 'border-slate-200 bg-white'} shrink-0">
          <div class="flex items-center gap-2 font-bold text-sm">
            <span class="text-xl">${meta.icon}</span><span>${meta.title}</span>
          </div>
          <button onclick="closeMissionPlay()" class="w-8 h-8 rounded-xl bg-slate-500/15 font-black text-xs">✕</button>
        </div>
        <div class="px-5 pt-3 shrink-0">
          <div class="flex justify-between text-[11px] font-bold opacity-70 mb-1">
            <span>Question ${activeMission.step + 1} / ${activeMission.qs.length}</span>
            <span>Reward: +15 ${isArch ? '⚡' : '🪙'}</span>
          </div>
          <div class="h-2.5 rounded-full overflow-hidden ${isArch ? 'bg-slate-800' : 'bg-slate-200'}">
            <div class="h-full bg-gradient-to-r from-cyan-400 to-emerald-400 transition-all" style="width:${Math.round(((activeMission.step+1)/activeMission.qs.length)*100)}%"></div>
          </div>
        </div>
        <div class="flex-1 overflow-y-auto app-scroll p-5 flex flex-col justify-between">
          <div class="flex flex-col items-center">
            <div class="my-4 flex items-center justify-center">${q.visual}</div>
            <h3 class="text-center font-bold ${age === 'sprouts' ? 'text-2xl' : 'text-base'} mb-5 leading-snug">${q.prompt}</h3>
            <div class="w-full grid ${gridCols} gap-3">
              ${q.options.map((opt, idx) => `
                <button id="mopt-${idx}" onclick="checkMissionAnswer(${idx})" class="${optBtnClass}">${opt}</button>
              `).join('')}
            </div>
          </div>
          <div id="mFeedback" class="mt-4 min-h-[44px] flex items-center justify-center text-center"></div>
        </div>
      `;
    }

    function checkMissionAnswer(idx) {
      if (activeMission.locked) return;
      const age = appState.age;
      const q = activeMission.qs[activeMission.step];
      const chosen = q.options[idx];
      const btn = document.getElementById(`mopt-${idx}`);
      const fb = document.getElementById('mFeedback');

      if (chosen === q.answer) {
        activeMission.locked = true;
        SoundFX.correct(age);
        Confetti.burst(30, 0.5, 0.4, age);
        btn.style.background = '#10B981';
        btn.style.color = '#FFFFFF';
        fb.innerHTML = `<div class="bg-emerald-500/20 border border-emerald-400 text-emerald-600 dark:text-emerald-300 font-bold text-xs px-4 py-2 rounded-2xl">🎉 ${q.praise}</div>`;

        setTimeout(() => {
          activeMission.step += 1;
          if (activeMission.step < activeMission.qs.length) renderMissionPlayStep();
          else finishMissionPlay();
        }, 950);
      } else {
        SoundFX.tryAgain();
        btn.classList.remove('animate-wiggle');
        void btn.offsetWidth;
        btn.classList.add('animate-wiggle');
        fb.innerHTML = `<div class="bg-amber-400/20 border border-amber-400 text-amber-600 font-bold text-xs px-4 py-2 rounded-2xl">Almost! Try again! 💛</div>`;
      }
    }

    function finishMissionPlay() {
      const age = appState.age;
      const isArch = age === 'architects';
      const d = curData();
      d.coins += 15;
      d.stars += 3;
      d.missionsDone[activeMission.catId] += 1;

      SoundFX.celebrate(age);
      Confetti.burst(75, 0.5, 0.35, age);

      const overlay = document.getElementById('missionPlayOverlay');
      overlay.innerHTML = `
        <div class="flex-1 flex flex-col items-center justify-center p-6 text-center">
          <div class="text-6xl mb-3 animate-bounce">${isArch ? '⚡' : '🎉'}</div>
          <h3 class="text-3xl font-extrabold mb-1">${isArch ? 'OP COMPLETE' : 'Awesome Job!'}</h3>
          <p class="text-xs opacity-75 mb-5">You earned +15 ${isArch ? 'Energy Credits ⚡' : 'Coins 🪙'} &amp; +3 ⭐!</p>
          <button onclick="closeMissionPlay(); jumpScreen('city');"
            class="${isArch ? 'btn-architects bg-cyan-500/30 text-cyan-200' : age === 'builders' ? 'btn-builders bg-[#22C55E] text-white' : 'btn-sprouts bg-[#FFD93D] text-amber-950'} w-full py-4 text-base font-bold mb-2.5">
            Build in ${isArch ? 'Metropolis' : 'My City'} →
          </button>
          <button onclick="closeMissionPlay()" class="text-xs font-bold opacity-60 py-2">Back to Missions</button>
        </div>
      `;
    }

    function closeMissionPlay() {
      document.getElementById('missionPlayOverlay').classList.add('hidden');
      renderAll();
    }

    /* =========================================================
       11. PARENT SAFE-ZONE (MATH GATE + LIVE ANALYTICS)
       ========================================================= */
    let parentMathAns = 42;

    function openParentGate() {
      const a = 6 + Math.floor(Math.random() * 5);
      const b = 4 + Math.floor(Math.random() * 5);
      parentMathAns = a * b;
      document.getElementById('gateMathText').textContent = `${a} × ${b} =`;
      document.getElementById('gateMathInput').value = '';
      document.getElementById('gateMathErr').textContent = '';
      document.getElementById('parentGatePane').classList.remove('hidden');
      document.getElementById('parentDashPane').classList.add('hidden');
      document.getElementById('parentOverlay').classList.remove('hidden');
    }

    function verifyParentMath() {
      const val = parseInt(document.getElementById('gateMathInput').value, 10);
      if (val === parentMathAns) unlockParentDash();
      else {
        SoundFX.tryAgain();
        document.getElementById('gateMathErr').textContent = 'Try again, or click Demo Skip below!';
      }
    }

    function unlockParentDash() {
      document.getElementById('parentGatePane').classList.add('hidden');
      document.getElementById('parentDashPane').classList.remove('hidden');
      renderParentDashboard();
    }

    function renderParentDashboard() {
      // Age Switcher Pills
      const ages = [
        { id: 'sprouts', label: '🐣 1–5 yrs' },
        { id: 'builders', label: '🚀 5–10 yrs' },
        { id: 'architects', label: '⚡ 10–15 yrs' }
      ];
      document.getElementById('parentAgePills').innerHTML = ages.map(a => `
        <button onclick="switchAgeGroup('${a.id}'); renderParentDashboard();"
          class="py-2 rounded-xl text-[11px] font-extrabold border-2 transition ${
            appState.age === a.id ? 'bg-indigo-600 border-indigo-700 text-white' : 'bg-slate-50 border-slate-200 text-slate-600'
          }">${a.label}</button>
      `).join('');

      // Live Progress Bars (Combined across active age group)
      const d = curData().missionsDone;
      const total = d.alphabet + d.numbers + d.colors + d.habits;
      document.getElementById('parentTotalMissions').textContent = `${total} Completed`;
      const domains = [
        { k: 'alphabet', name: '🔤 Literacy / STEM', col: 'bg-rose-400' },
        { k: 'numbers',  name: '🔢 Math / Logic',    col: 'bg-sky-400' },
        { k: 'colors',   name: '🎨 Colors / Patterns', col: 'bg-amber-400' },
        { k: 'habits',   name: '🛡️ Habits / Cyber Safety', col: 'bg-emerald-400' }
      ];
      document.getElementById('parentProgressBars').innerHTML = domains.map(dom => {
        const pct = Math.min(100, Math.max(10, d[dom.k] * 30));
        return `
          <div>
            <div class="flex justify-between text-[11px] font-bold text-slate-700 mb-0.5">
              <span>${dom.name}</span><span>${d[dom.k]} done</span>
            </div>
            <div class="h-2 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full ${dom.col} rounded-full transition-all" style="width:${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      // Screen-Time Pills
      document.getElementById('parentLimitLabel').textContent = `${appState.screenLimit} min`;
      document.getElementById('parentTimePills').innerHTML = [30, 45, 60].map(m => `
        <button onclick="appState.screenLimit=${m}; renderParentDashboard();"
          class="py-1.5 rounded-xl text-xs font-extrabold border-2 ${
            appState.screenLimit === m ? 'bg-indigo-600 border-indigo-700 text-white' : 'bg-slate-50 border-slate-200 text-slate-600'
          }">${m} min</button>
      `).join('');

      syncToggle('bedtimeToggle', appState.bedtimeLock);
      syncToggle('filterToggle', appState.safeFilter);
    }

    function syncToggle(id, on) {
      const el = document.getElementById(id);
      el.className = `w-11 h-6 rounded-full p-0.5 flex items-center transition-colors ${on ? 'bg-emerald-500' : 'bg-slate-300'}`;
      el.firstElementChild.style.transform = on ? 'translateX(20px)' : 'translateX(0px)';
    }

    function toggleParentSetting(key) {
      appState[key] = !appState[key];
      renderParentDashboard();
    }

    function resetAllDemoData() {
      appState.data = {
        sprouts: makeFreshAgeState(),
        builders: makeFreshAgeState(),
        architects: makeFreshAgeState()
      };
      renderParentDashboard();
      renderAll();
    }

    function closeParentOverlay() {
      document.getElementById('parentOverlay').classList.add('hidden');
    }

    document.getElementById('gateMathInput').addEventListener('keydown', e => {
      if (e.key === 'Enter') verifyParentMath();
    });

    /* =========================================================
       12. INITIALIZE ON WINDOW LOAD
       ========================================================= */
    window.onload = function () {
      renderAll();
    };
  </script>
</body>
</html>
