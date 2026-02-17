# index

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Scotland's Carbon Emissions</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:ital,wght@0,300;0,400;1,300&display=swap" rel="stylesheet" />
  <style>
    :root {
      --highland-dark: #0d1f2d;
      --loch-deep:     #0a2e3f;
      --mist-mid:      #1a4a5c;
      --thistle-gold:  #c8a84b;
      --heather-pale:  #d4e8f0;
      --slate-soft:    #7ba8bb;
      --cream:         #f5f0e8;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Source Serif 4', Georgia, serif;
      background-color: var(--highland-dark);
      color: var(--cream);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* ── Textured background ── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 20% 0%,   #0e3d55 0%, transparent 60%),
        radial-gradient(ellipse 60% 50% at 80% 100%, #07232f 0%, transparent 55%),
        radial-gradient(ellipse 100% 80% at 50% 50%, #0d1f2d 40%, #091620 100%);
      z-index: -2;
    }

    /* Subtle topographic-like lines */
    body::after {
      content: '';
      position: fixed;
      inset: 0;
      background-image: repeating-linear-gradient(
        0deg,
        transparent,
        transparent 39px,
        rgba(100,160,185,0.045) 39px,
        rgba(100,160,185,0.045) 40px
      );
      z-index: -1;
    }

    /* ── Page wrapper ── */
    .page {
      max-width: 860px;
      margin: 0 auto;
      padding: 56px 32px 80px;
    }

    /* ── Top badge ── */
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-family: 'Source Serif 4', serif;
      font-style: italic;
      font-size: 0.78rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--slate-soft);
      margin-bottom: 28px;
      opacity: 0;
      animation: fadeUp 0.7s ease 0.1s forwards;
    }
    .badge::before {
      content: '';
      display: inline-block;
      width: 28px; height: 1px;
      background: var(--thistle-gold);
    }

    /* ── Heading block ── */
    .heading-block {
      margin-bottom: 44px;
      opacity: 0;
      animation: fadeUp 0.7s ease 0.25s forwards;
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-weight: 900;
      font-size: clamp(2.4rem, 6vw, 3.8rem);
      line-height: 1.05;
      color: var(--cream);
      letter-spacing: -0.01em;
    }

    h1 span.accent {
      color: var(--thistle-gold);
      display: block;
    }

    .divider {
      display: flex;
      align-items: center;
      gap: 12px;
      margin: 20px 0;
    }
    .divider-line {
      flex: 1;
      height: 1px;
      background: linear-gradient(to right, var(--thistle-gold), transparent);
    }
    .divider-diamond {
      width: 7px; height: 7px;
      background: var(--thistle-gold);
      transform: rotate(45deg);
    }

    .subtitle {
      font-size: 1.05rem;
      font-weight: 300;
      line-height: 1.75;
      color: var(--heather-pale);
      max-width: 580px;
      opacity: 0.85;
    }

    /* ── Stat pills ── */
    .stats-row {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-bottom: 40px;
      opacity: 0;
      animation: fadeUp 0.7s ease 0.45s forwards;
    }

    .stat-pill {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(200,168,75,0.25);
      border-radius: 4px;
      padding: 10px 18px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }
    .stat-pill .value {
      font-family: 'Playfair Display', serif;
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--thistle-gold);
      line-height: 1;
    }
    .stat-pill .label {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--slate-soft);
    }

    /* ── Chart card ── */
    .chart-card {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(100,160,185,0.18);
      border-radius: 8px;
      padding: 32px 28px;
      backdrop-filter: blur(6px);
      opacity: 0;
      animation: fadeUp 0.8s ease 0.6s forwards;
      position: relative;
      overflow: hidden;
    }

    /* Faint corner ornament */
    .chart-card::before {
      content: '';
      position: absolute;
      top: 0; right: 0;
      width: 120px; height: 120px;
      background: radial-gradient(circle at top right, rgba(200,168,75,0.08), transparent 70%);
      pointer-events: none;
    }

    .chart-label {
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.15em;
      color: var(--thistle-gold);
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .chart-label::after {
      content: '';
      flex: 1;
      height: 1px;
      background: rgba(200,168,75,0.2);
    }

    /* Datawrapper iframe reset */
    .chart-card iframe {
      width: 100% !important;
      min-width: 100% !important;
      border: none !important;
      display: block;
    }

    /* ── Footer note ── */
    .footer-note {
      margin-top: 28px;
      font-size: 0.78rem;
      font-style: italic;
      color: var(--slate-soft);
      opacity: 0.7;
      text-align: right;
      opacity: 0;
      animation: fadeUp 0.7s ease 0.9s forwards;
    }

    /* ── Animation ── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(18px); }
      to   { opacity: 1; transform: translateY(0);    }
    }

    /* ── Responsive ── */
    @media (max-width: 520px) {
      .page { padding: 36px 20px 60px; }
      h1    { font-size: 2.2rem; }
      .stats-row { gap: 10px; }
    }
  </style>
</head>
<body>
  <div class="page">

    <div class="badge">Climate Data · Scotland</div>

    <div class="heading-block">
      <h1>Scotland's<span class="accent">Carbon Emissions</span></h1>
      <div class="divider">
        <div class="divider-line"></div>
        <div class="divider-diamond"></div>
      </div>
      <p class="subtitle">
        Tracking Scotland's progress toward net-zero — from industrial peak to the ambitious
        targets of a greener, cleaner nation.
      </p>
    </div>

    <div class="stats-row">
      <div class="stat-pill">
        <span class="value">−51%</span>
        <span class="label">Reduction since 1990</span>
      </div>
      <div class="stat-pill">
        <span class="value">2045</span>
        <span class="label">Net-zero target</span>
      </div>
      <div class="stat-pill">
        <span class="value">MtCO₂e</span>
        <span class="label">Unit of measure</span>
      </div>
    </div>

    <div class="chart-card">
      <div class="chart-label">Annual Greenhouse Gas Emissions</div>

      <iframe
        title="Scotland's Carbon Emissions"
        aria-label="Line chart"
        id="datawrapper-chart-h1v2Y"
        src="https://datawrapper.dwcdn.net/h1v2Y/1/"
        scrolling="no"
        frameborder="0"
        style="width: 0; min-width: 100% !important; border: none;"
        height="400"
        data-external="1">
      </iframe>

    </div>

    <p class="footer-note">Source: Scottish Government / Datawrapper · Data updated annually</p>

  </div>

  <!-- Datawrapper responsive height script -->
  <script type="text/javascript">
    window.addEventListener("message", function(a) {
      if (void 0 !== a.data["datawrapper-height"]) {
        var e = document.querySelectorAll("iframe");
        for (var t in a.data["datawrapper-height"])
          for (var r, i = 0; r = e[i]; i++)
            if (r.contentWindow === a.source) {
              var d = a.data["datawrapper-height"][t] + "px";
              r.style.height = d;
            }
      }
    });
  </script>
</body>
</html>
