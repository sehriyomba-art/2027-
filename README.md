# 2027-
новый год
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>С Новым годом — Генара Митхатовна</title>
  <style>
    :root {
      --bg-1: #071b26;
      --bg-2: #0f3b3a;
      --gold: #f5d076;
      --gold-deep: #c99732;
      --accent: #ff5e7e;
      --mint: #5ef2c6;
      --glass: rgba(255, 255, 255, 0.1);
      --border: rgba(245, 208, 118, 0.45);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      color: #fff;
      background: radial-gradient(circle at 20% 15%, #1d5c58 0%, var(--bg-2) 42%, var(--bg-1) 100%);
      overflow-x: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    canvas#fx {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
    }

    .garland {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 44px;
      display: flex;
      justify-content: space-around;
      align-items: flex-start;
      z-index: 2;
      pointer-events: none;
    }

    .bulb {
      width: 12px;
      height: 20px;
      border-radius: 50% 50% 45% 45%;
      margin-top: 8px;
      animation: blink 1.6s infinite alternate ease-in-out;
      box-shadow: 0 0 14px currentColor;
    }

    .bulb:nth-child(4n+1) { color: #ff5e7e; background: #ff5e7e; animation-delay: 0s; }
    .bulb:nth-child(4n+2) { color: #f5d076; background: #f5d076; animation-delay: 0.35s; }
    .bulb:nth-child(4n+3) { color: #5ef2c6; background: #5ef2c6; animation-delay: 0.7s; }
    .bulb:nth-child(4n+4) { color: #7cc6ff; background: #7cc6ff; animation-delay: 1.05s; }

    @keyframes blink {
      0% { opacity: 0.35; transform: scale(0.92); }
      100% { opacity: 1; transform: scale(1.12); }
    }

    .stage {
      position: relative;
      z-index: 3;
      width: 100%;
      max-width: 680px;
      perspective: 1200px;
    }

    .card {
      background: linear-gradient(160deg, rgba(16, 56, 54, 0.88), rgba(7, 25, 34, 0.94));
      border: 1.5px solid var(--border);
      border-radius: 28px;
      padding: 36px 32px 30px;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.55), inset 0 0 36px rgba(245, 208, 118, 0.12);
      backdrop-filter: blur(12px);
      text-align: center;
      transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .badge {
      display: inline-block;
      padding: 6px 16px;
      border-radius: 999px;
      background: rgba(245, 208, 118, 0.16);
      border: 1px solid rgba(245, 208, 118, 0.4);
      color: var(--gold);
      font-size: 13px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    h1 {
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(28px, 5vw, 42px);
      line-height: 1.18;
      background: linear-gradient(90deg, #fff3c4, var(--gold), #ffbe6b, var(--gold));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin-bottom: 8px;
    }

    .subtitle {
      font-size: 18px;
      color: #d9f5ec;
      margin-bottom: 22px;
    }

    .tree-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      margin: 12px auto 22px;
    }

    .ornaments {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
    }

    .ornament {
      width: 54px;
      height: 54px;
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.45);
      cursor: pointer;
      font-size: 22px;
      display: grid;
      place-items: center;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      box-shadow: inset -6px -6px 14px rgba(0, 0, 0, 0.35), 0 8px 20px rgba(0, 0, 0, 0.35);
    }

    .ornament:hover {
      transform: translateY(-5px) scale(1.08);
    }

    .ornament.active {
      box-shadow: 0 0 0 3px var(--gold), 0 0 24px var(--gold);
    }

    .wish-bubble {
      min-height: 64px;
      width: 100%;
      background: var(--glass);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 18px;
      padding: 14px 18px;
      font-size: 16px;
      line-height: 1.5;
      color: #fff7df;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.3s ease;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      margin-top: 18px;
    }

    button.btn {
      border: none;
      border-radius: 14px;
      padding: 12px 20px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.2s ease, filter 0.2s ease;
    }

    button.btn:hover {
      transform: translateY(-2px);
      filter: brightness(1.08);
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold), var(--gold-deep));
      color: #152226;
    }

    .btn-mint {
      background: linear-gradient(135deg, var(--mint), #26b89a);
      color: #072221;
    }

    .signature {
      margin-top: 24px;
      padding-top: 16px;
      border-top: 1px solid rgba(245, 208, 118, 0.25);
      font-family: Georgia, serif;
      font-style: italic;
      font-size: 20px;
      color: var(--gold);
    }
  </style>
</head>
<body>
  <div class="garland" id="garland"></div>
  <canvas id="fx"></canvas>

  <main class="stage">
    <section class="card" id="card">
      <div class="badge">С Новым 2027 годом!</div>
      <h1>Уважаемая Генара Митхатовна!</h1>
      <p class="subtitle">Нажмите на ёлочные шары, чтобы открыть тёплые пожелания</p>

      <div class="tree-box">
        <div class="ornaments" id="ornaments">
          <button class="ornament active" style="background: radial-gradient(circle at 30% 30%, #ff9ab0, #c9184a);" data-wish="Пусть 2027 год принесёт Вам крепкое здоровье, неиссякаемую энергию и вдохновение для самых смелых идей!">✨</button>
          <button class="ornament" style="background: radial-gradient(circle at 30% 30%, #fff0a8, #c99732);" data-wish="Желаю блестящих побед, надёжных единомышленников и гармонии в каждом рабочем дне!">🌟</button>
          <button class="ornament" style="background: radial-gradient(circle at 30% 30%, #9ef9de, #0e8a72);" data-wish="Пусть школа процветает, ученики радуют успехами, а в доме всегда царят тепло и уют!">🎄</button>
          <button class="ornament" style="background: radial-gradient(circle at 30% 30%, #b8e1ff, #2563eb);" data-wish="Пусть все намеченные планы сбываются легко, красиво и точно в срок!">❄️</button>
        </div>
      </div>

      <div class="wish-bubble" id="wish">
        Пусть 2027 год принесёт Вам крепкое здоровье, неиссякаемую энергию и вдохновение для самых смелых идей!
      </div>

      <div class="actions">
        <button class="btn btn-gold" id="fireworkBtn">🎆 Запустить салют</button>
        <button class="btn btn-mint" id="nextWishBtn">🎲 Новое пожелание</button>
      </div>

      <div class="signature">С глубоким уважением, Рудиль</div>
    </section>
  </main>

  <script>
    const garland = document.getElementById("garland");
    for (let i = 0; i < 22; i++) {
      const b = document.createElement("div");
      b.className = "bulb";
      garland.appendChild(b);
    }

    const ornaments = [...document.querySelectorAll(".ornament")];
    const wishEl = document.getElementById("wish");
    let currentIdx = 0;

    function setWish(idx) {
      currentIdx = idx;
      ornaments.forEach((o, i) => o.classList.toggle("active", i === idx));
      wishEl.style.opacity = 0;
      setTimeout(() => {
        wishEl.textContent = ornaments[idx].dataset.wish;
        wishEl.style.opacity = 1;
      }, 150);
    }

    ornaments.forEach((btn, idx) => {
      btn.addEventListener("click", () => {
        setWish(idx);
        const rect = btn.getBoundingClientRect();
        spawnBurst(rect.left + 27, rect.top + 27, 26);
      });
    });

    document.getElementById("nextWishBtn").addEventListener("click", () => {
      setWish((currentIdx + 1) % ornaments.length);
      spawnBurst(window.innerWidth * 0.5, window.innerHeight * 0.45, 45);
    });

    const canvas = document.getElementById("fx");
    const ctx = canvas.getContext("2d");
    let w, h;

    function resize() {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resize);
    resize();

    const snow = Array.from({ length: 90 }, () => ({
      x: Math.random() * w,
      y: Math.random() * h,
      r: 1.2 + Math.random() * 3,
      v: 0.6 + Math.random() * 1.6,
      d: (Math.random() - 0.5) * 0.8
    }));

    const sparks = [];
    const palette = ["#f5d076", "#ff5e7e", "#5ef2c6", "#7cc6ff", "#fff3c4"];

    function spawnBurst(x, y, count = 70) {
      for (let i = 0; i < count; i++) {
        const angle = (Math.PI * 2 * i) / count + Math.random() * 0.2;
        const speed = 2 + Math.random() * 6;
        sparks.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          life: 1,
          decay: 0.015 + Math.random() * 0.02,
          color: palette[Math.floor(Math.random() * palette.length)]
        });
      }
    }

    document.getElementById("fireworkBtn").addEventListener("click", () => {
      spawnBurst(w * 0.25, h * 0.28, 70);
      spawnBurst(w * 0.75, h * 0.28, 70);
      spawnBurst(w * 0.5, h * 0.2, 90);
    });

    function loop() {
      ctx.clearRect(0, 0, w, h);
      ctx.fillStyle = "rgba(255, 255, 255, 0.85)";
      for (const s of snow) {
        s.y += s.v;
        s.x += s.d;
        if (s.y > h) { s.y = -6; s.x = Math.random() * w; }
        if (s.x > w) s.x = 0;
        if (s.x < 0) s.x = w;
        ctx.beginPath();
