<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shikha Kumari | MBA Finance Portfolio</title>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --primary: #0f172a;
      --accent: #0284c7;
      --accent-light: #e0f2fe;
      --gold: #d97706;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #334155;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; scroll-behavior: smooth; }
    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    /* Navbar */
    nav {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }
    .logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--primary);
      text-decoration: none;
    }
    .logo span { color: var(--accent); }
    .nav-links {
      display: flex;
      gap: 1.25rem;
      flex-wrap: wrap;
    }
    .nav-links a {
      text-decoration: none;
      color: var(--text);
      font-size: 0.9rem;
      font-weight: 500;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--accent); }

    /* Hero Section */
    header {
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      color: #ffffff;
      padding: 4.5rem 5% 4rem;
      text-align: center;
    }
    .badge {
      display: inline-block;
      background: rgba(2, 132, 199, 0.2);
      color: #7dd3fc;
      border: 1px solid rgba(125, 211, 252, 0.3);
      padding: 0.35rem 1rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
      margin-bottom: 1.2rem;
    }
    header h1 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.2rem, 5vw, 3.2rem);
      margin-bottom: 0.75rem;
      letter-spacing: -0.02em;
    }
    header p {
      max-width: 680px;
      margin: 0 auto 2rem;
      color: #cbd5e1;
      font-size: 1.05rem;
    }
    .hero-btns {
      display: flex;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
    }
    .btn {
      padding: 0.75rem 1.5rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      transition: all 0.2s;
    }
    .btn-primary {
      background: var(--accent);
      color: #ffffff;
    }
    .btn-primary:hover { background: #0369a1; }
    .btn-outline {
      border: 1px solid #475569;
      color: #f8fafc;
    }
    .btn-outline:hover { background: rgba(255,255,255,0.08); }

    /* Stats Bar */
    .stats {
      max-width: 1000px;
      margin: -2rem auto 0;
      padding: 0 5%;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
    }
    .stat-card {
      background: var(--card);
      padding: 1.25rem;
      border-radius: 12px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.06);
      border: 1px solid var(--border);
      text-align: center;
    }
    .stat-card h3 {
      font-size: 1.5rem;
      color: var(--accent);
      font-weight: 700;
    }
    .stat-card p {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 0.2rem;
    }

    /* Sections */
    section {
      max-width: 1000px;
      margin: 0 auto;
      padding: 4rem 5% 1rem;
    }
    .section-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.85rem;
      color: var(--primary);
      margin-bottom: 0.4rem;
    }
    .section-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 2rem;
    }

    /* Grid Cards */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.5rem;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.75rem;
      box-shadow: 0 2px 10px rgba(0,0,0,0.03);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(0,0,0,0.07);
    }
    .tag {
      display: inline-block;
      background: var(--accent-light);
      color: var(--accent);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.25rem 0.65rem;
      border-radius: 6px;
      margin-bottom: 0.75rem;
    }
    .tag-gold {
      background: #fef3c7;
      color: var(--gold);
    }
    .card h3 {
      font-size: 1.15rem;
      color: var(--primary);
      margin-bottom: 0.35rem;
    }
    .meta {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 1rem;
      font-weight: 500;
    }
    .card ul {
      padding-left: 1.15rem;
      font-size: 0.93rem;
      color: var(--text);
    }
    .card li { margin-bottom: 0.5rem; }

    /* Timeline / Experience */
    .exp-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-left: 4px solid var(--accent);
      border-radius: 10px;
      padding: 1.5rem;
      margin-bottom: 1.25rem;
    }
    .exp-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 0.6rem;
    }
    .exp-header h3 { font-size: 1.1rem; color: var(--primary); }
    .exp-header span {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--accent);
      background: var(--accent-light);
      padding: 0.2rem 0.6rem;
      border-radius: 6px;
    }
    .company {
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 0.75rem;
    }
    .exp-item ul { padding-left: 1.15rem; font-size: 0.93rem; }
    .exp-item li { margin-bottom: 0.4rem; }

    /* Skills Pills */
    .skills-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
      margin-top: 0.75rem;
    }
    .skill-pill {
      background: #f1f5f9;
      border: 1px solid var(--border);
      color: var(--primary);
      padding: 0.4rem 0.85rem;
      border-radius: 8px;
      font-size: 0.88rem;
      font-weight: 500;
    }

    /* Footer */
    footer {
      margin-top: 4rem;
      background: var(--primary);
      color: #cbd5e1;
      text-align: center;
      padding: 3rem 5%;
    }
    footer h2 {
      font-family: 'Playfair Display', serif;
      color: #ffffff;
      margin-bottom: 0.5rem;
    }
    .contact-links {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      flex-wrap: wrap;
      margin: 1.5rem 0;
    }
    .contact-links a {
      color: #7dd3fc;
      text-decoration: none;
      font-weight: 500;
    }
    .contact-links a:hover { text-decoration: underline; }
    .copy { font-size: 0.82rem; color: #64748b; margin-top: 1rem; }
  </style>
</head>
<body>

  <!-- Navigation -->
  <nav>
    <a href="#" class="logo">Shikha<span>.</span></a>
    <div class="nav-links">
      <a href="#projects">Projects & Research</a>
      <a href="#experience">Experience</a>
      <a href="#certifications">Certifications</a>
      <a href="#education">Education</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <!-- Hero Section -->
  <header>
    <div class="badge">MBA Candidate (Finance) • Lovely Professional University</div>
    <h1>Shikha Kumari</h1>
    <p>Finance postgraduate with hands-on exposure in corporate financial research, SEBI-registered financial services, client relationship management, and revenue execution.</p>
    <div class="hero-btns">
      <a href="#projects" class="btn btn-primary">Explore Finance Projects</a>
      <a href="https://linkedin.com" target="_blank" class="btn btn-outline">Connect on LinkedIn</a>
    </div>
  </header>

  <!-- Quick Highlights -->
  <div class="stats">
    <div class="stat-card">
      <h3>2.5+ Yrs</h3>
      <p>Corporate & Client Experience</p>
    </div>
    <div class="stat-card">
      <h3>₹31,855</h3>
      <p>Live Project Revenue Generated</p>
    </div>
    <div class="stat-card">
      <h3>3 Certs</h3>
      <p>CFI Finance, Power BI & SQL</p>
    </div>
    <div class="stat-card">
      <h3>7.71 CGPA</h3>
      <p>B.Com (Finance & Banking)</p>
    </div>
  </div>

  <!-- Projects & Research -->
  <section id="projects">
    <h2 class="section-title">Finance Research & Live Projects</h2>
    <p class="section-sub">Applied corporate finance research and live commercial execution.</p>

    <div class="grid-2">
      <div class="card">
        <span class="tag">Corporate Finance Research • Oct 2026</span>
        <h3>Capital Budgeting Analysis: Tata Motors Ltd. vs. Mahindra & Mahindra Ltd.</h3>
        <p class="meta">Comparative Financial Study | Secondary Data Analysis</p>
        <ul>
          <li>Conducted a comparative corporate finance study evaluating capital structure decisions across two leading Indian automotive manufacturers.</li>
          <li>Analyzed multi-year debt-equity trends, interest coverage ratios, and Weighted Average Cost of Capital (WACC).</li>
        </ul>
      </div>

      <div class="card">
        <span class="tag tag-gold">Live Revenue Project • Sep 2026 – Oct 2026</span>
        <h3>Elora — Revenue Generation & Sales Project</h3>
        <p class="meta">Lovely Professional University | 4-Member Team</p>
        <ul>
          <li>Executed go-to-market sales operations for Elora, a jewelry organizer brand, successfully selling 90+ units.</li>
