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
      backdrop-filter: blur(18px);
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
      background: radial-gradient(circle at 30% 20%, #ffffff, #4af2c5 40%, #050814 100%);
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
      transition: color 0.2s ease;
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 2px;
      background: linear-gradient(90deg, var(--accent), var(--danger));
      transition: width 0.2s ease;
      border-radius: 999px;
    }

    .nav-links a:hover { color: var(--text); }
    .nav-links a:hover::after { width: 100%; }

    .nav-cta {
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      border: 1px solid rgba(74, 242, 197, 0.6);
      background: radial-gradient(circle at top left, rgba(74, 242, 197, 0.2), transparent 55%);
      color: var(--accent);
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      cursor: pointer;
      transition: background 0.2s ease, transform 0.1s ease, box-shadow 0.2s ease;
    }

    .nav-cta:hover {
      background: radial-gradient(circle at top left, rgba(74, 242, 197, 0.35), transparent 60%);
      box-shadow: 0 0 18px rgba(74, 242, 197, 0.4);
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
      background: radial-gradient(circle at top left, rgba(74, 242, 197, 0.18), transparent 55%),
                  radial-gradient(circle at bottom right, rgba(255, 75, 129, 0.16), transparent 55%),
                  linear-gradient(135deg, #050814, #090f23);
      border: 1px solid rgba(74, 242, 197, 0.18);
      box-shadow: 0 0 40px rgba(0, 0, 0, 0.9), 0 0 60px rgba(74, 242, 197, 0.12);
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
      box-shadow: 0 0 10px rgba(74, 242, 197, 0.9);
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
      box-shadow: 0 0 18px rgba(74, 242, 197, 0.7);
      transition: transform 0.1s ease, box-shadow 0.15s ease, filter 0.15s ease;
      text-decoration: none;
      display: inline-block;
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 0 26px rgba(74, 242, 197, 0.9);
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

    .btn-ghost span { font-size: 1.1rem; }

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

    .hero-orbit {
      position: absolute;
      right: -40px;
      top: -40px;
      width: 220px;
      height: 220px;
      border-radius: 999px;
      border: 1px dashed rgba(74, 242, 197, 0.3);
      box-shadow: 0 0 40px rgba(74, 242, 197, 0.25);
      opacity: 0.5;
    }

    .hero-orbit::after {
      content: "";
      position: absolute;
      width: 26px;
      height: 26px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffffff, var(--danger) 45%, #050814 100%);
      box-shadow: 0 0 18px rgba(255, 75, 129, 0.9);
      top: 18%;
      left: 8%;
    }

    .side-panel { display: flex; flex-direction: column; gap: 1rem; }

    .featured-card {
      position: relative;
      border-radius: 1.1rem;
      padding: 1rem;
      background: linear-gradient(145deg, #050814, #0b1022);
      border: 1px solid rgba(74, 242, 197, 0.18);
      box-shadow: 0 0 30px rgba(0, 0, 0, 0.9);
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

    .featured-bg-glow {
      position: absolute;
      right: -40px;
      bottom: -40px;
      width: 180px;
      height: 180px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffffff, #4af2c5 40%, #050814 100%);
      opacity: 0.18;
      filter: blur(1px);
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
      transition: background 0.15s ease, transform 0.1s ease;
    }

    .game-item:hover { background: rgba(11, 16, 34, 0.95); transform: translateY(-1px); }

    .game-main { display: flex; align-items: center; gap: 0.6rem; }

    .game-thumb {
      width: 34px;
      height: 34px;
      border-radius: 0.6rem;
      background: radial-gradient(circle at 30% 20%, #ffffff, #4af2c5 40%, #050814 100%);
      box-shadow: 0 0 12px rgba(74, 242, 197, 0.7);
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
      position: relative;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.12s ease, box-shadow 0.15s ease, border 0.15s ease;
    }

    .card:hover { transform: translateY(-2px); box-shadow: 0 0 24px rgba(0, 0, 0, 0.9); border-color: rgba(74, 242, 197, 0.5); }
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

    .card-glow {
      position: absolute;
      right: -40px;
      top: -40px;
      width: 120px;
      height: 120px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffffff, #4af2c5 40%, #050814 100%);
      opacity: 0.12;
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

    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.7);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 1.5rem;
      z-index: 30;
    }

    .force-signin-overlay {
      position: fixed;
      inset: 0;
      background: rgba(5, 8, 20, 0.95);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 28;
      padding: 1.5rem;
    }

    .force-signin-overlay.hidden { display: none; }

    .force-signin-card {
      max-width: 420px;
      width: 100%;
      padding: 1.5rem;
      border-radius: 1.25rem;
      background: rgba(11, 16, 34, 0.95);
      border: 1px solid rgba(74, 242, 197, 0.22);
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.35);
      text-align: center;
    }

    .force-signin-card h2 { margin-bottom: 0.75rem; font-size: 1.4rem; color: var(--accent); }
    .force-signin-card p { margin-bottom: 1.25rem; color: var(--muted); line-height: 1.6; }
    .force-signin-card button { min-width: 160px; }

    .modal {
      width: min(460px, 100%);
      padding: 1.5rem;
      border-radius: 1.25rem;
      background: linear-gradient(145deg, #0c1124, #050814);
      border: 1px solid rgba(74, 242, 197, 0.24);
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.55);
    }

    .modal h2 { margin-bottom: 0.5rem; font-size: 1.3rem; }
    .modal p { margin-bottom: 1rem; color: var(--muted); line-height: 1.5; }
    .modal label { display: grid; gap: 0.35rem; margin-bottom: 1rem; color: var(--text); font-size: 0.85rem; }

    .modal input {
      width: 100%;
      padding: 0.85rem 1rem;
      border-radius: 0.95rem;
      border: 1px solid rgba(154, 160, 198, 0.2);
      background: rgba(255, 255, 255, 0.04);
      color: var(--text);
      font-size: 0.95rem;
    }

    .modal-actions { display: flex; justify-content: flex-end; gap: 0.75rem; flex-wrap: wrap; }

    .hidden { display: none !important; }

    #adminPanel {
      position: fixed;
      top: 72px;
      right: 20px;
      width: min(360px, calc(100% - 32px));
      padding: 1.2rem;
      border-radius: 1.5rem;
      background: rgba(6, 11, 24, 0.92);
      backdrop-filter: blur(22px);
      border: 1px solid rgba(74, 242, 197, 0.24);
      box-shadow: 0 30px 80px rgba(0, 0, 0, 0.55);
      z-index: 35;
      opacity: 0;
      transform: translateY(-24px);
      transition: opacity 0.28s ease, transform 0.28s ease;
      pointer-events: none;
    }

    #adminPanel.open { opacity: 1; transform: translateY(0); pointer-events: auto; }
    #adminPanel h3 { margin-bottom: 0.75rem; font-size: 1.25rem; color: #8df1cb; letter-spacing: 0.04em; text-transform: uppercase; }
    #adminPanel h4 { margin-bottom: 0.5rem; font-size: 0.92rem; color: var(--text); }

    #adminPanel .admin-section {
      display: grid;
      gap: 0.9rem;
      margin-bottom: 1rem;
      padding: 0.9rem;
      border-radius: 1rem;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.06);
    }

    #adminPanel ul { list-style: none; padding: 0; margin: 0; max-height: 120px; overflow-y: auto; }
    #adminPanel li { padding: 0.35rem 0; border-bottom: 1px solid rgba(154, 160, 198, 0.15); font-size: 0.85rem; color: var(--muted); }

    #adminPanel input {
      width: calc(100% - 98px);
      padding: 0.65rem;
      border-radius: 0.85rem;
      border: 1px solid rgba(154, 160, 198, 0.2);
      background: rgba(255, 255, 255, 0.06);
      color: var(--text);
      margin-right: 0.5rem;
    }

    #adminPanel button {
      padding: 0.6rem 1rem;
      border-radius: 0.85rem;
      background: linear-gradient(135deg, #4af2c5, #72d6ff);
      color: #050814;
      border: none;
      cursor: pointer;
      font-size: 0.85rem;
      font-weight: 700;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    #adminPanel button:hover { transform: translateY(-1px); box-shadow: 0 14px 30px rgba(74, 242, 197, 0.22); }

    #adminPanel #closeAdminPanel {
      position: absolute;
      top: 14px;
      right: 14px;
      background: rgba(255, 255, 255, 0.05);
      border: none;
      color: var(--muted);
      font-size: 1.2rem;
      cursor: pointer;
      padding: 0.35rem;
      border-radius: 0.55rem;
      width: auto;
      height: auto;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #adminPanel #closeAdminPanel:hover { color: var(--text); background: rgba(255, 255, 255, 0.1); }

    .nav-admin-toggle {
      background: linear-gradient(135deg, rgba(56, 189, 248, 0.15), rgba(15, 23, 42, 1));
      color: #dbeafe;
      border: 1px solid rgba(74, 242, 197, 0.28);
      padding: 0.5rem 1rem;
      border-radius: 999px;
      cursor: pointer;
      font-weight: 700;
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .nav-admin-toggle:hover { transform: translateY(-1px); box-shadow: 0 14px 28px rgba(74, 242, 197, 0.18); background: rgba(20, 29, 54, 0.98); }
    .nav-admin-toggle.hidden { display: none !important; }

    .game-hub {
      grid-column: 1 / -1;
      border-radius: 1.2rem;
      padding: 1.3rem;
      background: linear-gradient(145deg, #050814, #070b18);
      border: 1px solid rgba(74, 242, 197, 0.18);
      box-shadow: 0 0 32px rgba(0, 0, 0, 0.8);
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
      box-shadow: inset 0 0 30px rgba(74, 242, 197, 0.1);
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
      box-shadow: inset 0 0 30px rgba(74, 242, 197, 0.1);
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
      transition: transform 0.1s ease, box-shadow 0.1s ease;
      box-shadow: 0 2px 4px rgba(0,0,0,0.2);
    }

    .mahjong-tile:hover { transform: translateY(-2px); box-shadow: 0 4px 8px rgba(0,0,0,0.3); }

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

    .milo-sidebar {
      position: fixed;
      left: 0;
      top: 0;
      width: 320px;
      height: 100vh;
      background: var(--bg-alt);
      border-right: 1px solid rgba(74, 242, 197, 0.2);
      z-index: 15;
      transform: translateX(-100%);
      transition: transform 0.3s ease;
      display: flex;
      flex-direction: column;
    }

    .milo-sidebar.open { transform: translateX(0); }

    .milo-header {
      display: flex;
      align-items: center;
      padding: 1rem;
      border-bottom: 1px solid rgba(74, 242, 197, 0.2);
      background: var(--bg);
    }

    .milo-avatar {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: #f8fafc;
      color: #4b5563;
      filter: grayscale(1);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
      margin-right: 0.75rem;
    }

    .milo-info h3 { margin: 0; font-size: 1rem; color: var(--text); }
    .milo-info span { font-size: 0.8rem; color: var(--muted); }

    .milo-toggle {
      margin-left: auto;
      background: none;
      border: none;
      color: var(--text);
      font-size: 1.5rem;
      cursor: pointer;
      padding: 0.25rem;
      border-radius: 0.25rem;
      transition: background 0.2s ease;
    }

    .milo-toggle:hover { background: var(--accent-soft); }

    .milo-chat { flex: 1; display: flex; flex-direction: column; padding: 1rem; }

    .milo-messages {
      flex: 1;
      overflow-y: auto;
      margin-bottom: 1rem;
      max-height: calc(100vh - 200px);
    }

    .milo-message {
      margin-bottom: 0.5rem;
      padding: 0.5rem;
      border-radius: 0.5rem;
      background: var(--accent-soft);
      color: var(--text);
      max-width: 80%;
    }

    .milo-message.milo { background: var(--accent); color: var(--bg); margin-left: auto; text-align: right; }

    .milo-input {
      width: 100%;
      padding: 0.5rem;
      border: 1px solid rgba(74, 242, 197, 0.2);
      border-radius: 0.5rem;
      background: var(--bg);
      color: var(--text);
      font-size: 0.9rem;
    }

    .milo-input:focus { outline: none; border-color: var(--accent); box-shadow: 0 0 0 2px rgba(74, 242, 197, 0.2); }

    main { transition: margin-left 0.3s ease; }
    main.sidebar-open { margin-left: 320px; }

    .nav-milo-toggle {
      background: #f3f4f6;
      color: #111827;
      border: none;
      padding: 0.5rem 1rem;
      border-radius: 0.5rem;
      cursor: pointer;
      font-weight: 600;
      transition: background 0.2s ease, color 0.2s ease;
      filter: grayscale(1);
    }

    .nav-milo-toggle:hover { background: #e5e7eb; color: #111827; }

    .game-meta { color: var(--muted); font-size: 0.85rem; line-height: 1.5; }

    .agar-canvas, .asteroids-canvas, .missilecommand-canvas { max-width: 800px; }
    .pacman-canvas { max-width: 448px; }
    .frogger-canvas { max-width: 400px; }
    .spaceinvaders-canvas { max-width: 480px; }
    .galaga-canvas { max-width: 384px; }
    .centipede-canvas { max-width: 480px; }
  </style>
</head>
<body>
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
      <button class="nav-admin-toggle hidden" id="navAdminToggle">🛡️ Admin</button>
      <button class="nav-milo-toggle" id="navMiloToggle">🤖 Milo</button>
      <button class="nav-cta">Sign In</button>
    </div>
  </header>

  <!-- Milo AI Sidebar -->
  <aside class="milo-sidebar" id="miloSidebar">
    <div class="milo-header">
      <div class="milo-avatar">🤖</div>
      <div class="milo-info">
        <h3>Milo</h3>
        <span>Your AI Guide</span>
      </div>
      <button class="milo-toggle" id="miloToggle">×</button>
    </div>
    <div class="milo-chat">
      <div class="milo-messages" id="miloMessages"></div>
      <input type="text" id="miloInput" placeholder="Ask Milo..." class="milo-input">
    </div>
  </aside>

  <div class="modal-overlay hidden" id="signInModal">
    <div class="modal">
      <h2>Sign In to NovaCore</h2>
      <p>Enter a username and password to sign in or create a new account in this browser.</p>
      <form id="signInForm">
        <label>
          Username
          <input type="text" id="usernameInput" required autocomplete="username" />
        </label>
        <label>
          Password
          <input type="password" id="passwordInput" required autocomplete="current-password" />
        </label>
        <div class="modal-actions">
          <button type="submit" class="btn-primary">Sign In / Register</button>
          <button type="button" class="btn-ghost" id="closeModal">Cancel</button>
        </div>
      </form>
    </div>
  </div>

  <div class="force-signin-overlay hidden" id="forceSignInOverlay">
    <div class="force-signin-card">
      <h2>Sign in required</h2>
      <p>You must sign in to access NovaCore games and chat features.</p>
      <button class="btn-primary" id="forceSignInButton">Sign In</button>
    </div>
  </div>

  <main>
    <section class="hero">
      <div class="hero-badge">
        <div class="hero-badge-dot"></div>
        GAME HUB • PLAY NOW
      </div>
      <h1 class="hero-title">
        Play awesome <span>games online</span> for free.
      </h1>
      <p class="hero-subtitle">
        Enjoy classic and modern games right in your browser. No downloads needed! NOTICE- games with emojis have been updated significantly.
      </p>
      <div class="hero-cta-row">
        <button id="playFeatured" class="btn-primary">Play Featured Game</button>
        <button class="btn-ghost"><span>▶</span> Watch trailer</button>
      </div>
      <div class="hero-meta">
        <div><strong>6</strong><br />players online</div>
        <div><strong>+1</strong><br />new clips today (who would even clip this bruh)</div>
        <div><strong>Season 01</strong><br />ends in 12d</div>
      </div>
      <div class="hero-orbit"></div>
    </section>

    <aside class="side-panel">
      <div class="featured-card" id="featured">
        <div class="featured-tag">Featured drop</div>
        <div class="featured-title">Google Snake</div>
        <div class="featured-desc">Classic browser snake now playable inside the NovaCore game hub.</div>
        <div class="featured-meta">
          <span class="pill">Browser</span>
          <span>Web • Keyboard</span>
        </div>
        <div class="featured-bg-glow"></div>
      </div>

      <div class="game-list">
        <div class="game-list-header">
          <h2>Trending now</h2>
          <span>Popular browser games</span>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb"></div>
            <div class="game-text">
              <div class="game-title">Google Snake</div>
              <div class="game-meta">Classic arcade • Reflex challenge</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.9</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #ff4b81 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Idle Breakout</div>
              <div class="game-meta">Brick breaker • Casual upgrade</div>
            </div>
          </div>
          <div class="game-tag">Play now</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #7b5cff 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">2048</div>
              <div class="game-meta">Puzzle • Number merge</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.7</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #4af2c5 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Agar.io</div>
              <div class="game-meta">Multiplayer • Grow and survive</div>
            </div>
          </div>
          <div class="game-tag">Popular</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #ffd700 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Pong</div>
              <div class="game-meta">Classic • Two-player paddle</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.6</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #f9a825 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Basketball</div>
              <div class="game-meta">Sports • Basket Random</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.7</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #e74c3c 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Roblox</div>
              <div class="game-meta">Adventure • Build & explore</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.8</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #ff6b6b 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Minesweeper</div>
              <div class="game-meta">Puzzle • Mine avoidance</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.5</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #4ecdc4 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Flappy Bird</div>
              <div class="game-meta">Arcade • Tap to fly</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.8</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #45b7d1 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Tetris</div>
              <div class="game-meta">Puzzle • Block stacking</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.9</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #f7dc6f 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Asteroids</div>
              <div class="game-meta">Arcade • Space shooter</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.4</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #bb8fce 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Pac-Man</div>
              <div class="game-meta">Arcade • Maze chaser</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.7</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #d7bde2 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Chess</div>
              <div class="game-meta">Strategy • Board game</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.8</div>
        </div>
        <div class="game-item">
          <div class="game-main">
            <div class="game-thumb" style="background: radial-gradient(circle at 30% 20%, #ffffff, #a3e4d7 40%, #050814 100%);"></div>
            <div class="game-text">
              <div class="game-title">Solitaire</div>
              <div class="game-meta">Card • Patience game</div>
            </div>
          </div>
          <div class="game-rating"><span>★</span> 4.6</div>
        </div>
      </div>
    </aside>

    <section class="game-hub" id="games">
      <div class="section-header">
        <h2>Games Hub</h2>
        <p>Play actual mini-games in the browser. Sign in to save your account and unlock the full hub.</p>
      </div>

      <div class="game-selector">
        <button type="button" class="game-tab active" data-game="snake">Google Snake</button>
        <button type="button" class="game-tab active" data-game="mathv2">👽 Mathv2</button>
        <button type="button" class="game-tab" data-game="minecraft">🎮 Minecraft</button>
        <button type="button" class="game-tab" data-game="basketball">🏀 Basketball</button>
        <button type="button" class="game-tab" data-game="driftboss">🚗 DriftBoss</button>
        <button type="button" class="game-tab" data-game="clustertruck">✅ Cluster Truck</button>
        <button type="button" class="game-tab" data-game="blooket">📚 Blooket</button>
        <button type="button" class="game-tab" data-game="roblox">🟥 Roblox</button>
        <button type="button" class="game-tab" data-game="ovo">👌 OVO</button>
        <button type="button" class="game-tab" data-game="supermario">🎩 Super Mario 64</button>
        <button type="button" class="game-tab" data-game="freerider">🚲 FreeRider</button>
        <button type="button" class="game-tab" data-game="geometrydash">🔵 Geometry Dash</button>        
        <button type="button" class="game-tab" data-game="breakout">Idle Breakout</button>
        <button type="button" class="game-tab" data-game="tinyfishing">🎣 TinyFishing</button>
        <button type="button" class="game-tab" data-game="tictactoe">Tic Tac Toe</button>
        <button type="button" class="game-tab" data-game="2048">2048</button>
        <button type="button" class="game-tab" data-game="pong">Pong</button>
        <button type="button" class="game-tab" data-game="minesweeper">Minesweeper</button>
        <button type="button" class="game-tab" data-game="flappybird">🐦 Flappy Bird</button>
        <button type="button" class="game-tab" data-game="tetris">Tetris</button>
         <button type="button" class="game-tab" data-game="pacman">✅ Pac-Man</button>
        

      </div>

      <div class="game-panel">

        <!-- Generic fallback game box -->
        <div class="game-box hidden" id="genericGameBox">
          <div class="game-options">
            <span id="genericGameTitle">NovaCore Mini Challenge</span>
            <button type="button" class="btn-primary" id="genericGameStart">Start</button>
          </div>
          <canvas id="genericGameCanvas" width="800" height="600" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas>
          <p class="game-meta" id="genericGameInstructions">Select a game and press start for an instant playable challenge.</p>
          <p class="game-meta" id="genericGameInfo"></p>
        </div>

        <!-- Snake -->
        <div class="game-box" id="snakeGame">
          <div class="game-options">
            <label>Speed
              <select id="snakeSpeed">
                <option value="180">Slow</option>
                <option value="120" selected>Normal</option>
                <option value="80">Fast</option>
              </select>
            </label>
            <label>Grid
              <select id="snakeSize">
                <option value="14">Small</option>
                <option value="18" selected>Medium</option>
                <option value="22">Large</option>
              </select>
            </label>
            <button type="button" class="btn-primary" id="snakeStart">Start Google Snake</button>
          </div>
          <div class="game-meta" id="snakeScore">Score: 0</div>
          <canvas id="snakeCanvas" width="420" height="420" class="snake-canvas"></canvas>
          <p class="game-meta">Use the arrow keys to move. Collect food while avoiding walls and yourself.</p>
        </div>
        
        <!-- ✅ Mathv2 — iframe linking to roblos.html -->
        <div class="game-box hidden" id="mathv2Game">
          <div class="game-options">
            <span>🟥 Mathv2</span>
            <a href="Games.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="Games.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Mathv2 — build, explore, and play. Open in a new tab for the best experience.</p>
        </div>

        <!-- Minecraft -->
        <div class="game-box hidden" id="minecraftGame">
          <div class="game-options">
            <span>EaglercraftX 1.8 WASM-GC</span>
            <a href="EaglercraftX_1.8_WASM-GC_Offline_Download.html" target="_blank" class="btn-primary">Open in New Tab If Crashed</a>
          </div>
          <iframe id="minecraftIframe" src="EaglercraftX_1.8_WASM-GC_Offline_Download.html" style="width:100%;height:600px;border:none;background:black;"></iframe>
          <p class="game-meta">Minecraft 1.8 — Use mouse to look, WASD to move, Space to jump. Press ESC for menu.</p>
        </div>

        <!-- Basketball -->
        <div class="game-box hidden" id="basketballGame">
          <div class="game-options">
            <span>Basket Random</span>
            <a href="Basketball.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="ball.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Basket Random — use arrow keys or tap to play. Open in a new tab for best experience.</p>
        </div>

        <!-- DriftBoss -->
        <div class="game-box hidden" id="driftbossGame">
          <div class="game-options">
            <span>🚗 DriftBoss</span>
            <a href="driftboss.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="driftboss.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">DriftBoss — use arrow keys or tap to play. Open in a new tab for best experience.</p>
        </div>

        <!-- Cluster Truck -->
        <div class="game-box hidden" id="clustertruckGame">
          <div class="game-options">
            <span>🚗 Cluster Truck</span>
            <a href="ClusterTruck.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="ClusterTruck.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Cluster Truck — use arrow keys or tap to play. Open in a new tab for best experience.</p>
        </div>

        <!-- Blooket -->
        <div class="game-box hidden" id="blooketGame">
          <div class="game-options">
            <span>Blooket</span>
            <a href="blooket.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="blooket.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Blooket — use arrow keys or tap to play. Open in a new tab for best experience.</p>
        </div>

        <!-- ✅ ROBLOX — iframe linking to roblos.html -->
        <div class="game-box hidden" id="robloxGame">
          <div class="game-options">
            <span>🟥 Roblox</span>
            <a href="roblos.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="roblos.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Roblox — build, explore, and play. Open in a new tab for the best experience.</p>
        </div>

        <!-- ✅ OVO — iframe linking to ovo.html -->
        <div class="game-box hidden" id="ovoGame">
          <div class="game-options">
            <span>👌d OVO</span>
            <a href="OVO.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="OVO.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">OVO —  explore, and play. Open in a new tab for the best experience.</p>
        </div>

        <!-- ✅ SuperMario — iframe linking to roblos.html -->
        <div class="game-box hidden" id="supermarioGame">
          <div class="game-options">
            <span>🎩 Super Mario 64</span>
            <a href="SuperMario.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="SuperMario.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Super Mario 64 — build, explore, and play. Open in a new tab for the best experience.</p>
        </div>

        <!-- ✅ freerider — iframe linking to FreeRiderJumps.html -->
        <div class="game-box hidden" id="freeriderGame">
          <div class="game-options">
            <span>🚲 FreeRider</span>
            <a href="FreeRiderJumps.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="FreeRiderJumps.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">FreeRider — build, explore, and play. Open in a new tab for the best experience.</p>
        </div>

        <!-- ✅ TinyFishing — iframe linking to tiny.html -->
        <div class="game-box hidden" id="tinyfishingGame">
          <div class="game-options">
            <span>� TinyFishing</span>
            <a href="tiny.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="tiny.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">TinyFishing — cast your line and fish.</p>
        </div>

        <!-- ✅ geometry — iframe linking to Geometry.html -->
        <div class="game-box hidden" id="geometrydashGame">
          <div class="game-options">
            <span>🔵 Geometry Dash</span>
            <a href="Geometry.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="Geometry.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Geometry Dash — build, explore, and play. Open in a new tab for the best experience.</p>
        </div>

        <!-- Breakout -->
        <div class="game-box hidden" id="breakoutGame">
          <div class="game-options">
            <label>Difficulty
              <select id="breakoutSpeed">
                <option value="16">Easy</option>
                <option value="12" selected>Normal</option>
                <option value="8">Hard</option>
              </select>
            </label>
            <button type="button" class="btn-primary" id="breakoutStart">Start Idle Breakout</button>
          </div>
          <div class="game-meta" id="breakoutScore">Score: 0</div>
          <div class="game-meta" id="breakoutLives">Lives: 3</div>
          <canvas id="breakoutCanvas" width="420" height="280" class="breakout-canvas"></canvas>
          <p class="game-meta">Use left / right arrows to move the paddle. Break all bricks before you run out of lives.</p>
        </div>

        <!-- Tic Tac Toe -->
        <div class="game-box hidden" id="tictactoeGame">
          <div class="game-options">
            <span id="ticStatus">X turn</span>
            <button type="button" class="btn-primary" id="ticReset">Reset Board</button>
          </div>
          <div class="tic-tac-toe-grid" id="ticBoard">
            <button type="button" class="tic-cell" data-index="0"></button>
            <button type="button" class="tic-cell" data-index="1"></button>
            <button type="button" class="tic-cell" data-index="2"></button>
            <button type="button" class="tic-cell" data-index="3"></button>
            <button type="button" class="tic-cell" data-index="4"></button>
            <button type="button" class="tic-cell" data-index="5"></button>
            <button type="button" class="tic-cell" data-index="6"></button>
            <button type="button" class="tic-cell" data-index="7"></button>
            <button type="button" class="tic-cell" data-index="8"></button>
          </div>
          <p class="game-meta">Click a square to place X or O. First to get three in a row wins.</p>
        </div>

        <!-- 2048 -->
        <div class="game-box hidden" id="2048Game">
          <div class="game-options">
            <span id="score2048">Score: 0</span>
            <button type="button" class="btn-primary" id="game2048Reset">New Game</button>
          </div>
          <canvas id="game2048Canvas" width="420" height="420" class="game-2048-canvas"></canvas>
          <p class="game-meta">Use arrow keys to slide tiles. Merge same numbers to reach 2048.</p>
        </div>

        <!-- Pong -->
        <div class="game-box hidden" id="pongGame">
          <div class="game-options">
            <span id="pongScore">Player: 0 - AI: 0</span>
            <button type="button" class="btn-primary" id="pongStart">Start Pong</button>
            <button type="button" class="btn-primary" id="pongReset">Reset Game</button>
          </div>
          <canvas id="pongCanvas" width="400" height="300" class="pong-canvas"></canvas>
          <p class="game-meta">Move paddle with up/down arrows. Bounce ball past opponent.</p>
        </div>

        <!-- Minesweeper -->
        <div class="game-box hidden" id="minesweeperGame">
          <div class="game-options">
            <span id="mineStatus">Mines: 10</span>
            <button type="button" class="btn-primary" id="mineStart">Start Minesweeper</button>
            <button type="button" class="btn-primary" id="mineReset">New Game</button>
          </div>
          <div class="mine-grid" id="mineBoard"></div>
          <p class="game-meta">Left click to reveal, right click to flag. Avoid mines.</p>
        </div>

       <!-- ✅ flappy — iframe linking to Geometry.html -->
        <div class="game-box hidden" id="flappybirdGame">
          <div class="game-options">
            <span>🐦 Flappy Bird</span>
            <a href="flappy.html" target="_blank" class="btn-primary">Open in New Tab</a>
          </div>
          <iframe src="flappy.html" style="width:100%;height:600px;border:none;background:black;border-radius:0.75rem;"></iframe>
          <p class="game-meta">Flappy Bird — avoid pipes and don't hit the ground. Open in a new tab for the best experience.</p>
        </div>


        <!-- Stub game boxes for remaining tabs -->
        <div class="game-box hidden" id="doodlejumpGame"><span id="jumpScore">Score: 0</span><canvas id="jumpCanvas" width="400" height="600" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Jump up and avoid monsters!</p></div>
        <div class="game-box hidden" id="flappyfishGame"><span id="fishScore">Score: 0</span><canvas id="fishCanvas" width="400" height="600" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Flap your fish through the ocean!</p></div>
        <div class="game-box hidden" id="brickbreakerGame"><span id="brickScore">Score: 0</span><canvas id="brickCanvas" width="400" height="500" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Break all the bricks!</p></div>
        <div class="game-box hidden" id="ballrollGame"><span id="rollScore">Score: 0</span><canvas id="rollCanvas" width="400" height="600" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Guide the ball to the goal!</p></div>
        <div class="game-box hidden" id="jumperGame"><span id="jumperScore">Score: 0</span><canvas id="jumperCanvas" width="400" height="600" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Jump higher and higher!</p></div>
        <div class="game-box hidden" id="goaltenderGame"><span>Score: 0</span><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="quickdrawGame"><span id="drawScore">Score: 0</span><canvas id="drawCanvas" width="500" height="500" style="width:100%;max-width:500px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><button type="button" class="btn-primary" id="drawStart">Start</button><p class="game-meta">Draw quickly to match the target!</p></div>
        <div class="game-box hidden" id="whackmoleGame"><span id="moleScore">Score: 0</span><div id="moleBoard" style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:20px;"></div><button type="button" class="btn-primary" id="moleStart">Start</button><p class="game-meta">Whack the moles as they pop up!</p></div>
        <div class="game-box hidden" id="bouncingballGame"><span id="bounceScore">Score: 0</span><canvas id="bounceCanvas" width="400" height="500" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Keep the ball bouncing!</p></div>
        <div class="game-box hidden" id="pinballGame"><span>Score: 0</span><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="memoryGame"><button type="button" class="btn-primary" id="memoryStart">Start</button><div id="memoryGrid" style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:20px;"></div><p class="game-meta">Find matching pairs of cards!</p></div>
        <div class="game-box hidden" id="simonGame"><span id="simonScore">Level: 1</span><div id="simonBoard" style="display:grid;grid-template-columns:repeat(2,1fr);gap:20px;margin:20px;width:300px;"></div><button type="button" class="btn-primary" id="simonStart">Start</button><p class="game-meta">Repeat the light pattern!</p></div>
        <div class="game-box hidden" id="wordchainGame"><div id="wordChain" style="margin:20px;"></div><button type="button" class="btn-primary" id="chainStart">Next</button><p class="game-meta">Form chains of related words!</p></div>
        <div class="game-box hidden" id="numberguessGame"><div id="numGuess" style="margin:20px;font-size:1.2em;"></div><button type="button" class="btn-primary" id="numStart">New Game</button><p class="game-meta">Guess the secret number!</p></div>
        <div class="game-box hidden" id="hangmanGame"><div id="hangmanBoard" style="margin:20px;"></div><button type="button" class="btn-primary" id="hangmanStart">New Game</button><p class="game-meta">Guess the word before you run out of lives!</p></div>
        <div class="game-box hidden" id="wordleGame"><div id="wordleBoard" style="margin:20px;"></div><button type="button" class="btn-primary" id="wordleStart">New Game</button><p class="game-meta">Guess the word in 6 tries!</p></div>
        <div class="game-box hidden" id="slidingGame"><div id="slidingBoard" style="display:grid;grid-template-columns:repeat(4,1fr);gap:5px;margin:20px;"></div><button type="button" class="btn-primary" id="slidingStart">Start</button><p class="game-meta">Slide tiles to arrange them in order!</p></div>
        <div class="game-box hidden" id="matchingGame"><button type="button" class="btn-primary" id="matchStart">Start</button><div id="matchBoard" style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:20px;"></div><p class="game-meta">Match identical images!</p></div>
        <div class="game-box hidden" id="dotsGame"><canvas id="dotsCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Connect dots to form patterns!</p></div>
        <div class="game-box hidden" id="reactionGame"><span id="reactionResult">Ready? Click when you see green!</span><button type="button" class="btn-primary" id="reactionBtn" style="width:200px;height:200px;margin:20px;font-size:2em;">CLICK!</button><p class="game-meta">Test your reaction time!</p></div>
        <div class="game-box hidden" id="colormatchGame"><button type="button" class="btn-primary" id="colorStart">Start</button><div id="colorGrid" style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:20px;"></div><p class="game-meta">Match the colors!</p></div>
        <div class="game-box hidden" id="mazeGame"><canvas id="mazeCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><button type="button" class="btn-primary" id="mazeStart">Start New Maze</button><p class="game-meta">Escape the maze!</p></div>
        <div class="game-box hidden" id="blockpuzzleGame"><span id="blockScore">Score: 0</span><div id="blockBoard" style="display:grid;grid-template-columns:repeat(6,1fr);gap:5px;margin:20px;height:300px;"></div><p class="game-meta">Place blocks to clear rows and columns!</p></div>
        <div class="game-box hidden" id="linepuzzleGame"><span id="lineScore">Moves: 0</span><canvas id="lineCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Connect lines to solve puzzles!</p></div>
        <div class="game-box hidden" id="tileblastGame"><span id="blastScore">Score: 0</span><div id="blastBoard" style="display:grid;grid-template-columns:repeat(5,1fr);gap:5px;margin:20px;"></div><p class="game-meta">Blast matching tiles!</p></div>
        <div class="game-box hidden" id="islandminesGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="gridmatchGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="blackjackGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="pokerGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="memorycardsGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="cardflipGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="highcardGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="warGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="go-fishGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="towersGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="knightsmoveGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="dominoesGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="towerdefenseGame"><span id="towerScore">Wave: 1</span><canvas id="towerCanvas" width="800" height="600" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Build towers to defend your base!</p></div>
        <div class="game-box hidden" id="pathfinderGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="linesofactionGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="bowlingGame"><span id="bowlScore">Score: 0</span><canvas id="bowlCanvas" width="600" height="400" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Bowling - knock down pins!</p></div>
        <div class="game-box hidden" id="tennisGame"><span id="tennisScore">Score: 0-0</span><canvas id="tennisCanvas" width="800" height="400" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Play tennis against AI!</p></div>
        <div class="game-box hidden" id="soccerGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="baseballGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="golfGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="poolGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="archeryGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="carraceGame"><span id="raceScore">Speed: 0</span><canvas id="raceCanvas" width="800" height="600" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Race car - avoid obstacles!</p></div>
        <div class="game-box hidden" id="dineraceGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="bikeraceGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="spaceshipGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="driftkingGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="jetpackGame"><span id="jetScore">Score: 0</span><canvas id="jetCanvas" width="800" height="600" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Fly with jetpack and collect coins!</p></div>
        <div class="game-box hidden" id="platformerGame"><span id="platScore">Level: 1</span><canvas id="platCanvas" width="800" height="400" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Jump through platforms to reach the flag!</p></div>
        <div class="game-box hidden" id="runnerGame"><span id="runnerScore">Distance: 0</span><canvas id="runnerCanvas" width="800" height="400" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Run and jump to avoid obstacles!</p></div>
        <div class="game-box hidden" id="shooterGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="zombieGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="knightGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="archerGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="bombsGame"><span id="bombScore">Score: 0</span><canvas id="bombCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Classic Bomber game - destroy blocks!</p></div>
        <div class="game-box hidden" id="defenderGame"><span id="defScore">Score: 0</span><canvas id="defCanvas" width="800" height="600" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Defend your planet!</p></div>
        <div class="game-box hidden" id="qbertGame"><span id="qbertScore">Score: 0</span><canvas id="qbertCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Q*Bert - hop on cubes!</p></div>
        <div class="game-box hidden" id="donkeykongGame"><span id="dkScore">Level: 1</span><canvas id="dkCanvas" width="700" height="400" style="width:100%;max-width:700px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Donkey Kong - climb and avoid!</p></div>
        <div class="game-box hidden" id="joustGame"><span id="joustScore">Score: 0</span><canvas id="joustCanvas" width="800" height="400" style="width:100%;max-width:800px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Joust against enemies!</p></div>
        <div class="game-box hidden" id="tempestGame"><span id="tempestScore">Score: 0</span><canvas id="tempestCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Tempest - tunnel shooter!</p></div>
        <div class="game-box hidden" id="digdugGame"><span id="digScore">Score: 0</span><canvas id="digCanvas" width="600" height="600" style="width:100%;max-width:600px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Dig through the ground!</p></div>
        <div class="game-box hidden" id="pengoGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="millipedeGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="2048eGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="flappyGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="bounceGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="clickGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="idleGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="mergeGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="snake2Game"><span id="snake2Score">Score: 0</span><canvas id="snake2Canvas" width="400" height="400" style="width:100%;max-width:400px;border-radius:1rem;background:#050814;border:1px solid rgba(74,242,197,0.2);"></canvas><p class="game-meta">Classic snake! Eat food and grow.</p></div>
        <div class="game-box hidden" id="squashGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="pumpGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="jumpGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="climbGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="dashGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="collectGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="surgeGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="swipeGame"><p class="game-meta">Coming soon!</p></div>
        <div class="game-box hidden" id="touchpairGame"><p class="game-meta">Coming soon!</p></div>

      </div>
    </section>

    <section class="section" id="library">
      <div class="section-header">
        <h2>Discover</h2>
        <p>Great picks from the Temu FunFri community.</p>
      </div>
      <div class="card-grid">
        <article class="card">
          <div class="card-label">Playlist</div>
          <div class="card-title">Tactical nights</div>
          <p class="card-body">Competitive strategy games that test your thinking and skills.</p>
          <div class="card-footer">
            <span>9 games • Avg rating 4.6</span>
            <span>View list →</span>
          </div>
          <div class="card-glow"></div>
        </article>
        <article class="card">
          <div class="card-label">Spotlight</div>
          <div class="card-title">Solo story gems</div>
          <p class="card-body">Fun story-based games you can play at your own pace.</p>
          <div class="card-footer">
            <span>6 campaigns</span>
            <span>Start journey →</span>
          </div>
          <div class="card-glow"></div>
        </article>
        <article class="card" id="community">
          <div class="card-label">Community</div>
          <div class="card-title">Clip of the week</div>
          <p class="card-body">An amazing moment from a player who did something incredible in one of our games.</p>
          <div class="card-footer">
            <span>3.2k upvotes</span>
            <span>Watch clip →</span>
          </div>
          <div class="card-glow"></div>
        </article>
      </div>
    </section>
  </main>

  <footer>
    <span>© 2026 NovaCore Gaming Hub</span>
    <span>Made for players who stay up "just one more match".</span>
  </footer>

  <script>
    const featuredTitle = document.querySelector(".featured-title");
    const featuredDesc = document.querySelector(".featured-desc");

    const gameData = {
      "Google Snake": "Classic browser snake gameplay with smooth controls and responsive movement.",
      "Idle Breakout": "Break bricks, earn points, and keep the ball bouncing with fast action.",
      "2048": "Slide numbered tiles to merge them into bigger values and hit 2048.",
      "Agar.io": "Grow your cell by eating pellets while avoiding bigger opponents.",
      "Pong": "Classic two-player paddle game with simple controls and endless fun.",
      "Minesweeper": "Uncover mines without exploding in this logic-based puzzle game.",
      "Flappy Bird": "Tap to flap and navigate through pipes in this addictive arcade game.",
      "Tetris": "Arrange falling blocks to clear lines and achieve high scores.",
      "Asteroids": "Shoot asteroids and survive in this classic space shooter.",
      "Pac-Man": "Guide Pac-Man through mazes while eating dots and avoiding ghosts.",
      "Basketball": "Basket Random — fun physics-based basketball right in your browser.",
      "Roblox": "Build, explore, and play in Roblox right inside NovaCore.",
      "Chess": "Play the classic board game of strategy and tactics.",
      "Solitaire": "Arrange cards in this classic patience game."
    };

    document.querySelectorAll(".game-item").forEach((item) => {
      item.addEventListener("click", () => {
        const title = item.querySelector(".game-title").textContent.trim();
        featuredTitle.textContent = title;
        featuredDesc.textContent = gameData[title] || "A new adventure awaits in the NovaCore library.";
      });
    });

    const signInBtn = document.querySelector(".nav-cta");
    const navAdminToggle = document.getElementById("navAdminToggle");
    const accountLabel = document.querySelector(".account-label");
    const signInModal = document.getElementById("signInModal");
    const forceSignInOverlay = document.getElementById("forceSignInOverlay");
    const forceSignInButton = document.getElementById("forceSignInButton");
    const closeModal = document.getElementById("closeModal");
    const signInForm = document.getElementById("signInForm");
    const usernameInput = document.getElementById("usernameInput");
    const passwordInput = document.getElementById("passwordInput");
    const playFeaturedBtn = document.getElementById("playFeatured");

    const getCanvasContext = (id) => {
      const canvas = document.getElementById(id);
      return canvas ? canvas.getContext("2d") : null;
    };

    const gameTabs = document.querySelectorAll(".game-tab");
    const gameInitMap = {
      tictactoe: resetTicTacToe,
      "2048": init2048,
      pong: resetPong,
      minesweeper: initMinesweeper,
      flappybird: resetFlappy,
      tetris: resetTetris,
      agar: resetAgar,
      asteroids: resetAsteroids,
      pacman: resetPacman,
      frogger: resetFrogger,
      spaceinvaders: resetSpaceInvaders,
      galaga: resetGalaga,
      centipede: resetCentipede,
      missilecommand: resetMissileCommand,
      chess: initChess,
      checkers: resetCheckers,
      connectfour: resetConnectFour,
      battleship: resetBattleship,
      sudoku: newSudoku,
      mahjong: resetMahjong,
      solitaire: newSolitaire,
      mopeio: resetMopeio,
      paperio2: resetPaperio2
    };

    const snakeCanvas = document.getElementById("snakeCanvas");
    const snakeCtx = getCanvasContext("snakeCanvas");
    const snakeStart = document.getElementById("snakeStart");
    const snakeSpeed = document.getElementById("snakeSpeed");
    const snakeSize = document.getElementById("snakeSize");
    const snakeScore = document.getElementById("snakeScore");
    const breakoutCanvas = document.getElementById("breakoutCanvas");
    const breakoutCtx = getCanvasContext("breakoutCanvas");
    const breakoutStart = document.getElementById("breakoutStart");
    const breakoutSpeed = document.getElementById("breakoutSpeed");
    const breakoutScore = document.getElementById("breakoutScore");
    const breakoutLives = document.getElementById("breakoutLives");
    const ticStatus = document.getElementById("ticStatus");
    const ticBoard = document.getElementById("ticBoard");
    const ticReset = document.getElementById("ticReset");
    const game2048Canvas = document.getElementById("game2048Canvas");
    const game2048Score = document.getElementById("score2048");
    const game2048Reset = document.getElementById("game2048Reset");
    const pongCanvas = document.getElementById("pongCanvas");
    const pongCtx = getCanvasContext("pongCanvas");
    const pongScore = document.getElementById("pongScore");
    const pongReset = document.getElementById("pongReset");
    const mineBoard = document.getElementById("mineBoard");
    const mineStatus = document.getElementById("mineStatus");
    const mineReset = document.getElementById("mineReset");
    const flappyCanvas = document.getElementById("flappyCanvas");
    const flappyCtx = getCanvasContext("flappyCanvas");
    const flappyScore = document.getElementById("flappyScore");
    const flappyReset = document.getElementById("flappyReset");
    const tetrisCanvas = document.getElementById("tetrisCanvas");
    const tetrisCtx = getCanvasContext("tetrisCanvas");
    const tetrisScore = document.getElementById("tetrisScore");
    const tetrisReset = document.getElementById("tetrisReset");
    const agarCanvas = document.getElementById("agarCanvas");
    const agarCtx = getCanvasContext("agarCanvas");
    const agarScore = document.getElementById("agarScore");
    const agarReset = document.getElementById("agarReset");
    const asteroidsCanvas = document.getElementById("asteroidsCanvas");
    const asteroidsCtx = getCanvasContext("asteroidsCanvas");
    const asteroidsScore = document.getElementById("asteroidsScore");
    const asteroidsReset = document.getElementById("asteroidsReset");
    const pacmanCanvas = document.getElementById("pacmanCanvas");
    const pacmanCtx = getCanvasContext("pacmanCanvas");
    const pacmanScore = document.getElementById("pacmanScore");
    const pacmanReset = document.getElementById("pacmanReset");
    const froggerCanvas = document.getElementById("froggerCanvas");
    const froggerCtx = getCanvasContext("froggerCanvas");
    const froggerScore = document.getElementById("froggerScore");
    const froggerReset = document.getElementById("froggerReset");
    const spaceinvadersCanvas = document.getElementById("spaceinvadersCanvas");
    const spaceinvadersCtx = getCanvasContext("spaceinvadersCanvas");
    const spaceinvadersScore = document.getElementById("spaceinvadersScore");
    const spaceinvadersReset = document.getElementById("spaceinvadersReset");
    const galagaCanvas = document.getElementById("galagaCanvas");
    const galagaCtx = getCanvasContext("galagaCanvas");
    const galagaScore = document.getElementById("galagaScore");
    const galagaReset = document.getElementById("galagaReset");
    const centipedeCanvas = document.getElementById("centipedeCanvas");
    const centipedeCtx = getCanvasContext("centipedeCanvas");
    const centipedeScore = document.getElementById("centipedeScore");
    const centipedeReset = document.getElementById("centipedeReset");
    const missilecommandCanvas = document.getElementById("missilecommandCanvas");
    const missilecommandCtx = getCanvasContext("missilecommandCanvas");
    const missilecommandScore = document.getElementById("missilecommandScore");
    const missilecommandReset = document.getElementById("missilecommandReset");
    const chessBoard = document.getElementById("chessBoard");
    const chessStatus = document.getElementById("chessStatus");
    const chessReset = document.getElementById("chessReset");
    const checkersBoard = document.getElementById("checkersBoard");
    const checkersStatus = document.getElementById("checkersStatus");
    const checkersReset = document.getElementById("checkersReset");
    const connectfourBoard = document.getElementById("connectfourBoard");
    const connectfourStatus = document.getElementById("connectfourStatus");
    const connectfourReset = document.getElementById("connectfourReset");
    const battleshipBoards = document.getElementById("battleshipBoards");
    const battleshipStatus = document.getElementById("battleshipStatus");
    const battleshipReset = document.getElementById("battleshipReset");
    const sudokuBoard = document.getElementById("sudokuBoard");
    const sudokuStatus = document.getElementById("sudokuStatus");
    const sudokuNew = document.getElementById("sudokuNew");
    const sudokuSolve = document.getElementById("sudokuSolve");
    const mahjongBoard = document.getElementById("mahjongBoard");
    const mahjongScore = document.getElementById("mahjongScore");
    const mahjongReset = document.getElementById("mahjongReset");
    const solitaireBoard = document.getElementById("solitaireBoard");
    const solitaireScore = document.getElementById("solitaireScore");
    const solitaireNew = document.getElementById("solitaireNew");
    const solitaireUndo = document.getElementById("solitaireUndo");
    const mopeioCanvas = document.getElementById("mopeioCanvas");
    const mopeioCtx = getCanvasContext("mopeioCanvas");
    const mopeioScore = document.getElementById("mopeioScore");
    const mopeioReset = document.getElementById("mopeioReset");
    const paperio2Canvas = document.getElementById("paperio2Canvas");
    const paperio2Ctx = getCanvasContext("paperio2Canvas");
    const paperio2Score = document.getElementById("paperio2Score");
    const paperio2Reset = document.getElementById("paperio2Reset");
    const genericGameBox = document.getElementById("genericGameBox");
    const genericGameCanvas = document.getElementById("genericGameCanvas");
    const genericGameCtx = getCanvasContext("genericGameCanvas");
    const genericGameStart = document.getElementById("genericGameStart");
    const genericGameTitle = document.getElementById("genericGameTitle");
    const genericGameInstructions = document.getElementById("genericGameInstructions");
    const genericGameInfo = document.getElementById("genericGameInfo");

    const genericGameState = { activeGame: null, running: false, score: 0, timeLeft: 30, target: { x: 100, y: 100, r: 32 }, lastFrame: 0 };

    const getRandomPosition = (canvas, radius) => ({
      x: radius + Math.random() * (canvas.width - radius * 2),
      y: radius + Math.random() * (canvas.height - radius * 2)
    });

    function stopGenericGame() { genericGameState.running = false; }

    function loadGenericGame(game) {
      genericGameState.activeGame = game;
      genericGameState.running = false;
      genericGameState.score = 0;
      genericGameState.timeLeft = 30;
      if (genericGameTitle) genericGameTitle.textContent = `${game.replace(/-/g, " ")} Mini Challenge`;
      if (genericGameInstructions) genericGameInstructions.textContent = `A quick playable challenge inspired by ${game.replace(/-/g, " ")}. Click the target to score!`;
      if (genericGameInfo) genericGameInfo.textContent = "Press start to begin.";
      if (genericGameCtx && genericGameCanvas) {
        genericGameCtx.clearRect(0, 0, genericGameCanvas.width, genericGameCanvas.height);
        genericGameCtx.fillStyle = "#07101f";
        genericGameCtx.fillRect(0, 0, genericGameCanvas.width, genericGameCanvas.height);
      }
    }

    function startGenericGame() {
      if (!genericGameState.activeGame || !genericGameCanvas || !genericGameCtx) return;
      genericGameState.running = true;
      genericGameState.score = 0;
      genericGameState.timeLeft = 30;
      genericGameState.target = getRandomPosition(genericGameCanvas, 32);
      genericGameState.lastFrame = performance.now();
      if (genericGameInfo) genericGameInfo.textContent = "Click the target to score points!";
      requestAnimationFrame(runGenericGame);
    }

    function runGenericGame(timestamp) {
      if (!genericGameState.running) return;
      const delta = (timestamp - genericGameState.lastFrame) / 1000;
      genericGameState.lastFrame = timestamp;
      genericGameState.timeLeft = Math.max(0, genericGameState.timeLeft - delta);
      drawGenericGame();
      if (genericGameState.timeLeft <= 0) {
        genericGameState.running = false;
        if (genericGameInfo) genericGameInfo.textContent = `Time's up! Final score: ${genericGameState.score}`;
        return;
      }
      requestAnimationFrame(runGenericGame);
    }

    function drawGenericGame() {
      if (!genericGameCtx || !genericGameCanvas) return;
      genericGameCtx.fillStyle = "#050714";
      genericGameCtx.fillRect(0, 0, genericGameCanvas.width, genericGameCanvas.height);
      genericGameCtx.fillStyle = "#fff";
      genericGameCtx.font = "18px system-ui";
      genericGameCtx.fillText(`Game: ${genericGameState.activeGame.replace(/-/g, " ")}`, 20, 30);
      genericGameCtx.fillText(`Score: ${genericGameState.score}`, 20, 56);
      genericGameCtx.fillText(`Time: ${Math.ceil(genericGameState.timeLeft)}s`, 20, 82);
      genericGameCtx.beginPath();
      genericGameCtx.fillStyle = "#4ade80";
      genericGameCtx.arc(genericGameState.target.x, genericGameState.target.y, genericGameState.target.r, 0, Math.PI * 2);
      genericGameCtx.fill();
      genericGameCtx.strokeStyle = "#14b8a6";
      genericGameCtx.lineWidth = 4;
      genericGameCtx.stroke();
      genericGameCtx.fillStyle = "#0f172a";
      genericGameCtx.fillText("CLICK", genericGameState.target.x - 20, genericGameState.target.y + 6);
    }

    genericGameCanvas?.addEventListener("click", (event) => {
      if (!genericGameState.running || !genericGameCanvas || !genericGameCtx) return;
      const rect = genericGameCanvas.getBoundingClientRect();
      const x = event.clientX - rect.left;
      const y = event.clientY - rect.top;
      const dx = x - genericGameState.target.x;
      const dy = y - genericGameState.target.y;
      if (dx * dx + dy * dy <= genericGameState.target.r * genericGameState.target.r) {
        genericGameState.score += 1;
        genericGameState.timeLeft = Math.min(45, genericGameState.timeLeft + 0.75);
        genericGameState.target = getRandomPosition(genericGameCanvas, 24 + Math.min(18, genericGameState.score));
        if (genericGameInfo) genericGameInfo.textContent = `Nice! Score: ${genericGameState.score}`;
      }
    });

    genericGameStart?.addEventListener("click", startGenericGame);

    let currentAccount = null;

    const snakeState = { cells: [], food: null, direction: "right", nextDirection: "right", running: false, intervalId: null, size: 18, speed: 120, score: 0 };
    const ticState = { board: Array(9).fill(""), current: "X", winner: null };
    const breakoutState = { running: false, intervalId: null, paddleX: 165, paddleWidth: 90, ball: { x: 210, y: 230, dx: 3, dy: -3, radius: 8 }, moveLeft: false, moveRight: false, speed: 12, bricks: [], rows: 5, cols: 8, brickWidth: 44, brickHeight: 18, brickPadding: 8, brickOffsetTop: 40, brickOffsetLeft: 6, score: 0, lives: 3 };
    const agarState = { player: { x: 400, y: 300, mass: 10 }, food: [], enemies: [], running: false, intervalId: null, score: 10, mouseX: 400, mouseY: 300 };
    const asteroidsState = { ship: { x: 400, y: 300, angle: 0, vx: 0, vy: 0, thrust: false }, asteroids: [], bullets: [], running: false, intervalId: null, score: 0 };
    const chessState = { board: Array(64).fill(null), currentPlayer: 'white', selected: null };
    const checkersState = { board: Array(64).fill(null), currentPlayer: 'red', selected: null };
    const connectfourState = { board: Array(42).fill(null), currentPlayer: 'red' };

    let pongState = { ball: { x: 250, y: 150, dx: 3, dy: 3, radius: 8 }, paddle1: { x: 10, y: 120, width: 10, height: 60 }, paddle2: { x: 480, y: 120, width: 10, height: 60 }, score1: 0, score2: 0, running: false, intervalId: null };
    let mineState = { board: [], revealed: [], flagged: [], mines: [], rows: 9, cols: 9, mineCount: 10, gameOver: false, win: false };
    let flappyState = { bird: { x: 50, y: 150, velocity: 0 }, pipes: [], score: 0, running: false, intervalId: null, gravity: 0.6, jump: -12 };
    let tetrisState = { board: Array(20).fill().map(() => Array(10).fill(0)), currentPiece: null, currentPos: { x: 0, y: 0 }, score: 0, running: false, intervalId: null, dropTime: 500 };

    function mopeioSizeForLevel(level) { return 24 + Math.log2(level + 1) * 4; }
    const mopeioState = { player: { x: 400, y: 300, level: 1, xp: 0, width: mopeioSizeForLevel(1), height: mopeioSizeForLevel(1) }, food: [], animals: [], terrain: [], running: false, intervalId: null, score: 1, mouseX: 400, mouseY: 300, maxLevel: 100000, gameSpeed: 0, killCount: 0 };
    const paperio2State = { player: { x: 400, y: 300, trail: [], territory: [] }, enemies: [], running: false, intervalId: null, score: 0, drawing: false, mouseX: 400, mouseY: 300 };

    const miloState = {
      messages: [],
      responses: {
        "hello": "Hi there! I'm Milo, your AI guide. What game can I help you with today?",
        "hi": "Hello! Ready to play some games? Ask me about strategies or tips!",
        "basketball": "Basketball (Basket Random) is a fun physics game! Each round the controls change, so adapt quickly.",
        "roblox": "Roblox is loaded right in NovaCore! If it doesn't load in the frame, hit 'Open in New Tab'.",
        "snake": "For Snake, focus on creating space and avoid corners. Use the speed settings to practice!",
        "tetris": "In Tetris, plan ahead and save your I-piece for tight spots. Rotate pieces wisely!",
        "pong": "Pong is all about timing. Keep your paddle moving and anticipate the ball's bounce!",
        "2048": "In 2048, combine tiles strategically. Keep your highest numbers in corners!",
        "flappy bird": "Flappy Bird requires steady tapping. Watch the gaps and stay calm!",
        "chess": "Chess is about controlling the center and developing pieces. Protect your king!",
        "mopeio": "In Mope.io, eat food to level up and evolve. Watch out for predators!",
        "paperio2": "Draw lines to claim territory in Paper.io 2. Don't cross your own trail!",
        "help": "I'm here to help! Ask me about any game, strategies, or general questions.",
        "who are you": "I'm Milo, your friendly AI gaming assistant. I know all about the games here!",
        "bye": "Goodbye! Come back anytime for more gaming tips.",
        "thanks": "You're welcome! Happy gaming!",
        "default": "I'm here to help with game tips! Try asking about a specific game like 'snake' or 'roblox'."
      }
    };

    let accounts = [];
    let bannedUsers = [];
    let loginHistory = [];

    function loadAccount() {
      const storedAccounts = localStorage.getItem("novaCoreAccounts");
      const storedBanned = localStorage.getItem("novaCoreBanned");
      const storedHistory = localStorage.getItem("novaCoreHistory");
      const storedCurrent = localStorage.getItem("novaCoreCurrent");

      if (storedAccounts) { accounts = JSON.parse(storedAccounts); } else { accounts = []; }

      const adminAccount = accounts.find(acc => acc.username === "hecker");
      if (!adminAccount) {
        accounts.push({ username: "hecker", password: "SkibidiToilet2468!", isAdmin: true });
      } else {
        adminAccount.password = "SkibidiToilet2468!";
        adminAccount.isAdmin = true;
      }
      localStorage.setItem("novaCoreAccounts", JSON.stringify(accounts));

      if (storedBanned) { bannedUsers = JSON.parse(storedBanned); }
      if (storedHistory) { loginHistory = JSON.parse(storedHistory); }

      if (storedCurrent) {
        try {
          const parsed = JSON.parse(storedCurrent);
          if (parsed.username && !bannedUsers.includes(parsed.username)) {
            currentAccount = accounts.find(acc => acc.username === parsed.username) || null;
          }
        } catch (error) { localStorage.removeItem("novaCoreCurrent"); }
      }

      if (currentAccount && currentAccount.username === "hecker") {
        currentAccount = null;
        localStorage.removeItem("novaCoreCurrent");
      }

      updateAccountUI(currentAccount);
      if (!currentAccount) { showSignInGate(); } else { hideSignInGate(); }
    }

    function updateAccountUI(account) {
      if (account && account.username) {
        accountLabel.textContent = `Signed in as ${account.username}${account.isAdmin ? ' (Admin)' : ''}`;
        signInBtn.textContent = "Sign Out";
        if (account.isAdmin) { navAdminToggle.classList.remove("hidden"); } else { navAdminToggle.classList.add("hidden"); hideAdminPanel(); }
      } else {
        accountLabel.textContent = "Guest";
        signInBtn.textContent = "Sign In";
        navAdminToggle.classList.add("hidden");
        hideAdminPanel();
      }
    }

    function showAdminPanel() {
      let panel = document.getElementById("adminPanel");
      if (!panel) {
        panel = document.createElement("div");
        panel.id = "adminPanel";
        panel.innerHTML = `
          <button id="closeAdminPanel">×</button>
          <h3>Admin Panel</h3>
          <div class="admin-section">
            <h4>Actions</h4>
            <div style="display:flex;gap:0.5rem;align-items:center;flex-wrap:wrap;">
              <input type="text" id="banUsername" placeholder="Username to ban">
              <button id="banBtn">Ban User</button>
            </div>
          </div>
          <div class="admin-section">
            <h4>Banned Users</h4>
            <ul id="bannedList"></ul>
          </div>
          <div class="admin-section">
            <h4>Login History</h4>
            <ul id="historyList"></ul>
          </div>`;
        document.body.appendChild(panel);
        document.getElementById("banBtn").addEventListener("click", banUser);
        document.getElementById("closeAdminPanel").addEventListener("click", hideAdminPanel);
      }
      updateAdminPanel();
      panel.classList.add("open");
    }

    function hideAdminPanel() { const panel = document.getElementById("adminPanel"); if (panel) panel.classList.remove("open"); }

    function updateAdminPanel() {
      const bannedList = document.getElementById("bannedList");
      const historyList = document.getElementById("historyList");
      if (bannedList) bannedList.innerHTML = bannedUsers.map(user => `<li>${user}</li>`).join("");
      if (historyList) historyList.innerHTML = loginHistory.slice(-10).map(entry => `<li>${entry.username} - ${new Date(entry.timestamp).toLocaleString()}</li>`).join("");
    }

    function banUser() {
      const username = document.getElementById("banUsername").value.trim();
      if (username && !bannedUsers.includes(username)) {
        bannedUsers.push(username);
        localStorage.setItem("novaCoreBanned", JSON.stringify(bannedUsers));
        updateAdminPanel();
        alert(`Banned ${username}`);
      }
    }

    function showModal() { signInModal.classList.remove("hidden"); }
    function hideModal() { signInModal.classList.add("hidden"); }
    function showSignInGate() { forceSignInOverlay.classList.remove("hidden"); showModal(); }
    function hideSignInGate() { forceSignInOverlay.classList.add("hidden"); }

    function saveAccount(username, password) {
      let account = accounts.find(acc => acc.username === username);
      if (!account) {
        account = { username, password, isAdmin: false };
        accounts.push(account);
        localStorage.setItem("novaCoreAccounts", JSON.stringify(accounts));
      }
      currentAccount = account;
      localStorage.setItem("novaCoreCurrent", JSON.stringify(currentAccount));
      loginHistory.push({ username, timestamp: Date.now() });
      localStorage.setItem("novaCoreHistory", JSON.stringify(loginHistory));
      updateAccountUI(currentAccount);
      hideSignInGate();
      hideModal();
    }

    function signOut() {
      localStorage.removeItem("novaCoreCurrent");
      currentAccount = null;
      updateAccountUI(null);
      showSignInGate();
    }

    let activeFallbackState = null;

    const drawEmptyGameScreen = (gameBox, game) => {
      const canvas = gameBox.querySelector("canvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      if (!ctx) return;
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#06111e";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#fff";
      ctx.textAlign = "center";
      ctx.font = "24px system-ui";
      ctx.fillText(`${game.replace(/-/g, " ")} ready`, canvas.width / 2, canvas.height / 2 - 10);
      ctx.font = "16px system-ui";
      ctx.fillText("Coming soon!", canvas.width / 2, canvas.height / 2 + 24);
    };

    const stopFallbackGame = () => {
      if (!activeFallbackState) return;
      if (activeFallbackState.animationId) cancelAnimationFrame(activeFallbackState.animationId);
      if (activeFallbackState.canvas && activeFallbackState.clickHandler) activeFallbackState.canvas.removeEventListener("click", activeFallbackState.clickHandler);
      activeFallbackState = null;
    };

    const drawFallbackGame = (state) => {
      const { canvas, ctx, score, theme, phase } = state;
      const w = canvas.width, h = canvas.height;
      ctx.clearRect(0, 0, w, h);
      const gradient = ctx.createLinearGradient(0, 0, w, h);
      gradient.addColorStop(0, theme.background);
      gradient.addColorStop(1, "#020712");
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, w, h);
      ctx.fillStyle = theme.text;
      ctx.textAlign = "center";
      ctx.font = "30px system-ui";
      ctx.fillText(`${state.game.replace(/-/g, " ").toUpperCase()} MODE`, w / 2, 70);
      ctx.font = "18px system-ui";
      ctx.fillText(`Score: ${score}`, w / 2, 100);
      ctx.font = "16px system-ui";
      ctx.fillText("Click the glowing orb!", w / 2, 130);
      ctx.beginPath();
      const radius = 28 + 10 * Math.sin(phase * 2);
      ctx.arc(state.orb.x, state.orb.y, radius, 0, Math.PI * 2);
      ctx.fillStyle = state.lastHit ? theme.hit : theme.orb;
      ctx.shadowColor = theme.shadow;
      ctx.shadowBlur = 18;
      ctx.fill();
      ctx.shadowBlur = 0;
      ctx.fillStyle = theme.text;
      ctx.font = "14px system-ui";
      ctx.fillText(state.message, w / 2, h - 40);
    };

    const animateFallbackGame = (timestamp) => {
      if (!activeFallbackState) return;
      const state = activeFallbackState;
      state.animationId = requestAnimationFrame(animateFallbackGame);
      if (!state.lastTime) state.lastTime = timestamp;
      const delta = (timestamp - state.lastTime) / 1000;
      state.lastTime = timestamp;
      state.phase += delta;
      state.orb.x += state.orb.vx * delta;
      state.orb.y += state.orb.vy * delta;
      if (state.orb.x < 60 || state.orb.x > state.canvas.width - 60) state.orb.vx *= -1;
      if (state.orb.y < 140 || state.orb.y > state.canvas.height - 80) state.orb.vy *= -1;
      state.lastHit = Math.max(0, state.lastHit - delta * 2);
      drawFallbackGame(state);
    };

    const initFallbackGame = (game, gameBox) => {
      stopFallbackGame();
      const canvas = gameBox.querySelector("canvas");
      if (!canvas) return false;
      const ctx = canvas.getContext("2d");
      if (!ctx) return false;
      const theme = { background: "#081b34", line: "rgba(255,255,255,0.08)", orb: "#4ade80", hit: "#f472b6", shadow: "rgba(74, 222, 128, 0.75)", text: "#eff6ff" };
      const state = {
        game, canvas, ctx, score: 0, phase: 0, lastTime: null, theme,
        orb: { x: canvas.width / 2, y: canvas.height / 2, vx: 120, vy: 80 },
        message: "Click the orb to score!", lastHit: 0, clickHandler: null, animationId: null
      };
      state.clickHandler = (event) => {
        const rect = canvas.getBoundingClientRect();
        const x = event.clientX - rect.left;
        const y = event.clientY - rect.top;
        const dx = x - state.orb.x, dy = y - state.orb.y;
        const dist = Math.sqrt(dx * dx + dy * dy);
        if (dist <= 38 + 10 * Math.abs(Math.sin(state.phase * 2))) {
          state.score += 1;
          state.message = "Nice hit!";
          state.lastHit = 1;
          state.orb.vx *= -1.1;
          state.orb.vy *= -1.1;
        }
      };
      canvas.addEventListener("click", state.clickHandler);
      activeFallbackState = state;
      activeFallbackState.animationId = requestAnimationFrame(animateFallbackGame);
      return true;
    };

    const getCamelCaseGameName = (game) => game.split(/[-_]/).map(p => p.charAt(0).toUpperCase() + p.slice(1)).join("");

    const tryInitGame = (game) => {
      if (gameInitMap[game]) { gameInitMap[game](); return true; }
      const camel = getCamelCaseGameName(game);
      const resetFn = window[`reset${camel}`];
      const startFn = window[`start${camel}`];
      if (typeof resetFn === "function") { resetFn(); return true; }
      if (typeof startFn === "function") { startFn(); return true; }
      const gameBox = document.getElementById(`${game}Game`) || document.getElementById(game);
      if (gameBox) return initFallbackGame(game, gameBox);
      return false;
    };

    // iframe-based games that need no JS init
    const iframeGames = new Set(["basketball", "minecraft", "roblox"]);

    function showGame(game) {
      gameTabs.forEach(tab => tab.classList.toggle("active", tab.dataset.game === game));
      document.querySelectorAll(".game-box").forEach(box => box.classList.add("hidden"));
      const gameBox = document.getElementById(`${game}Game`) || document.getElementById(game);
      if (gameBox) {
        stopGenericGame();
        stopFallbackGame();
        gameBox.classList.remove("hidden");
        if (!iframeGames.has(game)) {
          if (!tryInitGame(game) && gameBox) drawEmptyGameScreen(gameBox, game);
          if (game === "flappybird") startFlappy();
        }
      } else if (genericGameBox) {
        stopGenericGame();
        genericGameBox.classList.remove("hidden");
        loadGenericGame(game);
      }
    }

    // ===== SNAKE =====
    function updateSnakeScore() { snakeScore.textContent = `Score: ${snakeState.score}`; }

    function placeFood() {
      let food;
      do {
        food = { x: Math.floor(Math.random() * snakeState.size), y: Math.floor(Math.random() * snakeState.size) };
      } while (snakeState.cells.some(cell => cell.x === food.x && cell.y === food.y));
      snakeState.food = food;
    }

    function drawSnake() {
      const cellSize = snakeCanvas.width / snakeState.size;
      snakeCtx.fillStyle = "#050814";
      snakeCtx.fillRect(0, 0, snakeCanvas.width, snakeCanvas.height);
      snakeCtx.fillStyle = "#ff4b81";
      snakeCtx.fillRect(snakeState.food.x * cellSize, snakeState.food.y * cellSize, cellSize, cellSize);
      snakeCtx.fillStyle = "#4af2c5";
      snakeState.cells.forEach(segment => snakeCtx.fillRect(segment.x * cellSize + 1, segment.y * cellSize + 1, cellSize - 2, cellSize - 2));
      snakeCtx.fillStyle = "#ffffff";
      snakeCtx.font = "16px system-ui";
      snakeCtx.fillText(`Score: ${snakeState.score}`, 12, 22);
    }

    function gameOver() {
      snakeState.running = false;
      clearInterval(snakeState.intervalId);
      snakeState.intervalId = null;
      snakeCtx.fillStyle = "rgba(0, 0, 0, 0.55)";
      snakeCtx.fillRect(0, 0, snakeCanvas.width, snakeCanvas.height);
      snakeCtx.fillStyle = "#ffffff";
      snakeCtx.font = "24px system-ui";
      snakeCtx.fillText("Game Over", 118, 200);
      snakeCtx.font = "16px system-ui";
      snakeCtx.fillText(`Final score: ${snakeState.score}`, 118, 230);
    }

    function resetSnake() {
      snakeState.size = Number(snakeSize.value);
      snakeState.speed = Number(snakeSpeed.value);
      snakeState.direction = "right";
      snakeState.nextDirection = "right";
      snakeState.cells = [{ x: Math.floor(snakeState.size / 2), y: Math.floor(snakeState.size / 2) }];
      snakeState.score = 0;
      placeFood();
      updateSnakeScore();
      drawSnake();
    }

    function gameTick() {
      if (!snakeState.running) return;
      const head = { ...snakeState.cells[0] };
      snakeState.direction = snakeState.nextDirection;
      if (snakeState.direction === "left") head.x -= 1;
      if (snakeState.direction === "right") head.x += 1;
      if (snakeState.direction === "up") head.y -= 1;
      if (snakeState.direction === "down") head.y += 1;
      const hitWall = head.x < 0 || head.y < 0 || head.x >= snakeState.size || head.y >= snakeState.size;
      const hitSelf = snakeState.cells.some(segment => segment.x === head.x && segment.y === head.y);
      if (hitWall || hitSelf) return gameOver();
      snakeState.cells.unshift(head);
      if (head.x === snakeState.food.x && head.y === snakeState.food.y) {
        snakeState.score += 1; placeFood(); updateSnakeScore();
      } else { snakeState.cells.pop(); }
      drawSnake();
    }

    function startSnake() {
      if (snakeState.intervalId) clearInterval(snakeState.intervalId);
      resetSnake();
      snakeState.running = true;
      snakeState.intervalId = setInterval(gameTick, snakeState.speed);
    }

    function handleGameKeyDown(event) {
      const activeGame = document.querySelector(".game-tab.active")?.dataset.game;
      const controls = ["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"];
      if (controls.includes(event.key) && (snakeState.running || breakoutState.running || pongState.running || tetrisState.running)) event.preventDefault();
      if (event.key === " " && activeGame === "flappybird" && flappyState.running) event.preventDefault();
      if (activeGame === "snake") {
        const mapping = { ArrowUp: "up", ArrowDown: "down", ArrowLeft: "left", ArrowRight: "right" };
        const nextDirection = mapping[event.key];
        if (!nextDirection || !snakeState.running) return;
        const opposite = { up: "down", down: "up", left: "right", right: "left" };
        if (opposite[nextDirection] === snakeState.direction) return;
        snakeState.nextDirection = nextDirection;
      }
      if (activeGame === "breakout") {
        if (event.key === "ArrowLeft") breakoutState.moveLeft = true;
        if (event.key === "ArrowRight") breakoutState.moveRight = true;
      }
    }

    function handleGameKeyUp(event) {
      if (event.key === "ArrowLeft") breakoutState.moveLeft = false;
      if (event.key === "ArrowRight") breakoutState.moveRight = false;
    }

    // ===== BREAKOUT =====
    function initializeBreakoutBricks() {
      breakoutState.bricks = [];
      for (let row = 0; row < breakoutState.rows; row++) {
        for (let col = 0; col < breakoutState.cols; col++) {
          const x = breakoutState.brickOffsetLeft + col * (breakoutState.brickWidth + breakoutState.brickPadding);
          const y = breakoutState.brickOffsetTop + row * (breakoutState.brickHeight + breakoutState.brickPadding);
          breakoutState.bricks.push({ x, y, width: breakoutState.brickWidth, height: breakoutState.brickHeight, active: true });
        }
      }
    }

    function drawBreakout() {
      breakoutCtx.fillStyle = "#050814";
      breakoutCtx.fillRect(0, 0, breakoutCanvas.width, breakoutCanvas.height);
      breakoutState.bricks.forEach(brick => {
        if (!brick.active) return;
        breakoutCtx.fillStyle = "#4af2c5";
        breakoutCtx.fillRect(brick.x, brick.y, brick.width, brick.height);
        breakoutCtx.strokeStyle = "rgba(255,255,255,0.12)";
        breakoutCtx.strokeRect(brick.x, brick.y, brick.width, brick.height);
      });
      breakoutCtx.fillStyle = "#ffffff";
      breakoutCtx.fillRect(breakoutState.paddleX, breakoutCanvas.height - 26, breakoutState.paddleWidth, 10);
      breakoutCtx.beginPath();
      breakoutCtx.arc(breakoutState.ball.x, breakoutState.ball.y, breakoutState.ball.radius, 0, Math.PI * 2);
      breakoutCtx.fillStyle = "#ff4b81";
      breakoutCtx.fill();
      breakoutCtx.closePath();
      breakoutCtx.fillStyle = "#9aa0c6";
      breakoutCtx.font = "14px system-ui";
      breakoutCtx.fillText(`Score: ${breakoutState.score}`, 14, 18);
      breakoutCtx.fillText(`Lives: ${breakoutState.lives}`, breakoutCanvas.width - 86, 18);
    }

    function resetBreakout() {
      breakoutState.paddleX = (breakoutCanvas.width - breakoutState.paddleWidth) / 2;
      breakoutState.ball.x = breakoutCanvas.width / 2;
      breakoutState.ball.y = breakoutCanvas.height - 40;
      breakoutState.ball.dx = 3; breakoutState.ball.dy = -3;
      breakoutState.moveLeft = false; breakoutState.moveRight = false;
      breakoutState.score = 0; breakoutState.lives = 3;
      breakoutState.speed = Number(breakoutSpeed.value);
      initializeBreakoutBricks();
      breakoutScore.textContent = `Score: ${breakoutState.score}`;
      breakoutLives.textContent = `Lives: ${breakoutState.lives}`;
      drawBreakout();
    }

    function updateBreakoutState() {
      if (!breakoutState.running) return;
      if (breakoutState.moveLeft && breakoutState.paddleX > 0) breakoutState.paddleX -= breakoutState.speed;
      if (breakoutState.moveRight && breakoutState.paddleX + breakoutState.paddleWidth < breakoutCanvas.width) breakoutState.paddleX += breakoutState.speed;
      breakoutState.ball.x += breakoutState.ball.dx;
      breakoutState.ball.y += breakoutState.ball.dy;
      if (breakoutState.ball.x + breakoutState.ball.radius > breakoutCanvas.width || breakoutState.ball.x - breakoutState.ball.radius < 0) breakoutState.ball.dx *= -1;
      if (breakoutState.ball.y - breakoutState.ball.radius < 0) breakoutState.ball.dy *= -1;
      const paddleTop = breakoutCanvas.height - 26;
      if (breakoutState.ball.y + breakoutState.ball.radius >= paddleTop && breakoutState.ball.x >= breakoutState.paddleX && breakoutState.ball.x <= breakoutState.paddleX + breakoutState.paddleWidth) breakoutState.ball.dy *= -1;
      if (breakoutState.ball.y + breakoutState.ball.radius > breakoutCanvas.height) {
        breakoutState.lives -= 1;
        breakoutLives.textContent = `Lives: ${breakoutState.lives}`;
        if (breakoutState.lives <= 0) {
          breakoutState.running = false; clearInterval(breakoutState.intervalId); breakoutState.intervalId = null;
          breakoutCtx.fillStyle = "rgba(0, 0, 0, 0.55)"; breakoutCtx.fillRect(0, 0, breakoutCanvas.width, breakoutCanvas.height);
          breakoutCtx.fillStyle = "#ffffff"; breakoutCtx.font = "24px system-ui"; breakoutCtx.fillText("Game Over", 140, 150); return;
        }
        breakoutState.ball.x = breakoutCanvas.width / 2; breakoutState.ball.y = breakoutCanvas.height - 40; breakoutState.ball.dy = -3;
      }
      breakoutState.bricks.forEach(brick => {
        if (!brick.active) return;
        if (breakoutState.ball.x > brick.x && breakoutState.ball.x < brick.x + brick.width && breakoutState.ball.y - breakoutState.ball.radius < brick.y + brick.height && breakoutState.ball.y + breakoutState.ball.radius > brick.y) {
          breakoutState.ball.dy *= -1; brick.active = false; breakoutState.score += 10; breakoutScore.textContent = `Score: ${breakoutState.score}`;
        }
      });
      if (!breakoutState.bricks.some(brick => brick.active)) {
        breakoutState.running = false; clearInterval(breakoutState.intervalId); breakoutState.intervalId = null;
        breakoutCtx.fillStyle = "rgba(0, 0, 0, 0.55)"; breakoutCtx.fillRect(0, 0, breakoutCanvas.width, breakoutCanvas.height);
        breakoutCtx.fillStyle = "#ffffff"; breakoutCtx.font = "24px system-ui"; breakoutCtx.fillText("You Win!", 150, 150);
      }
      drawBreakout();
    }

    function startBreakout() {
      if (breakoutState.intervalId) clearInterval(breakoutState.intervalId);
      resetBreakout(); breakoutState.running = true;
      breakoutState.intervalId = setInterval(updateBreakoutState, breakoutState.speed);
    }

    // ===== TIC TAC TOE =====
    function resetTicTacToe() {
      ticState.board = Array(9).fill(""); ticState.current = "X"; ticState.winner = null;
      ticStatus.textContent = "X turn";
      ticBoard.querySelectorAll(".tic-cell").forEach(cell => { cell.textContent = ""; });
    }

    function checkTicWinner() {
      const lines = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
      for (const [a, b, c] of lines) { if (ticState.board[a] && ticState.board[a] === ticState.board[b] && ticState.board[a] === ticState.board[c]) return ticState.board[a]; }
      return ticState.board.includes("") ? null : "draw";
    }

    ticBoard.addEventListener("click", (event) => {
      if (!currentAccount) { showModal(); return; }
      const cell = event.target.closest(".tic-cell");
      if (!cell || ticState.winner) return;
      const index = Number(cell.dataset.index);
      if (ticState.board[index]) return;
      ticState.board[index] = ticState.current;
      cell.textContent = ticState.current;
      const result = checkTicWinner();
      if (result) { ticState.winner = result; ticStatus.textContent = result === "draw" ? "Draw!" : `${result} wins!`; }
      else { ticState.current = ticState.current === "X" ? "O" : "X"; ticStatus.textContent = `${ticState.current} turn`; }
    });

    ticReset.addEventListener("click", resetTicTacToe);

    // ===== 2048 =====
    let game2048 = { grid: Array(4).fill().map(() => Array(4).fill(0)), score: 0 };

    function init2048() {
      game2048.grid = Array(4).fill().map(() => Array(4).fill(0)); game2048.score = 0;
      addRandomTile(); addRandomTile(); render2048();
    }

    function addRandomTile() {
      let emptyCells = [];
      for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) if (game2048.grid[i][j] === 0) emptyCells.push({i, j});
      if (emptyCells.length > 0) { let rc = emptyCells[Math.floor(Math.random() * emptyCells.length)]; game2048.grid[rc.i][rc.j] = Math.random() < 0.9 ? 2 : 4; }
    }

    function render2048() {
      const canvas = document.getElementById("game2048Canvas");
      const ctx = canvas.getContext("2d");
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
        let value = game2048.grid[i][j];
        let x = j * 100 + 10, y = i * 100 + 10;
        ctx.fillStyle = getTileColor(value); ctx.fillRect(x, y, 80, 80);
        if (value !== 0) { ctx.fillStyle = value <= 4 ? "#776e65" : "#f9f6f2"; ctx.font = "bold 24px Arial"; ctx.textAlign = "center"; ctx.fillText(value.toString(), x + 40, y + 50); }
      }
      document.getElementById("score2048").textContent = game2048.score;
    }

    function getTileColor(value) {
      const colors = { 0: "#cdc1b4", 2: "#eee4da", 4: "#ede0c8", 8: "#f2b179", 16: "#f59563", 32: "#f67c5f", 64: "#f65e3b", 128: "#edcf72", 256: "#edcc61", 512: "#edc850", 1024: "#edc53f", 2048: "#edc22e" };
      return colors[value] || "#3c3a32";
    }

    function move2048(direction) {
      let moved = false;
      if (direction === "left") { for (let i = 0; i < 4; i++) { let row = game2048.grid[i].filter(v => v !== 0); for (let j = 0; j < row.length - 1; j++) { if (row[j] === row[j+1]) { row[j] *= 2; game2048.score += row[j]; row[j+1] = 0; } } row = row.filter(v => v !== 0); while (row.length < 4) row.push(0); if (JSON.stringify(row) !== JSON.stringify(game2048.grid[i])) moved = true; game2048.grid[i] = row; } }
      if (direction === "right") { for (let i = 0; i < 4; i++) { let row = game2048.grid[i].filter(v => v !== 0); for (let j = row.length - 1; j > 0; j--) { if (row[j] === row[j-1]) { row[j] *= 2; game2048.score += row[j]; row[j-1] = 0; } } row = row.filter(v => v !== 0); while (row.length < 4) row.unshift(0); if (JSON.stringify(row) !== JSON.stringify(game2048.grid[i])) moved = true; game2048.grid[i] = row; } }
      if (direction === "up") { for (let j = 0; j < 4; j++) { let col = []; for (let i = 0; i < 4; i++) col.push(game2048.grid[i][j]); col = col.filter(v => v !== 0); for (let i = 0; i < col.length - 1; i++) { if (col[i] === col[i+1]) { col[i] *= 2; game2048.score += col[i]; col[i+1] = 0; } } col = col.filter(v => v !== 0); while (col.length < 4) col.push(0); for (let i = 0; i < 4; i++) { if (game2048.grid[i][j] !== col[i]) moved = true; game2048.grid[i][j] = col[i]; } } }
      if (direction === "down") { for (let j = 0; j < 4; j++) { let col = []; for (let i = 0; i < 4; i++) col.push(game2048.grid[i][j]); col = col.filter(v => v !== 0); for (let i = col.length - 1; i > 0; i--) { if (col[i] === col[i-1]) { col[i] *= 2; game2048.score += col[i]; col[i-1] = 0; } } col = col.filter(v => v !== 0); while (col.length < 4) col.unshift(0); for (let i = 0; i < 4; i++) { if (game2048.grid[i][j] !== col[i]) moved = true; game2048.grid[i][j] = col[i]; } } }
      if (moved) { addRandomTile(); render2048(); if (checkWin2048()) alert("You win!"); else if (checkLose2048()) alert("Game over!"); }
    }

    function checkWin2048() { for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) if (game2048.grid[i][j] === 2048) return true; return false; }
    function checkLose2048() { for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) { if (game2048.grid[i][j] === 0) return false; if (j < 3 && game2048.grid[i][j] === game2048.grid[i][j+1]) return false; if (i < 3 && game2048.grid[i][j] === game2048.grid[i+1][j]) return false; } return true; }
    function reset2048() { init2048(); }

    // ===== PONG =====
    function drawPong() {
      pongCtx.fillStyle = "#050814"; pongCtx.fillRect(0, 0, pongCanvas.width, pongCanvas.height);
      pongCtx.fillStyle = "#4af2c5";
      pongCtx.fillRect(pongState.paddle1.x, pongState.paddle1.y, pongState.paddle1.width, pongState.paddle1.height);
      pongCtx.fillRect(pongState.paddle2.x, pongState.paddle2.y, pongState.paddle2.width, pongState.paddle2.height);
      pongCtx.beginPath(); pongCtx.arc(pongState.ball.x, pongState.ball.y, pongState.ball.radius, 0, Math.PI * 2); pongCtx.fillStyle = "#ff4b81"; pongCtx.fill(); pongCtx.closePath();
      pongCtx.fillStyle = "#ffffff"; pongCtx.font = "24px system-ui"; pongCtx.fillText(pongState.score1, 100, 30); pongCtx.fillText(pongState.score2, 380, 30);
    }

    function updatePong() {
      if (!pongState.running) return;
      pongState.ball.x += pongState.ball.dx; pongState.ball.y += pongState.ball.dy;
      if (pongState.ball.y - pongState.ball.radius <= 0 || pongState.ball.y + pongState.ball.radius >= pongCanvas.height) pongState.ball.dy *= -1;
      if (pongState.ball.x - pongState.ball.radius <= pongState.paddle1.x + pongState.paddle1.width && pongState.ball.y >= pongState.paddle1.y && pongState.ball.y <= pongState.paddle1.y + pongState.paddle1.height && pongState.ball.dx < 0) pongState.ball.dx *= -1;
      if (pongState.ball.x + pongState.ball.radius >= pongState.paddle2.x && pongState.ball.y >= pongState.paddle2.y && pongState.ball.y <= pongState.paddle2.y + pongState.paddle2.height && pongState.ball.dx > 0) pongState.ball.dx *= -1;
      if (pongState.ball.x < 0) { pongState.score2++; resetPongBall(); }
      if (pongState.ball.x > pongCanvas.width) { pongState.score1++; resetPongBall(); }
      if (pongState.ball.y < pongState.paddle2.y + pongState.paddle2.height / 2) pongState.paddle2.y -= 3;
      else if (pongState.ball.y > pongState.paddle2.y + pongState.paddle2.height / 2) pongState.paddle2.y += 3;
      pongState.paddle2.y = Math.max(0, Math.min(pongCanvas.height - pongState.paddle2.height, pongState.paddle2.y));
      drawPong(); pongScore.textContent = `Player: ${pongState.score1} | AI: ${pongState.score2}`;
    }

    function resetPongBall() { pongState.ball.x = pongCanvas.width / 2; pongState.ball.y = pongCanvas.height / 2; pongState.ball.dx = Math.random() > 0.5 ? 3 : -3; pongState.ball.dy = Math.random() > 0.5 ? 3 : -3; }
    function resetPong() { pongState.ball = { x: pongCanvas.width / 2, y: pongCanvas.height / 2, dx: 3, dy: 3, radius: 8 }; pongState.paddle1.y = 120; pongState.paddle2.y = 120; pongState.score1 = 0; pongState.score2 = 0; drawPong(); pongScore.textContent = `Player: ${pongState.score1} | AI: ${pongState.score2}`; }
    function startPong() { if (pongState.intervalId) clearInterval(pongState.intervalId); resetPong(); pongState.running = true; pongState.intervalId = setInterval(updatePong, 16); }

    // ===== MINESWEEPER =====
    function initMinesweeper() {
      mineState.board = Array(mineState.rows).fill().map(() => Array(mineState.cols).fill(0));
      mineState.revealed = Array(mineState.rows).fill().map(() => Array(mineState.cols).fill(false));
      mineState.flagged = Array(mineState.rows).fill().map(() => Array(mineState.cols).fill(false));
      mineState.mines = []; mineState.gameOver = false; mineState.win = false;
      while (mineState.mines.length < mineState.mineCount) { let r = Math.floor(Math.random() * mineState.rows); let c = Math.floor(Math.random() * mineState.cols); if (!mineState.mines.some(m => m.r === r && m.c === c)) { mineState.mines.push({r, c}); mineState.board[r][c] = -1; } }
      for (let r = 0; r < mineState.rows; r++) for (let c = 0; c < mineState.cols; c++) { if (mineState.board[r][c] !== -1) { let count = 0; for (let dr = -1; dr <= 1; dr++) for (let dc = -1; dc <= 1; dc++) { let nr = r+dr, nc = c+dc; if (nr >= 0 && nr < mineState.rows && nc >= 0 && nc < mineState.cols && mineState.board[nr][nc] === -1) count++; } mineState.board[r][c] = count; } }
      renderMinesweeper();
    }

    function renderMinesweeper() {
      mineBoard.innerHTML = "";
      for (let r = 0; r < mineState.rows; r++) for (let c = 0; c < mineState.cols; c++) {
        let cell = document.createElement("div"); cell.className = "mine-cell"; cell.dataset.row = r; cell.dataset.col = c;
        if (mineState.revealed[r][c]) { cell.classList.add("revealed"); if (mineState.board[r][c] === -1) { cell.textContent = "💣"; } else if (mineState.board[r][c] > 0) { cell.textContent = mineState.board[r][c]; } }
        else if (mineState.flagged[r][c]) { cell.textContent = "🚩"; cell.classList.add("flagged"); }
        cell.addEventListener("click", () => revealCell(r, c));
        cell.addEventListener("contextmenu", (e) => { e.preventDefault(); flagCell(r, c); });
        mineBoard.appendChild(cell);
      }
      if (mineState.gameOver) mineStatus.textContent = mineState.win ? "You Win!" : "Game Over!";
      else { let flagsLeft = mineState.mineCount - mineState.flagged.flat().filter(f => f).length; mineStatus.textContent = `Mines: ${flagsLeft}`; }
    }

    function revealCell(r, c) {
      if (mineState.gameOver || mineState.revealed[r][c] || mineState.flagged[r][c]) return;
      mineState.revealed[r][c] = true;
      if (mineState.board[r][c] === -1) { mineState.gameOver = true; mineState.mines.forEach(m => mineState.revealed[m.r][m.c] = true); }
      else if (mineState.board[r][c] === 0) { for (let dr = -1; dr <= 1; dr++) for (let dc = -1; dc <= 1; dc++) { let nr = r+dr, nc = c+dc; if (nr >= 0 && nr < mineState.rows && nc >= 0 && nc < mineState.cols) revealCell(nr, nc); } }
      checkWinMine(); renderMinesweeper();
    }

    function flagCell(r, c) { if (mineState.gameOver || mineState.revealed[r][c]) return; mineState.flagged[r][c] = !mineState.flagged[r][c]; renderMinesweeper(); }
    function checkWinMine() { let revealed = mineState.revealed.flat().filter(r => r).length; if (revealed === mineState.rows * mineState.cols - mineState.mineCount) { mineState.win = true; mineState.gameOver = true; } }
    function resetMinesweeper() { initMinesweeper(); }

    // ===== FLAPPY BIRD =====
    function drawFlappy() {
      flappyCtx.fillStyle = "#87CEEB"; flappyCtx.fillRect(0, 0, flappyCanvas.width, flappyCanvas.height);
      flappyCtx.fillStyle = "#FFD700"; flappyCtx.beginPath(); flappyCtx.arc(flappyState.bird.x, flappyState.bird.y, 15, 0, Math.PI * 2); flappyCtx.fill();
      flappyCtx.fillStyle = "#228B22";
      flappyState.pipes.forEach(pipe => { flappyCtx.fillRect(pipe.x, 0, 50, pipe.top); flappyCtx.fillRect(pipe.x, pipe.bottom, 50, flappyCanvas.height - pipe.bottom); });
      flappyCtx.fillStyle = "#000"; flappyCtx.font = "20px Arial"; flappyCtx.fillText(`Score: ${flappyState.score}`, 10, 30);
    }

    function updateFlappy() {
      if (!flappyState.running) return;
      flappyState.bird.velocity += flappyState.gravity; flappyState.bird.y += flappyState.bird.velocity;
      if (flappyState.pipes.length === 0 || flappyState.pipes[flappyState.pipes.length - 1].x < flappyCanvas.width - 200) { let top = Math.random() * (flappyCanvas.height - 200) + 50; flappyState.pipes.push({ x: flappyCanvas.width, top, bottom: top + 150 }); }
      flappyState.pipes.forEach(pipe => pipe.x -= 3);
      flappyState.pipes = flappyState.pipes.filter(pipe => pipe.x > -50);
      if (flappyState.bird.y < 0 || flappyState.bird.y > flappyCanvas.height) { gameOverFlappy(); return; }
      for (let pipe of flappyState.pipes) {
        if (flappyState.bird.x + 15 > pipe.x && flappyState.bird.x - 15 < pipe.x + 50 && (flappyState.bird.y - 15 < pipe.top || flappyState.bird.y + 15 > pipe.bottom)) { gameOverFlappy(); return; }
        if (pipe.x + 50 < flappyState.bird.x && !pipe.passed) { pipe.passed = true; flappyState.score++; }
      }
      drawFlappy(); flappyScore.textContent = flappyState.score;
    }

    function jumpFlappy() { if (!flappyState.running) return; flappyState.bird.velocity = flappyState.jump; }
    function gameOverFlappy() { flappyState.running = false; clearInterval(flappyState.intervalId); flappyCtx.fillStyle = "rgba(0, 0, 0, 0.5)"; flappyCtx.fillRect(0, 0, flappyCanvas.width, flappyCanvas.height); flappyCtx.fillStyle = "#FFF"; flappyCtx.font = "30px Arial"; flappyCtx.fillText("Game Over", flappyCanvas.width / 2 - 80, flappyCanvas.height / 2); }
    function resetFlappy() { flappyState.bird = { x: 50, y: 150, velocity: 0 }; flappyState.pipes = []; flappyState.score = 0; flappyState.running = false; if (flappyState.intervalId) clearInterval(flappyState.intervalId); drawFlappy(); flappyScore.textContent = flappyState.score; }
    function startFlappy() { resetFlappy(); flappyState.running = true; flappyState.intervalId = setInterval(updateFlappy, 20); }

    // ===== TETRIS =====
    const tetrisPieces = [[[1,1,1,1]],[[1,1],[1,1]],[[1,0,0],[1,1,1]],[[0,0,1],[1,1,1]],[[0,1,1],[1,1,0]],[[1,1,0],[0,1,1]],[[0,1,0],[1,1,1]]];
    const tetrisColors = ["#000","#FF0000","#00FF00","#0000FF","#FFFF00","#FF00FF","#00FFFF","#FFA500"];

    function drawTetris() {
      tetrisCtx.fillStyle = "#000"; tetrisCtx.fillRect(0, 0, tetrisCanvas.width, tetrisCanvas.height);
      for (let y = 0; y < 20; y++) for (let x = 0; x < 10; x++) { if (tetrisState.board[y][x]) { tetrisCtx.fillStyle = tetrisColors[tetrisState.board[y][x]]; tetrisCtx.fillRect(x*20, y*20, 20, 20); tetrisCtx.strokeStyle = "#FFF"; tetrisCtx.strokeRect(x*20, y*20, 20, 20); } }
      if (tetrisState.currentPiece) { tetrisCtx.fillStyle = tetrisColors[tetrisState.currentPiece.color]; for (let y = 0; y < tetrisState.currentPiece.shape.length; y++) for (let x = 0; x < tetrisState.currentPiece.shape[y].length; x++) { if (tetrisState.currentPiece.shape[y][x]) { tetrisCtx.fillRect((tetrisState.currentPos.x+x)*20, (tetrisState.currentPos.y+y)*20, 20, 20); tetrisCtx.strokeRect((tetrisState.currentPos.x+x)*20, (tetrisState.currentPos.y+y)*20, 20, 20); } } }
      tetrisCtx.fillStyle = "#FFF"; tetrisCtx.font = "20px Arial"; tetrisCtx.fillText(`Score: ${tetrisState.score}`, 10, 30);
    }

    function newPiece() { let type = Math.floor(Math.random() * tetrisPieces.length); tetrisState.currentPiece = { shape: tetrisPieces[type], color: type + 1 }; tetrisState.currentPos = { x: 3, y: 0 }; if (tetrisCollision()) gameOverTetris(); }
    function tetrisCollision() { for (let y = 0; y < tetrisState.currentPiece.shape.length; y++) for (let x = 0; x < tetrisState.currentPiece.shape[y].length; x++) { if (tetrisState.currentPiece.shape[y][x]) { let nx = tetrisState.currentPos.x+x, ny = tetrisState.currentPos.y+y; if (nx < 0 || nx >= 10 || ny >= 20 || tetrisState.board[ny][nx]) return true; } } return false; }
    function placePiece() { for (let y = 0; y < tetrisState.currentPiece.shape.length; y++) for (let x = 0; x < tetrisState.currentPiece.shape[y].length; x++) { if (tetrisState.currentPiece.shape[y][x]) tetrisState.board[tetrisState.currentPos.y+y][tetrisState.currentPos.x+x] = tetrisState.currentPiece.color; } clearLines(); newPiece(); }
    function clearLines() { for (let y = 19; y >= 0; y--) { if (tetrisState.board[y].every(c => c !== 0)) { tetrisState.board.splice(y, 1); tetrisState.board.unshift(Array(10).fill(0)); tetrisState.score += 100; y++; } } }
    function moveTetris(dx, dy) { tetrisState.currentPos.x += dx; tetrisState.currentPos.y += dy; if (tetrisCollision()) { tetrisState.currentPos.x -= dx; tetrisState.currentPos.y -= dy; if (dy > 0) placePiece(); return false; } return true; }
    function rotateTetris() { let rotated = tetrisState.currentPiece.shape[0].map((_, i) => tetrisState.currentPiece.shape.map(row => row[i]).reverse()); let old = tetrisState.currentPiece.shape; tetrisState.currentPiece.shape = rotated; if (tetrisCollision()) tetrisState.currentPiece.shape = old; }
    function updateTetris() { if (!tetrisState.running) return; moveTetris(0, 1); drawTetris(); }
    function gameOverTetris() { tetrisState.running = false; clearInterval(tetrisState.intervalId); tetrisCtx.fillStyle = "rgba(0,0,0,0.5)"; tetrisCtx.fillRect(0,0,tetrisCanvas.width,tetrisCanvas.height); tetrisCtx.fillStyle = "#FFF"; tetrisCtx.font = "30px Arial"; tetrisCtx.fillText("Game Over", tetrisCanvas.width/2-80, tetrisCanvas.height/2); }
    function resetTetris() { tetrisState.board = Array(20).fill().map(() => Array(10).fill(0)); tetrisState.score = 0; tetrisState.running = false; if (tetrisState.intervalId) clearInterval(tetrisState.intervalId); newPiece(); drawTetris(); tetrisScore.textContent = tetrisState.score; }
    function startTetris() { resetTetris(); tetrisState.running = true; tetrisState.intervalId = setInterval(updateTetris, tetrisState.dropTime); }

    // ===== AGAR.IO =====
    function resetAgar() {
      agarState.player = { x: 400, y: 300, mass: 10 }; agarState.food = []; agarState.enemies = []; agarState.running = false; agarState.score = 10;
      agarScore.textContent = `Mass: ${agarState.score}`;
      for (let i = 0; i < 50; i++) agarState.food.push({ x: Math.random()*agarCanvas.width, y: Math.random()*agarCanvas.height, mass: 1 });
      for (let i = 0; i < 10; i++) agarState.enemies.push({ x: Math.random()*agarCanvas.width, y: Math.random()*agarCanvas.height, mass: Math.random()*20+5 });
      drawAgar();
    }
    function startAgar() { if (agarState.running) return; agarState.running = true; agarState.intervalId = setInterval(updateAgar, 50); }
    function updateAgar() {
      const rect = agarCanvas.getBoundingClientRect();
      const mouseX = agarState.mouseX - rect.left, mouseY = agarState.mouseY - rect.top;
      const dx = mouseX - agarState.player.x, dy = mouseY - agarState.player.y;
      const dist = Math.sqrt(dx*dx + dy*dy);
      if (dist > 5) { agarState.player.x += (dx/dist)*2; agarState.player.y += (dy/dist)*2; }
      agarState.food = agarState.food.filter(f => { const d = Math.sqrt((f.x-agarState.player.x)**2 + (f.y-agarState.player.y)**2); if (d < agarState.player.mass/2) { agarState.player.mass += f.mass; agarState.score += f.mass; agarScore.textContent = `Mass: ${Math.floor(agarState.score)}`; return false; } return true; });
      agarState.enemies.forEach(e => { const d = Math.sqrt((e.x-agarState.player.x)**2 + (e.y-agarState.player.y)**2); if (d < (agarState.player.mass+e.mass)/2) { if (agarState.player.mass > e.mass) { agarState.player.mass += e.mass; agarState.score += e.mass; e.x = Math.random()*agarCanvas.width; e.y = Math.random()*agarCanvas.height; e.mass = Math.random()*20+5; } else resetAgar(); } });
      drawAgar();
    }
    function drawAgar() {
      agarCtx.clearRect(0, 0, agarCanvas.width, agarCanvas.height);
      agarCtx.fillStyle = 'green'; agarState.food.forEach(f => { agarCtx.beginPath(); agarCtx.arc(f.x, f.y, f.mass, 0, Math.PI*2); agarCtx.fill(); });
      agarCtx.fillStyle = 'red'; agarState.enemies.forEach(e => { agarCtx.beginPath(); agarCtx.arc(e.x, e.y, e.mass, 0, Math.PI*2); agarCtx.fill(); });
      agarCtx.fillStyle = 'blue'; agarCtx.beginPath(); agarCtx.arc(agarState.player.x, agarState.player.y, agarState.player.mass, 0, Math.PI*2); agarCtx.fill();
    }

    // ===== ASTEROIDS =====
    function resetAsteroids() {
      asteroidsState.ship = { x: 400, y: 300, angle: 0, vx: 0, vy: 0, thrust: false }; asteroidsState.asteroids = []; asteroidsState.bullets = []; asteroidsState.running = false; asteroidsState.score = 0;
      asteroidsScore.textContent = `Score: ${asteroidsState.score}`;
      for (let i = 0; i < 5; i++) asteroidsState.asteroids.push({ x: Math.random()*asteroidsCanvas.width, y: Math.random()*asteroidsCanvas.height, vx: (Math.random()-0.5)*2, vy: (Math.random()-0.5)*2, size: 3 });
      drawAsteroids();
    }
    function startAsteroids() { if (asteroidsState.running) return; asteroidsState.running = true; asteroidsState.intervalId = setInterval(updateAsteroids, 50); }
    function updateAsteroids() {
      if (asteroidsState.ship.thrust) { asteroidsState.ship.vx += Math.cos(asteroidsState.ship.angle)*0.1; asteroidsState.ship.vy += Math.sin(asteroidsState.ship.angle)*0.1; }
      asteroidsState.ship.x += asteroidsState.ship.vx; asteroidsState.ship.y += asteroidsState.ship.vy;
      if (asteroidsState.ship.x < 0) asteroidsState.ship.x = asteroidsCanvas.width; if (asteroidsState.ship.x > asteroidsCanvas.width) asteroidsState.ship.x = 0;
      if (asteroidsState.ship.y < 0) asteroidsState.ship.y = asteroidsCanvas.height; if (asteroidsState.ship.y > asteroidsCanvas.height) asteroidsState.ship.y = 0;
      asteroidsState.bullets.forEach(b => { b.x += b.vx; b.y += b.vy; });
      asteroidsState.bullets = asteroidsState.bullets.filter(b => b.x > 0 && b.x < asteroidsCanvas.width && b.y > 0 && b.y < asteroidsCanvas.height);
      asteroidsState.asteroids.forEach(a => { a.x += a.vx; a.y += a.vy; if (a.x < 0) a.x = asteroidsCanvas.width; if (a.x > asteroidsCanvas.width) a.x = 0; if (a.y < 0) a.y = asteroidsCanvas.height; if (a.y > asteroidsCanvas.height) a.y = 0; });
      asteroidsState.bullets.forEach((b, bi) => { asteroidsState.asteroids.forEach((a, ai) => { if (Math.abs(b.x-a.x) < 20 && Math.abs(b.y-a.y) < 20) { asteroidsState.bullets.splice(bi, 1); asteroidsState.asteroids.splice(ai, 1); asteroidsState.score += 10; asteroidsScore.textContent = `Score: ${asteroidsState.score}`; } }); });
      drawAsteroids();
    }
    function drawAsteroids() {
      asteroidsCtx.clearRect(0, 0, asteroidsCanvas.width, asteroidsCanvas.height);
      asteroidsCtx.save(); asteroidsCtx.translate(asteroidsState.ship.x, asteroidsState.ship.y); asteroidsCtx.rotate(asteroidsState.ship.angle); asteroidsCtx.beginPath(); asteroidsCtx.moveTo(10,0); asteroidsCtx.lineTo(-5,-5); asteroidsCtx.lineTo(-5,5); asteroidsCtx.closePath(); asteroidsCtx.strokeStyle = 'white'; asteroidsCtx.stroke(); asteroidsCtx.restore();
      asteroidsCtx.fillStyle = 'yellow'; asteroidsState.bullets.forEach(b => { asteroidsCtx.beginPath(); asteroidsCtx.arc(b.x,b.y,2,0,Math.PI*2); asteroidsCtx.fill(); });
      asteroidsCtx.strokeStyle = 'white'; asteroidsState.asteroids.forEach(a => { asteroidsCtx.beginPath(); asteroidsCtx.arc(a.x,a.y,a.size*10,0,Math.PI*2); asteroidsCtx.stroke(); });
    }

    // ===== BOARD GAME STUBS =====
    function resetPacman() { if(pacmanScore) pacmanScore.textContent = 'Score: 0'; }
    function startPacman() {}
    function resetFrogger() { if(froggerScore) froggerScore.textContent = 'Score: 0'; }
    function startFrogger() {}
    function resetSpaceInvaders() { if(spaceinvadersScore) spaceinvadersScore.textContent = 'Score: 0'; }
    function startSpaceInvaders() {}
    function resetGalaga() { if(galagaScore) galagaScore.textContent = 'Score: 0'; }
    function startGalaga() {}
    function resetCentipede() { if(centipedeScore) centipedeScore.textContent = 'Score: 0'; }
    function startCentipede() {}
    function resetMissileCommand() { if(missilecommandScore) missilecommandScore.textContent = 'Score: 0'; }
    function startMissileCommand() {}

    function initChess() {
      chessState.board = ['r','n','b','q','k','b','n','r','p','p','p','p','p','p','p','p',null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,'P','P','P','P','P','P','P','P','R','N','B','Q','K','B','N','R'];
      drawChess();
    }
    function resetChess() { initChess(); chessStatus.textContent = 'White to move'; }
    function drawChess() { chessBoard.innerHTML = ''; for (let i = 0; i < 64; i++) { const cell = document.createElement('div'); cell.className = 'chess-cell'; cell.dataset.index = i; cell.textContent = chessState.board[i] || ''; cell.addEventListener('click', () => selectChess(i)); chessBoard.appendChild(cell); } }
    function selectChess(index) {
      if (chessState.selected === null) { if (chessState.board[index] && isPieceColor(chessState.board[index], chessState.currentPlayer)) { chessState.selected = index; drawChess(); document.querySelector(`[data-index="${index}"]`).classList.add('selected'); } }
      else { if (!chessState.board[index] || !isPieceColor(chessState.board[index], chessState.currentPlayer)) { chessState.board[index] = chessState.board[chessState.selected]; chessState.board[chessState.selected] = null; chessState.currentPlayer = chessState.currentPlayer === 'white' ? 'black' : 'white'; chessStatus.textContent = `${chessState.currentPlayer} to move`; } chessState.selected = null; drawChess(); }
    }
    function isPieceColor(piece, color) { return (color === 'white' && piece === piece.toUpperCase()) || (color === 'black' && piece === piece.toLowerCase()); }

    function resetCheckers() { checkersState.board = Array(64).fill(null); drawCheckers(); checkersStatus.textContent = 'Red to move'; }
    function drawCheckers() { checkersBoard.innerHTML = ''; for (let i = 0; i < 64; i++) { const cell = document.createElement('div'); cell.className = 'checkers-cell'; cell.dataset.index = i; if (checkersState.board[i]) { cell.textContent = checkersState.board[i] === 'r' ? '●' : '○'; cell.style.color = checkersState.board[i] === 'r' ? 'red' : 'black'; } cell.addEventListener('click', () => selectCheckers(i)); checkersBoard.appendChild(cell); } }
    function selectCheckers(index) {
      if (checkersState.selected === null) { if (checkersState.board[index] && checkersState.board[index] === checkersState.currentPlayer[0]) { checkersState.selected = index; drawCheckers(); document.querySelector(`[data-index="${index}"]`).classList.add('selected'); } }
      else { if (!checkersState.board[index]) { checkersState.board[index] = checkersState.board[checkersState.selected]; checkersState.board[checkersState.selected] = null; checkersState.currentPlayer = checkersState.currentPlayer === 'red' ? 'black' : 'red'; checkersStatus.textContent = `${checkersState.currentPlayer} to move`; } checkersState.selected = null; drawCheckers(); }
    }

    function resetConnectFour() { connectfourState.board = Array(42).fill(null); drawConnectFour(); connectfourStatus.textContent = 'Red to move'; }
    function drawConnectFour() { connectfourBoard.innerHTML = ''; for (let i = 0; i < 42; i++) { const cell = document.createElement('div'); cell.className = 'connectfour-cell'; cell.dataset.index = i; if (connectfourState.board[i]) { cell.textContent = '●'; cell.style.background = connectfourState.board[i] === 'r' ? 'red' : 'yellow'; } cell.addEventListener('click', () => dropConnectFour(i % 7)); connectfourBoard.appendChild(cell); } }
    function dropConnectFour(col) { for (let row = 5; row >= 0; row--) { const index = row * 7 + col; if (!connectfourState.board[index]) { connectfourState.board[index] = connectfourState.currentPlayer[0]; connectfourState.currentPlayer = connectfourState.currentPlayer === 'red' ? 'yellow' : 'red'; connectfourStatus.textContent = `${connectfourState.currentPlayer} to move`; drawConnectFour(); break; } } }

    function initBattleship() { if(battleshipStatus) battleshipStatus.textContent = 'Place your ships'; }
    function resetBattleship() { initBattleship(); }
    function newSudoku() { if(sudokuStatus) sudokuStatus.textContent = 'Easy'; }
    function solveSudoku() {}
    function initMahjong() { if(mahjongScore) mahjongScore.textContent = 'Score: 0'; }
    function resetMahjong() { initMahjong(); }
    function newSolitaire() { if(solitaireScore) solitaireScore.textContent = 'Score: 0'; }
    function undoSolitaire() {}

    // ===== MOPE.IO =====
    function resetMopeio() {
      mopeioState.player = { x: 400, y: 300, level: 1, xp: 0, width: mopeioSizeForLevel(1), height: mopeioSizeForLevel(1) };
      mopeioState.food = []; mopeioState.animals = []; mopeioState.running = false; mopeioState.score = 1; mopeioState.killCount = 0; mopeioState.terrain = [];
      mopeioState.mouseX = mopeioCanvas.width / 2; mopeioState.mouseY = mopeioCanvas.height / 2;
      mopeioScore.textContent = `Level: ${mopeioState.score} | Kills: ${mopeioState.killCount}`;
      for (let i = 0; i < 250; i++) mopeioState.food.push({ x: Math.random()*mopeioCanvas.width, y: Math.random()*mopeioCanvas.height, size: 2+Math.random()*2, type: "food" });
      for (let i = 0; i < 36; i++) mopeioState.animals.push({ x: Math.random()*mopeioCanvas.width, y: Math.random()*mopeioCanvas.height, level: Math.floor(Math.random()*12)+1, vx: (Math.random()-0.5)*2.2, vy: (Math.random()-0.5)*2.2, health: 100, angle: Math.random()*Math.PI*2, type: "animal", active: true });
      for (let i = 0; i < 18; i++) mopeioState.terrain.push({ x: Math.random()*mopeioCanvas.width, y: Math.random()*mopeioCanvas.height, radius: 20+Math.random()*50, hue: 140+Math.random()*40, alpha: 0.16+Math.random()*0.12 });
      drawMopeio();
    }
    function startMopeio() { if (mopeioState.running) return; mopeioState.running = true; mopeioState.intervalId = setInterval(updateMopeio, 30); }
    function updateMopeio() {
      if (!mopeioState.running) return;
      const rect = mopeioCanvas.getBoundingClientRect();
      const targetX = mopeioState.mouseX - rect.left || mopeioState.player.x, targetY = mopeioState.mouseY - rect.top || mopeioState.player.y;
      const dx = targetX - mopeioState.player.x, dy = targetY - mopeioState.player.y, dist = Math.sqrt(dx*dx+dy*dy);
      const baseSpeed = 3.5 + mopeioState.player.level * 0.15;
      if (dist > 5) { const ms = Math.min(baseSpeed, dist/15); mopeioState.player.x += (dx/dist)*ms; mopeioState.player.y += (dy/dist)*ms; }
      mopeioState.player.x = Math.max(mopeioState.player.width/2, Math.min(mopeioCanvas.width-mopeioState.player.width/2, mopeioState.player.x));
      mopeioState.player.y = Math.max(mopeioState.player.height/2, Math.min(mopeioCanvas.height-mopeioState.player.height/2, mopeioState.player.y));
      mopeioState.animals.forEach(a => { if (!a.active) return; a.angle += (Math.random()-0.5)*0.3; const as = 1.2+a.level*0.08; a.vx = Math.cos(a.angle)*as; a.vy = Math.sin(a.angle)*as; a.x += a.vx; a.y += a.vy; if (a.x<20||a.x>mopeioCanvas.width-20) a.vx*=-1; if (a.y<20||a.y>mopeioCanvas.height-20) a.vy*=-1; a.x=Math.max(20,Math.min(mopeioCanvas.width-20,a.x)); a.y=Math.max(20,Math.min(mopeioCanvas.height-20,a.y)); });
      if (mopeioState.food.length < 160) for (let i = 0; i < 55; i++) mopeioState.food.push({ x: Math.random()*mopeioCanvas.width, y: Math.random()*mopeioCanvas.height, size: 2, type: "food" });
      if (mopeioState.animals.length < 42) for (let i = 0; i < 12; i++) mopeioState.animals.push({ x: Math.random()*mopeioCanvas.width, y: Math.random()*mopeioCanvas.height, level: Math.max(1,Math.ceil(mopeioState.player.level*0.75)+Math.floor(Math.random()*5)), vx: (Math.random()-0.5)*2.4, vy: (Math.random()-0.5)*2.4, health: 100, angle: Math.random()*Math.PI*2, type: "animal", active: true });
      mopeioState.food = mopeioState.food.filter(f => { const d = Math.hypot(f.x-mopeioState.player.x,f.y-mopeioState.player.y); if (d<mopeioState.player.width/2+f.size) { mopeioState.player.xp+=2+Math.floor(mopeioState.player.level/3); if (mopeioState.player.xp>=15) { if (mopeioState.player.level<mopeioState.maxLevel) { mopeioState.player.level++; mopeioState.score=mopeioState.player.level; const sz=mopeioSizeForLevel(mopeioState.player.level); mopeioState.player.width=sz; mopeioState.player.height=sz; } mopeioState.player.xp=0; } mopeioScore.textContent=`Level: ${mopeioState.score} | Kills: ${mopeioState.killCount}`; return false; } return true; });
      mopeioState.animals = mopeioState.animals.filter(a => { if (!a.active) return true; const d=Math.hypot(a.x-mopeioState.player.x,a.y-mopeioState.player.y), ps=mopeioState.player.width/2, as2=a.level*2.8; if (d<ps+as2) { if (mopeioState.player.level>a.level) { mopeioState.killCount++; mopeioState.player.xp+=a.level*5; if (mopeioState.player.xp>=15) { if (mopeioState.player.level<mopeioState.maxLevel) { mopeioState.player.level++; mopeioState.score=mopeioState.player.level; const sz=mopeioSizeForLevel(mopeioState.player.level); mopeioState.player.width=sz; mopeioState.player.height=sz; } mopeioState.player.xp=0; } mopeioScore.textContent=`Level: ${mopeioState.score} | Kills: ${mopeioState.killCount}`; for (let i=0;i<a.level+5;i++) mopeioState.food.push({x:a.x+(Math.random()-0.5)*36,y:a.y+(Math.random()-0.5)*36,size:2,type:"food"}); return false; } else if (mopeioState.player.level<a.level) { mopeioState.running=false; clearInterval(mopeioState.intervalId); mopeioScore.textContent=`Game Over! Final Level: ${mopeioState.score} | Kills: ${mopeioState.killCount}`; } } return true; });
      drawMopeio();
    }
    function drawMopeio() {
      mopeioCtx.clearRect(0,0,mopeioCanvas.width,mopeioCanvas.height);
      const bg=mopeioCtx.createLinearGradient(0,0,0,mopeioCanvas.height); bg.addColorStop(0,'#0b1320'); bg.addColorStop(0.4,'#111d2d'); bg.addColorStop(1,'#12203a'); mopeioCtx.fillStyle=bg; mopeioCtx.fillRect(0,0,mopeioCanvas.width,mopeioCanvas.height);
      mopeioCtx.strokeStyle='rgba(255,255,255,0.04)'; mopeioCtx.lineWidth=1; for (let x=0;x<=mopeioCanvas.width;x+=80){mopeioCtx.beginPath();mopeioCtx.moveTo(x,0);mopeioCtx.lineTo(x,mopeioCanvas.height);mopeioCtx.stroke();} for (let y=0;y<=mopeioCanvas.height;y+=80){mopeioCtx.beginPath();mopeioCtx.moveTo(0,y);mopeioCtx.lineTo(mopeioCanvas.width,y);mopeioCtx.stroke();}
      mopeioState.terrain.forEach(t=>{mopeioCtx.fillStyle=`hsla(${t.hue},70%,50%,${t.alpha})`;mopeioCtx.beginPath();mopeioCtx.arc(t.x,t.y,t.radius,0,Math.PI*2);mopeioCtx.fill();});
      mopeioCtx.save(); mopeioCtx.shadowBlur=8; mopeioCtx.shadowColor='rgba(34,197,94,0.75)'; mopeioCtx.fillStyle='#34d399'; mopeioState.food.forEach(f=>{mopeioCtx.beginPath();mopeioCtx.arc(f.x,f.y,f.size,0,Math.PI*2);mopeioCtx.fill();}); mopeioCtx.restore();
      mopeioState.animals.forEach(a=>{if(!a.active)return;const sz=a.level*3.2,hue=(a.level*22+140)%360;mopeioCtx.fillStyle=`hsl(${hue},85%,55%)`;mopeioCtx.beginPath();mopeioCtx.arc(a.x,a.y,sz,0,Math.PI*2);mopeioCtx.fill();mopeioCtx.fillStyle='#fff';mopeioCtx.font='bold 11px system-ui';mopeioCtx.textAlign='center';mopeioCtx.fillText(a.level,a.x,a.y+4);});
      mopeioCtx.save(); mopeioCtx.shadowBlur=22; mopeioCtx.shadowColor='rgba(96,165,250,0.6)'; const pg=mopeioCtx.createRadialGradient(mopeioState.player.x-3,mopeioState.player.y-3,0,mopeioState.player.x,mopeioState.player.y,mopeioState.player.width/2); pg.addColorStop(0,'#60a5fa'); pg.addColorStop(1,'#3b82f6'); mopeioCtx.fillStyle=pg; mopeioCtx.beginPath(); mopeioCtx.arc(mopeioState.player.x,mopeioState.player.y,mopeioState.player.width/2,0,Math.PI*2); mopeioCtx.fill(); mopeioCtx.restore();
      mopeioCtx.fillStyle='#fff'; mopeioCtx.font='bold 14px system-ui'; mopeioCtx.textAlign='center'; mopeioCtx.fillText(mopeioState.player.level,mopeioState.player.x,mopeioState.player.y+5);
      mopeioCtx.fillStyle='#4af2c5'; mopeioCtx.font='12px system-ui'; mopeioCtx.textAlign='left'; mopeioCtx.fillText(`XP: ${mopeioState.player.xp}/15`,10,22); mopeioCtx.fillText(`Level: ${mopeioState.player.level}/${mopeioState.maxLevel}`,10,40);
    }

    // ===== PAPER.IO 2 =====
    function resetPaperio2() {
      paperio2State.player={x:400,y:300,trail:[],territory:[]}; paperio2State.enemies=[]; paperio2State.running=false; paperio2State.score=0;
      paperio2State.mouseX=paperio2Canvas.width/2; paperio2State.mouseY=paperio2Canvas.height/2;
      paperio2Score.textContent=`Area: ${paperio2State.score}`;
      for (let i=0;i<6;i++) paperio2State.enemies.push({x:Math.random()*paperio2Canvas.width,y:Math.random()*paperio2Canvas.height,vx:(Math.random()-0.5)*3,vy:(Math.random()-0.5)*3});
      drawPaperio2();
    }
    function startPaperio2() { if (paperio2State.running) return; paperio2State.running=true; paperio2State.intervalId=setInterval(updatePaperio2,40); }
    function updatePaperio2() {
      const rect=paperio2Canvas.getBoundingClientRect(); const tx=paperio2State.mouseX-rect.left||paperio2State.player.x, ty=paperio2State.mouseY-rect.top||paperio2State.player.y;
      const dx=tx-paperio2State.player.x, dy=ty-paperio2State.player.y, dist=Math.max(Math.sqrt(dx*dx+dy*dy),1);
      paperio2State.player.x+=(dx/dist)*4; paperio2State.player.y+=(dy/dist)*4;
      paperio2State.player.x=Math.max(0,Math.min(paperio2Canvas.width,paperio2State.player.x)); paperio2State.player.y=Math.max(0,Math.min(paperio2Canvas.height,paperio2State.player.y));
      if (paperio2State.drawing) paperio2State.player.trail.push({x:paperio2State.player.x,y:paperio2State.player.y});
      paperio2State.enemies.forEach(e=>{e.x+=e.vx;e.y+=e.vy;if(e.x<0||e.x>paperio2Canvas.width)e.vx*=-1;if(e.y<0||e.y>paperio2Canvas.height)e.vy*=-1;});
      if (paperio2State.player.trail.length>12) { paperio2State.player.territory.push(...paperio2State.player.trail); paperio2State.player.trail=[]; paperio2State.score+=10; paperio2Score.textContent=`Area: ${paperio2State.score}`; }
      drawPaperio2();
    }
    function drawPaperio2() {
      paperio2Ctx.clearRect(0,0,paperio2Canvas.width,paperio2Canvas.height);
      const bg=paperio2Ctx.createLinearGradient(0,0,paperio2Canvas.width,paperio2Canvas.height); bg.addColorStop(0,'#07101f'); bg.addColorStop(1,'#0e1f3a'); paperio2Ctx.fillStyle=bg; paperio2Ctx.fillRect(0,0,paperio2Canvas.width,paperio2Canvas.height);
      paperio2Ctx.fillStyle='rgba(96,165,250,0.15)'; paperio2State.player.territory.forEach(p=>{paperio2Ctx.beginPath();paperio2Ctx.arc(p.x,p.y,7,0,Math.PI*2);paperio2Ctx.fill();});
      paperio2Ctx.strokeStyle='rgba(59,130,246,0.95)'; paperio2Ctx.lineWidth=4; paperio2Ctx.beginPath(); paperio2State.player.trail.forEach((p,i)=>{if(i===0)paperio2Ctx.moveTo(p.x,p.y);else paperio2Ctx.lineTo(p.x,p.y);}); paperio2Ctx.stroke();
      paperio2Ctx.save(); paperio2Ctx.shadowBlur=18; paperio2Ctx.shadowColor='rgba(56,189,248,0.4)'; paperio2Ctx.fillStyle='#38bdf8'; paperio2Ctx.beginPath(); paperio2Ctx.arc(paperio2State.player.x,paperio2State.player.y,10,0,Math.PI*2); paperio2Ctx.fill(); paperio2Ctx.restore();
      paperio2Ctx.fillStyle='#f43f5e'; paperio2State.enemies.forEach(e=>{paperio2Ctx.beginPath();paperio2Ctx.arc(e.x,e.y,10,0,Math.PI*2);paperio2Ctx.fill();});
    }

    // ===== MILO =====
    function initMilo() { miloState.messages=[]; updateMiloChat(); addMiloMessage("milo","Hello! I'm Milo, your AI gaming guide. Ask me about any game for tips and strategies! We now have 🏀 Basketball and 🟥 Roblox too!"); }
    function addMiloMessage(sender, text) { miloState.messages.push({sender,text}); updateMiloChat(); }
    function updateMiloChat() {
      const messagesDiv=document.getElementById("miloMessages"); messagesDiv.innerHTML="";
      miloState.messages.forEach(msg=>{const msgDiv=document.createElement("div");msgDiv.className=`milo-message ${msg.sender}`;msgDiv.textContent=msg.sender==="milo"?`Milo: ${msg.text}`:`You: ${msg.text}`;messagesDiv.appendChild(msgDiv);});
      messagesDiv.scrollTop=messagesDiv.scrollHeight;
    }
    function getMiloResponse(input) {
      const lowerInput=input.toLowerCase();
      for (const key in miloState.responses) { if (lowerInput.includes(key)) return miloState.responses[key]; }
      return miloState.responses.default;
    }

    // ===== EVENT LISTENERS =====
    gameTabs.forEach(tab => tab.addEventListener("click", () => showGame(tab.dataset.game)));

    signInBtn.addEventListener("click", () => { if (currentAccount) signOut(); else showModal(); });
    closeModal.addEventListener("click", hideModal);
    forceSignInButton.addEventListener("click", showModal);
    signInModal.addEventListener("click", (event) => { if (event.target === signInModal) hideModal(); });

    document.addEventListener("keydown", (event) => {
      if (event.key === "Escape" && !signInModal.classList.contains("hidden")) hideModal();
      handleGameKeyDown(event);
      const activeGame = document.querySelector(".game-tab.active")?.dataset.game;
      if (activeGame === "2048") { if (event.key === "ArrowLeft") move2048("left"); if (event.key === "ArrowRight") move2048("right"); if (event.key === "ArrowUp") move2048("up"); if (event.key === "ArrowDown") move2048("down"); }
      if (activeGame === "pong") { if (event.key === "ArrowUp" && pongState.paddle1.y > 0) pongState.paddle1.y -= 10; if (event.key === "ArrowDown" && pongState.paddle1.y < pongCanvas.height - pongState.paddle1.height) pongState.paddle1.y += 10; }
      if (activeGame === "flappybird" && event.code === "Space") { event.preventDefault(); jumpFlappy(); }
      if (activeGame === "tetris" && tetrisState.running) { if (event.key === "ArrowLeft") moveTetris(-1,0); if (event.key === "ArrowRight") moveTetris(1,0); if (event.key === "ArrowDown") moveTetris(0,1); if (event.key === "ArrowUp") rotateTetris(); }
      if (activeGame === "asteroids") { if (event.key === "ArrowLeft") asteroidsState.ship.angle -= 0.1; if (event.key === "ArrowRight") asteroidsState.ship.angle += 0.1; if (event.key === "ArrowUp") asteroidsState.ship.thrust = true; if (event.key === " ") { asteroidsState.bullets.push({x:asteroidsState.ship.x+Math.cos(asteroidsState.ship.angle)*15,y:asteroidsState.ship.y+Math.sin(asteroidsState.ship.angle)*15,vx:Math.cos(asteroidsState.ship.angle)*5,vy:Math.sin(asteroidsState.ship.angle)*5}); event.preventDefault(); } }
    });

    document.addEventListener("keyup", (event) => {
      handleGameKeyUp(event);
      if (event.key === "ArrowUp") asteroidsState.ship.thrust = false;
    });

    document.addEventListener("mousemove", (event) => {
      const activeGame = document.querySelector(".game-tab.active")?.dataset.game;
      if (activeGame === "agar") { agarState.mouseX = event.clientX; agarState.mouseY = event.clientY; }
      if (activeGame === "mopeio") { mopeioState.mouseX = event.clientX; mopeioState.mouseY = event.clientY; }
      if (activeGame === "paperio2") { const rect = paperio2Canvas.getBoundingClientRect(); paperio2State.mouseX = event.clientX - rect.left; paperio2State.mouseY = event.clientY - rect.top; }
    });

    document.addEventListener("mousedown", () => { if (document.querySelector(".game-tab.active")?.dataset.game === "paperio2") paperio2State.drawing = true; });
    document.addEventListener("mouseup", () => { if (document.querySelector(".game-tab.active")?.dataset.game === "paperio2") paperio2State.drawing = false; });

    signInForm.addEventListener("submit", (event) => {
      event.preventDefault();
      const username = usernameInput.value.trim(), password = passwordInput.value;
      if (!username || !password) return;
      if (bannedUsers.includes(username)) { alert("This account is banned."); return; }
      const account = accounts.find(acc => acc.username === username);
      if (account) {
        if (account.password === password) { currentAccount = account; localStorage.setItem("novaCoreCurrent", JSON.stringify(currentAccount)); loginHistory.push({username, timestamp: Date.now()}); localStorage.setItem("novaCoreHistory", JSON.stringify(loginHistory)); updateAccountUI(currentAccount); hideSignInGate(); hideModal(); }
        else { alert("Invalid username or password."); }
      } else { saveAccount(username, password); }
    });

    playFeaturedBtn.addEventListener("click", () => {
      if (!currentAccount) { showModal(); return; }
      showGame("snake");
      document.getElementById("games").scrollIntoView({ behavior: "smooth" });
    });

    snakeStart.addEventListener("click", startSnake);
    breakoutStart.addEventListener("click", startBreakout);
    game2048Reset.addEventListener("click", reset2048);
    pongReset.addEventListener("click", () => { pongState.running = false; if (pongState.intervalId) clearInterval(pongState.intervalId); resetPong(); });
    document.getElementById("pongStart").addEventListener("click", startPong);
    mineReset.addEventListener("click", resetMinesweeper);
    document.getElementById("mineStart").addEventListener("click", () => { if (!currentAccount) { showModal(); return; } initMinesweeper(); });
    flappyReset.addEventListener("click", resetFlappy);
    document.getElementById("flappyStart").addEventListener("click", startFlappy);
    flappyCanvas.addEventListener("click", jumpFlappy);
    tetrisReset.addEventListener("click", resetTetris);
    document.getElementById("tetrisStart").addEventListener("click", startTetris);
    document.getElementById("agarStart").addEventListener("click", startAgar);
    agarReset.addEventListener("click", resetAgar);
    document.getElementById("asteroidsStart").addEventListener("click", startAsteroids);
    asteroidsReset.addEventListener("click", resetAsteroids);
    document.getElementById("pacmanStart").addEventListener("click", startPacman);
    pacmanReset.addEventListener("click", resetPacman);
    document.getElementById("froggerStart").addEventListener("click", startFrogger);
    froggerReset.addEventListener("click", resetFrogger);
    document.getElementById("spaceinvadersStart").addEventListener("click", startSpaceInvaders);
    spaceinvadersReset.addEventListener("click", resetSpaceInvaders);
    document.getElementById("galagaStart").addEventListener("click", startGalaga);
    galagaReset.addEventListener("click", resetGalaga);
    document.getElementById("centipedeStart").addEventListener("click", startCentipede);
    centipedeReset.addEventListener("click", resetCentipede);
    document.getElementById("missilecommandStart").addEventListener("click", startMissileCommand);
    missilecommandReset.addEventListener("click", resetMissileCommand);
    chessReset.addEventListener("click", resetChess);
    checkersReset.addEventListener("click", resetCheckers);
    connectfourReset.addEventListener("click", resetConnectFour);
    battleshipReset.addEventListener("click", resetBattleship);
    sudokuNew.addEventListener("click", newSudoku);
    sudokuSolve.addEventListener("click", solveSudoku);
    mahjongReset.addEventListener("click", resetMahjong);
    solitaireNew.addEventListener("click", newSolitaire);
    solitaireUndo.addEventListener("click", undoSolitaire);
    document.getElementById("mopeioStart").addEventListener("click", startMopeio);
    mopeioReset.addEventListener("click", resetMopeio);
    document.getElementById("paperio2Start").addEventListener("click", startPaperio2);
    paperio2Reset.addEventListener("click", resetPaperio2);

    const miloSidebar = document.getElementById("miloSidebar");
    const navMiloToggle = document.getElementById("navMiloToggle");
    const miloToggle = document.getElementById("miloToggle");
    const mainContent = document.querySelector("main");

    navMiloToggle.addEventListener("click", () => { miloSidebar.classList.toggle("open"); mainContent.classList.toggle("sidebar-open"); });
    navAdminToggle.addEventListener("click", () => { const panel = document.getElementById("adminPanel"); if (panel && panel.classList.contains("open")) hideAdminPanel(); else showAdminPanel(); });
    miloToggle.addEventListener("click", () => { miloSidebar.classList.remove("open"); mainContent.classList.remove("sidebar-open"); });

    const miloInput = document.getElementById("miloInput");
    miloInput.addEventListener("keypress", (e) => {
      if (e.key === "Enter") {
        const input = miloInput.value.trim();
        if (input) { addMiloMessage("user", input); setTimeout(() => addMiloMessage("milo", getMiloResponse(input)), 500); miloInput.value = ""; }
      }
    });

    // ===== INIT =====
    loadAccount();
    resetSnake();
    resetTicTacToe();
    init2048();
    resetPong();
    initMinesweeper();
    resetFlappy();
    resetTetris();
    resetAgar();
    resetAsteroids();
    resetPacman();
    resetFrogger();
    resetSpaceInvaders();
    resetGalaga();
    resetCentipede();
    resetMissileCommand();
    initChess();
    resetCheckers();
    resetConnectFour();
    initBattleship();
    newSudoku();
    initMahjong();
    newSolitaire();
    resetMopeio();
    resetPaperio2();
    initMilo();
    showGame("snake");
  </script>
</body>
</html>
