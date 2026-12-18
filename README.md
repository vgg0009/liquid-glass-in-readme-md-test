<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#070910">
  <meta name="description" content="LIQUID — a living study of light, glass, and interface.">
  <title>LIQUID — A study in living glass</title>
  <style>
    :root {
      color-scheme: dark;
      --ink: #f5f5f8;
      --muted: #9a9ba8;
      --faint: #666875;
      --line: rgb(255 255 255 / 9%);
      --panel: rgb(22 24 34 / 54%);
      --panel-strong: rgb(22 24 34 / 76%);
      --accent: #a795ff;
      --accent-rgb: 167, 149, 255;
      --hue: 0deg;
      --glass-blur: 20px;
      --brightness: 1;
      --ease: cubic-bezier(.2, .75, .25, 1);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #070910;
      color: var(--ink);
      scroll-behavior: smooth;
    }

    *, *::before, *::after { box-sizing: border-box; }
    body { margin: 0; min-width: 320px; background: #070910; }
    button, input { font: inherit; }
    button { color: inherit; }
    button:focus-visible, a:focus-visible, input:focus-visible {
      outline: 2px solid #d5ccff;
      outline-offset: 4px;
    }
    a { color: inherit; text-decoration: none; }
    ::selection { color: #080910; background: #d3cbff; }
    .wrap { width: min(1240px, calc(100% - 96px)); margin-inline: auto; }
    .glass {
      background:
        linear-gradient(155deg, rgb(255 255 255 / 21%), transparent 32%),
        linear-gradient(325deg, rgb(var(--accent-rgb) / 9%), transparent 52%),
        rgb(24 26 38 / 35%);
      border: 1px solid rgb(255 255 255 / 20%);
      box-shadow:
        inset 0 1px 0 rgb(255 255 255 / 28%),
        inset 0 -1px 0 rgb(255 255 255 / 9%),
        0 22px 65px rgb(0 0 0 / 28%);
      -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(1.9);
      backdrop-filter: blur(var(--glass-blur)) saturate(1.9);
    }
    .eyebrow {
      display: flex;
      align-items: center;
      gap: 10px;
      color: #c3bddc;
      font-size: 10px;
      font-weight: 650;
      letter-spacing: .19em;
      text-transform: uppercase;
    }
    .eyebrow::before {
      width: 18px;
      height: 1px;
      content: "";
      background: var(--accent);
      box-shadow: 0 0 12px var(--accent);
    }

    .topbar {
      position: absolute;
      z-index: 20;
      top: 24px;
      left: 50%;
      display: flex;
      width: min(1240px, calc(100% - 96px));
      height: 54px;
      align-items: center;
      justify-content: space-between;
      padding: 0 18px;
      border: 1px solid rgb(255 255 255 / 10%);
      border-radius: 18px;
      background: rgb(12 13 20 / 46%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 8%);
      -webkit-backdrop-filter: blur(24px) saturate(1.5);
      backdrop-filter: blur(24px) saturate(1.5);
      transform: translateX(-50%);
    }
    .brand { display: flex; align-items: center; gap: 10px; font-size: 12px; font-weight: 750; letter-spacing: .18em; }
    .brand-mark {
      display: grid;
      width: 24px;
      height: 24px;
      place-items: center;
      border: 1px solid rgb(255 255 255 / 32%);
      border-radius: 50%;
      background: radial-gradient(circle at 35% 28%, #eeeaff, #9f8cff 36%, #43396d 75%, #161521);
      box-shadow: 0 0 16px rgb(var(--accent-rgb) / 38%);
    }
    .brand-mark::after { width: 6px; height: 6px; border: 1px solid white; border-radius: 50%; content: ""; }
    .nav-links { display: flex; align-items: center; gap: 30px; color: #b7b6c1; font-size: 11px; }
    .nav-links a { transition: color .2s ease; }
    .nav-links a:hover { color: white; }
    .nav-index { color: #777987; font-size: 10px; letter-spacing: .14em; }

    .hero {
      position: relative;
      display: flex;
      min-height: 820px;
      height: min(100svh, 980px);
      flex-direction: column;
      justify-content: center;
      overflow: hidden;
      border-bottom: 1px solid var(--line);
      isolation: isolate;
      background:
        radial-gradient(ellipse at 70% 43%, rgb(56 45 100 / 22%), transparent 39%),
        radial-gradient(ellipse at 15% 92%, rgb(23 65 85 / 13%), transparent 38%),
        #080910;
    }
    .hero::after {
      position: absolute;
      z-index: 0;
      right: -13%;
      bottom: -34%;
      width: 75vw;
      height: 75vw;
      border: 1px solid rgb(158 148 255 / 13%);
      border-radius: 50%;
      background: radial-gradient(ellipse at 38% 36%, rgb(175 149 255 / 7%), transparent 57%);
      box-shadow: inset 0 0 100px rgb(143 106 255 / 4%), 0 0 60px rgb(117 121 248 / 5%);
      content: "";
      pointer-events: none;
      animation: orbit-drift 36s ease-in-out infinite alternate;
    }
    .hero::before {
      position: absolute;
      z-index: 0;
      top: 10%;
      right: 3%;
      width: 48vw;
      height: 48vw;
      border: 1px solid rgb(255 255 255 / 4%);
      border-radius: 50%;
      content: "";
      pointer-events: none;
      transform: scale(.88);
    }
    #heroCanvas {
      position: absolute;
      z-index: 0;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: .97;
      filter: hue-rotate(var(--hue));
      pointer-events: none;
    }
    .hero-atmosphere {
      position: absolute;
      z-index: 1;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
    }
    .glass-mote {
      position: absolute;
      display: block;
      border: 1px solid rgb(255 255 255 / 50%);
      border-radius: 50%;
      background:
        radial-gradient(ellipse at 30% 23%, rgb(255 255 255 / 95%), transparent 7%),
        radial-gradient(ellipse at 35% 29%, rgb(255 255 255 / 39%), transparent 19%),
        radial-gradient(ellipse at 69% 76%, rgb(73 218 231 / 34%), transparent 52%),
        radial-gradient(ellipse at 42% 45%, rgb(181 155 255 / 28%), transparent 75%);
      box-shadow: inset -4px -6px 12px rgb(2 5 19 / 55%), inset 3px 3px 9px rgb(255 255 255 / 28%), 0 0 28px rgb(146 150 255 / 17%);
      -webkit-backdrop-filter: blur(2px) saturate(1.8);
      backdrop-filter: blur(2px) saturate(1.8);
      animation: mote-drift 9s ease-in-out infinite alternate;
    }
    .mote-a { top: 26%; right: 24%; width: 43px; height: 43px; animation-delay: -3s; }
    .mote-b { right: 10%; bottom: 29%; width: 24px; height: 24px; animation-delay: -6s; }
    .mote-c { top: 20%; right: 17%; width: 13px; height: 13px; animation-delay: -1s; }
    .hero-readout {
      position: absolute;
      z-index: 2;
      top: 20%;
      right: max(50px, calc((100vw - 1190px) / 2));
      display: grid;
      width: 158px;
      gap: 7px;
      padding: 14px 15px 13px;
      border-radius: 14px;
      background: linear-gradient(148deg, rgb(255 255 255 / 19%), transparent 45%), rgb(19 22 34 / 35%);
      animation: readout-in .9s .8s both var(--ease);
    }
    .hero-readout span { color: #b7b1cd; font-size: 7px; letter-spacing: .16em; }
    .hero-readout strong { font-size: 20px; font-weight: 500; letter-spacing: -.05em; }
    .hero-readout strong small { margin-left: 5px; color: #aaa5bd; font-size: 8px; font-weight: 500; letter-spacing: .12em; }
    .hero-readout > small { color: #8d8e9d; font-size: 8px; }
    .spectrum { display: flex; gap: 2px; height: 3px; margin-top: 2px; overflow: hidden; border-radius: 8px; }
    .spectrum i { flex: 1; background: linear-gradient(90deg, #76dff3, #a795ff, #f3a5dc, #ffdb9c); opacity: .8; }
    .hero-copy { position: relative; z-index: 2; padding-top: 40px; }
    .hero-copy > .eyebrow { animation: rise-in .7s both var(--ease); }
    .hero h1 {
      max-width: 850px;
      margin: 0;
      font-size: clamp(72px, 12.5vw, 174px);
      font-weight: 560;
      letter-spacing: -.105em;
      line-height: .78;
      animation: rise-in .9s .08s both var(--ease);
      text-shadow: 0 9px 40px rgb(0 0 0 / 18%);
    }
    .hero h1 span { color: rgb(245 245 248 / 62%); font-weight: 350; }
    .hero-subline {
      display: flex;
      max-width: 635px;
      align-items: flex-end;
      justify-content: space-between;
      gap: 25px;
      margin-top: 42px;
      animation: rise-in .8s .22s both var(--ease);
    }
    .hero-subline p { max-width: 330px; margin: 0; color: #a8a8b4; font-size: 14px; line-height: 1.8; }
    .hero-subline p strong { color: #f3f1fa; font-weight: 500; }
    .hero-edition { color: #777987; font-size: 9px; letter-spacing: .16em; line-height: 1.8; text-align: right; text-transform: uppercase; }
    @keyframes rise-in { from { opacity: 0; filter: blur(10px); transform: translateY(22px); } to { opacity: 1; filter: blur(0); transform: translateY(0); } }
    @keyframes readout-in { from { opacity: 0; filter: blur(8px); transform: translateY(-12px) rotate(2deg); } to { opacity: 1; filter: blur(0); transform: translateY(0) rotate(0); } }
    @keyframes mote-drift { to { translate: 8px -15px; scale: 1.12; filter: brightness(1.3); } }
    @keyframes orbit-drift { to { transform: translate3d(-4%, -3%, 0) rotate(12deg) scale(1.08); } }
    .enhanced-motion .reveal { opacity: 0; filter: blur(7px); transform: translate3d(0, 28px, 0) scale(.987); transition: opacity .8s var(--ease), filter .8s var(--ease), transform .8s var(--ease); }
    .enhanced-motion .reveal.is-visible { opacity: 1; filter: blur(0); transform: none; }
    .enhanced-motion .component-card:nth-child(2) { transition-delay: .08s; }
    .enhanced-motion .component-card:nth-child(3) { transition-delay: .16s; }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; scroll-behavior: auto !important; transition-duration: .01ms !important; }
    }
    .hero-caption {
      position: absolute;
      right: max(48px, calc((100vw - 1240px) / 2));
      bottom: 58px;
      z-index: 2;
      display: flex;
      align-items: center;
      gap: 10px;
      color: #a8a6b3;
      font-size: 9px;
      letter-spacing: .16em;
      text-transform: uppercase;
    }
    .caption-light { width: 5px; height: 5px; border-radius: 50%; background: #d5cbff; box-shadow: 0 0 12px 3px rgb(var(--accent-rgb) / 48%); }
    .scroll-cue {
      position: absolute;
      bottom: 48px;
      left: max(48px, calc((100vw - 1240px) / 2));
      z-index: 2;
      display: flex;
      align-items: center;
      gap: 12px;
      color: #898a97;
      font-size: 9px;
      letter-spacing: .15em;
      text-transform: uppercase;
    }
    .scroll-cue span { display: inline-block; width: 38px; height: 1px; background: linear-gradient(90deg, var(--accent), transparent); }

    .section { padding: 142px 0; border-bottom: 1px solid var(--line); }
    .section-head { display: flex; align-items: flex-end; justify-content: space-between; gap: 30px; margin-bottom: 52px; }
    .section-head h2 { margin: 18px 0 0; font-size: clamp(42px, 6vw, 76px); font-weight: 480; letter-spacing: -.075em; line-height: .96; }
    .section-head p { max-width: 305px; margin: 0 0 4px; color: var(--muted); font-size: 12px; line-height: 1.8; }
    .section-number { color: #777987; font-size: 10px; letter-spacing: .16em; }

    /* Desktop study */
    .desktop-section { padding-top: 118px; }
    .desktop-frame {
      position: relative;
      overflow: hidden;
      min-height: 690px;
      border: 1px solid rgb(255 255 255 / 13%);
      border-radius: 25px;
      background: #0c0d16;
      box-shadow: 0 35px 100px rgb(0 0 0 / 48%), inset 0 1px 0 rgb(255 255 255 / 9%);
      isolation: isolate;
    }
    .desktop-wallpaper {
      position: absolute;
      z-index: -2;
      inset: 0;
      overflow: hidden;
      filter: brightness(var(--brightness)) hue-rotate(var(--hue));
      background:
        radial-gradient(ellipse 42% 72% at 75% 53%, rgb(140 100 255 / 35%), transparent 75%),
        radial-gradient(ellipse 34% 64% at 69% 63%, rgb(54 201 212 / 24%), transparent 72%),
        radial-gradient(ellipse 31% 57% at 45% 43%, rgb(131 105 232 / 35%), transparent 73%),
        radial-gradient(ellipse 25% 44% at 56% 65%, rgb(44 192 192 / 25%), transparent 72%),
        radial-gradient(ellipse 23% 38% at 37% 68%, rgb(231 115 174 / 19%), transparent 73%),
        radial-gradient(ellipse 30% 46% at 25% 80%, rgb(255 119 165 / 21%), transparent 76%),
        radial-gradient(ellipse 60% 88% at 80% 100%, #222545, transparent 70%),
        linear-gradient(145deg, #121528, #10111b 55%, #171a2a);
    }
    .desktop-wallpaper::before {
      position: absolute;
      top: 11%;
      left: 34%;
      width: min(47vw, 530px);
      aspect-ratio: 1;
      content: "";
      border: 1px solid rgb(255 255 255 / 13%);
      border-radius: 50% 50% 47% 53%;
      background:
        radial-gradient(ellipse at 32% 23%, rgb(255 255 255 / 78%), transparent 5%),
        radial-gradient(ellipse at 37% 29%, rgb(228 220 255 / 72%), transparent 19%),
        radial-gradient(ellipse at 53% 64%, rgb(118 99 224 / 54%), transparent 57%),
        radial-gradient(ellipse at 73% 77%, rgb(63 218 207 / 28%), transparent 50%),
        linear-gradient(145deg, rgb(235 228 255 / 18%), rgb(29 164 180 / 9%) 55%, rgb(255 135 171 / 16%));
      box-shadow: inset 15px 20px 70px rgb(255 255 255 / 8%), 0 0 90px rgb(128 94 231 / 18%);
      filter: blur(.2px);
      opacity: .82;
      transform: rotate(17deg) scale(.84);
      animation: float-orb 23s ease-in-out infinite alternate;
    }
    .desktop-wallpaper::after {
      position: absolute;
      right: 1%;
      bottom: -34%;
      left: -9%;
      height: 72%;
      border: 1px solid rgb(205 199 255 / 13%);
      border-radius: 50%;
      background: linear-gradient(180deg, rgb(174 155 255 / 10%), transparent 65%);
      content: "";
      filter: blur(1px);
      transform: rotate(-9deg);
    }
    @keyframes float-orb { to { border-radius: 55% 45% 45% 55% / 49% 62% 38% 51%; transform: rotate(22deg) scale(.84) translate3d(-12px, 15px, 0); } }
    .sysbar {
      position: relative;
      z-index: 4;
      display: flex;
      height: 42px;
      align-items: center;
      justify-content: space-between;
      padding: 0 21px;
      border-bottom: 1px solid rgb(255 255 255 / 8%);
      background: rgb(12 13 22 / 33%);
      -webkit-backdrop-filter: blur(18px);
      backdrop-filter: blur(18px);
      font-size: 10px;
    }
    .sysbar-left, .sysbar-right { display: flex; align-items: center; gap: 17px; }
    .sysbar-left strong { font-size: 11px; letter-spacing: .12em; }
    .sysbar button {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 0;
      border: 0;
      background: transparent;
      color: #e8e7ef;
      cursor: pointer;
    }
    .sys-icon { width: 14px; height: 14px; color: #d8d5e5; }
    .sys-time { color: #ecebf2; font-variant-numeric: tabular-nums; }
    .desk-icons { position: absolute; z-index: 1; top: 74px; left: 24px; display: grid; gap: 20px; }
    .desk-app {
      display: grid;
      width: 68px;
      justify-items: center;
      gap: 7px;
      padding: 6px 2px;
      border: 0;
      border-radius: 12px;
      background: transparent;
      color: white;
      cursor: pointer;
      text-shadow: 0 1px 8px #000;
    }
    .desk-app:hover, .desk-app:focus-visible { background: rgb(255 255 255 / 9%); }
    .app-glyph {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border: 1px solid rgb(255 255 255 / 30%);
      border-radius: 12px;
      background: linear-gradient(145deg, rgb(255 255 255 / 32%), rgb(255 255 255 / 9%));
      box-shadow: 0 7px 19px rgb(0 0 0 / 24%), inset 0 1px 0 rgb(255 255 255 / 30%);
      font-size: 18px;
      -webkit-backdrop-filter: blur(12px);
      backdrop-filter: blur(12px);
    }
    .desk-app small { font-size: 9px; }
    .system-window {
      position: absolute;
      z-index: 3;
      top: 17%;
      left: 50%;
      width: min(620px, calc(100% - 170px));
      min-height: 360px;
      overflow: hidden;
      border-radius: 17px;
      background:
        linear-gradient(162deg, rgb(255 255 255 / 20%), transparent 27%),
        radial-gradient(ellipse at var(--light-x, 82%) var(--light-y, 0%), rgb(var(--accent-rgb) / 19%), transparent 53%),
        linear-gradient(320deg, rgb(58 161 187 / 10%), transparent 48%),
        rgb(19 21 33 / 25%);
      border: 1px solid rgb(255 255 255 / 27%);
      box-shadow:
        0 24px 75px rgb(0 0 0 / 33%),
        inset 0 1.5px 0 rgb(255 255 255 / 38%),
        inset 0 -1px 0 rgb(255 255 255 / 13%),
        0 0 38px rgb(var(--accent-rgb) / 8%);
      -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(1.95);
      backdrop-filter: blur(var(--glass-blur)) saturate(1.95);
      transform: translateX(-50%);
      transition: opacity .25s ease, transform .35s var(--ease);
    }
    .system-window::before {
      position: absolute;
      z-index: 0;
      inset: 0;
      border-radius: inherit;
      background:
        linear-gradient(119deg, rgb(255 255 255 / 12%), transparent 14% 55%, rgb(255 255 255 / 4%) 82%, transparent),
        radial-gradient(ellipse at 50% -23%, rgb(255 255 255 / 14%), transparent 59%);
      content: "";
      pointer-events: none;
    }
    .system-window::after {
      position: absolute;
      right: 16%;
      bottom: 0;
      left: 16%;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgb(255 255 255 / 32%), rgb(var(--accent-rgb) / 59%), rgb(255 255 255 / 25%), transparent);
      content: "";
      pointer-events: none;
    }
    .system-window.is-minimized { opacity: 0; pointer-events: none; transform: translate(-50%, 28px) scale(.97); }
    .window-bar {
      position: relative;
      z-index: 1;
      display: flex;
      height: 45px;
      align-items: center;
      justify-content: space-between;
      padding: 0 15px;
      border-bottom: 1px solid rgb(255 255 255 / 13%);
      cursor: grab;
      touch-action: none;
    }
    .window-bar:active { cursor: grabbing; }
    .traffic { display: flex; gap: 6px; }
    .traffic button { width: 10px; height: 10px; padding: 0; border: 0; border-radius: 50%; cursor: pointer; }
    .traffic button:nth-child(1) { background: #ff6158; }
    .traffic button:nth-child(2) { background: #ffbf45; }
    .traffic button:nth-child(3) { background: #35c96f; }
    .window-title { color: #e8e7ef; font-size: 10px; font-weight: 550; letter-spacing: .02em; }
    .window-more { color: #8d8e9b; font-size: 13px; letter-spacing: 3px; }
    .window-content { position: relative; z-index: 1; padding: 27px 30px 25px; }
    .window-kicker { color: #b7aaff; font-size: 9px; letter-spacing: .17em; text-transform: uppercase; }
    .window-content h3 { margin: 10px 0 8px; font-size: 26px; font-weight: 500; letter-spacing: -.055em; }
    .window-content > p { max-width: 410px; margin: 0; color: #aaaab7; font-size: 11px; line-height: 1.7; }
    .window-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 24px; }
    .window-stat { padding: 13px 14px; border: 1px solid rgb(255 255 255 / 8%); border-radius: 11px; background: rgb(255 255 255 / 4%); }
    .window-stat span { display: block; color: #8e8f9c; font-size: 8px; letter-spacing: .12em; text-transform: uppercase; }
    .window-stat strong { display: block; margin-top: 8px; font-size: 15px; font-weight: 520; }
    .window-stat em { color: #a5e0d1; font-size: 9px; font-style: normal; }
    .window-foot { display: flex; align-items: center; justify-content: space-between; margin-top: 20px; }
    .window-foot small { color: #888a98; font-size: 9px; }
    .window-foot button, .mini-button {
      padding: 8px 13px;
      border: 1px solid rgb(var(--accent-rgb) / 45%);
      border-radius: 9px;
      background: rgb(var(--accent-rgb) / 19%);
      color: white;
      font-size: 9px;
      cursor: pointer;
      transition: background .2s ease, transform .2s ease;
    }
    .window-foot button:hover, .mini-button:hover { background: rgb(var(--accent-rgb) / 34%); transform: translateY(-1px); }
    .dock {
      position: absolute;
      z-index: 5;
      bottom: 21px;
      left: 50%;
      display: flex;
      align-items: flex-end;
      gap: 8px;
      padding: 9px 11px;
      border-radius: 19px;
      border: 1px solid rgb(255 255 255 / 17%);
      background: linear-gradient(155deg, rgb(255 255 255 / 15%), transparent 42%), rgb(22 24 35 / 35%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 28%), 0 12px 38px rgb(0 0 0 / 33%), 0 0 25px rgb(var(--accent-rgb) / 8%);
      -webkit-backdrop-filter: blur(26px) saturate(1.9);
      backdrop-filter: blur(26px) saturate(1.9);
      transform: translateX(-50%);
    }
    .dock button {
      position: relative;
      display: grid;
      width: 44px;
      height: 44px;
      place-items: center;
      border: 1px solid rgb(255 255 255 / 15%);
      border-radius: 13px;
      background: linear-gradient(145deg, rgb(255 255 255 / 25%), rgb(255 255 255 / 6%));
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 20%);
      cursor: pointer;
      font-size: 19px;
      transition: transform .2s var(--ease), background .2s ease;
    }
    .dock button:hover, .dock button:focus-visible { background: rgb(var(--accent-rgb) / 35%); transform: translateY(-8px) scale(1.08); }
    .dock button[data-open-launcher] { background: linear-gradient(145deg, rgb(var(--accent-rgb) / 52%), rgb(75 70 123 / 42%)); }
    .dock button::after {
      position: absolute;
      bottom: -5px;
      width: 3px;
      height: 3px;
      border-radius: 50%;
      background: rgb(255 255 255 / 85%);
      content: "";
      opacity: .5;
    }
    .launcher {
      position: absolute;
      z-index: 8;
      top: 50%;
      left: 50%;
      width: min(440px, calc(100% - 32px));
      padding: 23px;
      border-radius: 21px;
      background: linear-gradient(148deg, rgb(255 255 255 / 18%), transparent 39%), rgb(24 26 39 / 62%);
      border: 1px solid rgb(255 255 255 / 21%);
      box-shadow: 0 24px 90px rgb(0 0 0 / 48%), inset 0 1.5px 0 rgb(255 255 255 / 30%);
      -webkit-backdrop-filter: blur(36px) saturate(1.65);
      backdrop-filter: blur(36px) saturate(1.65);
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, -45%) scale(.96);
      transition: opacity .23s ease, transform .3s var(--ease);
    }
    .launcher.is-open { opacity: 1; pointer-events: auto; transform: translate(-50%, -50%) scale(1); }
    .launcher-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 19px; }
    .launcher-head strong { font-size: 12px; font-weight: 550; }
    .launcher-head span { color: #8e8f9c; font-size: 9px; }
    .launcher-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px 8px; }
    .launcher-grid button { display: grid; justify-items: center; gap: 7px; padding: 9px 4px; border: 0; border-radius: 12px; background: transparent; color: #dddce6; cursor: pointer; font-size: 9px; }
    .launcher-grid button:hover { background: rgb(255 255 255 / 8%); }
    .launcher-grid i { display: grid; width: 40px; height: 40px; place-items: center; border: 1px solid rgb(255 255 255 / 21%); border-radius: 13px; background: linear-gradient(145deg, rgb(255 255 255 / 24%), rgb(255 255 255 / 7%)); font-size: 18px; font-style: normal; }
    .control-panel {
      position: absolute;
      z-index: 9;
      top: 52px;
      right: 18px;
      width: min(320px, calc(100% - 28px));
      padding: 18px;
      border-radius: 19px;
      background: linear-gradient(150deg, rgb(255 255 255 / 18%), transparent 39%), rgb(24 26 39 / 64%);
      border: 1px solid rgb(255 255 255 / 20%);
      box-shadow: 0 22px 65px rgb(0 0 0 / 43%), inset 0 1.5px 0 rgb(255 255 255 / 28%);
      -webkit-backdrop-filter: blur(32px) saturate(1.75);
      backdrop-filter: blur(32px) saturate(1.75);
    }
    .control-panel[hidden] { display: none; }
    .control-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 13px; }
    .control-head strong { font-size: 11px; font-weight: 550; }
    .control-head span { color: #92939f; font-size: 9px; }
    .switch-list { display: grid; gap: 8px; }
    .switch-row { display: flex; align-items: center; justify-content: space-between; padding: 10px 11px; border: 1px solid rgb(255 255 255 / 8%); border-radius: 11px; background: rgb(255 255 255 / 4%); }
    .switch-copy { display: grid; gap: 3px; }
    .switch-copy strong { font-size: 10px; font-weight: 520; }
    .switch-copy small { color: #898a98; font-size: 8px; }
    .toggle {
      position: relative;
      width: 37px;
      height: 22px;
      flex: 0 0 auto;
      padding: 0;
      border: 1px solid rgb(255 255 255 / 18%);
      border-radius: 99px;
      background: rgb(255 255 255 / 12%);
      cursor: pointer;
      transition: background .2s ease, border-color .2s ease;
    }
    .toggle::after {
      position: absolute;
      top: 2px;
      left: 2px;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: linear-gradient(145deg, #fff, #bab9c7);
      box-shadow: 0 1px 5px rgb(0 0 0 / 40%);
      content: "";
      transition: transform .22s var(--ease);
    }
    .toggle[aria-checked="true"] { border-color: rgb(142 221 195 / 55%); background: #45b995; }
    .toggle[aria-checked="true"]::after { transform: translateX(15px); }
    .control-range { margin-top: 14px; }
    .range-title { display: flex; justify-content: space-between; margin-bottom: 8px; color: #d6d5de; font-size: 9px; }
    .range-title output { color: #9b9ba8; font-variant-numeric: tabular-nums; }
    input[type="range"] { width: 100%; height: 4px; margin: 0; border-radius: 99px; appearance: none; background: linear-gradient(90deg, var(--accent), rgb(255 255 255 / 22%)); cursor: pointer; }
    input[type="range"]::-webkit-slider-thumb { width: 14px; height: 14px; border: 1px solid rgb(255 255 255 / 65%); border-radius: 50%; appearance: none; background: #f5f3ff; box-shadow: 0 1px 8px rgb(0 0 0 / 40%); }
    input[type="range"]::-moz-range-thumb { width: 12px; height: 12px; border: 1px solid rgb(255 255 255 / 65%); border-radius: 50%; background: #f5f3ff; box-shadow: 0 1px 8px rgb(0 0 0 / 40%); }
    .control-divider { height: 1px; margin: 14px 0; background: rgb(255 255 255 / 9%); }
    .swatch-row { display: flex; gap: 9px; margin-top: 10px; }
    .swatch { width: 19px; height: 19px; padding: 0; border: 1px solid rgb(255 255 255 / 28%); border-radius: 50%; cursor: pointer; transition: transform .18s ease, outline .18s ease; }
    .swatch:hover { transform: scale(1.15); }
    .swatch[aria-pressed="true"] { outline: 1px solid white; outline-offset: 3px; }
    .toast {
      position: absolute;
      z-index: 6;
      top: 57px;
      left: 50%;
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      border: 1px solid rgb(255 255 255 / 16%);
      border-radius: 13px;
      background: rgb(24 26 37 / 70%);
      color: #f4f3fa;
      font-size: 9px;
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, -8px);
      transition: opacity .22s ease, transform .22s ease;
      -webkit-backdrop-filter: blur(18px);
      backdrop-filter: blur(18px);
    }
    .toast.is-visible { opacity: 1; transform: translate(-50%, 0); }
    .toast[hidden] { display: none; }

    /* Component study */
    .components-section { padding-bottom: 155px; }
    .component-grid { display: grid; grid-template-columns: 1.12fr .88fr; gap: 17px; }
    .component-card {
      position: relative;
      min-height: 280px;
      overflow: hidden;
      padding: 25px;
      border-radius: 20px;
      background:
        radial-gradient(ellipse at 82% 17%, rgb(var(--accent-rgb) / 17%), transparent 49%),
        linear-gradient(150deg, rgb(255 255 255 / 10%), rgb(255 255 255 / 3%)),
        rgb(19 21 33 / 25%);
      border: 1px solid rgb(255 255 255 / 16%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 21%), 0 17px 42px rgb(0 0 0 / 15%);
      -webkit-backdrop-filter: blur(16px) saturate(1.7);
      backdrop-filter: blur(16px) saturate(1.7);
      transition: border-color .38s ease, box-shadow .52s ease, transform .55s var(--ease);
    }
    .component-card:hover { border-color: rgb(255 255 255 / 27%); box-shadow: inset 0 1px 0 rgb(255 255 255 / 30%), 0 20px 55px rgb(0 0 0 / 20%), 0 0 32px rgb(var(--accent-rgb) / 8%); }
    .component-card:hover { transform: translateY(-4px) scale(1.004); }
    .component-card::before {
      position: absolute;
      z-index: 0;
      inset: 0;
      border-radius: inherit;
      background: radial-gradient(ellipse at var(--light-x, 80%) var(--light-y, 0%), rgb(255 255 255 / 12%), transparent 57%);
      content: "";
      opacity: 0;
      pointer-events: none;
      transition: opacity .25s ease;
    }
    .component-card:hover::before { opacity: 1; }
    .component-card::after {
      position: absolute;
      right: -80px;
      bottom: -160px;
      width: 290px;
      height: 290px;
      border: 1px solid rgb(255 255 255 / 8%);
      border-radius: 50%;
      box-shadow: 0 0 0 25px rgb(255 255 255 / 2%), 0 0 0 54px rgb(255 255 255 / 2%);
      content: "";
      pointer-events: none;
    }
    .component-card.wide { grid-column: 1 / -1; min-height: 250px; }
    .card-label { position: relative; z-index: 1; color: #9a9ba8; font-size: 9px; letter-spacing: .16em; text-transform: uppercase; }
    .component-card h3 { position: relative; z-index: 1; margin: 11px 0 0; font-size: 21px; font-weight: 500; letter-spacing: -.04em; }
    .component-card > p { position: relative; z-index: 1; max-width: 320px; margin: 8px 0 0; color: #9899a6; font-size: 10px; line-height: 1.7; }
    .demo-actions { position: relative; z-index: 1; display: flex; flex-wrap: wrap; gap: 10px; margin-top: 26px; }
    .demo-button {
      position: relative;
      overflow: hidden;
      padding: 11px 17px;
      border: 1px solid rgb(255 255 255 / 27%);
      border-radius: 12px;
      background:
        linear-gradient(145deg, rgb(255 255 255 / 28%), rgb(255 255 255 / 5%)),
        rgb(23 24 34 / 23%);
      box-shadow: inset 0 1.2px 0 rgb(255 255 255 / 34%), inset 0 -1px 0 rgb(255 255 255 / 8%), 0 8px 24px rgb(0 0 0 / 18%);
      color: white;
      font-size: 10px;
      cursor: pointer;
      -webkit-backdrop-filter: blur(16px) saturate(1.5);
      backdrop-filter: blur(16px) saturate(1.5);
      transition: transform .2s var(--ease), border-color .2s ease, background .2s ease;
    }
    .demo-button::before { position: absolute; top: -50%; left: -30%; width: 60%; height: 180%; background: linear-gradient(90deg, transparent, rgb(255 255 255 / 16%), transparent); content: ""; transform: rotate(28deg); transition: left .5s ease; }
    .demo-button:hover { border-color: rgb(255 255 255 / 36%); background-color: rgb(var(--accent-rgb) / 17%); transform: translateY(-2px); }
    .demo-button:hover::before { left: 110%; }
    .demo-button.primary { border-color: rgb(var(--accent-rgb) / 56%); background: linear-gradient(145deg, rgb(var(--accent-rgb) / 38%), rgb(93 83 145 / 24%)); }
    .demo-button[aria-pressed="true"] { box-shadow: inset 0 0 0 1px rgb(255 255 255 / 24%), 0 0 24px rgb(var(--accent-rgb) / 21%); }
    .demo-puck {
      position: absolute;
      right: 37px;
      bottom: 29px;
      display: grid;
      width: 76px;
      height: 76px;
      place-items: center;
      border: 1px solid rgb(255 255 255 / 34%);
      border-radius: 27px;
      background: linear-gradient(145deg, rgb(255 255 255 / 28%), rgb(var(--accent-rgb) / 18%) 45%, rgb(12 15 26 / 72%));
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 36%), 0 15px 35px rgb(0 0 0 / 28%);
      font-size: 23px;
      -webkit-backdrop-filter: blur(16px);
      backdrop-filter: blur(16px);
      transform: rotate(9deg);
      transition: transform .35s var(--ease);
    }
    .component-card:hover .demo-puck { transform: rotate(-7deg) translateY(-5px); }
    .segmented {
      position: relative;
      z-index: 1;
      display: inline-flex;
      gap: 3px;
      margin-top: 26px;
      padding: 4px;
      border: 1px solid rgb(255 255 255 / 11%);
      border-radius: 12px;
      background: rgb(0 0 0 / 20%);
      box-shadow: inset 0 1px 3px rgb(0 0 0 / 20%);
    }
    .segmented button { min-width: 74px; padding: 8px 12px; border: 0; border-radius: 8px; background: transparent; color: #a6a6b2; cursor: pointer; font-size: 9px; transition: color .2s ease, background .2s ease; }
    .segmented button[aria-pressed="true"] { background: linear-gradient(145deg, rgb(255 255 255 / 17%), rgb(255 255 255 / 7%)); box-shadow: inset 0 1px 0 rgb(255 255 255 / 19%), 0 2px 6px rgb(0 0 0 / 18%); color: white; }
    .segmented button[aria-pressed="true"] { animation: material-select .36s var(--ease); }
    .wide-inner { position: relative; z-index: 1; display: flex; align-items: center; justify-content: space-between; gap: 30px; }
    .wide-inner > div:first-child { max-width: 370px; }
    .material-action-state { display: block; min-height: 14px; margin-top: 12px; color: #b6addf; font-size: 9px; letter-spacing: .04em; }
    .specimen-rail { position: relative; display: flex; align-items: center; gap: 11px; padding: 11px; border: 1px solid rgb(255 255 255 / 15%); border-radius: 18px; background: rgb(11 12 20 / 44%); box-shadow: inset 0 1px 0 rgb(255 255 255 / 16%); -webkit-backdrop-filter: blur(18px) saturate(1.5); backdrop-filter: blur(18px) saturate(1.5); }
    .specimen-rail button { display: grid; width: 48px; height: 48px; place-items: center; border: 1px solid rgb(255 255 255 / 13%); border-radius: 13px; background: linear-gradient(145deg, rgb(255 255 255 / 15%), rgb(255 255 255 / 4%)); color: #dedce8; cursor: pointer; font-size: 17px; transition: transform .2s var(--ease), background .2s ease; }
    .specimen-rail button:hover, .specimen-rail button[aria-pressed="true"] { background: rgb(var(--accent-rgb) / 30%); transform: translateY(-3px); }
    .specimen-rail button[aria-pressed="true"] { animation: material-select .36s var(--ease); box-shadow: 0 0 20px rgb(var(--accent-rgb) / 26%); }
    .specimen-rail button:last-child { background: linear-gradient(145deg, rgb(var(--accent-rgb) / 44%), rgb(93 83 145 / 26%)); }
    .component-card.wide.is-saved .specimen-rail { border-color: rgb(var(--accent-rgb) / 46%); box-shadow: inset 0 1px 0 rgb(255 255 255 / 18%), 0 0 30px rgb(var(--accent-rgb) / 16%); }
    .component-card.wide.sound-active .specimen-rail { animation: resonance-glow 1.4s ease-in-out infinite; }

    /* A live optical bench for the GPU refraction material */
    .studio-section { padding-top: 118px; }
    .studio-board {
      display: grid;
      grid-template-columns: 1fr .9fr;
      min-height: 390px;
      overflow: hidden;
      border: 1px solid rgb(255 255 255 / 15%);
      border-radius: 23px;
      background: linear-gradient(140deg, rgb(255 255 255 / 9%), transparent 36%), rgb(15 17 28 / 39%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 20%), 0 28px 80px rgb(0 0 0 / 22%);
    }
    .studio-visual {
      position: relative;
      display: grid;
      min-height: 390px;
      overflow: hidden;
      place-items: center;
      isolation: isolate;
      background:
        radial-gradient(ellipse at 48% 49%, rgb(127 108 245 / 28%), transparent 30%),
        radial-gradient(ellipse at 81% 75%, rgb(47 215 210 / 21%), transparent 40%),
        radial-gradient(ellipse at 22% 78%, rgb(230 110 190 / 16%), transparent 33%),
        linear-gradient(145deg, #121523, #10111c);
    }
    .studio-visual::before {
      position: absolute;
      z-index: -1;
      inset: -35%;
      background-image: linear-gradient(rgb(255 255 255 / 5%) 1px, transparent 1px), linear-gradient(90deg, rgb(255 255 255 / 5%) 1px, transparent 1px);
      background-size: 39px 39px;
      content: "";
      mask-image: radial-gradient(ellipse, black, transparent 76%);
      transform: perspective(420px) rotateX(58deg) rotateZ(-14deg) scale(1.35);
      animation: grid-float 20s linear infinite;
    }
    .studio-lens {
      position: relative;
      display: grid;
      width: clamp(180px, 23vw, 270px);
      aspect-ratio: 1;
      place-items: center;
      overflow: hidden;
      border: 1px solid rgb(255 255 255 / 49%);
      border-radius: 50%;
      background:
        radial-gradient(ellipse at 31% 21%, rgb(255 255 255 / 69%), transparent 8%),
        radial-gradient(ellipse at 37% 33%, rgb(224 210 255 / 29%), transparent 28%),
        radial-gradient(ellipse at 68% 72%, rgb(60 228 219 / 26%), transparent 52%),
        linear-gradient(142deg, rgb(255 255 255 / 13%), rgb(113 100 243 / 11%) 48%, rgb(12 17 30 / 20%));
      box-shadow: inset -15px -24px 45px rgb(3 5 18 / 54%), inset 10px 12px 35px rgb(255 255 255 / 18%), 0 0 80px rgb(var(--accent-rgb) / 24%), 0 25px 55px rgb(0 0 0 / 31%);
      animation: prism-turn 28s ease-in-out infinite alternate;
      -webkit-backdrop-filter: blur(1px) saturate(1.8);
      backdrop-filter: blur(1px) saturate(1.8);
      scale: var(--studio-scale, 1);
      filter: var(--studio-filter, saturate(1.1));
      transition: scale .7s var(--ease), filter .7s ease, box-shadow .7s ease;
      box-shadow: inset -15px -24px 45px rgb(3 5 18 / 54%), inset 10px 12px 35px rgb(255 255 255 / 18%), 0 0 var(--studio-glow, 80px) rgb(var(--accent-rgb) / var(--studio-gloss, 24%)), 0 25px 55px rgb(0 0 0 / 31%);
      animation-duration: var(--studio-cycle, 28s);
    }
    .studio-lens::before {
      position: absolute;
      inset: 5%;
      border: 1px solid rgb(255 255 255 / 31%);
      border-radius: inherit;
      box-shadow: inset 0 0 19px rgb(255 255 255 / 13%);
      opacity: var(--studio-gloss, 1);
      content: "";
    }
    .studio-lens::after {
      width: 15%;
      aspect-ratio: 1;
      border: 1px solid rgb(255 255 255 / 69%);
      border-radius: 50%;
      background: radial-gradient(circle at 34% 26%, white, rgb(255 255 255 / 14%) 45%, transparent 75%);
      box-shadow: 0 0 30px rgb(255 255 255 / 53%);
      opacity: var(--studio-gloss, 1);
      content: "";
    }
    .studio-rail {
      position: absolute;
      top: 19px;
      left: 20px;
      display: flex;
      align-items: center;
      gap: 8px;
      color: #b6b4c5;
      font-size: 8px;
      letter-spacing: .14em;
      text-transform: uppercase;
    }
    .studio-rail i { width: 5px; height: 5px; border-radius: 50%; background: #79e7d8; box-shadow: 0 0 10px #79e7d8; animation: signal-pulse 1.8s ease-in-out infinite; }
    .studio-coordinates { position: absolute; right: 20px; bottom: 17px; color: #7f8293; font-size: 8px; font-variant-numeric: tabular-nums; letter-spacing: .12em; }
    .studio-controls { display: flex; flex-direction: column; justify-content: center; padding: 31px 33px; border-left: 1px solid rgb(255 255 255 / 12%); background: linear-gradient(145deg, rgb(255 255 255 / 9%), transparent 48%), rgb(17 19 30 / 30%); }
    .studio-controls h3 { margin: 0; font-size: 24px; font-weight: 480; letter-spacing: -.055em; }
    .studio-controls > p { margin: 8px 0 23px; color: #9a9ba8; font-size: 10px; line-height: 1.7; }
    .optic-control { margin-top: 14px; }
    .optic-label { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 9px; color: #d7d6df; font-size: 9px; }
    .optic-label span:last-child { color: #a8a2c3; font-variant-numeric: tabular-nums; }
    .studio-controls input[type="range"] { width: 100%; height: 18px; margin: 0; appearance: none; background: transparent; cursor: pointer; }
    .studio-controls input[type="range"]::-webkit-slider-runnable-track { height: 4px; border-radius: 99px; background: linear-gradient(90deg, rgb(var(--accent-rgb) / 90%) var(--range-progress, 50%), rgb(255 255 255 / 15%) var(--range-progress, 50%)); box-shadow: inset 0 1px 2px rgb(0 0 0 / 35%); }
    .studio-controls input[type="range"]::-webkit-slider-thumb { width: 14px; height: 14px; margin-top: -5px; appearance: none; border: 1px solid rgb(255 255 255 / 78%); border-radius: 50%; background: radial-gradient(circle at 34% 30%, white, #d9d2ff 45%, #9383d5); box-shadow: 0 0 12px rgb(var(--accent-rgb) / 42%), 0 2px 6px rgb(0 0 0 / 42%); }
    .studio-controls input[type="range"]::-moz-range-track { height: 4px; border-radius: 99px; background: rgb(255 255 255 / 15%); box-shadow: inset 0 1px 2px rgb(0 0 0 / 35%); }
    .studio-controls input[type="range"]::-moz-range-progress { height: 4px; border-radius: 99px; background: rgb(var(--accent-rgb) / 90%); }
    .studio-controls input[type="range"]::-moz-range-thumb { width: 12px; height: 12px; border: 1px solid rgb(255 255 255 / 78%); border-radius: 50%; background: radial-gradient(circle at 34% 30%, white, #d9d2ff 45%, #9383d5); box-shadow: 0 0 12px rgb(var(--accent-rgb) / 42%), 0 2px 6px rgb(0 0 0 / 42%); }
    .studio-readout { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-top: 22px; padding-top: 14px; border-top: 1px solid rgb(255 255 255 / 10%); color: #868896; font-size: 8px; letter-spacing: .09em; }
    .studio-readout strong { color: #dcd9f1; font-size: 9px; font-weight: 500; }
    @keyframes prism-turn { 0% { transform: rotate(-8deg) scale(.96); border-radius: 48% 52% 43% 57% / 52% 44% 56% 48%; } 55% { border-radius: 53% 47% 54% 46% / 42% 59% 41% 58%; } 100% { transform: rotate(12deg) scale(1.03); border-radius: 46% 54% 50% 50% / 57% 43% 57% 43%; } }
    @keyframes grid-float { to { background-position: 39px 39px; } }
    @keyframes signal-pulse { 50% { opacity: .35; box-shadow: 0 0 3px #79e7d8; } }
    @keyframes material-select { 0% { scale: .88; } 70% { scale: 1.12; } 100% { scale: 1; } }
    @keyframes droplet-dance {
      0%, 100% { border-radius: 48% 52% 55% 45% / 39% 42% 58% 61%; transform: rotate(-7deg) translateY(0); }
      50% { border-radius: 53% 47% 43% 57% / 54% 61% 39% 46%; transform: rotate(9deg) translateY(-13px); }
    }

    .showpiece-section { padding-top: 112px; }
    .showpiece-board {
      display: grid;
      grid-template-columns: 1.1fr .9fr;
      min-height: 430px;
      overflow: hidden;
      border: 1px solid rgb(255 255 255 / 16%);
      border-radius: 24px;
      background: linear-gradient(145deg, rgb(255 255 255 / 7%), transparent 36%), rgb(14 16 26 / 40%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 20%), 0 30px 90px rgb(0 0 0 / 24%);
    }
    .showpiece-stage {
      position: relative;
      display: grid;
      min-height: 430px;
      overflow: hidden;
      place-items: center;
      isolation: isolate;
      background: radial-gradient(ellipse at 50% 54%, rgb(135 116 255 / 23%), transparent 34%), radial-gradient(ellipse at 68% 80%, rgb(45 223 218 / 19%), transparent 45%), radial-gradient(ellipse at 24% 20%, rgb(246 113 200 / 14%), transparent 43%), linear-gradient(145deg, #121523, #0d111b);
      transition: background .8s ease;
    }
    .showpiece-stage::before {
      position: absolute;
      z-index: -1;
      inset: -35%;
      background-image: linear-gradient(rgb(255 255 255 / 5%) 1px, transparent 1px), linear-gradient(90deg, rgb(255 255 255 / 5%) 1px, transparent 1px);
      background-size: 43px 43px;
      content: "";
      mask-image: radial-gradient(ellipse, black, transparent 74%);
      transform: perspective(440px) rotateX(59deg) rotateZ(-12deg) scale(1.3);
      animation: grid-float 17s linear infinite reverse;
    }
    .showpiece-orbit { position: absolute; width: min(74%, 430px); aspect-ratio: 1; border: 1px solid rgb(255 255 255 / 10%); border-radius: 50%; pointer-events: none; }
    .orbit-one { transform: rotateX(66deg) rotateZ(-24deg); box-shadow: 0 0 0 32px rgb(255 255 255 / 1.4%), 0 0 45px rgb(var(--accent-rgb) / 8%); animation: orbit-drift 16s ease-in-out infinite alternate; }
    .orbit-two { width: min(60%, 340px); transform: rotateY(68deg) rotateZ(25deg); border-color: rgb(132 226 240 / 13%); animation: orbit-drift 21s ease-in-out infinite alternate-reverse; }
    .showpiece-drop {
      position: relative;
      z-index: 1;
      display: grid;
      width: clamp(180px, 24vw, 290px);
      aspect-ratio: .88;
      place-items: center;
      overflow: hidden;
      border: 1px solid rgb(255 255 255 / 57%);
      border-radius: 48% 52% 55% 45% / 39% 42% 58% 61%;
      background: radial-gradient(ellipse at 32% 19%, rgb(255 255 255 / 84%), transparent 8%), radial-gradient(ellipse at 38% 30%, rgb(226 218 255 / 37%), transparent 25%), radial-gradient(ellipse at 69% 73%, rgb(69 235 223 / 35%), transparent 47%), radial-gradient(ellipse at 20% 75%, rgb(241 106 198 / 25%), transparent 46%), linear-gradient(145deg, rgb(255 255 255 / 17%), rgb(98 95 226 / 11%) 47%, rgb(5 16 29 / 30%));
      box-shadow: inset -22px -32px 55px rgb(1 5 19 / 58%), inset 12px 14px 35px rgb(255 255 255 / 23%), 0 0 80px rgb(117 106 255 / 29%), 0 28px 75px rgb(0 0 0 / 34%);
      animation: droplet-dance 7.5s ease-in-out infinite;
      translate: var(--showpiece-x, 0px) var(--showpiece-y, 0px);
      -webkit-backdrop-filter: blur(1px) saturate(1.8);
      backdrop-filter: blur(1px) saturate(1.8);
      transition: filter .6s ease, box-shadow .6s ease, translate .35s var(--ease);
    }
    .drop-glint { position: absolute; top: 14%; left: 21%; width: 18%; aspect-ratio: 1; border-radius: 50%; background: radial-gradient(circle at 35% 30%, white, rgb(255 255 255 / 24%) 42%, transparent 76%); filter: blur(1px); box-shadow: 0 0 34px rgb(255 255 255 / 32%); animation: glint-drift 5s ease-in-out infinite alternate; }
    .drop-core { width: 22%; aspect-ratio: 1; border: 1px solid rgb(255 255 255 / 55%); border-radius: 50%; background: radial-gradient(circle at 34% 26%, white, rgb(255 255 255 / 23%) 30%, rgb(75 203 226 / 23%) 58%, transparent 76%); box-shadow: 0 0 30px rgb(255 255 255 / 30%), inset 0 0 20px rgb(255 255 255 / 25%); animation: core-float 4s ease-in-out infinite alternate; }
    .showpiece-coordinate { position: absolute; right: 20px; bottom: 17px; color: #9a9bac; font-size: 8px; letter-spacing: .13em; }
    .showpiece-controls { display: flex; flex-direction: column; justify-content: center; padding: 36px; border-left: 1px solid rgb(255 255 255 / 12%); background: linear-gradient(145deg, rgb(255 255 255 / 7%), transparent 48%), rgb(17 19 30 / 30%); }
    .showpiece-controls h3 { margin: 11px 0 0; font-size: 29px; font-weight: 480; letter-spacing: -.055em; }
    .showpiece-controls > p { max-width: 350px; margin: 9px 0 23px; color: #9a9ba8; font-size: 10px; line-height: 1.8; }
    .showpiece-modes { display: flex; flex-wrap: wrap; gap: 8px; }
    .showpiece-modes button { display: inline-flex; min-width: 86px; align-items: center; justify-content: center; gap: 7px; padding: 10px 12px; border: 1px solid rgb(255 255 255 / 12%); border-radius: 12px; background: rgb(255 255 255 / 4%); color: #a7a6b3; cursor: pointer; font-size: 9px; transition: color .35s ease, border-color .45s ease, background .45s ease, transform .55s var(--ease), box-shadow .45s ease; }
    .showpiece-modes i { width: 6px; height: 6px; border-radius: 50%; background: currentColor; box-shadow: 0 0 10px currentColor; }
    .showpiece-modes button:hover { transform: translateY(-3px); color: white; }
    .showpiece-modes button[aria-pressed="true"] { border-color: rgb(var(--accent-rgb) / 58%); background: linear-gradient(145deg, rgb(var(--accent-rgb) / 28%), rgb(255 255 255 / 6%)); box-shadow: inset 0 1px 0 rgb(255 255 255 / 19%), 0 0 24px rgb(var(--accent-rgb) / 16%); color: white; animation: material-select .36s var(--ease); }
    .showpiece-readout { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-top: 28px; padding-top: 14px; border-top: 1px solid rgb(255 255 255 / 10%); color: #828491; font-size: 8px; letter-spacing: .1em; }
    .showpiece-readout strong { color: #e0dcf3; font-size: 9px; font-weight: 500; letter-spacing: .03em; }
    .showpiece-stage[data-mode="calm"] { background-color: #111a29; filter: saturate(.8); }
    .showpiece-stage[data-mode="calm"] .showpiece-drop { animation-duration: 14s; }
    .showpiece-stage[data-mode="prism"] .showpiece-drop { filter: saturate(1.42) hue-rotate(-6deg); }
    .showpiece-stage[data-mode="ripple"] .showpiece-drop { animation-duration: 3.5s; animation-timing-function: ease-in-out; box-shadow: inset -22px -32px 55px rgb(1 5 19 / 53%), inset 12px 14px 35px rgb(255 255 255 / 25%), 0 0 104px rgb(57 224 220 / 35%), 0 28px 75px rgb(0 0 0 / 34%); }
    @keyframes glint-drift { to { transform: translate3d(20px, 17px, 0) scale(.72); } }
    @keyframes core-float { to { transform: translate3d(8px, -10px, 0) scale(1.08); } }
    @keyframes resonance-glow { 50% { box-shadow: inset 0 1px 0 rgb(255 255 255 / 26%), 0 0 35px rgb(var(--accent-rgb) / 38%); } }

    /* Refractive experiment */
    .experiment-section { padding-top: 127px; }
    .experiment-panel {
      position: relative;
      min-height: 440px;
      overflow: hidden;
      border: 1px solid rgb(255 255 255 / 12%);
      border-radius: 23px;
      background:
        radial-gradient(ellipse at 15% 70%, rgb(42 152 184 / 25%), transparent 37%),
        radial-gradient(ellipse at 78% 30%, rgb(132 98 220 / 27%), transparent 39%),
        linear-gradient(145deg, #10121e, #141320 55%, #111724);
      isolation: isolate;
    }
    .experiment-panel::before {
      position: absolute;
      z-index: -1;
      inset: 0;
      background-image: linear-gradient(rgb(255 255 255 / 3%) 1px, transparent 1px), linear-gradient(90deg, rgb(255 255 255 / 3%) 1px, transparent 1px);
      background-size: 46px 46px;
      content: "";
      mask-image: linear-gradient(90deg, transparent, black 35%, black 70%, transparent);
    }
    .experiment-copy { position: absolute; top: 32px; left: 34px; z-index: 2; }
    .experiment-copy h3 { margin: 12px 0 0; font-size: 17px; font-weight: 500; letter-spacing: -.03em; }
    .experiment-copy p { max-width: 275px; margin: 8px 0 0; color: #9d9eaa; font-size: 10px; line-height: 1.7; }
    .experiment-note { position: absolute; right: 28px; bottom: 28px; color: #8c8d99; font-size: 9px; letter-spacing: .1em; }
    .orb {
      position: absolute;
      top: 52%;
      left: 61%;
      z-index: 1;
      display: grid;
      width: 152px;
      height: 152px;
      place-items: center;
      border: 1px solid rgb(255 255 255 / 52%);
      border-radius: 50%;
      background:
        radial-gradient(circle at 31% 25%, rgb(255 255 255 / 93%) 0 2%, rgb(255 255 255 / 30%) 4%, transparent 14%),
        radial-gradient(circle at 37% 33%, rgb(211 201 255 / 68%), transparent 28%),
        radial-gradient(circle at 66% 70%, rgb(60 219 209 / 34%), transparent 54%),
        linear-gradient(145deg, rgb(255 255 255 / 33%), rgb(var(--accent-rgb) / 22%) 43%, rgb(16 19 32 / 64%));
      box-shadow: inset -11px -15px 35px rgb(0 0 0 / 38%), inset 8px 7px 23px rgb(255 255 255 / 26%), 0 0 45px rgb(var(--accent-rgb) / 24%), 0 25px 55px rgb(0 0 0 / 37%);
      cursor: grab;
      -webkit-backdrop-filter: blur(7px) saturate(1.8);
      backdrop-filter: blur(7px) saturate(1.8);
      touch-action: none;
      user-select: none;
      transform: translate(-50%, -50%);
      animation: orb-breathe 6s ease-in-out infinite;
      transition: box-shadow .25s ease, scale .25s ease;
    }
    .orb::before { position: absolute; inset: 8px 10px 12px 8px; border: 1px solid rgb(255 255 255 / 20%); border-radius: 50%; content: ""; transform: rotate(-25deg) scaleY(.91); }
    .orb::after { width: 25px; height: 25px; border: 1px solid rgb(255 255 255 / 62%); border-radius: 50%; background: radial-gradient(circle at 35% 30%, white, rgb(255 255 255 / 24%) 35%, transparent 70%); box-shadow: 0 0 18px rgb(255 255 255 / 20%); content: ""; }
    .orb:active { cursor: grabbing; scale: 1.06; box-shadow: inset -11px -15px 35px rgb(0 0 0 / 30%), inset 8px 7px 23px rgb(255 255 255 / 30%), 0 0 70px rgb(var(--accent-rgb) / 42%), 0 25px 55px rgb(0 0 0 / 37%); }
    .orb:active { animation-play-state: paused; }
    .orb:focus-visible { outline: 2px solid white; outline-offset: 7px; }
    @keyframes orb-breathe { 0%, 100% { scale: 1; filter: saturate(1); } 50% { scale: 1.045; filter: saturate(1.25) brightness(1.08); } }
    .liquid-lens {
      -webkit-backdrop-filter: var(--liquid-filter, none) blur(var(--glass-blur, 16px)) saturate(1.9) !important;
      backdrop-filter: var(--liquid-filter, none) blur(var(--glass-blur, 16px)) saturate(1.9) !important;
      transition: border-color .45s ease, box-shadow .6s ease, transform .55s var(--ease), -webkit-backdrop-filter .45s ease, backdrop-filter .45s ease;
    }
    .liquid-lens-disabled { --liquid-filter: blur(0px) !important; }
    .liquid-lens:hover { border-color: rgb(255 255 255 / 37%); }
    button.liquid-lens:hover { transform: translateY(-2px) scale(1.025); }
    button.liquid-lens:active { scale: .94; filter: brightness(1.16); transition-duration: .14s; }

    .footer { padding: 32px 0 42px; }
    .footer-inner { display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .footer-brand { color: #d7d5e0; font-size: 10px; font-weight: 650; letter-spacing: .18em; }
    .footer-note { max-width: 670px; color: #777985; font-size: 9px; line-height: 1.75; text-align: right; }
    .status-dot { display: inline-block; width: 5px; height: 5px; margin-right: 6px; border-radius: 50%; background: #69d6b3; box-shadow: 0 0 8px #69d6b3; vertical-align: 1px; }
    .toast[hidden], [hidden] { display: none !important; }
    .no-glass .glass, .no-glass .system-window, .no-glass .dock, .no-glass .launcher, .no-glass .control-panel, .no-glass .specimen-rail, .no-glass .demo-button { -webkit-backdrop-filter: none; backdrop-filter: none; background-color: rgb(25 27 38 / 94%); }
    .no-glass .system-window { background-color: rgb(25 27 38 / 96%); }
    .no-glass .glass { box-shadow: 0 15px 32px rgb(0 0 0 / 22%); }
    .no-glass .liquid-lens { -webkit-backdrop-filter: none !important; backdrop-filter: none !important; }

    @media (max-width: 800px) {
      .wrap, .topbar { width: calc(100% - 44px); }
      .hero { min-height: 760px; height: 100svh; max-height: 940px; }
      .hero h1 { font-size: clamp(76px, 17vw, 130px); }
      .hero-copy { padding-top: 25px; }
      .hero-subline { max-width: 520px; }
      .hero-caption { right: 22px; bottom: 32px; }
      .scroll-cue { left: 22px; bottom: 32px; }
      .section { padding: 105px 0; }
      .desktop-frame { min-height: 620px; }
      .system-window { top: 20%; width: min(560px, calc(100% - 120px)); }
      .component-grid { grid-template-columns: 1fr 1fr; }
      .component-card { min-height: 290px; }
      .studio-board { grid-template-columns: .95fr 1.05fr; }
      .studio-controls { padding: 27px 24px; }
      .showpiece-board { grid-template-columns: .95fr 1.05fr; }
      .showpiece-controls { padding: 27px 24px; }
    }
    @media (max-width: 560px) {
      .wrap, .topbar { width: calc(100% - 36px); }
      .topbar { top: 13px; height: 48px; padding: 0 13px; }
      .nav-links { gap: 15px; font-size: 9px; }
      .nav-index { display: none; }
      .brand { font-size: 10px; }
      .hero { min-height: 730px; max-height: 850px; }
      .hero h1 { font-size: clamp(76px, 21vw, 112px); }
      .hero-copy .eyebrow { margin-bottom: 22px; }
      .hero-copy { padding-top: 5px; }
      .hero-subline { max-width: 330px; align-items: flex-start; flex-direction: column; gap: 14px; margin-top: 28px; }
      .hero-subline p { max-width: 280px; font-size: 12px; }
      .hero-edition { text-align: left; }
      .hero-readout { top: auto; right: 12px; bottom: 64px; width: 145px; padding: 11px 12px; }
      .hero-readout > small { font-size: 7px; }
      .mote-a { top: 17%; right: 17%; width: 30px; height: 30px; }
      .mote-b { right: 12%; bottom: 37%; }
      .hero-caption { right: 17px; bottom: 27px; font-size: 8px; }
      .scroll-cue { left: 17px; bottom: 27px; font-size: 8px; }
      .hero::before { top: 21%; right: -22%; width: 95vw; height: 95vw; }
      .hero::after { top: auto; right: -40%; bottom: -5%; width: 150vw; height: 150vw; }
      .section { padding: 85px 0; }
      .section-head { align-items: flex-start; flex-direction: column; gap: 17px; margin-bottom: 34px; }
      .section-head h2 { font-size: clamp(44px, 13vw, 62px); }
      .section-head p { max-width: 310px; }
      .desktop-section { padding-top: 82px; }
      .desktop-frame { min-height: 660px; border-radius: 18px; }
      .sysbar { height: 39px; padding-inline: 12px; }
      .sysbar-left, .sysbar-right { gap: 9px; }
      .sysbar-left strong { font-size: 9px; }
      .sysbar-left button { display: none; }
      .sysbar-right { gap: 10px; }
      .sysbar-right > span:nth-child(2) { display: none; }
      .sysbar button { font-size: 9px; }
      .desk-icons { top: 66px; left: 11px; gap: 11px; }
      .desk-app { width: 58px; }
      .app-glyph { width: 33px; height: 33px; border-radius: 10px; font-size: 15px; }
      .desk-app small { font-size: 8px; }
      .system-window { top: 20%; left: 52%; width: calc(100% - 88px); min-height: 354px; }
      .window-content { padding: 23px 18px 19px; }
      .window-content h3 { font-size: 22px; }
      .window-content > p { font-size: 10px; }
      .window-stats { gap: 6px; margin-top: 20px; }
      .window-stat { padding: 11px 8px; }
      .window-stat strong { font-size: 12px; }
      .window-stat span { font-size: 7px; }
      .window-foot { align-items: flex-start; flex-direction: column; gap: 10px; }
      .dock { bottom: 14px; gap: 6px; padding: 7px; border-radius: 15px; }
      .dock button { width: 39px; height: 39px; border-radius: 11px; font-size: 17px; }
      .control-panel { top: 48px; right: 8px; width: min(300px, calc(100% - 16px)); padding: 14px; }
      .launcher { padding: 18px; }
      .launcher-grid { gap: 10px 4px; }
      .component-grid { grid-template-columns: 1fr; }
      .component-card, .component-card.wide { min-height: 250px; grid-column: auto; padding: 21px; }
      .component-card:nth-child(2) { min-height: 250px; }
      .demo-puck { right: 25px; bottom: 24px; width: 63px; height: 63px; }
      .wide-inner { align-items: flex-start; flex-direction: column; gap: 20px; }
      .specimen-rail { gap: 7px; padding: 8px; }
      .specimen-rail button { width: 42px; height: 42px; }
      .studio-board { grid-template-columns: 1fr; }
      .studio-visual { min-height: 300px; }
      .studio-lens { width: min(215px, 58vw); }
      .studio-controls { padding: 24px 21px; border-top: 1px solid rgb(255 255 255 / 12%); border-left: 0; }
      .showpiece-board { grid-template-columns: 1fr; }
      .showpiece-stage { min-height: 330px; }
      .showpiece-drop { width: min(235px, 62vw); }
      .showpiece-controls { padding: 24px 21px; border-top: 1px solid rgb(255 255 255 / 12%); border-left: 0; }
      .experiment-panel { min-height: 390px; }
      .experiment-copy { top: 23px; left: 21px; }
      .experiment-copy p { max-width: 225px; }
      .experiment-note { right: 16px; bottom: 18px; font-size: 8px; }
      .orb { width: 125px; height: 125px; }
      .footer-inner { align-items: flex-start; flex-direction: column; }
      .footer-note { text-align: left; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
    }

    /* LIQUID / optical polish pass */
    :root {
      --edge-light: rgb(255 255 255 / 42%);
      --glass-shadow: 0 28px 90px rgb(0 0 0 / 38%);
      --specular-x: 50%;
      --specular-y: 20%;
    }
    html { background: #070910; }
    body {
      background:
        radial-gradient(ellipse at 50% -15%, rgb(99 78 177 / 13%), transparent 45%),
        #070910;
    }
    body::after {
      position: fixed;
      z-index: 40;
      inset: 0;
      content: "";
      pointer-events: none;
      opacity: .13;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.88' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.2'/%3E%3C/svg%3E");
      mix-blend-mode: soft-light;
    }
    .glass {
      border-color: rgb(255 255 255 / 25%);
      background:
        linear-gradient(132deg, rgb(255 255 255 / 24%), transparent 24% 68%, rgb(161 143 255 / 8%)),
        linear-gradient(180deg, rgb(255 255 255 / 7%), transparent 44%),
        rgb(20 23 36 / 34%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 34%), inset 0 -1px 0 rgb(255 255 255 / 11%), var(--glass-shadow);
      -webkit-backdrop-filter: blur(calc(var(--glass-blur) + 3px)) saturate(2.15) contrast(1.04);
      backdrop-filter: blur(calc(var(--glass-blur) + 3px)) saturate(2.15) contrast(1.04);
    }
    .topbar {
      border-color: rgb(255 255 255 / 17%);
      background: linear-gradient(120deg, rgb(255 255 255 / 8%), transparent 42%), rgb(12 13 20 / 57%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 15%), 0 12px 36px rgb(0 0 0 / 17%);
      -webkit-backdrop-filter: blur(30px) saturate(1.9);
      backdrop-filter: blur(30px) saturate(1.9);
    }
    .brand-mark { animation: brand-breathe 5s ease-in-out infinite; }
    @keyframes brand-breathe { 50% { box-shadow: 0 0 26px rgb(var(--accent-rgb) / 62%), inset 0 0 10px rgb(255 255 255 / 24%); } }
    .hero {
      background:
        radial-gradient(ellipse at 76% 46%, rgb(77 61 145 / 27%), transparent 39%),
        radial-gradient(ellipse at 14% 91%, rgb(18 93 110 / 17%), transparent 38%),
        #080910;
    }
    .hero::before { border-color: rgb(255 255 255 / 7%); box-shadow: 0 0 90px rgb(95 120 219 / 5%); }
    .hero h1 {
      background: linear-gradient(112deg, #fff 4%, #e6e0ff 40%, #fff 61%, #a5eff0 97%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      filter: drop-shadow(0 12px 50px rgb(124 101 219 / 17%));
    }
    .hero h1 span { color: transparent; -webkit-text-fill-color: transparent; opacity: .68; }
    #heroCanvas { filter: hue-rotate(var(--hue)) saturate(1.22) contrast(1.06); }
    .glass-mote { box-shadow: inset -5px -8px 14px rgb(2 5 19 / 61%), inset 4px 4px 12px rgb(255 255 255 / 41%), 0 0 34px rgb(146 190 255 / 25%); }
    .section-head h2 { text-wrap: balance; }
    .desktop-frame, .studio-board, .showpiece-board, .experiment-panel {
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 19%), 0 35px 100px rgb(0 0 0 / 37%), 0 0 70px rgb(var(--accent-rgb) / 4%);
    }
    .desktop-frame { border-color: rgb(255 255 255 / 19%); }
    .desktop-wallpaper {
      background-size: 130% 130%, 125% 125%, 140% 140%, 145% 145%, 130% 130%, 135% 135%, 140% 140%, 100% 100%;
      animation: aurora-breathe 18s ease-in-out infinite alternate;
    }
    @keyframes aurora-breathe { to { background-position: 48% 42%, 58% 47%, 46% 55%, 58% 44%, 53% 54%, 46% 50%, 55% 60%, 50% 50%; filter: brightness(calc(var(--brightness) * 1.08)) hue-rotate(var(--hue)); } }
    .system-window {
      border-color: rgb(255 255 255 / 34%);
      background:
        radial-gradient(ellipse at var(--light-x, 82%) var(--light-y, 0%), rgb(255 255 255 / 22%), transparent 38%),
        linear-gradient(155deg, rgb(255 255 255 / 22%), transparent 28% 66%, rgb(113 224 234 / 8%)),
        radial-gradient(ellipse at 5% 100%, rgb(174 105 255 / 13%), transparent 56%),
        rgb(17 20 33 / 31%);
      box-shadow: 0 30px 85px rgb(0 0 0 / 42%), inset 0 1.5px 0 rgb(255 255 255 / 45%), inset 0 -1px 0 rgb(255 255 255 / 17%), 0 0 48px rgb(var(--accent-rgb) / 12%);
      -webkit-backdrop-filter: blur(calc(var(--glass-blur) + 7px)) saturate(2.2) contrast(1.05);
      backdrop-filter: blur(calc(var(--glass-blur) + 7px)) saturate(2.2) contrast(1.05);
    }
    .component-card {
      border-color: rgb(255 255 255 / 15%);
      background: linear-gradient(145deg, rgb(255 255 255 / 10%), transparent 40%), rgb(17 19 30 / 38%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 16%), 0 18px 54px rgb(0 0 0 / 18%);
      transition: transform .55s var(--ease), border-color .45s ease, box-shadow .5s ease, background .5s ease;
    }
    .component-card:hover {
      transform: translateY(-7px);
      border-color: rgb(255 255 255 / 31%);
      background: linear-gradient(145deg, rgb(255 255 255 / 15%), transparent 42%), rgb(22 25 39 / 54%);
      box-shadow: inset 0 1px 0 rgb(255 255 255 / 25%), 0 26px 64px rgb(0 0 0 / 30%), 0 0 35px rgb(var(--accent-rgb) / 9%);
    }
    .studio-board { border-color: rgb(255 255 255 / 18%); background: linear-gradient(135deg, rgb(255 255 255 / 8%), transparent 35%), rgb(11 13 22 / 44%); }
    .studio-stage { perspective: 1100px; }
    .studio-lens {
      filter: var(--studio-filter, saturate(1.2)) drop-shadow(0 25px 48px rgb(73 179 255 / 18%));
      box-shadow: inset -25px -34px 55px rgb(0 6 22 / 57%), inset 14px 17px 34px rgb(255 255 255 / 31%), 0 0 var(--studio-glow, 68px) rgb(114 135 255 / 38%), 0 34px 80px rgb(0 0 0 / 25%);
    }
    .studio-lens::before { background: radial-gradient(ellipse at 28% 24%, rgb(255 255 255 / 63%), transparent 14%), linear-gradient(132deg, transparent 31%, rgb(255 255 255 / 10%) 42%, transparent 51%); }
    .showpiece-board { border-color: rgb(255 255 255 / 19%); background: linear-gradient(135deg, rgb(255 255 255 / 9%), transparent 38%), rgb(12 15 25 / 55%); }
    .showpiece-stage {
      background:
        radial-gradient(ellipse at 50% 53%, rgb(141 124 255 / 30%), transparent 34%),
        radial-gradient(ellipse at 72% 77%, rgb(39 223 224 / 23%), transparent 43%),
        radial-gradient(ellipse at 22% 18%, rgb(246 113 200 / 17%), transparent 43%),
        linear-gradient(145deg, #121523, #0c111b);
    }
    .showpiece-stage::after {
      position: absolute;
      z-index: 0;
      inset: 0;
      content: "";
      pointer-events: none;
      opacity: .7;
      background: radial-gradient(420px circle at var(--stage-light-x, 50%) var(--stage-light-y, 50%), rgb(255 255 255 / 12%), transparent 55%);
      transition: opacity .4s ease;
    }
    .showpiece-drop {
      border-color: rgb(255 255 255 / 72%);
      background:
        radial-gradient(ellipse at 28% 18%, rgb(255 255 255 / 96%), transparent 7%),
        radial-gradient(ellipse at 36% 29%, rgb(235 229 255 / 53%), transparent 24%),
        radial-gradient(ellipse at 72% 70%, rgb(67 241 233 / 42%), transparent 46%),
        radial-gradient(ellipse at 18% 76%, rgb(255 107 205 / 31%), transparent 45%),
        linear-gradient(145deg, rgb(255 255 255 / 21%), rgb(98 95 226 / 13%) 47%, rgb(5 16 29 / 38%));
      box-shadow: inset -26px -38px 62px rgb(1 5 19 / 61%), inset 14px 16px 39px rgb(255 255 255 / 29%), 0 0 105px rgb(117 144 255 / 37%), 0 32px 84px rgb(0 0 0 / 39%);
      -webkit-backdrop-filter: blur(2px) saturate(2.3) contrast(1.12);
      backdrop-filter: blur(2px) saturate(2.3) contrast(1.12);
    }
    .showpiece-drop::before {
      position: absolute;
      inset: 4%;
      border: 1px solid rgb(255 255 255 / 28%);
      border-radius: inherit;
      content: "";
      pointer-events: none;
      background: linear-gradient(122deg, transparent 32%, rgb(255 255 255 / 16%) 42%, transparent 49% 72%, rgb(101 238 255 / 10%) 78%, transparent 86%);
      mix-blend-mode: screen;
      animation: liquid-sheen 6s ease-in-out infinite alternate;
    }
    .showpiece-drop::after {
      position: absolute;
      right: 12%;
      bottom: 13%;
      width: 25%;
      height: 17%;
      border-radius: 50%;
      content: "";
      pointer-events: none;
      background: radial-gradient(ellipse, rgb(63 230 255 / 28%), transparent 72%);
      filter: blur(7px);
      transform: rotate(-32deg);
      animation: caustic-pulse 4.8s ease-in-out infinite alternate;
    }
    @keyframes liquid-sheen { to { transform: translate3d(11px, -7px, 0) rotate(8deg); opacity: .58; } }
    @keyframes caustic-pulse { to { transform: rotate(-20deg) scale(1.35); opacity: .58; } }
    .drop-glint { filter: blur(.5px); box-shadow: 0 0 42px rgb(255 255 255 / 45%); }
    .experiment-panel { border-color: rgb(255 255 255 / 20%); background-color: #0c101a; }
    .orb {
      border-color: rgb(255 255 255 / 74%);
      background:
        radial-gradient(ellipse at 31% 20%, #fff 0, rgb(255 255 255 / 80%) 2%, transparent 9%),
        radial-gradient(ellipse at 37% 30%, rgb(239 229 255 / 72%), transparent 25%),
        radial-gradient(ellipse at 73% 75%, rgb(48 235 233 / 45%), transparent 48%),
        radial-gradient(ellipse at 22% 76%, rgb(244 93 203 / 37%), transparent 47%),
        linear-gradient(145deg, rgb(255 255 255 / 20%), rgb(102 96 239 / 15%) 47%, rgb(5 16 29 / 53%));
      box-shadow: inset -26px -34px 60px rgb(1 5 19 / 62%), inset 13px 14px 34px rgb(255 255 255 / 30%), 0 0 100px rgb(100 168 255 / 37%), 0 26px 65px rgb(0 0 0 / 34%);
      -webkit-backdrop-filter: blur(2px) saturate(2.25) contrast(1.13);
      backdrop-filter: blur(2px) saturate(2.25) contrast(1.13);
      transition: left .12s ease-out, top .12s ease-out, box-shadow .4s ease, filter .4s ease;
    }
    .orb:hover, .orb:focus-visible { filter: brightness(1.12) saturate(1.2); box-shadow: inset -26px -34px 60px rgb(1 5 19 / 58%), inset 13px 14px 34px rgb(255 255 255 / 37%), 0 0 125px rgb(100 210 255 / 52%), 0 26px 65px rgb(0 0 0 / 34%); }
    .studio-controls input[type="range"]::-webkit-slider-thumb { box-shadow: 0 0 18px rgb(var(--accent-rgb) / 70%), 0 2px 8px rgb(0 0 0 / 52%); }
    .showpiece-modes button[aria-pressed="true"] { box-shadow: inset 0 1px 0 rgb(255 255 255 / 24%), 0 0 30px rgb(var(--accent-rgb) / 23%); }
    @media (max-width: 560px) {
      .hero h1 { font-size: clamp(67px, 18vw, 108px); }
      .showpiece-drop { box-shadow: inset -18px -27px 48px rgb(1 5 19 / 61%), inset 11px 12px 29px rgb(255 255 255 / 29%), 0 0 72px rgb(117 144 255 / 37%), 0 25px 62px rgb(0 0 0 / 39%); }
      body::after { opacity: .08; }
    }

    /* LIQUID / spring interaction pass */
    :root { --spring: cubic-bezier(.22, 1, .36, 1); --spring-soft: cubic-bezier(.34, 1.56, .64, 1); }
    .enhanced-motion .reveal { transition: opacity .9s var(--spring), filter .9s var(--spring), transform 1s var(--spring); }
    .topbar, .glass, .system-window, .component-card, .studio-board, .showpiece-board, .experiment-panel, .dock {
      transform-style: preserve-3d;
      backface-visibility: hidden;
    }
    .nav-links a { position: relative; padding: 10px 0; transition: color .3s var(--spring), transform .4s var(--spring); }
    .nav-links a::after { position: absolute; right: 0; bottom: 3px; left: 0; height: 1px; content: ""; background: linear-gradient(90deg, transparent, #c8bdff, transparent); transform: scaleX(0); transform-origin: center; transition: transform .55s var(--spring); }
    .nav-links a:hover { transform: translateY(-2px); }
    .nav-links a:hover::after, .nav-links a:focus-visible::after { transform: scaleX(1); }
    .component-card { will-change: transform; transform-origin: center; }
    .component-card.is-tilting { transform: perspective(900px) rotateX(var(--tilt-y, 0deg)) rotateY(var(--tilt-x, 0deg)) translateY(-5px) scale(1.012); transition: transform .18s ease-out, border-color .4s ease, box-shadow .5s ease; }
    .component-card:not(.is-tilting) { transition: transform .8s var(--spring), border-color .55s var(--spring), box-shadow .65s var(--spring), background .55s ease; }
    .component-card::before { background: radial-gradient(440px circle at var(--light-x, 50%) var(--light-y, 50%), rgb(255 255 255 / 17%), transparent 42%); }
    .showpiece-drop { rotate: var(--liquid-rotate, 0deg); will-change: transform, border-radius, rotate; }
    .showpiece-stage::after { transition: opacity .65s var(--spring), background-position .4s ease; }
    .studio-lens, .orb { will-change: transform, filter; }
    .studio-lens { transition: filter .7s var(--spring), box-shadow .8s var(--spring); }
    .orb { touch-action: none; }
    button, .desk-app, .dock button, .showpiece-modes button, .demo-button {
      -webkit-tap-highlight-color: transparent;
      transition-timing-function: var(--spring);
    }
    button:active:not(:disabled), .desk-app:active, .dock button:active { transform: scale(.94); transition-duration: .16s; }
    .showpiece-modes button:active { transform: scale(.94); }
    @media (hover: none) {
      .component-card:hover { transform: none; }
      .component-card.is-tilting { transform: translateY(-3px) scale(1.006); }
    }
    @media (prefers-reduced-motion: reduce) {
      .component-card.is-tilting { transform: none; }
      .showpiece-drop { rotate: none !important; }
    }

    /* COMPLETE RESKIN — LIQUID / PrismOS */
    :root {
      color-scheme: light;
      --ink: #121827;
      --muted: #667085;
      --faint: #8892a6;
      --line: rgb(30 43 69 / 11%);
      --panel: rgb(255 255 255 / 67%);
      --panel-strong: rgb(255 255 255 / 86%);
      --accent: #7666e8;
      --accent-rgb: 118, 102, 232;
      --ease: cubic-bezier(.22, 1, .36, 1);
      background: #edf1f7;
      color: var(--ink);
      scroll-padding-top: 96px;
    }
    html { background: #edf1f7; }
    body {
      min-width: 320px;
      overflow-x: hidden;
      background:
        radial-gradient(ellipse at 89% 8%, rgb(196 193 255 / 24%), transparent 28%),
        radial-gradient(ellipse at 6% 27%, rgb(169 236 244 / 20%), transparent 24%),
        linear-gradient(180deg, #f4f6fb 0%, #edf1f7 48%, #e8edf5 100%);
      color: #121827;
      font-family: Inter, "SF Pro Display", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    body::before {
      position: fixed;
      z-index: 120;
      top: 0;
      left: 0;
      width: 100%;
      height: 3px;
      content: "";
      pointer-events: none;
      background: linear-gradient(90deg, #76dfe9, #8978ff 53%, #ed9ece);
      box-shadow: 0 1px 14px rgb(118 102 232 / 42%);
      transform: scaleX(var(--page-progress, 0));
      transform-origin: left center;
    }
    body::after { z-index: 110; opacity: .08; mix-blend-mode: multiply; }
    ::selection { color: white; background: #7769db; }
    .wrap { width: min(1320px, calc(100% - 112px)); }

    .topbar {
      position: fixed;
      top: 17px;
      z-index: 100;
      width: min(1320px, calc(100% - 112px));
      height: 62px;
      padding: 0 23px;
      border: 1px solid rgb(255 255 255 / 76%);
      border-radius: 22px;
      background: rgb(249 251 255 / 74%);
      box-shadow: 0 12px 38px rgb(44 54 81 / 10%), inset 0 1px 0 white;
      -webkit-backdrop-filter: blur(28px) saturate(1.65);
      backdrop-filter: blur(28px) saturate(1.65);
    }
    .brand { color: #151c2c; font-size: 11px; letter-spacing: .22em; }
    .brand-mark { border-color: rgb(255 255 255 / 84%); background: radial-gradient(circle at 34% 25%, #fff, #a9a2ff 34%, #6754dc 70%, #252d5b); box-shadow: 0 2px 10px rgb(102 83 219 / 32%); }
    .nav-links { gap: 28px; color: #5d6679; font-size: 11px; }
    .nav-links a:hover { color: #392e9a; }
    .nav-links a::after { background: linear-gradient(90deg, transparent, #7464e5, transparent); }
    .nav-index { color: #7e8798; font-size: 9px; }

    .hero {
      min-height: 900px;
      height: min(100svh, 1020px);
      justify-content: center;
      border-bottom: 1px solid rgb(35 48 72 / 8%);
      background:
        radial-gradient(ellipse at 80% 44%, rgb(172 167 255 / 26%), transparent 35%),
        radial-gradient(ellipse at 73% 64%, rgb(111 220 225 / 20%), transparent 35%),
        radial-gradient(ellipse at 7% 85%, rgb(185 226 237 / 21%), transparent 32%),
        linear-gradient(145deg, #f8f9fd, #edf1f8 61%, #e8edf6);
    }
    .hero::before {
      top: 12%; right: 1%; width: 60vw; height: 60vw;
      border: 1px solid rgb(112 101 213 / 12%);
      box-shadow: 0 0 120px rgb(121 118 219 / 8%);
    }
    .hero::after {
      right: -19%; bottom: -52%; width: 90vw; height: 90vw;
      border-color: rgb(121 111 211 / 17%);
      background: radial-gradient(ellipse at 38% 36%, rgb(175 149 255 / 10%), transparent 57%);
      box-shadow: inset 0 0 130px rgb(143 106 255 / 7%), 0 0 100px rgb(117 121 248 / 8%);
    }
    #heroCanvas { z-index: 1; opacity: .84; mix-blend-mode: screen; filter: hue-rotate(var(--hue)) saturate(1.65) contrast(1.05); }
    .hero-copy { width: min(750px, 69%); padding-top: 75px; }
    .eyebrow { color: #655da0; font-size: 9px; letter-spacing: .2em; }
    .eyebrow::before { background: #8273ed; box-shadow: 0 0 12px rgb(130 115 237 / 55%); }
    .hero h1 {
      max-width: 750px;
      color: #151b2b;
      background: linear-gradient(112deg, #121827 8%, #35304c 47%, #635bd1 78%, #328e9f 100%);
      -webkit-background-clip: text;
      background-clip: text;
      font-size: clamp(92px, 15vw, 208px);
      font-weight: 620;
      letter-spacing: -.115em;
      line-height: .72;
      filter: drop-shadow(0 12px 35px rgb(68 78 132 / 9%));
    }
    .hero h1 span { color: transparent; -webkit-text-fill-color: transparent; opacity: .72; font-weight: 360; }
    .hero-subline { max-width: 600px; margin-top: 46px; }
    .hero-subline p { color: #677084; font-size: 14px; line-height: 1.85; }
    .hero-subline p strong { color: #252d40; }
    .hero-edition { color: #81899b; }
    .hero-readout {
      top: 25%; right: max(8%, calc((100vw - 1290px) / 2));
      width: 184px; padding: 18px 19px 16px;
      border: 1px solid rgb(255 255 255 / 83%);
      border-radius: 19px;
      background: linear-gradient(145deg, rgb(255 255 255 / 88%), rgb(239 242 252 / 65%));
      box-shadow: 0 20px 60px rgb(57 67 101 / 14%), inset 0 1px 0 white;
      -webkit-backdrop-filter: blur(25px) saturate(1.5);
      backdrop-filter: blur(25px) saturate(1.5);
    }
    .hero-readout span, .hero-readout strong small { color: #777f93; }
    .hero-readout strong { color: #20283b; font-size: 23px; }
    .hero-readout > small { color: #7d8799; }
    .hero-caption, .scroll-cue { color: #667084; }
    .caption-light { background: #786bea; box-shadow: 0 0 12px 3px rgb(120 107 234 / 32%); }
    .scroll-cue span { background: linear-gradient(90deg, #8173e9, transparent); }

    .section { padding: 130px 0; border-color: rgb(35 48 72 / 9%); }
    .section-head { margin-bottom: 56px; }
    .section-head h2 { color: #151c2c; font-size: clamp(52px, 7vw, 92px); font-weight: 590; letter-spacing: -.09em; line-height: .88; }
    .section-head p { color: #687287; font-size: 12px; line-height: 1.9; }
    .section-number { color: #8790a1; }
    .desktop-section { padding-top: 120px; }
    .desktop-section .section-head h2 { color: #151c2c; }
    .desktop-frame {
      min-height: 700px;
      border: 1px solid rgb(255 255 255 / 74%);
      border-radius: 32px;
      background: #121524;
      box-shadow: 0 38px 100px rgb(42 49 76 / 20%), inset 0 1px 0 rgb(255 255 255 / 20%);
    }
    .sysbar { background: rgb(14 16 28 / 42%); }
    .system-window {
      border: 1px solid rgb(255 255 255 / 39%);
      border-radius: 22px;
      background:
        radial-gradient(ellipse at var(--light-x, 82%) var(--light-y, 0%), rgb(255 255 255 / 25%), transparent 42%),
        linear-gradient(145deg, rgb(255 255 255 / 30%), rgb(255 255 255 / 8%) 35%, rgb(29 33 55 / 36%));
      box-shadow: 0 30px 95px rgb(0 0 0 / 39%), inset 0 1px 0 rgb(255 255 255 / 55%), inset 0 -1px 0 rgb(255 255 255 / 16%);
      -webkit-backdrop-filter: blur(34px) saturate(2.1);
      backdrop-filter: blur(34px) saturate(2.1);
    }
    .control-panel, .launcher { border: 1px solid rgb(255 255 255 / 46%); border-radius: 21px; background: rgb(28 31 48 / 70%); box-shadow: 0 30px 80px rgb(0 0 0 / 36%), inset 0 1px 0 rgb(255 255 255 / 26%); -webkit-backdrop-filter: blur(32px) saturate(1.8); backdrop-filter: blur(32px) saturate(1.8); }
    .dock { border: 1px solid rgb(255 255 255 / 59%); border-radius: 24px; background: rgb(242 245 253 / 59%); box-shadow: 0 18px 50px rgb(10 15 35 / 25%), inset 0 1px 0 rgb(255 255 255 / 76%); -webkit-backdrop-filter: blur(24px) saturate(1.7); backdrop-filter: blur(24px) saturate(1.7); }
    .dock button { color: #f8f9ff; }

    .components-section { background: linear-gradient(180deg, rgb(255 255 255 / 30%), rgb(243 246 251 / 50%)); }
    .component-grid { grid-template-columns: 1fr 1fr; gap: 20px; }
    .component-card {
      min-height: 326px;
      padding: 34px;
      border: 1px solid rgb(255 255 255 / 88%);
      border-radius: 28px;
      background: linear-gradient(145deg, rgb(255 255 255 / 91%), rgb(245 247 252 / 72%));
      box-shadow: 0 22px 60px rgb(55 67 97 / 8%), inset 0 1px 0 white;
      -webkit-backdrop-filter: blur(24px) saturate(1.35);
      backdrop-filter: blur(24px) saturate(1.35);
    }
    .component-card:hover { border-color: white; background: linear-gradient(145deg, #fff, rgb(246 247 255 / 90%)); box-shadow: 0 30px 70px rgb(55 67 97 / 13%), inset 0 1px 0 white; }
    .component-card::before { background: radial-gradient(430px circle at var(--light-x, 50%) var(--light-y, 50%), rgb(126 114 232 / 13%), transparent 46%); }
    .component-card::after { border-color: rgb(64 77 107 / 10%); }
    .card-label { color: #7166bd; }
    .component-card h3 { color: #1a2131; font-size: 24px; letter-spacing: -.06em; }
    .component-card > p, .wide-inner p { color: #687287; }
    .demo-button { border-color: rgb(36 49 76 / 13%); background: rgb(255 255 255 / 72%); color: #3f4a60; box-shadow: 0 5px 15px rgb(35 47 74 / 6%), inset 0 1px 0 white; }
    .demo-button:hover { border-color: rgb(118 102 232 / 45%); background: #fff; color: #3b3293; }
    .demo-button.primary { border-color: rgb(118 102 232 / 42%); background: linear-gradient(135deg, #8171ed, #6559cb); color: white; box-shadow: 0 10px 22px rgb(105 90 212 / 23%), inset 0 1px 0 rgb(255 255 255 / 30%); }
    .demo-button.primary:hover { background: linear-gradient(135deg, #9184f4, #7166db); color: white; }
    .segmented { border-color: rgb(37 50 76 / 11%); background: rgb(224 229 240 / 75%); }
    .segmented button { color: #6a7386; }
    .segmented button[aria-pressed="true"] { background: #fff; color: #292c55; box-shadow: 0 3px 10px rgb(41 53 81 / 12%), inset 0 1px 0 white; }
    .component-card.wide { min-height: 260px; background: linear-gradient(125deg, rgb(255 255 255 / 97%), rgb(230 237 252 / 84%) 68%, rgb(225 244 247 / 83%)); }
    .material-action-state { color: #717b8f; }
    .specimen-rail { border-color: rgb(255 255 255 / 88%); background: rgb(250 251 255 / 70%); box-shadow: 0 14px 40px rgb(46 59 89 / 10%), inset 0 1px 0 white; }
    .specimen-rail button { color: #5a6680; }

    .studio-section { background: linear-gradient(180deg, #e9eef7, #f4f6fb); }
    .studio-board { grid-template-columns: 1.12fr .88fr; border: 1px solid rgb(255 255 255 / 91%); border-radius: 32px; background: rgb(255 255 255 / 76%); box-shadow: 0 30px 90px rgb(52 63 92 / 12%), inset 0 1px 0 white; }
    .studio-visual { min-height: 500px; background: radial-gradient(ellipse at 48% 50%, rgb(105 98 225 / 32%), transparent 34%), radial-gradient(ellipse at 76% 76%, rgb(47 206 210 / 27%), transparent 40%), radial-gradient(ellipse at 18% 80%, rgb(227 109 189 / 23%), transparent 34%), linear-gradient(145deg, #161b31, #1a2037 55%, #111a26); }
    .studio-controls { padding: 42px; border-color: rgb(36 49 76 / 9%); background: linear-gradient(145deg, rgb(255 255 255 / 86%), rgb(247 249 253 / 80%)); }
    .studio-controls h3 { color: #182033; font-size: 29px; }
    .studio-controls > p, .optic-label { color: #697489; }
    .optic-label span:last-child, .studio-readout strong { color: #665abb; }
    .studio-readout { border-color: rgb(36 49 76 / 11%); color: #7a8497; }
    .studio-controls input[type="range"]::-webkit-slider-runnable-track { background: linear-gradient(90deg, #7a6be7 var(--range-progress, 50%), #d7dce8 var(--range-progress, 50%)); }
    .studio-controls input[type="range"]::-moz-range-track { background: #d7dce8; }
    .studio-controls input[type="range"]::-moz-range-progress { background: #7a6be7; }

    .showpiece-section { background: linear-gradient(180deg, #f4f6fb, #eaf0f7); }
    .showpiece-board { grid-template-columns: 1.2fr .8fr; min-height: 500px; border: 1px solid rgb(255 255 255 / 89%); border-radius: 32px; background: rgb(255 255 255 / 72%); box-shadow: 0 32px 90px rgb(44 57 89 / 13%), inset 0 1px 0 white; }
    .showpiece-stage { min-height: 500px; background: radial-gradient(ellipse at 50% 54%, rgb(115 107 236 / 36%), transparent 34%), radial-gradient(ellipse at 72% 78%, rgb(38 210 217 / 29%), transparent 45%), radial-gradient(ellipse at 22% 18%, rgb(242 126 205 / 23%), transparent 43%), linear-gradient(145deg, #13192c, #111927); }
    .showpiece-controls { padding: 45px; border-color: rgb(40 52 79 / 10%); background: linear-gradient(145deg, rgb(255 255 255 / 93%), rgb(240 244 251 / 83%)); }
    .showpiece-controls h3 { color: #192033; font-size: 34px; }
    .showpiece-controls > p { color: #6d778b; font-size: 11px; }
    .showpiece-modes button { border-color: rgb(42 54 80 / 13%); background: rgb(255 255 255 / 78%); color: #626d81; box-shadow: 0 4px 12px rgb(36 48 74 / 5%); }
    .showpiece-modes button:hover { color: #302a71; }
    .showpiece-modes button[aria-pressed="true"] { border-color: rgb(118 102 232 / 47%); background: linear-gradient(135deg, rgb(128 113 234 / 18%), rgb(255 255 255 / 95%)); box-shadow: inset 0 1px 0 white, 0 8px 20px rgb(117 102 221 / 13%); color: #413892; }
    .showpiece-readout { border-color: rgb(40 52 79 / 11%); color: #778196; }
    .showpiece-readout strong { color: #3c4260; }

    .experiment-section { background: linear-gradient(180deg, #eaf0f7, #e5ebf4); }
    .experiment-panel { min-height: 500px; border: 1px solid rgb(255 255 255 / 84%); border-radius: 32px; background: radial-gradient(ellipse at 16% 70%, rgb(56 203 211 / 31%), transparent 37%), radial-gradient(ellipse at 80% 30%, rgb(134 112 239 / 34%), transparent 39%), linear-gradient(145deg, #171c32, #202039 55%, #15202b); box-shadow: 0 32px 90px rgb(39 49 77 / 18%), inset 0 1px 0 rgb(255 255 255 / 18%); }
    .experiment-copy .eyebrow { color: #c2baff; }
    .experiment-copy h3 { color: white; font-size: 21px; }
    .experiment-copy p { color: rgb(237 239 255 / 72%); }
    .experiment-note { color: rgb(237 239 255 / 70%); }
    .orb { border-color: rgb(255 255 255 / 79%); }
    .footer { padding: 36px 0 48px; }
    .footer-brand { color: #273149; }
    .footer-note { color: #758095; }

    @media (max-width: 800px) {
      .wrap, .topbar { width: calc(100% - 48px); }
      .hero-copy { width: 78%; }
      .hero h1 { font-size: clamp(86px, 16vw, 150px); }
      .hero-readout { right: 24px; }
    }
    @media (max-width: 560px) {
      .wrap, .topbar { width: calc(100% - 28px); }
      .topbar { top: 10px; height: 54px; padding: 0 14px; border-radius: 18px; }
      .brand { gap: 7px; font-size: 10px; }
      .nav-links { gap: 13px; font-size: 9px; }
      .nav-index { display: none; }
      .hero { min-height: 850px; height: 100svh; }
      .hero-copy { width: 94%; padding-top: 30px; }
      .hero h1 { font-size: clamp(77px, 19vw, 112px); }
      .hero-subline { align-items: flex-start; flex-direction: column; gap: 10px; margin-top: 29px; }
      .hero-subline p { max-width: 290px; font-size: 12px; }
      .hero-edition { text-align: left; }
      .hero-readout { top: auto; right: 18px; bottom: 104px; width: 152px; }
      .hero-caption { right: 18px; bottom: 60px; }
      .scroll-cue { bottom: 42px; left: 18px; }
      .section { padding: 91px 0; }
      .section-head { align-items: flex-start; flex-direction: column; gap: 20px; margin-bottom: 34px; }
      .section-head h2 { font-size: clamp(52px, 15vw, 72px); }
      .section-number { position: absolute; right: 15px; }
      .component-card { min-height: 275px; padding: 25px; border-radius: 23px; }
      .component-card.wide { min-height: 275px; }
      .studio-board, .showpiece-board { border-radius: 25px; }
      .studio-visual { min-height: 350px; }
      .studio-controls, .showpiece-controls { padding: 28px 23px; }
      .showpiece-stage { min-height: 350px; }
      .experiment-panel { min-height: 420px; border-radius: 25px; }
      .experiment-copy { top: 25px; left: 23px; }
    }
    @media (prefers-reduced-motion: reduce) {
      body::before { transform: none; }
    }
    @media (max-width: 800px) {
      .studio-board { grid-template-columns: 1fr 1fr; }
      .showpiece-board { grid-template-columns: .95fr 1.05fr; }
    }
    @media (max-width: 560px) {
      .component-grid, .studio-board, .showpiece-board { grid-template-columns: 1fr; }
      .component-card.wide { grid-column: auto; }
      .hero-readout { right: 18px; }
    }

    /* Iris Xe tuned: keep high detail, avoid continuous paint and oversized blur layers */
    .glass { -webkit-backdrop-filter: blur(calc(var(--glass-blur) * .8)) saturate(1.8); backdrop-filter: blur(calc(var(--glass-blur) * .8)) saturate(1.8); }
    .topbar { -webkit-backdrop-filter: blur(18px) saturate(1.55); backdrop-filter: blur(18px) saturate(1.55); }
    .system-window { -webkit-backdrop-filter: blur(23px) saturate(1.85); backdrop-filter: blur(23px) saturate(1.85); }
    .control-panel, .launcher { -webkit-backdrop-filter: blur(20px) saturate(1.65); backdrop-filter: blur(20px) saturate(1.65); }
    .dock { -webkit-backdrop-filter: blur(17px) saturate(1.5); backdrop-filter: blur(17px) saturate(1.5); }
    .component-card, .studio-board, .showpiece-board { -webkit-backdrop-filter: none; backdrop-filter: none; }
    .component-card { will-change: auto; }
    .component-card.is-tilting { will-change: transform; }
    .studio-lens, .orb { will-change: auto; }
    .showpiece-drop { will-change: auto; animation: drop-float 8s ease-in-out infinite; }
    .studio-lens { animation: studio-float 10s ease-in-out infinite alternate; }
    .orb { animation: orb-float 7s ease-in-out infinite alternate; }
    .desktop-wallpaper { animation: none; }
    .studio-visual::before, .showpiece-stage::before { animation: none; }
    @keyframes drop-float { 0%, 100% { transform: translate3d(0, 0, 0) scale(1); } 50% { transform: translate3d(0, -10px, 0) scale(1.018); } }
    @keyframes studio-float { from { transform: rotate(-2deg) translate3d(0, 5px, 0); } to { transform: rotate(2deg) translate3d(0, -7px, 0); } }
    @keyframes orb-float { from { transform: translate3d(0, 3px, 0) scale(1); } to { transform: translate3d(0, -8px, 0) scale(1.025); } }
    .is-offscreen .glass-mote,
    .is-offscreen .desktop-wallpaper,
    .is-offscreen .studio-lens,
    .is-offscreen .studio-rail i,
    .is-offscreen .showpiece-orbit,
    .is-offscreen .showpiece-drop,
    .is-offscreen .drop-glint,
    .is-offscreen .drop-core,
    .is-offscreen .orb { animation-play-state: paused !important; }
    .hero.is-offscreen::before, .hero.is-offscreen::after { animation-play-state: paused; }
    .is-offscreen .showpiece-drop::before, .is-offscreen .showpiece-drop::after { animation-play-state: paused !important; }
    @media (max-width: 800px) {
      .glass { -webkit-backdrop-filter: blur(14px) saturate(1.65); backdrop-filter: blur(14px) saturate(1.65); }
      .system-window { -webkit-backdrop-filter: blur(18px) saturate(1.75); backdrop-filter: blur(18px) saturate(1.75); }
    }

    /* Subtle split-color edge reflections on the physical glass specimens */
    .studio-lens {
      box-shadow:
        inset -15px -24px 45px rgb(3 5 18 / 54%),
        inset 10px 12px 35px rgb(255 255 255 / 24%),
        -5px 0 22px rgb(246 91 204 / 12%),
        5px 0 24px rgb(69 226 255 / 16%),
        0 0 var(--studio-glow, 80px) rgb(var(--accent-rgb) / var(--studio-gloss, 24%)),
        0 25px 55px rgb(0 0 0 / 31%);
    }
    .showpiece-drop {
      box-shadow:
        inset -26px -38px 62px rgb(1 5 19 / 61%),
        inset 14px 16px 39px rgb(255 255 255 / 29%),
        -6px 0 23px rgb(248 104 209 / 13%),
        6px 0 27px rgb(67 235 255 / 17%),
        0 0 105px rgb(117 144 255 / 37%),
        0 32px 84px rgb(0 0 0 / 39%);
    }
    .orb {
      box-shadow:
        inset -26px -34px 60px rgb(1 5 19 / 62%),
        inset 13px 14px 34px rgb(255 255 255 / 30%),
        -5px 0 20px rgb(248 104 209 / 13%),
        5px 0 24px rgb(67 235 255 / 17%),
        0 0 100px rgb(100 168 255 / 37%),
        0 26px 65px rgb(0 0 0 / 34%);
    }
    @media (max-width: 560px) {
      .showpiece-drop { box-shadow: inset -18px -27px 48px rgb(1 5 19 / 61%), inset 11px 12px 29px rgb(255 255 255 / 29%), -4px 0 18px rgb(248 104 209 / 13%), 4px 0 20px rgb(67 235 255 / 17%), 0 0 72px rgb(117 144 255 / 37%), 0 25px 62px rgb(0 0 0 / 39%); }
    }
  </style>
</head>
<body>
  <header class="topbar" aria-label="Main navigation">
    <a class="brand" href="#home" aria-label="LIQUID home">
      <span class="brand-mark" aria-hidden="true"></span>
      LIQUID
    </a>
    <nav class="nav-links" aria-label="Sections">
      <a href="#desktop">Desktop</a>
      <a href="#materials">Materials</a>
      <a href="#studio">Studio</a>
      <a href="#showpiece">Object</a>
      <a href="#experiment">Lab</a>
    </nav>
    <span class="nav-index">MATERIAL STUDY&nbsp; / &nbsp;001</span>
  </header>

  <main>
    <section class="hero" id="home" aria-labelledby="hero-title">
      <canvas id="heroCanvas" aria-hidden="true"></canvas>
      <div class="hero-atmosphere" aria-hidden="true">
        <i class="glass-mote mote-a"></i>
        <i class="glass-mote mote-b"></i>
        <i class="glass-mote mote-c"></i>
      </div>
      <aside class="hero-readout glass" aria-label="Glass material index">
        <span>REFRACTIVE MEDIUM / 01</span>
        <strong>n = 1.52 <small>IOR</small></strong>
        <small>Fused silica · visible spectrum</small>
        <span class="spectrum" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i></span>
      </aside>
      <div class="wrap hero-copy">
        <div class="eyebrow">A living study of light</div>
        <h1 id="hero-title">LIQUID<br><span>feels like</span><br>light.</h1>
        <div class="hero-subline">
          <p>Not a surface. <strong>A way of seeing through.</strong><br>A little light, bent into something you can touch.</p>
          <div class="hero-edition">An interface material study<br>Vol. 01 — Made for the in-between</div>
        </div>
      </div>
      <div class="scroll-cue"><span></span>Scroll to feel the shift</div>
      <div class="hero-caption"><i class="caption-light"></i>Light, bent in real time</div>
    </section>

    <section class="section desktop-section" id="desktop" aria-labelledby="desktop-title">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">The interface, softened</div>
            <h2 id="desktop-title">A desktop<br>with depth.</h2>
          </div>
          <p>A small imagined operating system, suspended in a field of color. Open the controls, move the window, or wake the launcher.</p>
          <span class="section-number">01&nbsp; / &nbsp;05</span>
        </div>

        <div class="desktop-frame" id="desktopFrame" aria-label="Interactive fictional desktop">
          <div class="desktop-wallpaper" aria-hidden="true"></div>
          <div class="sysbar">
            <div class="sysbar-left">
              <strong>◉ LIQUID</strong>
              <button type="button" data-open-launcher aria-label="Open app launcher">Overview</button>
              <button type="button" data-open-app="Files">File</button>
              <button type="button" data-open-app="Notes">Window</button>
            </div>
            <div class="sysbar-right">
              <span id="wifiStatus" aria-label="Wi-Fi connected">◔</span>
              <span aria-hidden="true">◉</span>
              <button type="button" id="controlToggle" aria-expanded="false" aria-controls="controlPanel">
                <svg class="sys-icon" viewBox="0 0 20 20" fill="none" aria-hidden="true"><rect x="2.5" y="3" width="7" height="6" rx="1.5" stroke="currentColor"/><rect x="10.5" y="3" width="7" height="6" rx="1.5" stroke="currentColor"/><rect x="2.5" y="11" width="7" height="6" rx="1.5" stroke="currentColor"/><rect x="10.5" y="11" width="7" height="6" rx="1.5" stroke="currentColor"/></svg>
                Control Centre
              </button>
              <span class="sys-time" id="clock">09:41</span>
            </div>
          </div>

          <div class="desk-icons" aria-label="Desktop apps">
            <button type="button" class="desk-app" data-open-app="Gallery"><span class="app-glyph">◉</span><small>Gallery</small></button>
            <button type="button" class="desk-app" data-open-app="Notes"><span class="app-glyph">▤</span><small>Notes</small></button>
            <button type="button" class="desk-app" data-open-app="Settings"><span class="app-glyph">◌</span><small>Settings</small></button>
          </div>

          <article class="system-window" id="systemWindow" aria-label="System overview window">
            <div class="window-bar" id="windowHandle">
              <div class="traffic" aria-label="Window controls">
                <button type="button" data-minimize-window aria-label="Close or restore overview"></button>
                <button type="button" data-minimize-window aria-label="Minimize overview"></button>
                <button type="button" data-minimize-window aria-label="Minimize overview"></button>
              </div>
              <span class="window-title" id="windowTitle">System Overview</span>
              <span class="window-more" aria-hidden="true">···</span>
            </div>
            <div class="window-content">
              <div class="window-kicker">Good evening, explorer</div>
              <h3 id="windowHeading">A little more room<br>to breathe.</h3>
              <p id="windowDescription">A place for your thoughts, your light, and everything that doesn't need to be in a hurry.</p>
              <div class="window-stats">
                <div class="window-stat"><span>Light</span><strong>Soft <em>↗ 12%</em></strong></div>
                <div class="window-stat"><span>Focus</span><strong id="focusMetric">Open</strong></div>
                <div class="window-stat"><span>Surface</span><strong>Liquid</strong></div>
              </div>
              <div class="window-foot">
                <small><i class="status-dot"></i><span id="windowStatus">Everything is in its place</span></small>
                <button type="button" id="overviewButton">Explore the material&nbsp; ↗</button>
              </div>
            </div>
          </article>

          <div class="launcher" id="launcher" aria-label="App launcher" aria-hidden="true">
            <div class="launcher-head"><strong>Find your place</strong><span>4 small worlds</span></div>
            <div class="launcher-grid">
              <button type="button" data-open-app="Gallery"><i>◉</i>Gallery</button>
              <button type="button" data-open-app="Notes"><i>▤</i>Notes</button>
              <button type="button" data-open-app="Focus"><i>◎</i>Focus</button>
              <button type="button" data-open-app="Settings"><i>◌</i>Settings</button>
              <button type="button" data-open-app="Music"><i>♫</i>Music</button>
              <button type="button" data-open-app="Weather"><i>☼</i>Weather</button>
              <button type="button" data-open-app="Files"><i>▧</i>Files</button>
              <button type="button" data-open-app="Lab"><i>✳</i>Material lab</button>
            </div>
          </div>

          <aside class="control-panel glass" id="controlPanel" aria-label="Control Centre" hidden>
            <div class="control-head"><strong>Control Centre</strong><span>System · 01</span></div>
            <div class="switch-list">
              <div class="switch-row"><div class="switch-copy"><strong>Wi-Fi</strong><small id="wifiLabel">Connected · Liquid-5G</small></div><button class="toggle" type="button" role="switch" aria-label="Wi-Fi" aria-checked="true" data-toggle="wifi"></button></div>
              <div class="switch-row"><div class="switch-copy"><strong>Focus</strong><small id="focusLabel">Stay in the moment</small></div><button class="toggle" type="button" role="switch" aria-label="Focus mode" aria-checked="false" data-toggle="focus"></button></div>
              <div class="switch-row"><div class="switch-copy"><strong>Notifications</strong><small id="notificationLabel">A little signal from outside</small></div><button class="toggle" type="button" role="switch" aria-label="Notifications" aria-checked="true" data-toggle="notifications"></button></div>
            </div>
            <div class="control-range">
              <label class="range-title" for="brightness"><span>Display brightness</span><output id="brightnessOutput" for="brightness">82%</output></label>
              <input id="brightness" type="range" min="45" max="120" value="82" aria-label="Display brightness">
            </div>
            <div class="control-range">
              <label class="range-title" for="glassAmount"><span>Glass effect</span><output id="glassOutput" for="glassAmount">72%</output></label>
              <input id="glassAmount" type="range" min="0" max="100" value="72" aria-label="Glass effect strength">
            </div>
            <div class="control-divider"></div>
            <div class="control-range">
              <label class="range-title" for="hue"><span>Ambient hue</span><output id="hueOutput" for="hue">0°</output></label>
              <input id="hue" type="range" min="0" max="300" value="0" aria-label="Ambient hue">
            </div>
            <div class="control-divider"></div>
            <div class="range-title"><span>Accent light</span><span>Choose a tone</span></div>
            <div class="swatch-row" role="group" aria-label="Accent colour">
              <button type="button" class="swatch" aria-label="Lilac accent" aria-pressed="true" data-accent="#a795ff" style="background:#a795ff"></button>
              <button type="button" class="swatch" aria-label="Ocean accent" aria-pressed="false" data-accent="#72d9d4" style="background:#72d9d4"></button>
              <button type="button" class="swatch" aria-label="Rose accent" aria-pressed="false" data-accent="#f08cbd" style="background:#f08cbd"></button>
              <button type="button" class="swatch" aria-label="Amber accent" aria-pressed="false" data-accent="#e4b66e" style="background:#e4b66e"></button>
            </div>
          </aside>

          <div class="toast" id="toast" role="status" aria-live="polite" hidden><i class="status-dot"></i><span>Just a little signal from outside.</span></div>
          <div class="dock" aria-label="App dock">
            <button type="button" aria-label="Open app launcher" data-open-launcher>◫</button>
            <button type="button" aria-label="Open Gallery" data-open-app="Gallery">◉</button>
            <button type="button" aria-label="Open Notes" data-open-app="Notes">▤</button>
            <button type="button" aria-label="Open Focus" data-open-app="Focus">◎</button>
            <button type="button" aria-label="Open Settings" data-open-app="Settings">◌</button>
          </div>
        </div>
      </div>
    </section>

    <section class="section components-section" id="materials" aria-labelledby="materials-title">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">A small material library</div>
            <h2 id="materials-title">Touch the<br>surface.</h2>
          </div>
          <p>Soft edges. A little shimmer. Controls that feel like they belong to the light instead of sitting on top of it.</p>
          <span class="section-number">02&nbsp; / &nbsp;05</span>
        </div>

        <div class="component-grid">
          <article class="component-card">
            <div class="card-label">01 / The press</div>
            <h3>A button, with a pulse.</h3>
            <p>Each press nudges the surface, then lets it settle back into place.</p>
            <div class="demo-actions">
              <button type="button" class="demo-button primary" aria-pressed="false" data-pulse>Let the light in&nbsp; ↗</button>
              <button type="button" class="demo-button" aria-pressed="false" data-pulse>Quietly</button>
            </div>
            <div class="demo-puck" aria-hidden="true">✳</div>
          </article>
          <article class="component-card">
            <div class="card-label">02 / The selection</div>
            <h3>One clear choice.</h3>
            <p>A little capsule slides into place, with a soft edge you can almost feel.</p>
            <div class="segmented" role="group" aria-label="Choose a light setting">
              <button type="button" aria-pressed="true">Soft</button>
              <button type="button" aria-pressed="false">Clear</button>
              <button type="button" aria-pressed="false">Deep</button>
            </div>
          </article>
          <article class="component-card wide">
            <div class="wide-inner">
              <div>
                <div class="card-label">03 / A little constellation</div>
                <h3>Controls, gathered gently.</h3>
                <p>Small actions, joined by one shared atmosphere. Try a few; they'll answer back.</p>
                <output class="material-action-state" id="materialActionState" aria-live="polite">A quiet little constellation.</output>
              </div>
              <div class="specimen-rail" role="group" aria-label="Material actions">
                <button type="button" aria-label="Save material" aria-pressed="false" data-rail="save">♡</button>
                <button type="button" aria-label="Play ambient glass resonance" aria-pressed="false" data-play>▶</button>
                <button type="button" aria-label="Toggle sound cue" aria-pressed="false" data-rail="sound">◖</button>
                <button type="button" aria-label="Open the material experiment" data-scroll-experiment>↗</button>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section studio-section" id="studio" aria-labelledby="studio-title">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">The optical bench</div>
            <h2 id="studio-title">Tune the<br>way light bends.</h2>
          </div>
          <p>These controls drive the GPU lens above and this specimen here. Change the bend, color, ripple or shine and watch both respond.</p>
          <span class="section-number">03&nbsp; / &nbsp;05</span>
        </div>
        <div class="studio-board reveal">
          <div class="studio-visual">
            <div class="studio-rail"><i></i>Optical path / live</div>
            <div class="studio-lens" data-liquid-glass aria-label="Refractive glass specimen"></div>
            <div class="studio-coordinates">LENS / 01&nbsp;&nbsp;·&nbsp;&nbsp;532 nm</div>
          </div>
          <form class="studio-controls" id="opticControls" aria-label="Live refraction controls">
            <div class="card-label">Material parameters</div>
            <h3>A little more, or less.</h3>
            <p>Shape the curve, pull color apart, or soften the reflection. The lens responds as you move each control.</p>
            <div class="optic-control">
              <label class="optic-label" for="bendControl"><span>Refraction depth</span><span id="bendValue">76%</span></label>
              <input id="bendControl" data-optic="bend" type="range" min="0" max="100" value="76" aria-label="Refraction depth">
            </div>
            <div class="optic-control">
              <label class="optic-label" for="dispersionControl"><span>Spectral dispersion</span><span id="dispersionValue">42%</span></label>
              <input id="dispersionControl" data-optic="dispersion" type="range" min="0" max="100" value="42" aria-label="Spectral dispersion">
            </div>
            <div class="optic-control">
              <label class="optic-label" for="rippleControl"><span>Surface ripple</span><span id="rippleValue">28%</span></label>
              <input id="rippleControl" data-optic="ripple" type="range" min="0" max="100" value="28" aria-label="Surface ripple">
            </div>
            <div class="optic-control">
              <label class="optic-label" for="glossControl"><span>Fresnel reflection</span><span id="glossValue">68%</span></label>
              <input id="glossControl" data-optic="gloss" type="range" min="0" max="100" value="68" aria-label="Fresnel reflection">
            </div>
            <div class="studio-readout"><span>REAL-TIME MATERIAL</span><strong id="opticReadout" aria-live="polite">n 1.52&nbsp; · &nbsp;RGB on</strong></div>
          </form>
        </div>
      </div>
    </section>

    <section class="section showpiece-section" id="showpiece" aria-labelledby="showpiece-title">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">Specimen / 02</div>
            <h2 id="showpiece-title">A drop of<br>moving light.</h2>
          </div>
          <p>One small volume, shaped by a moving edge. Change its material and watch the highlight, color and surface respond.</p>
          <span class="section-number">04&nbsp; / &nbsp;05</span>
        </div>
        <div class="showpiece-board reveal">
          <div class="showpiece-stage" id="showpieceStage" data-mode="prism" aria-label="Interactive liquid glass specimen">
            <div class="showpiece-orbit orbit-one"></div>
            <div class="showpiece-orbit orbit-two"></div>
            <div class="showpiece-drop liquid-lens" aria-hidden="true">
              <i class="drop-glint"></i>
              <i class="drop-core"></i>
            </div>
            <div class="showpiece-coordinate">DROP / 02&nbsp;&nbsp;·&nbsp;&nbsp;LIVE SURFACE</div>
          </div>
          <div class="showpiece-controls">
            <div class="card-label">Sculpted glass / 02</div>
            <h3>Turn the light.</h3>
            <p>Choose a surface state. The specimen keeps moving, but the way it catches light changes with you.</p>
            <div class="showpiece-modes" role="group" aria-label="Choose a specimen material">
              <button type="button" data-showpiece-mode="calm" aria-pressed="false"><i></i>Still</button>
              <button type="button" data-showpiece-mode="prism" aria-pressed="true"><i></i>Prism</button>
              <button type="button" data-showpiece-mode="ripple" aria-pressed="false"><i></i>Ripple</button>
            </div>
            <output class="showpiece-readout" id="showpieceReadout" aria-live="polite"><span>LIVE MATERIAL</span><strong>Prism / split spectrum</strong></output>
          </div>
        </div>
      </div>
    </section>

    <section class="section experiment-section" id="experiment" aria-labelledby="experiment-title">
      <div class="wrap">
        <div class="section-head">
          <div>
            <div class="eyebrow">The refraction lab</div>
            <h2 id="experiment-title">Move the<br>light around.</h2>
          </div>
          <p>A small object, floating in a field of color. Drag it with your pointer, or focus it and use the arrow keys.</p>
          <span class="section-number">05&nbsp; / &nbsp;05</span>
        </div>
        <div class="experiment-panel" id="experimentPanel">
          <div class="experiment-copy">
            <div class="card-label">Interactive specimen / 001</div>
            <h3>Nothing stays quite still.</h3>
            <p>Move the glass orb. Watch its light find a new edge.</p>
          </div>
          <div class="orb" id="orb" role="slider" tabindex="0" aria-label="Draggable glowing glass orb" aria-valuetext="Center of the light field" aria-valuemin="0" aria-valuemax="100" aria-valuenow="61"></div>
          <div class="experiment-note">DRAG&nbsp; / &nbsp;OR USE ← ↑ → ↓</div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap footer-inner">
      <div class="footer-brand"><span class="brand-mark" aria-hidden="true" style="display:inline-grid;vertical-align:-7px;margin-right:8px"></span>LIQUID&nbsp; / &nbsp;A STUDY IN LIGHT</div>
      <div class="footer-note">Standalone material study. Snell refraction, Fresnel reflections and RGB dispersion are rendered locally in WebGL.<br>Inspired by Glisse's MIT-licensed glass techniques (Kelvin Zhang, 2026); no package, React runtime or network assets are used.</div>
    </div>
  </footer>

  <script>
    (() => {
      "use strict";

      const root = document.documentElement;
      const body = document.body;
      const desktopFrame = document.getElementById("desktopFrame");
      const panel = document.getElementById("controlPanel");
      const controlToggle = document.getElementById("controlToggle");
      const launcher = document.getElementById("launcher");
      const systemWindow = document.getElementById("systemWindow");
      const toast = document.getElementById("toast");
      const filterScales = new Map();
      const opticState = { bend: 1.2, dispersion: .027, ripple: .0098, gloss: .97 };
      let opticUniforms = null;
      let cueAudioContext = null;
      let ambientResonance = null;
      let refractionStrength = .72;
      let launcherTrigger = null;
      let toastTimer;

      function updateOptics() {
        const values = {};
        document.querySelectorAll("[data-optic]").forEach((input) => {
          values[input.dataset.optic] = Number(input.value);
          input.style.setProperty("--range-progress", input.value + "%");
          document.getElementById(input.dataset.optic + "Value").textContent = input.value + "%";
        });
        opticState.bend = .25 + (values.bend / 100) * 1.25;
        opticState.dispersion = (values.dispersion / 100) * .105;
        opticState.ripple = (values.ripple / 100) * .035;
        opticState.gloss = .15 + (values.gloss / 100) * 1.2;
        const studioLens = document.querySelector(".studio-lens");
        studioLens.style.setProperty("--studio-scale", (.84 + values.bend / 100 * .32).toFixed(3));
        studioLens.style.setProperty("--studio-filter", "saturate(" + (.75 + values.dispersion / 100 * 1.1).toFixed(2) + ") brightness(" + (.9 + values.gloss / 100 * .2).toFixed(2) + ")");
        studioLens.style.setProperty("--studio-cycle", (34 - values.ripple / 100 * 23).toFixed(1) + "s");
        studioLens.style.setProperty("--studio-glow", (28 + values.gloss / 100 * 68).toFixed(0) + "px");
        studioLens.style.setProperty("--studio-gloss", (values.gloss / 100).toFixed(2));
        if (opticUniforms) {
          opticUniforms.gl.uniform1f(opticUniforms.bend, opticState.bend);
          opticUniforms.gl.uniform1f(opticUniforms.dispersion, opticState.dispersion);
          opticUniforms.gl.uniform1f(opticUniforms.ripple, opticState.ripple);
          opticUniforms.gl.uniform1f(opticUniforms.gloss, opticState.gloss);
        }
        document.getElementById("opticReadout").textContent = "n 1.52 · Δλ " + values.dispersion + "%";
      }

      document.querySelectorAll("[data-optic]").forEach((input) => {
        input.addEventListener("input", updateOptics);
      });
      updateOptics();

      function setRefractionStrength(value) {
        refractionStrength = Number(value) / 100;
        filterScales.forEach((channels, surface) => {
          channels.forEach(({ node, scale }) => node.setAttribute("scale", String(scale * refractionStrength)));
          surface.classList.toggle("liquid-lens-disabled", refractionStrength === 0);
        });
      }

      function createLensMap(width, height, radius) {
        const ratio = width / Math.max(height, 1);
        const mapWidth = Math.max(32, Math.round(192 * Math.min(1, ratio)));
        const mapHeight = Math.max(32, Math.round(192 * Math.min(1, 1 / ratio)));
        const canvas = document.createElement("canvas");
        canvas.width = mapWidth;
        canvas.height = mapHeight;
        const context = canvas.getContext("2d", { willReadFrequently: true });
        if (!context) return null;

        const image = context.createImageData(mapWidth, mapHeight);
        const scaleX = mapWidth / width;
        const scaleY = mapHeight / height;
        const corner = Math.min(radius * scaleX, radius * scaleY, mapWidth / 2, mapHeight / 2);
        const band = Math.max(5, Math.min(mapWidth, mapHeight) * .24);
        for (let y = 0; y < mapHeight; y += 1) {
          for (let x = 0; x < mapWidth; x += 1) {
            const px = x + .5;
            const py = y + .5;
            const qx = Math.abs(px - mapWidth / 2) - (mapWidth / 2 - corner);
            const qy = Math.abs(py - mapHeight / 2) - (mapHeight / 2 - corner);
            const outsideX = Math.max(qx, 0);
            const outsideY = Math.max(qy, 0);
            const distance = Math.hypot(outsideX, outsideY) + Math.min(Math.max(qx, qy), 0) - corner;
            let normalX = 0;
            let normalY = 0;
            if (outsideX || outsideY) {
              const magnitude = Math.hypot(outsideX, outsideY) || 1;
              normalX = Math.sign(px - mapWidth / 2) * outsideX / magnitude;
              normalY = Math.sign(py - mapHeight / 2) * outsideY / magnitude;
            } else if (qx > qy) {
              normalX = Math.sign(px - mapWidth / 2);
            } else {
              normalY = Math.sign(py - mapHeight / 2);
            }
            const edge = Math.exp(-Math.abs(distance) / band);
            const offset = (y * mapWidth + x) * 4;
            image.data[offset] = Math.max(0, Math.min(255, 128 + normalX * edge * 116));
            image.data[offset + 1] = Math.max(0, Math.min(255, 128 + normalY * edge * 116));
            image.data[offset + 2] = 128;
            image.data[offset + 3] = 255;
          }
        }
        context.putImageData(image, 0, 0);
        return canvas.toDataURL("image/png");
      }

      function installLiquidGlass() {
        const svgNamespace = "http://www.w3.org/2000/svg";
        const svg = document.createElementNS(svgNamespace, "svg");
        svg.setAttribute("aria-hidden", "true");
        svg.style.cssText = "position:absolute;width:0;height:0;overflow:hidden";
        const defs = document.createElementNS(svgNamespace, "defs");
        svg.appendChild(defs);
        document.body.prepend(svg);

        const selectors = [
          ".topbar", ".system-window", ".dock", ".control-panel", ".launcher",
          ".studio-lens", ".showpiece-drop", ".orb"
        ].join(",");
        const surfaces = new Set(document.querySelectorAll(selectors));
        Array.from(surfaces).forEach((surface, index) => {
          const id = "liquidLens" + index;
          const filter = document.createElementNS(svgNamespace, "filter");
          filter.setAttribute("id", id);
          filter.setAttribute("x", "-0.12");
          filter.setAttribute("y", "-0.12");
          filter.setAttribute("width", "1.24");
          filter.setAttribute("height", "1.24");
          filter.setAttribute("filterUnits", "objectBoundingBox");
          filter.setAttribute("primitiveUnits", "objectBoundingBox");
          const map = document.createElementNS(svgNamespace, "feImage");
          map.setAttribute("x", "0");
          map.setAttribute("y", "0");
          map.setAttribute("width", "1");
          map.setAttribute("height", "1");
          map.setAttribute("preserveAspectRatio", "none");
          map.setAttribute("result", "lensMap");
          const scale = .48;
          filter.appendChild(map);
          const makeChannel = (name, factor, matrix) => {
            const displacement = document.createElementNS(svgNamespace, "feDisplacementMap");
            displacement.setAttribute("in", "SourceGraphic");
            displacement.setAttribute("in2", "lensMap");
            displacement.setAttribute("xChannelSelector", "R");
            displacement.setAttribute("yChannelSelector", "G");
            displacement.setAttribute("scale", String(scale * factor * refractionStrength));
            displacement.setAttribute("result", name + "Warp");
            const color = document.createElementNS(svgNamespace, "feColorMatrix");
            color.setAttribute("in", name + "Warp");
            color.setAttribute("type", "matrix");
            color.setAttribute("values", matrix);
            color.setAttribute("result", name + "Only");
            filter.append(displacement, color);
            return displacement;
          };
          const red = makeChannel("red", 1.34, "1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0");
          const green = makeChannel("green", 1, "0 0 0 0 0  0 1 0 0 0  0 0 0 0 0  0 0 0 1 0");
          const blue = makeChannel("blue", .68, "0 0 0 0 0  0 0 0 0 0  0 0 1 0 0  0 0 0 1 0");
          const redGreen = document.createElementNS(svgNamespace, "feComposite");
          redGreen.setAttribute("in", "redOnly");
          redGreen.setAttribute("in2", "greenOnly");
          redGreen.setAttribute("operator", "arithmetic");
          redGreen.setAttribute("k1", "0");
          redGreen.setAttribute("k2", "1");
          redGreen.setAttribute("k3", "1");
          redGreen.setAttribute("k4", "0");
          redGreen.setAttribute("result", "redGreen");
          const combine = document.createElementNS(svgNamespace, "feComposite");
          combine.setAttribute("in", "redGreen");
          combine.setAttribute("in2", "blueOnly");
          combine.setAttribute("operator", "arithmetic");
          combine.setAttribute("k1", "0");
          combine.setAttribute("k2", "1");
          combine.setAttribute("k3", "1");
          combine.setAttribute("k4", "0");
          filter.append(redGreen, combine);
          defs.appendChild(filter);
          surface.classList.add("liquid-lens");
          surface.style.setProperty("--liquid-filter", "url(#" + id + ")");
          filterScales.set(surface, [
            { node: red, scale: scale * 1.34 },
            { node: green, scale },
            { node: blue, scale: scale * .68 }
          ]);

          const renderMap = () => {
            const bounds = surface.getBoundingClientRect();
            if (bounds.width < 2 || bounds.height < 2) return;
            const computed = getComputedStyle(surface);
            const radius = surface.classList.contains("orb")
              ? Math.min(bounds.width, bounds.height) / 2
              : Number.parseFloat(computed.borderTopLeftRadius) || 0;
            const data = createLensMap(bounds.width, bounds.height, radius);
            if (data) map.setAttribute("href", data);
          };
          renderMap();
          surfaceObserver.observe(surface);
        });
        setRefractionStrength(Number(glassAmount.value));
      }

      const surfaceObserver = new ResizeObserver((entries) => {
        entries.forEach((entry) => {
          const surface = entry.target;
          const filter = surface.style.getPropertyValue("--liquid-filter");
          if (!filter) return;
          const id = filter.slice(filter.indexOf("#") + 1, -1);
          const map = document.querySelector("#" + CSS.escape(id));
          if (!map) return;
          const image = map.querySelector("feImage");
          const bounds = surface.getBoundingClientRect();
          if (bounds.width < 2 || bounds.height < 2) return;
          const computed = getComputedStyle(surface);
          const radius = surface.classList.contains("orb")
            ? Math.min(bounds.width, bounds.height) / 2
            : Number.parseFloat(computed.borderTopLeftRadius) || 0;
          const data = createLensMap(bounds.width, bounds.height, radius);
          if (data) image.setAttribute("href", data);
        });
      });

      function showToast(message) {
        if (document.querySelector('[data-toggle="notifications"]').getAttribute("aria-checked") !== "true") {
          toast.classList.remove("is-visible");
          toast.hidden = true;
          return;
        }
        toast.querySelector("span").textContent = message;
        toast.hidden = false;
        requestAnimationFrame(() => toast.classList.add("is-visible"));
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toast.classList.remove("is-visible");
          setTimeout(() => { toast.hidden = true; }, 250);
        }, 2100);
      }

      function setLauncher(open) {
        const wasOpen = launcher.classList.contains("is-open");
        launcher.classList.toggle("is-open", open);
        launcher.setAttribute("aria-hidden", String(!open));
        if (open) {
          panel.hidden = true;
          controlToggle.setAttribute("aria-expanded", "false");
          launcher.querySelector("button").focus();
        } else if (wasOpen && launcher.contains(document.activeElement) && launcherTrigger) {
          launcherTrigger.focus();
        }
      }

      document.querySelectorAll("[data-open-launcher]").forEach((button) => {
        button.addEventListener("click", () => {
          const opening = !launcher.classList.contains("is-open");
          if (opening) launcherTrigger = button;
          setLauncher(opening);
        });
      });

      controlToggle.addEventListener("click", () => {
        const opening = panel.hidden;
        panel.hidden = !opening;
        controlToggle.setAttribute("aria-expanded", String(opening));
        if (opening) setLauncher(false);
      });

      document.addEventListener("pointerdown", (event) => {
        if (!desktopFrame.contains(event.target)) return;
        if (!panel.hidden && !panel.contains(event.target) && !controlToggle.contains(event.target)) {
          panel.hidden = true;
          controlToggle.setAttribute("aria-expanded", "false");
        }
        if (launcher.classList.contains("is-open") && !launcher.contains(event.target) && !event.target.closest("[data-open-launcher]")) setLauncher(false);
      });

      document.addEventListener("keydown", (event) => {
        if (event.key === "Escape") {
          setLauncher(false);
          if (!panel.hidden && panel.contains(document.activeElement)) controlToggle.focus();
          panel.hidden = true;
          controlToggle.setAttribute("aria-expanded", "false");
        }
      });

      const appMessages = {
        Gallery: ["Gallery", "A field of found light", "Collected colors, little scenes, and the things worth keeping."],
        Notes: ["Notes", "Thoughts, held lightly.", "A quiet place for a passing idea, before it finds its shape."],
        Settings: ["Settings", "Make this space yours.", "Tune the room, soften the light, and settle into your own rhythm."],
        Focus: ["Focus", "One thing at a time.", "The outside world can wait a little while."],
        Music: ["Music", "A softer soundtrack.", "Something gentle for whatever comes next."],
        Weather: ["Weather", "A little sky, indoors.", "Somewhere between clear skies and a passing daydream."],
        Files: ["Files", "Everything, in its place.", "Small things, gathered carefully, ready when you are."],
        Lab: ["Material Lab", "Light, under observation.", "A few experiments in color, surface, and the space between."]
      };

      document.querySelectorAll("[data-open-app]").forEach((button) => {
        button.addEventListener("click", () => {
          const app = button.dataset.openApp;
          const content = appMessages[app] || appMessages.Gallery;
          document.getElementById("windowTitle").textContent = content[0];
          document.getElementById("windowHeading").textContent = content[1];
          document.getElementById("windowDescription").textContent = content[2];
          systemWindow.classList.remove("is-minimized");
          setLauncher(false);
          panel.hidden = true;
          controlToggle.setAttribute("aria-expanded", "false");
          showToast(app + " is ready when you are.");
        });
      });

      document.querySelectorAll("[data-minimize-window]").forEach((button) => {
        button.addEventListener("click", () => {
          systemWindow.classList.toggle("is-minimized");
          showToast(systemWindow.classList.contains("is-minimized") ? "Overview tucked away." : "Overview is back.");
        });
      });

      document.getElementById("overviewButton").addEventListener("click", () => {
        document.getElementById("materials").scrollIntoView({ behavior: "smooth" });
      });
      document.querySelector("[data-scroll-experiment]").addEventListener("click", () => {
        document.getElementById("experiment").scrollIntoView({ behavior: "smooth" });
      });

      const toggleUpdates = {
        wifi(checked) {
          document.getElementById("wifiLabel").textContent = checked ? "Connected · Liquid-5G" : "Disconnected";
          document.getElementById("wifiStatus").textContent = checked ? "◔" : "◌";
          document.getElementById("wifiStatus").setAttribute("aria-label", checked ? "Wi-Fi connected" : "Wi-Fi disconnected");
          showToast(checked ? "Connected to Liquid-5G." : "Wi-Fi is off.");
        },
        focus(checked) {
          document.getElementById("focusLabel").textContent = checked ? "A little space to breathe" : "Stay in the moment";
          document.getElementById("focusMetric").textContent = checked ? "Quiet" : "Open";
          document.getElementById("windowStatus").textContent = checked ? "A quieter kind of now" : "Everything is in its place";
          showToast(checked ? "Focus is on. The world can wait." : "Focus is off. Welcome back.");
        },
        notifications(checked) {
          document.getElementById("notificationLabel").textContent = checked ? "A little signal from outside" : "All quiet for now";
          if (!checked) {
            toast.classList.remove("is-visible");
            toast.hidden = true;
          } else {
            showToast("Notifications are back on.");
          }
        }
      };

      document.querySelectorAll("[data-toggle]").forEach((button) => {
        button.addEventListener("click", () => {
          const checked = button.getAttribute("aria-checked") !== "true";
          button.setAttribute("aria-checked", String(checked));
          toggleUpdates[button.dataset.toggle](checked);
        });
        button.addEventListener("keydown", (event) => {
          if (event.key === " " || event.key === "Enter") {
            event.preventDefault();
            button.click();
          }
        });
      });

      const brightness = document.getElementById("brightness");
      brightness.addEventListener("input", () => {
        const value = Number(brightness.value);
        root.style.setProperty("--brightness", String(value / 82));
        document.getElementById("brightnessOutput").value = value + "%";
      });

      const glassAmount = document.getElementById("glassAmount");
      glassAmount.addEventListener("input", () => {
        const value = Number(glassAmount.value);
        root.style.setProperty("--glass-blur", (value * .28) + "px");
        document.getElementById("glassOutput").value = value + "%";
        body.classList.toggle("no-glass", value === 0);
        setRefractionStrength(value);
      });
      installLiquidGlass();

      const hue = document.getElementById("hue");
      hue.addEventListener("input", () => {
        const value = Number(hue.value);
        root.style.setProperty("--hue", value + "deg");
        document.getElementById("hueOutput").value = value + "°";
      });

      document.querySelectorAll("[data-accent]").forEach((button) => {
        button.addEventListener("click", () => {
          const color = button.dataset.accent;
          root.style.setProperty("--accent", color);
          const rgb = color.match(/[0-9a-f]{2}/gi).map((part) => parseInt(part, 16)).join(", ");
          root.style.setProperty("--accent-rgb", rgb);
          document.querySelectorAll("[data-accent]").forEach((swatch) => swatch.setAttribute("aria-pressed", String(swatch === button)));
        });
      });

      document.querySelectorAll("[data-pulse]").forEach((button) => {
        button.addEventListener("click", () => {
          button.setAttribute("aria-pressed", String(button.getAttribute("aria-pressed") !== "true"));
          showToast("A little light, just for you.");
        });
      });
      document.querySelectorAll(".segmented button").forEach((button) => {
        button.addEventListener("click", () => {
          document.querySelectorAll(".segmented button").forEach((choice) => choice.setAttribute("aria-pressed", String(choice === button)));
          showToast(button.textContent + " light selected.");
        });
      });
      document.querySelectorAll("[data-rail]").forEach((button) => {
        button.addEventListener("click", () => {
          const enabled = button.getAttribute("aria-pressed") !== "true";
          const state = document.getElementById("materialActionState");
          const card = button.closest(".component-card");
          button.setAttribute("aria-pressed", String(enabled));
          if (button.dataset.rail === "save") {
            button.textContent = enabled ? "♥" : "♡";
            button.setAttribute("aria-label", enabled ? "Remove saved material" : "Save material");
            card.classList.toggle("is-saved", enabled);
            state.textContent = enabled ? "Saved to your materials." : "Removed from saved materials.";
            showToast(state.textContent);
            return;
          }
          button.textContent = enabled ? "◗" : "◖";
          button.setAttribute("aria-label", enabled ? "Turn sound cue off" : "Play a glass sound cue");
          const playing = card.querySelector("[data-play]").getAttribute("aria-pressed") === "true";
          card.classList.toggle("sound-active", enabled || playing);
          if (!enabled) {
            state.textContent = "Glass sound cue is off.";
            return;
          }
          state.textContent = "A soft glass note, just for you.";
          playGlassCue().then((played) => {
            if (played) {
              showToast("A soft glass note, just for you.");
            } else {
              button.setAttribute("aria-pressed", "false");
              button.textContent = "◖";
              button.setAttribute("aria-label", "Play a glass sound cue");
              card.classList.toggle("sound-active", card.querySelector("[data-play]").getAttribute("aria-pressed") === "true");
              state.textContent = "Sound is unavailable in this browser.";
            }
          }).catch((error) => {
            console.error("LIQUID: Could not play the glass sound cue.", error);
            button.setAttribute("aria-pressed", "false");
            button.textContent = "◖";
            button.setAttribute("aria-label", "Play a glass sound cue");
            card.classList.toggle("sound-active", card.querySelector('[data-rail="sound"]').getAttribute("aria-pressed") === "true");
            state.textContent = "Sound could not start. Try again.";
          });
        });
      });
      function playGlassCue() {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return Promise.resolve(false);
        cueAudioContext = cueAudioContext || new AudioContextClass();
        const startNote = () => {
          const now = cueAudioContext.currentTime;
          const oscillator = cueAudioContext.createOscillator();
          const gain = cueAudioContext.createGain();
          oscillator.type = "sine";
          oscillator.frequency.setValueAtTime(660, now);
          oscillator.frequency.exponentialRampToValueAtTime(440, now + .42);
          gain.gain.setValueAtTime(.0001, now);
          gain.gain.exponentialRampToValueAtTime(.032, now + .025);
          gain.gain.exponentialRampToValueAtTime(.0001, now + .48);
          oscillator.connect(gain);
          gain.connect(cueAudioContext.destination);
          oscillator.start(now);
          oscillator.stop(now + .5);
          return true;
        };
        return (cueAudioContext.state === "suspended" ? cueAudioContext.resume() : Promise.resolve()).then(startNote);
      }
      function toggleGlassResonance(playing) {
        if (!playing) {
          if (!ambientResonance) return Promise.resolve(true);
          const now = cueAudioContext.currentTime;
          ambientResonance.envelope.gain.cancelScheduledValues(now);
          ambientResonance.envelope.gain.setTargetAtTime(.0001, now, .12);
          ambientResonance.oscillators.forEach((oscillator) => oscillator.stop(now + .7));
          ambientResonance = null;
          return Promise.resolve(true);
        }
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return Promise.resolve(false);
        cueAudioContext = cueAudioContext || new AudioContextClass();
        const startResonance = () => {
          if (ambientResonance) return true;
          const now = cueAudioContext.currentTime;
          const envelope = cueAudioContext.createGain();
          envelope.gain.setValueAtTime(.0001, now);
          envelope.gain.exponentialRampToValueAtTime(.008, now + .9);
          envelope.connect(cueAudioContext.destination);
          const oscillators = [196, 293.66, 392].map((frequency, index) => {
            const oscillator = cueAudioContext.createOscillator();
            const voice = cueAudioContext.createGain();
            oscillator.type = "sine";
            oscillator.frequency.setValueAtTime(frequency, now);
            voice.gain.setValueAtTime([.58, .28, .14][index], now);
            oscillator.connect(voice);
            voice.connect(envelope);
            oscillator.start(now);
            return oscillator;
          });
          ambientResonance = { envelope, oscillators };
          return true;
        };
        return (cueAudioContext.state === "suspended" ? cueAudioContext.resume() : Promise.resolve()).then(startResonance);
      }
      document.querySelector("[data-play]").addEventListener("click", (event) => {
        const button = event.currentTarget;
        const playing = button.getAttribute("aria-pressed") !== "true";
        button.setAttribute("aria-pressed", String(playing));
        button.textContent = playing ? "Ⅱ" : "▶";
        button.setAttribute("aria-label", playing ? "Pause ambient glass resonance" : "Play ambient glass resonance");
        const state = document.getElementById("materialActionState");
        toggleGlassResonance(playing).then((started) => {
          if (!started) {
            button.setAttribute("aria-pressed", "false");
            button.textContent = "▶";
            button.setAttribute("aria-label", "Play ambient glass resonance");
            state.textContent = "Sound is unavailable in this browser.";
            return;
          }
          const soundCueEnabled = document.querySelector('[data-rail="sound"]').getAttribute("aria-pressed") === "true";
          button.closest(".component-card").classList.toggle("sound-active", playing || soundCueEnabled);
          state.textContent = playing ? "A soft glass resonance is playing." : "Paused for a breath.";
          showToast(state.textContent);
        }).catch((error) => {
          console.error("LIQUID: Could not change the glass resonance.", error);
          button.setAttribute("aria-pressed", "false");
          button.textContent = "▶";
          button.setAttribute("aria-label", "Play ambient glass resonance");
          const soundCueEnabled = document.querySelector('[data-rail="sound"]').getAttribute("aria-pressed") === "true";
          button.closest(".component-card").classList.toggle("sound-active", soundCueEnabled);
          state.textContent = "Sound could not start. Try again.";
        });
      });
      document.querySelectorAll("[data-showpiece-mode]").forEach((button) => {
        button.addEventListener("click", () => {
          const stage = document.getElementById("showpieceStage");
          const readout = document.querySelector("#showpieceReadout strong");
          const material = button.dataset.showpieceMode;
          const labels = { calm: "Still / soft focus", prism: "Prism / split spectrum", ripple: "Ripple / quicksilver" };
          stage.dataset.mode = material;
          document.querySelectorAll("[data-showpiece-mode]").forEach((choice) => {
            choice.setAttribute("aria-pressed", String(choice === button));
          });
          readout.textContent = labels[material];
        });
      });
      const showpieceStage = document.getElementById("showpieceStage");
      showpieceStage.addEventListener("pointermove", (event) => {
        const bounds = showpieceStage.getBoundingClientRect();
        const x = (event.clientX - bounds.left) / bounds.width - .5;
        const y = (event.clientY - bounds.top) / bounds.height - .5;
        showpieceStage.style.setProperty("--showpiece-x", (x * 26).toFixed(1) + "px");
        showpieceStage.style.setProperty("--showpiece-y", (y * 22).toFixed(1) + "px");
      }, { passive: true });
      showpieceStage.addEventListener("pointerleave", () => {
        showpieceStage.style.setProperty("--showpiece-x", "0px");
        showpieceStage.style.setProperty("--showpiece-y", "0px");
      });

      const windowHandle = document.getElementById("windowHandle");
      let drag = null;
      let lightFrame = 0;
      desktopFrame.addEventListener("pointermove", (event) => {
        if (lightFrame) return;
        lightFrame = requestAnimationFrame(() => {
          lightFrame = 0;
          const windowRect = systemWindow.getBoundingClientRect();
          const x = Math.max(0, Math.min(100, (event.clientX - windowRect.left) / windowRect.width * 100));
          const y = Math.max(0, Math.min(100, (event.clientY - windowRect.top) / windowRect.height * 100));
          systemWindow.style.setProperty("--light-x", x + "%");
          systemWindow.style.setProperty("--light-y", y + "%");
        });
      }, { passive: true });

      document.querySelectorAll(".component-card").forEach((card) => {
        card.addEventListener("pointermove", (event) => {
          const rect = card.getBoundingClientRect();
          card.style.setProperty("--light-x", ((event.clientX - rect.left) / rect.width * 100) + "%");
          card.style.setProperty("--light-y", ((event.clientY - rect.top) / rect.height * 100) + "%");
        }, { passive: true });
      });

      windowHandle.addEventListener("pointerdown", (event) => {
        if (event.target.closest("button")) return;
        const rect = systemWindow.getBoundingClientRect();
        const frame = desktopFrame.getBoundingClientRect();
        drag = { id: event.pointerId, x: event.clientX - rect.left, y: event.clientY - rect.top, frame };
        windowHandle.setPointerCapture(event.pointerId);
      });
      windowHandle.addEventListener("pointermove", (event) => {
        if (!drag || drag.id !== event.pointerId) return;
        const left = Math.max(12, Math.min(drag.frame.width - systemWindow.offsetWidth - 12, event.clientX - drag.frame.left - drag.x));
        const top = Math.max(48, Math.min(drag.frame.height - systemWindow.offsetHeight - 80, event.clientY - drag.frame.top - drag.y));
        systemWindow.style.left = left + "px";
        systemWindow.style.top = top + "px";
        systemWindow.style.transform = "none";
      });
      const stopDragging = () => { drag = null; };
      windowHandle.addEventListener("pointerup", stopDragging);
      windowHandle.addEventListener("pointercancel", stopDragging);

      const orb = document.getElementById("orb");
      const experiment = document.getElementById("experimentPanel");
      let orbDrag = false;
      function moveOrb(clientX, clientY) {
        const bounds = experiment.getBoundingClientRect();
        const pad = 76;
        const x = Math.max(pad, Math.min(bounds.width - pad, clientX - bounds.left));
        const y = Math.max(pad, Math.min(bounds.height - pad, clientY - bounds.top));
        const xp = x / bounds.width * 100;
        const yp = y / bounds.height * 100;
        orb.style.left = xp + "%";
        orb.style.top = yp + "%";
        orb.setAttribute("aria-valuenow", String(Math.round(xp)));
        orb.setAttribute("aria-valuetext", Math.round(xp) + "% across the light field");
      }
      orb.addEventListener("pointerdown", (event) => {
        orbDrag = true;
        orb.setPointerCapture(event.pointerId);
      });
      orb.addEventListener("pointermove", (event) => {
        if (orbDrag) moveOrb(event.clientX, event.clientY);
      });
      orb.addEventListener("pointerup", () => { orbDrag = false; });
      orb.addEventListener("pointercancel", () => { orbDrag = false; });
      orb.addEventListener("keydown", (event) => {
        const directions = { ArrowLeft: [-2, 0], ArrowRight: [2, 0], ArrowUp: [0, -2], ArrowDown: [0, 2] };
        if (!directions[event.key]) return;
        event.preventDefault();
        const bounds = experiment.getBoundingClientRect();
        const rect = orb.getBoundingClientRect();
        moveOrb(rect.left + rect.width / 2 + directions[event.key][0] / 100 * bounds.width, rect.top + rect.height / 2 + directions[event.key][1] / 100 * bounds.height);
      });

      function updateClock() {
        const now = new Date();
        document.getElementById("clock").textContent = now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", hour12: false });
      }
      updateClock();
      setInterval(updateClock, 30000);

      if ("IntersectionObserver" in window) {
        body.classList.add("enhanced-motion");
        const revealObserver = new IntersectionObserver((entries, observer) => {
          entries.forEach((entry) => {
            if (!entry.isIntersecting) return;
            entry.target.classList.add("is-visible");
            observer.unobserve(entry.target);
          });
        }, { threshold: 0.12, rootMargin: "0px 0px -36px 0px" });
        document.querySelectorAll(".section-head, .desktop-frame, .component-card, .studio-board, .showpiece-board, .experiment-panel").forEach((element) => {
          element.classList.add("reveal");
          revealObserver.observe(element);
        });
      }

      // The fragment shader samples the live scene through an analytic glass
      // surface, using Snell refraction, Fresnel reflections and RGB dispersion.
      const canvas = document.getElementById("heroCanvas");
      const gl = canvas.getContext("webgl", { alpha: false, antialias: false, preserveDrawingBuffer: false });
      const scene = document.createElement("canvas");
      const sceneCtx = scene.getContext("2d", { alpha: false });
      if (!gl || !sceneCtx) {
        canvas.hidden = true;
        console.warn("LIQUID: GPU refraction is unavailable; using the CSS glass fallback.");
        return;
      }

      const vertexSource = `
        attribute vec2 aPosition;
        varying vec2 vUv;
        void main() {
          vUv = aPosition * 0.5 + 0.5;
          gl_Position = vec4(aPosition, 0.0, 1.0);
        }
      `;
      const fragmentSource = `
        #ifdef GL_FRAGMENT_PRECISION_HIGH
          precision highp float;
        #else
          precision mediump float;
        #endif
        uniform sampler2D uScene;
        uniform vec2 uLensCenter;
        uniform vec2 uLensRadius;
        uniform float uTime;
        uniform float uBend;
        uniform float uDispersion;
        uniform float uRipple;
        uniform float uGloss;
        varying vec2 vUv;

        void main() {
          vec3 original = texture2D(uScene, vUv).rgb;
          vec2 point = (vUv - uLensCenter) / uLensRadius;
          float radius = length(point);
          if (radius >= 1.0) {
            gl_FragColor = vec4(original, 1.0);
            return;
          }

          vec2 ripple = uRipple * vec2(
            sin(point.y * 10.0 + uTime * 1.15),
            cos(point.x * 9.0 - uTime * 0.9)
          ) * (1.0 - radius);
          point += ripple;
          radius = length(point);
          float dome = sqrt(max(0.001, 1.0 - dot(point, point)));
          vec3 normal = normalize(vec3(point * 0.88, dome));
          vec3 incident = vec3(0.0, 0.0, -1.0);

          vec3 redRay = refract(incident, normal, 0.676);
          vec3 greenRay = refract(incident, normal, 0.667);
          vec3 blueRay = refract(incident, normal, 0.658);
          // A convex water-glass surface thickens toward its center and bends
          // each wavelength by a slightly different amount.
          float opticalThickness = 0.42 + 0.86 * dome;
          vec2 glassDepth = uLensRadius * uBend * opticalThickness;
          vec2 redOffset = redRay.xy * glassDepth;
          vec2 greenOffset = greenRay.xy * glassDepth;
          vec2 blueOffset = blueRay.xy * glassDepth;

          // Dispersion grows toward the grazing-angle rim, like a real lens.
          float edgeDispersion = pow(radius, 2.25) * (0.48 + 0.72 * (1.0 - dome));
          vec2 spectralSplit = normal.xy * uLensRadius * uDispersion * edgeDispersion;
          float wave = sin(point.x * 15.0 + point.y * 8.0 + uTime * 1.15)
                     * cos(point.y * 13.0 - uTime * 0.86);
          vec2 microBend = normal.xy * wave * uRipple * uLensRadius * pow(radius, 1.6);

          vec2 redUv = clamp(vUv + redOffset + spectralSplit + microBend, 0.0, 1.0);
          vec2 greenUv = clamp(vUv + greenOffset + microBend * 0.72, 0.0, 1.0);
          vec2 blueUv = clamp(vUv + blueOffset - spectralSplit + microBend * 0.48, 0.0, 1.0);
          vec3 redSample = texture2D(uScene, redUv).rgb;
          vec3 greenSample = texture2D(uScene, greenUv).rgb;
          vec3 blueSample = texture2D(uScene, blueUv).rgb;
          vec3 color = vec3(redSample.r, greenSample.g, blueSample.b);
          float fresnel = 0.04 + 0.96 * pow(1.0 - dome, 5.0);
          float rim = exp(-pow((radius - 0.985) / 0.014, 2.0));
          float innerRim = exp(-pow((radius - 0.91) / 0.045, 2.0));
          vec3 lightDirection = normalize(vec3(-0.46 + sin(uTime * 0.22) * 0.12, 0.68, 0.58));
          vec3 viewDirection = vec3(0.0, 0.0, 1.0);
          float specular = pow(max(dot(reflect(-lightDirection, normal), viewDirection), 0.0), 92.0);
          float softbox = pow(max(1.0 - length((point - vec2(-0.36, 0.5)) * vec2(1.3, 0.78)), 0.0), 18.0);
          float movingCaustic = pow(max(1.0 - abs(point.x + point.y * 0.34 + 0.38 + sin(uTime * 0.35) * 0.04), 0.0), 25.0);
          float innerReflection = pow(max(1.0 - abs(point.x * 0.82 - point.y * 0.38 + 0.58 + sin(uTime * 0.28) * 0.06), 0.0), 34.0) * (1.0 - radius * 0.35);
          float fringe = smoothstep(0.72, 0.995, radius) * uDispersion;

          color *= 1.0 - fresnel * 0.24;
          color += vec3(0.42, 0.63, 1.0) * fresnel * 0.31;
          color += vec3(0.35, 0.82, 1.0) * rim * 0.92;
          color += vec3(0.83, 0.49, 1.0) * innerRim * 0.17;
          color += vec3(1.0, 0.97, 0.92) * uGloss * (specular * 0.95 + softbox * 0.34);
          color += vec3(0.34, 0.79, 1.0) * movingCaustic * uGloss * 0.24;
          color += vec3(0.95, 0.42, 0.18) * innerReflection * uGloss * 0.07;
          color += vec3(0.24, 0.12, 0.42) * fringe * 0.16;
          gl_FragColor = vec4(color, 1.0);
        }
      `;

      function compileShader(type, source) {
        const shader = gl.createShader(type);
        if (!shader) return null;
        gl.shaderSource(shader, source);
        gl.compileShader(shader);
        if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
          console.warn("LIQUID: Refraction shader could not compile.", gl.getShaderInfoLog(shader));
          gl.deleteShader(shader);
          return null;
        }
        return shader;
      }

      const vertexShader = compileShader(gl.VERTEX_SHADER, vertexSource);
      const fragmentShader = compileShader(gl.FRAGMENT_SHADER, fragmentSource);
      const program = gl.createProgram();
      if (!vertexShader || !fragmentShader || !program) {
        canvas.hidden = true;
        return;
      }
      gl.attachShader(program, vertexShader);
      gl.attachShader(program, fragmentShader);
      gl.linkProgram(program);
      gl.deleteShader(vertexShader);
      gl.deleteShader(fragmentShader);
      if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
        console.warn("LIQUID: Refraction program could not link.", gl.getProgramInfoLog(program));
        gl.deleteProgram(program);
        canvas.hidden = true;
        return;
      }

      const vertices = gl.createBuffer();
      const texture = gl.createTexture();
      if (!vertices || !texture) {
        canvas.hidden = true;
        console.warn("LIQUID: GPU resources could not be allocated; using the CSS glass fallback.");
        return;
      }
      gl.useProgram(program);
      gl.bindBuffer(gl.ARRAY_BUFFER, vertices);
      gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 1, -1, -1, 1, 1, 1]), gl.STATIC_DRAW);
      const position = gl.getAttribLocation(program, "aPosition");
      gl.enableVertexAttribArray(position);
      gl.vertexAttribPointer(position, 2, gl.FLOAT, false, 0, 0);
      gl.activeTexture(gl.TEXTURE0);
      gl.bindTexture(gl.TEXTURE_2D, texture);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
      gl.uniform1i(gl.getUniformLocation(program, "uScene"), 0);
      const lensCenterUniform = gl.getUniformLocation(program, "uLensCenter");
      const lensRadiusUniform = gl.getUniformLocation(program, "uLensRadius");
      const timeUniform = gl.getUniformLocation(program, "uTime");
      const bendUniform = gl.getUniformLocation(program, "uBend");
      const dispersionUniform = gl.getUniformLocation(program, "uDispersion");
      const rippleUniform = gl.getUniformLocation(program, "uRipple");
      const glossUniform = gl.getUniformLocation(program, "uGloss");
      opticUniforms = { gl, bend: bendUniform, dispersion: dispersionUniform, ripple: rippleUniform, gloss: glossUniform };
      updateOptics();

      let canvasWidth = 0;
      let canvasHeight = 0;
      let sceneDirty = true;
      let textureDirty = true;
      let pixelRatio = 1;
      let lastPaint = 0;
      let visible = false;
      let animationRunning = false;
      let animationFrame = 0;
      let pointerX = 0;
      let pointerY = 0;

      function resizeCanvas() {
        const rect = canvas.getBoundingClientRect();
        pixelRatio = Math.min(window.devicePixelRatio || 1, 1.25, 1050 / Math.max(rect.width, 1));
        canvasWidth = Math.max(1, Math.round(rect.width * pixelRatio));
        canvasHeight = Math.max(1, Math.round(rect.height * pixelRatio));
        canvas.width = canvasWidth;
        canvas.height = canvasHeight;
        scene.width = canvasWidth;
        scene.height = canvasHeight;
        gl.viewport(0, 0, canvasWidth, canvasHeight);
        sceneDirty = true;
        textureDirty = true;
      }

      function paintScene(time) {
        const w = canvasWidth;
        const h = canvasHeight;
        const t = time * .00012;
        sceneCtx.fillStyle = "#090a12";
        sceneCtx.fillRect(0, 0, w, h);
        const glow = sceneCtx.createRadialGradient(w * (.69 + Math.sin(t) * .035), h * (.47 + Math.cos(t * .7) * .035), w * .015, w * .67, h * .49, w * .55);
        glow.addColorStop(0, "rgba(133,105,234,.36)");
        glow.addColorStop(.38, "rgba(72,73,147,.18)");
        glow.addColorStop(.75, "rgba(28,85,103,.12)");
        glow.addColorStop(1, "rgba(9,10,18,0)");
        sceneCtx.fillStyle = glow;
        sceneCtx.fillRect(0, 0, w, h);
        const cool = sceneCtx.createRadialGradient(w * .25, h * .87, 0, w * .25, h * .87, w * .36);
        cool.addColorStop(0, "rgba(35,154,180,.21)");
        cool.addColorStop(1, "rgba(9,10,18,0)");
        sceneCtx.fillStyle = cool;
        sceneCtx.fillRect(0, 0, w, h);
        const rose = sceneCtx.createRadialGradient(w * .56, h * (.52 + Math.sin(t * .7) * .035), 0, w * .56, h * .52, w * .23);
        rose.addColorStop(0, "rgba(226,99,190,.18)");
        rose.addColorStop(1, "rgba(9,10,18,0)");
        sceneCtx.fillStyle = rose;
        sceneCtx.fillRect(0, 0, w, h);
        sceneCtx.lineWidth = 1;
        sceneCtx.strokeStyle = "rgba(214,207,255,.13)";
        for (let i = 0; i < 7; i++) {
          sceneCtx.beginPath();
          sceneCtx.ellipse(w * (.75 + Math.sin(t * .35) * .01), h * .5, w * (.09 + i * .048), h * (.15 + i * .048), -.28 + i * .018 + Math.sin(t * .25) * .012, 0, Math.PI * 2);
          sceneCtx.stroke();
        }
        sceneCtx.strokeStyle = "rgba(255,255,255,.055)";
        const step = Math.max(30, Math.round(54 * pixelRatio));
        for (let x = 0; x < w; x += step) {
          sceneCtx.beginPath();
          sceneCtx.moveTo(x, 0);
          sceneCtx.lineTo(x, h);
          sceneCtx.stroke();
        }
        for (let y = 0; y < h; y += step) {
          sceneCtx.beginPath();
          sceneCtx.moveTo(0, y);
          sceneCtx.lineTo(w, y);
          sceneCtx.stroke();
        }
        const stars = [[.81,.22,1.2],[.91,.37,.8],[.59,.23,.7],[.73,.79,.9],[.88,.75,.6],[.48,.65,.7],[.96,.6,1]];
        for (const [x, y, r] of stars) {
          const twinkle = .45 + .5 * Math.sin(time * .001 + x * 17);
          sceneCtx.beginPath();
          sceneCtx.fillStyle = "rgba(240,235,255," + (twinkle * .72) + ")";
          sceneCtx.arc(w * x + Math.sin(t + x) * 5 * pixelRatio, h * y, r * pixelRatio, 0, Math.PI * 2);
          sceneCtx.fill();
        }
        sceneCtx.strokeStyle = "rgba(214,207,255,.19)";
        sceneCtx.lineWidth = 1.2 * pixelRatio;
        sceneCtx.beginPath();
        sceneCtx.moveTo(w * .69, h * .1);
        sceneCtx.bezierCurveTo(w * .92, h * .31, w * .64, h * .66, w * .86, h * .91);
        sceneCtx.stroke();
      }

      function renderRefraction(time) {
        if (sceneDirty) {
          paintScene(time);
          sceneDirty = false;
          textureDirty = true;
        }
        const w = canvasWidth;
        const h = canvasHeight;
        const radius = Math.max(94, Math.min(w * .21, h * .35, 290 * pixelRatio));
        const mobile = window.innerWidth < 560;
        const centerX = w * (mobile ? .77 : .76) + pointerX * w * .045;
        const centerY = h * .51 + pointerY * h * .06;
        gl.activeTexture(gl.TEXTURE0);
        gl.bindTexture(gl.TEXTURE_2D, texture);
        if (textureDirty) {
          gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, scene);
          textureDirty = false;
        }
        gl.uniform2f(lensCenterUniform, centerX / w, 1 - centerY / h);
        gl.uniform2f(lensRadiusUniform, radius / w, radius * 1.12 / h);
        gl.uniform1f(timeUniform, time * 0.001);
        gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
      }

      function stopAnimation() {
        if (!animationRunning) return;
        cancelAnimationFrame(animationFrame);
        animationRunning = false;
      }

      function startAnimation() {
        if (animationRunning || !visible || document.hidden) return;
        animationRunning = true;
        animationFrame = requestAnimationFrame(animate);
      }

      const observer = new IntersectionObserver((entries) => {
        visible = entries[0].isIntersecting;
        if (visible) startAnimation();
        else stopAnimation();
      });
      observer.observe(canvas);
      document.addEventListener("visibilitychange", () => {
        if (document.hidden) stopAnimation();
        else startAnimation();
      });
      const hero = document.querySelector(".hero");
      hero.addEventListener("pointermove", (event) => {
        const rect = hero.getBoundingClientRect();
        pointerX = (event.clientX - (rect.left + rect.width * .76)) / rect.width;
        pointerY = (event.clientY - (rect.top + rect.height * .5)) / rect.height;
      }, { passive: true });
      hero.addEventListener("pointerleave", () => { pointerX = 0; pointerY = 0; });
      window.addEventListener("resize", resizeCanvas, { passive: true });
      resizeCanvas();

      function animate(now) {
        if (!visible || document.hidden) {
          stopAnimation();
          return;
        }
        animationFrame = requestAnimationFrame(animate);
        if (now - lastPaint >= 33) {
          lastPaint = now;
          renderRefraction(now);
        }
      }
    })();
  </script>
  <script>
    (() => {
      const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
      if (reduceMotion) return;
      const finePointer = window.matchMedia("(hover: hover) and (pointer: fine)").matches;
      const cards = [...document.querySelectorAll(".component-card")];
      if (finePointer) {
        cards.forEach((card) => {
          let frame = 0;
          card.addEventListener("pointermove", (event) => {
            if (frame) return;
            frame = requestAnimationFrame(() => {
              frame = 0;
              const rect = card.getBoundingClientRect();
              const x = (event.clientX - rect.left) / rect.width;
              const y = (event.clientY - rect.top) / rect.height;
              card.style.setProperty("--tilt-x", ((x - .5) * 7).toFixed(2) + "deg");
              card.style.setProperty("--tilt-y", ((.5 - y) * 7).toFixed(2) + "deg");
            });
          }, { passive: true });
          card.addEventListener("pointerenter", () => card.classList.add("is-tilting"));
          card.addEventListener("pointerleave", () => {
            card.classList.remove("is-tilting");
            card.style.setProperty("--tilt-x", "0deg");
            card.style.setProperty("--tilt-y", "0deg");
          });
        });
      }
      const stage = document.getElementById("showpieceStage");
      const drop = stage?.querySelector(".showpiece-drop");
      if (!stage || !drop) return;
      let frame = 0;
      stage.addEventListener("pointermove", (event) => {
        if (frame) return;
        frame = requestAnimationFrame(() => {
          frame = 0;
          const rect = stage.getBoundingClientRect();
          const x = (event.clientX - rect.left) / rect.width;
          const y = (event.clientY - rect.top) / rect.height;
          stage.style.setProperty("--stage-light-x", (x * 100).toFixed(1) + "%");
          stage.style.setProperty("--stage-light-y", (y * 100).toFixed(1) + "%");
          drop.style.setProperty("--liquid-rotate", (((x - .5) * 9)).toFixed(2) + "deg");
        });
      }, { passive: true });
      stage.addEventListener("pointerleave", () => {
        stage.style.setProperty("--stage-light-x", "50%");
        stage.style.setProperty("--stage-light-y", "50%");
        drop.style.setProperty("--liquid-rotate", "0deg");
      });
    })();
  </script>
  <script>
    (() => {
      const root = document.documentElement;
      let frame = 0;
      const updateProgress = () => {
        if (frame) return;
        frame = requestAnimationFrame(() => {
          frame = 0;
          const distance = document.documentElement.scrollHeight - window.innerHeight;
          root.style.setProperty("--page-progress", distance > 0 ? String(window.scrollY / distance) : "0");
        });
      };
      window.addEventListener("scroll", updateProgress, { passive: true });
      window.addEventListener("resize", updateProgress, { passive: true });
      updateProgress();
    })();
  </script>
  <script>
    (() => {
      if (!("IntersectionObserver" in window)) return;
      const targets = document.querySelectorAll(".hero, main > .section");
      const ambientObserver = new IntersectionObserver((entries) => {
        entries.forEach((entry) => entry.target.classList.toggle("is-offscreen", !entry.isIntersecting));
      }, { rootMargin: "140px 0px" });
      targets.forEach((section) => ambientObserver.observe(section));
    })();
  </script>
</body>
</html>














