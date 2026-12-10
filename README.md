```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Selamat Ulang Tahun, Sasqia</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,500;1,700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-center: #380b1e;
      --bg-edge: #14040b;
      --accent-pink: #f472b6;
      --accent-rose: #fda4af;
    }
    * {
      box-sizing: border-box;
    }
    body {
      margin: 0;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at 50% 25%, var(--bg-center) 0%, #230713 50%, var(--bg-edge) 100%);
      background-attachment: fixed;
      color: #fdf2f8;
      min-height: 100vh;
      overflow-x: hidden;
    }
    .font-display {
      font-family: 'Playfair Display', Georgia, serif;
    }

    /* Ambient Floating Petals Canvas */
    #petalCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
    }

    /* Loading & Intro Animations */
    @keyframes spinPulse {
      0%, 100% { transform: scale(1) rotate(0deg); }
      50% { transform: scale(1.12) rotate(180deg); }
    }
    .flower-loader {
      animation: spinPulse 2.4s ease-in-out infinite;
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-8px); }
      40% { transform: translateX(8px); }
      60% { transform: translateX(-6px); }
      80% { transform: translateX(6px); }
    }
    .animate-shake {
      animation: shake 0.38s ease-in-out;
    }

    @keyframes giftBob {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      50% { transform: translateY(-8px) rotate(1.5deg); }
    }
    .gift-bob {
      animation: giftBob 2.6s ease-in-out infinite;
    }

    @keyframes giftOpenShake {
      0%, 100% { transform: scale(1) rotate(0deg); }
      25% { transform: scale(1.08) rotate(-5deg); }
      50% { transform: scale(1.12) rotate(5deg); }
      75% { transform: scale(1.06) rotate(-3deg); }
    }
    .gift-opening {
      animation: giftOpenShake 0.45s ease-in-out infinite;
    }

    /* Flower Explosion Overlay */
    @keyframes flowerBloom {
      0% { transform: translate(-50%, -50%) scale(0) rotate(0deg); opacity: 0; }
      35% { opacity: 1; }
      100% { transform: translate(-50%, -50%) scale(1.25) rotate(25deg); opacity: 1; }
    }
    .bloom-item {
      position: absolute;
      animation: flowerBloom 0.75s cubic-bezier(0.22, 1, 0.36, 1) forwards;
      pointer-events: none;
    }

    /* Candle Flame */
    @keyframes flicker {
      0%, 100% { transform: scale(1) rotate(-2deg); opacity: 1; }
      50% { transform: scale(1.08, 0.94) rotate(2deg); opacity: 0.92; }
    }
    .flame {
      transform-origin: center bottom;
      animation: flicker 0.8s infinite ease-in-out;
    }

    /* Vinyl Disc Spin */
    @keyframes spinDisc {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .disc-spinning {
      animation: spinDisc 5s linear infinite;
    }
    .disc-paused {
      animation: spinDisc 5s linear infinite;
      animation-play-state: paused;
    }

    /* Jar Shake */
    @keyframes jarShake {
      0%, 100% { transform: rotate(0deg); }
      20% { transform: rotate(-10deg) translateY(-4px); }
      40% { transform: rotate(10deg) translateY(-6px); }
      60% { transform: rotate(-8deg) translateY(-3px); }
      80% { transform: rotate(6deg) translateY(-2px); }
    }
    .jar-shaking {
      animation: jarShake 0.55s ease-in-out;
    }

    /* Scroll Reveal */
    .reveal-on-scroll {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.7s ease-out, transform 0.7s ease-out;
    }
    .reveal-on-scroll.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Polaroid Reveal */
    .polaroid-cover {
      transition: opacity 0.45s ease, transform 0.45s ease;
    }
    .polaroid-card.revealed .polaroid-cover {
      opacity: 0;
      transform: scale(1.05);
      pointer-events: none;
    }

    /* Fade transitions */
    .screen-fade {
      transition: opacity 0.55s ease, visibility 0.55s ease;
    }
  </style>
</head>
<body class="relative selection:bg-pink-500/40 selection:text-white">

  <!-- Ambient Floating Petals -->
  <canvas id="petalCanvas" aria-hidden="true"></canvas>

  <!-- ==================== 1. LOADING SCREEN ==================== -->
  <section id="loadingScreen" class="screen-fade fixed inset-0 z-50 flex flex-col items-center justify-center px-6 text-center bg-[#1c0610]">
    <div class="flower-loader mb-5">
      <svg width="56" height="56" viewBox="0 0 64 64" fill="none">
        <circle cx="32" cy="16" r="11" fill="#fb7185" />
        <circle cx="48" cy="32" r="11" fill="#f472b6" />
        <circle cx="32" cy="48" r="11" fill="#fb7185" />
        <circle cx="16" cy="32" r="11" fill="#f472b6" />
        <circle cx="32" cy="32" r="8" fill="#fde047" />
      </svg>
    </div>
    <p class="font-display italic text-lg sm:text-xl text-rose-200 tracking-wide">
      Menyiapkan sesuatu yang spesial untukmu...
    </p>
  </section>

  <!-- ==================== 2. PASSCODE LOCK SCREEN ==================== -->
  <section id="lockScreen" class="screen-fade hidden fixed inset-0 z-40 flex items-center justify-center px-4">
    <div id="lockCard" class="w-full max-w-xs sm:max-w-sm bg-white/[0.06] backdrop-blur-xl border border-white/15 rounded-3xl p-7 shadow-[0_25px_60px_rgba(0,0,0,0.6)] text-center">
      <div class="flex justify-center mb-3">
        <svg width="28" height="28" viewBox="0 0 64 64" fill="none">
          <circle cx="32" cy="16" r="11" fill="#fb7185" />
          <circle cx="48" cy="32" r="11" fill="#f472b6" />
          <circle cx="32" cy="48" r="11" fill="#fb7185" />
          <circle cx="16" cy="32" r="11" fill="#f472b6" />
          <circle cx="32" cy="32" r="8" fill="#fde047" />
        </svg>
      </div>
      <h1 class="font-display text-2xl font-bold text-white">
        Untuk <span id="lockName">Sasqia</span>, Sahabatku
      </h1>
      <p class="text-xs text-rose-200/80 mt-1">Masukkan kode rahasia kita 🌸</p>
      <p id="lockHint" class="text-[11px] text-rose-300/60 mt-0.5">Petunjuk: ketuk angka 2 enam kali (222222)</p>

      <!-- 6 PIN Dots -->
      <div id="pinDots" class="flex items-center justify-center gap-3 my-5">
        <span class="pin-dot w-3 h-3 rounded-full border border-rose-300/50 bg-transparent transition-all duration-200"></span>
        <span class="pin-dot w-3 h-3 rounded-full border border-rose-300/50 bg-transparent transition-all duration-200"></span>
        <span class="pin-dot w-3 h-3 rounded-full border border-rose-300/50 bg-transparent transition-all duration-200"></span>
        <span class="pin-dot w-3 h-3 rounded-full border border-rose-300/50 bg-transparent transition-all duration-200"></span>
        <span class="pin-dot w-3 h-3 rounded-full border border-rose-300/50 bg-transparent transition-all duration-200"></span>
        <span class="pin-dot w-3 h-3 rounded-full border border-rose-300/50 bg-transparent transition-all duration-200"></span>
      </div>

      <p id="pinError" class="text-xs text-rose-400 h-4 mb-2 opacity-0 transition-opacity">Kode salah, coba lagi ya!</p>

      <!-- Keypad -->
      <div class="grid grid-cols-3 gap-3 max-w-[230px] mx-auto">
        <button type="button" data-key="1" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">1</button>
        <button type="button" data-key="2" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">2</button>
        <button type="button" data-key="3" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">3</button>
        <button type="button" data-key="4" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">4</button>
        <button type="button" data-key="5" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">5</button>
        <button type="button" data-key="6" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">6</button>
        <button type="button" data-key="7" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">7</button>
        <button type="button" data-key="8" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">8</button>
        <button type="button" data-key="9" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">9</button>
        <button type="button" id="btnPinClear" class="h-13 py-3 rounded-full bg-white/5 hover:bg-white/15 active:scale-95 text-rose-200 font-semibold text-sm transition cursor-pointer" aria-label="Hapus">✕</button>
        <button type="button" data-key="0" class="keypad-btn h-13 py-3 rounded-full bg-white/10 hover:bg-white/20 active:scale-95 text-white font-semibold text-base transition cursor-pointer">0</button>
        <button type="button" id="btnPinSubmit" class="h-13 py-3 rounded-full bg-sky-500 hover:bg-sky-400 active:scale-95 text-white font-bold text-base shadow-lg transition cursor-pointer" aria-label="Masuk">✓</button>
      </div>
    </div>
  </section>

  <!-- ==================== 3. GIFT BOX SCREEN ==================== -->
  <section id="giftScreen" class="screen-fade hidden fixed inset-0 z-40 flex flex-col items-center justify-center px-6 text-center">
    <p id="giftPrompt" class="font-display italic text-base sm:text-lg text-rose-200 mb-6">
      Ketuk kotak hadiah untuk membukanya 🎁
    </p>
    <button id="btnGiftBox" type="button" class="gift-bob group focus:outline-none cursor-pointer" aria-label="Buka kotak hadiah">
      <svg width="130" height="130" viewBox="0 0 140 140" class="drop-shadow-[0_20px_35px_rgba(0,0,0,0.6)] transition-transform group-hover:scale-105">
        <!-- Ribbon Loops -->
        <path d="M70 36 C50 12, 34 28, 54 38 Z" fill="none" stroke="#fbbf24" stroke-width="5" />
        <path d="M70 36 C90 12, 106 28, 86 38 Z" fill="none" stroke="#fbbf24" stroke-width="5" />
        <!-- Lid -->
        <rect x="20" y="36" width="100" height="22" rx="6" fill="#f43f5e" />
        <rect x="61" y="36" width="18" height="22" fill="#fbbf24" />
        <!-- Box Body -->
        <rect x="26" y="58" width="88" height="62" rx="6" fill="#e11d48" />
        <rect x="61" y="58" width="18" height="62" fill="#fbbf24" />
        <!-- Subtle highlight -->
        <rect x="30" y="62" width="10" height="50" rx="4" fill="#ffffff" opacity="0.12" />
      </svg>
    </button>
    <p id="giftOpeningText" class="hidden mt-5 font-display italic text-sm text-amber-200 animate-pulse">
      ✨ Membuka hadiahmu... ✨
    </p>
  </section>

  <!-- ==================== 4. FLOWER EXPLOSION OVERLAY ==================== -->
  <section id="explosionOverlay" class="screen-fade hidden fixed inset-0 z-50 overflow-hidden bg-[#1c0610]/90 flex items-center justify-center">
    <div id="bloomContainer" class="absolute inset-0 pointer-events-none"></div>
    <div class="relative z-10 px-6 py-3 rounded-full bg-[#240814]/85 backdrop-blur-md border border-rose-300/30 shadow-2xl">
      <p class="font-display text-lg sm:text-xl text-rose-100">🌸 Selamat Ulang Tahun 🌸</p>
    </div>
  </section>

  <!-- ==================== 5. MAIN DASHBOARD ==================== -->
  <div id="mainDashboard" class="hidden relative z-10 w-full">

    <!-- Subtle Floating Customize Button -->
    <button id="btnCustomize" type="button" class="fixed top-4 right-4 z-30 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full text-xs font-medium bg-white/10 hover:bg-white/20 backdrop-blur-md border border-white/15 text-rose-100 shadow-lg transition cursor-pointer">
      <span>✏️</span>
      <span>Sesuaikan</span>
    </button>

    <!-- HERO: CAKE & CANDLES -->
    <section class="min-h-screen flex flex-col items-center justify-center px-4 py-16 text-center">
      <p class="uppercase tracking-[0.28em] text-[11px] sm:text-xs font-semibold text-rose-300/80 mb-3">
        • YOUR SPECIAL DAY •
      </p>
      <h1 class="font-display text-5xl sm:text-6xl font-bold text-white leading-tight">
        Happy<br />Birthday<br />
        <span id="heroName" class="text-rose-200">Sasqia</span>
      </h1>
      <p id="heroDate" class="mt-4 uppercase tracking-[0.2em] text-[11px] text-rose-200/70">
        10 DESEMBER • HARI YANG PALING SPESIAL
      </p>

      <button id="btnBlowHint" type="button" class="mt-7 px-5 py-2 rounded-full bg-white/10 hover:bg-white/20 border border-white/15 text-xs sm:text-sm text-rose-100 transition cursor-pointer">
        Tap lilin untuk meniupnya! 🎂
      </button>

      <!-- Cake SVG -->
      <div id="cakeBox" class="mt-6 cursor-pointer select-none transition-transform hover:scale-105" role="button" tabindex="0" aria-label="Kue ulang tahun, ketuk untuk meniup lilin">
        <svg width="200" height="170" viewBox="0 0 220 185" class="drop-shadow-[0_18px_30px_rgba(0,0,0,0.55)]">
          <!-- Plate -->
          <ellipse cx="110" cy="166" rx="92" ry="12" fill="#e2e8f0" />
          <ellipse cx="110" cy="163" rx="78" ry="8" fill="#ffffff" />
          <!-- Bottom Layer -->
          <rect x="38" y="114" width="144" height="46" rx="10" fill="#fbcfe8" />
          <rect x="38" y="135" width="144" height="10" fill="#f9a8d4" />
          <!-- Middle Layer -->
          <rect x="56" y="76" width="108" height="40" rx="8" fill="#fdf2f8" />
          <path d="M56 76 Q74 92 92 78 Q110 94 128 78 Q146 92 164 76 L164 88 L56 88 Z" fill="#f472b6" />
          <!-- 3 Candles -->
          <g transform="translate(80, 42)">
            <rect x="0" y="10" width="8" height="26" rx="3" fill="#fda4af" />
            <path class="candle-flame flame" d="M4 -2 C7 3 7 8 4 10 C1 8 1 3 4 -2 Z" fill="#fde047" />
          </g>
          <g transform="translate(106, 36)">
            <rect x="0" y="10" width="8" height="32" rx="3" fill="#f472b6" />
            <path class="candle-flame flame" d="M4 -2 C7 3 7 8 4 10 C1 8 1 3 4 -2 Z" fill="#fde047" />
          </g>
          <g transform="translate(132, 42)">
            <rect x="0" y="10" width="8" height="26" rx="3" fill="#fda4af" />
            <path class="candle-flame flame" d="M4 -2 C7 3 7 8 4 10 C1 8 1 3 4 -2 Z" fill="#fde047" />
          </g>
        </svg>
      </div>

      <!-- Banner -->
      <div class="mt-4 max-w-md w-full bg-white/[0.06] backdrop-blur-md border border-white/15 rounded-2xl px-6 py-4">
        <p id="cakeBannerTitle" class="font-semibold text-sm sm:text-base text-rose-100">
          Happy Birthday! <span class="recipient-inline">Sasqia</span> yang paling istimewa 🌸
        </p>
        <p class="text-[10px] tracking-[0.18em] uppercase text-rose-300/75 mt-1">
          — PERSAHABATAN YANG TIDAK PERNAH HABIS —
        </p>
      </div>

      <a href="#letterSection" class="mt-8 text-rose-300/70 hover:text-white animate-bounce text-xl" aria-label="Gulir ke bawah">↓</a>
    </section>

    <!-- SECTION: A LETTER FOR YOU -->
    <section id="letterSection" class="py-20 px-4 flex flex-col items-center">
      <div class="reveal-on-scroll w-full max-w-xl text-center">
        <p class="text-[11px] tracking-[0.25em] uppercase text-rose-300/80 mb-6">
          — A LETTER FOR YOU —
        </p>
        <div class="bg-[#fffaf7] text-slate-800 rounded-3xl p-7 sm:p-10 shadow-[0_25px_60px_rgba(0,0,0,0.5)] text-left border border-rose-100">
          <p id="letterDate" class="text-[11px] tracking-[0.2em] uppercase text-rose-400 font-semibold text-center mb-5">
            10 DESEMBER
          </p>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-900 mb-5">
            <span class="recipient-inline">Sasqia</span> best partner,
          </h2>
          <div id="letterBody" class="font-display italic text-sm sm:text-base text-slate-700 leading-relaxed space-y-4 whitespace-pre-line">
            Di hari yang paling istimewa ini, aku ingin kamu tahu bahwa kehadiranmu sebagai sahabat adalah hadiah yang tak ternilai. Kamu selalu membawa tawa, kehangatan, dan energi positif ke dalam hari-hariku—bahkan di saat-saat yang paling sulit sekalipun.

            Di ulang tahunmu ini, aku berharap semua mimpimu terwujud, semua doamu dikabulkan, dan semua kebahagiaanmu berlipat ganda. Terima kasih sudah selalu ada dan menjadi teman terbaik yang pernah aku miliki.
          </div>
          <div class="mt-8 text-right font-display italic text-sm text-rose-500">
            <p>Dengan segenap sayang,</p>
            <p id="letterSender" class="font-bold not-italic text-slate-800 mt-0.5">Sahabatmu</p>
          </div>
        </div>
      </div>
    </section>

    <!-- SECTION: DIGITAL BOUQUET -->
    <section id="bouquetSection" class="py-20 px-4 flex flex-col items-center text-center">
      <div class="reveal-on-scroll w-full max-w-xl">
        <p class="text-[11px] tracking-[0.25em] uppercase text-rose-300/80 mb-2">— MY FIRST GIFT —</p>
        <h2 class="font-display text-3xl sm:text-4xl font-bold text-white">Digital Bouquet</h2>
        <p class="text-xs sm:text-sm text-rose-200/75 mt-1.5">Setiap bunga menyimpan pesan kecil untukmu</p>

        <!-- Interactive Bouquet SVG + Buttons -->
        <div class="relative mx-auto mt-10 w-72 h-64">
          <!-- Stems & Pot SVG -->
          <svg viewBox="0 0 280 240" class="w-full h-full">
            <!-- Stems -->
            <line x1="140" y1="185" x2="52" y2="95" stroke="#4ade80" stroke-width="3" stroke-linecap="round" />
            <line x1="140" y1="185" x2="96" y2="62" stroke="#4ade80" stroke-width="3" stroke-linecap="round" />
            <line x1="140" y1="185" x2="140" y2="48" stroke="#4ade80" stroke-width="3" stroke-linecap="round" />
            <line x1="140" y1="185" x2="188" y2="65" stroke="#4ade80" stroke-width="3" stroke-linecap="round" />
            <line x1="140" y1="185" x2="228" y2="100" stroke="#4ade80" stroke-width="3" stroke-linecap="round" />
            <!-- Pot -->
            <path d="M105 182 L175 182 L165 228 L115 228 Z" fill="#fda4af" />
            <rect x="98" y="175" width="84" height="12" rx="6" fill="#fecdd3" />
          </svg>

          <!-- 5 Clickable Flower Nodes -->
          <button type="button" data-flower="0" class="flower-node absolute left-[24px] top-[68px] w-12 h-12 rounded-full bg-white/10 hover:bg-pink-500/30 border border-pink-300/40 flex items-center justify-center text-2xl shadow-lg transition transform hover:scale-110 cursor-pointer" aria-label="Bunga Tulip">🌷</button>
          <button type="button" data-flower="1" class="flower-node absolute left-[72px] top-[34px] w-12 h-12 rounded-full bg-white/10 hover:bg-rose-500/30 border border-rose-300/40 flex items-center justify-center text-2xl shadow-lg transition transform hover:scale-110 cursor-pointer" aria-label="Bunga Mawar">🌹</button>
          <button type="button" data-flower="2" class="flower-node absolute left-[118px] top-[18px] w-12 h-12 rounded-full bg-white/10 hover:bg-amber-400/30 border border-amber-300/40 flex items-center justify-center text-2xl shadow-lg transition transform hover:scale-110 cursor-pointer" aria-label="Bunga Matahari">🌻</button>
          <button type="button" data-flower="3" class="flower-node absolute left-[166px] top-[36px] w-12 h-12 rounded-full bg-white/10 hover:bg-purple-500/30 border border-purple-300/40 flex items-center justify-center text-2xl shadow-lg transition transform hover:scale-110 cursor-pointer" aria-label="Bunga Sakura">🌸</button>
          <button type="button" data-flower="4" class="flower-node absolute left-[204px] top-[72px] w-12 h-12 rounded-full bg-white/10 hover:bg-pink-500/30 border border-pink-300/40 flex items-center justify-center text-2xl shadow-lg transition transform hover:scale-110 cursor-pointer" aria-label="Bunga Sepatu">🌺</button>
        </div>

        <div id="bouquetMessageBox" class="mt-4 bg-white/[0.06] backdrop-blur-md border border-white/15 rounded-2xl px-6 py-4 min-h-[72px] flex items-center justify-center">
          <p id="bouquetMessageText" class="font-display italic text-sm sm:text-base text-rose-100">
            "Ketuk salah satu bunga di atas untuk membaca pesan spesialnya 🌸"
          </p>
        </div>
      </div>
    </section>

    <!-- SECTION: POLAROID PHOTO GALLERY -->
    <section id="gallerySection" class="py-20 px-4 flex flex-col items-center">
      <div class="reveal-on-scroll w-full max-w-2xl text-center">
        <p class="text-[11px] tracking-[0.25em] uppercase text-rose-300/80 mb-2">— MEMORIES —</p>
        <h2 class="font-display text-3xl sm:text-4xl font-bold text-white">Galeri Kenangan</h2>
        <p class="text-xs sm:text-sm text-rose-200/75 mt-1.5">
          Ketuk setiap kartu Polaroid untuk mengungkap momennya (atau unggah fotomu sendiri!)
        </p>

        <!-- Upload Photos Toolbar -->
        <div class="mt-6 flex flex-wrap items-center justify-center gap-3">
          <input id="photoUploadInput" type="file" accept="image/*" multiple class="hidden" />
          <button id="btnUploadPhotos" type="button" class="inline-flex items-center gap-2 px-4 py-2 rounded-full text-xs sm:text-sm font-medium bg-pink-500/25 hover:bg-pink-500/40 text-pink-100 border border-pink-300/35 transition cursor-pointer">
            <span>📸</span>
            <span>Unggah Foto Sasqia</span>
          </button>
          <button id="btnRevealAllPhotos" type="button" class="inline-flex items-center gap-2 px-4 py-2 rounded-full text-xs sm:text-sm font-medium bg-white/10 hover:bg-white/20 text-rose-100 border border-white/15 transition cursor-pointer">
            <span>✨</span>
            <span>Buka Semua Kartu</span>
          </button>
        </div>

        <!-- 2-Column Polaroid Grid -->
        <div id="polaroidGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-6 mt-8"></div>
      </div>
    </section>

    <!-- SECTION: OUR STORY TIMELINE -->
    <section id="storySection" class="py-20 px-4 flex flex-col items-center">
      <div class="reveal-on-scroll w-full max-w-3xl">
        <div class="text-center mb-12">
          <p class="text-[11px] tracking-[0.25em] uppercase text-rose-300/80 mb-2">— OUR STORY —</p>
          <h2 class="font-display text-3xl sm:text-4xl font-bold text-white">Jurnal Perjalanan Kita</h2>
          <p class="text-xs sm:text-sm text-rose-200/75 mt-1.5">Bagaimana takdir mempertemukan kita dan bertumbuh bersama</p>
        </div>

        <div class="relative">
          <!-- Center Vertical Line -->
          <div class="hidden md:block absolute left-1/2 top-0 bottom-0 w-px bg-gradient-to-b from-transparent via-rose-400/50 to-transparent -translate-x-1/2"></div>
          <div id="timelineList" class="space-y-8"></div>
        </div>
      </div>
    </section>

    <!-- SECTION: OUR PLAYLIST -->
    <section id="playlistSection" class="py-20 px-4 flex flex-col items-center text-center">
      <div class="reveal-on-scroll w-full max-w-md">
        <h2 class="font-display text-3xl font-bold text-white">Our Playlist</h2>
        <p class="text-xs sm:text-sm text-rose-200/75 mt-1 mb-7">Pilih lagu yang ingin kamu dengarkan di bawah ini</p>

        <div class="bg-white/[0.06] backdrop-blur-xl border border-white/15 rounded-3xl p-6 shadow-2xl">
          <p class="text-[10px] tracking-[0.22em] uppercase text-rose-300/80 mb-4">NOW PLAYING</p>

          <!-- Spinning Vinyl Disc -->
          <div class="flex justify-center mb-4">
            <div id="vinylDisc" class="disc-paused w-20 h-20 rounded-full bg-gradient-to-tr from-slate-900 via-slate-800 to-slate-900 border-4 border-rose-300/30 flex items-center justify-center shadow-lg">
              <div class="w-7 h-7 rounded-full bg-pink-400 flex items-center justify-center">
                <div class="w-2 h-2 rounded-full bg-[#1c0610]"></div>
              </div>
            </div>
          </div>

          <h3 id="trackTitle" class="font-display text-xl font-bold text-white">Selamat Ulang Tahun</h3>
          <p id="trackArtist" class="text-xs text-rose-200/75 mt-0.5">Melodi Spesial</p>

          <!-- Progress Bar -->
          <div class="mt-5 flex items-center gap-2 text-[11px] text-rose-200/70">
            <span id="trackCurrentTime">0:00</span>
            <div class="flex-1 h-1.5 rounded-full bg-white/15 overflow-hidden">
              <div id="trackProgressBar" class="h-full w-0 bg-gradient-to-r from-pink-400 to-rose-300 rounded-full transition-all duration-200"></div>
            </div>
            <span id="trackDuration">0:16</span>
          </div>

          <!-- Player Controls -->
          <div class="mt-5 flex items-center justify-center gap-6">
            <button id="btnPrevTrack" type="button" class="text-rose-200 hover:text-white text-lg transition cursor-pointer" aria-label="Lagu sebelumnya">⏮</button>
            <button id="btnPlayPause" type="button" class="w-12 h-12 rounded-full bg-pink-400 hover:bg-pink-300 text-slate-950 font-bold text-lg flex items-center justify-center shadow-lg transition transform active:scale-95 cursor-pointer" aria-label="Putar atau jeda">▶</button>
            <button id="btnNextTrack" type="button" class="text-rose-200 hover:text-white text-lg transition cursor-pointer" aria-label="Lagu berikutnya">⏭</button>
          </div>

          <!-- Tracklist -->
          <div id="trackList" class="mt-6 space-y-2 text-left"></div>
        </div>
      </div>
    </section>

    <!-- SECTION: GRATITUDE JAR -->
    <section id="jarSection" class="py-20 px-4 flex flex-col items-center text-center">
      <div class="reveal-on-scroll w-full max-w-md">
        <p class="text-[11px] tracking-[0.25em] uppercase text-rose-300/80 mb-2">— FROM MY HEART TO YOURS —</p>
        <h2 class="font-display text-3xl font-bold text-white">Reasons I'm Grateful To Know You</h2>
        <p class="text-xs sm:text-sm text-rose-200/75 mt-1.5">Kocok toplesnya dan ambil sebuah catatan 📝</p>

        <!-- Jar SVG -->
        <div class="my-7 flex justify-center">
          <svg id="gratitudeJar" width="140" height="165" viewBox="0 0 140 165" class="drop-shadow-[0_15px_30px_rgba(0,0,0,0.5)]">
            <!-- Lid -->
            <rect x="42" y="10" width="56" height="14" rx="4" fill="#d97706" />
            <rect x="46" y="24" width="48" height="7" fill="#b45309" />
            <!-- Glass Body -->
            <rect x="26" y="31" width="88" height="122" rx="22" fill="rgba(255,255,255,0.08)" stroke="rgba(255,255,255,0.35)" stroke-width="2.5" />
            <!-- Folded Notes Inside -->
            <rect x="42" y="108" width="24" height="14" rx="3" fill="#f472b6" transform="rotate(-12 54 115)" />
            <rect x="70" y="114" width="24" height="14" rx="3" fill="#fde047" transform="rotate(15 82 121)" />
            <rect x="52" y="124" width="24" height="14" rx="3" fill="#38bdf8" transform="rotate(6 64 131)" />
            <rect x="38" y="92" width="22" height="13" rx="3" fill="#a78bfa" transform="rotate(20 49 98)" />
            <rect x="74" y="96" width="22" height="13" rx="3" fill="#34d399" transform="rotate(-18 85 102)" />
            <rect x="55" y="102" width="22" height="13" rx="3" fill="#fb7185" transform="rotate(-5 66 108)" />
            <!-- Glass Reflection -->
            <line x1="38" y1="45" x2="38" y2="135" stroke="rgba(255,255,255,0.22)" stroke-width="4" stroke-linecap="round" />
          </svg>
        </div>

        <button id="btnShakeJar" type="button" class="px-6 py-2.5 rounded-full bg-white text-slate-900 font-semibold text-sm shadow-lg hover:bg-rose-100 active:scale-95 transition cursor-pointer">
          🎁 Kocok toplesnya
        </button>

        <div id="jarNoteCard" class="hidden mt-6 bg-[#fffaf7] text-slate-800 rounded-2xl p-6 shadow-2xl border border-rose-100">
          <p class="text-xl mb-2">✨</p>
          <p id="jarNoteText" class="font-display italic text-sm sm:text-base text-slate-700 leading-relaxed"></p>
          <p id="jarNoteCounter" class="mt-4 text-[10px] tracking-[0.2em] uppercase text-rose-400 font-semibold"></p>
        </div>
      </div>
    </section>

    <!-- FOOTER: THANK YOU -->
    <footer class="py-20 px-4 text-center flex flex-col items-center">
      <div class="reveal-on-scroll max-w-lg">
        <div class="flex items-center justify-center gap-3 text-xl mb-4">
          <span>🌸</span><span>🌷</span><span>🌹</span><span>🌻</span>
        </div>
        <p class="text-[11px] tracking-[0.25em] uppercase text-rose-300/80 mb-2">— WITH ALL MY HEART —</p>
        <h2 class="font-display text-3xl sm:text-4xl font-bold text-white mb-6">
          Thank You,<br /><span class="italic font-normal text-rose-200">for everything.</span>
        </h2>
        <div class="font-display italic text-sm sm:text-base text-rose-100/80 space-y-4 leading-relaxed">
          <p>
            "Halaman ini hanyalah cara kecil untuk menunjukkan betapa besar artimu sebagai sahabat. Tidak ada kata atau bunga digital yang cukup untuk menggambarkan rasa syukur ini — tapi aku harap senyummu hari ini sedikit lebih lebar karenanya."
          </p>
          <p>
            "Selamat ulang tahun, <span class="recipient-inline">Sasqia</span>. Semoga tahun ini membawa lebih banyak tawa, lebih banyak cerita, dan lebih banyak alasan untuk bersyukur."
          </p>
        </div>
        <p class="mt-10 text-xs text-rose-300/60">
          Dibuat dengan sepenuh hati untuk <span class="recipient-inline">Sasqia</span> ✨
        </p>
      </div>
    </footer>

  </div>

  <!-- ==================== CUSTOMIZE MODAL ==================== -->
  <div id="customizeModal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-[#260916] border border-white/20 rounded-3xl p-6 shadow-2xl text-left">
      <div class="flex items-center justify-between mb-4">
        <h3 class="font-display text-xl font-bold text-rose-100">Sesuaikan Ucapan</h3>
        <button id="btnCloseCustomize" type="button" class="text-rose-200 hover:text-white text-2xl leading-none px-2 cursor-pointer" aria-label="Tutup">&times;</button>
      </div>
      <form id="customizeForm" class="space-y-3.5">
        <div>
          <label for="cfgRecipient" class="block text-xs text-rose-200 mb-1">Nama Penerima</label>
          <input id="cfgRecipient" type="text" maxlength="30" class="w-full px-3.5 py-2 rounded-xl bg-white/10 border border-white/20 text-white text-sm focus:outline-none focus:border-pink-400" required />
        </div>
        <div>
          <label for="cfgSender" class="block text-xs text-rose-200 mb-1">Nama Pengirim</label>
          <input id="cfgSender" type="text" maxlength="30" class="w-full px-3.5 py-2 rounded-xl bg-white/10 border border-white/20 text-white text-sm focus:outline-none focus:border-pink-400" required />
        </div>
        <div>
          <label for="cfgPin" class="block text-xs text-rose-200 mb-1">Kode Rahasia (6 angka)</label>
          <input id="cfgPin" type="text" pattern="\d{6}" maxlength="6" class="w-full px-3.5 py-2 rounded-xl bg-white/10 border border-white/20 text-white text-sm focus:outline-none focus:border-pink-400" required />
        </div>
        <div>
          <label for="cfgLetter" class="block text-xs text-rose-200 mb-1">Isi Surat</label>
          <textarea id="cfgLetter" rows="4" class="w-full px-3.5 py-2 rounded-xl bg-white/10 border border-white/20 text-white text-sm focus:outline-none focus:border-pink-400" required></textarea>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button id="btnCancelCustomize" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm bg-white/10 hover:bg-white/20 text-white cursor-pointer">Batal</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-pink-500 hover:bg-pink-400 text-white cursor-pointer">Simpan Perubahan</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    (function () {
      // ==================== CONFIG & STATE ====================
      const appState = {
        recipient: 'Sasqia',
        sender: 'Sahabatmu',
        passcode: '222222',
        pinInput: '',
        candlesLit: true,
        currentTrackIdx: 0,
        isPlaying: false,
        trackElapsed: 0,
        jarIndex: 0
      };

      const flowerMessages = [
        '"Kamu secerah bunga tulip di musim semi — selalu membawa semangat baru ke mana pun kamu pergi."',
        '"Setiap kelopak ini menyimpan satu alasan kenapa aku bersyukur punya sahabat sepertimu."',
        '"Seperti bunga matahari yang selalu menghadap cahaya, semoga hidupmu selalu dipenuhi hal-hal baik."',
        '"Kelembutan dan ketulusan hatimu selalu membuat orang di sekitarmu merasa nyaman."',
        '"Teruslah mekar dan bersinar dengan caramu sendiri yang unik dan luar biasa!"'
      ];

      const polaroids = [
        { id: 1, title: 'Senyum Paling Cerah', quote: '"Tawamu selalu jadi pengobat lelah paling ampuh."', emoji: '✨', bg: 'from-pink-300 via-rose-200 to-amber-200', img: "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAMgAcIDASIAAhEBAxEB/8QAHAABAAEFAQEAAAAAAAAAAAAAAAECAwQFBgcI/8QAUBAAAQMDAgMEBgUIBwYEBgMAAQACEQMEIRIxBUFRBhNhcRQiNHKBkQcykqGxFSMkM0JSYsE1Q1NzgtHhCBZEVGOyFyV0kzZFg6Lw8WTC4v/EABoBAQEBAQEBAQAAAAAAAAAAAAABAgMEBQb/xAAlEQEBAAIBBAIDAQEBAQAAAAAAAQIRAwQSITEiQRMzURQyI0L/2gAMAwEAAhEDEQA/APstERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAQordyYt6hG+koKw4JqC4xtSvq/W1D/iV1tSsP615PmrpNuu1JI6hckw1G+satTOwJKuB1U/1rvmmjbqdQ6oHBcsKtWf1jyOso2rWONb/AymjbqdQQOC5V1WsSIc8keKq7yq2C575800bdQD5KZHULlzUeBqdUcB5lA+s44qOA800bdPKmR1XMaqhka3jPVQHVI+u8/FNG3USOoUSJXMGpVB9V7yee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hE7YVJbyOVTrdtqz5KO8PMjxQVQ7mN/FTpxBH3q0ajp3+CayJJcURUGx8dgpLScCAFaLjvlA+cyUF8AiUAMZyrQqHckprJ2JQXS2eqoa0gQfkqe8d1hO8dJhyCp/MASY2VIkxIhU96RklDU1QZ8dkVUcOGnZCJALZ8cq3r5BQ1zmghvPOURkBuATyWPfwKlEkiA8Eqo1XYn7lZuzqa3mdQUqx1TMtBUqGfUb5KVFEREBUXAJoPA30lVog5z1pANCvPuJrcBIt632F0aQg5wVngYtq32FV39WfZav2F0KQg5016s5tqv2E7+pEeh1fsLooCIOdNepHslWPcU+kPiPRK32F0KIOe9IeMm1rT7qn0mof+FrfZXQQkIOfFxUz+iVvso64fEei1vixdBASAg54XFQf8LV+woNWpyta5/wLooRBzprP/5Ot9hSKr5B9Erx7i6FIQc8az4zZ1o9xSbh/wDydcj3F0EBIQc/3zpn0OvPuKO/cCZs632F0MIg583DzMWdePcUG4f/AMpX+wuhRBzxrOn2SvHuJ37thaV/sLoYSEHP+kVNvRK/2ENw/wD5SuOvqroIHREHPOuHEey1/sqO+cc+iV58GLokQc8a7oIFpXH+BBXOQbSt9ldDCQg5013f8pX+yo78ne0rH/CujhRAQc93sf8AC1/sIKsZFpX+yuihEHOmqSPZK/2VSahOBaVvsrpEQc3rO3odeB/Cmsx7HX+yV0iQg5rU/wD5SuB7qiXZm1uPsLpkQc1Jx+iXGP4VS6f2bS4+yungdEQcx60Ztbj7CkF//LXP2V0yIOZz/wAtcfZUOHP0e5+yunRBzEEkTa3B/wACRP8Aw1x9ldOkDog5f85/y9x8WpD8RbV/sldRA6JA6IOZ/OY/Ra/2FTVp1q1SkylbVmy4SXNgALqEhBDMNAUoiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiIP//Z", revealed: false },
        { id: 2, title: 'Ekspresi Kocak Andalan', quote: '"Selalu jadi diri sendiri yang apa adanya dan seru!"', emoji: '😜', bg: 'from-purple-300 via-pink-200 to-rose-200', img: "data:image/jpeg;base64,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
