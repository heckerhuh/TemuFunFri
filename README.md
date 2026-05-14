<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <link rel="icon" type="image/png" href="TEMUBRO.png">
  <title>Temu FunFri</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    :root {
      --bg: #050814;
      --bg-alt: #0b1022;
      --accent: #4af2c5;
      --accent-soft: rgba(74, 242, 197, 0.15);
      --text: #f5f7ff;
      --muted: #9aa0c6;
      --danger: #ff4b81;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #151b3a 0, #050814 55%, #02030a 100%);
      color: var(--text);
      min-height: 100vh;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: linear-gradient(to bottom, rgba(5, 8, 20, 0.95), rgba(5, 8, 20, 0.7));
      border-bottom: 1px solid rgba(74, 242, 197, 0.15);
    }

    .nav {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0.75rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-size: 0.9rem;
      color: var(--accent);
    }

    .logo-orb {
      width: 26px;
      height: 26px;
      border-radius: 999px;
      background: #4af2c5;
      box-shadow: 0 0 18px rgba(74, 242, 197, 0.8);
    }

    .nav-links {
      display: flex;
      gap: 1.25rem;
      font-size: 0.9rem;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      position: relative;
      padding-bottom: 0.15rem;
      transition: color 0.25s ease;
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 2px;
      background: var(--accent);
      transition: width 0.25s ease;
    }

    .nav-links a:hover { color: var(--text); }
    .nav-links a:hover::after { width: 100%; }

    .nav-cta {
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      border: 1px solid rgba(74, 242, 197, 0.6);
      background: rgba(74, 242, 197, 0.1);
      color: var(--accent);
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      cursor: pointer;
      transition: background 0.25s ease, transform 0.15s ease;
    }

    .nav-cta:hover {
      background: rgba(74, 242, 197, 0.2);
      transform: translateY(-1px);
    }

    main {
      max-width: 1100px;
      margin: 0 auto;
      padding: 1.5rem 1.25rem 3rem;
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(0, 2.2fr);
      gap: 2rem;
    }

    @media (max-width: 900px) {
      main { grid-template-columns: 1fr; }
      .nav-links { display: none; }
    }

    .hero {
      position: relative;
      padding: 1.5rem 1.5rem 1.75rem;
      border-radius: 1.25rem;
      background: linear-gradient(135deg, #050814, #090f23);
      border: 1px solid rgba(74, 242, 197, 0.18);
      overflow: hidden;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.25rem 0.7rem;
      border-radius: 999px;
      background: rgba(5, 8, 20, 0.8);
      border: 1px solid rgba(74, 242, 197, 0.4);
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent);
      margin-bottom: 0.9rem;
    }

    .hero-badge-dot {
      width: 7px;
      height: 7px;
      border-radius: 999px;
      background: var(--accent);
    }

    .hero-title {
      font-size: clamp(2.1rem, 3vw, 2.6rem);
      line-height: 1.1;
      margin-bottom: 0.7rem;
    }

    .hero-title span {
      background: linear-gradient(120deg, var(--accent), var(--danger));
      -webkit-background-clip: text;
      color: transparent;
    }

    .hero-subtitle {
      font-size: 0.95rem;
      color: var(--muted);
      max-width: 32rem;
      margin-bottom: 1.2rem;
    }

    .hero-cta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      align-items: center;
      margin-bottom: 1.4rem;
    }

    .btn-primary {
      padding: 0.6rem 1.4rem;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: #050814;
      background: linear-gradient(120deg, var(--accent), #8af7ff);
      transition: transform 0.15s ease, filter 0.15s ease;
      text-decoration: none;
      display: inline-block;
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      filter: brightness(1.05);
    }

    .btn-ghost {
      padding: 0.6rem 1.1rem;
      border-radius: 999px;
      border: 1px solid rgba(154, 160, 198, 0.6);
      background: rgba(5, 8, 20, 0.7);
      color: var(--muted);
      font-size: 0.85rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      transition: border 0.15s ease, color 0.15s ease, background 0.15s ease;
    }

    .btn-ghost:hover {
      border-color: rgba(74, 242, 197, 0.7);
      color: var(--text);
      background: rgba(11, 16, 34, 0.9);
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
      font-size: 0.8rem;
      color: var(--muted);
    }

    .hero-meta strong { color: var(--text); font-size: 0.9rem; }

    .side-panel { display: flex; flex-direction: column; gap: 1rem; }

    .featured-card {
      position: relative;
      border-radius: 1.1rem;
      padding: 1rem;
      background: linear-gradient(145deg, #050814, #0b1022);
      border: 1px solid rgba(74, 242, 197, 0.18);
      overflow: hidden;
    }

    .featured-tag { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.12em; color: var(--accent); margin-bottom: 0.4rem; }
    .featured-title { font-size: 1.1rem; margin-bottom: 0.3rem; }
    .featured-desc { font-size: 0.85rem; color: var(--muted); margin-bottom: 0.7rem; }

    .featured-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.8rem;
      color: var(--muted);
    }

    .pill {
      padding: 0.2rem 0.6rem;
      border-radius: 999px;
      background: rgba(74, 242, 197, 0.12);
      border: 1px solid rgba(74, 242, 197, 0.4);
      color: var(--accent);
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }

    .game-list {
      border-radius: 1.1rem;
      padding: 0.9rem;
      background: linear-gradient(145deg, #050814, #070b18);
      border: 1px solid rgba(154, 160, 198, 0.25);
    }

    .game-list-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.6rem;
    }

    .game-list-header h2 { font-size: 0.95rem; }
    .game-list-header span { font-size: 0.75rem; color: var(--muted); }

    .game-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.45rem 0.35rem;
      border-radius: 0.7rem;
      cursor: pointer;
      transition: background 0.15s ease, transform 0.15s ease;
    }

    .game-item:hover { background: rgba(11, 16, 34, 0.95); transform: translateY(-1px); }

    .game-main { display: flex; align-items: center; gap: 0.6rem; }

    .game-thumb {
      width: 34px;
      height: 34px;
      border-radius: 0.6rem;
      background: var(--accent);
      flex-shrink: 0;
    }

    .game-text { display: flex; flex-direction: column; gap: 0.05rem; }
    .game-title { font-size: 0.85rem; }
    .game-meta { font-size: 0.7rem; color: var(--muted); }
    .game-tag { font-size: 0.7rem; color: var(--accent); }
    .game-rating { font-size: 0.8rem; color: var(--accent); }
    .game-rating span { color: #ffd76b; margin-right: 0.15rem; }

    .section { margin-top: 2.2rem; grid-column: 1 / -1; }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 1rem;
    }

    .section-header h2 { font-size: 1rem; text-transform: uppercase; letter-spacing: 0.16em; color: var(--muted); }
    .section-header p { font-size: 0.8rem; color: var(--muted); }

    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
    }

    .card {
      border-radius: 1rem;
      padding: 0.9rem;
      background: linear-gradient(145deg, #050814, #070b18);
      border: 1px solid rgba(74, 242, 197, 0.16);
      cursor: pointer;
      transition: transform 0.15s ease, border 0.15s ease;
    }

    .card:hover { transform: translateY(-2px); border-color: rgba(74, 242, 197, 0.5); }
    .card-label { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.12em; color: var(--muted); margin-bottom: 0.4rem; }
    .card-title { font-size: 0.95rem; margin-bottom: 0.3rem; }
    .card-body { font-size: 0.8rem; color: var(--muted); margin-bottom: 0.6rem; }

    .card-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.75rem;
      color: var(--muted);
    }

    footer {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 1.25rem 2rem;
      font-size: 0.75rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      gap: 1rem;
      border-top: 1px solid rgba(154, 160, 198, 0.25);
      padding-top: 1rem;
    }

    @media (max-width: 600px) { footer { flex-direction: column; } }

    .account-info { display: flex; align-items: center; gap: 0.75rem; color: var(--muted); font-size: 0.85rem; }
    .account-label { color: var(--text); font-weight: 600; }

    .hidden { display: none !important; }

    .game-hub {
      grid-column: 1 / -1;
      border-radius: 1.2rem;
      padding: 1.3rem;
      background: linear-gradient(145deg, #050814, #070b18);
      border: 1px solid rgba(74, 242, 197, 0.18);
      margin-top: 1.5rem;
    }

    .game-selector { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 1rem; }

    .game-tab {
      padding: 0.6rem 1rem;
      border-radius: 999px;
      border: 1px solid rgba(154, 160, 198, 0.25);
      background: rgba(11, 16, 34, 0.95);
      color: var(--muted);
      cursor: pointer;
      transition: background 0.15s ease, color 0.15s ease, border 0.15s ease;
    }

    .game-tab.active, .game-tab:hover {
      background: rgba(74, 242, 197, 0.14);
      border-color: rgba(74, 242, 197, 0.45);
      color: var(--text);
    }

    .game-panel { display: grid; gap: 1rem; }

    .game-options {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      align-items: center;
    }

    .game-options label, .game-options span { color: var(--muted); font-size: 0.9rem; }

    .game-options select {
      margin-left: 0.4rem;
      padding: 0.55rem 0.75rem;
      border-radius: 0.85rem;
      border: 1px solid rgba(154, 160, 198, 0.25);
      background: rgba(5, 8, 20, 0.9);
      color: var(--text);
    }

    .snake-canvas, .breakout-canvas, .game-2048-canvas, .pong-canvas, .flappy-canvas, .tetris-canvas {
      width: 100%;
      max-width: 420px;
      border-radius: 1rem;
      background: #050814;
      border: 1px solid rgba(74, 242, 197, 0.2);
    }

    .tic-tac-toe-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 0.45rem;
      max-width: 420px;
    }

    .mine-grid {
      display: grid;
      grid-template-columns: repeat(9, 1fr);
      gap: 1px;
      max-width: 360px;
      background: #c0c0c0;
      padding: 0.5rem;
      border-radius: 0.5rem;
    }

    .mine-cell {
      width: 30px;
      height: 30px;
      background: #c0c0c0;
      border: 1px solid #808080;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      cursor: pointer;
      user-select: none;
    }

    .mine-cell.revealed { background: #e0e0e0; }
    .mine-cell.flagged { background: #ff0000; }

    .pong-canvas, .flappy-canvas, .tetris-canvas, .agar-canvas, .asteroids-canvas, .pacman-canvas,
    .frogger-canvas, .spaceinvaders-canvas, .galaga-canvas, .centipede-canvas,
    .missilecommand-canvas, .mopeio-canvas, .paperio2-canvas {
      width: 100%;
      max-width: 400px;
      border-radius: 1rem;
      background: #000;
      border: 1px solid rgba(74, 242, 197, 0.2);
    }

    .mopeio-canvas, .paperio2-canvas { max-width: 1000px; }

    .tic-cell {
      aspect-ratio: 1;
      background: rgba(11, 16, 34, 0.95);
      border: 1px solid rgba(74, 242, 197, 0.22);
      border-radius: 0.9rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
      color: var(--accent);
      cursor: pointer;
      transition: transform 0.12s ease, background 0.12s ease;
    }

    .tic-cell:hover { transform: translateY(-1px); background: rgba(74, 242, 197, 0.08); }

    .chess-board, .checkers-board, .connectfour-board {
      display: grid;
      grid-template-columns: repeat(8, 1fr);
      gap: 1px;
      max-width: 400px;
      background: #000;
      border: 1px solid rgba(74, 242, 197, 0.2);
      border-radius: 0.5rem;
      overflow: hidden;
    }

    .chess-cell, .checkers-cell, .connectfour-cell {
      aspect-ratio: 1;
      background: #f0d9b5;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
      cursor: pointer;
      transition: background 0.2s ease;
    }

    .chess-cell:nth-child(odd), .checkers-cell:nth-child(odd), .connectfour-cell:nth-child(odd) { background: #b58863; }
    .chess-cell.selected, .checkers-cell.selected, .connectfour-cell.selected { background: rgba(74, 242, 197, 0.5); }

    .battleship-boards { display: flex; gap: 2rem; justify-content: center; }

    .battleship-board {
      display: grid;
      grid-template-columns: repeat(10, 1fr);
      gap: 1px;
      background: #000;
      border: 1px solid rgba(74, 242, 197, 0.2);
      border-radius: 0.5rem;
      overflow: hidden;
    }

    .battleship-cell {
      aspect-ratio: 1;
      background: #1e3a5f;
      border: 1px solid #000;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      cursor: pointer;
      transition: background 0.2s ease;
    }

    .sudoku-board {
      display: grid;
      grid-template-columns: repeat(9, 1fr);
      gap: 1px;
      max-width: 450px;
      background: #000;
      border: 1px solid rgba(74, 242, 197, 0.2);
      border-radius: 0.5rem;
      overflow: hidden;
    }

    .sudoku-cell {
      aspect-ratio: 1;
      background: #fff;
      border: 1px solid #ccc;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
      font-weight: bold;
      cursor: pointer;
    }

    .sudoku-cell.given { background: #f0f0f0; }
    .sudoku-cell.selected { background: rgba(74, 242, 197, 0.3); }

    .mahjong-board {
      display: grid;
      grid-template-columns: repeat(16, 1fr);
      gap: 2px;
      max-width: 600px;
      background: rgba(74, 242, 197, 0.1);
      padding: 1rem;
      border-radius: 0.5rem;
    }

    .mahjong-tile {
      aspect-ratio: 1;
      background: linear-gradient(145deg, #f4a261, #e76f51);
      border-radius: 0.25rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      font-weight: bold;
      color: #fff;
      cursor: pointer;
      transition: transform 0.1s ease;
    }

    .mahjong-tile:hover { transform: translateY(-2px); }

    .solitaire-board { display: flex; flex-direction: column; gap: 1rem; max-width: 800px; }
    .solitaire-row { display: flex; gap: 0.5rem; align-items: flex-start; }

    .card-stack, .card-pile {
      width: 80px;
      height: 112px;
      border-radius: 0.5rem;
      background: rgba(255,255,255,0.1);
      border: 1px solid rgba(74, 242, 197, 0.2);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      position: relative;
    }

    .card {
      width: 70px;
      height: 100px;
      border-radius: 0.25rem;
      background: #fff;
      border: 1px solid #000;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 0.7rem;
      font-weight: bold;
      color: #000;
      position: absolute;
      transition: transform 0.2s ease;
    }

    .card.red { color: #d00; }
    .card.black { color: #000; }

    /* Entry Modal Styles */
    .entry-modal {
      position: fixed;
      inset: 0;
      background: var(--bg);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 100;
      padding: 1.5rem;
      opacity: 1;
      transition: opacity 0.5s ease;
    }

    .entry-modal.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .entry-card {
      text-align: center;
      animation: slideUp 0.5s ease;
    }

    @keyframes slideUp {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .entry-card h1 {
      font-size: 3rem;
      margin-bottom: 1rem;
      background: linear-gradient(120deg, var(--accent), var(--danger));
      -webkit-background-clip: text;
      color: transparent;
    }

    .entry-card p {
      font-size: 1.2rem;
      color: var(--muted);
      margin-bottom: 2rem;
    }

    .spotify-embed {
      margin: 2rem 0;
      display: flex;
      justify-content: center;
    }

    .spotify-embed iframe {
      border-radius: 1rem;
      box-shadow: 0 8px 32px rgba(74, 242, 197, 0.2);
    }

    .agar-canvas, .asteroids-canvas, .missilecommand-canvas { max-width: 800px; }
    .pacman-canvas { max-width: 448px; }
    .frogger-canvas { max-width: 400px; }
    .spaceinvaders-canvas { max-width: 480px; }
    .galaga-canvas { max-width: 384px; }
    .centipede-canvas { max-width: 480px; }
  </style>
</head>
<body>
  <!-- Entry Modal with Spotify -->
  <div class="entry-modal" id="entryModal">
    <div class="entry-card">
      <h1>🎵 Temu FunFri 🎵</h1>
      <p>Click to enter and enjoy Swing Lynn</p>
      <div class="spotify-embed">
        <iframe style="border-radius:12px" src="https://open.spotify.com/embed/track/7qiZfU4dY1lMDE50rF3eKf?utm_source=generator" width="360" height="80" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
      </div>
      <button class="btn-primary" id="enterBtn">Click to Enter</button>
    </div>
  </div>

  <header>
    <div class="nav">
      <div class="logo">
        <div class="logo-orb"></div>
        <span>Temu FunFri</span>
      </div>
      <nav class="nav-links">
        <a href="#featured">Featured</a>
        <a href="#library">Library</a>
        <a href="#community">Community</a>
      </nav>
      <div class="account-info">
        <span class="account-label">Guest</span>
      </div>
      <button class="nav-cta">Sign In</button>
    </div>
  </header>

  <main>
    <div>
      <div class="hero">
        <div class="hero-badge">
          <div class="hero-badge-dot"></div>
          <span>New Games Available</span>
        </div>
        <h1 class="hero-title">Play, Create, <span>Enjoy</span></h1>
        <p class="hero-subtitle">Experience the ultimate gaming platform with hundreds of games at your fingertips.</p>
        <div class="hero-cta-row">
          <button class="btn-primary">Play Now</button>
          <button class="btn-ghost">
            <span>►</span>
            Watch Demo
          </button>
        </div>
        <div class="hero-meta">
          <div><strong>500+</strong> Games</div>
          <div><strong>2.5M</strong> Players</div>
          <div><strong>24/7</strong> Support</div>
        </div>
      </div>

      <section class="section">
        <div class="section-header">
          <h2>Featured Games</h2>
          <p>See all →</p>
        </div>
        <div class="card-grid">
          <div class="card">
            <div class="card-label">Action</div>
            <div class="card-title">Asteroids</div>
            <div class="card-body">Classic space shooting arcade game</div>
            <div class="card-footer">
              <span>★★★★★</span>
              <span>4.8/5</span>
            </div>
          </div>
          <div class="card">
            <div class="card-label">Strategy</div>
            <div class="card-title">Chess</div>
            <div class="card-body">Timeless strategy board game</div>
            <div class="card-footer">
              <span>★★★★★</span>
              <span>4.9/5</span>
            </div>
          </div>
          <div class="card">
            <div class="card-label">Puzzle</div>
            <div class="card-title">2048</div>
            <div class="card-body">Merge tiles to reach 2048</div>
            <div class="card-footer">
              <span>★★★★☆</span>
              <span>4.7/5</span>
            </div>
          </div>
          <div class="card">
            <div class="card-label">Adventure</div>
            <div class="card-title">Snake</div>
            <div class="card-body">Navigate and grow your snake</div>
            <div class="card-footer">
              <span>★★★★★</span>
              <span>4.6/5</span>
            </div>
          </div>
        </div>
      </section>

      <div class="game-hub">
        <h2 style="margin-bottom: 1rem; font-size: 1.2rem;">Game Hub</h2>
        <div class="game-selector" id="gameSelector"></div>
        <div class="game-panel" id="gamePanel"></div>
      </div>
    </div>

    <div class="side-panel">
      <div class="featured-card">
        <div class="featured-tag">Trending</div>
        <div class="featured-title">Super Popular</div>
        <div class="featured-desc">Join thousands playing right now</div>
        <div class="featured-meta">
          <span>👥 12.3K active</span>
          <span class="pill">Hot 🔥</span>
        </div>
      </div>

      <div class="game-list">
        <div class="game-list-header">
          <h2>Top Games</h2>
          <span>This Week</span>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb"></div>
            <div class="game-text">
              <div class="game-title">Asteroids</div>
              <div class="game-meta">Action</div>
            </div>
          </div>
          <div class="game-rating">
            <span>⭐</span>4.8
          </div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb"></div>
            <div class="game-text">
              <div class="game-title">Chess</div>
              <div class="game-meta">Strategy</div>
            </div>
          </div>
          <div class="game-rating">
            <span>⭐</span>4.9
          </div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb"></div>
            <div class="game-text">
              <div class="game-title">2048</div>
              <div class="game-meta">Puzzle</div>
            </div>
          </div>
          <div class="game-rating">
            <span>⭐</span>4.7
          </div>
        </div>
      </div>
    </div>
  </main>

  <footer>
    <div>© 2026 Temu FunFri. All rights reserved.</div>
    <div style="display: flex; gap: 1.5rem;">
      <a href="#" style="color: var(--muted); text-decoration: none;">Privacy</a>
      <a href="#" style="color: var(--muted); text-decoration: none;">Terms</a>
      <a href="#" style="color: var(--muted); text-decoration: none;">Contact</a>
    </div>
  </footer>

  <script>
    // Entry Modal Handler
    const entryModal = document.getElementById('entryModal');
    const enterBtn = document.getElementById('enterBtn');

    enterBtn.addEventListener('click', () => {
      entryModal.classList.add('hidden');
    });

    // Game Hub Setup
    const games = [
      { name: 'Snake', id: 'snake' },
      { name: 'Breakout', id: 'breakout' },
      { name: '2048', id: '2048' },
      { name: 'Pong', id: 'pong' },
      { name: 'Flappy Bird', id: 'flappy' },
      { name: 'Tetris', id: 'tetris' },
      { name: 'Tic Tac Toe', id: 'tic-tac-toe' },
      { name: 'Minesweeper', id: 'minesweeper' },
      { name: 'Chess', id: 'chess' },
      { name: 'Checkers', id: 'checkers' },
      { name: 'Connect Four', id: 'connect-four' },
      { name: 'Battleship', id: 'battleship' },
      { name: 'Sudoku', id: 'sudoku' },
      { name: 'Mahjong', id: 'mahjong' }
    ];

    const gameSelector = document.getElementById('gameSelector');
    const gamePanel = document.getElementById('gamePanel');

    games.forEach((game, index) => {
      const tab = document.createElement('button');
      tab.className = `game-tab ${index === 0 ? 'active' : ''}`;
      tab.textContent = game.name;
      tab.addEventListener('click', () => {
        document.querySelectorAll('.game-tab').forEach(t => t.classList.remove('active'));
        tab.classList.add('active');
        showGame(game.id);
      });
      gameSelector.appendChild(tab);
    });

    function showGame(gameId) {
      gamePanel.innerHTML = '';
      const title = document.createElement('h3');
      title.textContent = games.find(g => g.id === gameId).name;
      title.style.marginBottom = '1rem';
      gamePanel.appendChild(title);

      const gameDiv = document.createElement('div');
      gameDiv.style.padding = '1rem';
      gameDiv.style.backgroundColor = 'rgba(11, 16, 34, 0.5)';
      gameDiv.style.borderRadius = '1rem';
      gameDiv.style.textAlign = 'center';
      gameDiv.textContent = `${games.find(g => g.id === gameId).name} game would load here`;
      gamePanel.appendChild(gameDiv);
    }

    // Initialize with first game
    showGame('snake');
  </script>
</body>
</html>