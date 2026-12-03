# <!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>KEANU REEVES FAN BASE — Immersive Cinematic Experience</title>
  <meta name="description" content="An independent, unofficial Awwwards-inspired interactive 3D WebGL tribute celebrating the cinema, music, and legacy of Keanu Reeves." />

  <!-- Fonts: Syne (Display), Space Grotesk / Inter (Editorial Sans), JetBrains Mono (Technical) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;700&family=Syne:wght@600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            obsidian: '#050507',
            obsidianLight: '#0C0D12',
            platinum: '#E2E4E9',
            cloud: '#F8F9FA',
            crimson: '#B80C24',
            crimsonGlow: '#E61938',
            matrixGreen: '#00FF66'
          },
          fontFamily: {
            display: ['Syne', 'sans-serif'],
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace']
          }
        }
      }
    };
  </script>

  <!-- GSAP & ScrollTrigger -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

  <!-- Three.js & Post-Processing (r128 compatible) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/EffectComposer.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/RenderPass.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/ShaderPass.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/CopyShader.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/LuminosityHighPassShader.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/UnrealBloomPass.js"></script>

  <style>
    :root {
      --bg-obsidian: #050507;
      --platinum: #E2E4E9;
      --cloud: #F8F9FA;
      --crimson: #B80C24;
    }

    * {
      box-sizing: border-box;
      scrollbar-width: thin;
      scrollbar-color: #B80C24 #050507;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #050507;
    }
    ::-webkit-scrollbar-thumb {
      background: linear-gradient(180deg, #B80C24, #4A0510);
      border-radius: 9999px;
    }

    html, body {
      background-color: #050507;
      color: #F8F9FA;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      -webkit-font-smoothing: antialiased;
    }

    /* Metallic Specular Typography */
    .metallic-text {
      background: linear-gradient(
        135deg,
        #FFFFFF 0%,
        #E2E4E9 25%,
        #7B808A 50%,
        #F8F9FA 75%,
        #B80C24 100%
      );
      background-size: 250% auto;
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: metallicSweep 8s ease-in-out infinite alternate;
    }

    @keyframes metallicSweep {
      0% { background-position: 0% 50%; }
      100% { background-position: 100% 50%; }
    }

    /* Glassmorphism Panels */
    .glass-panel {
      background: rgba(12, 13, 18, 0.62);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(226, 228, 233, 0.12);
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.08);
    }

    .glass-crimson {
      background: linear-gradient(135deg, rgba(184, 12, 36, 0.18), rgba(5, 5, 7, 0.82));
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(184, 12, 36, 0.42);
      box-shadow: 0 20px 50px rgba(184, 12, 36, 0.16);
    }

    /* Masked Clip-Path Reveals */
    .clip-reveal {
      clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
      transition: clip-path 0.85s cubic-bezier(0.16, 1, 0.3, 1), transform 0.85s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .clip-hidden {
      clip-path: polygon(0 100%, 100% 100%, 100% 100%, 0 100%);
      transform: translateY(24px);
    }

    /* Anamorphic Flare Line */
    .anamorphic-flare {
      height: 1px;
      background: linear-gradient(90deg, transparent 0%, rgba(184, 12, 36, 0.2) 20%, rgba(255, 255, 255, 0.95) 50%, rgba(184, 12, 36, 0.2) 80%, transparent 100%);
      box-shadow: 0 0 18px 2px rgba(184, 12, 36, 0.65);
    }

    /* Perspective 3D Movie Card */
    .tilt-card-wrapper {
      perspective: 1200px;
    }
    .tilt-card {
      transform-style: preserve-3d;
      transition: transform 0.18s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease;
      position: relative;
      overflow: hidden;
    }
    .tilt-card-sheen {
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(255, 255, 255, 0.22) 0%, rgba(184, 12, 36, 0.08) 35%, transparent 70%);
      opacity: 0;
      transition: opacity 0.3s ease;
    }
    .tilt-card:hover .tilt-card-sheen {
      opacity: 1;
    }

    /* Glitch Transition Overlay */
    #shader-transition-overlay {
      pointer-events: none;
      position: fixed;
      inset: 0;
      z-index: 90;
      opacity: 0;
      background: repeating-linear-gradient(
        0deg,
        rgba(184, 12, 36, 0.18) 0px,
        rgba(184, 12, 36, 0.18) 2px,
        rgba(0, 255, 102, 0.12) 2px,
        rgba(0, 255, 102, 0.12) 4px,
        transparent 4px,
        transparent 8px
      );
      mix-blend-mode: screen;
    }

    /* Persistent WebGL Canvas */
    #webgl-stage {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    /* Fallback 2D Canvas if WebGL unavailable */
    #fallback-stage {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
      display: none;
    }

    /* View Containers */
    .page-view {
      display: none;
      position: relative;
      z-index: 10;
      min-height: 100vh;
    }
    .page-view.active {
      display: block;
    }

    /* Nav Active Pill */
    .nav-btn.active {
      color: #F8F9FA;
      background: rgba(184, 12, 36, 0.28);
      border-color: rgba(184, 12, 36, 0.75);
      box-shadow: 0 0 20px rgba(184, 12, 36, 0.35);
    }

    /* Reduced Motion Override */
    @media (prefers-reduced-motion: reduce) {
      .metallic-text { animation: none; }
      * { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; }
    }
  </style>
</head>
<body class="bg-obsidian text-cloud selection:bg-crimson selection:text-white">

  <!-- Persistent Real-Time 3D WebGL Canvas -->
  <canvas id="webgl-stage"></canvas>
  <canvas id="fallback-stage"></canvas>

  <!-- Shader / Glitch Transition Overlay -->
  <div id="shader-transition-overlay"></div>

  <!-- Preloader Sequence -->
  <div id="cinematic-preloader" class="fixed inset-0 z-[100] bg-obsidian flex flex-col items-center justify-center p-6 transition-opacity duration-700">
    <div class="w-full max-w-md space-y-6 text-center">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-platinum/20 bg-white/5 text-[11px] font-mono tracking-[0.25em] text-platinum uppercase">
        <span class="w-2 h-2 rounded-full bg-crimson animate-ping"></span>
        WebGL Shader Pipeline Initializing
      </div>
      <h1 class="font-display text-3xl sm:text-5xl font-extrabold tracking-tight metallic-text">
        KEANU REEVES
      </h1>
      <p class="font-mono text-xs tracking-[0.3em] text-platinum/70 uppercase">
        Unofficial Cinematic Archive &bull; 60 FPS GPU Engine
      </p>
      <div class="w-full h-1 bg-white/10 rounded-full overflow-hidden">
        <div id="preloader-bar" class="h-full w-0 bg-gradient-to-r from-platinum via-crimson to-white transition-all duration-300"></div>
      </div>
      <div id="preloader-status" class="font-mono text-[11px] text-platinum/60">
        Compiling GLSL Simplex &amp; Matrix Shaders...
      </div>
    </div>
  </div>

  <!-- Top Fixed Glassmorphic Navigation -->
  <header class="fixed top-0 left-0 right-0 z-50 px-3 sm:px-6 pt-3 sm:pt-4 pointer-events-none">
    <nav class="max-w-7xl mx-auto glass-panel rounded-2xl px-4 py-3 flex items-center justify-between gap-3 pointer-events-auto">
      <!-- Brand Identity -->
      <button onclick="navigateTo('home')" class="flex items-center gap-3 text-left group focus:outline-none">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-crimson to-black border border-platinum/25 flex items-center justify-center shadow-lg group-hover:scale-105 transition-transform">
          <span class="font-display font-extrabold text-sm text-white tracking-tighter">KR</span>
        </div>
        <div>
          <div class="font-display font-bold text-xs sm:text-sm tracking-[0.18em] text-cloud uppercase leading-none">
            KEANU REEVES
          </div>
          <div class="font-mono text-[10px] tracking-[0.22em] text-crimson font-semibold uppercase mt-0.5">
            FAN BASE &bull; ARCHIVE
          </div>
        </div>
      </button>

      <!-- Desktop Navigation Links (10 Primary Views + Movie Detail Drawer) -->
      <div class="hidden xl:flex items-center gap-1.5">
        <button data-nav="home" onclick="navigateTo('home')" class="nav-btn active px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Home</button>
        <button data-nav="biography" onclick="navigateTo('biography')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Biography</button>
        <button data-nav="timeline" onclick="navigateTo('timeline')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Timeline</button>
        <button data-nav="movies" onclick="navigateTo('movies')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Movies</button>
        <button data-nav="dogstar" onclick="navigateTo('dogstar')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Dogstar &amp; Music</button>
        <button data-nav="gallery" onclick="navigateTo('gallery')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Gallery</button>
        <button data-nav="community" onclick="navigateTo('community')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Community</button>
        <button data-nav="profile" onclick="navigateTo('profile')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">Profile</button>
        <button data-nav="favorites" onclick="navigateTo('favorites')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all flex items-center gap-1.5">
          <span>Favorites</span>
          <span id="nav-fav-count" class="px-1.5 py-0.2 rounded-full bg-crimson text-[10px] font-mono text-white">0</span>
        </button>
        <button data-nav="about" onclick="navigateTo('about')" class="nav-btn px-3 py-1.5 rounded-xl text-xs font-medium text-platinum/80 hover:text-white border border-transparent transition-all">About</button>
      </div>

      <!-- Right Controls: Shader Stage Indicator & Mobile Menu Trigger -->
      <div class="flex items-center gap-2">
        <div class="hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-xl bg-black/50 border border-platinum/15">
          <span id="stage-dot" class="w-2 h-2 rounded-full bg-platinum"></span>
          <span id="stage-label" class="font-mono text-[10px] tracking-widest text-platinum uppercase">STAGE 01: MONOLITH</span>
        </div>

        <button id="mobile-menu-toggle" onclick="toggleMobileMenu()" aria-label="Toggle Navigation Menu" class="xl:hidden p-2.5 rounded-xl bg-white/5 hover:bg-white/10 border border-platinum/15 text-cloud transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path id="menu-icon-path" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
        </button>
      </div>
    </nav>

    <!-- Mobile / Tablet Drawer Menu -->
    <div id="mobile-nav-drawer" class="hidden xl:hidden max-w-7xl mx-auto mt-2 glass-panel rounded-2xl p-4 pointer-events-auto">
      <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
        <button data-nav="home" onclick="navigateTo('home'); toggleMobileMenu(false)" class="nav-btn active p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">01. Home</button>
        <button data-nav="biography" onclick="navigateTo('biography'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">02. Biography</button>
        <button data-nav="timeline" onclick="navigateTo('timeline'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">03. Career Timeline</button>
        <button data-nav="movies" onclick="navigateTo('movies'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">04. Movie Collection</button>
        <button data-nav="dogstar" onclick="navigateTo('dogstar'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">05. Dogstar &amp; Music</button>
        <button data-nav="gallery" onclick="navigateTo('gallery'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">06. Photo Gallery</button>
        <button data-nav="community" onclick="navigateTo('community'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">07. Fan Community</button>
        <button data-nav="profile" onclick="navigateTo('profile'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">08. Member Profile</button>
        <button data-nav="favorites" onclick="navigateTo('favorites'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10">09. Favorites</button>
        <button data-nav="about" onclick="navigateTo('about'); toggleMobileMenu(false)" class="nav-btn p-3 rounded-xl text-xs font-medium text-left border border-platinum/10 col-span-2 sm:col-span-3">10. About &amp; Unofficial Disclaimer</button>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- PAGE 01: HOME (3-ACT SCROLL-DRIVEN WEBGL EXPERIENCE)                  -->
  <!-- ===================================================================== -->
  <main id="view-home" class="page-view active">

    <!-- ACT I: INTERACTIVE 3D HERO MONOLITH -->
    <section id="scroll-stage-hero" class="relative min-h-screen flex items-center pt-28 pb-20 px-4 sm:px-8">
      <div class="max-w-7xl mx-auto w-full grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <div class="lg:col-span-8 space-y-6">
          <div class="inline-flex flex-wrap items-center gap-3 px-3.5 py-1.5 rounded-full glass-panel text-xs font-mono tracking-widest text-platinum uppercase">
            <span class="text-crimson font-bold">UNOFFICIAL TRIBUTE</span>
            <span class="text-platinum/30">|</span>
            <span>BEIRUT &bull; TORONTO &bull; LOS ANGELES</span>
          </div>

          <h1 class="font-display text-5xl sm:text-7xl lg:text-8xl font-extrabold tracking-tight leading-[0.95] metallic-text hero-kinetic">
            KEANU<br/>REEVES
          </h1>

          <div class="anamorphic-flare w-48 sm:w-80"></div>

          <p class="max-w-2xl text-base sm:text-xl text-platinum/85 font-light leading-relaxed">
            Four decades of mythic cinema, kinetic action choreography, cybernetic philosophy, and alt-rock basslines. Move your cursor to bend the volumetric field or scroll to descend through <span class="text-matrixGreen font-mono text-sm">THE CONSTRUCT</span> and <span class="text-crimsonGlow font-semibold">THE CONTINENTAL</span>.
          </p>

          <div class="flex flex-wrap items-center gap-4 pt-2">
            <button onclick="navigateTo('movies')" class="px-6 py-3.5 rounded-xl bg-crimson hover:bg-crimsonGlow text-white font-semibold text-sm tracking-wider uppercase shadow-[0_0_30px_rgba(184,12,36,0.5)] transition-all transform hover:-translate-y-0.5">
              Explore Filmography
            </button>
            <button onclick="navigateTo('timeline')" class="px-6 py-3.5 rounded-xl glass-panel hover:border-platinum/40 text-cloud font-medium text-sm tracking-wider uppercase transition-all">
              Interactive Timeline
            </button>
            <button onclick="triggerGlitchPulse()" class="px-4 py-3.5 rounded-xl border border-platinum/20 hover:border-matrixGreen/60 text-xs font-mono text-platinum/80 hover:text-matrixGreen transition-all">
              [ Trigger Shader Pulse ]
            </button>
          </div>
        </div>

        <!-- Floating Telemetry / 2.5D Parallax Card -->
        <div class="lg:col-span-4">
          <div class="glass-panel rounded-3xl p-6 space-y-5 border-t border-platinum/25 relative overflow-hidden">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
              <span class="font-mono text-xs tracking-widest text-platinum/60 uppercase">ARCHIVE TELEMETRY</span>
              <span class="font-mono text-xs text-crimson font-bold">LIVE WEBGL</span>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="p-3.5 rounded-2xl bg-black/40 border border-white/5">
                <div class="font-display text-2xl sm:text-3xl font-bold text-white">70+</div>
                <div class="font-mono text-[11px] text-platinum/60 uppercase mt-1">Feature Films</div>
              </div>
              <div class="p-3.5 rounded-2xl bg-black/40 border border-white/5">
                <div class="font-display text-2xl sm:text-3xl font-bold text-crimson">$4.6B+</div>
                <div class="font-mono text-[11px] text-platinum/60 uppercase mt-1">Global Box Office</div>
              </div>
              <div class="p-3.5 rounded-2xl bg-black/40 border border-white/5">
                <div class="font-display text-2xl sm:text-3xl font-bold text-platinum">1991</div>
                <div class="font-mono text-[11px] text-platinum/60 uppercase mt-1">Dogstar Founded</div>
              </div>
              <div class="p-3.5 rounded-2xl bg-black/40 border border-white/5">
                <div class="font-display text-2xl sm:text-3xl font-bold text-white">2011</div>
                <div class="font-mono text-[11px] text-platinum/60 uppercase mt-1">ARCH Motorcycle</div>
              </div>
            </div>
            <p class="text-xs text-platinum/70 leading-relaxed">
              Interactive 3D scene renders physically based metallic shaders, real-time Simplex noise displacement, and post-processed optical bloom.
            </p>
          </div>
        </div>
      </div>

      <!-- Scroll Cue -->
      <div class="absolute bottom-6 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-75">
        <span class="font-mono text-[10px] tracking-[0.3em] uppercase text-platinum">Scroll to Shift Reality</span>
        <div class="w-px h-8 bg-gradient-to-b from-crimson to-transparent"></div>
      </div>
    </section>

    <!-- ACT II: THE MATRIX SHADER REALM -->
    <section id="scroll-stage-matrix" class="relative min-h-screen flex items-center py-24 px-4 sm:px-8">
      <div class="max-w-7xl mx-auto w-full grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-span-7 glass-panel rounded-3xl p-6 sm:p-10 border-l-4 border-l-matrixGreen space-y-6">
          <div class="flex items-center justify-between">
            <span class="font-mono text-xs tracking-[0.25em] text-matrixGreen uppercase">02 // CONSTRUCT SIMULATION</span>
            <span class="font-mono text-xs text-platinum/50">GLSL ATLAS + CRT SCANLINES</span>
          </div>
          <h2 class="font-display text-3xl sm:text-5xl font-extrabold text-white tracking-tight">
            FREE YOUR MIND.<br/>
            <span class="text-matrixGreen">THE MATRIX (1999–2021)</span>
          </h2>
          <p class="text-platinum/85 text-sm sm:text-base leading-relaxed">
            As Thomas A. Anderson / Neo, Keanu Reeves redefined modern sci-fi cinema and wire-fu action choreography. The background WebGL stage shifts into a GPU-accelerated digital rain shader plane with procedural Katakana &amp; Latin glyph atlases, RGB channel splitting, and holographic floor grids.
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-2">
            <button onclick="setMatrixIntensity(1.0)" class="p-3 rounded-xl bg-matrixGreen/10 hover:bg-matrixGreen/20 border border-matrixGreen/40 text-left transition">
              <div class="font-mono text-xs text-matrixGreen font-bold">STANDARD CODE</div>
              <div class="text-[11px] text-platinum/70 mt-0.5">Balanced phosphor rain</div>
            </button>
            <button onclick="setMatrixIntensity(2.4)" class="p-3 rounded-xl bg-matrixGreen/10 hover:bg-matrixGreen/20 border border-matrixGreen/40 text-left transition">
              <div class="font-mono text-xs text-matrixGreen font-bold">OVERCLOCKED</div>
              <div class="text-[11px] text-platinum/70 mt-0.5">High-velocity glyph stream</div>
            </button>
            <button onclick="openMovieDetail('matrix')" class="p-3 rounded-xl bg-white/5 hover:bg-white/15 border border-platinum/25 text-left transition">
              <div class="font-mono text-xs text-white font-bold">INSPECT FILM &rarr;</div>
              <div class="text-[11px] text-platinum/70 mt-0.5">Dossier &amp; trivia</div>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ACT III: JOHN WICK NOIR & EMBER STAGE -->
    <section id="scroll-stage-wick" class="relative min-h-screen flex items-center py-24 px-4 sm:px-8">
      <div class="max-w-7xl mx-auto w-full grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-start-6 lg:col-span-7 glass-crimson rounded-3xl p-6 sm:p-10 space-y-6">
          <div class="flex items-center justify-between">
            <span class="font-mono text-xs tracking-[0.25em] text-crimsonGlow uppercase">03 // CONTINENTAL PROTOCOL</span>
            <span class="font-mono text-xs text-platinum/60">VOLUMETRIC EMBERS &amp; NOIR</span>
          </div>
          <h2 class="font-display text-3xl sm:text-5xl font-extrabold text-white tracking-tight">
            CONSEQUENCES.<br/>
            <span class="text-crimsonGlow">JOHN WICK (2014–2023)</span>
          </h2>
          <div class="anamorphic-flare w-full"></div>
          <p class="text-platinum/90 text-sm sm:text-base leading-relaxed">
            Training extensively in judo, Brazilian jiu-jitsu, and tactical three-gun marksmanship, Reeves brought visceral, long-take physical realism to Baba Yaga. In this stage, the 3D viewport ignites with GPU-accelerated rising embers, turbulent curl trajectories, and deep crimson rim lighting.
          </p>
          <div class="flex flex-wrap gap-3 pt-2">
            <button onclick="openMovieDetail('john-wick-4')" class="px-5 py-3 rounded-xl bg-crimson hover:bg-crimsonGlow text-white font-semibold text-xs tracking-widest uppercase transition shadow-lg">
              Inspect Chapter 4 Dossier
            </button>
            <button onclick="navigateTo('gallery')" class="px-5 py-3 rounded-xl bg-black/50 hover:bg-black/70 border border-platinum/25 text-platinum font-mono text-xs tracking-wider uppercase transition">
              Enter Noir Gallery
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- FEATURED QUICK-ACCESS PORTALS -->
    <section class="relative py-20 px-4 sm:px-8">
      <div class="max-w-7xl mx-auto space-y-8">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b border-white/10 pb-6">
          <div>
            <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">MULTI-DIMENSIONAL ARCHIVE</span>
            <h3 class="font-display text-3xl sm:text-4xl font-bold text-white mt-1">Explore All Sectors</h3>
          </div>
          <p class="text-xs sm:text-sm text-platinum/70 max-w-md">
            Every section is fully interactive—from playing Web Audio basslines in the Dogstar studio to minting your Continental Fan Pass.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
          <div onclick="navigateTo('biography')" class="glass-panel rounded-2xl p-6 cursor-pointer hover:border-crimson/60 transition group">
            <div class="font-mono text-xs text-crimson mb-3">01 // DOSSIER</div>
            <h4 class="font-display text-xl font-bold text-white group-hover:text-crimsonGlow transition">Verified Biography</h4>
            <p class="text-xs text-platinum/70 mt-2 leading-relaxed">From Beirut and Toronto theatre stages to ARCH Motorcycle and quiet philanthropy.</p>
          </div>

          <div onclick="navigateTo('dogstar')" class="glass-panel rounded-2xl p-6 cursor-pointer hover:border-crimson/60 transition group">
            <div class="font-mono text-xs text-crimson mb-3">02 // AUDIO LAB</div>
            <h4 class="font-display text-xl font-bold text-white group-hover:text-crimsonGlow transition">Dogstar &amp; Bass Synth</h4>
            <p class="text-xs text-platinum/70 mt-2 leading-relaxed">Interactive Web Audio API bass synthesizer and discography archive.</p>
          </div>

          <div onclick="navigateTo('community')" class="glass-panel rounded-2xl p-6 cursor-pointer hover:border-crimson/60 transition group">
            <div class="font-mono text-xs text-crimson mb-3">03 // TRIBUTES</div>
            <h4 class="font-display text-xl font-bold text-white group-hover:text-crimsonGlow transition">Fan Community</h4>
            <p class="text-xs text-platinum/70 mt-2 leading-relaxed">Publish tributes, upvote iconic quotes, and connect with global admirers.</p>
          </div>

          <div onclick="navigateTo('profile')" class="glass-panel rounded-2xl p-6 cursor-pointer hover:border-crimson/60 transition group">
            <div class="font-mono text-xs text-crimson mb-3">04 // CREDENTIALS</div>
            <h4 class="font-display text-xl font-bold text-white group-hover:text-crimsonGlow transition">Member Profile</h4>
            <p class="text-xs text-platinum/70 mt-2 leading-relaxed">Customize your Continental-inspired digital badge and track saved favorites.</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ===================================================================== -->
  <!-- PAGE 02: BIOGRAPHY                                                    -->
  <!-- ===================================================================== -->
  <section id="view-biography" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-6xl mx-auto space-y-12">
      <div class="glass-panel rounded-3xl p-8 sm:p-12 border-t border-platinum/20">
        <div class="inline-block px-3 py-1 rounded-full bg-crimson/20 border border-crimson/50 font-mono text-xs text-crimsonGlow uppercase mb-4">
          VERIFIED BIOGRAPHICAL RECORD
        </div>
        <h1 class="font-display text-4xl sm:text-6xl font-extrabold metallic-text">
          Keanu Charles Reeves
        </h1>
        <p class="font-mono text-xs sm:text-sm text-platinum/70 mt-3 tracking-wider">
          BORN SEPTEMBER 2, 1964 &bull; BEIRUT, LEBANON &bull; ACTOR, MUSICIAN, ENTREPRENEUR
        </p>
        <div class="anamorphic-flare w-full my-6"></div>
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 text-sm sm:text-base text-platinum/85 leading-relaxed">
          <div class="lg:col-span-2 space-y-5">
            <p>
              Born in Beirut to English costume designer Patricia Taylor and American geologist Samuel Nowlin Reeves Jr., Keanu Reeves spent his early childhood across Sydney and New York before settling in Toronto, Canada—the city he considers home. Growing up in Toronto, Reeves excelled as an ice hockey goalkeeper (earning the nickname "The Wall") while discovering his passion for acting at the Leah Posluns Theatre and De La Salle College.
            </p>
            <p>
              After early Canadian television appearances and the critically acclaimed independent drama <em>River's Edge</em> (1986), Reeves achieved international recognition as Ted "Theodore" Logan in <em>Bill &amp; Ted's Excellent Adventure</em> (1989). Rather than remaining typecast, he deliberately pivoted across genres: Gus Van Sant's poetic drama <em>My Own Private Idaho</em> (1991), Kathryn Bigelow's adrenaline classic <em>Point Break</em> (1991), and Jan de Bont's blockbuster thriller <em>Speed</em> (1994).
            </p>
            <p>
              In 1999, Reeves collaborated with the Wachowskis on <em>The Matrix</em>, a cultural and technological watershed that revolutionized visual effects and action choreography. Fifteen years later, he launched a second era-defining franchise with <em>John Wick</em> (2014), performing the vast majority of his own tactical stunt work across four critically lauded chapters.
            </p>
          </div>
          <div class="space-y-4">
            <div class="p-5 rounded-2xl bg-black/50 border border-platinum/15 space-y-3">
              <h3 class="font-display font-bold text-lg text-white">Beyond the Screen</h3>
              <ul class="space-y-2.5 text-xs text-platinum/80">
                <li class="flex items-start gap-2">
                  <span class="text-crimson font-bold">&bull;</span>
                  <span><strong>Dogstar (1991–Present):</strong> Co-founded the Los Angeles alternative rock band as bassist, touring globally and releasing <em>Somewhere Between the Power Lines and Palm Trees</em> (2023).</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="text-crimson font-bold">&bull;</span>
                  <span><strong>ARCH Motorcycle (2011):</strong> Co-founded bespoke performance cruiser manufacturer ARCH Motorcycle with Gard Hollinger in California.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="text-crimson font-bold">&bull;</span>
                  <span><strong>BRZRKR &amp; Publishing:</strong> Co-created the record-breaking comic series <em>BRZRKR</em> and co-founded artists' book publisher X Artists' Books.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="text-crimson font-bold">&bull;</span>
                  <span><strong>Philanthropy:</strong> Quietly funds pediatric hospitals and cancer research foundations without seeking public attribution.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 03: INTERACTIVE CAREER TIMELINE                                  -->
  <!-- ===================================================================== -->
  <section id="view-timeline" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-6xl mx-auto space-y-10">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">CHRONOLOGICAL ARCHIVE</span>
          <h1 class="font-display text-4xl sm:text-5xl font-extrabold text-white mt-1">Career Milestones</h1>
        </div>
        <div class="flex flex-wrap gap-2">
          <button onclick="filterTimeline('all')" class="tl-filter active px-3.5 py-2 rounded-xl text-xs font-mono bg-crimson text-white">ALL ERAS</button>
          <button onclick="filterTimeline('early')" class="tl-filter px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-platinum hover:text-white">1986–1994</button>
          <button onclick="filterTimeline('matrix')" class="tl-filter px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-platinum hover:text-white">1999–2013</button>
          <button onclick="filterTimeline('wick')" class="tl-filter px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-platinum hover:text-white">2014–PRESENT</button>
        </div>
      </div>

      <div id="timeline-container" class="relative border-l-2 border-crimson/50 ml-3 sm:ml-6 pl-6 sm:pl-10 space-y-8">
        <!-- Populated dynamically via JS -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 04: INTERACTIVE MOVIE COLLECTION (3D TILT CARDS)                 -->
  <!-- ===================================================================== -->
  <section id="view-movies" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-7xl mx-auto space-y-8">
      <div class="glass-panel rounded-3xl p-6 sm:p-8 flex flex-col lg:flex-row lg:items-center justify-between gap-6">
        <div>
          <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">3D PERSPECTIVE CATALOG</span>
          <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white mt-1">Filmography Vault</h1>
          <p class="text-xs sm:text-sm text-platinum/75 mt-2">
            Move cursor across any card for real-time 3D specular reflection. Select a film to launch its full cinematic dossier.
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <input id="movie-search" type="text" oninput="renderMovies()" placeholder="Search title, character, director..." class="px-4 py-2.5 rounded-xl bg-black/60 border border-platinum/20 text-xs text-white placeholder-platinum/40 focus:outline-none focus:border-crimson w-full sm:w-60" />
          <select id="movie-genre-filter" onchange="renderMovies()" class="px-4 py-2.5 rounded-xl bg-black/60 border border-platinum/20 text-xs text-platinum focus:outline-none focus:border-crimson">
            <option value="ALL">All Genres</option>
            <option value="Action">Action / Noir</option>
            <option value="Sci-Fi">Sci-Fi / Cyberpunk</option>
            <option value="Drama">Drama / Thriller</option>
            <option value="Comedy">Comedy / Cult</option>
          </select>
        </div>
      </div>

      <div id="movies-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        <!-- Populated dynamically via JS -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 05: INDIVIDUAL MOVIE DETAILS MODAL / FULL VIEW                   -->
  <!-- ===================================================================== -->
  <div id="movie-detail-modal" class="fixed inset-0 z-[80] hidden overflow-y-auto bg-obsidian/90 backdrop-blur-2xl p-4 sm:p-8">
    <div class="max-w-5xl mx-auto my-8 glass-crimson rounded-3xl overflow-hidden border border-platinum/25 shadow-2xl">
      <div id="movie-detail-content">
        <!-- Populated dynamically when a movie is opened -->
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- PAGE 06: DOGSTAR & MUSIC (INTERACTIVE WEB AUDIO BASS STUDIO)          -->
  <!-- ===================================================================== -->
  <section id="view-dogstar" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-6xl mx-auto space-y-10">
      <div class="glass-panel rounded-3xl p-6 sm:p-10 space-y-6">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-white/10 pb-6">
          <div>
            <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">SONIC ARCHIVE // 1991 – PRESENT</span>
            <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white mt-1">Dogstar &amp; Music</h1>
            <p class="text-xs sm:text-sm text-platinum/75 mt-2 max-w-2xl">
              Before <em>Speed</em> and <em>The Matrix</em>, Keanu Reeves co-founded Los Angeles alternative rock trio <strong>Dogstar</strong> alongside Bret Domrose and Robert Mailhouse. Trigger the live Web Audio API bass synthesizer below to audition Keanu's signature P-Bass grooves.
            </p>
          </div>
          <button id="bass-toggle-btn" onclick="toggleDogstarSynth()" class="px-6 py-4 rounded-2xl bg-crimson hover:bg-crimsonGlow text-white font-mono text-xs font-bold tracking-widest uppercase shadow-[0_0_25px_rgba(184,12,36,0.5)] transition">
            &#9654; Activate Bass Groove
          </button>
        </div>

        <!-- Real-Time Audio Frequency Visualizer Canvas -->
        <div class="relative rounded-2xl overflow-hidden bg-black/70 border border-platinum/15 p-4">
          <canvas id="audio-visualizer-canvas" class="w-full h-44 block rounded-xl"></canvas>
          <div class="flex flex-wrap items-center justify-between gap-3 mt-4">
            <div class="flex flex-wrap gap-2">
              <button onclick="pluckBassNote(55.00, 'A1')" class="px-4 py-2.5 rounded-xl bg-white/5 hover:bg-crimson/40 border border-platinum/20 font-mono text-xs text-white transition">String E (A1)</button>
              <button onclick="pluckBassNote(65.41, 'C2')" class="px-4 py-2.5 rounded-xl bg-white/5 hover:bg-crimson/40 border border-platinum/20 font-mono text-xs text-white transition">String A (C2)</button>
              <button onclick="pluckBassNote(73.42, 'D2')" class="px-4 py-2.5 rounded-xl bg-white/5 hover:bg-crimson/40 border border-platinum/20 font-mono text-xs text-white transition">String D (D2)</button>
              <button onclick="pluckBassNote(82.41, 'E2')" class="px-4 py-2.5 rounded-xl bg-white/5 hover:bg-crimson/40 border border-platinum/20 font-mono text-xs text-white transition">String G (E2)</button>
            </div>
            <span id="synth-readout" class="font-mono text-xs text-platinum/60">AUDIO ENGINE: STANDBY</span>
          </div>
        </div>

        <!-- Discography Grid -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 pt-2">
          <div class="p-6 rounded-2xl bg-black/50 border border-platinum/15 space-y-3">
            <span class="font-mono text-xs text-crimson">1996 // DEBUT LP</span>
            <h3 class="font-display text-xl font-bold text-white">Our Little Visionary</h3>
            <p class="text-xs text-platinum/75 leading-relaxed">
              Raw 1990s Southern California alt-rock featuring driving melodic basslines and introspective lyrics, recorded after the band's early club tours.
            </p>
            <div class="font-mono text-[11px] text-platinum/50 pt-2 border-t border-white/10">Key Tracks: "Honesty Anyway", "Breathe"</div>
          </div>

          <div class="p-6 rounded-2xl bg-black/50 border border-platinum/15 space-y-3">
            <span class="font-mono text-xs text-crimson">2000 // SOPHOMORE LP</span>
            <h3 class="font-display text-xl font-bold text-white">Happy Ending</h3>
            <p class="text-xs text-platinum/75 leading-relaxed">
              Produced with Richie Zito, expanding their sonic palette with layered guitars, tight rhythm arrangements, and international festival appearances including Glastonbury.
            </p>
            <div class="font-mono text-[11px] text-platinum/50 pt-2 border-t border-white/10">Key Tracks: "Cornerstore", "Slip Away"</div>
          </div>

          <div class="p-6 rounded-2xl bg-black/50 border border-crimson/40 space-y-3">
            <span class="font-mono text-xs text-crimsonGlow">2023 // REUNION LP</span>
            <h3 class="font-display text-xl font-bold text-white">Somewhere Between the Power Lines and Palm Trees</h3>
            <p class="text-xs text-platinum/75 leading-relaxed">
              Marking Dogstar's celebrated return after two decades, debuting at BottleRock Napa Valley and launching a sold-out world tour across North America, Europe, and Japan.
            </p>
            <div class="font-mono text-[11px] text-platinum/50 pt-2 border-t border-white/10">Key Tracks: "Everything Turns Around", "Breach"</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 07: CINEMATIC PHOTO GALLERY (GENERATIVE ART & SHADER FILTERS)    -->
  <!-- ===================================================================== -->
  <section id="view-gallery" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-7xl mx-auto space-y-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">VISUAL EXHIBITION</span>
          <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white mt-1">Cinematic Visual Gallery</h1>
          <p class="text-xs sm:text-sm text-platinum/70 mt-1">
            Procedural noir, cyber-construct, and neon-crimson visual tributes rendered with real-time CSS/Shader color grading filters.
          </p>
        </div>

        <div class="flex flex-wrap gap-2">
          <button onclick="setGalleryGrade('none')" class="px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-white hover:border-crimson">NATURAL GRADE</button>
          <button onclick="setGalleryGrade('noir')" class="px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-platinum hover:border-crimson">SILVER NOIR</button>
          <button onclick="setGalleryGrade('matrix')" class="px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-matrixGreen hover:border-matrixGreen">PHOSPHOR CRT</button>
          <button onclick="setGalleryGrade('crimson')" class="px-3.5 py-2 rounded-xl text-xs font-mono glass-panel text-crimsonGlow hover:border-crimson">CONTINENTAL RED</button>
        </div>
      </div>

      <div id="gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Populated dynamically via JS -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 08: FAN COMMUNITY (LIVE TRIBUTE BOARD)                           -->
  <!-- ===================================================================== -->
  <section id="view-community" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-5xl mx-auto space-y-8">
      <div class="glass-panel rounded-3xl p-6 sm:p-8 space-y-6">
        <div>
          <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">GLOBAL COLLECTIVE</span>
          <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white mt-1">Fan Community Board</h1>
          <p class="text-xs sm:text-sm text-platinum/75 mt-1">
            Share your favorite Keanu Reeves film memory, quote, or Dogstar concert moment. Stored locally in your session.
          </p>
        </div>

        <form onsubmit="submitTribute(event)" class="grid grid-cols-1 sm:grid-cols-4 gap-3 bg-black/40 p-4 rounded-2xl border border-white/10">
          <input id="tribute-author" type="text" required maxlength="32" placeholder="Your Handle (e.g. Neo_99)" class="px-4 py-3 rounded-xl bg-obsidian border border-platinum/20 text-xs text-white focus:outline-none focus:border-crimson" />
          <select id="tribute-era" class="px-4 py-3 rounded-xl bg-obsidian border border-platinum/20 text-xs text-platinum focus:outline-none focus:border-crimson">
            <option value="The Matrix">Era: The Matrix</option>
            <option value="John Wick">Era: John Wick</option>
            <option value="Point Break / Speed">Era: 90s Action</option>
            <option value="Bill & Ted">Era: Bill &amp; Ted</option>
            <option value="Dogstar / ARCH">Era: Dogstar &amp; ARCH</option>
          </select>
          <input id="tribute-text" type="text" required maxlength="220" placeholder="Write your tribute message..." class="sm:col-span-2 px-4 py-3 rounded-xl bg-obsidian border border-platinum/20 text-xs text-white focus:outline-none focus:border-crimson" />
          <button type="submit" class="sm:col-span-4 py-3 rounded-xl bg-crimson hover:bg-crimsonGlow text-white font-mono text-xs font-bold tracking-widest uppercase transition">
            Transmit Tribute to Archive
          </button>
        </form>

        <div id="community-feed" class="space-y-4">
          <!-- Populated dynamically via JS -->
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 09: MEMBER PROFILE (CONTINENTAL FAN PASS)                        -->
  <!-- ===================================================================== -->
  <section id="view-profile" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-5xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
      <!-- Digital Membership Card -->
      <div class="lg:col-span-6">
        <div class="glass-crimson rounded-3xl p-8 border border-platinum/30 relative overflow-hidden space-y-6 shadow-[0_25px_70px_rgba(184,12,36,0.25)]">
          <div class="flex items-center justify-between">
            <span class="font-mono text-xs tracking-[0.25em] text-platinum uppercase">CONTINENTAL ARCHIVE PASS</span>
            <span class="px-2.5 py-1 rounded-md bg-black/60 border border-crimson text-[10px] font-mono text-crimsonGlow font-bold">VERIFIED MEMBER</span>
          </div>

          <div class="py-4 border-y border-white/15 flex items-center gap-5">
            <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-platinum via-crimson to-black flex items-center justify-center font-display text-2xl font-extrabold text-white shadow-inner">
              <span id="profile-avatar-initials">KR</span>
            </div>
            <div>
              <h2 id="profile-display-name" class="font-display text-2xl font-bold text-white">Operator_01</h2>
              <p id="profile-display-title" class="font-mono text-xs text-platinum/75 mt-0.5">RANK: HIGH TABLE ARCHITECT</p>
              <p id="profile-display-era" class="font-mono text-[11px] text-crimsonGlow mt-1">PRIMARY REALM: THE MATRIX</p>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-3 text-center">
            <div class="p-3 rounded-xl bg-black/50">
              <div id="profile-stat-favs" class="font-display text-xl font-bold text-white">0</div>
              <div class="font-mono text-[10px] text-platinum/60 uppercase">Saved Films</div>
            </div>
            <div class="p-3 rounded-xl bg-black/50">
              <div id="profile-stat-posts" class="font-display text-xl font-bold text-crimsonGlow">0</div>
              <div class="font-mono text-[10px] text-platinum/60 uppercase">Tributes</div>
            </div>
            <div class="p-3 rounded-xl bg-black/50">
              <div class="font-display text-xl font-bold text-matrixGreen">60 FPS</div>
              <div class="font-mono text-[10px] text-platinum/60 uppercase">GPU Sync</div>
            </div>
          </div>

          <div class="font-mono text-[10px] text-platinum/50 flex justify-between pt-2">
            <span>ID: KR-FB-2026-8841</span>
            <span>UNOFFICIAL FAN CREDENTIAL</span>
          </div>
        </div>
      </div>

      <!-- Profile Customization Form -->
      <div class="lg:col-span-6 glass-panel rounded-3xl p-8 space-y-5">
        <h3 class="font-display text-2xl font-bold text-white">Customize Fan Credentials</h3>
        <div class="space-y-4">
          <div>
            <label class="block font-mono text-xs text-platinum/70 uppercase mb-1.5">Operative Callsign</label>
            <input id="input-profile-name" type="text" maxlength="24" value="Operator_01" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-platinum/20 text-sm text-white focus:outline-none focus:border-crimson" />
          </div>
          <div>
            <label class="block font-mono text-xs text-platinum/70 uppercase mb-1.5">Honorific Rank</label>
            <select id="input-profile-rank" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-platinum/20 text-sm text-platinum focus:outline-none focus:border-crimson">
              <option value="HIGH TABLE ARCHITECT">High Table Architect</option>
              <option value="ZION HOVERCRAFT CAPTAIN">Zion Hovercraft Captain</option>
              <option value="WYLD STALLYNS ROADIE">Wyld Stallyns Roadie</option>
              <option value="ARCH MOTORCYCLE RIDER">ARCH Motorcycle Rider</option>
            </select>
          </div>
          <div>
            <label class="block font-mono text-xs text-platinum/70 uppercase mb-1.5">Favorite Cinematic Realm</label>
            <select id="input-profile-era" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-platinum/20 text-sm text-platinum focus:outline-none focus:border-crimson">
              <option value="THE MATRIX">The Matrix (1999)</option>
              <option value="JOHN WICK">John Wick (2014–2023)</option>
              <option value="POINT BREAK">Point Break (1991)</option>
              <option value="CONSTANTINE">Constantine (2005)</option>
              <option value="CYBERPUNK 2077">Cyberpunk 2077 (Johnny Silverhand)</option>
            </select>
          </div>
          <button onclick="saveProfile()" class="w-full py-3.5 rounded-xl bg-crimson hover:bg-crimsonGlow text-white font-mono text-xs font-bold tracking-widest uppercase transition">
            Update Digital Pass
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 10: FAVORITES VAULT                                              -->
  <!-- ===================================================================== -->
  <section id="view-favorites" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-7xl mx-auto space-y-8">
      <div class="glass-panel rounded-3xl p-6 sm:p-8 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <span class="font-mono text-xs tracking-[0.25em] text-crimson uppercase">PERSONAL CURATION</span>
          <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white mt-1">Saved Favorites</h1>
          <p class="text-xs sm:text-sm text-platinum/75 mt-1">
            Bookmark films from the Filmography Vault to curate your personal Keanu Reeves marathon watchlist.
          </p>
        </div>
        <button onclick="navigateTo('movies')" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-mono text-white uppercase transition">
          + Browse More Films
        </button>
      </div>

      <div id="favorites-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Populated dynamically via JS -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- PAGE 11: ABOUT & UNOFFICIAL FAN PROJECT DISCLAIMER                    -->
  <!-- ===================================================================== -->
  <section id="view-about" class="page-view pt-28 pb-24 px-4 sm:px-8">
    <div class="max-w-4xl mx-auto space-y-8">
      <div class="glass-crimson rounded-3xl p-8 sm:p-12 space-y-6">
        <div class="inline-block px-3 py-1 rounded-full bg-black/60 border border-crimson font-mono text-xs text-crimsonGlow uppercase">
          IMPORTANT NOTICE &amp; ARCHITECTURE
        </div>
        <h1 class="font-display text-3xl sm:text-5xl font-extrabold text-white">
          About Keanu Reeves Fan Base
        </h1>
        <p class="text-sm sm:text-base text-platinum/90 leading-relaxed">
          <strong>Disclaimer:</strong> <em>Keanu Reeves Fan Base</em> is an <strong>independent, unofficial fan-made digital tribute</strong> created purely for artistic, educational, and celebratory purposes. This website is not affiliated with, endorsed by, sponsored by, or officially connected to Keanu Reeves, Lionsgate, Warner Bros., Dogstar, ARCH Motorcycle, or any associated studios or management entities. All film titles, character names, and trademarks belong to their respective owners.
        </p>

        <div class="anamorphic-flare w-full"></div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
          <div class="p-5 rounded-2xl bg-black/50 border border-white/10 space-y-2">
            <h3 class="font-display font-bold text-white">Real-Time Graphics Stack</h3>
            <p class="text-xs text-platinum/75 leading-relaxed">
              Powered by Three.js WebGL, custom GLSL vertex/fragment shaders (3D Simplex noise displacement, procedural glyph atlas Matrix rain, CRT scanlines, chromatic aberration), and UnrealBloomPass post-processing.
            </p>
          </div>
          <div class="p-5 rounded-2xl bg-black/50 border border-white/10 space-y-2">
            <h3 class="font-display font-bold text-white">Performance &amp; Accessibility</h3>
            <p class="text-xs text-platinum/75 leading-relaxed">
              Features adaptive Device Pixel Ratio scaling (capped at 2.0 for 60 FPS mobile performance), automatic <code>prefers-reduced-motion</code> detection, and graceful fallback rendering.
            </p>
          </div>
        </div>

        <div class="pt-4 flex flex-wrap items-center justify-between gap-4 border-t border-white/10">
          <span class="font-mono text-xs text-platinum/60">RENDER QUALITY &amp; MOTION CONTROL</span>
          <button id="motion-toggle-btn" onclick="toggleReducedMotion()" class="px-4 py-2.5 rounded-xl bg-black/60 hover:bg-black/80 border border-platinum/25 font-mono text-xs text-white transition">
            Motion Mode: FULL CINEMATIC (60 FPS)
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Toast Notification Banner -->
  <div id="toast-banner" class="fixed bottom-5 right-5 z-[95] hidden glass-panel border-l-4 border-l-crimson px-5 py-3.5 rounded-2xl shadow-2xl max-w-sm">
    <div id="toast-message" class="font-mono text-xs text-white">Notification</div>
  </div>

  <!-- ===================================================================== -->
  <!-- APPLICATION LOGIC, DATA, WEB AUDIO & THREE.JS SHADER ENGINE           -->
  <!-- ===================================================================== -->
  <script>
    // =========================================================================
    // 1. VERIFIED FILMOGRAPHY & BIOGRAPHICAL DATASET
    // =========================================================================
    const MOVIES_DATA = [
      {
        id: 'john-wick-4',
        title: 'John Wick: Chapter 4',
        year: 2023,
        genre: 'Action',
        character: 'John Wick (Jardani Jovonovich)',
        director: 'Chad Stahelski',
        boxOffice: '$440.1M',
        rating: '94% RT',
        accent: '#B80C24',
        era: 'wick',
        synopsis: 'With the price on his head ever increasing, legendary hitman John Wick takes his fight against the High Table global as he seeks out the most powerful players in the underworld, from New York to Paris, Japan, and Berlin.',
        trivia: 'Keanu Reeves trained for months in drift driving, judo, and tactical marksmanship, famously filming the grueling 222-step Sacré-Cœur staircase sequence over seven nights.'
      },
      {
        id: 'matrix',
        title: 'The Matrix',
        year: 1999,
        genre: 'Sci-Fi',
        character: 'Thomas A. Anderson / Neo',
        director: 'The Wachowskis',
        boxOffice: '$467.2M',
        rating: '83% RT • 4 Oscars',
        accent: '#00FF66',
        era: 'matrix',
        synopsis: 'A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.',
        trivia: 'Reeves trained in Kung Fu under Yuen Woo-ping for four months despite recovering from cervical spine surgery, performing his own wire stunts.'
      },
      {
        id: 'john-wick-1',
        title: 'John Wick',
        year: 2014,
        genre: 'Action',
        character: 'John Wick',
        director: 'Chad Stahelski',
        boxOffice: '$86.1M',
        rating: '86% RT',
        accent: '#B80C24',
        era: 'wick',
        synopsis: 'An ex-hitman comes out of retirement to track down the gangsters that killed his dog and stole his car—the final gift from his late wife.',
        trivia: 'Originally titled "Scorn," Reeves suggested renaming the film after his character because he loved the mythic resonance of the name John Wick.'
      },
      {
        id: 'speed',
        title: 'Speed',
        year: 1994,
        genre: 'Action',
        character: 'Officer Jack Traven',
        director: 'Jan de Bont',
        boxOffice: '$350.4M',
        rating: '95% RT • 2 Oscars',
        accent: '#E2E4E9',
        era: 'early',
        synopsis: 'A young LAPD SWAT officer must prevent a bomb exploding aboard a city bus by keeping its speed above 50 mph.',
        trivia: 'Reeves performed the high-speed jump from a moving Jaguar onto the side of the moving bus himself without a stunt double.'
      },
      {
        id: 'point-break',
        title: 'Point Break',
        year: 1991,
        genre: 'Action',
        character: 'Special Agent Johnny Utah',
        director: 'Kathryn Bigelow',
        boxOffice: '$83.5M',
        rating: '70% RT • Cult Classic',
        accent: '#38BDF8',
        era: 'early',
        synopsis: 'An F.B.I. agent goes undercover to catch a gang of surfers who may be bank robbers led by the charismatic Bodhi.',
        trivia: 'Reeves learned to surf specifically for the role and continued surfing for decades afterward.'
      },
      {
        id: 'constantine',
        title: 'Constantine',
        year: 2005,
        genre: 'Sci-Fi',
        character: 'John Constantine',
        director: 'Francis Lawrence',
        boxOffice: '$230.9M',
        rating: 'Cult Favorite',
        accent: '#F59E0B',
        era: 'matrix',
        synopsis: 'Supernatural exorcist and demonologist John Constantine helps a policewoman prove her sister’s death was not a suicide, uncovering a demonic conspiracy.',
        trivia: 'Reeves has repeatedly cited John Constantine as one of the characters he has most wanted to revisit.'
      },
      {
        id: 'bill-and-ted',
        title: "Bill & Ted's Excellent Adventure",
        year: 1989,
        genre: 'Comedy',
        character: 'Ted "Theodore" Logan',
        director: 'Stephen Herek',
        boxOffice: '$40.5M',
        rating: '82% RT',
        accent: '#A855F7',
        era: 'early',
        synopsis: 'Two seemingly dumb teens set off on a quest to prepare the ultimate historical presentation with the help of a time-traveling phone booth.',
        trivia: 'Keanu Reeves and co-star Alex Winter have maintained a close, lifelong friendship for over 35 years.'
      },
      {
        id: 'devils-advocate',
        title: "The Devil's Advocate",
        year: 1997,
        genre: 'Drama',
        character: 'Kevin Lomax',
        director: 'Taylor Hackford',
        boxOffice: '$153.0M',
        rating: '64% RT',
        accent: '#B80C24',
        era: 'early',
        synopsis: 'An exceptionally adept Florida lawyer is offered a high-end job at a prestigious New York City law firm with a high-end boss—the biggest opportunity of his career.',
        trivia: 'Reeves famously deferred a portion of his salary so the studio could afford to cast Al Pacino as John Milton.'
      }
    ];

    const TIMELINE_DATA = [
      { year: '1986', era: 'early', title: "River's Edge & Early Breakthrough", desc: 'Delivers a haunting, critically praised performance as Matt in Tim Hunter’s indie drama, establishing his naturalistic screen presence.' },
      { year: '1989', era: 'early', title: "Bill & Ted's Excellent Adventure", desc: 'Becomes a pop-culture icon overnight as Ted "Theodore" Logan, spawning a beloved trilogy.' },
      { year: '1991', era: 'early', title: 'Point Break, My Own Private Idaho & Dogstar', desc: 'Balances Kathryn Bigelow’s adrenaline action with Gus Van Sant’s Shakespearean indie drama—while co-founding alt-rock band Dogstar.' },
      { year: '1994', era: 'early', title: 'Speed', desc: 'Transforms into a global action superstar as LAPD officer Jack Traven in Jan de Bont’s relentless thriller.' },
      { year: '1999', era: 'matrix', title: 'The Matrix', desc: 'Redefines modern cinema as Neo, pioneering Bullet Time visual effects and philosophical cyberpunk storytelling.' },
      { year: '2005', era: 'matrix', title: 'Constantine', desc: 'Portrays cynical occult detective John Constantine in a stylish noir-supernatural adaptation that became an enduring cult classic.' },
      { year: '2011', era: 'matrix', title: 'Co-Founding ARCH Motorcycle', desc: 'Partners with custom builder Gard Hollinger to establish ARCH Motorcycle, engineering bespoke American performance cruisers.' },
      { year: '2014', era: 'wick', title: 'John Wick', desc: 'Reinvents modern action cinema with long-take gun-fu choreography and rich underworld mythology.' },
      { year: '2020', era: 'wick', title: 'Cyberpunk 2077 (Johnny Silverhand)', desc: 'Provides full motion-capture and voice performance for rebellious rockerboy Johnny Silverhand in CD Projekt Red’s sprawling RPG.' },
      { year: '2023', era: 'wick', title: 'John Wick: Chapter 4 & Dogstar World Tour', desc: 'Achieves franchise-best box office and critical acclaim while returning to international festival stages with Dogstar.' }
    ];

    const GALLERY_ITEMS = [
      { id: 'g1', title: 'THE MONOLITH // TORONTO TO TOKYO', tag: 'NOIR PORTRAITURE', palette: 'from-zinc-900 via-neutral-800 to-black', accent: '#E2E4E9', quote: '“Every struggle in your life has shaped you into the person you are today.”' },
      { id: 'g2', title: 'CONSTRUCT OVERRIDE // 010110', tag: 'CYBERPUNK MATRIX', palette: 'from-emerald-950 via-black to-zinc-950', accent: '#00FF66', quote: '“I know kung fu.”' },
      { id: 'g3', title: 'BABA YAGA // CONTINENTAL ROOFTOP', tag: 'CRIMSON NOIR', palette: 'from-red-950 via-zinc-950 to-black', accent: '#B80C24', quote: '“People keep asking if I’m back... Yeah, I’m thinking I’m back.”' },
      { id: 'g4', title: 'PACIFIC COAST // ARCH KRGT-1', tag: 'CHROME & CARBON', palette: 'from-slate-900 via-zinc-900 to-black', accent: '#E2E4E9', quote: '“When you ride a motorcycle, you’re completely present in the moment.”' },
      { id: 'g5', title: 'DOGSTAR // SUNSET STRIP BASS', tag: 'ANALOG SOUNDSTAGE', palette: 'from-amber-950 via-stone-950 to-black', accent: '#F59E0B', quote: '“Playing music with friends is pure joy and grounding.”' },
      { id: 'g6', title: 'NIGHT CITY // SILVERHAND REBELLION', tag: 'NEON CHROMATIC', palette: 'from-rose-950 via-slate-950 to-black', accent: '#E61938', quote: '“Wake the f*** up, Samurai.”' }
    ];

    // =========================================================================
    // 2. STATE MANAGEMENT (LOCALSTORAGE PERSISTENCE)
    // =========================================================================
    let state = {
      currentView: 'home',
      favorites: JSON.parse(localStorage.getItem('kr_favorites') || '["john-wick-4", "matrix"]'),
      tributes: JSON.parse(localStorage.getItem('kr_tributes') || JSON.stringify([
        { id: 1, author: 'Trinity_Zion', era: 'The Matrix', text: 'Seeing The Matrix in 1999 changed how I viewed cinema forever. Timeless artistry.', likes: 48, time: '2h ago' },
        { id: 2, author: 'Charon_NYC', era: 'John Wick', text: 'The dedication to martial arts and practical stunt choreography in Chapter 4 is unmatched.', likes: 35, time: '5h ago' },
        { id: 3, author: 'Silverhand_2077', era: 'Dogstar / ARCH', text: 'Caught Dogstar live on their reunion tour—Keanu’s joy on bass is infectious!', likes: 29, time: '1d ago' }
      ])),
      profile: JSON.parse(localStorage.getItem('kr_profile') || JSON.stringify({
        name: 'Operator_01',
        rank: 'HIGH TABLE ARCHITECT',
        era: 'THE MATRIX'
      })),
      reducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)').matches
    };

    function persistState() {
      localStorage.setItem('kr_favorites', JSON.stringify(state.favorites));
      localStorage.setItem('kr_tributes', JSON.stringify(state.tributes));
      localStorage.setItem('kr_profile', JSON.stringify(state.profile));
      updateFavBadges();
      updateProfileUI();
    }

    function showToast(msg) {
      const banner = document.getElementById('toast-banner');
      const text = document.getElementById('toast-message');
      text.textContent = msg;
      banner.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => banner.classList.add('hidden'), 3200);
    }

    // =========================================================================
    // 3. NAVIGATION & SHADER GLITCH TRANSITIONS
    // =========================================================================
    function triggerGlitchPulse() {
      const overlay = document.getElementById('shader-transition-overlay');
      if (!state.reducedMotion && window.gsap) {
        gsap.fromTo(overlay,
          { opacity: 0.85, scaleY: 1.04 },
          { opacity: 0, scaleY: 1, duration: 0.45, ease: 'power3.out' }
        );
      }
      if (window.shaderUniforms) {
        window.shaderUniforms.uGlitch.value = 1.0;
        gsap.to(window.shaderUniforms.uGlitch, { value: 0.0, duration: 0.65, ease: 'power2.out' });
      }
    }

    function navigateTo(viewId) {
      if (state.currentView === viewId) {
        window.scrollTo({ top: 0, behavior: 'smooth' });
        return;
      }

      triggerGlitchPulse();
      state.currentView = viewId;

      document.querySelectorAll('.page-view').forEach(el => el.classList.remove('active'));
      const target = document.getElementById(`view-${viewId}`);
      if (target) {
        target.classList.add('active');
      }

      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.nav === viewId);
      });

      // Sync WebGL stage preset based on page
      if (window.setWebGLSceneMode) {
        if (viewId === 'dogstar') window.setWebGLSceneMode('wick');
        else if (viewId === 'movies' || viewId === 'gallery') window.setWebGLSceneMode('matrix');
        else window.setWebGLSceneMode('hero');
      }

      if (viewId === 'favorites') renderFavorites();
      if (viewId === 'profile') updateProfileUI();

      window.scrollTo({ top: 0, behavior: state.reducedMotion ? 'auto' : 'smooth' });
    }

    function toggleMobileMenu(forceState) {
      const drawer = document.getElementById('mobile-nav-drawer');
      if (typeof forceState === 'boolean') {
        drawer.classList.toggle('hidden', !forceState);
      } else {
        drawer.classList.toggle('hidden');
      }
    }

    // =========================================================================
    // 4. INTERACTIVE UI RENDERERS (TIMELINE, MOVIES, GALLERY, COMMUNITY)
    // =========================================================================
    function renderTimeline(filter = 'all') {
      const container = document.getElementById('timeline-container');
      const items = filter === 'all' ? TIMELINE_DATA : TIMELINE_DATA.filter(i => i.era === filter);
      container.innerHTML = items.map(item => `
        <div class="relative glass-panel rounded-2xl p-6 hover:border-crimson/60 transition-all group">
          <span class="absolute -left-[33px] sm:-left-[49px] top-7 w-4 h-4 rounded-full bg-obsidian border-2 border-crimson group-hover:scale-125 group-hover:bg-crimson transition-transform"></span>
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span class="font-display text-2xl font-extrabold text-crimsonGlow">${item.year}</span>
            <span class="font-mono text-[10px] tracking-widest uppercase px-2.5 py-1 rounded-full bg-white/5 text-platinum/70">${item.era} ERA</span>
          </div>
          <h3 class="font-display text-xl font-bold text-white">${item.title}</h3>
          <p class="text-xs sm:text-sm text-platinum/80 mt-2 leading-relaxed">${item.desc}</p>
        </div>
      `).join('');
    }

    function filterTimeline(era) {
      document.querySelectorAll('.tl-filter').forEach(btn => {
        btn.classList.remove('bg-crimson', 'text-white');
        btn.classList.add('glass-panel', 'text-platinum');
      });
      event.target.classList.add('bg-crimson', 'text-white');
      event.target.classList.remove('glass-panel', 'text-platinum');
      renderTimeline(era);
    }

    function renderMovies() {
      const grid = document.getElementById('movies-grid');
      const query = (document.getElementById('movie-search')?.value || '').toLowerCase();
      const genre = document.getElementById('movie-genre-filter')?.value || 'ALL';

      const filtered = MOVIES_DATA.filter(m => {
        const matchesQuery = m.title.toLowerCase().includes(query) || m.character.toLowerCase().includes(query) || m.director.toLowerCase().includes(query);
        const matchesGenre = genre === 'ALL' || m.genre === genre;
        return matchesQuery && matchesGenre;
      });

      grid.innerHTML = filtered.map(movie => {
        const isFav = state.favorites.includes(movie.id);
        return `
          <div class="tilt-card-wrapper">
            <div onmousemove="handleCardTilt(event, this)" onmouseleave="resetCardTilt(this)" class="tilt-card glass-panel rounded-3xl p-6 h-full flex flex-col justify-between border border-platinum/15 hover:border-crimson/70 cursor-pointer" onclick="openMovieDetail('${movie.id}')">
              <div class="tilt-card-sheen"></div>
              <div>
                <div class="flex items-center justify-between gap-2 mb-4">
                  <span class="font-mono text-xs px-2.5 py-1 rounded-lg bg-black/60 border border-white/10 text-platinum">${movie.year}</span>
                  <button onclick="event.stopPropagation(); toggleFavorite('${movie.id}')" aria-label="Favorite ${movie.title}" class="p-2 rounded-xl bg-black/50 hover:bg-crimson/30 border border-white/10 transition">
                    <span class="${isFav ? 'text-crimsonGlow' : 'text-platinum/40'} text-sm">${isFav ? '&#9829;' : '&#9825;'}</span>
                  </button>
                </div>

                <!-- Procedural Poster Header Graphic -->
                <div class="h-36 rounded-2xl mb-4 p-4 flex flex-col justify-end relative overflow-hidden border border-white/10" style="background: radial-gradient(circle at 80% 20%, ${movie.accent}44, #050507 80%);">
                  <div class="font-mono text-[10px] tracking-[0.25em] uppercase text-platinum/70">${movie.genre}</div>
                  <div class="font-display text-xl font-extrabold text-white leading-tight mt-0.5">${movie.title}</div>
                </div>

                <div class="space-y-1.5">
                  <div class="font-mono text-[11px] text-crimsonGlow font-semibold">ROLE: ${movie.character}</div>
                  <div class="text-xs text-platinum/65">Dir. ${movie.director}</div>
                  <p class="text-xs text-platinum/80 line-clamp-3 pt-1 leading-relaxed">${movie.synopsis}</p>
                </div>
              </div>

              <div class="pt-4 mt-4 border-t border-white/10 flex items-center justify-between font-mono text-[11px]">
                <span class="text-platinum/60">${movie.boxOffice}</span>
                <span class="text-white font-semibold group-hover:text-crimsonGlow">INSPECT &rarr;</span>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function handleCardTilt(e, card) {
      if (state.reducedMotion) return;
      const rect = card.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      const centerX = rect.width / 2;
      const centerY = rect.height / 2;
      const rotateX = ((y - centerY) / centerY) * -9;
      const rotateY = ((x - centerX) / centerX) * 9;
      card.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale3d(1.02, 1.02, 1.02)`;
      card.style.setProperty('--mx', `${(x / rect.width) * 100}%`);
      card.style.setProperty('--my', `${(y / rect.height) * 100}%`);
    }

    function resetCardTilt(card) {
      card.style.transform = 'rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)';
    }

    function openMovieDetail(movieId) {
      const movie = MOVIES_DATA.find(m => m.id === movieId);
      if (!movie) return;
      triggerGlitchPulse();

      const isFav = state.favorites.includes(movie.id);
      const modal = document.getElementById('movie-detail-modal');
      const content = document.getElementById('movie-detail-content');

      content.innerHTML = `
        <div class="p-6 sm:p-10 space-y-6" style="background: radial-gradient(circle at top right, ${movie.accent}33, #050507 70%);">
          <div class="flex items-start justify-between gap-4">
            <div>
              <div class="font-mono text-xs tracking-[0.25em] text-platinum/70 uppercase">${movie.year} &bull; ${movie.genre} &bull; ${movie.rating}</div>
              <h2 class="font-display text-3xl sm:text-5xl font-extrabold text-white mt-1">${movie.title}</h2>
            </div>
            <button onclick="closeMovieDetail()" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-crimson text-white font-mono text-xs uppercase transition">
              Close [ESC]
            </button>
          </div>

          <div class="anamorphic-flare w-full"></div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="md:col-span-2 space-y-4">
              <h3 class="font-mono text-xs tracking-widest text-crimsonGlow uppercase">SYNOPSIS &amp; NARRATIVE</h3>
              <p class="text-sm sm:text-base text-platinum/90 leading-relaxed">${movie.synopsis}</p>

              <div class="p-5 rounded-2xl bg-black/60 border border-platinum/15 space-y-2">
                <div class="font-mono text-xs text-matrixGreen uppercase">BEHIND THE SCENES // PRODUCTION TRIVIA</div>
                <p class="text-xs sm:text-sm text-platinum/80 leading-relaxed">${movie.trivia}</p>
              </div>
            </div>

            <div class="p-5 rounded-2xl bg-black/60 border border-white/10 space-y-4">
              <div>
                <div class="font-mono text-[10px] text-platinum/50 uppercase">CHARACTER PORTRAYED</div>
                <div class="font-display font-bold text-base text-white mt-0.5">${movie.character}</div>
              </div>
              <div>
                <div class="font-mono text-[10px] text-platinum/50 uppercase">DIRECTOR</div>
                <div class="text-sm text-platinum mt-0.5">${movie.director}</div>
              </div>
              <div>
                <div class="font-mono text-[10px] text-platinum/50 uppercase">WORLDWIDE BOX OFFICE</div>
                <div class="font-mono text-sm text-crimsonGlow font-bold mt-0.5">${movie.boxOffice}</div>
              </div>
              <button onclick="toggleFavorite('${movie.id}'); openMovieDetail('${movie.id}')" class="w-full py-3 rounded-xl ${isFav ? 'bg-crimson text-white' : 'bg-white/10 text-platinum hover:bg-white/20'} font-mono text-xs uppercase transition">
                ${isFav ? '&#9829; Saved in Favorites' : '&#9825; Add to Favorites'}
              </button>
            </div>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
    }

    function closeMovieDetail() {
      document.getElementById('movie-detail-modal').classList.add('hidden');
    }

    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeMovieDetail();
    });

    function toggleFavorite(movieId) {
      const idx = state.favorites.indexOf(movieId);
      if (idx > -1) {
        state.favorites.splice(idx, 1);
        showToast('Removed from Favorites Vault');
      } else {
        state.favorites.push(movieId);
        showToast('Saved to Favorites Vault');
      }
      persistState();
      renderMovies();
      if (state.currentView === 'favorites') renderFavorites();
    }

    function updateFavBadges() {
      const badge = document.getElementById('nav-fav-count');
      if (badge) badge.textContent = state.favorites.length;
      const stat = document.getElementById('profile-stat-favs');
      if (stat) stat.textContent = state.favorites.length;
    }

    function renderFavorites() {
      const grid = document.getElementById('favorites-grid');
      const favMovies = MOVIES_DATA.filter(m => state.favorites.includes(m.id));
      if (!favMovies.length) {
        grid.innerHTML = `
          <div class="col-span-full glass-panel rounded-3xl p-12 text-center space-y-4">
            <div class="font-display text-2xl font-bold text-white">Your Vault is Currently Empty</div>
            <p class="text-xs text-platinum/70">Explore the Filmography Vault and tap the heart icon on any film to save it here.</p>
            <button onclick="navigateTo('movies')" class="px-6 py-3 rounded-xl bg-crimson text-white font-mono text-xs uppercase">Open Filmography</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = favMovies.map(m => `
        <div class="glass-panel rounded-3xl p-6 flex flex-col justify-between border border-crimson/40">
          <div>
            <div class="flex justify-between items-center mb-3">
              <span class="font-mono text-xs text-crimsonGlow">${m.year} &bull; ${m.genre}</span>
              <button onclick="toggleFavorite('${m.id}')" class="text-xs font-mono text-platinum/60 hover:text-crimson">Remove &times;</button>
            </div>
            <h3 class="font-display text-2xl font-bold text-white">${m.title}</h3>
            <p class="font-mono text-xs text-platinum/70 mt-1">${m.character}</p>
            <p class="text-xs text-platinum/80 mt-3 leading-relaxed">${m.synopsis}</p>
          </div>
          <button onclick="openMovieDetail('${m.id}')" class="mt-5 w-full py-2.5 rounded-xl bg-white/10 hover:bg-crimson text-white font-mono text-xs uppercase transition">
            Inspect Full Dossier
          </button>
        </div>
      `).join('');
    }

    function renderGallery() {
      const grid = document.getElementById('gallery-grid');
      grid.innerHTML = GALLERY_ITEMS.map((item, idx) => `
        <div class="gallery-card glass-panel rounded-3xl overflow-hidden border border-platinum/15 group transition-all duration-500">
          <div class="h-64 p-6 flex flex-col justify-between bg-gradient-to-br ${item.palette} relative overflow-hidden">
            <div class="flex justify-between items-center z-10">
              <span class="font-mono text-[10px] tracking-widest px-2.5 py-1 rounded-full bg-black/60 border border-white/15 text-platinum">${item.tag}</span>
              <span class="font-mono text-xs text-platinum/50">0${idx + 1}</span>
            </div>
            <!-- Procedural Geometric Silhouette Emblem -->
            <div class="my-auto mx-auto w-24 h-24 rounded-full border border-white/20 flex items-center justify-center group-hover:scale-110 transition-transform duration-500" style="box-shadow: 0 0 45px ${item.accent}55;">
              <div class="w-12 h-12 rotate-45 border-2" style="border-color: ${item.accent};"></div>
            </div>
            <div class="z-10">
              <h3 class="font-display text-lg font-bold text-white">${item.title}</h3>
            </div>
          </div>
          <div class="p-5 bg-black/60">
            <p class="text-xs italic text-platinum/80 leading-relaxed">${item.quote}</p>
          </div>
        </div>
      `).join('');
    }

    function setGalleryGrade(grade) {
      const cards = document.querySelectorAll('.gallery-card');
      cards.forEach(c => {
        if (grade === 'noir') c.style.filter = 'grayscale(100%) contrast(135%)';
        else if (grade === 'matrix') c.style.filter = 'hue-rotate(85deg) saturate(180%) contrast(120%)';
        else if (grade === 'crimson') c.style.filter = 'sepia(60%) hue-rotate(-35deg) saturate(210%) contrast(125%)';
        else c.style.filter = 'none';
      });
      showToast(`Applied ${grade.toUpperCase()} color grade`);
    }

    function renderCommunity() {
      const feed = document.getElementById('community-feed');
      feed.innerHTML = state.tributes.map(t => `
        <div class="p-5 rounded-2xl bg-black/50 border border-platinum/15 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div class="space-y-1.5">
            <div class="flex items-center gap-2.5">
              <span class="font-display font-bold text-sm text-white">${escapeHTML(t.author)}</span>
              <span class="font-mono text-[10px] px-2 py-0.5 rounded bg-crimson/20 text-crimsonGlow border border-crimson/40">${escapeHTML(t.era)}</span>
              <span class="font-mono text-[10px] text-platinum/40">${t.time}</span>
            </div>
            <p class="text-xs sm:text-sm text-platinum/85 leading-relaxed">${escapeHTML(t.text)}</p>
          </div>
          <button onclick="upvoteTribute(${t.id})" class="self-start sm:self-center px-3.5 py-2 rounded-xl bg-white/5 hover:bg-crimson/30 border border-platinum/15 font-mono text-xs text-platinum hover:text-white transition shrink-0">
            &#9650; ${t.likes}
          </button>
        </div>
      `).join('');
      const stat = document.getElementById('profile-stat-posts');
      if (stat) stat.textContent = state.tributes.length;
    }

    function submitTribute(e) {
      e.preventDefault();
      const author = document.getElementById('tribute-author').value.trim();
      const era = document.getElementById('tribute-era').value;
      const text = document.getElementById('tribute-text').value.trim();
      if (!author || !text) return;

      state.tributes.unshift({
        id: Date.now(),
        author,
        era,
        text,
        likes: 1,
        time: 'Just now'
      });
      document.getElementById('tribute-text').value = '';
      persistState();
      renderCommunity();
      showToast('Tribute published to global feed');
    }

    function upvoteTribute(id) {
      const item = state.tributes.find(t => t.id === id);
      if (item) {
        item.likes += 1;
        persistState();
        renderCommunity();
      }
    }

    function updateProfileUI() {
      document.getElementById('profile-display-name').textContent = state.profile.name;
      document.getElementById('profile-display-title').textContent = `RANK: ${state.profile.rank}`;
      document.getElementById('profile-display-era').textContent = `PRIMARY REALM: ${state.profile.era}`;
      document.getElementById('profile-avatar-initials').textContent = state.profile.name.slice(0, 2).toUpperCase();
      document.getElementById('input-profile-name').value = state.profile.name;
      document.getElementById('input-profile-rank').value = state.profile.rank;
      document.getElementById('input-profile-era').value = state.profile.era;
    }

    function saveProfile() {
      state.profile.name = document.getElementById('input-profile-name').value.trim() || 'Operator_01';
      state.profile.rank = document.getElementById('input-profile-rank').value;
      state.profile.era = document.getElementById('input-profile-era').value;
      persistState();
      showToast('Continental Fan Pass updated');
    }

    function escapeHTML(str) {
      return str.replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    // =========================================================================
    // 5. DOGSTAR WEB AUDIO API BASS SYNTHESIZER & SPECTRUM VISUALIZER
    // =========================================================================
    let audioCtx = null;
    let analyser = null;
    let bassLoopTimer = null;
    let isBassPlaying = false;

    function initAudio() {
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AudioContext();
        analyser = audioCtx.createAnalyser();
        analyser.fftSize = 128;
        analyser.connect(audioCtx.destination);
      }
      if (audioCtx.state === 'suspended') audioCtx.resume();
    }

    function pluckBassNote(freq, label = '') {
      initAudio();
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const subOsc = audioCtx.createOscillator();
      const filter = audioCtx.createBiquadFilter();
      const gain = audioCtx.createGain();

      osc.type = 'sawtooth';
      osc.frequency.setValueAtTime(freq, now);

      subOsc.type = 'sine';
      subOsc.frequency.setValueAtTime(freq * 0.5, now);

      filter.type = 'lowpass';
      filter.frequency.setValueAtTime(950, now);
      filter.frequency.exponentialRampToValueAtTime(160, now + 0.45);

      gain.gain.setValueAtTime(0.32, now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.55);

      osc.connect(filter);
      subOsc.connect(filter);
      filter.connect(gain);
      gain.connect(analyser);

      osc.start(now);
      subOsc.start(now);
      osc.stop(now + 0.58);
      subOsc.stop(now + 0.58);

      const readout = document.getElementById('synth-readout');
      if (readout) readout.textContent = `P-BASS SIGNAL: ${label || freq.toFixed(1) + 'Hz'} ACTIVE`;
    }

    function toggleDogstarSynth() {
      const btn = document.getElementById('bass-toggle-btn');
      if (isBassPlaying) {
        clearInterval(bassLoopTimer);
        isBassPlaying = false;
        btn.innerHTML = '&#9654; Activate Bass Groove';
        document.getElementById('synth-readout').textContent = 'AUDIO ENGINE: STANDBY';
        return;
      }

      initAudio();
      isBassPlaying = true;
      btn.innerHTML = '&#9632; Stop Bass Groove';
      const riff = [
        { f: 55.00, l: 'A1' }, { f: 55.00, l: 'A1' },
        { f: 65.41, l: 'C2' }, { f: 73.42, l: 'D2' },
        { f: 82.41, l: 'E2' }, { f: 73.42, l: 'D2' },
        { f: 65.41, l: 'C2' }, { f: 49.00, l: 'G1' }
      ];
      let step = 0;
      pluckBassNote(riff[0].f, riff[0].l);
      bassLoopTimer = setInterval(() => {
        step = (step + 1) % riff.length;
        pluckBassNote(riff[step].f, riff[step].l);
      }, 280);
    }

    function startAudioVisualizerLoop() {
      const canvas = document.getElementById('audio-visualizer-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');

      function draw() {
        requestAnimationFrame(draw);
        const w = canvas.width = canvas.clientWidth || 600;
        const h = canvas.height = canvas.clientHeight || 176;
        ctx.fillStyle = 'rgba(5, 5, 7, 0.35)';
        ctx.fillRect(0, 0, w, h);

        const bars = 48;
        const barWidth = (w / bars) - 3;
        let dataArray = new Uint8Array(bars);
        if (analyser) {
          analyser.getByteFrequencyData(dataArray);
        }

        for (let i = 0; i < bars; i++) {
          const val = analyser ? dataArray[i] : (Math.sin(Date.now() * 0.004 + i * 0.35) * 20 + 25);
          const barHeight = Math.max(4, (val / 255) * (h - 20));
          const grad = ctx.createLinearGradient(0, h, 0, h - barHeight);
          grad.addColorStop(0, '#B80C24');
          grad.addColorStop(0.6, '#E2E4E9');
          grad.addColorStop(1, '#FFFFFF');
          ctx.fillStyle = grad;
          ctx.fillRect(i * (barWidth + 3), h - barHeight, barWidth, barHeight);
        }
      }
      draw();
    }

    // =========================================================================
    // 6. THREE.JS REAL-TIME 3D ENGINE & CUSTOM GLSL SHADERS
    // =========================================================================
    function initWebGLExperience() {
      const canvas = document.getElementById('webgl-stage');
      let renderer;

      try {
        renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
      } catch (err) {
        init2DFallback();
        return;
      }

      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      renderer.setPixelRatio(dpr);
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.15;

      const scene = new THREE.Scene();
      scene.fog = new THREE.FogExp2(0x050507, 0.045);

      const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100);
      camera.position.set(0, 0, 8.5);

      // Shared Shader Uniforms
      const uniforms = {
        uTime: { value: 0 },
        uScroll: { value: 0 },
        uMouse: { value: new THREE.Vector2(0, 0) },
        uGlitch: { value: 0 },
        uMatrixIntensity: { value: 1.0 },
        uStageBlend: { value: 0.0 } // 0 = Hero Monolith, 1 = Matrix, 2 = John Wick
      };
      window.shaderUniforms = uniforms;
      window.setMatrixIntensity = (val) => {
        gsap.to(uniforms.uMatrixIntensity, { value: val, duration: 0.6 });
        showToast(`Matrix stream velocity set to ${val}x`);
      };

      // -----------------------------------------------------------------------
      // STAGE 1: HERO METALLIC MONOLITH WITH SIMPLEX NOISE VERTEX DISPLACEMENT
      // -----------------------------------------------------------------------
      const monolithGeo = new THREE.IcosahedronGeometry(2.1, 32);
      const monolithMat = new THREE.MeshStandardMaterial({
        color: 0xE2E4E9,
        metalness: 0.92,
        roughness: 0.16,
        wireframe: false
      });

      // Inject GLSL Simplex Noise Displacement into PBR Material
      monolithMat.onBeforeCompile = (shader) => {
        shader.uniforms.uTime = uniforms.uTime;
        shader.uniforms.uMouse = uniforms.uMouse;
        shader.vertexShader = `
          uniform float uTime;
          uniform vec2 uMouse;
          varying float vNoise;
          vec3 mod289(vec3 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
          vec4 mod289(vec4 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
          vec4 permute(vec4 x) { return mod289(((x*34.0)+1.0)*x); }
          vec4 taylorInvSqrt(vec4 r) { return 1.79284291400159 - 0.85373472095314 * r; }
          float snoise(vec3 v) {
            const vec2 C = vec2(1.0/6.0, 1.0/3.0);
            const vec4 D = vec4(0.0, 0.5, 1.0, 2.0);
            vec3 i  = floor(v + dot(v, C.yyy));
            vec3 x0 = v - i + dot(i, C.xxx);
            vec3 g = step(x0.yzx, x0.xyz);
            vec3 l = 1.0 - g;
            vec3 i1 = min(g.xyz, l.zxy);
            vec3 i2 = max(g.xyz, l.zxy);
            vec3 x1 = x0 - i1 + C.xxx;
            vec3 x2 = x0 - i2 + C.yyy;
            vec3 x3 = x0 - D.yyy;
            i = mod289(i);
            vec4 p = permute(permute(permute(
                      i.z + vec4(0.0, i1.z, i2.z, 1.0))
                    + i.y + vec4(0.0, i1.y, i2.y, 1.0))
                    + i.x + vec4(0.0, i1.x, i2.x, 1.0));
            float n_ = 0.142857142857;
            vec3 ns = n_ * D.wyz - D.xzx;
            vec4 j = p - 49.0 * floor(p * ns.z * ns.z);
            vec4 x_ = floor(j * ns.z);
            vec4 y_ = floor(j - 7.0 * x_);
            vec4 x = x_ *ns.x + ns.yyyy;
            vec4 y = y_ *ns.x + ns.yyyy;
            vec4 h = 1.0 - abs(x) - abs(y);
            vec4 b0 = vec4(x.xy, y.xy);
            vec4 b1 = vec4(x.zw, y.zw);
            vec4 s0 = floor(b0)*2.0 + 1.0;
            vec4 s1 = floor(b1)*2.0 + 1.0;
            vec4 sh = -step(h, vec4(0.0));
            vec4 a0 = b0.xzyw + s0.xzyw*sh.xxyy;
            vec4 a1 = b1.xzyw + s1.xzyw*sh.zzww;
            vec3 p0 = vec3(a0.xy, h.x);
            vec3 p1 = vec3(a0.zw, h.y);
            vec3 p2 = vec3(a1.xy, h.z);
            vec3 p3 = vec3(a1.zw, h.w);
            vec4 norm = taylorInvSqrt(vec4(dot(p0,p0), dot(p1,p1), dot(p2,p2), dot(p3,p3)));
            p0 *= norm.x; p1 *= norm.y; p2 *= norm.z; p3 *= norm.w;
            vec4 m = max(0.6 - vec4(dot(x0,x0), dot(x1,x1), dot(x2,x2), dot(x3,x3)), 0.0);
            m = m * m;
            return 42.0 * dot(m*m, vec4(dot(p0,x0), dot(p1,x1), dot(p2,x2), dot(p3,x3)));
          }
        ` + shader.vertexShader.replace(
          '#include <begin_vertex>',
          `
            #include <begin_vertex>
            float n = snoise(position * 1.15 + vec3(uTime * 0.28, uMouse.x * 0.5, uMouse.y * 0.5));
            vNoise = n;
            transformed += normal * (n * 0.28);
          `
        );
      };

      const monolithMesh = new THREE.Mesh(monolithGeo, monolithMat);
      monolithMesh.position.set(1.8, 0, 0);
      scene.add(monolithMesh);

      // Orbital Platinum Halo Ring
      const ringGeo = new THREE.TorusGeometry(3.1, 0.025, 16, 120);
      const ringMat = new THREE.MeshBasicMaterial({ color: 0xB80C24, transparent: true, opacity: 0.7 });
      const haloRing = new THREE.Mesh(ringGeo, ringMat);
      haloRing.position.copy(monolithMesh.position);
      haloRing.rotation.x = Math.PI * 0.35;
      scene.add(haloRing);

      // Dynamic PBR Lighting (Volumetric Rim & Specular Highlights)
      const ambientLight = new THREE.AmbientLight(0x181A22, 1.4);
      scene.add(ambientLight);

      const crimsonLight = new THREE.PointLight(0xB80C24, 5.5, 22);
      crimsonLight.position.set(-4, 3, 4);
      scene.add(crimsonLight);

      const platinumLight = new THREE.PointLight(0xF8F9FA, 4.2, 24);
      platinumLight.position.set(5, -2, 5);
      scene.add(platinumLight);

      // -----------------------------------------------------------------------
      // STAGE 2: PROCEDURAL GLYPH ATLAS + MATRIX DIGITAL RAIN GLSL PLANE
      // -----------------------------------------------------------------------
      function createMatrixGlyphAtlas() {
        const atlasCanvas = document.createElement('canvas');
        atlasCanvas.width = 512;
        atlasCanvas.height = 512;
        const ctx = atlasCanvas.getContext('2d');
        ctx.fillStyle = '#000';
        ctx.fillRect(0, 0, 512, 512);
        ctx.fillStyle = '#00FF66';
        ctx.font = 'bold 26px monospace';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';

        const chars = 'ｱｲｳｴｵｶｷｸｹｺｻｼｽｾｿﾀﾁﾂﾃﾄﾅﾆﾇﾈﾉﾊﾋﾌﾍﾎﾏﾐﾑﾒﾓﾔﾕﾖﾗﾘﾙﾚﾛﾜﾝ0123456789KEANUNEO';
        const grid = 16;
        const cell = 512 / grid;
        for (let y = 0; y < grid; y++) {
          for (let x = 0; x < grid; x++) {
            const ch = chars[(y * grid + x) % chars.length];
            ctx.fillText(ch, x * cell + cell / 2, y * cell + cell / 2);
          }
        }
        const tex = new THREE.CanvasTexture(atlasCanvas);
        tex.minFilter = THREE.LinearFilter;
        tex.magFilter = THREE.LinearFilter;
        return tex;
      }

      const glyphTexture = createMatrixGlyphAtlas();
      const matrixMat = new THREE.ShaderMaterial({
        transparent: true,
        depthWrite: false,
        uniforms: {
          uTime: uniforms.uTime,
          uAtlas: { value: glyphTexture },
          uIntensity: uniforms.uMatrixIntensity,
          uOpacity: { value: 0.0 }
        },
        vertexShader: `
          varying vec2 vUv;
          void main() {
            vUv = uv;
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          uniform float uTime;
          uniform sampler2D uAtlas;
          uniform float uIntensity;
          uniform float uOpacity;
          varying vec2 vUv;

          float hash(vec2 p) {
            return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453123);
          }

          void main() {
            vec2 grid = vec2(48.0, 28.0);
            vec2 cellId = floor(vUv * grid);
            vec2 cellUv = fract(vUv * grid);

            float colSpeed = (0.6 + hash(vec2(cellId.x, 1.0)) * 1.4) * uIntensity;
            float offset = hash(vec2(cellId.x, 7.0)) * 20.0;
            float stream = fract(vUv.y + uTime * 0.28 * colSpeed + offset);
            float trail = pow(1.0 - stream, 3.2);

            float charIndex = floor(hash(cellId + floor(uTime * 5.0 * colSpeed)) * 256.0);
            vec2 atlasCoord = vec2(mod(charIndex, 16.0), floor(charIndex / 16.0)) / 16.0;
            vec4 glyph = texture2D(uAtlas, atlasCoord + cellUv / 16.0);

            // CRT Scanline modulation
            float scanline = 0.85 + 0.15 * sin(vUv.y * 650.0);
            vec3 color = mix(vec3(0.0, 0.85, 0.35), vec3(0.85, 1.0, 0.9), smoothstep(0.88, 1.0, trail));
            float alpha = glyph.g * trail * scanline * uOpacity;

            gl_FragColor = vec4(color * alpha * 1.6, alpha);
          }
        `
      });

      const matrixPlane = new THREE.Mesh(new THREE.PlaneGeometry(24, 14), matrixMat);
      matrixPlane.position.set(0, 0, -2.5);
      scene.add(matrixPlane);

      // -----------------------------------------------------------------------
      // STAGE 3: JOHN WICK GPU EMBER & VOLUMETRIC PARTICLE SYSTEM
      // -----------------------------------------------------------------------
      const particleCount = 650;
      const pPositions = new Float32Array(particleCount * 3);
      const pSeeds = new Float32Array(particleCount);
      for (let i = 0; i < particleCount; i++) {
        pPositions[i * 3] = (Math.random() - 0.5) * 18;
        pPositions[i * 3 + 1] = (Math.random() - 0.5) * 12;
        pPositions[i * 3 + 2] = (Math.random() - 0.5) * 10;
        pSeeds[i] = Math.random();
      }
      const particleGeo = new THREE.BufferGeometry();
      particleGeo.setAttribute('position', new THREE.BufferAttribute(pPositions, 3));
      particleGeo.setAttribute('aSeed', new THREE.BufferAttribute(pSeeds, 1));

      const particleMat = new THREE.ShaderMaterial({
        transparent: true,
        depthWrite: false,
        blending: THREE.AdditiveBlending,
        uniforms: {
          uTime: uniforms.uTime,
          uColorA: { value: new THREE.Color(0xE2E4E9) },
          uColorB: { value: new THREE.Color(0xB80C24) },
          uEmberMix: { value: 0.25 }
        },
        vertexShader: `
          attribute float aSeed;
          uniform float uTime;
          uniform float uEmberMix;
          varying float vAlpha;
          varying float vSeed;
          void main() {
            vSeed = aSeed;
            vec3 pos = position;
            float speed = mix(0.25, 1.15, uEmberMix);
            pos.y = mod(pos.y + uTime * speed * (0.5 + aSeed) + 6.0, 12.0) - 6.0;
            pos.x += sin(uTime * 0.8 + aSeed * 12.0) * (0.3 + uEmberMix * 0.5);
            vec4 mvPosition = modelViewMatrix * vec4(pos, 1.0);
            gl_PointSize = (14.0 + aSeed * 18.0) * (1.0 / -mvPosition.z);
            vAlpha = 0.35 + 0.55 * sin(uTime * 2.0 + aSeed * 20.0);
            gl_Position = projectionMatrix * mvPosition;
          }
        `,
        fragmentShader: `
          uniform vec3 uColorA;
          uniform vec3 uColorB;
          uniform float uEmberMix;
          varying float vAlpha;
          varying float vSeed;
          void main() {
            float d = distance(gl_PointCoord, vec2(0.5));
            if (d > 0.5) discard;
            float strength = pow(1.0 - d * 2.0, 2.0);
            vec3 col = mix(uColorA, uColorB, clamp(uEmberMix + vSeed * 0.35, 0.0, 1.0));
            gl_FragColor = vec4(col, strength * vAlpha);
          }
        `
      });

      const particleSystem = new THREE.Points(particleGeo, particleMat);
      scene.add(particleSystem);

      // -----------------------------------------------------------------------
      // POST-PROCESSING: BLOOM + CHROMATIC ABERRATION + FILM GRAIN + VIGNETTE
      // -----------------------------------------------------------------------
      const composer = new THREE.EffectComposer(renderer);
      const renderPass = new THREE.RenderPass(scene, camera);
      composer.addPass(renderPass);

      const bloomPass = new THREE.UnrealBloomPass(
        new THREE.Vector2(window.innerWidth, window.innerHeight),
        0.65, // strength
        0.55, // radius
        0.72  // threshold
      );
      composer.addPass(bloomPass);

      const cinematicShader = {
        uniforms: {
          tDiffuse: { value: null },
          uTime: uniforms.uTime,
          uGlitch: uniforms.uGlitch
        },
        vertexShader: `
          varying vec2 vUv;
          void main() {
            vUv = uv;
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          uniform sampler2D tDiffuse;
          uniform float uTime;
          uniform float uGlitch;
          varying vec2 vUv;

          float rand(vec2 co) {
            return fract(sin(dot(co.xy, vec2(12.9898, 78.233))) * 43758.5453);
          }

          void main() {
            vec2 uv = vUv;
            // Subtle Chromatic Aberration + Glitch Spike
            float shift = 0.0014 + uGlitch * 0.018 * sin(uv.y * 40.0 + uTime * 30.0);
            float r = texture2D(tDiffuse, uv + vec2(shift, 0.0)).r;
            float g = texture2D(tDiffuse, uv).g;
            float b = texture2D(tDiffuse, uv - vec2(shift, 0.0)).b;
            vec3 col = vec3(r, g, b);

            // Subtle Film Grain
            float grain = (rand(uv + fract(uTime)) - 0.5) * 0.032;
            col += grain;

            // Cinematic Vignette
            float dist = distance(uv, vec2(0.5));
            col *= smoothstep(0.92, 0.28, dist);

            gl_FragColor = vec4(col, 1.0);
          }
        `
      };
      const cinematicPass = new THREE.ShaderPass(cinematicShader);
      composer.addPass(cinematicPass);

      // -----------------------------------------------------------------------
      // SCENE MODE SWITCHER & GSAP SCROLL CHOREOGRAPHY
      // -----------------------------------------------------------------------
      const stageLabel = document.getElementById('stage-label');
      const stageDot = document.getElementById('stage-dot');

      window.setWebGLSceneMode = (mode) => {
        if (mode === 'hero') {
          gsap.to(monolithMesh.scale, { x: 1, y: 1, z: 1, duration: 0.9 });
          gsap.to(matrixMat.uniforms.uOpacity, { value: 0.0, duration: 0.7 });
          gsap.to(particleMat.uniforms.uEmberMix, { value: 0.25, duration: 0.7 });
          if (stageLabel) stageLabel.textContent = 'STAGE 01: MONOLITH';
          if (stageDot) stageDot.className = 'w-2 h-2 rounded-full bg-platinum';
        } else if (mode === 'matrix') {
          gsap.to(monolithMesh.scale, { x: 0.45, y: 0.45, z: 0.45, duration: 0.9 });
          gsap.to(matrixMat.uniforms.uOpacity, { value: 0.85, duration: 0.7 });
          gsap.to(particleMat.uniforms.uEmberMix, { value: 0.1, duration: 0.7 });
          if (stageLabel) stageLabel.textContent = 'STAGE 02: THE MATRIX';
          if (stageDot) stageDot.className = 'w-2 h-2 rounded-full bg-matrixGreen';
        } else if (mode === 'wick') {
          gsap.to(monolithMesh.scale, { x: 0.75, y: 0.75, z: 0.75, duration: 0.9 });
          gsap.to(matrixMat.uniforms.uOpacity, { value: 0.0, duration: 0.7 });
          gsap.to(particleMat.uniforms.uEmberMix, { value: 1.0, duration: 0.7 });
          if (stageLabel) stageLabel.textContent = 'STAGE 03: JOHN WICK';
          if (stageDot) stageDot.className = 'w-2 h-2 rounded-full bg-crimsonGlow';
        }
      };

      if (window.gsap && window.ScrollTrigger) {
        gsap.registerPlugin(ScrollTrigger);

        ScrollTrigger.create({
          trigger: '#scroll-stage-hero',
          start: 'top center',
          end: 'bottom center',
          onEnter: () => window.setWebGLSceneMode('hero'),
          onEnterBack: () => window.setWebGLSceneMode('hero')
        });

        ScrollTrigger.create({
          trigger: '#scroll-stage-matrix',
          start: 'top center',
          end: 'bottom center',
          onEnter: () => window.setWebGLSceneMode('matrix'),
          onEnterBack: () => window.setWebGLSceneMode('matrix')
        });

        ScrollTrigger.create({
          trigger: '#scroll-stage-wick',
          start: 'top center',
          end: 'bottom center',
          onEnter: () => window.setWebGLSceneMode('wick'),
          onEnterBack: () => window.setWebGLSceneMode('wick')
        });
      }

      // Cursor Parallax Tracking
      const targetMouse = new THREE.Vector2(0, 0);
      window.addEventListener('pointermove', (e) => {
        targetMouse.x = (e.clientX / window.innerWidth) * 2 - 1;
        targetMouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
      });

      // Responsive Resize
      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
        composer.setSize(window.innerWidth, window.innerHeight);
      });

      // 60 FPS Render Loop
      const clock = new THREE.Clock();
      function animate() {
        requestAnimationFrame(animate);
        const elapsed = clock.getElapsedTime();
        uniforms.uTime.value = elapsed;

        if (!state.reducedMotion) {
          uniforms.uMouse.value.lerp(targetMouse, 0.06);
          monolithMesh.rotation.y = elapsed * 0.22 + uniforms.uMouse.value.x * 0.45;
          monolithMesh.rotation.x = Math.sin(elapsed * 0.3) * 0.15 + uniforms.uMouse.value.y * 0.3;
          haloRing.rotation.z = elapsed * 0.18;
          haloRing.position.copy(monolithMesh.position);

          camera.position.x += (uniforms.uMouse.value.x * 0.65 - camera.position.x) * 0.04;
          camera.position.y += (uniforms.uMouse.value.y * 0.45 - camera.position.y) * 0.04;
          camera.lookAt(0, 0, 0);
        }

        composer.render();
      }
      animate();
    }

    // Graceful 2D Canvas Fallback if WebGL is restricted
    function init2DFallback() {
      const fb = document.getElementById('fallback-stage');
      fb.style.display = 'block';
      const ctx = fb.getContext('2d');
      function resize() {
        fb.width = window.innerWidth;
        fb.height = window.innerHeight;
      }
      resize();
      window.addEventListener('resize', resize);
      function loop() {
        requestAnimationFrame(loop);
        const grad = ctx.createRadialGradient(fb.width * 0.7, fb.height * 0.4, 20, fb.width * 0.5, fb.height * 0.5, fb.width * 0.8);
        grad.addColorStop(0, '#2A060D');
        grad.addColorStop(1, '#050507');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, fb.width, fb.height);
      }
      loop();
    }

    function toggleReducedMotion() {
      state.reducedMotion = !state.reducedMotion;
      const btn = document.getElementById('motion-toggle-btn');
      btn.textContent = state.reducedMotion ? 'Motion Mode: REDUCED MOTION' : 'Motion Mode: FULL CINEMATIC (60 FPS)';
      showToast(state.reducedMotion ? 'Reduced motion enabled' : 'Full cinematic motion restored');
    }

    // =========================================================================
    // 7. INITIALIZATION & PRELOADER SEQUENCE
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderTimeline('all');
      renderMovies();
      renderGallery();
      renderCommunity();
      updateFavBadges();
      updateProfileUI();
      startAudioVisualizerLoop();
      initWebGLExperience();

      const bar = document.getElementById('preloader-bar');
      const status = document.getElementById('preloader-status');
      const preloader = document.getElementById('cinematic-preloader');

      setTimeout(() => { bar.style.width = '45%'; status.textContent = 'Building Matrix Procedural Glyph Atlas...'; }, 180);
      setTimeout(() => { bar.style.width = '85%'; status.textContent = 'Calibrating UnrealBloomPass & Chromatic Shaders...'; }, 420);
      setTimeout(() => {
        bar.style.width = '100%';
        status.textContent = 'SYSTEM READY // 60 FPS';
        preloader.style.opacity = '0';
        setTimeout(() => preloader.remove(), 650);
      }, 720);
    });
  </script>
</body>
</html>my-code-3