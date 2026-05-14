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

    /* Entry Modal */
    .entry-modal {
      position: fixed;
      inset: 0;
      background: var(--bg);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 100;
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

    .agar-canvas, .asteroids-canvas, .missilecommand-canvas { max-width: 800px; }
    .pacman-canvas { max-width: 448px; }
    .frogger-canvas { max-width: 400px; }
    .spaceinvaders-canvas { max-width: 480px; }
    .galaga-canvas { max-width: 384px; }
    .centipede-canvas { max-width: 480px; }
  </style>
</head>
<body>
  <!-- Entry Modal -->
  <div class="entry-modal" id="entryModal">
    <div class="entry-card">
      <h1>🎵 Temu FunFri 🎵</h1>
      <p>Click to enter and enjoy Swing Lynn</p>
      <button class="btn-primary" id="enterBtn">Click to Enter</button>
    </div>
  </div>

  <audio id="musicPlayer" loop>
    <source src="https://open.spotify.com/oembed?url=spotify:track:7qiZfU4dY1lMDE50rF3eKf" type="audio/mpeg">
  </audio>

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
    // Entry Modal Handler with Music
    const entryModal = document.getElementById('entryModal');
    const enterBtn = document.getElementById('enterBtn');
    const musicPlayer = document.getElementById('musicPlayer');

    enterBtn.addEventListener('click', () => {
      // Play music with fallback using Web Audio API
      const context = new (window.AudioContext || window.webkitAudioContext)();
      const oscillator = context.createOscillator();
      const gainNode = context.createGain();
      
      oscillator.connect(gainNode);
      gainNode.connect(context.destination);
      
      oscillator.frequency.value = 440; // A note
      gainNode.gain.setValueAtTime(0.1, context.currentTime);
      gainNode.gain.exponentialRampToValueAtTime(0.01, context.currentTime + 0.5);
      
      oscillator.start(context.currentTime);
      oscillator.stop(context.currentTime + 0.5);
      
      // Hide modal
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