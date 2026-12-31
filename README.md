# greeting-card
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy New Year 2027, Saloni ❤️</title>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700;900&family=Great+Vibes&family=Playfair+Display:ital,wght@0,400..700;1,400..700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-gradient: radial-gradient(circle at center, #2b0612 0%, #0d0208 100%);
      --card-primary: #7a091d;
      --card-secondary: #3b030c;
      --gold: #f5d061;
      --gold-dark: #9e6b08;
      --paper: #fffaf0;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background: var(--bg-gradient);
      color: #fff;
      font-family: 'Playfair Display', serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      overflow-x: hidden;
      padding: 20px;
    }

    #sparkles {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }

    .container {
      position: relative;
      z-index: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 22px;
      width: 100%;
      max-width: 960px;
    }

    .header-pill {
      background: rgba(245, 208, 97, 0.12);
      border: 1px solid rgba(245, 208, 97, 0.45);
      color: #ffe8a3;
      padding: 6px 18px;
      border-radius: 30px;
      font-size: 0.85rem;
      letter-spacing: 1px;
      text-align: center;
    }

    /* 3D Card Stage */
    .stage {
      perspective: 1800px;
      width: 390px;
      height: 550px;
      cursor: pointer;
    }

    .card {
      width: 100%;
      height: 100%;
      position: relative;
      transform-style: preserve-3d;
      transition: transform 1.2s cubic-bezier(0.25, 1, 0.5, 1);
    }

    .card.open {
      transform: translateX(50%);
    }

    .front-cover, .inside-right {
      position: absolute;
      inset: 0;
      border-radius: 8px 18px 18px 8px;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.75);
      border: 3px solid var(--gold);
    }

    /* Front Cover */
    .front-cover {
      transform-origin: left center;
      transform-style: preserve-3d;
      transition: transform 1.2s cubic-bezier(0.25, 1, 0.5, 1);
      z-index: 2;
    }

    .card.open .front-cover {
      transform: rotateY(-174deg);
    }

    .cover-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      border-radius: 5px 15px 15px 5px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 26px 18px;
      text-align: center;
    }

    .cover-outer {
      background: linear-gradient(145deg, var(--card-primary), var(--card-secondary));
      box-shadow: inset 0 0 40px rgba(0, 0, 0, 0.65);
    }

    .ornate-border {
      border: 2px dashed rgba(245, 208, 97, 0.65);
      width: 100%;
      height: 100%;
      border-radius: 12px;
      padding: 24px 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
    }

    .cover-heading {
      font-family: 'Great Vibes', cursive;
      font-size: 3.1rem;
      color: var(--gold);
      line-height: 1.08;
      text-shadow: 0 3px 12px rgba(0, 0, 0, 0.6);
    }

    .year-badge {
      font-family: 'Cinzel Decorative', cursive;
      font-size: 3.8rem;
      font-weight: 900;
      background: linear-gradient(to bottom, #fff7c2, #f5d061, #b8860b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.7));
      margin-top: 4px;
    }

    .cover-for {
      font-family: 'Great Vibes', cursive;
      font-size: 2rem;
      color: #ffe8a3;
      margin-top: 6px;
    }

    .tap-hint {
      font-size: 0.8rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: #ffe8a3;
      animation: pulse 1.8s infinite;
    }

    /* Inside Left */
    .cover-inner {
      background: radial-gradient(circle at center, #fffdf7 0%, #f7ebd2 100%);
      color: #5c0816;
      transform: rotateY(180deg);
      border-radius: 15px 5px 5px 15px;
      justify-content: center;
      border-right: 1px solid #d4b886;
      padding: 28px;
    }

    .popup-heart {
      font-size: 4.5rem;
      transition: transform 0.9s cubic-bezier(0.34, 1.56, 0.64, 1) 0.3s;
      transform: scale(0.4);
      filter: drop-shadow(0 10px 15px rgba(122, 9, 29, 0.25));
    }

    .card.open .popup-heart {
      transform: scale(1.15);
    }

    .couple-names {
      font-family: 'Great Vibes', cursive;
      font-size: 2.1rem;
      color: #7a091d;
      margin-top: 10px;
    }

    .milestone-tag {
      margin-top: 16px;
      padding: 6px 14px;
      border: 1px solid rgba(158, 107, 8, 0.45);
      border-radius: 20px;
      font-size: 0.78rem;
      letter-spacing: 1px;
      color: #7a091d;
      background: rgba(245, 208, 97, 0.15);
    }

    /* Inside Right (Your Shayari) */
    .inside-right {
      background: radial-gradient(circle at center, #fffdf7 0%, #f7ebd2 100%);
      color: #2b090f;
      padding: 18px 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      text-align: center;
      z-index: 1;
    }

    .inside-inner-border {
      border: 1.5px solid var(--gold-dark);
      height: 100%;
      border-radius: 12px;
      padding: 16px 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow-y: auto;
    }

    .recipient-text {
      font-family: 'Great Vibes', cursive;
      font-size: 1.85rem;
      color: #7a091d;
      margin-bottom: 4px;
    }

    .message-body {
      font-size: 0.84rem;
      line-height: 1.52;
      font-style: italic;
      color: #2b1216;
      white-space: pre-line;
      text-align: center;
      margin: auto 0;
    }

    .sender-text {
      font-family: 'Great Vibes', cursive;
      font-size: 1.65rem;
      color: #8c5804;
      margin-top: 6px;
    }

    .action-bar {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .btn-gold {
      background: linear-gradient(135deg, #f5d061, #b8860b);
      color: #1a0508;
      font-weight: bold;
      cursor: pointer;
      border: none;
      padding: 11px 24px;
      border-radius: 25px;
      font-family: inherit;
      font-size: 0.95rem;
      box-shadow: 0 4px 15px rgba(245, 208, 97, 0.35);
      transition: transform 0.2s;
    }

    .btn-gold:hover { transform: scale(1.04); }

    @keyframes pulse {
      0%, 100% { opacity: 0.55; }
      50% { opacity: 1; }
    }

    @media (max-width: 820px) {
      .stage { width: 335px; height: 520px; }
      .card.open { transform: translateX(0) scale(0.95); }
      .message-body { font-size: 0.79rem; line-height: 1.46; }
    }
  </style>
</head>
<body>
  <canvas id="sparkles"></canvas>

  <div class="container">
    <div class="header-pill">✨ Special New Year 2027 Keepsake • Anushka to Saloni ✨</div>

    <div class="stage" onclick="toggleCard()">
      <div class="card" id="greetingCard">
        <!-- Front Cover & Inside Left -->
        <div class="front-cover">
          <div class="cover-face cover-outer">
            <div class="ornate-border">
              <div style="font-size: 1.8rem;">🌹✨🌹</div>
              <div>
                <div class="cover-heading">Happy<br>New Year</div>
                <div class="year-badge">2027</div>
                <div class="cover-for">For My Dearest Saloni ❤️</div>
              </div>
              <div class="tap-hint">Tap Card to Open</div>
            </div>
          </div>

          <div class="cover-face cover-inner">
            <div class="popup-heart">💞🌹✨</div>
            <div class="couple-names">Anushka & Saloni</div>
            <p style="margin-top: 10px; font-style: italic; font-size: 1rem; color: #7a091d; line-height: 1.5;">
              "School ke best friends se lekar meri poori duniya banne tak..."
            </p>
            <div class="milestone-tag">Gurgaon ❤️ Kanpur • Since 2023</div>
          </div>
        </div>

        <!-- Inside Right -->
        <div class="inside-right">
          <div class="inside-inner-border">
            <div class="recipient-text">Meri Pyari Saloni,</div>
            <div class="message-body">School ke best friends se shuru hua tha humara yeh pyara sa safar,
Jahan teri muskurahat hi thi meri har khushi ka ghar.
Waqt badla, shehar badla, 2023 mein Gurgaon se Kanpur tak ka fasla bhi aaya,
Par teri jagah mere dil mein koi aur kabhi nahi bana paaya.

Haan, humare beech ladaiyan hoti hain, aansu bhi aate hain, par hum dono jaante hain—
Door jaane se pehle hum har narazgi ko gale laga kar mitaate hain.
Pichhle New Year par saath the toh har pal ek jashn sa lagta tha,
Is baar sem break mein nahi aa paayi toh dil thoda udaas zaroor rehta tha.

Par 2027 ki har mulaqat ka pakka vaada mere paas hai,
Door rehkar bhi tu har dhadkan mein mere sabse paas hai.
Thank you hamesha mera sahara banne, mujhe itna samajhne aur bepanah pyaar karne ke liye.
Happy New Year 2027, meri jaan Saloni! ✨🥂❤️</div>
            <div class="sender-text">Forever Yours, Anushka ❤️</div>
          </div>
        </div>
      </div>
    </div>

    <div class="action-bar">
      <button class="btn-gold" onclick="toggleCard()">✨ Open / Close Card ✨</button>
    </div>
  </div>

  <script>
    const card = document.getElementById('greetingCard');

    function toggleCard() {
      card.classList.toggle('open');
      playChime();
    }

    function playChime() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const notes = [523.25, 659.25, 783.99, 1046.50, 1318.51];
        notes.forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.value = freq;
          gain.gain.setValueAtTime(0.08, ctx.currentTime + i * 0.14);
          gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + i * 0.14 + 0.9);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(ctx.currentTime + i * 0.14);
          osc.stop(ctx.currentTime + i * 0.14 + 0.9);
        });
      } catch (e) {}
    }

    const canvas = document.getElementById('sparkles');
    const ctx = canvas.getContext('2d');
    let particles = [];

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    for (let i = 0; i < 80; i++) {
      particles.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 2.4 + 0.6,
        vy: Math.random() * 0.6 + 0.2,
        alpha: Math.random(),
        isRose: Math.random() > 0.82
      });
    }

    function animate() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      particles.forEach(p => {
        p.y -= p.vy;
        if (p.y < 0) p.y = canvas.height;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fillStyle = p.isRose
          ? `rgba(255, 105, 135, ${p.alpha})`
          : `rgba(245, 208, 97, ${p.alpha})`;
        ctx.fill();
      });
      requestAnimationFrame(animate);
    }
    animate();
  </script>
</body>
</html>
