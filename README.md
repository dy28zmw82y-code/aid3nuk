<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>APEX GP // FORMULA 1</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;700;800;900&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      overflow: hidden; background: #070b14;
      font-family: 'Rajdhani', sans-serif; color: #f8fafc;
    }
    .font-display { font-family: 'Orbitron', sans-serif; }
    #game-canvas {
      display: block; width: 100%; height: 100%;
      position: fixed; inset: 0; z-index: 1;
    }
    .f1-panel {
      background: linear-gradient(135deg, rgba(10, 14, 24, 0.92), rgba(18, 25, 40, 0.88));
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 8px 26px rgba(0, 0, 0, 0.58);
    }
    .team-active {
      border-color: #ef4444 !important;
      box-shadow: 0 0 18px rgba(239, 68, 68, 0.45), inset 0 0 12px rgba(239, 68, 68, 0.22);
      transform: translateY(-2px);
    }
    .light-bulb {
      width: 24px; height: 24px; border-radius: 9999px;
      background: #18181b; border: 2px solid #3f3f46;
      transition: background-color 0.05s, box-shadow 0.05s;
    }
    .light-bulb.on {
      background: #ff1e1e; border-color: #fca5a5;
      box-shadow: 0 0 14px #ff1e1e, 0 0 28px #ef4444;
    }
    #ers-vignette {
      pointer-events: none;
      background: radial-gradient(circle at center, transparent 56%, rgba(56, 189, 248, 0.22) 100%);
      opacity: 0; transition: opacity 0.12s ease;
    }
    .rpm-grid { display: grid; grid-template-columns: repeat(15, minmax(0, 1fr)); gap: 3px; }
  </style>
</head>
<body>
  <!-- Main WebGL Canvas -->
  <canvas id="game-canvas"></canvas>

  <!-- Subtle ERS Boost Vignette -->
  <div id="ers-vignette" class="fixed inset-0 z-10"></div>

  <!-- Top-Right Utility Controls -->
  <div class="fixed top-3 right-3 z-40 flex items-center gap-1.5 sm:gap-2">
    <button id="btn-gfx" class="f1-panel px-2.5 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase hover:border-emerald-400 transition cursor-pointer" title="Toggle Graphics Quality">
      ⚡ GFX: LOW
    </button>
    <button id="btn-cam" class="hidden f1-panel px-2.5 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase hover:border-red-400 transition cursor-pointer" title="Switch Camera (C)">
      🎥 T-CAM
    </button>
    <button id="btn-pause" class="hidden f1-panel px-2.5 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase hover:border-amber-400 transition cursor-pointer" title="Pause (Esc / P)">
      ⏸ PAUSE
    </button>
    <button id="btn-audio" class="f1-panel px-2.5 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase hover:border-red-400 transition cursor-pointer" title="Mute Audio (M)">
      🔊 AUDIO
    </button>
  </div>

  <!-- ========================================================= -->
  <!-- 1. PRE-RACE 3D CONSTRUCTOR HANGAR                         -->
  <!-- ========================================================= -->
  <div id="hangar-ui" class="fixed inset-0 z-30 flex flex-col justify-between p-4 sm:p-6 pointer-events-none overflow-y-auto">
    <!-- Top Header + Difficulty & Lap Controls -->
    <div class="max-w-7xl w-full mx-auto flex flex-col lg:flex-row lg:items-start justify-between gap-3 pointer-events-auto pr-0 lg:pr-44">
      <div>
        <div class="inline-flex items-center gap-2 px-3 py-0.5 rounded-full bg-red-600/20 border border-red-500/40 text-red-400 text-[11px] font-bold tracking-widest uppercase mb-1">
          <span class="w-2 h-2 rounded-full bg-red-500 animate-ping"></span>
          8-CAR GRAND PRIX • SCULPTED F1 AERO • CHROMEBOOK OPTIMIZED
        </div>
        <h1 class="font-display text-3xl sm:text-5xl font-black italic tracking-tight text-white drop-shadow">
          APEX GP <span class="text-red-500">//</span> FORMULA 1
        </h1>
        <p class="text-slate-300 text-xs sm:text-sm font-semibold tracking-wide">
          DRAG TO ORBIT CHASSIS • RAZOR-SHARP HANDLING • WHEEL-TO-WHEEL AI
        </p>
      </div>

      <!-- Difficulty & Race Distance Panel -->
      <div class="flex flex-col items-start lg:items-end gap-2">
        <div class="flex flex-wrap items-center gap-2">
          <!-- Difficulty Selector (Default: MEDIUM) -->
          <div class="f1-panel p-1 rounded-xl flex items-center gap-1">
            <span class="text-[10px] font-display font-bold tracking-widest text-slate-400 uppercase px-2">AI:</span>
            <button data-diff="EASY" class="diff-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer">
              EASY
            </button>
            <button data-diff="MEDIUM" class="diff-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-black tracking-wider uppercase bg-sky-400 text-zinc-950 shadow transition cursor-pointer">
              MEDIUM
            </button>
            <button data-diff="DIFFICULT" class="diff-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer">
              DIFFICULT
            </button>
          </div>

          <!-- Lap Count Selector -->
          <div class="f1-panel p-1 rounded-xl flex items-center gap-1">
            <span class="text-[10px] font-display font-bold tracking-widest text-slate-400 uppercase px-1.5">LAPS:</span>
            <button data-laps="3" class="lap-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-black bg-red-600 text-white transition cursor-pointer">3</button>
            <button data-laps="5" class="lap-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-bold text-slate-300 hover:text-white transition cursor-pointer">5</button>
          </div>
        </div>

        <!-- Difficulty Description Badge -->
        <div id="diff-desc" class="f1-panel px-3 py-1 rounded-lg text-[11px] font-semibold tracking-wide text-sky-300 border-sky-400/40">
          MEDIUM: 102% Pace • High Apex Speed • Aggressive ERS &amp; Defense — Intense Racing
        </div>

        <!-- 4-Circuit Selector -->
        <div class="f1-panel p-1 rounded-xl flex flex-wrap items-center gap-1">
          <span class="text-[10px] font-display font-bold tracking-widest text-slate-400 uppercase px-2">MAP:</span>
          <button data-track="0" class="track-btn px-2.5 py-1.5 rounded-lg font-display text-[11px] font-black tracking-wider uppercase bg-red-600 text-white shadow transition cursor-pointer">
            APEX GP
          </button>
          <button data-track="1" class="track-btn px-2.5 py-1.5 rounded-lg font-display text-[11px] font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer">
            DESERT NIGHT
          </button>
          <button data-track="2" class="track-btn px-2.5 py-1.5 rounded-lg font-display text-[11px] font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer">
            AZURE HARBOR
          </button>
          <button data-track="3" class="track-btn px-2.5 py-1.5 rounded-lg font-display text-[11px] font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer">
            SAKURA FLOW
          </button>
        </div>
      </div>
    </div>

    <!-- Bottom Constructor Selector & Launch Controls -->
    <div class="max-w-7xl w-full mx-auto flex flex-col gap-3 pointer-events-auto mt-auto pt-4">
      <div id="team-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2"></div>

      <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-2.5">
        <div class="f1-panel px-3.5 py-2 rounded-xl text-[11px] sm:text-xs font-semibold text-slate-300 flex flex-wrap items-center gap-x-3 gap-y-1">
          <span><strong class="text-white">W/S</strong> Drive</span>
          <span><strong class="text-white">A/D</strong> Steer</span>
          <span><strong class="text-sky-400">SHIFT</strong> ERS</span>
          <span><strong class="text-emerald-400">SPACE / E</strong> DRS</span>
          <span><strong class="text-amber-400">C</strong> Camera</span>
        </div>

        <div class="flex items-center gap-2">
          <button id="btn-mp-open" class="f1-panel px-4 py-3 rounded-xl font-display text-xs sm:text-sm font-extrabold tracking-wider uppercase text-emerald-300 border-emerald-400/50 hover:bg-emerald-500/15 transition cursor-pointer">
            🌐 ONLINE MULTIPLAYER
          </button>
          <button id="btn-start" class="px-6 py-3 rounded-xl bg-gradient-to-r from-red-600 to-rose-500 hover:from-red-500 hover:to-rose-400 text-white font-display text-sm sm:text-base font-black tracking-widest uppercase shadow-lg shadow-red-600/35 transition cursor-pointer">
            START RACE ▶
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 2. F1 5-RED-LIGHTS STARTING GANTRY OVERLAY                -->
  <!-- ========================================================= -->
  <div id="lights-overlay" class="hidden fixed inset-x-0 top-14 sm:top-16 z-30 flex justify-center pointer-events-none px-4">
    <div class="f1-panel rounded-2xl px-4 py-3 border border-white/20 flex flex-col items-center gap-2">
      <div class="text-[10px] font-display font-bold tracking-widest text-slate-400 uppercase">FIA RACE START // STAND BY</div>
      <div class="flex items-center gap-2.5 sm:gap-3.5">
        <div class="bg-zinc-950/90 border border-white/10 rounded-lg p-1.5 flex flex-col gap-1.5">
          <div id="l-0-a" class="light-bulb"></div>
          <div id="l-0-b" class="light-bulb"></div>
        </div>
        <div class="bg-zinc-950/90 border border-white/10 rounded-lg p-1.5 flex flex-col gap-1.5">
          <div id="l-1-a" class="light-bulb"></div>
          <div id="l-1-b" class="light-bulb"></div>
        </div>
        <div class="bg-zinc-950/90 border border-white/10 rounded-lg p-1.5 flex flex-col gap-1.5">
          <div id="l-2-a" class="light-bulb"></div>
          <div id="l-2-b" class="light-bulb"></div>
        </div>
        <div class="bg-zinc-950/90 border border-white/10 rounded-lg p-1.5 flex flex-col gap-1.5">
          <div id="l-3-a" class="light-bulb"></div>
          <div id="l-3-b" class="light-bulb"></div>
        </div>
        <div class="bg-zinc-950/90 border border-white/10 rounded-lg p-1.5 flex flex-col gap-1.5">
          <div id="l-4-a" class="light-bulb"></div>
          <div id="l-4-b" class="light-bulb"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Race Control Toast Banner -->
  <div id="toast-wrap" class="hidden fixed inset-x-0 top-16 z-30 flex justify-center pointer-events-none px-4">
    <div id="toast-box" class="f1-panel px-5 py-2 rounded-full border border-emerald-400/70 text-emerald-300 font-display text-xs sm:text-sm font-extrabold tracking-widest uppercase shadow-xl">
      LIGHTS OUT AND AWAY WE GO!
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 3. LIVE F1 BROADCAST HUD & MINI-MAP RADAR                 -->
  <!-- ========================================================= -->
  <div id="hud-ui" class="hidden fixed inset-0 z-20 pointer-events-none p-3 sm:p-4 flex flex-col justify-between">
    <!-- Top Row: Timing Tower (Left) & Lap / Gap / Mini-Map (Right) -->
    <div class="flex items-start justify-between gap-2">
      <!-- Live Timing Tower -->
      <div class="f1-panel rounded-xl overflow-hidden w-40 sm:w-48">
        <div class="px-2.5 py-1.5 bg-red-600/90 flex items-center justify-between">
          <span id="hud-track-tag" class="font-display text-[10px] font-black tracking-widest text-white">APEX GP</span>
          <span id="hud-diff-tag" class="font-display text-[9px] font-extrabold tracking-wider text-red-100 uppercase">MEDIUM</span>
        </div>
        <div id="tower-list" class="divide-y divide-white/10 text-xs font-bold"></div>
      </div>

      <!-- Center Warning / Slipstream Badges -->
      <div class="flex flex-col items-center gap-1.5 pt-1">
        <div id="badge-wrongway" class="hidden px-4 py-1 rounded-full bg-red-600/90 border border-red-300 font-display text-xs font-black tracking-widest text-white animate-pulse">
          ⚠ WRONG WAY
        </div>
        <div id="badge-slipstream" class="hidden px-3 py-0.5 rounded-full bg-sky-500/25 border border-sky-400 font-display text-[10px] font-black tracking-widest text-sky-300">
          ⚡ SLIPSTREAM TOW
        </div>
      </div>

      <!-- Right Column: Lap Info + Cached Mini-Map Radar -->
      <div class="flex flex-col items-end gap-2 mt-9 sm:mt-10">
        <div class="f1-panel rounded-xl px-3 py-2 text-right min-w-[132px]">
          <div class="flex items-center justify-end gap-2">
            <span id="hud-lap" class="font-display text-xs sm:text-sm font-black text-white">LAP 1/3</span>
          </div>
          <div id="hud-gap-ahead" class="font-display text-[10px] font-bold text-amber-300 tracking-wider">P8</div>
          <div class="mt-1 pt-1 border-t border-white/10 flex items-center justify-between gap-3 text-[11px] font-semibold">
            <span class="text-slate-400">LAP</span>
            <span id="hud-laptime" class="font-display text-white tabular-nums">0:00.00</span>
          </div>
          <div class="flex items-center justify-between gap-3 text-[11px] font-semibold">
            <span class="text-slate-400">BEST</span>
            <span id="hud-besttime" class="font-display text-purple-400 tabular-nums">--:--.--</span>
          </div>
        </div>

        <!-- Mini-Map Radar Canvas -->
        <div class="f1-panel rounded-2xl p-1.5">
          <canvas id="minimap" width="160" height="160" class="w-28 h-28 sm:w-36 sm:h-36 block"></canvas>
        </div>
      </div>
    </div>

    <!-- Bottom Center: F1 Steering Wheel Telemetry Pod -->
    <div class="w-full max-w-md mx-auto mb-1 sm:mb-2">
      <div class="f1-panel rounded-2xl p-3 border border-white/15">
        <!-- 15 RPM Shift LEDs -->
        <div id="rpm-leds" class="rpm-grid mb-2"></div>

        <div class="flex items-center justify-between gap-3">
          <!-- Gear & Speed -->
          <div class="flex items-center gap-3">
            <div class="w-12 h-12 rounded-xl bg-zinc-950/90 border border-white/15 flex flex-col items-center justify-center">
              <span class="text-[8px] font-display text-slate-400 leading-none">GEAR</span>
              <span id="hud-gear" class="font-display text-2xl font-black text-amber-400 leading-none mt-0.5">N</span>
            </div>
            <div>
              <div class="flex items-baseline gap-1">
                <span id="hud-speed" class="font-display text-3xl sm:text-4xl font-black text-white tabular-nums leading-none">0</span>
                <span class="text-[10px] font-display font-bold text-slate-400">KM/H</span>
              </div>
              <div class="mt-1">
                <span id="hud-drs" class="px-2 py-0.5 rounded bg-zinc-900 border border-zinc-700 text-zinc-500 font-display text-[10px] font-black tracking-wider">DRS CLOSED</span>
              </div>
            </div>
          </div>

          <!-- ERS Battery & Pedal Inputs -->
          <div class="flex-1 max-w-[170px] space-y-1.5">
            <div class="flex items-center justify-between text-[10px] font-display font-bold">
              <span class="text-sky-400">ERS [SHIFT]</span>
              <span id="hud-ers-val" class="text-white tabular-nums">100%</span>
            </div>
            <div class="h-2.5 rounded-full bg-zinc-900 overflow-hidden border border-white/10">
              <div id="hud-ers-bar" class="h-full bg-gradient-to-r from-sky-500 to-cyan-300 transition-all duration-75" style="width:100%"></div>
            </div>
            <div class="grid grid-cols-2 gap-1.5 pt-0.5">
              <div class="h-1.5 rounded-full bg-zinc-900 overflow-hidden">
                <div id="hud-brk-bar" class="h-full bg-red-500" style="width:0%"></div>
              </div>
              <div class="h-1.5 rounded-full bg-zinc-900 overflow-hidden">
                <div id="hud-gas-bar" class="h-full bg-emerald-400" style="width:0%"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 4. TOUCH CONTROLS (MOBILE / TABLET)                       -->
  <!-- ========================================================= -->
  <div id="touch-ui" class="hidden fixed inset-x-0 bottom-3 z-30 px-3 flex items-end justify-between pointer-events-none">
    <div class="flex items-center gap-2 pointer-events-auto">
      <button id="t-left" class="f1-panel w-14 h-14 rounded-2xl font-display text-xl font-black text-white active:bg-white/20">◀</button>
      <button id="t-right" class="f1-panel w-14 h-14 rounded-2xl font-display text-xl font-black text-white active:bg-white/20">▶</button>
    </div>
    <div class="flex items-center gap-2 pointer-events-auto">
      <button id="t-drs" class="f1-panel px-3 h-12 rounded-xl font-display text-xs font-black text-emerald-400">DRS</button>
      <button id="t-ers" class="f1-panel px-3 h-12 rounded-xl font-display text-xs font-black text-sky-400">ERS</button>
      <button id="t-brk" class="f1-panel w-14 h-14 rounded-2xl font-display text-xs font-black text-red-400 active:bg-red-500/30">BRK</button>
      <button id="t-gas" class="f1-panel w-16 h-16 rounded-2xl font-display text-xs font-black text-emerald-300 border-emerald-400/50 active:bg-emerald-500/30">GAS</button>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 5. PAUSE MODAL                                            -->
  <!-- ========================================================= -->
  <div id="pause-modal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="f1-panel rounded-2xl p-6 w-full max-w-sm text-center space-y-4">
      <h2 class="font-display text-2xl font-black tracking-wider text-white">RACE PAUSED</h2>
      <div class="flex flex-col gap-2.5">
        <button id="btn-resume" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-display text-sm font-black tracking-wider uppercase cursor-pointer">RESUME</button>
        <button id="btn-pause-restart" class="w-full py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-zinc-950 font-display text-sm font-black tracking-wider uppercase cursor-pointer">RESTART RACE</button>
        <button id="btn-pause-menu" class="w-full py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white font-display text-sm font-bold tracking-wider uppercase cursor-pointer">RETURN TO HANGAR</button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 6. POST-RACE RESULTS MODAL                                -->
  <!-- ========================================================= -->
  <div id="results-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="f1-panel rounded-2xl p-5 sm:p-6 w-full max-w-lg space-y-4">
      <div class="flex items-center justify-between">
        <div>
          <div class="text-[11px] font-display font-bold tracking-widest text-red-400 uppercase">OFFICIAL CLASSIFICATION</div>
          <h2 id="res-headline" class="font-display text-2xl font-black text-white">CHECKERED FLAG</h2>
        </div>
        <div id="res-trophy" class="text-4xl">🏁</div>
      </div>

      <div class="grid grid-cols-3 gap-2 text-center">
        <div class="bg-white/5 rounded-xl p-2.5 border border-white/10">
          <div class="text-[10px] font-display text-slate-400">TOTAL TIME</div>
          <div id="res-total" class="font-display text-sm font-black text-white tabular-nums">--:--.--</div>
        </div>
        <div class="bg-white/5 rounded-xl p-2.5 border border-white/10">
          <div class="text-[10px] font-display text-slate-400">BEST LAP</div>
          <div id="res-best" class="font-display text-sm font-black text-purple-400 tabular-nums">--:--.--</div>
        </div>
        <div class="bg-white/5 rounded-xl p-2.5 border border-white/10">
          <div class="text-[10px] font-display text-slate-400">TOP SPEED</div>
          <div id="res-vmax" class="font-display text-sm font-black text-sky-400 tabular-nums">0 KM/H</div>
        </div>
      </div>

      <div id="res-table" class="bg-zinc-950/70 rounded-xl border border-white/10 divide-y divide-white/10 max-h-56 overflow-y-auto text-xs"></div>

      <div class="flex items-center gap-2.5">
        <button id="btn-restart" class="flex-1 py-2.5 rounded-xl bg-red-600 hover:bg-red-500 text-white font-display text-xs sm:text-sm font-black tracking-wider uppercase cursor-pointer">RACE AGAIN</button>
        <button id="btn-menu" class="flex-1 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white font-display text-xs sm:text-sm font-bold tracking-wider uppercase cursor-pointer">HANGAR</button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 7. ONLINE MULTIPLAYER PADDOCK MODAL (WEBRTC / PEERJS)     -->
  <!-- ========================================================= -->
  <div id="mp-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="f1-panel rounded-2xl p-5 sm:p-6 w-full max-w-md space-y-4 border border-emerald-400/30">
      <div class="flex items-center justify-between">
        <div>
          <div class="text-[10px] font-display font-bold tracking-widest text-emerald-400 uppercase">PEER-TO-PEER ONLINE PADDOCK</div>
          <h2 class="font-display text-xl font-black text-white">MULTIPLAYER LOBBY</h2>
        </div>
        <button id="btn-mp-close" class="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-bold cursor-pointer">✕</button>
      </div>

      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-[10px] font-display font-bold text-slate-400 uppercase mb-1">DRIVER TAG (3 CHAR)</label>
          <input id="mp-tag" type="text" maxlength="3" value="YOU" class="w-full px-3 py-2 rounded-xl bg-zinc-950 border border-white/15 font-display text-sm font-black uppercase text-white tracking-widest focus:outline-none focus:border-emerald-400" />
        </div>
        <div>
          <label class="block text-[10px] font-display font-bold text-slate-400 uppercase mb-1">GRID FILL (HOST)</label>
          <button id="btn-mp-fill" class="w-full py-2 px-2 rounded-xl bg-zinc-900 border border-white/15 font-display text-[11px] font-bold text-sky-300 hover:border-sky-400 cursor-pointer">
            8 CARS (WITH AI)
          </button>
        </div>
      </div>

      <div id="mp-connect-panel" class="space-y-3">
        <button id="btn-mp-host" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-display text-xs sm:text-sm font-black tracking-wider uppercase cursor-pointer">
          CREATE ROOM (HOST)
        </button>
        <div class="flex items-center gap-2">
          <input id="mp-join-code" type="text" maxlength="4" placeholder="ROOM CODE" class="flex-1 px-3 py-2.5 rounded-xl bg-zinc-950 border border-white/15 font-display text-sm font-black uppercase text-white tracking-widest text-center focus:outline-none focus:border-sky-400" />
          <button id="btn-mp-join" class="px-4 py-2.5 rounded-xl bg-sky-500 hover:bg-sky-400 text-zinc-950 font-display text-xs font-black tracking-wider uppercase cursor-pointer">
            JOIN ROOM
          </button>
        </div>
      </div>

      <div id="mp-room-panel" class="hidden space-y-3">
        <div class="bg-zinc-950/80 rounded-xl p-3 border border-emerald-400/30 flex items-center justify-between">
          <div>
            <div class="text-[10px] font-display text-slate-400">ROOM CODE</div>
            <div id="mp-room-code" class="font-display text-2xl font-black tracking-widest text-emerald-400">----</div>
          </div>
          <button id="btn-mp-copy" class="px-3 py-1.5 rounded-lg bg-emerald-500/20 border border-emerald-400/50 text-emerald-300 font-display text-[11px] font-bold cursor-pointer">
            📋 COPY CODE
          </button>
        </div>

        <div id="mp-roster" class="bg-zinc-950/70 rounded-xl border border-white/10 divide-y divide-white/10 max-h-44 overflow-y-auto text-xs"></div>

        <div class="flex items-center gap-2">
          <button id="btn-mp-launch" class="hidden flex-1 py-2.5 rounded-xl bg-red-600 hover:bg-red-500 text-white font-display text-xs font-black tracking-wider uppercase cursor-pointer">
            LIGHTS OUT // LAUNCH ▶
          </button>
          <button id="btn-mp-leave" class="px-4 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-slate-200 font-display text-xs font-bold uppercase cursor-pointer">
            LEAVE
          </button>
        </div>
      </div>

      <div id="mp-status" class="text-center text-xs font-semibold bg-white/5 rounded-lg px-3 py-2 border border-white/10 text-slate-300">
        Select your constructor in the hangar, then create or join a room.
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      // =========================================================
      // 1. CONSTRUCTORS (INC. KIERANMIKAIL), AI ROSTER & PHYSICS
      // =========================================================
      const TEAMS = [
        { id: 0, name: 'SCUDERIA ROSSO',  sub: 'ITALIA V6',   primary: 0xdc2626, secondary: 0x111827, accent: 0xfacc15, tire: 0xef4444, css: '#ef4444' },
        { id: 1, name: 'SILVER ARROWS',   sub: 'STUTTGART',   primary: 0x94a3b8, secondary: 0x06b6d4, accent: 0x22d3ee, tire: 0x22d3ee, css: '#38bdf8' },
        { id: 2, name: 'APEX BULLS',      sub: 'MILTON V6',   primary: 0x1d4ed8, secondary: 0xe11d48, accent: 0xfacc15, tire: 0xfacc15, css: '#3b82f6' },
        { id: 3, name: 'PAPAYA WORKS',    sub: 'WOKING AERO', primary: 0xf97316, secondary: 0x0f172a, accent: 0x38bdf8, tire: 0xf97316, css: '#f97316' },
        { id: 4, name: 'BRITISH GREEN',   sub: 'SILVERSTONE', primary: 0x047857, secondary: 0x10b981, accent: 0xa3e635, tire: 0x10b981, css: '#10b981' },
        { id: 5, name: 'KIERANMIKAIL',    sub: 'APEX FACTORY',primary: 0x7c3aed, secondary: 0x06b6d4, accent: 0xfde047, tire: 0x22d3ee, css: '#a855f7' }
      ];

      const AI_ROSTER = [
        { code: 'VER', teamId: 2, skillVar:  0.014, cornerOffset: -0.9 },
        { code: 'HAM', teamId: 1, skillVar:  0.011, cornerOffset:  0.8 },
        { code: 'LEC', teamId: 0, skillVar:  0.008, cornerOffset: -0.4 },
        { code: 'NOR', teamId: 3, skillVar:  0.005, cornerOffset:  1.1 },
        { code: 'KMK', teamId: 5, skillVar:  0.009, cornerOffset:  0.0 },
        { code: 'ALO', teamId: 4, skillVar:  0.002, cornerOffset: -1.2 },
        { code: 'PIA', teamId: 3, skillVar: -0.002, cornerOffset:  0.5 }
      ];

      const DIFFICULTY = {
        EASY: {
          pace: 0.94, accelMult: 0.94, brakeMult: 0.96, gripMult: 0.95,
          lineFollow: 0.65, ersRate: 0.35, drafting: false, defend: false,
          reactMin: 0.24, reactMax: 0.42, mistakeProb: 0.04,
          desc: 'EASY: 94% Pace • Clean Lines • Occasional Mistakes — Great for Learning',
          badgeClass: 'text-emerald-300 border-emerald-400/40'
        },
        MEDIUM: {
          pace: 1.02, accelMult: 1.03, brakeMult: 1.04, gripMult: 1.04,
          lineFollow: 0.88, ersRate: 0.68, drafting: true, defend: true,
          reactMin: 0.14, reactMax: 0.26, mistakeProb: 0.012,
          desc: 'MEDIUM: 102% Pace • High Apex Speed • Aggressive ERS & Defense — Intense Racing',
          badgeClass: 'text-sky-300 border-sky-400/40'
        },
        DIFFICULT: {
          pace: 1.08, accelMult: 1.09, brakeMult: 1.10, gripMult: 1.12,
          lineFollow: 1.00, ersRate: 0.94, drafting: true, defend: true,
          reactMin: 0.08, reactMax: 0.16, mistakeProb: 0.0,
          desc: 'DIFFICULT: 108% Esports Pace • Max Apex Grip • Relentless ERS & Inside Defense',
          badgeClass: 'text-amber-300 border-amber-400/50'
        }
      };

      // Core Physics & Multi-Circle Anti-Clipping Constants
      const BASE_TOP_SPEED   = 87.5;  // ~315 km/h
      const BASE_ACCEL       = 30.5;
      const BASE_BRAKE       = 56.0;
      const DRS_SPEED_BONUS  = 7.5;   // +27 km/h
      const ERS_SPEED_BONUS  = 6.8;   // +24 km/h
      const SLIP_SPEED_BONUS = 4.2;   // +15 km/h
      const AI_BASE_LAT_GRIP = 56.0;

      const CAR_HALF_W       = 1.15;
      const CAPSULE_OFFSETS  = [1.55, 0.0, -1.55];
      const CIRCLE_RADIUS    = 1.05;
      const MIN_CIRCLE_DIST  = CIRCLE_RADIUS * 2.0;
      const MIN_CIRCLE_DSQ   = MIN_CIRCLE_DIST * MIN_CIRCLE_DIST;

      // =========================================================
      // 2. PROCEDURAL WEB AUDIO API V6 TURBO-HYBRID SYNTH
      // =========================================================
      const audio = (() => {
        let ctx = null, master = null, osc1 = null, osc2 = null, subOsc = null;
        let ersOsc = null, ersGain = null, rumbleFilter = null, rumbleGain = null;
        let ready = false, muted = false;

        function init() {
          if (ready) {
            if (ctx && ctx.state === 'suspended') ctx.resume().catch(() => {});
            return;
          }
          try {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (!AC) return;
            ctx = new AC();
            master = ctx.createGain();
            master.gain.value = muted ? 0 : 0.24;
            master.connect(ctx.destination);

            const engFilter = ctx.createBiquadFilter();
            engFilter.type = 'lowpass';
            engFilter.frequency.value = 950;
            engFilter.connect(master);

            osc1 = ctx.createOscillator();
            osc1.type = 'sawtooth';
            osc1.frequency.value = 90;
            const g1 = ctx.createGain(); g1.gain.value = 0.28;
            osc1.connect(g1).connect(engFilter);

            osc2 = ctx.createOscillator();
            osc2.type = 'triangle';
            osc2.frequency.value = 180;
            const g2 = ctx.createGain(); g2.gain.value = 0.20;
            osc2.connect(g2).connect(engFilter);

            subOsc = ctx.createOscillator();
            subOsc.type = 'sine';
            subOsc.frequency.value = 45;
            const g3 = ctx.createGain(); g3.gain.value = 0.24;
            subOsc.connect(g3).connect(engFilter);

            ersOsc = ctx.createOscillator();
            ersOsc.type = 'sine';
            ersOsc.frequency.value = 520;
            ersGain = ctx.createGain();
            ersGain.gain.value = 0;
            ersOsc.connect(ersGain).connect(master);

            const bufLen = ctx.sampleRate;
            const nBuf = ctx.createBuffer(1, bufLen, ctx.sampleRate);
            const data = nBuf.getChannelData(0);
            for (let i = 0; i < bufLen; i++) data[i] = Math.random() * 2 - 1;
            const nSrc = ctx.createBufferSource();
            nSrc.buffer = nBuf;
            nSrc.loop = true;
            rumbleFilter = ctx.createBiquadFilter();
            rumbleFilter.type = 'bandpass';
            rumbleFilter.frequency.value = 130;
            rumbleGain = ctx.createGain();
            rumbleGain.gain.value = 0;
            nSrc.connect(rumbleFilter).connect(rumbleGain).connect(master);

            osc1.start(); osc2.start(); subOsc.start(); ersOsc.start(); nSrc.start();
            ready = true;
          } catch (_) {}
        }

        function update(rpmNorm, throttle, ersActive, rumble, speedNorm) {
          if (!ready || muted) return;
          const now = ctx.currentTime;
          const baseFreq = 68 + rpmNorm * 235;
          osc1.frequency.setTargetAtTime(baseFreq, now, 0.03);
          osc2.frequency.setTargetAtTime(baseFreq * 1.99, now, 0.03);
          subOsc.frequency.setTargetAtTime(baseFreq * 0.5, now, 0.03);
          ersOsc.frequency.setTargetAtTime(480 + speedNorm * 620, now, 0.04);
          ersGain.gain.setTargetAtTime(ersActive ? 0.14 : 0, now, 0.04);
          rumbleGain.gain.setTargetAtTime(rumble * 0.24 * Math.min(1, speedNorm * 1.6), now, 0.04);
          master.gain.setTargetAtTime(0.16 + throttle * 0.10, now, 0.05);
        }

        function silence() {
          if (!ready) return;
          const now = ctx.currentTime;
          master.gain.setTargetAtTime(0, now, 0.05);
          ersGain.gain.setTargetAtTime(0, now, 0.04);
          rumbleGain.gain.setTargetAtTime(0, now, 0.04);
        }

        function beep(freq, dur, vol) {
          if (!ready || muted) return;
          const now = ctx.currentTime;
          const o = ctx.createOscillator();
          const g = ctx.createGain();
          o.type = 'square';
          o.frequency.setValueAtTime(freq, now);
          g.gain.setValueAtTime(vol || 0.2, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + dur);
          o.connect(g).connect(ctx.destination);
          o.start(now);
          o.stop(now + dur);
        }

        function shiftPop() {
          if (!ready || muted) return;
          const now = ctx.currentTime;
          const o = ctx.createOscillator();
          const g = ctx.createGain();
          o.type = 'triangle';
          o.frequency.setValueAtTime(140, now);
          o.frequency.exponentialRampToValueAtTime(42, now + 0.055);
          g.gain.setValueAtTime(0.18, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
          o.connect(g).connect(ctx.destination);
          o.start(now);
          o.stop(now + 0.065);
        }

        function wallScrape() {
          if (!ready || muted) return;
          const now = ctx.currentTime;
          const o = ctx.createOscillator();
          const g = ctx.createGain();
          o.type = 'sawtooth';
          o.frequency.setValueAtTime(190, now);
          o.frequency.exponentialRampToValueAtTime(65, now + 0.11);
          g.gain.setValueAtTime(0.16, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
          o.connect(g).connect(ctx.destination);
          o.start(now);
          o.stop(now + 0.125);
        }

        function toggleMute() {
          muted = !muted;
          if (ready) master.gain.setTargetAtTime(muted ? 0 : 0.22, ctx.currentTime, 0.03);
          return muted;
        }

        return { init, update, silence, beep, shiftPop, wallScrape, toggleMute };
      })();

      // =========================================================
      // 3. THREE.JS CHROMEBOOK-OPTIMIZED REALISTIC RENDERER & SKY
      // =========================================================
      const canvas = document.getElementById('game-canvas');
      const renderer = new THREE.WebGLRenderer({
        canvas,
        antialias: true,
        powerPreference: 'high-performance'
      });
      renderer.shadowMap.enabled = false;
      renderer.setPixelRatio(1.0);
      renderer.setSize(window.innerWidth, window.innerHeight);

      const scene = new THREE.Scene();
      scene.background = new THREE.Color(0x16243d);
      scene.fog = new THREE.Fog(0x1b2d4a, 220, 680);

      const camera = new THREE.PerspectiveCamera(62, window.innerWidth / window.innerHeight, 0.3, 900);

      scene.add(new THREE.HemisphereLight(0xbbe1ff, 0x263142, 0.92));
      const sunLight = new THREE.DirectionalLight(0xfff1dc, 1.35);
      sunLight.position.set(190, 260, 140);
      scene.add(sunLight);
      const rimLight = new THREE.DirectionalLight(0x60a5fa, 0.45);
      rimLight.position.set(-180, 90, -160);
      scene.add(rimLight);

      (function buildSkyDome() {
        const skyC = document.createElement('canvas');
        skyC.width = 64; skyC.height = 256;
        const sctx = skyC.getContext('2d');
        const grad = sctx.createLinearGradient(0, 0, 0, 256);
        grad.addColorStop(0.00, '#0a162b');
        grad.addColorStop(0.32, '#17355c');
        grad.addColorStop(0.47, '#3b6a9c');
        grad.addColorStop(0.51, '#e8a87c');
        grad.addColorStop(0.54, '#24344d');
        grad.addColorStop(1.00, '#0f172a');
        sctx.fillStyle = grad;
        sctx.fillRect(0, 0, 64, 256);
        const skyTex = new THREE.CanvasTexture(skyC);
        const skyDome = new THREE.Mesh(
          new THREE.SphereGeometry(780, 20, 14),
          new THREE.MeshBasicMaterial({ map: skyTex, side: THREE.BackSide, fog: false, depthWrite: false })
        );
        scene.add(skyDome);
      })();

      const envCubeTex = (() => {
        const faces = [];
        for (let f = 0; f < 6; f++) {
          const c = document.createElement('canvas');
          c.width = 64; c.height = 64;
          const ctx = c.getContext('2d');
          if (f === 2) {
            const g = ctx.createRadialGradient(32, 32, 4, 32, 32, 44);
            g.addColorStop(0, '#ffffff');
            g.addColorStop(0.35, '#93c5fd');
            g.addColorStop(1, '#1e3a5f');
            ctx.fillStyle = g;
            ctx.fillRect(0, 0, 64, 64);
          } else if (f === 3) {
            ctx.fillStyle = '#1e2430';
            ctx.fillRect(0, 0, 64, 64);
          } else {
            const g = ctx.createLinearGradient(0, 0, 0, 64);
            g.addColorStop(0.0, '#1e3a5f');
            g.addColorStop(0.45, '#7dd3fc');
            g.addColorStop(0.50, '#fde68a');
            g.addColorStop(0.55, '#334155');
            g.addColorStop(1.0, '#0f172a');
            ctx.fillStyle = g;
            ctx.fillRect(0, 0, 64, 64);
            if (f === 0 || f === 4) {
              const sun = ctx.createRadialGradient(44, 22, 1, 44, 22, 14);
              sun.addColorStop(0, 'rgba(255,252,240,0.95)');
              sun.addColorStop(1, 'rgba(255,252,240,0)');
              ctx.fillStyle = sun;
              ctx.fillRect(0, 0, 64, 64);
            }
          }
          faces.push(c);
        }
        const cube = new THREE.CubeTexture(faces);
        cube.needsUpdate = true;
        return cube;
      })();

      const carbonTex = (() => {
        const c = document.createElement('canvas');
        c.width = 64; c.height = 64;
        const ctx = c.getContext('2d');
        ctx.fillStyle = '#14171f';
        ctx.fillRect(0, 0, 64, 64);
        for (let y = 0; y < 64; y += 8) {
          for (let x = 0; x < 64; x += 8) {
            const alt = ((x + y) / 8) % 2 === 0;
            ctx.fillStyle = alt ? '#232834' : '#181c26';
            ctx.fillRect(x, y, 4, 8);
            ctx.fillStyle = alt ? '#1b202b' : '#282e3d';
            ctx.fillRect(x + 4, y, 4, 8);
          }
        }
        const tex = new THREE.CanvasTexture(c);
        tex.wrapS = THREE.RepeatWrapping;
        tex.wrapT = THREE.RepeatWrapping;
        tex.repeat.set(4, 4);
        return tex;
      })();

      const grassTex = (() => {
        const c = document.createElement('canvas');
        c.width = 128; c.height = 128;
        const ctx = c.getContext('2d');
        ctx.fillStyle = '#cfcfcf';
        ctx.fillRect(0, 0, 128, 128);
        ctx.fillStyle = '#dfdfdf';
        ctx.fillRect(0, 0, 64, 128);
        for (let i = 0; i < 650; i++) {
          ctx.fillStyle = (i & 1) ? 'rgba(255,255,255,0.06)' : 'rgba(0,0,0,0.08)';
          ctx.fillRect(Math.random() * 128, Math.random() * 128, 2, 2);
        }
        const tex = new THREE.CanvasTexture(c);
        tex.wrapS = THREE.RepeatWrapping;
        tex.wrapT = THREE.RepeatWrapping;
        tex.repeat.set(60, 60);
        return tex;
      })();

      const groundMat = new THREE.MeshLambertMaterial({ map: grassTex, color: 0x1e3d29 });
      const groundMesh = new THREE.Mesh(
        new THREE.PlaneGeometry(2600, 2600),
        groundMat
      );
      groundMesh.rotation.x = -Math.PI / 2;
      groundMesh.position.y = -0.15;
      scene.add(groundMesh);

      // =========================================================
      // 4. 4 GRAND PRIX CIRCUITS, OPTIMAL LINE & BACKWARDS-PASS AI
      // =========================================================
      const TRACK_W    = 18.0;
      const HALF_W     = TRACK_W * 0.5;
      const RUNOFF_W   = HALF_W + 5.0;
      const BARRIER_W  = HALF_W + 5.5;
      const WALL_LIMIT = BARRIER_W - 0.25 - CAR_HALF_W;
      const AI_SAFE_D  = HALF_W - CAR_HALF_W - 0.25;
      const N          = 600;

      const TRACKS = [
        {
          id: 0, name: 'APEX GP', scale: 1.28, startSeg: 52,
          drsZones: [[56, 126], [332, 408]],
          groundColor: 0x1e3d29, runoffColor: 0x334155, kerbA: 0xe11d48, kerbB: 0xf8fafc,
          barrierAccent: 0xdc2626, treeColor: 0x14532d, fogColor: 0x1b2d4a,
          pts: [
            [0, -200], [0, 0], [0, 210], [35, 270], [105, 260], [135, 185],
            [215, 145], [255, 60], [310, -15], [315, -145], [280, -265],
            [195, -295], [150, -245], [95, -285], [25, -270]
          ]
        },
        {
          id: 1, name: 'DESERT NIGHT', scale: 1.32, startSeg: 46,
          drsZones: [[52, 122], [320, 400]],
          groundColor: 0x5c4632, runoffColor: 0x1e3a5f, kerbA: 0x0ea5e9, kerbB: 0xf8fafc,
          barrierAccent: 0x0284c7, treeColor: 0x3f6212, fogColor: 0x111827,
          pts: [
            [0, -220], [0, 0], [0, 220], [45, 290], [120, 275], [130, 170],
            [195, 130], [255, 185], [325, 145], [340, 20], [335, -140],
            [295, -245], [205, -260], [165, -175], [105, -175], [75, -265], [20, -280]
          ]
        },
        {
          id: 2, name: 'AZURE HARBOR', scale: 1.18, startSeg: 45,
          drsZones: [[50, 110], [358, 418]],
          groundColor: 0x0f3b5c, runoffColor: 0x475569, kerbA: 0xef4444, kerbB: 0xffffff,
          barrierAccent: 0xe11d48, treeColor: 0x166534, fogColor: 0x172554,
          pts: [
            [0, -180], [0, 0], [0, 175], [50, 235], [125, 225], [160, 150],
            [230, 140], [275, 70], [250, -20], [185, -35], [190, -110],
            [265, -155], [275, -240], [195, -280], [110, -255], [60, -285], [15, -245]
          ]
        },
        {
          id: 3, name: 'SAKURA FLOW', scale: 1.30, startSeg: 48,
          drsZones: [[54, 125], [355, 435]],
          groundColor: 0x163827, runoffColor: 0x3f3f46, kerbA: 0xf43f5e, kerbB: 0xfef2f2,
          barrierAccent: 0xec4899, treeColor: 0xbe185d, fogColor: 0x1e293b,
          pts: [
            [0, -210], [0, 0], [0, 210], [55, 275], [140, 255], [180, 175],
            [255, 155], [295, 75], [355, 35], [375, -75], [325, -185],
            [220, -210], [145, -285], [55, -295], [10, -265]
          ]
        }
      ];

      let currentTrack = TRACKS[0];
      let trackCurve = null;
      let trackLength = 1960;
      let segLen = trackLength / N;
      let START_SEG = currentTrack.startSeg;
      let START_S = 0;

      const spX       = new Float32Array(N);
      const spZ       = new Float32Array(N);
      const spTx      = new Float32Array(N);
      const spTz      = new Float32Array(N);
      const spNx      = new Float32Array(N);
      const spNz      = new Float32Array(N);
      const spS       = new Float32Array(N);
      const spKappa   = new Float32Array(N);
      const spOptD    = new Float32Array(N);
      const spHasKerb = new Uint8Array(N);
      const aiSafeSpd = new Float32Array(N);

      const _tmpPt = new THREE.Vector3();
      const _tmpTan = new THREE.Vector3();

      function computeTrackSplineData(track) {
        const pts = track.pts.map(([x, z]) => new THREE.Vector3(x * track.scale, 0, z * track.scale));
        trackCurve = new THREE.CatmullRomCurve3(pts, true, 'catmullrom', 0.45);
        trackLength = trackCurve.getLength();
        segLen = trackLength / N;
        START_SEG = track.startSeg;

        for (let i = 0; i < N; i++) {
          const u = i / N;
          trackCurve.getPointAt(u, _tmpPt);
          trackCurve.getTangentAt(u, _tmpTan).normalize();
          spX[i]  = _tmpPt.x;
          spZ[i]  = _tmpPt.z;
          spTx[i] = _tmpTan.x;
          spTz[i] = _tmpTan.z;
          spNx[i] = -_tmpTan.z;
          spNz[i] = _tmpTan.x;
          spS[i]  = u * trackLength;
        }
        START_S = spS[START_SEG];

        spHasKerb.fill(0);
        for (let i = 0; i < N; i++) {
          const p = (i - 2 + N) % N;
          const q = (i + 2) % N;
          const cross = spTx[p] * spTz[q] - spTz[p] * spTx[q];
          const dot   = spTx[p] * spTx[q] + spTz[p] * spTz[q];
          spKappa[i] = Math.atan2(cross, dot) / (4 * segLen);
          if (Math.abs(spKappa[i]) > 0.0042) spHasKerb[i] = 1;
        }

        const rawD = new Float32Array(N);
        const maxApexD = HALF_W - 1.95;
        const maxOutD  = HALF_W - 2.35;

        for (let i = 0; i < N; i++) {
          const kNow    = spKappa[i];
          const kAhead  = spKappa[(i + 14) % N];
          const kBehind = spKappa[(i - 14 + N) % N];

          if (Math.abs(kNow) > 0.0045) {
            rawD[i] = (kNow > 0 ? 1 : -1) * maxApexD * Math.min(1, Math.abs(kNow) / 0.011);
          } else if (Math.abs(kAhead) > 0.0065) {
            rawD[i] = -(kAhead > 0 ? 1 : -1) * maxOutD * Math.min(1, Math.abs(kAhead) / 0.014);
          } else if (Math.abs(kBehind) > 0.0065) {
            rawD[i] = -(kBehind > 0 ? 1 : -1) * maxOutD * Math.min(1, Math.abs(kBehind) / 0.014);
          } else {
            rawD[i] = 0;
          }
        }

        const tmp = new Float32Array(N);
        let src = rawD, dst = tmp;
        for (let pass = 0; pass < 6; pass++) {
          for (let i = 0; i < N; i++) {
            const m2 = (i - 2 + N) % N;
            const m1 = (i - 1 + N) % N;
            const p1 = (i + 1) % N;
            const p2 = (i + 2) % N;
            dst[i] = src[m2] * 0.12 + src[m1] * 0.22 + src[i] * 0.32 + src[p1] * 0.22 + src[p2] * 0.12;
          }
          const swap = src; src = dst; dst = swap;
        }
        for (let i = 0; i < N; i++) {
          spOptD[i] = Math.max(-AI_SAFE_D, Math.min(AI_SAFE_D, src[i]));
        }
      }

      function rebuildAiSpeedProfile(diffKey) {
        const cfg = DIFFICULTY[diffKey] || DIFFICULTY.MEDIUM;
        const latGrip = AI_BASE_LAT_GRIP * cfg.gripMult;
        const maxSpd  = BASE_TOP_SPEED * cfg.pace;
        const brakeDecel = (BASE_BRAKE * 0.98) * cfg.brakeMult;

        for (let i = 0; i < N; i++) {
          const effK = Math.abs(spKappa[i]) * (1 - 0.16 * cfg.lineFollow);
          const vCorner = effK > 0.0004 ? Math.sqrt(latGrip / effK) : maxSpd;
          aiSafeSpd[i] = Math.min(maxSpd, Math.max(36.0, vCorner));
        }

        for (let lap = 0; lap < 2; lap++) {
          for (let i = N - 1; i >= 0; i--) {
            const next = (i + 1) % N;
            const vNext = aiSafeSpd[next];
            const vBrakeMax = Math.sqrt(vNext * vNext + 2.0 * brakeDecel * segLen);
            if (vBrakeMax < aiSafeSpd[i]) {
              aiSafeSpd[i] = vBrakeMax;
            }
          }
        }
      }

      function isInDrsZoneSeg(seg) {
        const z = currentTrack.drsZones;
        return (seg >= z[0][0] && seg <= z[0][1]) || (seg >= z[1][0] && seg <= z[1][1]);
      }

      const _projOut = { segIdx: 0, s: 0, d: 0 };
      function projectLocal(x, z, hintSeg) {
        let bestSeg = hintSeg;
        let bestDistSq = 1e18;
        for (let off = -15; off <= 15; off++) {
          let idx = hintSeg + off;
          if (idx < 0) idx += N;
          else if (idx >= N) idx -= N;
          const dx = x - spX[idx];
          const dz = z - spZ[idx];
          const dSq = dx * dx + dz * dz;
          if (dSq < bestDistSq) {
            bestDistSq = dSq;
            bestSeg = idx;
          }
        }
        if (bestDistSq > 1600) {
          for (let i = 0; i < N; i++) {
            const dx = x - spX[i];
            const dz = z - spZ[i];
            const dSq = dx * dx + dz * dz;
            if (dSq < bestDistSq) {
              bestDistSq = dSq;
              bestSeg = i;
            }
          }
        }
        const rx = x - spX[bestSeg];
        const rz = z - spZ[bestSeg];
        const along = rx * spTx[bestSeg] + rz * spTz[bestSeg];
        const lat   = rx * spNx[bestSeg] + rz * spNz[bestSeg];
        let s = spS[bestSeg] + along;
        if (s < 0) s += trackLength;
        else if (s >= trackLength) s -= trackLength;
        _projOut.segIdx = bestSeg;
        _projOut.s = s;
        _projOut.d = lat;
        return _projOut;
      }

      function makeAsphaltTexture() {
        const c = document.createElement('canvas');
        c.width = 256; c.height = 256;
        const ctx = c.getContext('2d');
        ctx.fillStyle = '#242933';
        ctx.fillRect(0, 0, 256, 256);
        for (let i = 0; i < 3400; i++) {
          const v = 30 + ((Math.random() * 20) | 0);
          ctx.fillStyle = `rgb(${v},${v + 2},${v + 5})`;
          ctx.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
        }
        const g = ctx.createLinearGradient(0, 0, 256, 0);
        g.addColorStop(0.0, 'rgba(0,0,0,0)');
        g.addColorStop(0.32, 'rgba(10,12,16,0.28)');
        g.addColorStop(0.50, 'rgba(10,12,16,0.12)');
        g.addColorStop(0.68, 'rgba(10,12,16,0.28)');
        g.addColorStop(1.0, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, 256, 256);

        const tex = new THREE.CanvasTexture(c);
        tex.wrapS = THREE.RepeatWrapping;
        tex.wrapT = THREE.RepeatWrapping;
        tex.repeat.set(1, 160);
        return tex;
      }

      const asphaltTex = makeAsphaltTexture();
      const gantryLightMats = [];
      const trackGroup = new THREE.Group();
      scene.add(trackGroup);
      const detailSceneryGroup = new THREE.Group();
      trackGroup.add(detailSceneryGroup);

      function clearTrackGroup() {
        gantryLightMats.length = 0;
        const disposeNode = (grp) => {
          while (grp.children.length > 0) {
            const obj = grp.children[0];
            grp.remove(obj);
            if (obj === detailSceneryGroup) continue;
            obj.traverse((child) => {
              if (child.geometry) child.geometry.dispose();
            });
          }
        };
        disposeNode(detailSceneryGroup);
        disposeNode(trackGroup);
        trackGroup.add(detailSceneryGroup);
      }

      function buildCircuitGeometry() {
        clearTrackGroup();
        const roadPos = [], roadUv = [], roadIdx = [];
        const runPos  = [], runIdx = [];
        const linePos = [], lineIdx = [];
        const kerbRed = [], kerbWht = [];

        for (let i = 0; i <= N; i++) {
          const idx = i % N;
          const x = spX[idx], z = spZ[idx];
          const nx = spNx[idx], nz = spNz[idx];
          const v = (i / N) * 160;

          roadPos.push(x - nx * HALF_W, 0.00, z - nz * HALF_W);
          roadPos.push(x + nx * HALF_W, 0.00, z + nz * HALF_W);
          roadUv.push(0, v, 1, v);

          runPos.push(x - nx * RUNOFF_W, -0.04, z - nz * RUNOFF_W);
          runPos.push(x + nx * RUNOFF_W, -0.04, z + nz * RUNOFF_W);

          const lwOut = HALF_W - 0.12;
          const lwIn  = HALF_W - 0.42;
          linePos.push(x - nx * lwOut, 0.018, z - nz * lwOut);
          linePos.push(x - nx * lwIn,  0.018, z - nz * lwIn);
          linePos.push(x + nx * lwIn,  0.018, z + nz * lwIn);
          linePos.push(x + nx * lwOut, 0.018, z + nz * lwOut);

          if (i < N) {
            const b2 = i * 2;
            roadIdx.push(b2, b2 + 1, b2 + 2, b2 + 1, b2 + 3, b2 + 2);
            runIdx.push(b2, b2 + 1, b2 + 2, b2 + 1, b2 + 3, b2 + 2);

            const b4 = i * 4;
            lineIdx.push(b4, b4 + 1, b4 + 4, b4 + 1, b4 + 5, b4 + 4);
            lineIdx.push(b4 + 2, b4 + 3, b4 + 6, b4 + 3, b4 + 7, b4 + 6);

            if (spHasKerb[idx]) {
              const nIdx = (idx + 1) % N;
              const side = spKappa[idx] > 0 ? 1 : -1;
              const kIn = HALF_W - 0.10;
              const kOut = HALF_W + 1.15;
              const x1i = x + nx * side * kIn,  z1i = z + nz * side * kIn;
              const x1o = x + nx * side * kOut, z1o = z + nz * side * kOut;
              const x2i = spX[nIdx] + spNx[nIdx] * side * kIn,  z2i = spZ[nIdx] + spNz[nIdx] * side * kIn;
              const x2o = spX[nIdx] + spNx[nIdx] * side * kOut, z2o = spZ[nIdx] + spNz[nIdx] * side * kOut;
              const target = (Math.floor(i / 2) % 2 === 0) ? kerbRed : kerbWht;
              target.push(
                x1i, 0.012, z1i, x1o, 0.012, z1o, x2i, 0.012, z2i,
                x1o, 0.012, z1o, x2o, 0.012, z2o, x2i, 0.012, z2i
              );
            }
          }
        }

        const runGeo = new THREE.BufferGeometry();
        runGeo.setAttribute('position', new THREE.Float32BufferAttribute(runPos, 3));
        runGeo.setIndex(runIdx);
        runGeo.computeVertexNormals();
        trackGroup.add(new THREE.Mesh(runGeo, new THREE.MeshLambertMaterial({ color: currentTrack.runoffColor })));

        const roadGeo = new THREE.BufferGeometry();
        roadGeo.setAttribute('position', new THREE.Float32BufferAttribute(roadPos, 3));
        roadGeo.setAttribute('uv', new THREE.Float32BufferAttribute(roadUv, 2));
        roadGeo.setIndex(roadIdx);
        roadGeo.computeVertexNormals();
        trackGroup.add(new THREE.Mesh(roadGeo, new THREE.MeshPhongMaterial({
          map: asphaltTex, specular: 0x3b485e, shininess: 22,
          polygonOffset: true, polygonOffsetFactor: 1, polygonOffsetUnits: 1
        })));

        if (kerbRed.length) {
          const g = new THREE.BufferGeometry();
          g.setAttribute('position', new THREE.Float32BufferAttribute(kerbRed, 3));
          trackGroup.add(new THREE.Mesh(g, new THREE.MeshBasicMaterial({ color: currentTrack.kerbA, side: THREE.DoubleSide })));
        }
        if (kerbWht.length) {
          const g = new THREE.BufferGeometry();
          g.setAttribute('position', new THREE.Float32BufferAttribute(kerbWht, 3));
          trackGroup.add(new THREE.Mesh(g, new THREE.MeshBasicMaterial({ color: currentTrack.kerbB, side: THREE.DoubleSide })));
        }

        const lineGeo = new THREE.BufferGeometry();
        lineGeo.setAttribute('position', new THREE.Float32BufferAttribute(linePos, 3));
        lineGeo.setIndex(lineIdx);
        trackGroup.add(new THREE.Mesh(lineGeo, new THREE.MeshBasicMaterial({ color: 0xf8fafc, side: THREE.DoubleSide })));

        const sfC = document.createElement('canvas');
        sfC.width = 128; sfC.height = 32;
        const sfCtx = sfC.getContext('2d');
        for (let y = 0; y < 4; y++) {
          for (let x = 0; x < 16; x++) {
            sfCtx.fillStyle = (x + y) % 2 === 0 ? '#ffffff' : '#09090b';
            sfCtx.fillRect(x * 8, y * 8, 8, 8);
          }
        }
        const sfMesh = new THREE.Mesh(
          new THREE.PlaneGeometry(TRACK_W - 0.8, 3.2),
          new THREE.MeshBasicMaterial({ map: new THREE.CanvasTexture(sfC) })
        );
        sfMesh.rotation.x = -Math.PI / 2;
        sfMesh.rotation.z = Math.atan2(spTx[START_SEG], spTz[START_SEG]);
        sfMesh.position.set(spX[START_SEG], 0.018, spZ[START_SEG]);
        trackGroup.add(sfMesh);

        const drsLineMat = new THREE.MeshBasicMaterial({ color: 0x22c55e });
        [currentTrack.drsZones[0][0], currentTrack.drsZones[1][0]].forEach((seg) => {
          const m = new THREE.Mesh(new THREE.PlaneGeometry(TRACK_W - 0.8, 1.4), drsLineMat);
          m.rotation.x = -Math.PI / 2;
          m.rotation.z = Math.atan2(spTx[seg], spTz[seg]);
          m.position.set(spX[seg], 0.018, spZ[seg]);
          trackGroup.add(m);
        });

        const gantry = new THREE.Group();
        gantry.position.set(spX[START_SEG], 0, spZ[START_SEG]);
        gantry.rotation.y = Math.atan2(spTx[START_SEG], spTz[START_SEG]);
        const metalMat = new THREE.MeshLambertMaterial({ color: 0x1e293b });
        const pL = new THREE.Mesh(new THREE.BoxGeometry(1.0, 7.2, 1.0), metalMat);
        pL.position.set(-HALF_W - 2.2, 3.6, 0);
        const pR = new THREE.Mesh(new THREE.BoxGeometry(1.0, 7.2, 1.0), metalMat);
        pR.position.set(HALF_W + 2.2, 3.6, 0);
        const beam = new THREE.Mesh(new THREE.BoxGeometry(TRACK_W + 5.4, 1.3, 1.1), metalMat);
        beam.position.set(0, 6.8, 0);
        const sign = new THREE.Mesh(new THREE.BoxGeometry(TRACK_W - 3.0, 0.8, 1.2), new THREE.MeshBasicMaterial({ color: currentTrack.barrierAccent }));
        sign.position.set(0, 6.8, 0);
        gantry.add(pL, pR, beam, sign);

        for (let i = 0; i < 5; i++) {
          const box = new THREE.Mesh(new THREE.BoxGeometry(0.65, 1.0, 0.35), metalMat);
          box.position.set((i - 2) * 1.4, 5.75, -0.5);
          const bulbMat = new THREE.MeshBasicMaterial({ color: 0x27272a });
          gantryLightMats.push(bulbMat);
          const bulb = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.42, 0.12), bulbMat);
          bulb.position.set((i - 2) * 1.4, 5.65, -0.68);
          gantry.add(box, bulb);
        }
        trackGroup.add(gantry);

        const pitWall = new THREE.Mesh(
          new THREE.BoxGeometry(0.7, 1.15, 200),
          new THREE.MeshLambertMaterial({ color: 0xcbd5e1 })
        );
        pitWall.position.set(
          spX[START_SEG] + spNx[START_SEG] * (BARRIER_W + 1.5),
          0.57,
          spZ[START_SEG] + spNz[START_SEG] * (BARRIER_W + 1.5)
        );
        pitWall.rotation.y = Math.atan2(spTx[START_SEG], spTz[START_SEG]);
        trackGroup.add(pitWall);

        const dummy = new THREE.Object3D();
        const step = 4;
        const maxSegs = Math.ceil(N / step) * 2;
        const barGeo = new THREE.BoxGeometry(0.42, 0.92, 1.0);
        const barWht = new THREE.InstancedMesh(barGeo, new THREE.MeshLambertMaterial({ color: 0x94a3b8 }), maxSegs);
        const barRed = new THREE.InstancedMesh(barGeo, new THREE.MeshLambertMaterial({ color: currentTrack.barrierAccent }), maxSegs);
        let cw = 0, cr = 0;

        for (let i = 0; i < N; i += step) {
          const j = (i + step) % N;
          const isRed = (Math.floor(i / (step * 2)) % 2 === 0);
          for (let s = -1; s <= 1; s += 2) {
            const ax = spX[i] + spNx[i] * s * BARRIER_W;
            const az = spZ[i] + spNz[i] * s * BARRIER_W;
            const bx = spX[j] + spNx[j] * s * BARRIER_W;
            const bz = spZ[j] + spNz[j] * s * BARRIER_W;
            const dx = bx - ax, dz = bz - az;
            const len = Math.sqrt(dx * dx + dz * dz) + 0.15;
            dummy.position.set((ax + bx) * 0.5, 0.46, (az + bz) * 0.5);
            dummy.lookAt(bx, 0.46, bz);
            dummy.scale.set(1, 1, len);
            dummy.updateMatrix();
            if (isRed) barRed.setMatrixAt(cr++, dummy.matrix);
            else barWht.setMatrixAt(cw++, dummy.matrix);
          }
        }
        barWht.count = cw;
        barRed.count = cr;
        trackGroup.add(barWht, barRed);

        const gsBase = new THREE.InstancedMesh(new THREE.BoxGeometry(10, 7.0, 26), new THREE.MeshLambertMaterial({ color: 0x1e293b }), 6);
        const gsRoof = new THREE.InstancedMesh(new THREE.BoxGeometry(12, 0.65, 27), new THREE.MeshLambertMaterial({ color: currentTrack.barrierAccent }), 6);
        for (let i = 0; i < 6; i++) {
          const seg = (START_SEG - 24 + i * 14 + N) % N;
          const px = spX[seg] - spNx[seg] * (BARRIER_W + 10);
          const pz = spZ[seg] - spNz[seg] * (BARRIER_W + 10);
          const yaw = Math.atan2(spTx[seg], spTz[seg]);
          dummy.position.set(px, 3.5, pz);
          dummy.rotation.set(0, yaw, 0);
          dummy.scale.set(1, 1, 1);
          dummy.updateMatrix();
          gsBase.setMatrixAt(i, dummy.matrix);
          dummy.position.y = 7.3;
          dummy.updateMatrix();
          gsRoof.setMatrixAt(i, dummy.matrix);
        }
        trackGroup.add(gsBase, gsRoof);

        const d0End = currentTrack.drsZones[0][1];
        const d1End = currentTrack.drsZones[1][1];
        const boardSegs = [
          (d0End - 24 + N) % N, (d0End - 12 + N) % N, d0End % N,
          (d1End - 24 + N) % N, (d1End - 12 + N) % N, d1End % N
        ];
        const instBoards = new THREE.InstancedMesh(
          new THREE.BoxGeometry(2.6, 1.5, 0.25),
          new THREE.MeshBasicMaterial({ color: 0xfacc15 }),
          boardSegs.length
        );
        boardSegs.forEach((seg, n) => {
          const side = n < 3 ? -1 : 1;
          const px = spX[seg] + spNx[seg] * side * (BARRIER_W + 1.8);
          const pz = spZ[seg] + spNz[seg] * side * (BARRIER_W + 1.8);
          dummy.position.set(px, 1.45, pz);
          dummy.rotation.set(0, Math.atan2(spTx[seg], spTz[seg]), 0);
          dummy.scale.set(1, 1, 1);
          dummy.updateMatrix();
          instBoards.setMatrixAt(n, dummy.matrix);
        });
        trackGroup.add(instBoards);

        const poleCount = 24;
        const instPoles = new THREE.InstancedMesh(
          new THREE.CylinderGeometry(0.14, 0.18, 9.5, 5),
          new THREE.MeshLambertMaterial({ color: 0x475569 }),
          poleCount
        );
        const instLamps = new THREE.InstancedMesh(
          new THREE.BoxGeometry(1.1, 0.25, 0.55),
          new THREE.MeshBasicMaterial({ color: 0xfef08a }),
          poleCount
        );
        for (let i = 0; i < poleCount; i++) {
          const seg = Math.floor((i / poleCount) * N);
          const side = (i % 2 === 0) ? 1 : -1;
          const px = spX[seg] + spNx[seg] * side * (BARRIER_W + 2.6);
          const pz = spZ[seg] + spNz[seg] * side * (BARRIER_W + 2.6);
          const yaw = Math.atan2(spTx[seg], spTz[seg]);
          dummy.position.set(px, 4.75, pz);
          dummy.rotation.set(0, yaw, 0);
          dummy.scale.set(1, 1, 1);
          dummy.updateMatrix();
          instPoles.setMatrixAt(i, dummy.matrix);
          dummy.position.y = 9.5;
          dummy.updateMatrix();
          instLamps.setMatrixAt(i, dummy.matrix);
        }
        trackGroup.add(instPoles, instLamps);

        const treeCoords = [];
        for (let i = 0; i < 90; i++) {
          const seg = Math.floor((i / 90) * N);
          const side = (i % 2 === 0) ? 1 : -1;
          const dist = BARRIER_W + 16 + ((i * 17) % 34);
          const tx = spX[seg] + spNx[seg] * side * dist;
          const tz = spZ[seg] + spNz[seg] * side * dist;
          let clear = true;
          for (let k = 0; k < N; k += 4) {
            const dx = tx - spX[k], dz = tz - spZ[k];
            if (dx * dx + dz * dz < 26 * 26) { clear = false; break; }
          }
          if (clear) treeCoords.push([tx, tz]);
        }
        const tCount = treeCoords.length;
        const instTrunks = new THREE.InstancedMesh(new THREE.CylinderGeometry(0.4, 0.55, 3.6, 5), new THREE.MeshLambertMaterial({ color: 0x4a3525 }), tCount);
        const instLeaves = new THREE.InstancedMesh(new THREE.ConeGeometry(3.0, 8.0, 6), new THREE.MeshLambertMaterial({ color: currentTrack.treeColor }), tCount);
        for (let i = 0; i < tCount; i++) {
          const [tx, tz] = treeCoords[i];
          dummy.position.set(tx, 1.8, tz);
          dummy.rotation.set(0, 0, 0);
          dummy.scale.set(1, 1, 1);
          dummy.updateMatrix();
          instTrunks.setMatrixAt(i, dummy.matrix);
          dummy.position.y = 6.2;
          dummy.updateMatrix();
          instLeaves.setMatrixAt(i, dummy.matrix);
        }
        detailSceneryGroup.add(instTrunks, instLeaves);
        detailSceneryGroup.visible = (typeof STATE !== 'undefined' && STATE.gfx === 'MED');
      }

      const sparkMesh = new THREE.Mesh(
        new THREE.BoxGeometry(0.28, 0.28, 1.1),
        new THREE.MeshBasicMaterial({ color: 0xfef08a })
      );
      sparkMesh.visible = false;
      scene.add(sparkMesh);
      let sparkTimer = 0;

      // =========================================================
      // 5. CACHED ASPECT-CORRECT MINI-MAP RADAR
      // =========================================================
      const mmCanvas = document.getElementById('minimap');
      const mmCtx = mmCanvas.getContext('2d');
      const mmStatic = document.createElement('canvas');
      mmStatic.width = 160;
      mmStatic.height = 160;
      const mmsCtx = mmStatic.getContext('2d');

      let minX = 0, maxX = 1, minZ = 0, maxZ = 1;
      let mmScale = 1, mmOffX = 0, mmOffY = 0;

      function toMapX(x) { return mmOffX + (x - minX) * mmScale; }
      function toMapY(z) { return mmOffY + (z - minZ) * mmScale; }

      function renderStaticMiniMap() {
        minX = 1e9; maxX = -1e9; minZ = 1e9; maxZ = -1e9;
        for (let i = 0; i < N; i++) {
          if (spX[i] < minX) minX = spX[i];
          if (spX[i] > maxX) maxX = spX[i];
          if (spZ[i] < minZ) minZ = spZ[i];
          if (spZ[i] > maxZ) maxZ = spZ[i];
        }
        const mmPad = 14;
        const mmSpan = Math.max(maxX - minX, maxZ - minZ) || 1;
        mmScale = (160 - mmPad * 2) / mmSpan;
        mmOffX = (160 - (maxX - minX) * mmScale) * 0.5;
        mmOffY = (160 - (maxZ - minZ) * mmScale) * 0.5;

        mmsCtx.clearRect(0, 0, 160, 160);
        mmsCtx.beginPath();
        for (let i = 0; i <= N; i++) {
          const idx = i % N;
          const x = toMapX(spX[idx]), y = toMapY(spZ[idx]);
          if (i === 0) mmsCtx.moveTo(x, y);
          else mmsCtx.lineTo(x, y);
        }
        mmsCtx.closePath();
        mmsCtx.strokeStyle = 'rgba(15, 23, 42, 0.9)';
        mmsCtx.lineWidth = 8.5;
        mmsCtx.lineJoin = 'round';
        mmsCtx.stroke();

        mmsCtx.strokeStyle = '#64748b';
        mmsCtx.lineWidth = 4.6;
        mmsCtx.stroke();

        mmsCtx.strokeStyle = '#22c55e';
        mmsCtx.lineWidth = 4.6;
        currentTrack.drsZones.forEach(([a, b]) => {
          mmsCtx.beginPath();
          for (let i = a; i <= b; i++) {
            const x = toMapX(spX[i]), y = toMapY(spZ[i]);
            if (i === a) mmsCtx.moveTo(x, y);
            else mmsCtx.lineTo(x, y);
          }
          mmsCtx.stroke();
        });

        const sx = toMapX(spX[START_SEG]);
        const sy = toMapY(spZ[START_SEG]);
        mmsCtx.fillStyle = '#ffffff';
        mmsCtx.fillRect(sx - 3.5, sy - 3.5, 7, 7);
      }

      // =========================================================
      // 6. SCULPTED SMOOTH 3D F1 CAR BUILDER (SHARED GEOMETRIES)
      //    Zero Blocky Boxes • Curved Slicks • Glossy Clearcoat
      // =========================================================
      const contactShadowTex = (() => {
        const c = document.createElement('canvas');
        c.width = 64; c.height = 128;
        const ctx = c.getContext('2d');
        const g = ctx.createRadialGradient(32, 64, 6, 32, 64, 32);
        g.addColorStop(0, 'rgba(0,0,0,0.82)');
        g.addColorStop(0.7, 'rgba(0,0,0,0.36)');
        g.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, 64, 128);
        return new THREE.CanvasTexture(c);
      })();

      // Smooth Lofted Cross-Section Mesh Builder (Wind-Tunnel Organic Surfaces)
      function buildLoftGeo(stations, ringSegs) {
        const S = stations.length;
        const R = ringSegs;
        const pos = [];
        const idx = [];
        const stride = R + 1;

        for (let s = 0; s < S; s++) {
          const st = stations[s];
          const cx = st.cx || 0;
          const cy = (st.yTop + st.yBot) * 0.5;
          const halfH = Math.max(0.004, (st.yTop - st.yBot) * 0.5);
          const halfW = Math.max(0.004, st.hw);
          const flatBot = st.flatBot !== undefined ? st.flatBot : 0.72;

          for (let r = 0; r <= R; r++) {
            const th = (r / R) * Math.PI * 2;
            const sn = Math.sin(th);
            const cs = Math.cos(th);
            const x = cx + sn * halfW;
            // Smoothly domed upper deck + aerodynamic flat-bottomed lower tub
            let y;
            if (cs >= 0) {
              y = cy + Math.pow(cs, 0.85) * halfH;
            } else {
              const b = Math.pow(-cs, flatBot);
              y = cy - b * halfH;
            }
            pos.push(x, y, st.z);
          }
        }

        // Outward-facing CCW triangles (stations ordered from +Z front to -Z rear)
        for (let s = 0; s < S - 1; s++) {
          const row0 = s * stride;
          const row1 = (s + 1) * stride;
          for (let r = 0; r < R; r++) {
            const a = row0 + r;
            const b = row1 + r;
            const c = row0 + r + 1;
            const d = row1 + r + 1;
            idx.push(a, c, b, c, d, b);
          }
        }

        // Front & Rear Endcaps
        const fCenter = pos.length / 3;
        const stF = stations[0];
        pos.push(stF.cx || 0, (stF.yTop + stF.yBot) * 0.5, stF.z + 0.04);
        for (let r = 0; r < R; r++) idx.push(fCenter, r + 1, r);

        const bCenter = pos.length / 3;
        const stB = stations[S - 1];
        const lastRow = (S - 1) * stride;
        pos.push(stB.cx || 0, (stB.yTop + stB.yBot) * 0.5, stB.z - 0.03);
        for (let r = 0; r < R; r++) idx.push(bCenter, lastRow + r, lastRow + r + 1);

        const geo = new THREE.BufferGeometry();
        geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
        geo.setIndex(idx);
        geo.computeVertexNormals();
        return geo;
      }

      // Smooth Rounded Pirelli-Style Slick Tire Profile (LatheGeometry, Built Once)
      function buildSmoothTireGeo(radius, width) {
        const hw = width * 0.5;
        const pts = [
          new THREE.Vector2(radius * 0.56, -hw),
          new THREE.Vector2(radius * 0.83, -hw),
          new THREE.Vector2(radius * 0.94, -hw * 0.92),
          new THREE.Vector2(radius * 0.99, -hw * 0.78),
          new THREE.Vector2(radius * 1.00, -hw * 0.58),
          new THREE.Vector2(radius * 1.00,  hw * 0.58),
          new THREE.Vector2(radius * 0.99,  hw * 0.78),
          new THREE.Vector2(radius * 0.94,  hw * 0.92),
          new THREE.Vector2(radius * 0.83,  hw),
          new THREE.Vector2(radius * 0.56,  hw)
        ];
        const geo = new THREE.LatheGeometry(pts, 20);
        geo.rotateZ(Math.PI / 2);
        return geo;
      }

      // Pre-Build & Cache ALL Sculpted F1 Geometries ONCE (Shared Across All 8 Cars)
      const CAR_GEOS = (() => {
        // 1. Sleek Needle-Nose Monocoque + Tapered Engine Cover
        const fuselage = buildLoftGeo([
          { z:  2.54, hw: 0.07, yBot: 0.21, yTop: 0.27, flatBot: 0.9 },
          { z:  2.30, hw: 0.14, yBot: 0.22, yTop: 0.34, flatBot: 0.85 },
          { z:  1.85, hw: 0.20, yBot: 0.23, yTop: 0.44, flatBot: 0.8 },
          { z:  1.25, hw: 0.28, yBot: 0.22, yTop: 0.57, flatBot: 0.75 },
          { z:  0.72, hw: 0.36, yBot: 0.20, yTop: 0.66, flatBot: 0.7 },
          { z:  0.22, hw: 0.38, yBot: 0.19, yTop: 0.65, flatBot: 0.7 },
          { z: -0.20, hw: 0.36, yBot: 0.20, yTop: 0.92, flatBot: 0.7 },
          { z: -0.78, hw: 0.32, yBot: 0.21, yTop: 0.86, flatBot: 0.7 },
          { z: -1.42, hw: 0.22, yBot: 0.22, yTop: 0.68, flatBot: 0.75 },
          { z: -1.96, hw: 0.13, yBot: 0.24, yTop: 0.44, flatBot: 0.85 },
          { z: -2.18, hw: 0.08, yBot: 0.28, yTop: 0.38, flatBot: 0.9 }
        ], 14);

        // 2. Sculpted Undercut Sidepods (Left & Right Coke-Bottle Taper)
        function makeSidepod(sign) {
          return buildLoftGeo([
            { z:  0.66, cx: sign * 0.56, hw: 0.20, yBot: 0.34, yTop: 0.59, flatBot: 0.6 },
            { z:  0.34, cx: sign * 0.61, hw: 0.25, yBot: 0.25, yTop: 0.62, flatBot: 0.65 },
            { z: -0.15, cx: sign * 0.59, hw: 0.24, yBot: 0.23, yTop: 0.58, flatBot: 0.7 },
            { z: -0.75, cx: sign * 0.49, hw: 0.19, yBot: 0.22, yTop: 0.48, flatBot: 0.75 },
            { z: -1.32, cx: sign * 0.34, hw: 0.12, yBot: 0.22, yTop: 0.36, flatBot: 0.8 },
            { z: -1.78, cx: sign * 0.19, hw: 0.06, yBot: 0.24, yTop: 0.31, flatBot: 0.9 }
          ], 12);
        }

        // 3. Aero Shark Fin (Extruded Smooth Silhouette)
        const finShape = new THREE.Shape();
        finShape.moveTo(0, 0);
        finShape.lineTo(-1.32, -0.08);
        finShape.lineTo(-1.32, -0.26);
        finShape.lineTo(-0.12, -0.28);
        finShape.closePath();
        const sharkFin = new THREE.ExtrudeGeometry(finShape, {
          depth: 0.03, bevelEnabled: true, bevelThickness: 0.008, bevelSize: 0.008, bevelSegments: 2
        });
        sharkFin.rotateY(Math.PI / 2);
        sharkFin.translate(-0.015, 0.93, -0.22);

        // 4. Curved Venturi Floor & Rear Diffuser
        const floorShape = new THREE.Shape();
        floorShape.moveTo(-0.42,  1.25);
        floorShape.quadraticCurveTo(-0.84, 0.85, -0.88, 0.25);
        floorShape.lineTo(-0.88, -1.55);
        floorShape.quadraticCurveTo(-0.82, -1.95, -0.58, -2.05);
        floorShape.lineTo( 0.58, -2.05);
        floorShape.quadraticCurveTo( 0.82, -1.95,  0.88, -1.55);
        floorShape.lineTo( 0.88,  0.25);
        floorShape.quadraticCurveTo( 0.84, 0.85,  0.42,  1.25);
        floorShape.closePath();
        const floor = new THREE.ExtrudeGeometry(floorShape, {
          depth: 0.045, bevelEnabled: true, bevelThickness: 0.012, bevelSize: 0.015, bevelSegments: 2
        });
        floor.rotateX(Math.PI / 2);
        floor.translate(0, 0.19, 0);

        // 5. Swept Curved Multi-Element Front Wing
        const fwShape = new THREE.Shape();
        fwShape.moveTo( 0.00,  0.24);
        fwShape.quadraticCurveTo( 0.56, 0.18,  0.96, -0.02);
        fwShape.lineTo( 0.96, -0.30);
        fwShape.quadraticCurveTo( 0.50, -0.14,  0.00, -0.10);
        fwShape.quadraticCurveTo(-0.50, -0.14, -0.96, -0.30);
        fwShape.lineTo(-0.96, -0.02);
        fwShape.quadraticCurveTo(-0.56, 0.18,  0.00,  0.24);
        const frontWing = new THREE.ExtrudeGeometry(fwShape, {
          depth: 0.032, bevelEnabled: true, bevelThickness: 0.008, bevelSize: 0.008, bevelSegments: 2
        });
        frontWing.rotateX(Math.PI / 2);
        frontWing.translate(0, 0.19, 2.48);

        // Swept Upper Front Wing Flap
        const fwFlap = frontWing.clone();
        fwFlap.scale(0.96, 0.85, 0.52);
        fwFlap.translate(0, 0.075, 1.13);

        // Curved Front Wing Endplate
        const epShape = new THREE.Shape();
        epShape.moveTo(0, 0);
        epShape.quadraticCurveTo(0.10, 0.24, 0.44, 0.26);
        epShape.lineTo(0.48, 0.04);
        epShape.lineTo(0.05, -0.02);
        epShape.closePath();
        const fwEndplate = new THREE.ExtrudeGeometry(epShape, {
          depth: 0.028, bevelEnabled: true, bevelThickness: 0.007, bevelSize: 0.007, bevelSegments: 2
        });
        fwEndplate.rotateY(Math.PI / 2);

        // 6. Sculpted Rear Wing Endplate
        const rwEpShape = new THREE.Shape();
        rwEpShape.moveTo(0, 0);
        rwEpShape.quadraticCurveTo(0.06, 0.56, 0.54, 0.58);
        rwEpShape.lineTo(0.50, 0.04);
        rwEpShape.quadraticCurveTo(0.22, -0.02, 0, 0);
        const rwEndplate = new THREE.ExtrudeGeometry(rwEpShape, {
          depth: 0.03, bevelEnabled: true, bevelThickness: 0.008, bevelSize: 0.008, bevelSegments: 2
        });
        rwEndplate.rotateY(Math.PI / 2);

        // 7. Authentic Tubular 3D Halo
        const haloCurve = new THREE.CatmullRomCurve3([
          new THREE.Vector3(-0.34, 0.67, -0.02),
          new THREE.Vector3(-0.29, 0.85,  0.40),
          new THREE.Vector3( 0.00, 0.87,  0.65),
          new THREE.Vector3( 0.29, 0.85,  0.40),
          new THREE.Vector3( 0.34, 0.67, -0.02)
        ]);
        const haloLoop = new THREE.TubeGeometry(haloCurve, 20, 0.028, 7, false);
        const haloPillarCurve = new THREE.LineCurve3(
          new THREE.Vector3(0, 0.86, 0.64),
          new THREE.Vector3(0, 0.60, 0.82)
        );
        const haloPillar = new THREE.TubeGeometry(haloPillarCurve, 4, 0.024, 6, false);

        // 8. Smooth Curved Slick Tires & Multi-Spoke Rims
        const frontTire = buildSmoothTireGeo(0.34, 0.34);
        const rearTire  = buildSmoothTireGeo(0.36, 0.42);
        const frontRim  = new THREE.CylinderGeometry(0.195, 0.195, 0.35, 16);
        frontRim.rotateZ(Math.PI / 2);
        const rearRim   = new THREE.CylinderGeometry(0.205, 0.205, 0.43, 16);
        rearRim.rotateZ(Math.PI / 2);
        const frontRing = new THREE.TorusGeometry(0.258, 0.015, 6, 20);
        frontRing.rotateY(Math.PI / 2);
        const rearRing  = new THREE.TorusGeometry(0.272, 0.016, 6, 20);
        rearRing.rotateY(Math.PI / 2);
        const frontDisc = new THREE.CylinderGeometry(0.155, 0.155, 0.06, 12);
        frontDisc.rotateZ(Math.PI / 2);
        const rearDisc  = new THREE.CylinderGeometry(0.165, 0.165, 0.06, 12);
        rearDisc.rotateZ(Math.PI / 2);
        const spokeBar  = new THREE.BoxGeometry(0.02, 0.34, 0.032);

        // 9. Smooth Cockpit, Helmet, Visor, Intake, Mirrors & Suspension Arms
        const helmet    = new THREE.SphereGeometry(0.175, 14, 12);
        const visor     = new THREE.CylinderGeometry(0.180, 0.178, 0.075, 14, 1, true, -Math.PI * 0.38, Math.PI * 0.76);
        const airIntake = new THREE.CylinderGeometry(0.11, 0.13, 0.24, 10);
        airIntake.rotateX(Math.PI / 2);
        const wishbone  = new THREE.BoxGeometry(0.72, 0.025, 0.055);
        const rwMain    = new THREE.BoxGeometry(1.18, 0.042, 0.28);
        const drsFlap   = new THREE.BoxGeometry(1.16, 0.038, 0.21);
        const rwPylon   = new THREE.BoxGeometry(0.045, 0.50, 0.24);
        const exhaust   = new THREE.CylinderGeometry(0.06, 0.065, 0.24, 10);
        exhaust.rotateX(Math.PI / 2);
        const shadowGeo = new THREE.PlaneGeometry(2.45, 5.25);

        return {
          fuselage,
          sidepodL: makeSidepod(-1),
          sidepodR: makeSidepod(1),
          sharkFin,
          floor,
          frontWing,
          fwFlap,
          fwEndplate,
          rwEndplate,
          haloLoop,
          haloPillar,
          frontTire,
          rearTire,
          frontRim,
          rearRim,
          frontRing,
          rearRing,
          frontDisc,
          rearDisc,
          spokeBar,
          helmet,
          visor,
          airIntake,
          wishbone,
          rwMain,
          drsFlap,
          rwPylon,
          exhaust,
          shadowGeo
        };
      })();

      // Shared Realistic Materials (Created Once)
      const SHARED_MATS = {
        carbon: new THREE.MeshPhongMaterial({
          color: 0x262c38, map: carbonTex, specular: 0x64748b, shininess: 48, envMap: envCubeTex, reflectivity: 0.22
        }),
        tire: new THREE.MeshPhongMaterial({
          color: 0x161922, specular: 0x334155, shininess: 18
        }),
        rim: new THREE.MeshPhongMaterial({
          color: 0x64748b, specular: 0xf1f5f9, shininess: 95, envMap: envCubeTex, reflectivity: 0.45
        }),
        visor: new THREE.MeshPhongMaterial({
          color: 0x090d16, specular: 0x38bdf8, shininess: 140, envMap: envCubeTex, reflectivity: 0.75
        }),
        intakeDark: new THREE.MeshBasicMaterial({ color: 0x090b10 }),
        shadow: new THREE.MeshBasicMaterial({ map: contactShadowTex, transparent: true, depthWrite: false }),
        rearLight: new THREE.MeshBasicMaterial({ color: 0xff1e1e }),
        exhaust: new THREE.MeshPhongMaterial({ color: 0x94a3b8, specular: 0xffffff, shininess: 110 })
      };

      function createF1Car(team) {
        const root = new THREE.Group();

        // Contact Shadow cleanly at y = 0.022 (below tire bottom 0.025, above lines 0.018)
        const shadow = new THREE.Mesh(CAR_GEOS.shadowGeo, SHARED_MATS.shadow);
        shadow.rotation.x = -Math.PI / 2;
        shadow.position.set(0, 0.022, 0.08);
        root.add(shadow);

        // Glossy Clearcoat F1 Livery Materials (MeshPhong + Reflection CubeMap)
        const bodyMat = new THREE.MeshPhongMaterial({
          color: team.primary, specular: 0xffffff, shininess: 115, envMap: envCubeTex, reflectivity: 0.42
        });
        const secMat = new THREE.MeshPhongMaterial({
          color: team.secondary, specular: 0xffffff, shininess: 100, envMap: envCubeTex, reflectivity: 0.35
        });
        const accentMat = new THREE.MeshPhongMaterial({
          color: team.accent, specular: 0xe2e8f0, shininess: 90, envMap: envCubeTex, reflectivity: 0.30
        });
        const ringMat = new THREE.MeshBasicMaterial({ color: team.tire });

        // Sculpted Aerodynamic Bodywork
        const fuselage = new THREE.Mesh(CAR_GEOS.fuselage, bodyMat);
        const sidepodL = new THREE.Mesh(CAR_GEOS.sidepodL, bodyMat);
        const sidepodR = new THREE.Mesh(CAR_GEOS.sidepodR, bodyMat);
        const sharkFin = new THREE.Mesh(CAR_GEOS.sharkFin, secMat);
        const floor    = new THREE.Mesh(CAR_GEOS.floor, SHARED_MATS.carbon);

        // Sidepod Radiator Intake Recesses
        const intakeL = new THREE.Mesh(CAR_GEOS.airIntake, SHARED_MATS.intakeDark);
        intakeL.scale.set(1.25, 0.75, 0.45);
        intakeL.position.set(-0.56, 0.47, 0.65);
        const intakeR = intakeL.clone();
        intakeR.position.x = 0.56;

        // Roll-Hoop Airbox Intake & T-Cam Pod
        const rollIntake = new THREE.Mesh(CAR_GEOS.airIntake, SHARED_MATS.intakeDark);
        rollIntake.scale.set(0.85, 0.72, 0.5);
        rollIntake.position.set(0, 0.88, -0.12);
        const tCam = new THREE.Mesh(CAR_GEOS.spokeBar, SHARED_MATS.carbon);
        tCam.rotation.z = Math.PI / 2;
        tCam.scale.set(1.6, 0.7, 1.3);
        tCam.position.set(0, 1.01, -0.22);

        // Swept Multi-Element Front Wing + Curved Endplates
        const fw = new THREE.Mesh(CAR_GEOS.frontWing, SHARED_MATS.carbon);
        const fwFlap = new THREE.Mesh(CAR_GEOS.fwFlap, secMat);
        const fwEpL = new THREE.Mesh(CAR_GEOS.fwEndplate, accentMat);
        fwEpL.position.set(-0.97, 0.17, 2.52);
        const fwEpR = fwEpL.clone();
        fwEpR.position.x = 0.94;

        // Driver Helmet, Reflective Visor & Tubular 3D Halo
        const helmet = new THREE.Mesh(CAR_GEOS.helmet, accentMat);
        helmet.position.set(0, 0.71, 0.24);
        const visor = new THREE.Mesh(CAR_GEOS.visor, SHARED_MATS.visor);
        visor.position.set(0, 0.73, 0.24);
        const haloLoop = new THREE.Mesh(CAR_GEOS.haloLoop, SHARED_MATS.carbon);
        const haloPillar = new THREE.Mesh(CAR_GEOS.haloPillar, SHARED_MATS.carbon);

        // Double-Wishbone Carbon Suspension Arms (Front & Rear)
        const suspF1 = new THREE.Mesh(CAR_GEOS.wishbone, SHARED_MATS.carbon);
        suspF1.position.set(-0.52, 0.40, 1.54);
        const suspF2 = suspF1.clone(); suspF2.position.x = 0.52;
        const suspF3 = suspF1.clone(); suspF3.position.set(-0.52, 0.29, 1.48);
        const suspF4 = suspF3.clone(); suspF4.position.x = 0.52;

        const suspR1 = new THREE.Mesh(CAR_GEOS.wishbone, SHARED_MATS.carbon);
        suspR1.position.set(-0.52, 0.42, -1.46);
        const suspR2 = suspR1.clone(); suspR2.position.x = 0.52;
        const suspR3 = suspR1.clone(); suspR3.position.set(-0.52, 0.30, -1.46);
        const suspR4 = suspR3.clone(); suspR4.position.x = 0.52;

        // Sculpted Rear Wing + Swan-Neck Pylon + Animated DRS Flap
        const rwPylon = new THREE.Mesh(CAR_GEOS.rwPylon, SHARED_MATS.carbon);
        rwPylon.position.set(0, 0.72, -2.02);
        const rwEpL = new THREE.Mesh(CAR_GEOS.rwEndplate, bodyMat);
        rwEpL.position.set(-0.62, 0.58, -1.80);
        const rwEpR = rwEpL.clone();
        rwEpR.position.x = 0.59;
        const rwMain = new THREE.Mesh(CAR_GEOS.rwMain, SHARED_MATS.carbon);
        rwMain.position.set(0, 0.89, -2.06);
        rwMain.rotation.x = -0.10;

        const drsPivot = new THREE.Group();
        drsPivot.position.set(0, 1.005, -2.16);
        const drsFlap = new THREE.Mesh(CAR_GEOS.drsFlap, secMat);
        drsFlap.position.set(0, 0, 0.08);
        drsFlap.rotation.x = -0.34;
        drsPivot.add(drsFlap);

        // Central Exhaust Pipe & FIA Rain Light
        const exhaust = new THREE.Mesh(CAR_GEOS.exhaust, SHARED_MATS.exhaust);
        exhaust.position.set(0, 0.40, -2.12);
        const rearLight = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.13, 0.05), SHARED_MATS.rearLight);
        rearLight.position.set(0, 0.33, -2.23);

        root.add(
          fuselage, sidepodL, sidepodR, sharkFin, floor,
          intakeL, intakeR, rollIntake, tCam,
          fw, fwFlap, fwEpL, fwEpR,
          helmet, visor, haloLoop, haloPillar,
          suspF1, suspF2, suspF3, suspF4, suspR1, suspR2, suspR3, suspR4,
          rwPylon, rwEpL, rwEpR, rwMain, drsPivot, exhaust, rearLight
        );

        // 4 Smooth Rounded Slick Tires (Bottom Tangent Strictly at y = 0.025) + Alloy Spokes + Glowing Brake Discs
        const wheels = [];
        const frontPivots = [];
        const brakeDiscMat = new THREE.MeshBasicMaterial({ color: 0x2b1e1a });

        [
          { x: -0.88, y: 0.365, z:  1.56, w: 0.34, front: true },
          { x:  0.88, y: 0.365, z:  1.56, w: 0.34, front: true },
          { x: -0.90, y: 0.385, z: -1.46, w: 0.42, front: false },
          { x:  0.90, y: 0.385, z: -1.46, w: 0.42, front: false }
        ].forEach((cfg) => {
          const pivot = new THREE.Group();
          pivot.position.set(cfg.x, cfg.y, cfg.z);
          const spin = new THREE.Group();

          const tire = new THREE.Mesh(cfg.front ? CAR_GEOS.frontTire : CAR_GEOS.rearTire, SHARED_MATS.tire);
          const rim  = new THREE.Mesh(cfg.front ? CAR_GEOS.frontRim  : CAR_GEOS.rearRim,  SHARED_MATS.rim);
          const ring = new THREE.Mesh(cfg.front ? CAR_GEOS.frontRing : CAR_GEOS.rearRing, ringMat);
          const outerX = cfg.x > 0 ? cfg.w * 0.5 + 0.004 : -cfg.w * 0.5 - 0.004;
          ring.position.x = outerX;

          // Multi-Spoke Alloy Star Insert
          for (let s = 0; s < 3; s++) {
            const spk = new THREE.Mesh(CAR_GEOS.spokeBar, SHARED_MATS.rim);
            spk.position.x = outerX;
            spk.rotation.x = (s * Math.PI) / 3;
            spin.add(spk);
          }

          // Inner Carbon Brake Disc (Glows Orange-Red Under Braking)
          const disc = new THREE.Mesh(cfg.front ? CAR_GEOS.frontDisc : CAR_GEOS.rearDisc, brakeDiscMat);
          disc.position.x = cfg.x > 0 ? -cfg.w * 0.42 : cfg.w * 0.42;

          spin.add(tire, rim, ring);
          pivot.add(spin, disc);
          root.add(pivot);
          wheels.push(spin);
          if (cfg.front) frontPivots.push(pivot);
        });

        return { mesh: root, drsPivot, wheels, frontPivots, brakeDiscMat };
      }

      // Floating 3D Nameplate Sprite for Online Human Opponents
      function createNameplateSprite(code, cssColor) {
        const c = document.createElement('canvas');
        c.width = 160; c.height = 56;
        const ctx = c.getContext('2d');
        ctx.fillStyle = 'rgba(9, 13, 22, 0.88)';
        ctx.strokeStyle = cssColor;
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.roundRect(6, 6, 148, 44, 14);
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = '#22c55e';
        ctx.beginPath();
        ctx.arc(28, 28, 7, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#ffffff';
        ctx.font = '900 24px Orbitron, sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(code, 92, 29);

        const tex = new THREE.CanvasTexture(c);
        const mat = new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false });
        const sprite = new THREE.Sprite(mat);
        sprite.scale.set(2.4, 0.84, 1);
        sprite.position.set(0, 1.75, 0);
        return sprite;
      }

      // =========================================================
      // 7. STATE, PRE-ALLOCATED DOM REFS & UI INITIALIZATION
      // =========================================================
      const isTouchDevice = ('ontouchstart' in window) || (navigator.maxTouchPoints > 0);

      const STATE = {
        phase: 'HANGAR',
        selectedTeam: 0,
        selectedTrack: 0,
        difficulty: 'MEDIUM',
        gfx: 'LOW',
        camMode: 'TCAM',
        totalLaps: 3,
        hangarYaw: 0.65,
        hangarPitch: 0.22,
        isDragging: false,
        lastMouseX: 0,
        lastMouseY: 0,
        raceElapsed: 0,
        lastGear: 0,
        wallScrapeCooldown: 0
      };

      const keys = { gas: false, brake: false, left: false, right: false, ers: false, drsToggle: false };

      let showcaseCar = null;
      let playerCar = null;
      let aiCars = [];
      let allCars = [];
      let sortedStandings = [];
      let lightTimers = [];

      // Online Multiplayer State (WebRTC via PeerJS)
      const MP = {
        active: false,
        role: 'NONE', // 'NONE' | 'HOST' | 'CLIENT'
        peer: null,
        myPeerId: null,
        roomCode: '',
        conns: [],
        players: [],
        fillAi: true,
        myTag: 'YOU',
        lastNetMs: 0
      };

      const dom = {
        hangar: document.getElementById('hangar-ui'),
        hud: document.getElementById('hud-ui'),
        touch: document.getElementById('touch-ui'),
        lights: document.getElementById('lights-overlay'),
        toastWrap: document.getElementById('toast-wrap'),
        toastBox: document.getElementById('toast-box'),
        pauseModal: document.getElementById('pause-modal'),
        resultsModal: document.getElementById('results-modal'),
        btnCam: document.getElementById('btn-cam'),
        btnPause: document.getElementById('btn-pause'),
        btnGfx: document.getElementById('btn-gfx'),
        btnAudio: document.getElementById('btn-audio'),
        diffDesc: document.getElementById('diff-desc'),
        hudTrack: document.getElementById('hud-track-tag'),
        hudDiff: document.getElementById('hud-diff-tag'),
        towerList: document.getElementById('tower-list'),
        hudSpeed: document.getElementById('hud-speed'),
        hudGear: document.getElementById('hud-gear'),
        hudLap: document.getElementById('hud-lap'),
        hudDrs: document.getElementById('hud-drs'),
        hudGapAhead: document.getElementById('hud-gap-ahead'),
        hudLapTime: document.getElementById('hud-laptime'),
        hudBestTime: document.getElementById('hud-besttime'),
        hudErsVal: document.getElementById('hud-ers-val'),
        hudErsBar: document.getElementById('hud-ers-bar'),
        hudGasBar: document.getElementById('hud-gas-bar'),
        hudBrkBar: document.getElementById('hud-brk-bar'),
        ersVignette: document.getElementById('ers-vignette'),
        badgeSlip: document.getElementById('badge-slipstream'),
        badgeWrong: document.getElementById('badge-wrongway'),
        mpModal: document.getElementById('mp-modal'),
        mpTag: document.getElementById('mp-tag'),
        mpFillBtn: document.getElementById('btn-mp-fill'),
        mpConnectPanel: document.getElementById('mp-connect-panel'),
        mpRoomPanel: document.getElementById('mp-room-panel'),
        mpRoomCode: document.getElementById('mp-room-code'),
        mpJoinCode: document.getElementById('mp-join-code'),
        mpRoster: document.getElementById('mp-roster'),
        mpLaunchBtn: document.getElementById('btn-mp-launch'),
        mpStatus: document.getElementById('mp-status')
      };

      // Team Selector Cards
      const teamGrid = document.getElementById('team-grid');
      TEAMS.forEach((t) => {
        const btn = document.createElement('button');
        btn.className = `team-card f1-panel rounded-xl p-2.5 sm:p-3 text-left transition cursor-pointer ${t.id === 0 ? 'team-active' : ''}`;
        btn.innerHTML = `
          <div class="flex items-center justify-between mb-1">
            <span class="text-[10px] font-bold tracking-widest text-slate-400 uppercase">${t.sub}</span>
            <span class="w-3.5 h-3.5 rounded-full border border-white/60" style="background:${t.css}"></span>
          </div>
          <div class="font-display text-xs sm:text-sm font-extrabold text-white">${t.name}</div>
        `;
        btn.addEventListener('click', () => {
          STATE.selectedTeam = t.id;
          document.querySelectorAll('.team-card').forEach(c => c.classList.remove('team-active'));
          btn.classList.add('team-active');
          rebuildShowcaseCar();
          mpSyncProfile();
        });
        teamGrid.appendChild(btn);
      });

      // 15 RPM LEDs
      const rpmLeds = [];
      const rpmWrap = document.getElementById('rpm-leds');
      for (let i = 0; i < 15; i++) {
        const d = document.createElement('div');
        d.className = 'h-2 rounded-sm bg-zinc-800';
        rpmWrap.appendChild(d);
        rpmLeds.push(d);
      }

      // 8 Reusable Timing Tower Rows
      const towerRows = [];
      for (let i = 0; i < 8; i++) {
        const row = document.createElement('div');
        row.className = 'px-2.5 py-1 flex items-center justify-between text-slate-200';
        row.innerHTML = `
          <div class="flex items-center gap-1.5">
            <span class="w-4 text-slate-400 font-display text-[10px]">${i + 1}</span>
            <span class="t-bar w-1 h-3.5 rounded-full"></span>
            <span class="t-code font-display tracking-wider">---</span>
            <span class="t-drs hidden px-1 rounded bg-emerald-500 text-zinc-950 font-display text-[8px] font-black">DRS</span>
          </div>
          <span class="t-gap text-[10px] font-semibold text-slate-400 tabular-nums">---</span>
        `;
        dom.towerList.appendChild(row);
        towerRows.push({
          row,
          bar: row.querySelector('.t-bar'),
          code: row.querySelector('.t-code'),
          drs: row.querySelector('.t-drs'),
          gap: row.querySelector('.t-gap')
        });
      }

      function fmtTime(sec) {
        if (!isFinite(sec) || sec <= 0) return '--:--.--';
        const m = (sec / 60) | 0;
        const s = (sec % 60) | 0;
        const cs = ((sec % 1) * 100) | 0;
        return `${m}:${s < 10 ? '0' : ''}${s}.${cs < 10 ? '0' : ''}${cs}`;
      }

      let toastTimer = null;
      function showToast(msg, tone = 'emerald') {
        dom.toastBox.textContent = msg;
        const map = {
          emerald: 'border-emerald-400/70 text-emerald-300',
          amber: 'border-amber-400/70 text-amber-300',
          red: 'border-red-500/80 text-red-400'
        };
        dom.toastBox.className = `f1-panel px-5 py-2 rounded-full border font-display text-xs sm:text-sm font-extrabold tracking-widest uppercase shadow-xl ${map[tone] || map.emerald}`;
        dom.toastWrap.classList.remove('hidden');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => dom.toastWrap.classList.add('hidden'), 2200);
      }

      // =========================================================
      // 8. HANGAR SHOWCASE & RACE LIFECYCLE
      // =========================================================
      function clearCars() {
        for (let i = 0; i < allCars.length; i++) scene.remove(allCars[i].visual.mesh);
        allCars.length = 0;
        aiCars.length = 0;
        sortedStandings.length = 0;
        playerCar = null;
      }

      function rebuildShowcaseCar() {
        if (showcaseCar) scene.remove(showcaseCar.mesh);
        showcaseCar = createF1Car(TEAMS[STATE.selectedTeam]);
        showcaseCar.mesh.position.set(spX[START_SEG], 0, spZ[START_SEG]);
        showcaseCar.mesh.rotation.y = Math.atan2(spTx[START_SEG], spTz[START_SEG]);
        scene.add(showcaseCar.mesh);
      }

      function setGantryLights(count) {
        for (let i = 0; i < 5; i++) {
          const on = i < count;
          const a = document.getElementById(`l-${i}-a`);
          const b = document.getElementById(`l-${i}-b`);
          if (a) a.classList.toggle('on', on);
          if (b) b.classList.toggle('on', on);
          if (gantryLightMats[i]) {
            gantryLightMats[i].color.setHex(on ? 0xff1e1e : 0x27272a);
          }
        }
      }

      function loadTrack(trackId) {
        const idx = (trackId >= 0 && trackId < TRACKS.length) ? trackId : 0;
        STATE.selectedTrack = idx;
        currentTrack = TRACKS[idx];
        groundMat.color.setHex(currentTrack.groundColor);
        scene.fog.color.setHex(currentTrack.fogColor);
        computeTrackSplineData(currentTrack);
        rebuildAiSpeedProfile(STATE.difficulty);
        buildCircuitGeometry();
        renderStaticMiniMap();
        if (dom.hudTrack) dom.hudTrack.textContent = currentTrack.name;

        document.querySelectorAll('.track-btn').forEach((b) => {
          const active = parseInt(b.dataset.track, 10) === idx;
          b.className = active
            ? 'track-btn px-2.5 py-1.5 rounded-lg font-display text-[11px] font-black tracking-wider uppercase bg-red-600 text-white shadow transition cursor-pointer'
            : 'track-btn px-2.5 py-1.5 rounded-lg font-display text-[11px] font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer';
        });

        if (STATE.phase === 'HANGAR') {
          rebuildShowcaseCar();
        }
      }

      function startRace() {
        if (MP.active && MP.role === 'HOST') {
          mpHostLaunchRace();
          return;
        }
        if (MP.active && MP.role === 'CLIENT') {
          showToast('WAITING FOR HOST TO RESTART...', 'amber');
          return;
        }
        audio.init();
        rebuildAiSpeedProfile(STATE.difficulty);
        if (showcaseCar) { scene.remove(showcaseCar.mesh); showcaseCar = null; }
        clearCars();
        lightTimers.forEach(clearTimeout);
        lightTimers.length = 0;

        dom.hangar.classList.add('hidden');
        dom.pauseModal.classList.add('hidden');
        dom.resultsModal.classList.add('hidden');
        dom.hud.classList.remove('hidden');
        if (isTouchDevice) dom.touch.classList.remove('hidden');
        dom.btnCam.classList.remove('hidden');
        dom.btnPause.classList.remove('hidden');
        dom.hudTrack.textContent = currentTrack.name;
        dom.hudDiff.textContent = STATE.difficulty;

        const diffCfg = DIFFICULTY[STATE.difficulty];
        const gridStepM = 10.5;
        const colLat    = 3.4;

        for (let i = 0; i < AI_ROSTER.length; i++) {
          const cfg = AI_ROSTER[i];
          const team = TEAMS[cfg.teamId];
          const startDist = -(12.0 + i * gridStepM);
          const sInit = sFromTotalDist(startDist);
          const seg = Math.floor((sInit / trackLength) * N) % N;
          const lat = (i % 2 === 0) ? -colLat : colLat;
          const x = spX[seg] + spNx[seg] * lat;
          const z = spZ[seg] + spNz[seg] * lat;
          const heading = Math.atan2(spTx[seg], spTz[seg]);

          const visual = createF1Car(team);
          visual.mesh.position.set(x, 0, z);
          visual.mesh.rotation.y = heading;
          scene.add(visual.mesh);

          const ai = {
            isPlayer: false,
            code: cfg.code,
            team,
            visual,
            x, z, heading,
            speed: 0,
            brakeHeat: 0,
            segIdx: seg,
            s: sInit,
            d: lat,
            totalDist: startDist,
            completedLaps: 0,
            lap: 1,
            lapStart: 0,
            totalTime: 0,
            bestLap: Infinity,
            finished: false,
            finishTime: 0,
            skillVar: cfg.skillVar,
            cornerOffset: cfg.cornerOffset,
            launchDelay: diffCfg.reactMin + Math.random() * (diffCfg.reactMax - diffCfg.reactMin),
            mistakeTimer: 0,
            ers: 100,
            ersActive: false,
            drsReady: false,
            drsOpen: false,
            slipstream: false,
            gapAheadSec: 99,
            collided: false
          };
          aiCars.push(ai);
          allCars.push(ai);
        }

        // Player Car at P8 (totalDist = -85.5m)
        const pTeam = TEAMS[STATE.selectedTeam];
        const pStartDist = -(12.0 + 7 * gridStepM);
        const pS = sFromTotalDist(pStartDist);
        const pSeg = Math.floor((pS / trackLength) * N) % N;
        const pLat = colLat;
        const pX = spX[pSeg] + spNx[pSeg] * pLat;
        const pZ = spZ[pSeg] + spNz[pSeg] * pLat;
        const pHeading = Math.atan2(spTx[pSeg], spTz[pSeg]);

        const pVisual = createF1Car(pTeam);
        pVisual.mesh.position.set(pX, 0, pZ);
        pVisual.mesh.rotation.y = pHeading;
        scene.add(pVisual.mesh);

        playerCar = {
          isPlayer: true,
          code: 'YOU',
          team: pTeam,
          visual: pVisual,
          x: pX, z: pZ, heading: pHeading,
          speed: 0,
          steerAngle: 0,
          brakeHeat: 0,
          offTrack: false,
          onKerb: false,
          segIdx: pSeg,
          s: pS,
          d: pLat,
          totalDist: pStartDist,
          completedLaps: 0,
          lap: 1,
          lapStart: 0,
          totalTime: 0,
          bestLap: Infinity,
          topSpeedKmh: 0,
          finished: false,
          finishTime: 0,
          ers: 100,
          ersActive: false,
          drsReady: false,
          drsOpen: false,
          slipstream: false,
          wrongWay: false,
          gapAheadSec: 99,
          collided: false
        };
        allCars.push(playerCar);
        sortedStandings = allCars.slice();
        updateStandingsAndGaps();

        STATE.phase = 'COUNTDOWN';
        STATE.raceElapsed = 0;
        STATE.lastGear = 0;
        runStartLights();
      }

      // =========================================================
      // 8B. ONLINE MULTIPLAYER (PEERJS WEBRTC PADDOCK & SYNC)
      // =========================================================
      function genRoomCode() {
        const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
        let out = '';
        for (let i = 0; i < 4; i++) out += chars[(Math.random() * chars.length) | 0];
        return out;
      }

      function sanitizeTag(raw) {
        const clean = (raw || '').toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 3);
        return clean || 'YOU';
      }

      function mpSetStatus(msg, tone = 'slate') {
        const tones = {
          slate: 'text-slate-300 border-white/10',
          emerald: 'text-emerald-300 border-emerald-400/40',
          amber: 'text-amber-300 border-amber-400/40',
          red: 'text-red-400 border-red-500/40'
        };
        dom.mpStatus.textContent = msg;
        dom.mpStatus.className = `text-center text-xs font-semibold bg-white/5 rounded-lg px-3 py-2 border ${tones[tone] || tones.slate}`;
      }

      function mpRenderRoster() {
        dom.mpRoster.innerHTML = MP.players.map((p, idx) => {
          const t = TEAMS[p.teamId] || TEAMS[0];
          const youBadge = p.id === MP.myPeerId ? '<span class="px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[9px] font-display">YOU</span>' : '';
          const hostBadge = p.isHost ? '<span class="px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[9px] font-display">HOST</span>' : '';
          return `
            <div class="px-3 py-2 flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="font-display text-slate-400 w-5">P${idx + 1}</span>
                <span class="w-2 h-4 rounded-full" style="background:${t.css}"></span>
                <span class="font-display font-bold text-white">${p.code}</span>
                <span class="text-slate-400 text-[11px]">${t.name}</span>
              </div>
              <div class="flex items-center gap-1">${hostBadge}${youBadge}</div>
            </div>
          `;
        }).join('');
      }

      function mpBroadcast(payload) {
        for (let i = 0; i < MP.conns.length; i++) {
          const conn = MP.conns[i];
          if (conn && conn.open) {
            try { conn.send(payload); } catch (_) {}
          }
        }
      }

      function mpBroadcastLobby() {
        if (MP.role !== 'HOST') return;
        mpRenderRoster();
        mpBroadcast({
          type: 'LOBBY',
          players: MP.players,
          trackId: STATE.selectedTrack,
          difficulty: STATE.difficulty,
          totalLaps: STATE.totalLaps,
          fillAi: MP.fillAi
        });
      }

      function mpSyncProfile() {
        MP.myTag = sanitizeTag(dom.mpTag.value);
        if (MP.role === 'HOST') {
          const me = MP.players.find(p => p.id === MP.myPeerId);
          if (me) { me.code = MP.myTag; me.teamId = STATE.selectedTeam; }
          mpBroadcastLobby();
        } else if (MP.role === 'CLIENT' && MP.conns[0] && MP.conns[0].open) {
          MP.conns[0].send({ type: 'UPDATE_PROFILE', code: MP.myTag, teamId: STATE.selectedTeam });
        }
      }

      function mpDisconnect() {
        MP.conns.forEach(c => { try { c.close(); } catch (_) {} });
        MP.conns = [];
        if (MP.peer) { try { MP.peer.destroy(); } catch (_) {} MP.peer = null; }
        MP.active = false;
        MP.role = 'NONE';
        MP.myPeerId = null;
        MP.roomCode = '';
        MP.players = [];
        dom.mpConnectPanel.classList.remove('hidden');
        dom.mpRoomPanel.classList.add('hidden');
        dom.mpLaunchBtn.classList.add('hidden');
        mpSetStatus('Select your constructor in the hangar, then create or join a room.', 'slate');
      }

      function mpHostRoom() {
        if (typeof Peer === 'undefined') {
          mpSetStatus('Online service unavailable. Check internet connection.', 'red');
          return;
        }
        mpDisconnect();
        MP.myTag = sanitizeTag(dom.mpTag.value);
        MP.roomCode = genRoomCode();
        const peerId = `APEXGP-${MP.roomCode}`;
        mpSetStatus('Creating online paddock...', 'amber');

        try {
          const peer = new Peer(peerId);
          MP.peer = peer;

          peer.on('open', (id) => {
            MP.role = 'HOST';
            MP.active = true;
            MP.myPeerId = id;
            MP.players = [{ id, code: MP.myTag, teamId: STATE.selectedTeam, isHost: true }];
            dom.mpRoomCode.textContent = MP.roomCode;
            dom.mpConnectPanel.classList.add('hidden');
            dom.mpRoomPanel.classList.remove('hidden');
            dom.mpLaunchBtn.classList.remove('hidden');
            mpRenderRoster();
            mpSetStatus(`Room ${MP.roomCode} ready! Share the code with friends.`, 'emerald');
          });

          peer.on('connection', (conn) => {
            if (MP.players.length >= 8) { conn.close(); return; }
            MP.conns.push(conn);

            conn.on('data', (data) => {
              if (!data || !data.type) return;
              if (data.type === 'HELLO') {
                const existing = MP.players.find(p => p.id === conn.peer);
                if (!existing) {
                  MP.players.push({
                    id: conn.peer,
                    code: sanitizeTag(data.code),
                    teamId: (data.teamId >= 0 && data.teamId < TEAMS.length) ? data.teamId : 0,
                    isHost: false
                  });
                }
                mpBroadcastLobby();
                mpSetStatus(`${sanitizeTag(data.code)} joined the paddock!`, 'emerald');
              } else if (data.type === 'UPDATE_PROFILE') {
                const p = MP.players.find(pl => pl.id === conn.peer);
                if (p) {
                  p.code = sanitizeTag(data.code);
                  p.teamId = (data.teamId >= 0 && data.teamId < TEAMS.length) ? data.teamId : 0;
                  mpBroadcastLobby();
                }
              } else if (data.type === 'CLIENT_STATE') {
                const rc = allCars.find(c => c.peerId === conn.peer);
                if (rc) {
                  rc.targetX = data.x;
                  rc.targetZ = data.z;
                  rc.targetHeading = data.heading;
                  rc.targetSpeed = data.speed;
                  rc.drsOpen = !!data.drsOpen;
                  rc.ersActive = !!data.ersActive;
                  rc.brakeHeat = data.brakeHeat || 0;
                  rc.totalDist = data.totalDist;
                  rc.lap = data.lap;
                  if (data.finished && !rc.finished) {
                    rc.finished = true;
                    rc.finishTime = data.finishTime;
                  }
                }
              }
            });

            conn.on('close', () => {
              MP.conns = MP.conns.filter(c => c !== conn);
              MP.players = MP.players.filter(p => p.id !== conn.peer);
              mpBroadcastLobby();
              mpSetStatus('A driver left the paddock.', 'amber');
            });
          });

          peer.on('error', (err) => {
            mpSetStatus(`Network error: ${err.type || 'connection failed'}`, 'red');
          });
        } catch (err) {
          mpSetStatus('Failed to initialize online room.', 'red');
        }
      }

      function mpJoinRoom() {
        if (typeof Peer === 'undefined') {
          mpSetStatus('Online service unavailable. Check internet connection.', 'red');
          return;
        }
        const code = (dom.mpJoinCode.value || '').toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 4);
        if (code.length < 4) {
          mpSetStatus('Enter a valid 4-character Room Code.', 'amber');
          return;
        }
        mpDisconnect();
        MP.myTag = sanitizeTag(dom.mpTag.value);
        MP.roomCode = code;
        mpSetStatus(`Connecting to room ${code}...`, 'amber');

        try {
          const peer = new Peer();
          MP.peer = peer;

          peer.on('open', (id) => {
            MP.myPeerId = id;
            const conn = peer.connect(`APEXGP-${code}`, { reliable: false });
            MP.conns = [conn];

            conn.on('open', () => {
              MP.role = 'CLIENT';
              MP.active = true;
              conn.send({ type: 'HELLO', code: MP.myTag, teamId: STATE.selectedTeam });
              dom.mpRoomCode.textContent = code;
              dom.mpConnectPanel.classList.add('hidden');
              dom.mpRoomPanel.classList.remove('hidden');
              dom.mpLaunchBtn.classList.add('hidden');
              mpSetStatus(`Connected to ${code}! Waiting for Host to launch...`, 'emerald');
            });

            conn.on('data', (data) => {
              if (!data || !data.type) return;
              if (data.type === 'LOBBY') {
                MP.players = data.players || [];
                if (typeof data.trackId === 'number' && data.trackId !== STATE.selectedTrack) {
                  loadTrack(data.trackId);
                }
                STATE.difficulty = data.difficulty || STATE.difficulty;
                STATE.totalLaps = data.totalLaps || STATE.totalLaps;
                MP.fillAi = !!data.fillAi;
                mpRenderRoster();
              } else if (data.type === 'START_RACE') {
                if (typeof data.trackId === 'number' && data.trackId !== STATE.selectedTrack) {
                  loadTrack(data.trackId);
                }
                STATE.difficulty = data.difficulty || STATE.difficulty;
                STATE.totalLaps = data.totalLaps || STATE.totalLaps;
                startOnlineRace(data.grid);
              } else if (data.type === 'LIGHTS') {
                if (STATE.phase === 'COUNTDOWN') {
                  setGantryLights(data.count);
                  audio.beep(440, 0.14, 0.22);
                }
              } else if (data.type === 'GO') {
                if (STATE.phase === 'COUNTDOWN') {
                  setGantryLights(0);
                  audio.beep(880, 0.28, 0.30);
                  STATE.phase = 'RACING';
                  dom.lights.classList.add('hidden');
                  showToast('LIGHTS OUT AND AWAY WE GO!', 'emerald');
                }
              } else if (data.type === 'WORLD' && Array.isArray(data.cars)) {
                for (let i = 0; i < data.cars.length; i++) {
                  const snap = data.cars[i];
                  const car = allCars[snap.slotIdx];
                  if (!car || car.isPlayer) continue;
                  car.targetX = snap.x;
                  car.targetZ = snap.z;
                  car.targetHeading = snap.heading;
                  car.targetSpeed = snap.speed;
                  car.drsOpen = !!snap.drsOpen;
                  car.ersActive = !!snap.ersActive;
                  car.brakeHeat = snap.brakeHeat || 0;
                  car.totalDist = snap.totalDist;
                  car.lap = snap.lap;
                  if (snap.finished && !car.finished) {
                    car.finished = true;
                    car.finishTime = snap.finishTime;
                  }
                }
              }
            });

            conn.on('close', () => {
              mpDisconnect();
              showToast('DISCONNECTED FROM HOST', 'red');
              if (STATE.phase !== 'HANGAR') returnToHangar();
            });
          });

          peer.on('error', (err) => {
            mpSetStatus(`Could not join ${code}: ${err.type || 'room not found'}`, 'red');
          });
        } catch (err) {
          mpSetStatus('Connection failed.', 'red');
        }
      }

      function mpHostLaunchRace() {
        if (MP.role !== 'HOST') return;
        const grid = [];
        let slotIdx = 0;

        // Fill AI slots at the front if AI Fill is enabled
        if (MP.fillAi) {
          const aiNeeded = Math.max(0, 8 - MP.players.length);
          for (let i = 0; i < aiNeeded && i < AI_ROSTER.length; i++) {
            const cfg = AI_ROSTER[i];
            grid.push({
              slotIdx: slotIdx++,
              peerId: null,
              code: cfg.code,
              teamId: cfg.teamId,
              skillVar: cfg.skillVar,
              cornerOffset: cfg.cornerOffset
            });
          }
        }

        // Add all connected human drivers
        for (let i = 0; i < MP.players.length; i++) {
          const p = MP.players[i];
          grid.push({
            slotIdx: slotIdx++,
            peerId: p.id,
            code: p.code,
            teamId: p.teamId,
            skillVar: 0,
            cornerOffset: 0
          });
        }

        mpBroadcast({
          type: 'START_RACE',
          grid,
          trackId: STATE.selectedTrack,
          difficulty: STATE.difficulty,
          totalLaps: STATE.totalLaps
        });
        startOnlineRace(grid);
      }

      function startOnlineRace(grid) {
        audio.init();
        rebuildAiSpeedProfile(STATE.difficulty);
        if (showcaseCar) { scene.remove(showcaseCar.mesh); showcaseCar = null; }
        clearCars();
        lightTimers.forEach(clearTimeout);
        lightTimers.length = 0;

        dom.mpModal.classList.add('hidden');
        dom.hangar.classList.add('hidden');
        dom.pauseModal.classList.add('hidden');
        dom.resultsModal.classList.add('hidden');
        dom.hud.classList.remove('hidden');
        if (isTouchDevice) dom.touch.classList.remove('hidden');
        dom.btnCam.classList.remove('hidden');
        dom.btnPause.classList.remove('hidden');
        dom.hudTrack.textContent = currentTrack.name;
        dom.hudDiff.textContent = `ONLINE • ${MP.roomCode}`;

        const diffCfg = DIFFICULTY[STATE.difficulty] || DIFFICULTY.MEDIUM;
        const gridStepM = 10.5;
        const colLat = 3.4;

        for (let i = 0; i < grid.length; i++) {
          const slot = grid[i];
          const team = TEAMS[slot.teamId] || TEAMS[0];
          const startDist = -(12.0 + i * gridStepM);
          const sInit = sFromTotalDist(startDist);
          const seg = Math.floor((sInit / trackLength) * N) % N;
          const lat = (i % 2 === 0) ? -colLat : colLat;
          const x = spX[seg] + spNx[seg] * lat;
          const z = spZ[seg] + spNz[seg] * lat;
          const heading = Math.atan2(spTx[seg], spTz[seg]);

          const visual = createF1Car(team);
          visual.mesh.position.set(x, 0, z);
          visual.mesh.rotation.y = heading;
          scene.add(visual.mesh);

          const isMe = slot.peerId === MP.myPeerId;
          const isHuman = slot.peerId !== null;
          const isRemote = !isMe && (isHuman || MP.role === 'CLIENT');

          if (isHuman && !isMe) {
            visual.mesh.add(createNameplateSprite(slot.code, team.css));
          }

          const car = {
            slotIdx: i,
            peerId: slot.peerId,
            isPlayer: isMe,
            isHuman,
            isRemote,
            code: slot.code,
            team,
            visual,
            x, z, heading,
            targetX: x, targetZ: z, targetHeading: heading, targetSpeed: 0,
            speed: 0,
            steerAngle: 0,
            brakeHeat: 0,
            offTrack: false,
            onKerb: false,
            segIdx: seg,
            s: sInit,
            d: lat,
            totalDist: startDist,
            completedLaps: 0,
            lap: 1,
            lapStart: 0,
            totalTime: 0,
            bestLap: Infinity,
            topSpeedKmh: 0,
            finished: false,
            finishTime: 0,
            skillVar: slot.skillVar || 0,
            cornerOffset: slot.cornerOffset || 0,
            launchDelay: diffCfg.reactMin + Math.random() * (diffCfg.reactMax - diffCfg.reactMin),
            mistakeTimer: 0,
            ers: 100,
            ersActive: false,
            drsReady: false,
            drsOpen: false,
            slipstream: false,
            wrongWay: false,
            gapAheadSec: 99,
            collided: false
          };

          allCars.push(car);
          if (isMe) playerCar = car;
          else if (!isHuman && MP.role === 'HOST') aiCars.push(car);
        }

        sortedStandings = allCars.slice();
        updateStandingsAndGaps();

        STATE.phase = 'COUNTDOWN';
        STATE.raceElapsed = 0;
        STATE.lastGear = 0;

        dom.lights.classList.remove('hidden');
        setGantryLights(0);

        if (MP.role === 'HOST') {
          for (let i = 1; i <= 5; i++) {
            lightTimers.push(setTimeout(() => {
              if (STATE.phase !== 'COUNTDOWN') return;
              setGantryLights(i);
              audio.beep(440, 0.14, 0.22);
              mpBroadcast({ type: 'LIGHTS', count: i });
            }, i * 650));
          }
          const holdMs = 500 + Math.random() * 750;
          lightTimers.push(setTimeout(() => {
            if (STATE.phase !== 'COUNTDOWN') return;
            setGantryLights(0);
            audio.beep(880, 0.28, 0.30);
            STATE.phase = 'RACING';
            dom.lights.classList.add('hidden');
            showToast('LIGHTS OUT AND AWAY WE GO!', 'emerald');
            mpBroadcast({ type: 'GO' });
          }, 5 * 650 + holdMs));
        }
      }

      function stepRemoteCars(dt) {
        const blend = 1 - Math.exp(-16 * dt);
        for (let i = 0; i < allCars.length; i++) {
          const c = allCars[i];
          if (!c.isRemote) continue;
          if (STATE.phase === 'RACING') {
            c.targetX += Math.sin(c.targetHeading) * c.targetSpeed * dt;
            c.targetZ += Math.cos(c.targetHeading) * c.targetSpeed * dt;
          }
          c.x += (c.targetX - c.x) * blend;
          c.z += (c.targetZ - c.z) * blend;
          let dh = c.targetHeading - c.heading;
          while (dh > Math.PI) dh -= Math.PI * 2;
          while (dh < -Math.PI) dh += Math.PI * 2;
          c.heading += dh * blend;
          c.speed += (c.targetSpeed - c.speed) * blend;
        }
      }

      function mpNetworkTick(now) {
        if (!MP.active || (STATE.phase !== 'RACING' && STATE.phase !== 'COUNTDOWN' && STATE.phase !== 'FINISHED')) return;
        if (now - MP.lastNetMs < 50) return; // 20 Hz sync
        MP.lastNetMs = now;

        if (MP.role === 'HOST') {
          const cars = allCars.map((c, idx) => ({
            slotIdx: idx,
            x: +c.x.toFixed(2),
            z: +c.z.toFixed(2),
            heading: +c.heading.toFixed(3),
            speed: +c.speed.toFixed(2),
            drsOpen: c.drsOpen ? 1 : 0,
            ersActive: c.ersActive ? 1 : 0,
            brakeHeat: +c.brakeHeat.toFixed(2),
            totalDist: +c.totalDist.toFixed(2),
            lap: c.lap,
            finished: c.finished ? 1 : 0,
            finishTime: +c.finishTime.toFixed(3)
          }));
          mpBroadcast({ type: 'WORLD', cars });
        } else if (MP.role === 'CLIENT' && playerCar && MP.conns[0] && MP.conns[0].open) {
          MP.conns[0].send({
            type: 'CLIENT_STATE',
            x: +playerCar.x.toFixed(2),
            z: +playerCar.z.toFixed(2),
            heading: +playerCar.heading.toFixed(3),
            speed: +playerCar.speed.toFixed(2),
            drsOpen: playerCar.drsOpen ? 1 : 0,
            ersActive: playerCar.ersActive ? 1 : 0,
            brakeHeat: +playerCar.brakeHeat.toFixed(2),
            totalDist: +playerCar.totalDist.toFixed(2),
            lap: playerCar.lap,
            finished: playerCar.finished ? 1 : 0,
            finishTime: +playerCar.finishTime.toFixed(3)
          });
        }
      }

      function runStartLights() {
        dom.lights.classList.remove('hidden');
        setGantryLights(0);

        for (let i = 1; i <= 5; i++) {
          lightTimers.push(setTimeout(() => {
            if (STATE.phase !== 'COUNTDOWN') return;
            setGantryLights(i);
            audio.beep(440, 0.14, 0.22);
          }, i * 650));
        }

        const holdMs = 500 + Math.random() * 750;
        lightTimers.push(setTimeout(() => {
          if (STATE.phase !== 'COUNTDOWN') return;
          setGantryLights(0);
          audio.beep(880, 0.28, 0.30);
          STATE.phase = 'RACING';
          dom.lights.classList.add('hidden');
          showToast('LIGHTS OUT AND AWAY WE GO!', 'emerald');
        }, 5 * 650 + holdMs));
      }

      function togglePause() {
        if (STATE.phase === 'RACING') {
          STATE.phase = 'PAUSED';
          audio.silence();
          dom.pauseModal.classList.remove('hidden');
        } else if (STATE.phase === 'PAUSED') {
          STATE.phase = 'RACING';
          dom.pauseModal.classList.add('hidden');
        }
      }

      function returnToHangar() {
        lightTimers.forEach(clearTimeout);
        lightTimers.length = 0;
        audio.silence();
        clearCars();
        STATE.phase = 'HANGAR';
        dom.lights.classList.add('hidden');
        dom.hud.classList.add('hidden');
        dom.touch.classList.add('hidden');
        dom.pauseModal.classList.add('hidden');
        dom.resultsModal.classList.add('hidden');
        dom.btnCam.classList.add('hidden');
        dom.btnPause.classList.add('hidden');
        dom.hangar.classList.remove('hidden');
        rebuildShowcaseCar();
      }

      // =========================================================
      // 9. CRISP ZERO-UNDERSTEER PLAYER PHYSICS, FAST AI & ANTI-CLIP
      // =========================================================
      function sFromTotalDist(totalDist) {
        return (((START_S + totalDist) % trackLength) + trackLength) % trackLength;
      }

      function signedWrapS(delta) {
        if (delta > trackLength * 0.5) return delta - trackLength;
        if (delta < -trackLength * 0.5) return delta + trackLength;
        return delta;
      }

      function updateStandingsAndGaps() {
        sortedStandings.sort((a, b) => {
          if (a.finished && b.finished) return a.finishTime - b.finishTime;
          if (a.finished) return -1;
          if (b.finished) return 1;
          return b.totalDist - a.totalDist;
        });

        for (let i = 0; i < sortedStandings.length; i++) {
          const car = sortedStandings[i];
          if (i === 0) {
            car.gapAheadSec = 99;
          } else {
            const ahead = sortedStandings[i - 1];
            if (car.finished && ahead.finished) {
              car.gapAheadSec = Math.max(0, car.finishTime - ahead.finishTime);
            } else {
              const distGap = Math.max(0, ahead.totalDist - car.totalDist);
              car.gapAheadSec = distGap / Math.max(48, (ahead.speed + car.speed) * 0.5);
            }
          }
        }
      }

      function updateCarSplineAndDist(car, dt, steerAlongWall) {
        const oldS = car.s;
        const post = projectLocal(car.x, car.z, car.segIdx);
        car.segIdx = post.segIdx;
        car.s = post.s;
        car.d = post.d;

        const ds = signedWrapS(car.s - oldS);
        car.totalDist += ds;

        if (Math.abs(car.d) >= WALL_LIMIT) {
          const sign = car.d >= 0 ? 1 : -1;
          car.d = sign * WALL_LIMIT;
          car.x = spX[car.segIdx] + spNx[car.segIdx] * car.d;
          car.z = spZ[car.segIdx] + spNz[car.segIdx] * car.d;
          if (steerAlongWall) {
            // Smooth non-sticky barrier slide
            car.speed *= Math.pow(0.60, dt * 2.5);
            const trackYaw = Math.atan2(spTx[car.segIdx], spTz[car.segIdx]);
            let diff = trackYaw - car.heading;
            while (diff > Math.PI) diff -= Math.PI * 2;
            while (diff < -Math.PI) diff += Math.PI * 2;
            car.heading += diff * Math.min(1, 11 * dt);

            if (car.isPlayer && Math.abs(car.speed) > 12) {
              sparkMesh.position.set(car.x + spNx[car.segIdx] * sign * 1.0, 0.45, car.z + spNz[car.segIdx] * sign * 1.0);
              sparkMesh.rotation.y = car.heading;
              sparkMesh.visible = true;
              sparkTimer = 0.08;
              if (STATE.wallScrapeCooldown <= 0) {
                audio.wallScrape();
                STATE.wallScrapeCooldown = 0.16;
              }
            }
          }
        }
      }

      function stepPlayer(dt) {
        if (!playerCar) return;

        // Clean 5-Red-Lights Hold (no RPM minigame, no jump-start penalties)
        if (STATE.phase === 'COUNTDOWN') {
          const rev = keys.gas ? 0.68 : 0.16;
          audio.update(rev, keys.gas ? 1 : 0, false, 0, 0);
          return;
        }

        if (STATE.phase !== 'RACING') return;

        STATE.raceElapsed += dt;
        playerCar.totalTime += dt;
        if (STATE.wallScrapeCooldown > 0) STATE.wallScrapeCooldown -= dt;

        const fwdX = Math.sin(playerCar.heading);
        const fwdZ = Math.cos(playerCar.heading);
        const dotTan = fwdX * spTx[playerCar.segIdx] + fwdZ * spTz[playerCar.segIdx];
        playerCar.wrongWay = (dotTan < -0.35 && playerCar.speed > 4);

        const absD = Math.abs(playerCar.d);
        playerCar.offTrack = absD > HALF_W + 0.45;
        playerCar.onKerb   = spHasKerb[playerCar.segIdx] === 1 && absD >= HALF_W - 0.35 && absD <= HALF_W + 1.15;

        // Slipstream Tow within 26m behind any car
        playerCar.slipstream = false;
        if (playerCar.speed > 38) {
          for (let i = 0; i < allCars.length; i++) {
            const other = allCars[i];
            if (other === playerCar) continue;
            const dx = other.x - playerCar.x;
            const dz = other.z - playerCar.z;
            const dSq = dx * dx + dz * dz;
            if (dSq > 16 && dSq < 676) {
              const invD = 1 / Math.sqrt(dSq);
              if (fwdX * dx * invD + fwdZ * dz * invD > 0.94) {
                playerCar.slipstream = true;
                break;
              }
            }
          }
        }

        // Authentic F1 DRS (Lap 2+, within 1.0s of car ahead, inside green DRS zones)
        const inDrs = isInDrsZoneSeg(playerCar.segIdx);
        playerCar.drsReady = inDrs && playerCar.lap >= 2 && playerCar.gapAheadSec <= 1.0;

        if (keys.drsToggle) {
          keys.drsToggle = false;
          if (playerCar.drsReady) playerCar.drsOpen = !playerCar.drsOpen;
        }
        if (!inDrs || keys.brake) playerCar.drsOpen = false;

        // ERS Boost (Shift) + MGU-K Braking/Coasting Regen
        if (keys.ers && keys.gas && playerCar.ers > 1) {
          playerCar.ersActive = true;
          playerCar.ers = Math.max(0, playerCar.ers - 22 * dt);
        } else {
          playerCar.ersActive = false;
          const regen = (keys.brake && playerCar.speed > 18) ? 34 : (!keys.gas ? 6.5 : 2.8);
          playerCar.ers = Math.min(100, playerCar.ers + regen * dt);
        }

        // CRISP, PLANTED, ZERO-UNDERSTEER HIGH-DOWNFORCE F1 STEERING
        const steerIn = (keys.left ? 1 : 0) - (keys.right ? 1 : 0);
        playerCar.steerAngle += (steerIn - playerCar.steerAngle) * Math.min(1, 16.0 * dt);

        const speedAbs = Math.abs(playerCar.speed);
        const lowSpeedRamp = Math.min(1, speedAbs / 8.0);
        const dirSign = playerCar.speed >= 0 ? 1 : -1;
        // Direct, predictable yaw response at all speeds — zero washout or speed-dependent nerfs
        playerCar.heading += playerCar.steerAngle * 2.15 * lowSpeedRamp * dirSign * dt;

        // Clean Acceleration, Strong Braking & Mild Fair Grass Drag
        let maxSpeed = BASE_TOP_SPEED;
        if (playerCar.drsOpen) maxSpeed += DRS_SPEED_BONUS;
        if (playerCar.ersActive) maxSpeed += ERS_SPEED_BONUS;
        if (playerCar.slipstream) maxSpeed += SLIP_SPEED_BONUS;
        if (playerCar.offTrack) maxSpeed *= 0.72;

        if (keys.gas) {
          const ersTorque = playerCar.ersActive ? 1.28 : 1.0;
          const accel = BASE_ACCEL * ersTorque * (1 - (playerCar.speed / (maxSpeed * 1.18)) * 0.42);
          playerCar.speed += accel * dt;
        } else {
          playerCar.speed -= (9.5 + playerCar.speed * 0.13) * dt;
        }

        if (keys.brake) {
          if (playerCar.speed > 0.5) {
            playerCar.speed = Math.max(0, playerCar.speed - BASE_BRAKE * dt);
            playerCar.brakeHeat = Math.min(1, playerCar.brakeHeat + 6.5 * dt);
          } else {
            playerCar.speed = Math.max(-16, playerCar.speed - 18 * dt);
          }
        } else {
          playerCar.brakeHeat = Math.max(0, playerCar.brakeHeat - 3.2 * dt);
        }

        if (playerCar.offTrack && playerCar.speed > 14) {
          playerCar.speed -= 10.5 * dt;
        }
        if (playerCar.speed > maxSpeed) {
          playerCar.speed += (maxSpeed - playerCar.speed) * 4.5 * dt;
        }

        // Integrate Position on Y = 0
        playerCar.x += Math.sin(playerCar.heading) * playerCar.speed * dt;
        playerCar.z += Math.cos(playerCar.heading) * playerCar.speed * dt;

        // Re-project to Spline, Accumulate Continuous Unwrapped totalDist & Enforce Barriers
        updateCarSplineAndDist(playerCar, dt, true);

        // Displayed Lap & Non-Decrementing Lap Completion
        playerCar.lap = Math.min(STATE.totalLaps, Math.max(1, Math.floor(playerCar.totalDist / trackLength) + 1));
        if (playerCar.totalDist >= (playerCar.completedLaps + 1) * trackLength) {
          const lapDur = playerCar.totalTime - playerCar.lapStart;
          if (lapDur > 8 && lapDur < playerCar.bestLap) playerCar.bestLap = lapDur;
          playerCar.lapStart = playerCar.totalTime;
          playerCar.completedLaps++;
          playerCar.lap = Math.min(STATE.totalLaps, playerCar.completedLaps + 1);
          if (playerCar.completedLaps >= STATE.totalLaps) {
            playerCar.finished = true;
            playerCar.finishTime = playerCar.totalTime;
            finishRace();
            return;
          } else {
            showToast(playerCar.lap === STATE.totalLaps ? 'FINAL LAP!' : `LAP ${playerCar.lap} / ${STATE.totalLaps}`, 'amber');
          }
        }

        const kmh = Math.abs(playerCar.speed * 3.6);
        if (kmh > playerCar.topSpeedKmh) playerCar.topSpeedKmh = kmh;

        // Gear-shift pops & procedural audio (NO understeer squeal)
        const gear = kmh < 5 ? 0 : Math.min(8, ((kmh / 42) | 0) + 1);
        if (gear !== STATE.lastGear && gear > 0 && STATE.lastGear > 0) {
          audio.shiftPop();
        }
        STATE.lastGear = gear;

        const rpmNorm = kmh < 5 ? 0.14 : Math.min(1, ((kmh % 42) / 42) * 0.68 + (gear / 8) * 0.32);
        const rumble = playerCar.offTrack ? 0.72 : (playerCar.onKerb ? 0.50 : 0);
        audio.update(rpmNorm, keys.gas ? 1 : 0, playerCar.ersActive, rumble, Math.min(1, kmh / 300));
      }

      // Helper: Check if a candidate lateral lane is blocked by any side-by-side car
      function isLaneBlocked(selfCar, candidateD) {
        if (candidateD < -AI_SAFE_D || candidateD > AI_SAFE_D) return true;
        for (let k = 0; k < allCars.length; k++) {
          const other = allCars[k];
          if (other === selfCar) continue;
          const ds = Math.abs(signedWrapS(other.s - selfCar.s));
          if (ds < 6.8 && Math.abs(other.d - candidateD) < 2.45) {
            return true;
          }
        }
        return false;
      }

      function stepAI(dt) {
        if (STATE.phase !== 'RACING') return;
        const cfg = DIFFICULTY[STATE.difficulty] || DIFFICULTY.MEDIUM;

        for (let i = 0; i < aiCars.length; i++) {
          const ai = aiCars[i];
          if (ai.finished) continue;

          if (STATE.raceElapsed < ai.launchDelay) continue;
          ai.totalTime += dt;

          if (cfg.mistakeProb > 0 && ai.mistakeTimer <= 0 && Math.random() < cfg.mistakeProb * dt) {
            ai.mistakeTimer = 0.65;
          }
          if (ai.mistakeTimer > 0) ai.mistakeTimer -= dt;

          // Backwards-Pass Target Speed
          let targetSpeed = aiSafeSpd[ai.segIdx] * (1.0 + ai.skillVar);
          if (ai.mistakeTimer > 0) targetSpeed *= 0.90;

          const curvAbs = Math.abs(spKappa[ai.segIdx]);
          const isStraight = curvAbs < 0.0038;

          // Active Slipstream Drafting (Medium & Difficult)
          ai.slipstream = false;
          if (cfg.drafting && ai.speed > 38) {
            const fx = Math.sin(ai.heading), fz = Math.cos(ai.heading);
            for (let j = 0; j < allCars.length; j++) {
              const other = allCars[j];
              if (other === ai) continue;
              const dx = other.x - ai.x, dz = other.z - ai.z;
              const dSq = dx * dx + dz * dz;
              if (dSq > 16 && dSq < 676) {
                const invD = 1 / Math.sqrt(dSq);
                if (fx * dx * invD + fz * dz * invD > 0.94) {
                  ai.slipstream = true;
                  targetSpeed += SLIP_SPEED_BONUS;
                  break;
                }
              }
            }
          }

          // DRS (Lap 2+, within 1.0s of car ahead, inside green DRS zones)
          const inDrs = isInDrsZoneSeg(ai.segIdx);
          ai.drsOpen = inDrs && ai.lap >= 2 && ai.gapAheadSec <= 1.0 && isStraight;
          if (ai.drsOpen) targetSpeed += DRS_SPEED_BONUS;

          // Tactical ERS Deployment (Straights & Corner Exits)
          const cornerExit = Math.abs(spKappa[(ai.segIdx - 8 + N) % N]) > 0.0055 && curvAbs < 0.004;
          const wantsErs = (inDrs || cornerExit || (STATE.difficulty !== 'EASY' && isStraight)) && ai.ers > 10;
          if (wantsErs) {
            if (!ai.ersActive && Math.random() < cfg.ersRate * dt * 7.5) ai.ersActive = true;
          } else if (curvAbs > 0.0062 || ai.ers <= 2) {
            ai.ersActive = false;
          }

          if (ai.ersActive) {
            ai.ers = Math.max(0, ai.ers - 20 * dt);
            targetSpeed += ERS_SPEED_BONUS;
          } else {
            const braking = targetSpeed < ai.speed - 2;
            ai.ers = Math.min(100, ai.ers + (braking ? 38 : 4.2) * dt);
          }

          // Out-In-Out Optimal Racing Line + Driver Offset
          let desiredD = spOptD[ai.segIdx] * cfg.lineFollow + ai.cornerOffset * (1 - cfg.lineFollow * 0.45);

          // PROACTIVE SPATIAL RADAR & CLEAN LANE-SPLITTING
          let closestAhead = null;
          let closestAheadDs = 999;

          for (let j = 0; j < allCars.length; j++) {
            const other = allCars[j];
            if (other === ai) continue;

            const ds = signedWrapS(other.s - ai.s);
            const dd = other.d - ai.d;
            const absDd = Math.abs(dd);

            if (ds > 0 && ds < 20.0 && absDd < 2.4) {
              if (ds < closestAheadDs) {
                closestAheadDs = ds;
                closestAhead = other;
              }
            }

            // Side-by-Side Racing Room Enforcement (>= 2.55m lateral gap)
            if (Math.abs(ds) < 5.8 && absDd < 2.55) {
              const pushDir = (ai.d >= other.d) ? 1 : -1;
              const safeRoomD = other.d + pushDir * 2.65;
              if (pushDir > 0) desiredD = Math.max(desiredD, safeRoomD);
              else desiredD = Math.min(desiredD, safeRoomD);
            }

            // Aggressive Inside-Line Defense on Difficult
            if (cfg.defend && other.isPlayer && ds < -5.5 && ds > -18.5 && isStraight) {
              const nextCurveSign = spKappa[(ai.segIdx + 24) % N] >= 0 ? 1 : -1;
              desiredD = nextCurveSign * (HALF_W - 3.6);
            }
          }

          // Pick Clearer Overtaking Side or Modulate Speed if Boxed In
          if (closestAhead) {
            const leftCand  = closestAhead.d - 2.95;
            const rightCand = closestAhead.d + 2.95;
            const leftBlocked  = isLaneBlocked(ai, leftCand);
            const rightBlocked = isLaneBlocked(ai, rightCand);

            if (!leftBlocked && !rightBlocked) {
              const leftRoom = leftCand + AI_SAFE_D;
              const rightRoom = AI_SAFE_D - rightCand;
              desiredD = (leftRoom >= rightRoom) ? leftCand : rightCand;
            } else if (!leftBlocked) {
              desiredD = leftCand;
            } else if (!rightBlocked) {
              desiredD = rightCand;
            } else {
              const matchMult = closestAheadDs < 6.0 ? 0.90 : (closestAheadDs < 10.0 ? 0.97 : 1.0);
              targetSpeed = Math.min(targetSpeed, Math.max(12, closestAhead.speed * matchMult));
            }
          }

          desiredD = Math.max(-AI_SAFE_D, Math.min(AI_SAFE_D, desiredD));

          const launchBoost = STATE.raceElapsed < 3.0 ? 1.22 : 1.0;
          const ersTorque = ai.ersActive ? 1.32 : 1.0;
          const accelRate = BASE_ACCEL * cfg.accelMult * launchBoost * ersTorque;
          const brakeRate = BASE_BRAKE * cfg.brakeMult;

          if (targetSpeed > ai.speed) {
            ai.speed = Math.min(targetSpeed, ai.speed + accelRate * dt);
            ai.brakeHeat = Math.max(0, ai.brakeHeat - 3.0 * dt);
          } else {
            const decel = ai.speed - targetSpeed;
            ai.speed = Math.max(targetSpeed, ai.speed - brakeRate * dt);
            if (decel > 3.5) ai.brakeHeat = Math.min(1, ai.brakeHeat + 6.0 * dt);
            else ai.brakeHeat = Math.max(0, ai.brakeHeat - 3.0 * dt);
          }

          // Advance S & Smooth Lateral Steering
          // Advance Continuous Unwrapped totalDist & Derive Spline S
          const dsMove = ai.speed * dt;
          ai.totalDist += dsMove;
          ai.s = sFromTotalDist(ai.totalDist);
          ai.segIdx = Math.floor((ai.s / trackLength) * N) % N;

          // Displayed Lap & Non-Decrementing Lap Completion
          ai.lap = Math.min(STATE.totalLaps, Math.max(1, Math.floor(ai.totalDist / trackLength) + 1));
          if (ai.totalDist >= (ai.completedLaps + 1) * trackLength) {
            const lapDur = ai.totalTime - ai.lapStart;
            if (lapDur > 8 && lapDur < ai.bestLap) ai.bestLap = lapDur;
            ai.lapStart = ai.totalTime;
            ai.completedLaps++;
            ai.lap = Math.min(STATE.totalLaps, ai.completedLaps + 1);
            if (ai.completedLaps >= STATE.totalLaps) {
              ai.finished = true;
              ai.finishTime = ai.totalTime;
            }
          }

          const prevD = ai.d;
          ai.d += (desiredD - ai.d) * Math.min(1, (5.2 + cfg.gripMult * 2.6) * dt);
          ai.d = Math.max(-WALL_LIMIT, Math.min(WALL_LIMIT, ai.d));
          const latVel = (ai.d - prevD) / Math.max(0.001, dt);

          // Interpolated World Coordinates
          const nextSeg = (ai.segIdx + 1) % N;
          const frac = (ai.s - spS[ai.segIdx]) / segLen;
          const f = frac < 0 ? 0 : (frac > 1 ? 1 : frac);
          const bx = spX[ai.segIdx] + (spX[nextSeg] - spX[ai.segIdx]) * f;
          const bz = spZ[ai.segIdx] + (spZ[nextSeg] - spZ[ai.segIdx]) * f;
          const nx = spNx[ai.segIdx] + (spNx[nextSeg] - spNx[ai.segIdx]) * f;
          const nz = spNz[ai.segIdx] + (spNz[nextSeg] - spNz[ai.segIdx]) * f;
          const tx = spTx[ai.segIdx] + (spTx[nextSeg] - spTx[ai.segIdx]) * f;
          const tz = spTz[ai.segIdx] + (spTz[nextSeg] - spTz[ai.segIdx]) * f;

          ai.x = bx + nx * ai.d;
          ai.z = bz + nz * ai.d;
          ai.heading = Math.atan2(tx, tz) - Math.atan2(latVel, Math.max(14, ai.speed)) * 0.42;
        }
      }

      // =========================================================
      // 4-PASS MULTI-CIRCLE CAPSULE COLLISION SOLVER (ZERO ALLOC)
      // =========================================================
      const _sinH = new Float32Array(8);
      const _cosH = new Float32Array(8);
      const _pairHit = new Uint8Array(64);

      function resolveAllCollisions(dt) {
        const count = allCars.length;
        if (count < 2) return;

        for (let i = 0; i < count; i++) {
          allCars[i].collided = false;
          _sinH[i] = Math.sin(allCars[i].heading);
          _cosH[i] = Math.cos(allCars[i].heading);
        }
        _pairHit.fill(0);

        for (let pass = 0; pass < 4; pass++) {
          for (let i = 0; i < count; i++) {
            const a = allCars[i];
            const sA = _sinH[i], cA = _cosH[i];

            for (let j = i + 1; j < count; j++) {
              const b = allCars[j];
              const bdx = a.x - b.x;
              const bdz = a.z - b.z;
              if (bdx * bdx + bdz * bdz > 42.25) continue;

              const sB = _sinH[j], cB = _cosH[j];

              for (let ca = 0; ca < 3; ca++) {
                const offA = CAPSULE_OFFSETS[ca];
                const ax = a.x + sA * offA;
                const az = a.z + cA * offA;

                for (let cb = 0; cb < 3; cb++) {
                  const offB = CAPSULE_OFFSETS[cb];
                  const bx = b.x + sB * offB;
                  const bz = b.z + cB * offB;

                  const dx = ax - bx;
                  const dz = az - bz;
                  const dSq = dx * dx + dz * dz;

                  if (dSq < MIN_CIRCLE_DSQ) {
                    let nx, nz, dist;
                    if (dSq > 1e-6) {
                      dist = Math.sqrt(dSq);
                      nx = dx / dist;
                      nz = dz / dist;
                    } else {
                      dist = 0;
                      nx = spNx[a.segIdx];
                      nz = spNz[a.segIdx];
                    }

                    const push = (MIN_CIRCLE_DIST - dist) * 0.505;
                    a.x += nx * push;
                    a.z += nz * push;
                    b.x -= nx * push;
                    b.z -= nz * push;

                    a.collided = true;
                    b.collided = true;

                    const pairIdx = i * 8 + j;
                    if (!_pairHit[pairIdx]) {
                      _pairHit[pairIdx] = 1;
                      const avgSpd = (a.speed + b.speed) * 0.5;
                      a.speed = (a.speed + (avgSpd - a.speed) * 0.16) * 0.98;
                      b.speed = (b.speed + (avgSpd - b.speed) * 0.16) * 0.98;
                    }
                  }
                }
              }
            }
          }
        }

        // Re-project spline (s, d), update continuous totalDist, and enforce barrier clamp for shifted cars
        for (let i = 0; i < count; i++) {
          const car = allCars[i];
          if (car.collided) {
            updateCarSplineAndDist(car, dt, car.isPlayer);
          }
        }
      }

      function syncCarVisuals(dt) {
        if (sparkTimer > 0) {
          sparkTimer -= dt;
          if (sparkTimer <= 0) sparkMesh.visible = false;
        }
        for (let i = 0; i < allCars.length; i++) {
          const c = allCars[i];
          c.visual.mesh.position.set(c.x, 0, c.z);
          c.visual.mesh.rotation.y = c.heading;

          const spin = (c.speed / 0.35) * dt;
          for (let w = 0; w < 4; w++) c.visual.wheels[w].rotation.x += spin;

          if (c.isPlayer) {
            c.visual.frontPivots[0].rotation.y = c.steerAngle * 0.36;
            c.visual.frontPivots[1].rotation.y = c.steerAngle * 0.36;
          }

          // Animated DRS Rear Wing Flap
          const drsT = c.drsOpen ? 0.56 : 0;
          c.visual.drsPivot.rotation.x += (drsT - c.visual.drsPivot.rotation.x) * Math.min(1, 14 * dt);

          // Glowing Carbon Brake Discs (dark charcoal -> bright orange-red)
          const h = c.brakeHeat || 0;
          c.visual.brakeDiscMat.color.setRGB(
            0.17 + h * 0.83,
            0.12 + h * 0.24,
            0.10 - h * 0.08
          );
        }
      }

      // =========================================================
      // 10. EXPONENTIALLY-DAMPED CAMERA (T-CAM / CHASE / NOSE)
      // =========================================================
      const _camTarget = new THREE.Vector3();
      const _camLook   = new THREE.Vector3();

      function updateCamera(dt) {
        if (STATE.phase === 'HANGAR' && showcaseCar) {
          if (!STATE.isDragging) STATE.hangarYaw += dt * 0.32;
          const base = showcaseCar.mesh.position;
          const dist = 6.2;
          camera.position.set(
            base.x + Math.sin(STATE.hangarYaw) * dist,
            1.6 + STATE.hangarPitch * 3.0,
            base.z + Math.cos(STATE.hangarYaw) * dist
          );
          camera.lookAt(base.x, 0.55, base.z);
          return;
        }

        if (!playerCar) return;
        const sinH = Math.sin(playerCar.heading);
        const cosH = Math.cos(playerCar.heading);

        const shake = (playerCar.offTrack ? 0.035 : (playerCar.onKerb ? 0.02 : 0)) * Math.min(1, playerCar.speed / 30);
        const jx = shake > 0 ? (Math.random() - 0.5) * shake : 0;
        const jy = shake > 0 ? (Math.random() - 0.5) * shake : 0;

        if (STATE.camMode === 'TCAM') {
          _camTarget.set(playerCar.x - sinH * 1.15 + jx, 1.50 + jy, playerCar.z - cosH * 1.15);
          _camLook.set(playerCar.x + sinH * 30, 0.72, playerCar.z + cosH * 30);
          camera.position.lerp(_camTarget, 1 - Math.exp(-28 * dt));
        } else if (STATE.camMode === 'NOSE') {
          _camTarget.set(playerCar.x + sinH * 1.80 + jx, 0.64 + jy, playerCar.z + cosH * 1.80);
          _camLook.set(playerCar.x + sinH * 36, 0.48, playerCar.z + cosH * 36);
          camera.position.copy(_camTarget);
        } else {
          _camTarget.set(playerCar.x - sinH * 7.4 + jx, 3.05 + jy, playerCar.z - cosH * 7.4);
          _camLook.set(playerCar.x + sinH * 15, 0.85, playerCar.z + cosH * 15);
          camera.position.lerp(_camTarget, 1 - Math.exp(-11 * dt));
        }

        const targetFov = 62 + Math.min(14, (playerCar.speed / BASE_TOP_SPEED) * 10) + (playerCar.ersActive ? 4 : 0);
        camera.fov += (targetFov - camera.fov) * (1 - Math.exp(-7 * dt));
        camera.updateProjectionMatrix();
        camera.lookAt(_camLook);
      }

      // =========================================================
      // 11. THROTTLED HUD UPDATES (~8Hz DOM) & PER-FRAME RADAR
      // =========================================================
      let lastHudDomMs = 0;

      function updateHUD(now) {
        if (!playerCar) return;

        const kmh = Math.round(Math.abs(playerCar.speed * 3.6));
        const gear = kmh < 5 ? 'N' : Math.min(8, ((kmh / 42) | 0) + 1);
        const rpmNorm = STATE.phase === 'COUNTDOWN'
          ? (keys.gas ? 0.68 : 0.16)
          : (kmh < 5 ? 0.14 : Math.min(1, ((kmh % 42) / 42) * 0.72 + (gear / 8) * 0.28));

        const lit = Math.round(rpmNorm * 15);
        for (let i = 0; i < 15; i++) {
          rpmLeds[i].style.background = i < lit ? (i < 5 ? '#22c55e' : (i < 10 ? '#ef4444' : '#38bdf8')) : '#27272a';
        }

        dom.hudSpeed.textContent = kmh;
        dom.hudGear.textContent = gear;
        dom.hudErsBar.style.width = `${playerCar.ers}%`;
        dom.hudGasBar.style.width = keys.gas ? '100%' : '0%';
        dom.hudBrkBar.style.width = keys.brake ? '100%' : '0%';
        dom.ersVignette.style.opacity = playerCar.ersActive ? '1' : '0';

        // Blit Cached Mini-Map + Draw Crisp Car Dots
        mmCtx.clearRect(0, 0, 160, 160);
        mmCtx.drawImage(mmStatic, 0, 0);

        for (let i = 0; i < allCars.length; i++) {
          const c = allCars[i];
          if (c.isPlayer) continue;
          const cx = toMapX(c.x);
          const cy = toMapY(c.z);
          mmCtx.fillStyle = c.team.css;
          mmCtx.beginPath();
          mmCtx.arc(cx, cy, c.isHuman ? 4.0 : 3.4, 0, Math.PI * 2);
          mmCtx.fill();
          if (c.isHuman) {
            mmCtx.strokeStyle = '#22c55e';
            mmCtx.lineWidth = 1.8;
            mmCtx.stroke();
          }
        }
        const px = toMapX(playerCar.x);
        const py = toMapY(playerCar.z);
        mmCtx.fillStyle = '#ffffff';
        mmCtx.strokeStyle = '#ef4444';
        mmCtx.lineWidth = 2.2;
        mmCtx.beginPath();
        mmCtx.arc(px, py, 4.6, 0, Math.PI * 2);
        mmCtx.fill();
        mmCtx.stroke();

        // Throttled DOM Updates (~8 Hz)
        if (now - lastHudDomMs < 125) return;
        lastHudDomMs = now;

        dom.hudLap.textContent = `LAP ${playerCar.lap}/${STATE.totalLaps}`;
        dom.hudLapTime.textContent = fmtTime(playerCar.totalTime - playerCar.lapStart);
        dom.hudBestTime.textContent = fmtTime(playerCar.bestLap);
        dom.hudErsVal.textContent = `${Math.round(playerCar.ers)}%`;
        const isLeader = sortedStandings[0] === playerCar;
        dom.hudGapAhead.textContent = isLeader ? 'P1 LEADER' : `AHEAD -${playerCar.gapAheadSec.toFixed(2)}s`;
        dom.badgeSlip.classList.toggle('hidden', !playerCar.slipstream);
        dom.badgeWrong.classList.toggle('hidden', !playerCar.wrongWay);

        if (playerCar.drsOpen) {
          dom.hudDrs.textContent = 'DRS ACTIVE';
          dom.hudDrs.className = 'px-2 py-0.5 rounded bg-emerald-500 border border-emerald-300 text-zinc-950 font-display text-[10px] font-black tracking-wider';
        } else if (playerCar.drsReady) {
          dom.hudDrs.textContent = 'DRS READY [SPACE/E]';
          dom.hudDrs.className = 'px-2 py-0.5 rounded bg-emerald-500/20 border border-emerald-400 text-emerald-300 font-display text-[10px] font-black tracking-wider animate-pulse';
        } else {
          dom.hudDrs.textContent = 'DRS CLOSED';
          dom.hudDrs.className = 'px-2 py-0.5 rounded bg-zinc-900 border border-zinc-700 text-zinc-500 font-display text-[10px] font-black tracking-wider';
        }

        const leader = sortedStandings[0];
        for (let i = 0; i < towerRows.length; i++) {
          const r = towerRows[i];
          if (i >= sortedStandings.length) {
            r.row.classList.add('hidden');
            continue;
          }
          const c = sortedStandings[i];
          r.row.className = `px-2.5 py-1 flex items-center justify-between ${c.isPlayer ? 'bg-red-600/25 text-white' : 'text-slate-200'}`;
          r.bar.style.background = c.team.css;
          r.code.textContent = c.code;
          r.drs.classList.toggle('hidden', !c.drsOpen);
          if (i === 0) {
            r.gap.textContent = 'LEADER';
          } else if (c.finished && leader.finished) {
            r.gap.textContent = `+${Math.max(0, c.finishTime - leader.finishTime).toFixed(1)}s`;
          } else {
            const gapSec = Math.max(0, (leader.totalDist - c.totalDist) / Math.max(48, (leader.speed + c.speed) * 0.5));
            r.gap.textContent = `+${gapSec.toFixed(1)}s`;
          }
        }
      }

      function finishRace() {
        STATE.phase = 'FINISHED';
        audio.silence();
        updateStandingsAndGaps();

        const pos = sortedStandings.findIndex(c => c.isPlayer) + 1;
        document.getElementById('res-headline').textContent = pos === 1 ? 'P1 // GRAND PRIX WINNER!' : `P${pos} // CHECKERED FLAG`;
        document.getElementById('res-trophy').textContent = pos === 1 ? '🏆' : (pos <= 3 ? '🍾' : '🏁');
        document.getElementById('res-total').textContent = fmtTime(playerCar.finishTime);
        document.getElementById('res-best').textContent = fmtTime(playerCar.bestLap);
        document.getElementById('res-vmax').textContent = `${Math.round(playerCar.topSpeedKmh)} KM/H`;

        const leader = sortedStandings[0];
        document.getElementById('res-table').innerHTML = sortedStandings.map((c, idx) => {
          const timeStr = c.finished
            ? fmtTime(c.finishTime)
            : `+${(Math.max(0, leader.totalDist - c.totalDist) / Math.max(48, (leader.speed + c.speed) * 0.5)).toFixed(2)}s`;
          return `
            <div class="px-3 py-2 flex items-center justify-between ${c.isPlayer ? 'bg-red-600/25 font-bold text-white' : 'text-slate-300'}">
              <div class="flex items-center gap-2.5">
                <span class="font-display w-5 text-slate-400">P${idx + 1}</span>
                <span class="w-1.5 h-4 rounded-full" style="background:${c.team.css}"></span>
                <span class="font-display">${c.code}</span>
                <span class="text-xs text-slate-400 hidden sm:inline">${c.team.name}</span>
              </div>
              <span class="font-display tabular-nums">${timeStr}</span>
            </div>
          `;
        }).join('');

        dom.resultsModal.classList.remove('hidden');
      }

      // =========================================================
      // 12. CONTROLS, GFX TOGGLE & EVENT LISTENERS
      // =========================================================
      function cycleCamera() {
        const order = ['TCAM', 'CHASE', 'NOSE'];
        STATE.camMode = order[(order.indexOf(STATE.camMode) + 1) % order.length];
        dom.btnCam.textContent = `🎥 ${STATE.camMode}`;
      }

      function toggleGfx() {
        STATE.gfx = STATE.gfx === 'LOW' ? 'MED' : 'LOW';
        const isMed = STATE.gfx === 'MED';
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, isMed ? 1.35 : 1.0));
        renderer.setSize(window.innerWidth, window.innerHeight);
        camera.far = isMed ? 1050 : 900;
        camera.updateProjectionMatrix();
        scene.fog.near = isMed ? 280 : 220;
        scene.fog.far = isMed ? 920 : 680;
        detailSceneryGroup.visible = isMed;
        dom.btnGfx.textContent = `⚡ GFX: ${STATE.gfx}`;
      }

      function toggleAudioBtn() {
        audio.init();
        dom.btnAudio.textContent = audio.toggleMute() ? '🔇 MUTED' : '🔊 AUDIO';
      }

      window.addEventListener('keydown', (e) => {
        const k = e.code;
        if (k === 'KeyW' || k === 'ArrowUp') keys.gas = true;
        if (k === 'KeyS' || k === 'ArrowDown') keys.brake = true;
        if (k === 'KeyA' || k === 'ArrowLeft') keys.left = true;
        if (k === 'KeyD' || k === 'ArrowRight') keys.right = true;
        if (k === 'ShiftLeft' || k === 'ShiftRight') keys.ers = true;
        if (k === 'KeyE' || k === 'Space') {
          if (STATE.phase === 'RACING' || STATE.phase === 'COUNTDOWN') e.preventDefault();
          keys.drsToggle = true;
        }
        if (k === 'KeyC' && STATE.phase !== 'HANGAR') cycleCamera();
        if (k === 'KeyP' || k === 'Escape') togglePause();
        if (k === 'KeyR' && (STATE.phase === 'RACING' || STATE.phase === 'PAUSED' || STATE.phase === 'FINISHED')) startRace();
        if (k === 'KeyM') toggleAudioBtn();
      });

      window.addEventListener('keyup', (e) => {
        const k = e.code;
        if (k === 'KeyW' || k === 'ArrowUp') keys.gas = false;
        if (k === 'KeyS' || k === 'ArrowDown') keys.brake = false;
        if (k === 'KeyA' || k === 'ArrowLeft') keys.left = false;
        if (k === 'KeyD' || k === 'ArrowRight') keys.right = false;
        if (k === 'ShiftLeft' || k === 'ShiftRight') keys.ers = false;
      });

      // Touch Controls
      function bindHold(id, prop) {
        const el = document.getElementById(id);
        const on = (e) => { e.preventDefault(); keys[prop] = true; };
        const off = (e) => { e.preventDefault(); keys[prop] = false; };
        el.addEventListener('touchstart', on, { passive: false });
        el.addEventListener('touchend', off, { passive: false });
        el.addEventListener('mousedown', on);
        el.addEventListener('mouseup', off);
        el.addEventListener('mouseleave', off);
      }
      bindHold('t-left', 'left');
      bindHold('t-right', 'right');
      bindHold('t-gas', 'gas');
      bindHold('t-brk', 'brake');
      bindHold('t-ers', 'ers');
      document.getElementById('t-drs').addEventListener('click', () => { keys.drsToggle = true; });

      // Hangar Orbit Drag
      canvas.addEventListener('mousedown', (e) => {
        STATE.isDragging = true; STATE.lastMouseX = e.clientX; STATE.lastMouseY = e.clientY;
      });
      window.addEventListener('mouseup', () => { STATE.isDragging = false; });
      window.addEventListener('mousemove', (e) => {
        if (!STATE.isDragging || STATE.phase !== 'HANGAR') return;
        STATE.hangarYaw -= (e.clientX - STATE.lastMouseX) * 0.008;
        STATE.hangarPitch = Math.max(0.05, Math.min(0.65, STATE.hangarPitch + (e.clientY - STATE.lastMouseY) * 0.004));
        STATE.lastMouseX = e.clientX;
        STATE.lastMouseY = e.clientY;
      });

      // Difficulty Selector
      document.querySelectorAll('.diff-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          STATE.difficulty = btn.dataset.diff;
          document.querySelectorAll('.diff-btn').forEach(b => {
            b.className = 'diff-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-bold tracking-wider uppercase text-slate-300 hover:text-white transition cursor-pointer';
          });
          const styles = {
            EASY: 'bg-emerald-500 text-zinc-950 font-black',
            MEDIUM: 'bg-sky-400 text-zinc-950 font-black',
            DIFFICULT: 'bg-amber-500 text-zinc-950 font-black'
          };
          btn.className = `diff-btn px-2.5 py-1.5 rounded-lg font-display text-xs tracking-wider uppercase shadow transition cursor-pointer ${styles[STATE.difficulty]}`;
          const cfg = DIFFICULTY[STATE.difficulty];
          dom.diffDesc.textContent = cfg.desc;
          dom.diffDesc.className = `f1-panel px-3 py-1 rounded-lg text-[11px] font-semibold tracking-wide ${cfg.badgeClass}`;
        });
      });

      // Race Distance Selector (3 / 5 Laps)
      document.querySelectorAll('.lap-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          STATE.totalLaps = parseInt(btn.dataset.laps, 10);
          document.querySelectorAll('.lap-btn').forEach(b => {
            b.className = 'lap-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-bold text-slate-300 hover:text-white transition cursor-pointer';
          });
          btn.className = 'lap-btn px-2.5 py-1.5 rounded-lg font-display text-xs font-black bg-red-600 text-white transition cursor-pointer';
          mpBroadcastLobby();
        });
      });

      // 4-Circuit Map Selector
      document.querySelectorAll('.track-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          loadTrack(parseInt(btn.dataset.track, 10));
          mpBroadcastLobby();
        });
      });

      // Buttons
      document.getElementById('btn-start').addEventListener('click', startRace);
      document.getElementById('btn-restart').addEventListener('click', startRace);
      document.getElementById('btn-menu').addEventListener('click', returnToHangar);
      document.getElementById('btn-pause').addEventListener('click', togglePause);
      document.getElementById('btn-resume').addEventListener('click', togglePause);
      document.getElementById('btn-pause-restart').addEventListener('click', startRace);
      document.getElementById('btn-pause-menu').addEventListener('click', returnToHangar);
      dom.btnCam.addEventListener('click', cycleCamera);
      dom.btnGfx.addEventListener('click', toggleGfx);
      dom.btnAudio.addEventListener('click', toggleAudioBtn);

      // Online Multiplayer Paddock Buttons
      document.getElementById('btn-mp-open').addEventListener('click', () => {
        dom.mpModal.classList.remove('hidden');
      });
      document.getElementById('btn-mp-close').addEventListener('click', () => {
        dom.mpModal.classList.add('hidden');
      });
      document.getElementById('btn-mp-host').addEventListener('click', mpHostRoom);
      document.getElementById('btn-mp-join').addEventListener('click', mpJoinRoom);
      document.getElementById('btn-mp-launch').addEventListener('click', mpHostLaunchRace);
      document.getElementById('btn-mp-leave').addEventListener('click', mpDisconnect);
      dom.mpTag.addEventListener('input', mpSyncProfile);
      dom.mpFillBtn.addEventListener('click', () => {
        MP.fillAi = !MP.fillAi;
        dom.mpFillBtn.textContent = MP.fillAi ? '8 CARS (WITH AI)' : 'PVP ONLY (NO AI)';
        mpBroadcastLobby();
      });
      document.getElementById('btn-mp-copy').addEventListener('click', () => {
        if (!MP.roomCode) return;
        const ta = document.createElement('textarea');
        ta.value = MP.roomCode;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); mpSetStatus(`Copied Room Code: ${MP.roomCode}`, 'emerald'); }
        catch (_) { mpSetStatus(`Room Code: ${MP.roomCode}`, 'emerald'); }
        document.body.removeChild(ta);
      });

      window.addEventListener('resize', () => {
        const cap = STATE.gfx === 'MED' ? 1.35 : 1.0;
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, cap));
        renderer.setSize(window.innerWidth, window.innerHeight);
      });

      // =========================================================
      // 13. FIXED-SUBSTEP ZERO-ALLOCATION ANIMATION LOOP
      // =========================================================
      let lastTime = 0;

      function animate(now) {
        requestAnimationFrame(animate);
        const rawDt = (now - lastTime) / 1000;
        lastTime = now;
        const frameDt = Math.min(Math.max(rawDt, 0.001), 0.05);

        if (STATE.phase === 'COUNTDOWN' || STATE.phase === 'RACING') {
          const subSteps = frameDt > 0.02 ? 2 : 1;
          const subDt = frameDt / subSteps;
          for (let s = 0; s < subSteps; s++) {
            stepPlayer(subDt);
            stepAI(subDt);
            if (MP.active) stepRemoteCars(subDt);
            if (STATE.phase === 'RACING') {
              resolveAllCollisions(subDt);
            }
            syncCarVisuals(subDt);
          }
          mpNetworkTick(now);
          updateStandingsAndGaps();
          updateHUD(now);
        }

        if (STATE.phase !== 'PAUSED') {
          updateCamera(frameDt);
        }
        renderer.render(scene, camera);
      }

      let booted = false;
      function bootGame() {
        if (booted) return;
        booted = true;
        loadTrack(0);
        lastTime = performance.now();
        requestAnimationFrame(animate);
      }

      if (document.readyState === 'complete') {
        bootGame();
      } else {
        window.addEventListener('load', bootGame);
      }
    })();
  </script>
</body>
</html>