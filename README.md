<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 420" width="1200" height="420">
  <defs>
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#07070b"/>
      <stop offset="0.65" stop-color="#170b04"/>
      <stop offset="1" stop-color="#2a1205"/>
    </linearGradient>
    <radialGradient id="moonGlow">
      <stop offset="0" stop-color="#ff7a00" stop-opacity="0.5"/>
      <stop offset="1" stop-color="#ff7a00" stop-opacity="0"/>
    </radialGradient>
    <radialGradient id="moon" cx="0.4" cy="0.38">
      <stop offset="0" stop-color="#ffc066"/>
      <stop offset="0.6" stop-color="#ff8a1f"/>
      <stop offset="1" stop-color="#e04a00"/>
    </radialGradient>
    <radialGradient id="cyanGlow">
      <stop offset="0" stop-color="#4fd1c5" stop-opacity="0.8"/>
      <stop offset="1" stop-color="#4fd1c5" stop-opacity="0"/>
    </radialGradient>
    <filter id="blur"><feGaussianBlur stdDeviation="6"/></filter>
    <filter id="glow">
      <feGaussianBlur stdDeviation="2.5" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <path id="leaf" d="M0,-8 C6,-4 6,4 0,8 C-6,4 -6,-4 0,-8 Z M0,-8 L0,8"/>
    <clipPath id="typeClip">
      <rect x="88" y="222" height="34" width="0">
        <animate attributeName="width" values="0;330;330;0" keyTimes="0;0.4;0.9;1" dur="6s" repeatCount="indefinite"/>
      </rect>
    </clipPath>
  </defs>

  <style>
    .t { font-family: 'Courier New', Courier, monospace; }
    .leaf { fill: #ff7a00; stroke: #b34700; stroke-width: 0.8; opacity: 0.85; }
    .star { fill: #fff; animation: twinkle 3s ease-in-out infinite; }
    .spin { animation: spin 24s linear infinite; }
    .shuriken { animation: spin 2.2s linear infinite; }
    .cloud { animation: drift 18s ease-in-out infinite alternate; }
    .glyph { fill: #4fd1c5; font-size: 12px; opacity: 0; animation: rise 3s ease-out infinite; }
    .flicker { animation: flicker 2.5s ease-in-out infinite; }
    .cursor { animation: blink 0.8s steps(1) infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
    @keyframes fall {
      0%   { transform: translate(0, -30px) rotate(0deg); }
      50%  { transform: translate(-60px, 200px) rotate(270deg); }
      100% { transform: translate(-150px, 460px) rotate(540deg); }
    }
    @keyframes twinkle { 0%,100% { opacity: 0.2; } 50% { opacity: 1; } }
    @keyframes drift { from { transform: translateX(0); } to { transform: translateX(-90px); } }
    @keyframes rise {
      0% { opacity: 0; transform: translateY(0); }
      20% { opacity: 1; }
      100% { opacity: 0; transform: translateY(-55px); }
    }
    @keyframes flicker { 0%,100% { opacity: 0.9; } 50% { opacity: 0.55; } }
    @keyframes blink { 0% { opacity: 1; } 50% { opacity: 0; } }
  </style>

  <!-- sky -->
  <rect width="1200" height="420" fill="url(#sky)"/>

  <!-- stars -->
  <circle class="star" cx="120" cy="40" r="1.3"/>
  <circle class="star" cx="300" cy="25" r="1" style="animation-delay:-1s"/>
  <circle class="star" cx="560" cy="60" r="1.4" style="animation-delay:-2s"/>
  <circle class="star" cx="680" cy="30" r="1" style="animation-delay:-0.5s"/>
  <circle class="star" cx="760" cy="95" r="1.2" style="animation-delay:-1.7s"/>
