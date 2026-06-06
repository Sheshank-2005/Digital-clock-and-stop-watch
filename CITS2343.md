<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Digital Clock & Stopwatch</title>
  <link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --bg: #0a0a0f;
      --panel: #0f0f1a;
      --border: #1a1a30;
      --neon: #00ffe7;
      --neon2: #ff00c8;
      --neon3: #ffe100;
      --glow: rgba(0,255,231,0.18);
      --glow2: rgba(255,0,200,0.13);
      --text: #e0f7f4;
      --muted: #4a6a66;
      --digit-bg: #080814;
      --segment-off: #0e1a18;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--bg);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-family: 'Share Tech Mono', monospace;
      color: var(--text);
      overflow: hidden;
      position: relative;
    }

    /* Animated grid background */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(0,255,231,0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0,255,231,0.04) 1px, transparent 1px);
      background-size: 44px 44px;
      pointer-events: none;
      z-index: 0;
    }

    /* Radial vignette */
    body::after {
      content: '';
      position: fixed;
      inset: 0;
      background: radial-gradient(ellipse at center, transparent 40%, #0a0a0f 100%);
      pointer-events: none;
      z-index: 1;
    }

    .wrapper {
      position: relative;
      z-index: 2;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 36px;
      width: 100%;
      max-width: 600px;
      padding: 24px 16px;
    }

    h1 {
      font-family: 'Orbitron', sans-serif;
      font-weight: 900;
      font-size: clamp(1rem, 4vw, 1.4rem);
      letter-spacing: 0.32em;
      text-transform: uppercase;
      color: var(--neon);
      text-shadow: 0 0 16px var(--neon), 0 0 40px rgba(0,255,231,0.4);
      margin-bottom: -10px;
    }

    /* ─── PANEL ─── */
    .panel {
      background: var(--panel);
      border: 1.5px solid var(--border);
      border-radius: 18px;
      padding: 32px 36px 28px;
      width: 100%;
      position: relative;
      box-shadow:
        0 0 0 1px rgba(0,255,231,0.07),
        0 8px 48px rgba(0,0,0,0.7),
        inset 0 1px 0 rgba(255,255,255,0.04);
    }

    .panel-label {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.62rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 20px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .panel-label::before {
      content: '';
      display: block;
      width: 22px; height: 1.5px;
      background: var(--muted);
      opacity: 0.5;
    }

    /* ─── CLOCK DISPLAY ─── */
    .clock-display {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
    }

    .digit-group {
      display: flex;
      gap: 4px;
    }

    .digit {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(2.6rem, 10vw, 4.2rem);
      font-weight: 700;
      color: var(--neon);
      text-shadow: 0 0 14px var(--neon), 0 0 34px rgba(0,255,231,0.5);
      background: var(--digit-bg);
      border: 1px solid rgba(0,255,231,0.12);
      border-radius: 8px;
      width: clamp(48px, 11vw, 74px);
      text-align: center;
      padding: 6px 0 4px;
      position: relative;
      letter-spacing: -0.02em;
      transition: text-shadow 0.1s;
    }

    .colon {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(2rem, 8vw, 3.4rem);
      font-weight: 900;
      color: var(--neon);
      text-shadow: 0 0 14px var(--neon);
      align-self: center;
      padding: 0 2px;
      animation: blink 1s step-end infinite;
      margin-bottom: 6px;
    }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.15; }
    }

    .ampm {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.88rem;
      font-weight: 700;
      color: var(--neon2);
      text-shadow: 0 0 10px var(--neon2);
      align-self: flex-start;
      margin-top: 14px;
      margin-left: 8px;
      letter-spacing: 0.08em;
    }

    .clock-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 18px;
    }

    .date-str {
      font-size: 0.75rem;
      color: var(--muted);
      letter-spacing: 0.12em;
    }

    .tz {
      font-size: 0.7rem;
      color: rgba(0,255,231,0.35);
      letter-spacing: 0.1em;
    }

    /* ─── STOPWATCH ─── */
    .sw-display {
      display: flex;
      align-items: baseline;
      justify-content: center;
      gap: 2px;
    }

    .sw-time {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(2.4rem, 9vw, 3.8rem);
      font-weight: 700;
      color: var(--neon3);
      text-shadow: 0 0 14px var(--neon3), 0 0 32px rgba(255,225,0,0.45);
      letter-spacing: 0.04em;
      transition: color 0.2s, text-shadow 0.2s;
    }

    .sw-time.running {
      color: #ff6a00;
      text-shadow: 0 0 14px #ff6a00, 0 0 32px rgba(255,106,0,0.45);
    }

    .sw-ms {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(1.1rem, 4vw, 1.6rem);
      font-weight: 400;
      color: rgba(255,225,0,0.55);
      margin-left: 4px;
      align-self: flex-end;
      margin-bottom: 8px;
    }

    /* Buttons */
    .btn-row {
      display: flex;
      gap: 14px;
      margin-top: 22px;
      justify-content: center;
    }

    .btn {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      border: none;
      border-radius: 8px;
      padding: 12px 24px;
      cursor: pointer;
      transition: all 0.15s;
      position: relative;
      outline: none;
    }

    .btn-start {
      background: linear-gradient(135deg, #00ffe7 0%, #00b8a6 100%);
      color: #060f0e;
      box-shadow: 0 0 18px rgba(0,255,231,0.35), 0 2px 8px rgba(0,0,0,0.4);
    }
    .btn-start:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 28px rgba(0,255,231,0.55), 0 4px 16px rgba(0,0,0,0.5);
    }
    .btn-start:active { transform: translateY(0); }

    .btn-pause {
      background: linear-gradient(135deg, #ff6a00 0%, #cc5500 100%);
      color: #fff;
      box-shadow: 0 0 18px rgba(255,106,0,0.35), 0 2px 8px rgba(0,0,0,0.4);
    }
    .btn-pause:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 28px rgba(255,106,0,0.55), 0 4px 16px rgba(0,0,0,0.5);
    }

    .btn-reset {
      background: transparent;
      color: var(--muted);
      border: 1.5px solid var(--border);
      box-shadow: none;
    }
    .btn-reset:hover {
      border-color: rgba(255,0,200,0.4);
      color: var(--neon2);
      box-shadow: 0 0 14px rgba(255,0,200,0.2);
      transform: translateY(-1px);
    }

    .btn-lap {
      background: transparent;
      color: rgba(0,255,231,0.5);
      border: 1.5px solid rgba(0,255,231,0.18);
    }
    .btn-lap:hover {
      border-color: var(--neon);
      color: var(--neon);
      box-shadow: 0 0 12px rgba(0,255,231,0.2);
      transform: translateY(-1px);
    }
    .btn-lap:disabled {
      opacity: 0.25;
      cursor: not-allowed;
      transform: none;
    }

    /* Lap list */
    .lap-list {
      margin-top: 18px;
      max-height: 160px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 6px;
      padding-right: 4px;
    }

    .lap-list::-webkit-scrollbar { width: 3px; }
    .lap-list::-webkit-scrollbar-track { background: transparent; }
    .lap-list::-webkit-scrollbar-thumb { background: rgba(0,255,231,0.2); border-radius: 2px; }

    .lap-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 7px 12px;
      background: rgba(0,255,231,0.04);
      border-radius: 6px;
      border-left: 2px solid rgba(0,255,231,0.2);
      animation: slideIn 0.2s ease;
      font-size: 0.78rem;
    }

    .lap-item:first-child {
      border-left-color: var(--neon);
      background: rgba(0,255,231,0.09);
    }

    @keyframes slideIn {
      from { opacity: 0; transform: translateY(-6px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .lap-num { color: var(--muted); }
    .lap-split { color: var(--neon); font-family: 'Orbitron', sans-serif; font-size: 0.72rem; }
    .lap-total { color: rgba(0,255,231,0.45); font-size: 0.68rem; }

    /* Divider */
    .divider {
      width: 100%;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(0,255,231,0.15), transparent);
    }

    /* Accent corner */
    .panel::before {
      content: '';
      position: absolute;
      top: -1px; right: 22px;
      width: 40px; height: 3px;
      background: var(--neon);
      border-radius: 0 0 3px 3px;
      box-shadow: 0 0 12px var(--neon);
    }
  </style>
</head>
<body>

<div class="wrapper">
  <h1>&#x23F1; Chrono</h1>

  <!-- CLOCK PANEL -->
  <div class="panel">
    <div class="panel-label">Digital Clock</div>
    <div class="clock-display">
      <div class="digit-group">
        <div class="digit" id="ch">00</div>
        <div class="digit" id="cm">00</div>
      </div>
      <span class="colon">:</span>
      <div class="digit-group">
        <div class="digit" id="cs">00</div>
      </div>
      <span class="ampm" id="ampm">AM</span>
    </div>
    <div class="clock-meta">
      <span class="date-str" id="dateStr">---</span>
      <span class="tz" id="tzStr">---</span>
    </div>
  </div>

  <div class="divider"></div>

  <!-- STOPWATCH PANEL -->
  <div class="panel">
    <div class="panel-label">Stopwatch</div>
    <div class="sw-display">
      <span class="sw-time" id="swTime">00:00</span>
      <span class="sw-ms" id="swMs">.00</span>
    </div>

    <div class="btn-row">
      <button class="btn btn-start" id="btnStart" onclick="swStart()">Start</button>
      <button class="btn btn-pause" id="btnPause" onclick="swPause()" style="display:none">Pause</button>
      <button class="btn btn-lap"   id="btnLap"   onclick="swLap()" disabled>Lap</button>
      <button class="btn btn-reset" id="btnReset"  onclick="swReset()">Reset</button>
    </div>

    <div class="lap-list" id="lapList"></div>
  </div>
</div>

<script>
  // ── CLOCK ──
  const DAYS = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
  const MONTHS = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];

  function pad(n){ return String(n).padStart(2,'0'); }

  function updateClock(){
    const now = new Date();
    let h = now.getHours();
    const ampm = h >= 12 ? 'PM' : 'AM';
    h = h % 12 || 12;
    document.getElementById('ch').textContent = pad(h);
    document.getElementById('cm').textContent = pad(now.getMinutes());
    document.getElementById('cs').textContent = pad(now.getSeconds());
    document.getElementById('ampm').textContent = ampm;

    const day = DAYS[now.getDay()];
    const mon = MONTHS[now.getMonth()];
    document.getElementById('dateStr').textContent =
      `${day}, ${mon} ${now.getDate()}, ${now.getFullYear()}`;

    const tz = Intl.DateTimeFormat().resolvedOptions().timeZone || '';
    document.getElementById('tzStr').textContent = tz;
  }

  updateClock();
  setInterval(updateClock, 1000);

  // ── STOPWATCH ──
  let swStartTime = 0, swElapsed = 0, swTimer = null, swRunning = false;
  let lapTimes = [], lastLapElapsed = 0;

  function formatSW(ms){
    const totalSec = Math.floor(ms / 1000);
    const centis    = Math.floor((ms % 1000) / 10);
    const mins      = Math.floor(totalSec / 60);
    const secs      = totalSec % 60;
    return {
      main: `${pad(mins)}:${pad(secs)}`,
      ms: `.${pad(centis)}`
    };
  }

  function renderSW(){
    const { main, ms } = formatSW(swElapsed);
    const el = document.getElementById('swTime');
    el.textContent = main;
    el.className = 'sw-time' + (swRunning ? ' running' : '');
    document.getElementById('swMs').textContent = ms;
  }

  function swStart(){
    if(swRunning) return;
    swRunning = true;
    swStartTime = Date.now() - swElapsed;
    swTimer = setInterval(()=>{ swElapsed = Date.now() - swStartTime; renderSW(); }, 10);
    document.getElementById('btnStart').style.display = 'none';
    document.getElementById('btnPause').style.display = '';
    document.getElementById('btnLap').disabled = false;
  }

  function swPause(){
    if(!swRunning) return;
    clearInterval(swTimer);
    swRunning = false;
    document.getElementById('btnPause').style.display = 'none';
    document.getElementById('btnStart').textContent = 'Resume';
    document.getElementById('btnStart').style.display = '';
    document.getElementById('btnLap').disabled = true;
  }

  function swReset(){
    clearInterval(swTimer);
    swRunning = false; swElapsed = 0; lapTimes = []; lastLapElapsed = 0;
    renderSW();
    document.getElementById('btnStart').textContent = 'Start';
    document.getElementById('btnStart').style.display = '';
    document.getElementById('btnPause').style.display = 'none';
    document.getElementById('btnLap').disabled = true;
    document.getElementById('lapList').innerHTML = '';
  }

  function swLap(){
    if(!swRunning) return;
    const split = swElapsed - lastLapElapsed;
    lastLapElapsed = swElapsed;
    lapTimes.unshift({ n: lapTimes.length + 1, split, total: swElapsed });

    const list = document.getElementById('lapList');
    const item = document.createElement('div');
    item.className = 'lap-item';
    const s = formatSW(split), t = formatSW(swElapsed);
    item.innerHTML = `
      <span class="lap-num">Lap ${lapTimes[0].n}</span>
      <span class="lap-split">${s.main}${s.ms}</span>
      <span class="lap-total">${t.main}${t.ms}</span>`;
    list.prepend(item);
  }

  renderSW();
</script>
</body>
</html>
