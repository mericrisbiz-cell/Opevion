[Opevion_Materials_Room_for_Alvin.html](https://github.com/user-attachments/files/29846497/Opevion_Materials_Room_for_Alvin.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Opevion — Managed Operations · Materials</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior:smooth; }
  body {
    font-family:'Georgia','Times New Roman',serif;
    background:#f1ede4; color:#2b2b2b; line-height:1.62;
    -webkit-font-smoothing:antialiased;
  }
  a { text-decoration:none; color:inherit; }

  /* ---------- FLOATING SIDE NAV ---------- */
  .sidenav {
    position:fixed; top:0; left:0; height:100vh; width:248px;
    background:#0e1c30; color:#cdd6e2;
    padding:30px 22px; overflow-y:auto; z-index:50;
    border-right:1px solid rgba(201,162,75,0.18);
  }
  .sidenav .sn-brand {
    font-family:'Helvetica Neue',Arial,sans-serif;
    font-size:12px; letter-spacing:0.34em; text-transform:uppercase;
    font-weight:600; color:#c9a24b;
  }
  .sidenav .sn-sub {
    font-family:'Helvetica Neue',Arial,sans-serif;
    font-size:9.5px; letter-spacing:0.16em; text-transform:uppercase;
    color:#6f8098; margin-top:5px;
  }
  .sn-rule { height:1px; background:rgba(201,162,75,0.25); margin:20px 0; }
  .sn-group-label {
    font-family:'Helvetica Neue',Arial,sans-serif;
    font-size:9.5px; letter-spacing:0.14em; text-transform:uppercase;
    color:#5f7188; margin:18px 0 10px 2px; font-weight:600;
  }
  .sn-link {
    display:block; font-family:'Helvetica Neue',Arial,sans-serif;
    font-size:13px; color:#b8c2d0; padding:9px 12px; border-radius:6px;
    margin-bottom:3px; cursor:pointer; border-left:2px solid transparent;
    transition:background .15s, color .15s, border-color .15s;
    line-height:1.3;
  }
  .sn-link:hover { background:rgba(255,255,255,0.05); color:#f4f1ea; }
  .sn-link.active {
    background:rgba(201,162,75,0.12); color:#f4f1ea;
    border-left:2px solid #c9a24b;
  }
  .sn-link .sn-num {
    font-size:10px; color:#c9a24b; font-weight:600; margin-right:8px;
  }
  .sn-link.locked { color:#7a8698; cursor:pointer; }
  .sn-link.locked:hover { background:rgba(255,255,255,0.03); }
  .sn-link.locked .sn-lock { float:right; opacity:0.6; font-size:11px; }

  .sn-foot {
    font-family:'Helvetica Neue',Arial,sans-serif;
    font-size:10px; color:#5f7188; margin-top:26px; line-height:1.5;
    letter-spacing:0.02em;
  }

  /* ---------- MAIN COLUMN ---------- */
  .main { margin-left:248px; }
  @media (max-width:860px){
    .sidenav { transform:translateX(-100%); transition:transform .25s; }
    .sidenav.open { transform:translateX(0); }
    .main { margin-left:0; }
    .navtoggle { display:flex !important; }
  }

  .navtoggle {
    display:none; position:fixed; top:16px; left:16px; z-index:60;
    width:44px; height:44px; border-radius:8px; background:#0e1c30; color:#c9a24b;
    align-items:center; justify-content:center; cursor:pointer; font-size:20px;
    box-shadow:0 4px 14px rgba(0,0,0,0.25);
  }

  /* ---------- HERO ---------- */
  .hero {
    background:linear-gradient(160deg,#12233b 0%,#1b3554 55%,#24476e 100%);
    color:#f4f1ea; padding:70px 56px 60px 56px;
  }
  .hero-inner { max-width:900px; }
  .hero .kick {
    font-family:'Helvetica Neue',Arial,sans-serif;
    font-size:11px; letter-spacing:0.28em; text-transform:uppercase; color:#93a2b5;
  }
  .hero .rule { width:62px; height:2px; background:#c9a24b; margin:20px 0; }
  .hero h1 { font-family:'Georgia',serif; font-weight:400; font-size:46px; line-height:1.08; letter-spacing:-0.5px; }
  .hero p { font-family:'Helvetica Neue',Arial,sans-serif; font-weight:300; font-size:16px; color:#cdd6e2; margin-top:18px; max-width:560px; }

  /* ---------- CARD GRID ---------- */
  .wrap { max-width:900px; padding:46px 56px 30px 56px; }
  .section-head { display:flex; align-items:baseline; gap:14px; margin-bottom:4px; }
  .section-head h2 { font-family:'Helvetica Neue',Arial,sans-serif; font-size:19px; font-weight:600; color:#12233b; }
  .section-head .count { font-family:'Helvetica Neue',Arial,sans-serif; font-size:11px; letter-spacing:0.1em; text-transform:uppercase; color:#8a8474; font-weight:600; }
  .section-sub { font-family:'Helvetica Neue',Arial,sans-serif; font-size:14px; color:#6a6459; margin-bottom:22px; max-width:640px; }
  .divider { height:1px; background:#ddd6c8; margin:40px 0 36px 0; }

  .grid { display:grid; grid-template-columns:repeat(2,1fr); gap:16px; }
  @media (max-width:640px){ .grid { grid-template-columns:1fr; } .wrap{padding:40px 22px;} .hero{padding:56px 22px;} }

  .card {
    background:#fff; border:1px solid #e0d9ca; border-radius:8px;
    padding:22px 22px 20px 22px; position:relative; min-height:170px;
    display:flex; flex-direction:column;
    transition:transform .15s, box-shadow .15s, border-color .15s;
  }
  .card.available { cursor:pointer; }
  .card.available:hover { transform:translateY(-3px); box-shadow:0 10px 26px rgba(18,35,59,0.13); border-color:#c9a24b; }
  .card .num { font-family:'Helvetica Neue',Arial,sans-serif; font-size:11px; font-weight:600; letter-spacing:0.14em; color:#c9a24b; text-transform:uppercase; }
  .card h3 { font-family:'Georgia',serif; font-size:20px; font-weight:400; color:#12233b; margin:8px 0; line-height:1.22; }
  .card p { font-family:'Helvetica Neue',Arial,sans-serif; font-size:13px; color:#6a6459; line-height:1.5; flex:1; }
  .card .foot { font-family:'Helvetica Neue',Arial,sans-serif; font-size:12px; font-weight:600; margin-top:14px; display:flex; align-items:center; gap:7px; }
  .card.available .foot { color:#12233b; }
  .card.available .foot .arrow { transition:transform .15s; }
  .card.available:hover .foot .arrow { transform:translateX(4px); }
  .card.upcoming { background:#faf7f0; border-style:dashed; border-color:#d8cfba; cursor:pointer; }
  .card.upcoming h3 { color:#3f4a5a; }
  .card.upcoming .foot { color:#9a8f78; }

  .badge { position:absolute; top:18px; right:20px; font-family:'Helvetica Neue',Arial,sans-serif; font-size:9.5px; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; padding:4px 9px; border-radius:20px; }
  .badge.now { background:#12233b; color:#c9a24b; }
  .badge.soon { background:#ece4d3; color:#9a8156; }

  /* ---------- DOCUMENT SECTIONS ---------- */
  .docs { padding:20px 0 80px 0; }
  .doc {
    max-width:820px; margin:0 56px 20px 56px;
    background:#fff; border:1px solid #e6dfd0; border-radius:10px;
    padding:0 0 40px 0; overflow:hidden;
    scroll-margin-top:20px;
  }
  @media (max-width:640px){ .doc{ margin:0 16px 18px 16px; } }
  .doc-banner {
    background:linear-gradient(160deg,#12233b 0%,#1b3554 100%); color:#f4f1ea;
    padding:26px 40px;
  }
  .doc-banner .db-kick { font-family:'Helvetica Neue',Arial,sans-serif; font-size:10px; letter-spacing:0.2em; text-transform:uppercase; color:#c9a24b; font-weight:600; }
  .doc-banner .db-title { font-family:'Georgia',serif; font-size:27px; font-weight:400; margin-top:6px; letter-spacing:-0.3px; }
  .doc-body { padding:30px 40px 0 40px; }
  @media (max-width:640px){ .doc-body{ padding:24px 22px 0 22px; } .doc-banner{ padding:22px; } }

  /* re-scoped document styles */
  .doc-body .lead { font-family:'Helvetica Neue',Arial,sans-serif; font-size:14px; line-height:1.6; color:#55606f; background:#f6f3ec; border-left:3px solid #c9a24b; padding:16px 18px; margin-bottom:26px; }
  .doc-body h2 { font-family:'Helvetica Neue',Arial,sans-serif; font-size:17px; font-weight:600; color:#12233b; margin:26px 0 10px 0; padding-bottom:7px; border-bottom:1px solid #e3ddd0; }
  .doc-body h2 .tag, .doc-body h2 .wedge-tag { font-size:10px; font-weight:600; letter-spacing:0.12em; text-transform:uppercase; color:#c9a24b; display:block; margin-bottom:3px; }
  .doc-body p { margin-bottom:11px; font-size:14.5px; }
  .doc-body .label { font-weight:bold; color:#12233b; }
  .doc-body ul { margin:8px 0 14px 0; padding-left:0; list-style:none; }
  .doc-body li { position:relative; padding-left:20px; margin-bottom:7px; line-height:1.5; font-size:14px; }
  .doc-body li::before { content:""; position:absolute; left:0; top:8px; width:7px; height:7px; background:#c9a24b; transform:rotate(45deg); }

  .doc-body .callout, .doc-body .insight { background:#12233b; color:#f4f1ea; padding:20px 24px; margin:20px 0; border-radius:6px; }
  .doc-body .callout h3, .doc-body .insight h3 { font-family:'Helvetica Neue',Arial,sans-serif; font-size:12px; letter-spacing:0.1em; text-transform:uppercase; color:#c9a24b; margin-bottom:10px; font-weight:600; }
  .doc-body .callout p, .doc-body .insight p { color:#e4e8ee; margin-bottom:0; font-size:14px; }
  .doc-body .callout .label, .doc-body .insight .label { color:#fff; }

  .doc-body .hero-position { font-family:'Georgia',serif; font-size:20px; line-height:1.4; color:#12233b; margin:14px 0 24px 0; padding-left:18px; border-left:3px solid #12233b; font-style:italic; }

  .doc-body .market, .doc-body .snapshot, .doc-body .worked, .doc-body .shortversion, .doc-body .brief, .doc-body .stack { background:#f6f3ec; border-radius:6px; padding:16px 18px; margin:16px 0; }
  .doc-body .market h3, .doc-body .snapshot h3, .doc-body .worked h3, .doc-body .brief h3 { font-family:'Helvetica Neue',Arial,sans-serif; font-size:11px; letter-spacing:0.1em; text-transform:uppercase; color:#8a8474; margin-bottom:12px; font-weight:600; }
  .doc-body table { width:100%; border-collapse:collapse; font-family:'Helvetica Neue',Arial,sans-serif; font-size:13px; }
  .doc-body td { padding:7px 0; border-bottom:1px solid #e3ddd0; vertical-align:top; }
  .doc-body tr:last-child td { border-bottom:none; }
  .doc-body td.r { text-align:right; color:#7a6a3c; font-weight:600; white-space:nowrap; }
  .doc-body .worked tr:last-child td { font-weight:bold; color:#12233b; }

  .doc-body .metrics { display:flex; gap:12px; margin:18px 0; flex-wrap:wrap; }
  .doc-body .metric { flex:1; min-width:110px; background:#12233b; color:#f4f1ea; padding:16px 12px; border-radius:6px; text-align:center; }
  .doc-body .metric .num { font-family:'Georgia',serif; font-size:26px; color:#c9a24b; line-height:1; }
  .doc-body .metric .desc { font-family:'Helvetica Neue',Arial,sans-serif; font-size:11px; line-height:1.35; margin-top:8px; color:#cdd6e2; }

  .doc-body .lever, .doc-body .case, .doc-body .role { margin-bottom:16px; border:1px solid #e3ddd0; border-radius:6px; overflow:hidden; }
  .doc-body .lever .head, .doc-body .case .head, .doc-body .role .head { background:#12233b; color:#f4f1ea; padding:12px 18px; }
  .doc-body .case .head { background:#f6f3ec; color:#12233b; border-bottom:1px solid #e3ddd0; }
  .doc-body .lever .head .n, .doc-body .role .head .alloc { font-family:'Helvetica Neue',Arial,sans-serif; font-size:10px; letter-spacing:0.1em; text-transform:uppercase; color:#c9a24b; }
  .doc-body .lever .head .t, .doc-body .role .head .name { font-family:'Helvetica Neue',Arial,sans-serif; font-size:15px; font-weight:600; margin-top:2px; }
  .doc-body .case .head .co { font-family:'Helvetica Neue',Arial,sans-serif; font-size:15px; font-weight:600; color:#12233b; }
  .doc-body .case .head .meta { font-family:'Helvetica Neue',Arial,sans-serif; font-size:11px; color:#8a8474; margin-top:2px; }
  .doc-body .lever .body, .doc-body .case .body, .doc-body .role .body { padding:14px 18px; }
  .doc-body .lever .row { display:flex; margin-bottom:9px; }
  .doc-body .lever .row:last-child { margin-bottom:0; }
  .doc-body .lever .row .k { font-family:'Helvetica Neue',Arial,sans-serif; font-size:10px; letter-spacing:0.06em; text-transform:uppercase; color:#8a8474; width:100px; flex-shrink:0; padding-top:1px; }
  .doc-body .lever .row .v { font-size:13.5px; line-height:1.5; }
  .doc-body .lever .row .v .fig, .doc-body .case .body .r { color:#7a6a3c; font-weight:bold; }
  .doc-body .role .head { display:flex; justify-content:space-between; align-items:baseline; }
  .doc-body .brief li::before { background:#c1442f; }
  .doc-body .phase { display:flex; margin-bottom:12px; }
  .doc-body .phase .badge2 { flex-shrink:0; width:64px; font-family:'Helvetica Neue',Arial,sans-serif; }

  /* pricing rows (tier price lists) */
  .doc-body .pricing { background:#f6f3ec; border-radius:6px; padding:6px 18px; margin:16px 0; }
  .doc-body .pricing .row { display:flex; justify-content:space-between; align-items:baseline; padding:11px 0; border-bottom:1px solid #e3ddd0; gap:16px; }
  .doc-body .pricing .row:last-child { border-bottom:none; }
  .doc-body .pricing .name { font-family:'Helvetica Neue',Arial,sans-serif; font-size:13.5px; color:#12233b; font-weight:600; }
  .doc-body .pricing .price { font-family:'Helvetica Neue',Arial,sans-serif; font-size:13.5px; color:#7a6a3c; font-weight:700; white-space:nowrap; }

  /* key-value info table (e.g. "how they already operate") */
  .doc-body .infotable { margin:16px 0; }
  .doc-body .infotable .irow { display:flex; padding:10px 0; border-bottom:1px solid #e3ddd0; gap:18px; }
  .doc-body .infotable .irow:last-child { border-bottom:none; }
  .doc-body .infotable .ik { font-family:'Helvetica Neue',Arial,sans-serif; font-size:10.5px; letter-spacing:0.06em; text-transform:uppercase; color:#8a8474; width:110px; flex-shrink:0; padding-top:2px; font-weight:600; }
  .doc-body .infotable .iv { font-size:13.5px; line-height:1.55; }

  /* simple ranked/numbered list (e.g. layers, principles) */
  .doc-body .stepnum { display:flex; gap:14px; margin-bottom:14px; }
  .doc-body .stepnum .sn { flex-shrink:0; width:26px; height:26px; border-radius:50%; background:#12233b; color:#c9a24b; font-family:'Helvetica Neue',Arial,sans-serif; font-size:12px; font-weight:700; display:flex; align-items:center; justify-content:center; }
  .doc-body .stepnum .st { font-size:13.5px; line-height:1.55; padding-top:2px; }
  .doc-body .stepnum .st .label { display:block; margin-bottom:2px; }

  /* ---------- POPUP ---------- */
  .overlay { display:none; position:fixed; inset:0; background:rgba(14,28,48,0.55); z-index:100; align-items:center; justify-content:center; padding:20px; }
  .overlay.show { display:flex; }
  .popup {
    background:#fff; border-radius:12px; max-width:420px; width:100%;
    padding:34px 32px 28px 32px; text-align:center;
    box-shadow:0 24px 60px rgba(0,0,0,0.3);
    animation:pop .18s ease;
  }
  @keyframes pop { from { transform:scale(0.94); opacity:0; } to { transform:scale(1); opacity:1; } }
  .popup .lockicon { width:52px; height:52px; margin:0 auto 16px auto; border-radius:50%; background:#f1ede4; display:flex; align-items:center; justify-content:center; font-size:24px; color:#c9a24b; }
  .popup h4 { font-family:'Georgia',serif; font-size:21px; font-weight:400; color:#12233b; margin-bottom:10px; }
  .popup p { font-family:'Helvetica Neue',Arial,sans-serif; font-size:14px; color:#6a6459; line-height:1.55; margin-bottom:22px; }
  .popup button { font-family:'Helvetica Neue',Arial,sans-serif; font-size:13px; font-weight:600; letter-spacing:0.04em; background:#12233b; color:#f4f1ea; border:none; padding:12px 28px; border-radius:6px; cursor:pointer; transition:background .15s; }
  .popup button:hover { background:#1b3554; }

  .backtop { display:block; text-align:center; font-family:'Helvetica Neue',Arial,sans-serif; font-size:12px; color:#8a8474; margin-top:8px; cursor:pointer; }
  .backtop:hover { color:#12233b; }
</style>
</head>
<body>

<div class="navtoggle" onclick="document.querySelector('.sidenav').classList.toggle('open')">☰</div>

<!-- ============ FLOATING SIDE NAV ============ -->
<nav class="sidenav">
  <div class="sn-brand">Opevion</div>
  <div class="sn-sub">Managed Operations · US</div>
  <div class="sn-rule"></div>

  <div class="sn-link" data-target="top"><span class="sn-num">◇</span>Materials Room</div>

  <div class="sn-group-label">The Current Pack</div>
  <div class="sn-link" data-target="doc-positioning"><span class="sn-num">01</span>Positioning</div>
  <div class="sn-link" data-target="doc-method"><span class="sn-num">02</span>How We Work</div>
  <div class="sn-link" data-target="doc-track"><span class="sn-num">03</span>Track Record</div>
  <div class="sn-link" data-target="doc-value"><span class="sn-num">04</span>Value Analysis</div>

  <div class="sn-group-label">Deep-Dive Materials</div>
  <div class="sn-link" data-target="doc-pricing"><span class="sn-num">05</span>Pricing Architecture</div>
  <div class="sn-link" data-target="doc-core"><span class="sn-num">06</span>Command Core Anatomy</div>
  <div class="sn-link" data-target="doc-icp"><span class="sn-num">07</span>Ideal Client Profile</div>
  <div class="sn-link" data-target="doc-wedge"><span class="sn-num">08</span>PE-Portfolio Wedge</div>

  <div class="sn-foot">Prepared for Alvin<br>July 2026 · Confidential</div>
</nav>

<div class="main">

  <!-- ============ HERO ============ -->
  <div class="hero" id="top">
    <div class="hero-inner">
      <div class="kick">Managed Operations · United States</div>
      <div class="rule"></div>
      <h1>Materials Room</h1>
      <p>A shared space for our conversation. The current pack and the deeper commercial and targeting materials are both below.</p>
    </div>
  </div>

  <!-- ============ CARD GRID ============ -->
  <div class="wrap">
    <div class="section-head"><h2>The Current Pack</h2><span class="count">4 Documents · Available Now</span></div>
    <div class="section-sub">What Opevion is, how we actually work, and what we've delivered. Start with “How We Work” — it shows the thinking rather than the pitch.</div>
    <div class="grid">
      <a class="card available" data-target="doc-positioning">
        <span class="badge now">Available</span>
        <div class="num">01 · Positioning</div>
        <h3>Managed Operations Positioning</h3>
        <p>What we are, who we serve, and how we're different in the US market.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
      <a class="card available" data-target="doc-method">
        <span class="badge now">Available</span>
        <div class="num">02 · Method</div>
        <h3>How We Work — A Real Diagnosis</h3>
        <p>A lightly-redacted sample of how we diagnose and structure a client's operation. The one to read first.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
      <a class="card available" data-target="doc-track">
        <span class="badge now">Available</span>
        <div class="num">03 · Proof</div>
        <h3>Operational Track Record</h3>
        <p>The measurable results the team has delivered inside real, complex operations.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
      <a class="card available" data-target="doc-value">
        <span class="badge now">Available</span>
        <div class="num">04 · Value</div>
        <h3>Operational Value Analysis</h3>
        <p>The profit levers we work on, grounded in industry benchmark data.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
    </div>

    <div class="divider"></div>

    <div class="section-head"><h2>Deep-Dive Materials</h2><span class="count">4 Documents · Available Now</span></div>
    <div class="section-sub">The commercial architecture, the tier detail, and the targeting model — the deeper build behind the current pack.</div>
    <div class="grid">
      <a class="card available" data-target="doc-pricing">
        <span class="badge now">Available</span>
        <div class="num">05 · Commercial</div>
        <h3>Pricing Architecture</h3>
        <p>How the US premium line is priced — tiers, the retainer-vs-performance decision, and the paid diagnostic.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
      <a class="card available" data-target="doc-core">
        <span class="badge now">Available</span>
        <div class="num">06 · Tier Detail</div>
        <h3>Command Core — Anatomy</h3>
        <p>A single-brand engagement in detail: the typical client, the team we field, the weekly reality.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
      <a class="card available" data-target="doc-icp">
        <span class="badge now">Available</span>
        <div class="num">07 · Targeting</div>
        <h3>Ideal Client Profile</h3>
        <p>Who we target and why — the two wedges and the signals we prospect on.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
      <a class="card available" data-target="doc-wedge">
        <span class="badge now">Available</span>
        <div class="num">08 · Strategy</div>
        <h3>The PE-Portfolio Wedge</h3>
        <p>The sharpest angle: how better operations lift the exit multiple, and the motion that wins portfolios.</p>
        <div class="foot">Open document <span class="arrow">→</span></div>
      </a>
    </div>
  </div>

  <!-- ============ EMBEDDED DOCUMENTS ============ -->
  <div class="docs">

    <div class="doc" id="doc-positioning">
      <div class="doc-banner"><div class="db-kick">01 · Positioning</div><div class="db-title">Managed Operations Positioning</div></div>
      <div class="doc-body"><div class="lead">
  The premium-led US positioning: partnership over product, outcome over cost, a paid diagnostic over a free audit, and human-led operations made faster by automation. It deliberately carries no "cheaper than hiring" language, because in the US that framing undercuts the premium thesis.
</div>

<div class="hero-position">
  Managed Operations is the senior operating partner that runs the entire operational backbone of a high-value consumer brand or portfolio — converting operational drag into margin and removing the risks that compress value, from one accountable team.
</div>

<div class="avoid-break">
<h2>The Analogy</h2>
<p>Think of a private equity Operating Partner. When PE takes on a business, they don't just send capital — they embed a senior operator who owns the outcome, standardises the operation, and runs it until the business performs. Managed Operations is that operating partner, delivered as a service, for high-value single brands and PE-backed consumer portfolios.</p>
</div>

<div class="avoid-break">
<h2>Who It's For</h2>
<p>Two buyers, weighted equally. High-value single brands at $5M–$30M in high-margin verticals — premium supplements, luxury beauty, apparel and fashion, high-end home, multi-channel — where a single margin point is real money and operational failure is expensive. And PE-backed portfolios — holding companies and roll-up operators running multiple acquired consumer brands on fragmented back-ends, who already believe in paying for centralised operational leverage.</p>
</div>

<div class="avoid-break">
<h2>The Problem We Name</h2>
<p>At scale, the operation fragments. A growing brand ends up running six to eight disconnected vendors and a dozen half-integrated tools, with the founder or operating partner absorbing the coordination cost personally. Nothing talks to anything. Every exception escalates upward. The business is getting harder to run as it grows, not easier — and the drag is quietly compressing both margin and, for a portfolio, exit value. Hiring more people doesn't fix it, because the problem isn't headcount. It's the absence of one accountable operating system.</p>
</div>

<div class="avoid-break">
<h2>What We Actually Sell</h2>
<p>Not seats. Not a Pod. A senior-led operational partnership that owns the whole backbone — operations oversight, order and fulfilment, customer support, supplier management, communications, reporting — with a named senior operator as the single point of accountability, and a smart automation layer beneath it. For portfolios, one standardised operating system across every brand.</p>
</div>

<div class="avoid-break">
<h2>How We're Different</h2>
<p>Most of the market is advisory-only — fractional COOs who recommend but leave you to execute — or narrow, handling finance-only or fulfilment-only. Managed Operations is the rare combination of senior ownership, full execution, an embedded dedicated team, and accountability for outcomes. Against a premium 3PL, who owns only the warehouse and shipping, we own the entire operation and coordinate that 3PL within it. We are the layer above every vendor, not another vendor.</p>
</div>

<div class="avoid-break">
<h2>On Technology and AI — the Honest Version</h2>
<p>We lead with efficiency through creativity, technology and automation — we redesign how the operation works before we staff it, so we're not simply adding people to a broken process. Automation handles the repetitive, high-volume, predictable work. People own judgment, exceptions, escalation and oversight. It is a human-led operation made faster and more consistent by smart systems, not an autonomous one. That distinction is deliberate: it is what makes the work reliable at a standard premium buyers demand.</p>
</div>

<div class="avoid-break">
<h2>What the Buyer Gets</h2>
<p class="subblock"><span class="label">Single brand.</span> The operation runs without the founder in every decision; margin recovered from consolidated vendors and removed error; the confidence to take on larger channels and customers without the back-end buckling.</p>
<p class="subblock"><span class="label">Portfolio.</span> Operational drag converted into EBITDA across every brand; the risks that compress the exit multiple — founder-dependency, single-supplier exposure, unreliable data — systematically removed; and one operating partner who makes the fund's operational story stronger upward.</p>
</div>

<div class="callout avoid-break">
  <h3>The Commercial Frame — Premium, Not Cheap</h3>
  <p>We price against the cost of the problem, not the cost of a hire. For a brand where operational failure costs six figures in lost margin, or a portfolio where one turn of multiple dwarfs any fee, premium pricing is trivial. Being expensive is a trust signal here, not an objection — it signals the seniority and accountability the buyer is paying for. We compete on outcome, seniority and foresight, never on price.</p>
</div>

<div class="avoid-break">
<h2>Engagement Model</h2>
<p><span class="label">Paid diagnostic, not a free audit.</span> Engagement begins with a paid operational diagnostic. At premium, this signals seriousness, filters tyre-kickers, and frames the relationship correctly from the first dollar. "Free" would actively undercut the positioning.</p>
<div class="pricing">
  <div class="row"><span class="name">Managed Operations — Core</span><span class="price">$8,000–$12,000 / mo</span></div>
  <div class="row"><span class="name">Managed Operations — Portfolio</span><span class="price">$15,000–$25,000+ / mo</span></div>
  <div class="row"><span class="name">Paid Diagnostic</span><span class="price">$3,000–$7,500</span></div>
</div>
<p style="font-size:8.5pt; font-family:'Helvetica Neue',Arial,sans-serif; color:#7a746a;">Core: a single high-complexity brand with a named senior operator owning outcomes. Portfolio: multi-brand, one standardised system and one accountable lead. Indicative — validate against the deeper US competitor pass before external use.</p>
</div>

<div class="avoid-break">
<h2>Delivery Posture</h2>
<p>We operate offshore, with a presence in-market for US clients. The framing is deliberate: this is elite delivery standards at transparent cost, not simply cheaper labour. A premium buyer assumes premium delivery and does not interrogate the cost base; what they care about is that the team is senior-led, dedicated and accountable. The one honest commitment we make explicit is responsiveness — a stated coverage model so the buyer never feels a timezone gap.</p>
</div>

<div class="avoid-break">
<h2>The Proactive Promise</h2>
<p>Mid-tier operations fix what breaks. Managed Operations anticipates: tariff exposure modelled before it lands, nexus liability flagged before the state letter arrives, inventory optimised before the stockout, board-grade reporting that plugs into how a PE buyer reports upward. We sell foresight. That is what justifies the multiple.</p>
</div></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-method">
      <div class="doc-banner"><div class="db-kick">02 · Method</div><div class="db-title">How We Work — A Real Diagnosis</div></div>
      <div class="doc-body"><div class="lead">
  This is a real, lightly-redacted sample of how we approach a client's operation: a homewares/apparel brand with an inventory and planning problem. It shows the way we think — root-cause first, then a phased build — rather than a generic capability list. This is what "senior-led operations" looks like in practice.
</div>

<div class="brief">
  <h3>The Client's Brief — Problems As Stated</h3>
  <ul>
    <li>Inventory sitting at roughly 2× where it should be, with hundreds of dead and slow-moving SKUs.</li>
    <li>Reorder and category logic lives with one team member — undocumented and a single point of failure.</li>
    <li>Range has sprawled to 3,000+ SKUs with many variations; suspected over-ranging.</li>
    <li>Over-discounting, sometimes selling at a loss, with no clear view of true landed cost.</li>
    <li>No automated reporting — everything manual, no reliable read on how collections move.</li>
    <li>Inventory Planner and ShipHero in place, but not configured or documented, so not driving decisions.</li>
  </ul>
</div>

<div class="insight">
  <h3>The Root-Cause Read</h3>
  <p>The single biggest problem is one line in the brief: <span class="label">the reorder and category logic lives in one person's head.</span> Everything else — overstock, manual reporting, poor visibility — is a symptom of it. Reporting can be automated in parallel, but real planning automation only becomes possible once that knowledge is documented into clear, repeatable rules. Fix the single point of failure and the rest becomes solvable.</p>
</div>

<h2>How We Framed The Solution</h2>
<p>From that root cause, the work resolves into three foundations: extract and document the current reorder logic and sales velocity into visible rules anyone can follow; turn complex data into clear financial insight a non-specialist team can act on; and build systems that make planning repeatable and scalable, removing the single point of failure.</p>
<p>On top of the foundation, two symptoms get direct treatment. The <span class="label">SKU sprawl</span> isn't fixed by trimming SKUs alone — it's fixed by defining a clear rule for how much newness a category can absorb each year, so the sprawl stops recurring. The <span class="label">over-discounting</span> is fixed once true landed cost by category is known, replacing blanket storewide sales with a markdown framework based on product lifecycle, so margin stops eroding indiscriminately.</p>
<p>Two operational realities shape the plan: offshore lead times of 5–6 weeks mean replenishment must plan well ahead of demand rather than react to it, and tracking how new drops perform in their first weeks against expectation is what flags a winner or a dud before capital is tied up in it.</p>

<h2>The Phased Method</h2>
<div class="phase">
  <div class="badge"><div class="p">Phase</div><div class="n">01</div></div>
  <div class="txt"><div class="t">Diagnose & Quick Wins</div><p>Move fast on aged stock, category sell-through, true landed cost, and a prioritised list of quick wins. Delivered as a fixed-price milestone so both sides confirm fit before going further.</p></div>
</div>
<div class="phase">
  <div class="badge"><div class="p">Phase</div><div class="n">02</div></div>
  <div class="txt"><div class="t">Document & Automate</div><p>Turn the diagnosis into documented, automated systems the team can run without us — including properly configuring and documenting Inventory Planner, which off-the-shelf setup alone never achieves.</p></div>
</div>
<div class="phase">
  <div class="badge"><div class="p">Phase</div><div class="n">03</div></div>
  <div class="txt"><div class="t">Optimise</div><p>Once Phase 1 results are in, take on higher-order work such as price-elasticity analysis, building on a foundation that now runs reliably.</p></div>
</div>

<div class="stack">
  <p style="margin-bottom:2mm;"><span class="label">The tech stack behind it.</span></p>
  <p style="margin-bottom:0; line-height:1.55;">Core Open-to-Buy and planning logic built in Google Sheets for flexibility. Consolidated reporting and dashboards in Looker Studio, connecting directly to Shopify, Inventory Planner, Triple Whale and GA4 where possible, with Sheets as a bridge where needed — clean, automated dashboards over a data flow the client's team can maintain. AI (Claude) used daily for data analysis and automated reporting: human-led, automation-assisted, mapping directly to the Phase 2 build.</p>
</div>

<div class="insight avoid-break">
  <h3>What This Sample Demonstrates</h3>
  <p>Root-cause diagnosis over symptom-chasing. A phased method that starts with a paid, fixed-price diagnostic. Real tooling fluency across the actual stack these brands run. And the honest AI position — automation assisting senior human judgment, not replacing it. This is the operating method behind Managed Operations, shown rather than described.</p>
</div></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-track">
      <div class="doc-banner"><div class="db-kick">03 · Proof</div><div class="db-title">Operational Track Record</div></div>
      <div class="doc-body"><div class="lead">
  Opevion is a bench of senior operators, not a single consultant. This is the track record the team brings into a client's operation: measurable results delivered across apparel, homewares, hardware distribution and multi-brand ecommerce at scale. Every figure here reflects work the named operators personally led.
</div>

<h2>The Results, At A Glance</h2>
<div class="metrics">
  <div class="metric"><div class="num">28%</div><div class="desc">Excess inventory reduced in one season, 8-figure distributor</div></div>
  <div class="metric"><div class="num">1.8→2.6</div><div class="desc">GMROI improvement over the same season</div></div>
  <div class="metric"><div class="num">10k+</div><div class="desc">SKUs under active merchandise financial planning</div></div>
  <div class="metric"><div class="num">&lt;8h</div><div class="desc">Order processing cut from multi-day, apparel operation</div></div>
</div>

<h2>The Operators</h2>
<p><span class="label">A combined founder-and-operator bench.</span> Opevion pairs a founder with 20+ years in cross-border procurement, sourcing and multi-brand operations, with senior operators whose careers sit precisely in merchandise planning, inventory optimisation and operational systems build. The point of difference is the combination rarely found in one place: IT capability, data analysis and hands-on operational experience together, so the team doesn't only recommend what to build, it builds and runs it.</p>

<h2>Selected Track Record</h2>

<div class="case">
  <div class="head"><div class="co">8-Figure Hardware Distribution Business</div><div class="meta">10,000+ SKUs · rapid growth · merchandise financial planning</div></div>
  <div class="body">
    <p><span class="label">The situation.</span> A large, fast-growing distributor running full Open-to-Buy and merchandise financial planning across 10,000+ SKUs, with excess inventory and margin pressure.</p>
    <p><span class="label">The work.</span> Built and ran the full Open-to-Buy and merchandise financial planning system, structuring reorder logic, sell-through analysis and inventory discipline into a repeatable planning method.</p>
    <p><span class="label">The result.</span> <span class="r">Excess inventory reduced by 28% in a single season, and GMROI improved from 1.8 to 2.6</span> — a step-change in how hard the same inventory dollars worked.</p>
  </div>
</div>

<div class="case">
  <div class="head"><div class="co">Vertically Integrated Apparel Operation</div><div class="meta">Storia Fashion House · DTF, DTG, sublimation, embroidery, bespoke</div></div>
  <div class="body">
    <p><span class="label">The situation.</span> A complex, vertically integrated apparel operation with multi-day order processing and inconsistent on-time delivery across a wide production mix.</p>
    <p><span class="label">The work.</span> Redesigned the operational flow end to end, restructuring how orders moved through production and fulfilment and building the process discipline to sustain it.</p>
    <p><span class="label">The result.</span> <span class="r">Order processing time cut from several days to under 8 hours, with on-time delivery and error rates materially improved</span> — a faster, more reliable operation on the same footprint.</p>
  </div>
</div>

<div class="case">
  <div class="head"><div class="co">Homewares & Multi-Brand Ecommerce at Scale</div><div class="meta">Millerns · Apport · broader ecommerce operations</div></div>
  <div class="body">
    <p><span class="label">The situation.</span> Operational leadership across homewares and multi-brand ecommerce operations with the fragmentation and planning gaps typical of fast-scaling consumer businesses.</p>
    <p><span class="label">The work.</span> Applied the same operational fundamentals — planning discipline, structured processes, and automated reporting — across different business models and product categories.</p>
    <p><span class="label">The result.</span> <span class="r">Consistent operational improvement across categories</span>, demonstrating that the method travels across verticals rather than being tied to one product type.</p>
  </div>
</div>

<h2>Why This Matters For The US Play</h2>
<p>The premium thesis rests on genuinely delivering margin improvement and de-risking. This track record is the evidence that the team has done exactly the work the US market needs: inventory optimisation, merchandise planning, operational redesign and reporting automation, in real, complex operations, with quantified outcomes. It is the difference between describing a standard and having met it.</p></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-value">
      <div class="doc-banner"><div class="db-kick">04 · Value</div><div class="db-title">Operational Value Analysis</div></div>
      <div class="doc-body"><div class="lead">
  This is a value map, not a promise sheet. It shows the operational profit leaks common to $5M–$30M consumer brands and portfolios, what published industry data says each one costs, and the mechanism by which we close it. Every figure here is an <span class="label">industry benchmark</span> — the range the research supports — not a guaranteed Opevion result. The audit is how we find which of these leaks a specific client has, and how big. That is exactly why the diagnostic is paid: the value is in finding the real number, not quoting the generic one.
</div>

<h2><span class="tag">How To Read This</span>Benchmark vs Proof — The Honest Line</h2>
<p>Two kinds of number appear in any operational pitch, and they must never blur. <span class="label">Benchmark figures</span> are published industry data on what a problem typically costs and what fixing it typically yields — legitimate to cite as "here is what the research shows." <span class="label">Outcome figures</span> are what Opevion specifically has delivered. This document is entirely benchmarks. Client-specific outcomes come from the audit and from our own track record, and are presented separately. In front of a sophisticated buyer, always be able to answer cleanly: "is that an industry number or your number?"</p>

<h2><span class="tag">Priority Lever One</span>Retention & Repeat-Purchase Economics</h2>
<p>The single highest-leverage operational area, and the one most under-run at this scale. Support and post-purchase experience break first as a brand grows, and retention is where operational quality converts directly into profit.</p>

<div class="lever">
  <div class="head"><div class="n">Lever 01</div><div class="t">Lifting Retention by a Few Points</div></div>
  <div class="body">
    <div class="row"><div class="k">The leak</div><div class="v">Repeat buyers are a minority of customers but the majority of profit — roughly <span class="fig">21% of customers driving ~44% of revenue</span>. Most brands under-invest here, spending ~70–80% of budget on acquisition while existing customers slip away.</div></div>
    <div class="row"><div class="k">Benchmark impact</div><div class="v">A <span class="fig">5% improvement in retention lifts profit by 25%–95%</span> (Bain / HBR). Repeat customers spend ~<span class="fig">67% more</span> than first-timers and convert at 60–70% vs 5–20% for new prospects.</div></div>
    <div class="row"><div class="k">The mechanism</div><div class="v">Post-purchase flow discipline, faster and better support resolution, subscription/replenishment operations, and proactive CX. Consumable verticals (supplements, skincare) have a natural repeat cycle we tighten operationally.</div></div>
    <div class="row"><div class="k">Where we prove it</div><div class="v">Audit measures the client's actual repeat rate vs the ~27% Shopify baseline (30–45% for consumables). The gap is the opportunity, quantified per client.</div></div>
  </div>
</div>

<div class="worked">
  <h3>Worked Example — Benchmark Math, $8M Brand</h3>
  <table>
    <tr><td>Revenue</td><td class="r">$8,000,000</td></tr>
    <tr><td>Current returning-customer rate</td><td class="r">~22%</td></tr>
    <tr><td>Move toward consumable benchmark (+5 pts retention)</td><td class="r">—</td></tr>
    <tr><td>Benchmark profit uplift range (25%–95% on a 5% lift)</td><td class="r">material, multi-point</td></tr>
    <tr><td>Illustrative profit impact on a 15% net margin base</td><td class="r">$300k–$1.1M+</td></tr>
  </table>
</div>
<p style="font-size:8.3pt; font-family:'Helvetica Neue',Arial,sans-serif; color:#7a746a;">Illustrative only, applying published benchmark ranges to a model brand. Actual figures come from the audit. The range is wide because the benchmark itself is wide — never present the top of the range as expected.</p>

<h2><span class="tag">Priority Lever Two</span>Support Cost & Automation</h2>

<div class="lever">
  <div class="head"><div class="n">Lever 02</div><div class="t">Automating Predictable Support Volume</div></div>
  <div class="body">
    <div class="row"><div class="k">The leak</div><div class="v"><span class="fig">70–80% of DTC support tickets</span> are predictable — order status, returns, shipping, product questions. Handling them all with humans is expensive and slow. WISMO alone can be 30–40% of volume.</div></div>
    <div class="row"><div class="k">Benchmark impact</div><div class="v">Human ticket: <span class="fig">$6–$13.50</span>. AI-resolved ticket: <span class="fig">$0.50–$2.00</span>. Ecommerce sees ~<span class="fig">47% average support cost reduction</span>; realistic net org-wide reduction is <span class="fig">20–35% in year one</span>, rising after.</div></div>
    <div class="row"><div class="k">The mechanism</div><div class="v">AI handles high-volume, low-complexity tickets with live order-data access; humans own disputes, VIPs and emotionally sensitive cases. This is the human-led, automation-assisted model — not autonomous AI.</div></div>
    <div class="row"><div class="k">The scaling angle</div><div class="v">Automating 70–80% of routine volume lets a brand roughly double its customer base without doubling support headcount. The cost curve flattens against revenue — the structural, not just cost, argument.</div></div>
  </div>
</div>

<h2><span class="tag">Priority Lever Three</span>Inventory, Stockouts & Carrying Cost</h2>

<div class="lever">
  <div class="head"><div class="n">Lever 03</div><div class="t">Fixing Inventory Distortion</div></div>
  <div class="body">
    <div class="row"><div class="k">The leak</div><div class="v">Stockouts and overstock are the same failure — demand and supply out of sync. Carrying cost typically runs <span class="fig">20–30% of inventory value</span> per year, and higher (25–30%) for sub-$1M-style operations with weak systems. Overstock ties up cash; stockouts push customers to competitors.</div></div>
    <div class="row"><div class="k">Benchmark impact</div><div class="v">Moving from spreadsheet/gut forecasting to data-driven models typically cuts <span class="fig">overstock by 15–25%</span>; inventory software reduces total carrying cost <span class="fig">15–30% in year one</span>. Optimisation holds 95–98% service levels while freeing working capital. Inventory optimisation alone can lift margins <span class="fig">2–5%</span>.</div></div>
    <div class="row"><div class="k">The mechanism</div><div class="v">Demand forecasting, adaptive reorder points, ABC segmentation, unified multi-channel stock pools (removing per-channel buffer stacking), cycle counting for accuracy. All operational, all in scope.</div></div>
    <div class="row"><div class="k">Where we prove it</div><div class="v">Audit baselines carrying-cost %, turnover, forecast error (MAPE) and stockout frequency. A MAPE above 40% is actively harmful and a clear, quantifiable target.</div></div>
  </div>
</div>

<div class="worked">
  <h3>Worked Example — Overstock Reduction</h3>
  <table>
    <tr><td>Average inventory value</td><td class="r">$500,000</td></tr>
    <tr><td>Carrying cost rate (benchmark)</td><td class="r">25%</td></tr>
    <tr><td>Overstock reduction (benchmark 15–25%, take 20%)</td><td class="r">—</td></tr>
    <tr><td>Annual carrying-cost saving</td><td class="r">~$25,000</td></tr>
  </table>
</div>

<h2><span class="tag">Priority Lever Four</span>Supplier, Sourcing & COGS Margin</h2>

<div class="lever">
  <div class="head"><div class="n">Lever 04</div><div class="t">Vendor Consolidation & Better Terms</div></div>
  <div class="body">
    <div class="row"><div class="k">The leak</div><div class="v">By $20M a brand often runs 6–8 fragmented vendors and spreads orders thinly, losing negotiating leverage. Fragmentation raises coordination cost and weakens terms. This is your deepest personal moat — 20+ years of cross-border sourcing.</div></div>
    <div class="row"><div class="k">Benchmark impact</div><div class="v">Fewer, deeper supplier relationships produce better terms than many thin ones. Vendor-managed inventory and consignment improve margin and cut stockouts. COGS improvement flows straight to gross margin — and, for a portfolio, straight to EBITDA and the exit multiple.</div></div>
    <div class="row"><div class="k">The mechanism</div><div class="v">Supplier consolidation, renegotiated terms and payment windows, VMI/consignment programs, landed-cost and tariff-aware sourcing. The audit maps the current vendor set and the consolidation opportunity.</div></div>
    <div class="row"><div class="k">Why it compounds</div><div class="v">In a portfolio, one standardised sourcing approach applied across brands multiplies the margin gain — the clearest expression of "we run the operations, you run the fund."</div></div>
  </div>
</div>

<h2><span class="tag">Cross-Cutting</span>Compliance & Risk — The De-Risking Layer</h2>
<p>Not a margin lever but a multiple lever, especially for PE. Sales-tax nexus exposure (owed wherever economic thresholds are crossed, sometimes at ~$5,000 of sales into a state) and tariff/landed-cost pressure are quantifiable liabilities. Removing them doesn't just save money — it removes exactly the diligence risks that compress a valuation. For a portfolio buyer, that is EBITDA protection and multiple protection at once.</p>

<div class="callout">
  <h3>The PE Translation</h3>
  <p>For a single brand, these levers read as <span class="label">margin and time recovered</span>. For a PE portfolio, translate every one into the exit frame: durable operating profit added is worth the <span class="label">multiple</span>, not the dollar — add $1 of sustainable EBITDA at an 8x multiple and you have added $8 of enterprise value. Margin levers lift the EBITDA; the de-risking layer lifts the multiple itself. Applied across a portfolio, both compound.</p>
</div>

<h2 class="avoid-break">The Diagnostic Logic — Why We Audit First</h2>
<p class="avoid-break">No brand has all these leaks equally. One is bleeding on carrying cost, another on support, another on supplier terms. Quoting a flat "we'll save you 30%" is exactly the overclaim a sophisticated buyer distrusts. The honest, and more valuable, motion is: the paid diagnostic measures the client's actual figures against these benchmarks, identifies which leaks are real and how large, and produces a specific, defensible number. That is what justifies the diagnostic fee, and it is what makes the eventual outcome claim credible rather than generic.</p></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-pricing">
      <div class="doc-banner"><div class="db-kick">05 · Commercial</div><div class="db-title">Pricing Architecture</div></div>
      <div class="doc-body">
<div class="lead">
  This sets the pricing for the US premium line on defensible ground: benchmarked against what the US market actually charges for fractional COO, embedded-ops and PE operating-partner work in 2026, and anchored to value-at-stake rather than cost-of-delivery. It covers the anchoring logic, the tier structure, the retainer-versus-performance decision with a recommendation, and how the paid diagnostic works.
</div>

<h2><span class="tag">First Principle</span>What We Anchor Against</h2>
<p>The premium move is to price against the cost of the problem, not the cost of a hire. A mid-market buyer asks "is this cheaper than an ops manager?" A premium buyer asks "what is my operational drag costing me, and what is protecting it worth?" Our value analysis already quantifies that drag — retention, inventory, margin and de-risking. The pricing expresses it. This matters more than ever because operations is now where value is made: across PE, roughly 47% of value creation now comes from operations, up from 18% in the 1980s. We are pricing into the single biggest lever in the modern deal.</p>

<div class="market">
  <h3>Live US Market Anchors — 2026</h3>
  <table>
    <tr><td>Fractional COO, typical retainer</td><td class="r">$5,000–$12,000/mo</td></tr>
    <tr><td>Fractional COO, embedded ($15M–$50M brand, ~4 hrs/day)</td><td class="r">$22,000–$26,000/mo</td></tr>
    <tr><td>Operational transformation projects (fixed fee)</td><td class="r">$20,000–$60,000</td></tr>
    <tr><td>PE operating-partner retainer, experienced operators</td><td class="r">$10,000–$50,000+/mo</td></tr>
    <tr><td>Hybrid model (base retainer + performance bonus)</td><td class="r">+10–20% of fee</td></tr>
  </table>
</div>
<p style="font-size:8.5pt; font-family:'Helvetica Neue',Arial,sans-serif; color:#7a746a;">Sourced from 2026 US fractional-executive and PE operating-partner market data. These are what buyers already pay for narrower or advisory-only versions of what Operations Command delivers end-to-end.</p>

<div class="callout avoid-break">
  <h3>The Pricing Insight This Hands Us</h3>
  <p>Buyers already pay $22–26k/month for a fractional COO who mostly advises and oversees a few hours a day. Operations Command delivers the whole operational backbone with a team executing it, not a few hours of senior attention. That means our pricing sits comfortably inside the established band while offering materially more — we are not the expensive option, we are the complete one at a defensible price.</p>
</div>

<h2><span class="tag">The Structure</span>Three Tiers</h2>
<div class="pricing">
  <div class="row"><span class="name">Command — Core <span style="font-weight:400; color:#8a8474;">· single high-value brand, $5M–$30M</span></span><span class="price">$9,000–$14,000 / mo</span></div>
  <div class="row"><span class="name">Command — Portfolio <span style="font-weight:400; color:#8a8474;">· PE-backed, multi-brand</span></span><span class="price">$18,000–$30,000+ / mo</span></div>
  <div class="row"><span class="name">Command — Diagnostic <span style="font-weight:400; color:#8a8474;">· paid entry, credited if they proceed</span></span><span class="price">$5,000–$10,000</span></div>
</div>
<p>Command — Core is the full operational backbone for one high-complexity brand, with a named senior operator owning outcomes and a team executing beneath them — sitting at the upper-mid of the fractional-COO band, justified because the buyer gets execution and a team, not advisory hours. Command — Portfolio is one standardised operating system across 2–4 brands with one accountable senior lead, priced within the PE operating-partner band and trivial against a single turn of multiple on one brand's EBITDA — the sharpest-margin tier and the referral engine. Command — Diagnostic is a paid operational diagnostic that produces the client's real value-at-stake numbers — charged, not free, and credited in full against the first two months if they proceed.</p>
<p style="font-size:8.5pt; font-family:'Helvetica Neue',Arial,sans-serif; color:#7a746a;">Numbers are a defensible starting architecture benchmarked to 2026 market data. Final figures should be set per-deal against the diagnostic's value-at-stake finding — a brand with six-figure drag supports the top of the range without resistance.</p>

<h2><span class="tag">The Model Decision</span>Retainer vs Performance</h2>
<div class="lever">
  <div class="head"><div class="n">Option A</div><div class="t">Flat Monthly Retainer — Simple · Predictable · The Market Default</div></div>
  <div class="body"><div class="row"><div class="v">A fixed monthly fee per tier. Easiest to sell, administer and forecast; it's what the fractional market runs on. The weakness at premium, especially for PE, is that it doesn't visibly tie your fee to the value you create — you look like a cost line, not a value lever.</div></div></div>
</div>
<div class="lever">
  <div class="head"><div class="n">Option B · Recommended</div><div class="t">Retainer + Performance Share — Base Fee Plus 10–20% Performance Component</div></div>
  <div class="body"><div class="row"><div class="v">A base retainer (covering delivery) plus a performance component tied to measured, agreed outcomes — margin recovered, EBITDA added, working capital freed. This is the model that makes the exit-multiple argument real: "we only win when you win." Pure performance pricing is rejected industry-wide as unworkable (too many factors outside our control), but a base-plus-bonus hybrid at 10–20% is the recognised, better-aligned premium structure.</div></div></div>
</div>

<div class="insight avoid-break">
  <h3>Recommendation</h3>
  <p>Lead with the hybrid (Option B), especially for the PE-Portfolio tier. A base retainer at the tier price plus a 10–20% performance component tied to agreed, measurable outcomes. For a PE buyer this is the single most credible structure you can offer — it directly operationalises the exit-multiple pitch and signals confidence in delivery. For a nervous single-brand buyer, keep the flat retainer (Option A) available as the simpler option. So: flat retainer offered, hybrid recommended and defaulted for PE. The performance component only works once measurement is genuinely in place — do not promise it before the diagnostic can baseline the numbers.</p>
</div>

<h2>How The Diagnostic Gate Works</h2>
<p>Every engagement starts with the paid diagnostic. It does three jobs at once: it filters for serious buyers, it produces the client's actual value-at-stake numbers (which set the final tier price), and it de-risks the main engagement for both sides. Crucially, it is credited against the first two months if they proceed — so a real buyer pays nothing extra for it, while a tyre-kicker still pays for our time. This is the premium inversion of the mid-market "free audit": paid signals seriousness, the credit removes friction for genuine buyers.</p>

<div class="brief avoid-break">
  <h3>Internal — Pricing Discipline</h3>
  <ul>
    <li><span class="label">Price per-deal off the diagnostic.</span> These tiers are the architecture, not a fixed rate card. The diagnostic's value-at-stake finding sets where in each range a specific client lands. A brand with six-figure operational drag supports the top of the band; lead with value, never open with the number.</li>
    <li><span class="label">Don't offer the performance share until you can measure it.</span> The hybrid is only credible once baselining is real. Offering it prematurely creates a promise you can't substantiate — the same asymmetric risk that governs the whole US play.</li>
    <li><span class="label">Hold the line against mid-market anchoring.</span> No "cheaper than hiring" language in this market. If a buyer pushes on price, the answer is the value-at-stake number, not a discount.</li>
    <li><span class="label">Validate before scaling.</span> These figures are benchmarked to 2026 market data but should be pressure-tested against the deeper competitor pass (DaxHive, PE-ops specialists) before they harden into a public rate card.</li>
  </ul>
</div></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-core">
      <div class="doc-banner"><div class="db-kick">06 · Tier Detail</div><div class="db-title">Command Core — Anatomy of a Core Engagement</div></div>
      <div class="doc-body">
<div class="lead">
  Command Core is the single-brand tier of Operations Command, $9,000–$14,000/month for one high-value brand doing $5M–$30M (most commonly $8M–$22M). This document makes it concrete: the typical client and how they already operate, the team we field against it, and what the engagement actually feels like week to week once live. The point is to show that "senior-led team" is a real, staffable structure at this price, not a slogan.
</div>

<h2><span class="tag">The Typical Client</span>A $12M Premium Brand at the Ceiling</h2>
<p>Picture a $12M premium supplements brand — founder-led, around seven years old, that hit product-market fit early and scaled fast. It is not broken. It is growing, and getting harder to run as it grows. The founder has become the ceiling: every supplier escalation, every stockout on a hero SKU, every customer issue past a certain threshold lands on their desk. They are too big to run operations by feel, and too small to justify a full in-house team of operational specialists. That gap is exactly where Command Core sits.</p>

<div class="snapshot">
  <h3>How They Already Operate</h3>
  <div class="infotable">
    <div class="irow"><div class="ik">Revenue</div><div class="iv">~$12M, growing, margin under quiet pressure</div></div>
    <div class="irow"><div class="ik">Team</div><div class="iv">~9 people, heavily doubled-up: founder/CEO, head of brand (also marketing/social), CS lead + 1 junior, one overloaded ops/logistics person, part-time finance, a couple of generalists</div></div>
    <div class="irow"><div class="ik">Channels</div><div class="iv">Shopify DTC + Amazon FBA + a first serious wholesale account that has quietly doubled operational complexity</div></div>
    <div class="irow"><div class="ik">Stack</div><div class="iv">Shopify, a 3PL they're frustrated with, ShipStation, a returns tool, a helpdesk, spreadsheet-based inventory, Amazon Seller Central in its own silo — little of it integrated</div></div>
    <div class="irow"><div class="ik">Inventory</div><div class="iv">Burned by a stockout during a promo, over-ordered to compensate, now cash tied up in slow-movers. Landed cost fuzzy since tariffs shifted</div></div>
    <div class="irow"><div class="ik">Reporting</div><div class="iv">Manual, slow, and not fully trusted. No reliable read on margin by SKU, so discounting is reactive</div></div>
    <div class="irow"><div class="ik">The founder</div><div class="iv">The single point of failure and the operational bottleneck. Wants their time back to grow</div></div>
  </div>
</div>

<div class="insight avoid-break">
  <h3>What Command Core Changes</h3>
  <p>The founder goes from being in every operational decision to reviewing a trusted weekly dashboard and making only the calls that genuinely need them. The operation runs on a system with a senior operator accountable for it — fulfilment coordinated, inventory disciplined, support handled, margin visible, vendors managed. The bottleneck is removed without the founder hiring and managing a team of their own.</p>
</div>

<h2><span class="tag">The Team We Field</span>A Real Senior-Led Pod</h2>
<p>At $9–14k/month, the structure has to be genuinely senior-led yet economically sustainable. That is achieved the way premium fractional models always are: senior ownership is shared, day-to-day execution is dedicated, and volume-driven work is sized to the client rather than bundled flat. The result is a small, real pod — not one freelancer, and not a headcount the price can't sustain.</p>

<div class="role">
  <div class="head"><div class="name">Named Senior Operator (Lead)</div><div class="alloc">Shared · ~8–15 hrs/wk · 2–3 clients</div></div>
  <div class="body">The single accountable owner — the brand's de facto Head of Operations. Owns the operating system and the outcome, holds decision rights on process changes, reports to the founder/CEO, and works proactively: models tariff exposure before it lands, flags nexus liability before the state letter arrives, restructures the inventory approach. Shared across a small number of clients (fewer if a client is genuinely complex), which is precisely how the founder affords senior ownership they could never justify full-time.</div>
</div>
<div class="role">
  <div class="head"><div class="name">Operations Manager / Specialist</div><div class="alloc">Dedicated · ~20–30 hrs/wk</div></div>
  <div class="body">The dedicated day-to-day engine, and where most of the client's value is felt. Runs inventory planning, supplier coordination, order management, SOP development and tool implementation; owns the dashboards and reporting; chases the exceptions. This is the role that makes the engagement feel real between the senior operator's strategic touchpoints — the highest per-dollar value in the pod.</div>
</div>
<div class="role">
  <div class="head"><div class="name">AI / Systems Specialist</div><div class="alloc">~8–12 hrs/wk</div></div>
  <div class="body">Builds and maintains the automation, dashboards and integrations — connecting inventory, 3PL, accounting and sales channels into one operating picture. Human-led, automation-assisted: automation does the repetitive volume (forecasting, PO triggers, exception handling, reporting), people own judgment and oversight. This is what lets a small pod run an operation that would otherwise need a much larger in-house team.</div>
</div>
<div class="role">
  <div class="head"><div class="name">Support / Execution Capacity</div><div class="alloc">Flex · sized to volume</div></div>
  <div class="body">Additional bandwidth for surges — product launches, peak season, new channel rollouts — and customer-support agent capacity scaled to the brand's actual ticket volume rather than bundled flat, so a low-volume brand isn't overcharged and a high-volume one isn't under-served. The automation layer resolves the 70–80% of predictable tickets; human agents own exceptions and sensitive cases.</div>
</div>

<p>Total team capacity: roughly 1.25–1.75 full-time equivalents, delivered as a coordinated unit with senior ownership — not one fractional person, and not a headcount the price can't sustain. This is what justifies $9,000–$14,000/month: the client gets execution and ownership, not just advice.</p>

<div class="callout avoid-break">
  <h3>Why The Shared-Senior Model Is Honest, Not A Compromise</h3>
  <p>A shared senior operator is not a dilution of the promise — it is the promise. Full-time senior operations at this level costs more than the entire engagement; the only way a $12M brand gets a genuine senior operator is fractionally. The client gets ownership and foresight they could never afford alone, and Opevion sustains premium margin. The one discipline: complexity consumes senior-operator bandwidth, so a genuinely complex brand occupies more of that operator's capacity — and a brand complex enough to need nearly all of it is signalling it belongs in a higher, bespoke band, not stretched into Core.</p>
</div>

<h2><span class="tag">The Ongoing Reality</span>What The Brand Actually Gets, Week To Week</h2>
<p>Once live, the engagement settles into a rhythm rather than a project:</p>
<ul>
  <li>A weekly operating rhythm with the Senior Operator — usually one or two structured calls plus async updates.</li>
  <li>Clear single-point accountability: the Opevion lead owns operational performance, not the founder.</li>
  <li>A standardised operating system built for the brand — processes, dashboards, escalation paths, decision frameworks.</li>
  <li>AI and automation layered in where they remove manual work: inventory forecasting, PO generation, exception handling, reporting.</li>
  <li>Proactive management replacing reactive firefighting.</li>
  <li>Monthly or quarterly reviews tied to the exact metrics the paid diagnostic baselined — margin recovery, inventory turns, fulfilment cost, return rate.</li>
</ul>
<p>What success looks like after 3–6 months: founder time in operations drops sharply; the value-at-stake metrics from the diagnostic show measurable improvement; and the brand runs on a repeatable operational backbone instead of founder-dependent chaos. Crucially, the review metrics are the same numbers the diagnostic priced the engagement against — so value is measured, not asserted.</p>

<div class="case avoid-break">
  <div class="head"><div class="co">Worked Scenario — A $14M Wellness Brand</div><div class="meta">180 SKUs · own site + Amazon + retail · 35% YoY growth</div></div>
  <div class="body">
    <p><span class="label">Before Opevion.</span> The founder still reviews every PO over $3k; inventory lives in Google Sheets and multiple 3PL portals; bestsellers stock out while slow movers overstock; no single person owns end-to-end fulfilment and supplier performance. Margins are flat and the founder is working 70+ hours a week.</p>
    <p><span class="label">With Command Core.</span> A Senior Operator (ex-DTC ops lead) plus a dedicated Operations Manager plus light AI/systems support come in. They implement proper inventory planning with automated PO triggers, build a dashboard the founder can read in ten minutes, and take over supplier performance and 3PL coordination. <span class="r">The founder moves from daily firefighting to monthly strategic reviews</span> — the operation runs without them in every decision.</p>
  </div>
</div>

<div class="brief avoid-break">
  <h3>Internal — The Model Decision You Must Make</h3>
  <p style="margin-bottom:11px;">There are two honest ways to staff Core at this price, and you cannot run both under one number. <span class="label">Leaner (this document):</span> senior operator genuinely shared at ~8–15 hrs/week, ~1.25–1.75 FTE total, delivery cost ~40–55% of the ~$11.5k midpoint (~$4.5–6.5k/client), premium margin, operator carries 2–3 clients. <span class="label">Heavier:</span> senior operator at 15–25 hrs/week (near-embedded Head of Ops), ~2–2.5 FTE, richer client experience but materially thinner margin, operator carries only 1–2 clients — and at the $9k floor this can consume most of the fee.</p>
  <p style="margin-bottom:0;"><span class="label">Recommendation.</span> Default to the leaner model and use complexity as the lever — a client needing the heavier end of senior time is priced toward $14k or flagged as bordering on a bespoke engagement, not absorbed at the floor. Confirm with Ami which model you are actually committing to before this goes external, and describe only the pod you will genuinely field.</p>
</div></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-icp">
      <div class="doc-banner"><div class="db-kick">07 · Targeting</div><div class="db-title">Ideal Client Profile</div></div>
      <div class="doc-body">
<div class="lead">
  Premium-first US positioning (Operations Command). Two wedges, weighted equally: high-value single brands and PE-backed portfolios. This profile defines who we target, what their operations look like, and the signals we prospect on.
</div>

<h2><span class="tag">Wedge 1</span>High-Value Single Brands</h2>
<p><span class="label">Revenue band:</span> $5M–$30M. Below $5M the brand can't comfortably absorb premium pricing and the operational stakes aren't high enough. This band is defined by a hard reality: only a small minority of DTC brands successfully navigate the transition from $5M founder-led operations to sustained $20M+ scale. Most plateau, grow slowly, or decline. That failure gap is our value proposition.</p>
<p><span class="label">The inflection we sell into:</span> At $5M, the founder's personal operating bandwidth becomes the binding constraint on growth. Three things must change at once — the model shifts from acquisition to retention economics, the team moves from generalists to specialists, and the business needs a financial operating system instead of founder instinct. The founder has been the customer service lead, creative director, media buyer and CEO simultaneously, and can no longer sustain it.</p>
<p><span class="label">What their operations look like:</span> A lean internal team of roughly 5 to 15 people, heavily doubled-up (a CEO who is also the product lead, a head of brand who is also the social manager, an ops person who is also the CS escalation). The defining problem is fragmentation: by $20M a brand often runs 6 to 8 external vendors, each with its own account manager, reporting system and definition of success. On tooling, most $5M brands run 12–15 tools with roughly 40% half-implemented because nothing integrates. That disconnection is the operational wound we close.</p>
<p><span class="label">Business model underneath:</span> Shopify for the owned channel, usually alongside Amazon FBA and increasingly wholesale/retail. Channel diversification is a near-necessity on the road to $20M, which multiplies operational complexity in our favour. Fulfilment is typically outsourced to a 3PL by this size. Highest-value targets: high-AOV / high-margin verticals (premium supplements, luxury beauty, high-end home) where a single margin point is real money, and multi-channel brands where fragmentation is most expensive.</p>
<p><span class="label">Who the buyer is:</span> Founder / CEO, or a VP of Operations / COO where one exists. At the lower end of the band, the founder directly.</p>

<h2><span class="tag">Wedge 2 · Sharpest Single Angle</span>PE-Backed Portfolios</h2>
<p><span class="label">What they are:</span> DTC holding companies and roll-up operators acquiring multiple consumer brands and running them under shared infrastructure. Live examples of the model: Harry's Inc. (namesake plus Flamingo, Headquarters, Cat Person), Win Brands Group (Homesick, Gravity Blanket, QALO), Very Great (multiple brands on one platform). Their operating logic is our pitch already made: rather than building duplicate departments at each brand, the parent builds strong shared departments across all of them.</p>

<div class="insight">
  <h3>Why It's The Strongest Wedge</h3>
  <p>One relationship equals multiple engagements. They already think in terms of paying for operational leverage — it is their entire thesis. Their acquired back-ends are exactly our closed-loop strength: PE consumer firms run buy-and-build, using add-ons to expand assortments and consolidate supply chains, which leaves messy, non-standardised operations across newly-acquired brands. That mess is what we standardise. They are also referral-dense — PE operating partners know other PE operating partners. Note: this same referral density is why delivery must be excellent from client one — in this network a bad experience travels as fast as a good one. The wedge's greatest strength and its sharpest risk are the same fact.</p>
</div>

<p><span class="label">Market activity:</span> Active and consolidating. Audax alone has roughly 180 platform investments and 1,400+ add-ons; Yellow Wood has acquired over 50 brands across its portfolio companies. The 2025–26 pattern is portfolio reshaping through carve-outs and roll-ups, trending toward fewer but larger platform combinations — i.e. bigger portfolios needing exactly our operational standardisation.</p>
<p><span class="label">What their operations look like:</span> Fragmented by definition — each acquired brand arrives with its own systems, 3PL relationships and tooling, and the parent's whole strategy is to centralise. Holding periods run three to seven years, so operational efficiency directly drives the exit multiple. Better ops is not a cost saving to them; it is margin that lifts enterprise value at sale.</p>
<p><span class="label">Who the buyer is:</span> The operating partner or portfolio operations lead at the PE firm, or the CEO / COO of the holding company.</p>

<h2>Convergence — The Signals We Prospect On</h2>
<p>Regardless of wedge, worthwhile targets share observable operational signals:</p>
<ul>
  <li>Revenue $5M+ with visible channel complexity (Shopify + Amazon + wholesale).</li>
  <li>Multi-state exposure triggering the sales-tax nexus problem — worse for high-volume, low-AOV lines.</li>
  <li>Import reliance exposing them to tariff and landed-cost pressure.</li>
  <li>Fragmentation tell: multiple disconnected vendors and a half-implemented tool stack.</li>
  <li>Hiring signals ("Fulfilment Coordinator", "Inventory Manager") and integration signals (e.g. ShipStation) reveal operational setup more reliably than headcount.</li>
</ul>

<div class="callout avoid-break">
  <h3>Critical Boundary — How We Differ From A Premium 3PL</h3>
  <p>In the single-brand wedge, premium 3PLs already use our language: "dedicated team", "senior point of contact", "partnership not transaction". The distinction we must state crisply: a premium 3PL owns the <span class="label">warehouse and shipping</span>. Opevion owns the <span class="label">entire operational backbone across every function and every vendor — including managing that 3PL</span>. We are the layer above them, not a competitor to them. A sharp buyer will ask "how are you different from my premium 3PL?" — the one-line answer is that they run one function, we run the whole operation and coordinate them within it.</p>
</div>

<div class="shortversion avoid-break">
  <h3>The Short Version</h3>
  <p style="margin-bottom:0;">Wedge 1 is $5M–$30M high-margin single brands, run by a stretched founder and 5–15 generalists drowning in 6–8 disconnected vendors, hitting the wall where founder bandwidth caps growth. Wedge 2 is PE holding companies and roll-ups running multiple acquired brands on fragmented back-ends, already sold on paying for centralised operational leverage, with a 3–7 year window where our work lifts their exit multiple. Wedge 2 is sharper: one relationship is many engagements, the buyer is pre-sold on the concept, and it sits squarely in the PE-operator network — but it is also the least forgiving on delivery.</p>
</div></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

    <div class="doc" id="doc-wedge">
      <div class="doc-banner"><div class="db-kick">08 · Strategy</div><div class="db-title">The PE-Portfolio Wedge</div></div>
      <div class="doc-body">
<div class="lead">
  A deeper build on the sharpest single angle in the US premium plan: how to identify and reach PE-backed portfolios, and the core commercial argument that better operations lift the exit multiple. This is the argument a BD partner carries into a PE conversation.
</div>

<h2><span class="tag">Part 1</span>Why This Wedge, Restated Sharply</h2>
<p>A PE operating partner running a consumer portfolio is the ideal Opevion buyer for four structural reasons, not marketing ones:</p>
<ul>
  <li><span class="label">One relationship, many engagements.</span> Sign the operating partner once, and every brand in the portfolio is a potential engagement. The cost of acquiring the relationship is amortised across multiple deployments.</li>
  <li><span class="label">Pre-sold on the concept.</span> Their entire investment thesis is operational leverage — buy under-optimised brands, centralise the back-end, improve margin. We don't have to teach them why centralised operations matter; we only have to prove we're the ones to run it.</li>
  <li><span class="label">Their mess is our strength.</span> Buy-and-build leaves them holding several brands each with its own systems, 3PL, and tooling. Standardising fragmented back-ends into one closed-loop operation is precisely our scope.</li>
  <li><span class="label">Referral-dense.</span> PE operating partners know other PE operating partners. One strong engagement becomes an introduction engine in a way single brands never do.</li>
</ul>

<h2><span class="tag">Part 2</span>Target List Logic</h2>
<p>The target is not "PE firms". It is the specific subset whose structure fits our scope. Build the list by filtering on these layers:</p>

<div class="stepnum"><div class="sn">1</div><div class="st"><span class="label">Firm type.</span> Three shapes qualify: (a) consumer-focused PE firms running buy-and-build in DTC/CPG; (b) DTC holding companies / brand aggregators (Harry's, Win Brands, Very Great and their many smaller equivalents); (c) roll-up and aggregator operators consolidating multiple acquired brands. Named anchors to study and pattern-match against: Audax (175+ platforms, 1,400+ add-ons — the buy-and-build archetype), Yellow Wood (nearly 60 brands acquired), plus the consumer specialists (Monogram, Monomoy, TSG, Verlinvest and similar).</div></div>
<div class="stepnum"><div class="sn">2</div><div class="st"><span class="label">Portfolio composition.</span> Qualify in only if the portfolio holds multiple consumer/DTC brands with physical products and real operational surface area (fulfilment, supplier, CS, multi-channel). Screen out single-asset holdings and pure-software/services portfolios — there's no operational backbone for us to run.</div></div>
<div class="stepnum"><div class="sn">3</div><div class="st"><span class="label">Portfolio stage.</span> The sweet spot is portfolios mid-hold: brands acquired 12–36 months ago, past integration chaos but well before exit prep. Too fresh and the firm is still doing its own diligence-driven cleanup; too close to exit and they won't onboard a new operating partner. Holding periods run 3–7 years, so aim at years one through four.</div></div>
<div class="stepnum"><div class="sn">4</div><div class="st"><span class="label">Operational signal.</span> The strongest single tell that a portfolio needs us is non-standardisation: each brand on different systems, different 3PLs, no shared operational layer. Public signals include separate ops hires per brand, disclosed multi-3PL setups, and post-acquisition "integration" language. A portfolio already running one centralised shared-service team is a weaker target — they've built what we sell.</div></div>

<div class="insight avoid-break">
  <h3>How To Source It In Practice</h3>
  <p>Operational signals beat firmographic databases. Track: PE consumer deal announcements (who just acquired a second or third consumer brand), holding-company portfolio pages, operating-partner LinkedIn profiles, and per-brand operational hiring across a portfolio (a tell that back-ends aren't yet centralised). A supporting SDR can assemble the raw list; the partner qualifies and opens it.</p>
</div>

<h2><span class="tag">Part 3 · The Core Pitch</span>The Exit-Multiple Argument</h2>
<p>This is the argument that makes a PE buyer pay premium without hesitation, because it reframes Opevion from a cost line into a value-creation lever. It must be carried precisely.</p>

<div class="hero-position">
  In PE, enterprise value is a multiple of profit. Add $1 of sustainable EBITDA to a brand trading at 8x, and you have added $8 of enterprise value at exit.
</div>

<p><span class="label">Why operations specifically move the multiple, not just the margin:</span></p>
<ul>
  <li><span class="label">Margin expansion flows straight to EBITDA.</span> Consolidating vendors, cutting the tool sprawl, standardising fulfilment and reducing operational error removes cost. Because it's a permanent structural improvement rather than a one-off, it lifts the profit the multiple is applied to.</li>
  <li><span class="label">De-risking lifts the multiple itself.</span> Buyers pay a higher multiple for a business that runs on systems rather than founder heroics. Diligence re-trades and multiple compression come from exactly the risks we remove: single-supplier exposure, founder-dependency, unreliable data, channel concentration. A standardised, well-documented operation is worth a higher multiple than a fragile one at the same EBITDA.</li>
  <li><span class="label">Portfolio-wide leverage compounds.</span> Applied across a portfolio, one standardised operating system lifts margin and de-risks every brand simultaneously — and improves the story the operating partner tells their fund. We don't just run ops; we make the operating partner look good upward.</li>
</ul>

<div class="callout avoid-break">
  <h3>The Framing Sentence For A PE Conversation</h3>
  <p>"You're not paying us to run operations. You're paying us to convert operational drag into EBITDA and to remove the risks that compress your multiple at exit — across every brand in the portfolio, from one accountable team." That is why premium pricing is trivial to them: a $15–25k/month portfolio engagement is a rounding error against even a single turn of multiple on one brand's EBITDA.</p>
</div>

<h2><span class="tag">Part 4</span>The Motion That Wins It</h2>
<p>This wedge is not won by cold volume. It is won by warm introductions and referral over cold sequences, positioning and authority over outreach volume, and a small number of deep relationships (8–12 clients, not 30). The BD profile that fits is relationship-led and credible in front of PE operators — not a high-volume SDR. One credible intro to a PE operating partner outweighs a thousand cold emails at this level.</p>

<h2 class="avoid-break"><span class="tag">Part 5</span>The Honest Risk</h2>
<p class="avoid-break">Delivery expectation rises with price and with sophistication. PE buyers churn hard and loudly, and their referral density means a bad experience travels through exactly the network we're trying to win. The exit-multiple argument only holds if we genuinely deliver the margin and the de-risking we promise. This wedge is the biggest prize and the least forgiving — it should not be opened until delivery is demonstrably ready for a portfolio standard.</p></div>
      <div class="backtop" data-target="top">↑ Back to top</div>
    </div>

  </div>
</div>

<script>
  // Smooth-scroll navigation for available targets
  function goTo(id){
    const el = document.getElementById(id);
    if(el){ el.scrollIntoView({behavior:'smooth', block:'start'}); }
  }
  document.querySelectorAll('[data-target]').forEach(el=>{
    el.addEventListener('click', ()=>{
      goTo(el.getAttribute('data-target'));
      if(window.innerWidth<=860){ document.querySelector('.sidenav').classList.remove('open'); }
    });
  });

  // Scroll-spy: highlight the active section in the side nav
  const sections = ['top','doc-positioning','doc-method','doc-track','doc-value','doc-pricing','doc-core','doc-icp','doc-wedge'];
  const navLinks = {};
  document.querySelectorAll('.sn-link[data-target]').forEach(l=>{ navLinks[l.getAttribute('data-target')] = l; });
  function onScroll(){
    let current = 'top';
    for(const id of sections){
      const el = document.getElementById(id);
      if(el && el.getBoundingClientRect().top <= 140){ current = id; }
    }
    Object.values(navLinks).forEach(l=>l.classList.remove('active'));
    if(navLinks[current]) navLinks[current].classList.add('active');
  }
  window.addEventListener('scroll', onScroll);
  onScroll();
</script>

</body>
</html>
