<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Giáng Sinh A4K67 🎄</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,500;0,600;0,700;0,800;0,900;1,500;1,600&family=Chakra+Petch:wght@600;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%; background: #030712; overflow: hidden;
      font-family: 'Be Vietnam Pro', system-ui, -apple-system, sans-serif;
      user-select: none; touch-action: manipulation; color: #fff;
    }

    /* 1. MÀN HÌNH HỘP QUÀ */
    #giftScreen {
      position: fixed; inset: 0; z-index: 100; padding: 24px; text-align: center;
      display: flex; flex-direction: column; align-items: center; justify-content: center; overflow: hidden;
      background:
        radial-gradient(ellipse 80% 55% at 50% 10%, rgba(16,185,129,.24), transparent 65%),
        radial-gradient(ellipse 65% 50% at 85% 20%, rgba(244,63,94,.18), transparent 60%),
        radial-gradient(circle at 50% 55%, #12284e 0%, #060d1f 58%, #02050c 100%);
      transition: opacity .75s cubic-bezier(.22,1,.36,1), transform .75s cubic-bezier(.22,1,.36,1), filter .75s ease;
    }
    #giftScreen.portal-exit { opacity: 0; transform: scale(1.22); filter: blur(12px) brightness(1.7); }
    .aurora-layer {
      position: absolute; inset: -30%; pointer-events: none; filter: blur(42px);
      background:
        radial-gradient(45% 25% at 30% 35%, rgba(52,211,153,.24), transparent 70%),
        radial-gradient(40% 22% at 70% 30%, rgba(56,189,248,.20), transparent 70%),
        radial-gradient(35% 20% at 55% 45%, rgba(251,191,36,.16), transparent 70%);
      animation: auroraDrift 14s ease-in-out infinite alternate;
    }
    @keyframes auroraDrift {
      0% { transform: translate(-4%,-2%) rotate(-2deg) scale(1); }
      50% { transform: translate(3%,2%) rotate(1.5deg) scale(1.06); }
      100% { transform: translate(-2%,4%) rotate(-1deg) scale(1.03); }
    }
    #giftStars { position: absolute; inset: 0; pointer-events: none; overflow: hidden; }
    .gift-flake {
      position: absolute; top: -12px; border-radius: 50%;
      background: radial-gradient(circle, rgba(255,255,255,.95) 0%, rgba(255,255,255,0) 70%);
      animation: fallFlake linear infinite;
    }
    @keyframes fallFlake { to { transform: translateY(108vh) translateX(28px); } }
    .gift-content {
      position: relative; z-index: 2; max-width: 600px; width: 100%;
      display: flex; flex-direction: column; align-items: center;
    }
    .school-pill {
      display: inline-flex; align-items: center; gap: 8px; margin-bottom: 16px;
      font-family: 'Chakra Petch', sans-serif; font-size: .78rem; letter-spacing: 2px; font-weight: 700;
      color: #fde68a; background: rgba(251,191,36,.12); border: 1px solid rgba(251,191,36,.48);
      padding: 6px 16px; border-radius: 999px; backdrop-filter: blur(10px);
      box-shadow: 0 0 24px rgba(251,191,36,.22);
    }
    .main-title {
      font-family: 'Chakra Petch', sans-serif; font-weight: 700; line-height: 1.15;
      font-size: clamp(2.1rem,5vw,3.55rem); letter-spacing: 2px; margin-bottom: 12px;
      background: linear-gradient(120deg,#fffbeb 0%,#fde047 32%,#f59e0b 55%,#fda4af 82%,#fffbeb 100%);
      background-size: 220% auto; -webkit-background-clip: text; background-clip: text; color: transparent;
      animation: goldShimmer 4.5s linear infinite; filter: drop-shadow(0 6px 24px rgba(250,204,21,.4));
    }
    @keyframes goldShimmer { to { background-position: 220% center; } }
    .sub-title {
      font-size: clamp(.95rem,2.2vw,1.12rem); color: #cbd5e1; margin-bottom: 24px;
      font-weight: 500; text-shadow: 0 2px 10px rgba(0,0,0,.6); transition: opacity .35s, transform .35s;
    }
    .sub-title.hide { opacity: 0; transform: translateY(-8px); }
    .gift-wrapper {
      position: relative; cursor: pointer; display: inline-flex; flex-direction: column;
      align-items: center; padding: 18px 26px; transition: transform .45s cubic-bezier(.34,1.56,.64,1);
    }
    .gift-wrapper.opened { padding: 6px 18px; transform: scale(.84) translateY(-6px); }
    .gift-rays {
      position: absolute; top: 50%; left: 50%; width: 240px; height: 240px;
      transform: translate(-50%,-56%); border-radius: 50%; filter: blur(8px); pointer-events: none;
      background: conic-gradient(from 0deg,
        transparent 0 18deg, rgba(253,224,71,.3) 24deg, transparent 32deg 60deg,
        rgba(244,63,94,.24) 68deg, transparent 76deg 108deg,
        rgba(253,224,71,.32) 118deg, transparent 128deg 162deg,
        rgba(56,189,248,.22) 172deg, transparent 182deg 220deg,
        rgba(253,224,71,.28) 232deg, transparent 244deg 282deg,
        rgba(52,211,153,.24) 294deg, transparent 304deg 360deg);
      animation: spinRays 14s linear infinite; transition: width .5s, height .5s, filter .5s;
    }
    .gift-wrapper.charging .gift-rays { width: 370px; height: 370px; filter: blur(3px) brightness(2); animation-duration: 2.2s; }
    .gift-wrapper.opened .gift-rays { width: 330px; height: 330px; opacity: .75; }
    @keyframes spinRays { to { transform: translate(-50%,-56%) rotate(360deg); } }
    .gift-orbit-ring {
      position: absolute; top: 50%; left: 50%; width: 174px; height: 174px;
      transform: translate(-50%,-58%); border-radius: 50%; pointer-events: none;
      border: 1.5px dashed rgba(253,224,71,.5); animation: orbitSpin 10s linear infinite reverse;
    }
    .gift-orbit-ring::before, .gift-orbit-ring::after {
      content: "✦"; position: absolute; color: #fef08a; font-size: 13px; text-shadow: 0 0 10px #facc15;
    }
    .gift-orbit-ring::before { top: -8px; left: 50%; transform: translateX(-50%); }
    .gift-orbit-ring::after { bottom: -8px; left: 50%; transform: translateX(-50%); }
    @keyframes orbitSpin { to { transform: translate(-50%,-58%) rotate(360deg); } }
    .gift-box {
      position: relative; z-index: 2; font-size: 112px; line-height: 1; display: inline-block;
      transition: transform .3s cubic-bezier(.34,1.56,.64,1);
      filter: drop-shadow(0 18px 34px rgba(251,191,36,.5));
      animation: floatGift 2.3s ease-in-out infinite alternate;
    }
    @keyframes floatGift { from { transform: translateY(0) rotate(-4deg) scale(1); } to { transform: translateY(-14px) rotate(4deg) scale(1.04); } }
    .gift-wrapper:not(.charging):not(.opened):hover .gift-box {
      transform: scale(1.18) rotate(8deg); filter: drop-shadow(0 22px 48px rgba(253,224,71,.82));
    }
    .gift-wrapper.charging .gift-box {
      animation: giftChargeShake .09s linear infinite !important;
      filter: drop-shadow(0 0 46px rgba(255,250,200,1)) brightness(1.38);
    }
    @keyframes giftChargeShake {
      0% { transform: scale(1.12) rotate(-10deg) translate(-4px,2px); }
      25% { transform: scale(1.18) rotate(10deg) translate(4px,-3px); }
      50% { transform: scale(1.15) rotate(-7deg) translate(-3px,-2px); }
      75% { transform: scale(1.2) rotate(8deg) translate(3px,3px); }
      100% { transform: scale(1.12) rotate(-10deg) translate(-4px,2px); }
    }
    .gift-wrapper.opened .gift-box { animation: giftBounceOpen .65s cubic-bezier(.34,1.56,.64,1) forwards; }
    @keyframes giftBounceOpen {
      0% { transform: scale(1.55); filter: brightness(2.2) drop-shadow(0 0 55px #fde047); }
      100% { transform: scale(1.02); filter: drop-shadow(0 14px 28px rgba(253,224,71,.65)); }
    }
    .gift-hint-text {
      position: relative; z-index: 2; margin-top: 16px; padding: 6px 16px; border-radius: 999px;
      font-family: 'Chakra Petch', sans-serif; font-size: .85rem; font-weight: 700; color: #fef08a; letter-spacing: 2px;
      background: rgba(15,23,42,.65); border: 1px solid rgba(253,224,71,.45); backdrop-filter: blur(8px);
      animation: pulseHint 1.4s ease-in-out infinite alternate;
    }
    .gift-wrapper.charging .gift-hint-text, .gift-wrapper.opened .gift-hint-text { display: none; }
    @keyframes pulseHint { from { opacity: .72; box-shadow: 0 0 8px rgba(253,224,71,.2); } to { opacity: 1; box-shadow: 0 0 24px rgba(253,224,71,.58); } }
    .result-popup {
      position: relative; z-index: 3; display: none; overflow: hidden; text-align: center;
      max-width: 520px; width: 94%; margin-top: 18px; padding: 26px 30px; border-radius: 22px;
      background: linear-gradient(155deg, rgba(13,25,48,.94), rgba(26,20,56,.95));
      border: 1.5px solid rgba(253,224,71,.78); color: #f8fafc; backdrop-filter: blur(18px);
      box-shadow: 0 26px 65px rgba(0,0,0,.78), 0 0 48px rgba(251,191,36,.32), inset 0 1px 0 rgba(255,255,255,.22);
    }
    .result-popup::before {
      content: ""; position: absolute; inset: -120%; pointer-events: none;
      background: linear-gradient(115deg, transparent 40%, rgba(255,251,224,.15) 50%, transparent 60%);
      animation: cardSheen 4.2s ease-in-out infinite;
    }
    @keyframes cardSheen { 0% { transform: translateX(-35%) translateY(-10%); } 60%, 100% { transform: translateX(45%) translateY(15%); } }
    .result-popup.reveal { display: block; animation: giftCardSpring .64s cubic-bezier(.22,1.35,.36,1) forwards; }
    @keyframes giftCardSpring {
      0% { transform: translateY(44px) scale(.35) rotateX(35deg); opacity: 0; filter: brightness(2.2); }
      65% { transform: translateY(-6px) scale(1.03) rotateX(-3deg); opacity: 1; filter: brightness(1.1); }
      100% { transform: translateY(0) scale(1) rotateX(0); opacity: 1; filter: brightness(1); }
    }
    .result-popup h3 {
      position: relative; color: #fde047; font-family: 'Chakra Petch', sans-serif;
      font-size: 1.35rem; margin-bottom: 12px; letter-spacing: 1px; text-shadow: 0 0 18px rgba(253,224,71,.58);
    }
    .result-popup p { position: relative; font-size: 1.01rem; line-height: 1.72; margin-bottom: 22px; color: #e2e8f0; }
    .btn-enter-tree {
      position: relative; font-family: 'Chakra Petch', sans-serif; font-weight: 700; letter-spacing: 1px;
      background: linear-gradient(135deg,#16a34a 0%,#059669 55%,#047857 100%);
      color: #fff; border: 1.5px solid rgba(167,243,208,.82); border-radius: 12px;
      padding: 13px 28px; font-size: 1.02rem; cursor: pointer;
      box-shadow: 0 10px 28px rgba(16,185,129,.45), inset 0 1px 0 rgba(255,255,255,.35);
      transition: transform .25s cubic-bezier(.34,1.56,.64,1), box-shadow .25s, background .25s;
    }
    .btn-enter-tree:hover {
      background: linear-gradient(135deg,#e11d48 0%,#dc2626 55%,#b91c1c 100%);
      border-color: rgba(254,202,202,.9); box-shadow: 0 14px 34px rgba(244,63,94,.52);
      transform: translateY(-3px) scale(1.04);
    }

    /* 2. CANVAS & HINT */
    canvas#scene { position: fixed; inset: 0; display: none; width: 100%; height: 100%; z-index: 1; cursor: pointer; }
    canvas#fxCanvas { position: fixed; inset: 0; display: none; width: 100%; height: 100%; z-index: 70; pointer-events: none; }
    canvas#celeCanvas { position: fixed; inset: 0; width: 100%; height: 100%; z-index: 175; pointer-events: none; }
    .hint {
      position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%); z-index: 80; display: none;
      color: rgba(255,255,255,.94); font-size: 12.5px; font-weight: 600; letter-spacing: .4px;
      pointer-events: none; text-align: center; max-width: calc(100vw - 24px);
      background: rgba(8,16,34,.8); backdrop-filter: blur(12px); padding: 8px 18px; border-radius: 999px;
      border: 1px solid rgba(253,224,71,.45); box-shadow: 0 8px 24px rgba(0,0,0,.5);
      text-shadow: 0 2px 8px rgba(0,0,0,.8); transition: opacity .5s ease;
    }

    /* 3. TÊN NHẠC & SPOTIFY SYNCED LYRICS */
    #songHeroOverlay {
      position: fixed; left: 50%; top: 53%; z-index: 76; pointer-events: none;
      transform: translate(-50%,16px) scale(.84); width: min(92vw,760px); padding: 20px 26px 24px;
      display: flex; flex-direction: column; align-items: center; text-align: center; border-radius: 26px;
      background: radial-gradient(ellipse at center, rgba(12,18,38,.78) 0%, rgba(12,18,38,.2) 65%, transparent 100%);
      opacity: 0; visibility: hidden;
      transition: opacity .45s ease, transform .65s cubic-bezier(.34,1.56,.64,1), visibility .45s;
    }
    #songHeroOverlay.visible { opacity: 1; visibility: visible; transform: translate(-50%,0) scale(1); }
    #songHeroOverlay.explode-out {
      opacity: 0; visibility: hidden; transform: translate(-50%,-26px) scale(1.5); filter: blur(14px) brightness(2.2);
      transition: opacity .32s ease, transform .35s ease, filter .35s ease, visibility .35s;
    }
    .np-badge {
      display: inline-flex; align-items: center; gap: 10px; padding: 6px 16px; border-radius: 999px;
      background: linear-gradient(90deg, rgba(244,63,94,.28), rgba(251,191,36,.28));
      border: 1px solid rgba(253,224,71,.7); backdrop-filter: blur(12px);
      font-family: 'Chakra Petch', sans-serif; font-size: clamp(.7rem,1.8vw,.84rem);
      font-weight: 700; letter-spacing: 2.6px; color: #fef08a; margin-bottom: 12px;
      box-shadow: 0 0 24px rgba(251,191,36,.35);
    }
    .eq-bars { display: inline-flex; align-items: flex-end; gap: 3px; height: 14px; }
    .eq-bars span {
      display: block; width: 3px; border-radius: 3px;
      background: linear-gradient(to top,#f43f5e,#fde047); animation: eqBounce .75s ease-in-out infinite alternate;
    }
    .eq-bars span:nth-child(1) { height: 6px; }
    .eq-bars span:nth-child(2) { height: 13px; animation-delay: .18s; }
    .eq-bars span:nth-child(3) { height: 9px; animation-delay: .34s; }
    .eq-bars span:nth-child(4) { height: 14px; animation-delay: .12s; }
    @keyframes eqBounce { from { transform: scaleY(.32); opacity: .7; } to { transform: scaleY(1); opacity: 1; } }
    .hero-song-title {
      font-weight: 900; font-size: clamp(2.15rem,6.2vw,4.55rem); line-height: 1.08;
      letter-spacing: clamp(1px,.4vw,4px); text-transform: uppercase; padding: 0 8px;
      background: linear-gradient(100deg,#fffdf0 0%,#fde047 22%,#fbbf24 38%,#fda4af 56%,#fff 72%,#fde047 100%);
      background-size: 240% auto; -webkit-background-clip: text; background-clip: text; color: transparent;
      animation: goldShimmer 2.8s linear infinite;
      filter: drop-shadow(0 0 18px rgba(253,224,71,.75)) drop-shadow(0 0 42px rgba(244,63,94,.5)) drop-shadow(0 6px 14px rgba(0,0,0,.9));
    }
    /* Hiệu ứng xuất hiện đặc sắc cho tên nhạc & tác giả */
    #songHeroOverlay.visible .np-badge { animation: heroBadgeIn .7s cubic-bezier(.2,1.2,.4,1) both; }
    #songHeroOverlay.visible .hero-song-title {
      animation: goldShimmer 2.8s linear infinite, heroTitleIn 1s cubic-bezier(.16,1.25,.3,1) .15s both, heroGlow 1s ease-in-out 1.1s infinite alternate;
    }
    #songHeroOverlay.visible .hero-divider { animation: heroDividerIn .8s ease .55s both; }
    #songHeroOverlay.visible .hero-song-artist { animation: heroArtistIn .85s cubic-bezier(.16,1.25,.3,1) .7s both, artistGlow 1.1s ease-in-out 1.6s infinite alternate; }
    @keyframes heroBadgeIn { from { opacity: 0; transform: translateY(-14px) scale(.7); letter-spacing: 9px; } to { opacity: 1; transform: none; } }
    @keyframes heroTitleIn {
      0% { opacity: 0; transform: scale(.45) translateY(26px); letter-spacing: .32em; }
      55% { opacity: 1; transform: scale(1.1) translateY(-4px); }
      100% { opacity: 1; transform: none; }
    }
    @keyframes heroGlow {
      from { filter: drop-shadow(0 0 14px rgba(253,224,71,.65)) drop-shadow(0 0 34px rgba(244,63,94,.4)) drop-shadow(0 6px 14px rgba(0,0,0,.9)); }
      to { filter: drop-shadow(0 0 28px rgba(255,244,170,.98)) drop-shadow(0 0 64px rgba(244,63,94,.75)) drop-shadow(0 6px 14px rgba(0,0,0,.9)); }
    }
    @keyframes heroDividerIn { from { opacity: 0; transform: scaleX(.1); } to { opacity: 1; transform: none; } }
    @keyframes heroArtistIn { from { opacity: 0; transform: translateY(24px) scale(.6); } to { opacity: 1; transform: none; } }
    @keyframes artistGlow {
      from { box-shadow: 0 10px 30px rgba(0,0,0,.55), 0 0 22px rgba(244,63,94,.35), inset 0 1px 0 rgba(255,255,255,.25); }
      to { box-shadow: 0 10px 30px rgba(0,0,0,.55), 0 0 48px rgba(253,224,71,.7), inset 0 1px 0 rgba(255,255,255,.4); }
    }
    .hero-divider { display: flex; align-items: center; gap: 12px; width: min(340px,72vw); margin: 14px auto 12px; }
    .hero-divider .line { flex: 1; height: 1.5px; background: linear-gradient(90deg,transparent,rgba(253,224,71,.9),transparent); box-shadow: 0 0 10px rgba(253,224,71,.7); }
    .hero-divider .gem { color: #fde047; font-size: 1rem; text-shadow: 0 0 14px #fde047; animation: gemPulse 1.1s ease-in-out infinite alternate; }
    @keyframes gemPulse { from { transform: scale(.85) rotate(0); } to { transform: scale(1.22) rotate(45deg); } }
    .hero-song-artist {
      display: inline-flex; align-items: center; gap: 10px; font-weight: 700;
      font-size: clamp(1rem,2.5vw,1.48rem); letter-spacing: clamp(1px,.3vw,2.6px); color: #fff1f2;
      padding: 9px 26px; border-radius: 999px;
      background: linear-gradient(135deg, rgba(15,23,42,.82), rgba(48,16,42,.74));
      border: 1.5px solid rgba(253,164,175,.7); backdrop-filter: blur(14px);
      box-shadow: 0 10px 30px rgba(0,0,0,.55), 0 0 26px rgba(244,63,94,.35), inset 0 1px 0 rgba(255,255,255,.25);
    }
    .hero-song-artist .dot { color: #fde047; }

    #spotifyLyrics {
      position: fixed; left: 50%; top: 50%; transform: translate(-50%,-50%);
      width: min(92vw,920px); z-index: 74; pointer-events: none; padding: 24px 20px;
      display: flex; flex-direction: column; align-items: center; text-align: center;
      opacity: 0; visibility: hidden; transition: opacity .45s ease, visibility .45s;
    }
    #spotifyLyrics.visible { opacity: 1; visibility: visible; }
    #spotifyLyrics.hidden-by-user { opacity: 0 !important; visibility: hidden !important; }
    .sp-backdrop {
      position: absolute; inset: -16px -28px; border-radius: 36px; z-index: -1; pointer-events: none;
      background: radial-gradient(ellipse at center, rgba(4,9,24,.74) 0%, rgba(4,9,24,.40) 58%, transparent 82%);
    }
    .sp-track { display: flex; flex-direction: column; align-items: center; gap: clamp(8px,1.8vh,18px); width: 100%; }
    .sp-track.shift-anim { animation: spShiftUp .38s cubic-bezier(.22,1,.36,1); }
    @keyframes spShiftUp { from { transform: translateY(20px); opacity: .85; } to { transform: translateY(0); opacity: 1; } }
    .sp-line {
      max-width: 100%; padding: 0 12px; line-height: 1.24; text-wrap: balance;
      transition: opacity .35s ease, transform .35s ease, filter .35s ease;
    }
    .sp-line.prev-2 { font-size: clamp(.95rem,2.1vw,1.38rem); font-weight: 600; color: rgba(226,232,240,.34); filter: blur(1.3px); transform: scale(.9); text-shadow: 0 2px 10px rgba(0,0,0,.9); }
    .sp-line.prev-1 { font-size: clamp(1.12rem,2.5vw,1.72rem); font-weight: 700; color: rgba(241,245,249,.58); filter: blur(.5px); transform: scale(.95); text-shadow: 0 3px 14px rgba(0,0,0,.92); }
    .sp-line.active { font-size: clamp(1.62rem,4.3vw,3.15rem); font-weight: 900; letter-spacing: -.2px; margin: 4px 0; animation: spActivePop .36s cubic-bezier(.22,1.35,.36,1); }
    @keyframes spActivePop { 0% { transform: scale(.88) translateY(8px); opacity: .72; } 100% { transform: scale(1) translateY(0); opacity: 1; } }
    .sp-karaoke { position: relative; display: inline-block; }
    .sp-stroke {
      display: block; color: transparent; -webkit-text-stroke: 7px rgba(3,7,18,.92);
      text-shadow: 0 6px 24px rgba(0,0,0,.95), 0 0 30px var(--sp-glow,rgba(253,224,71,.75));
    }
    .sp-fill {
      position: absolute; inset: 0; display: block; --p: 0%;
      background: linear-gradient(90deg, var(--sp-c1,#fffdf0) 0%, var(--sp-c2,#fde047) calc(var(--p) - 2%), var(--sp-c3,#f59e0b) var(--p), rgba(255,255,255,.34) calc(var(--p) + 6%), rgba(226,232,240,.28) 100%);
      -webkit-background-clip: text; background-clip: text; color: transparent;
      filter: drop-shadow(0 0 12px var(--sp-glow,rgba(253,224,71,.48)));
    }
    .sp-intro-wait { display: inline-flex; flex-direction: column; align-items: center; gap: 10px; padding: 8px 22px; }
    .sp-dots { display: inline-flex; align-items: center; gap: 10px; }
    .sp-dots span {
      width: 14px; height: 14px; border-radius: 50%;
      background: linear-gradient(135deg,#fffbeb,#fde047); box-shadow: 0 0 18px rgba(253,224,71,.9);
      animation: spDotWave 1.2s ease-in-out infinite;
    }
    .sp-dots span:nth-child(2) { animation-delay: .2s; background: linear-gradient(135deg,#fff1f2,#fda4af); box-shadow: 0 0 18px rgba(251,113,133,.9); }
    .sp-dots span:nth-child(3) { animation-delay: .4s; background: linear-gradient(135deg,#ecfdf5,#6ee7b7); box-shadow: 0 0 18px rgba(52,211,153,.9); }
    @keyframes spDotWave { 0%, 100% { transform: scale(.72); opacity: .45; } 50% { transform: scale(1.25); opacity: 1; } }
    .sp-wait-bar { width: min(220px,55vw); height: 4px; border-radius: 999px; background: rgba(255,255,255,.16); overflow: hidden; }
    .sp-wait-bar > div { height: 100%; width: 0%; border-radius: 999px; background: linear-gradient(90deg,#fde047,#fda4af); box-shadow: 0 0 10px rgba(253,224,71,.8); }
    .sp-line.next-1 { font-size: clamp(1.16rem,2.7vw,1.82rem); font-weight: 700; color: rgba(254,249,195,.8); text-shadow: 0 3px 16px rgba(0,0,0,.92), 0 0 14px rgba(253,224,71,.22); transform: scale(.96); }
    .sp-line.next-2 { font-size: clamp(.95rem,2.1vw,1.4rem); font-weight: 600; color: rgba(226,232,240,.38); filter: blur(.9px); transform: scale(.9); text-shadow: 0 2px 10px rgba(0,0,0,.9); }
    .sp-next-tag {
      display: inline-block; font-family: 'Chakra Petch', sans-serif; font-size: .68rem; font-weight: 700; letter-spacing: 1.5px;
      color: #fde047; background: rgba(253,224,71,.14); border: 1px solid rgba(253,224,71,.42);
      border-radius: 999px; padding: 2px 10px; margin-bottom: 4px;
    }

    #nowPlayingPill {
      position: fixed; top: 16px; left: 50%; transform: translate(-50%,-22px); z-index: 82;
      display: flex; align-items: center; gap: 11px; padding: 8px 10px 11px 16px; border-radius: 999px;
      background: rgba(10,18,36,.84); border: 1px solid rgba(253,224,71,.55); backdrop-filter: blur(16px);
      box-shadow: 0 10px 28px rgba(0,0,0,.55), 0 0 24px rgba(251,191,36,.2);
      max-width: calc(100vw - 24px); overflow: hidden; opacity: 0; pointer-events: none; visibility: hidden;
      transition: opacity .45s ease, transform .5s cubic-bezier(.34,1.56,.64,1), visibility .45s;
    }
    #nowPlayingPill.visible { opacity: 1; pointer-events: auto; visibility: visible; transform: translate(-50%,0); }
    .pill-info { display: flex; flex-direction: column; text-align: left; min-width: 0; }
    .pill-title { font-weight: 800; font-size: .84rem; letter-spacing: .6px; background: linear-gradient(90deg,#fffbeb,#fde047,#fda4af); -webkit-background-clip: text; background-clip: text; color: transparent; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .pill-artist { font-size: .68rem; color: #cbd5e1; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .pill-time { font-family: 'Chakra Petch', monospace; font-size: .68rem; color: #fde68a; white-space: nowrap; }
    .pill-btn {
      display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%;
      border: 1px solid rgba(253,224,71,.45); background: rgba(251,191,36,.14); color: #fef08a; font-size: 12px;
      cursor: pointer; transition: transform .2s, background .2s; flex-shrink: 0;
    }
    .pill-btn:hover { background: rgba(251,191,36,.34); transform: scale(1.1); }
    .pill-btn.stop { border-color: rgba(253,164,175,.65); background: rgba(244,63,94,.28); color: #fff1f2; }
    .pill-btn.stop:hover { background: rgba(244,63,94,.72); }
    .pill-progress { position: absolute; left: 0; bottom: 0; height: 3px; width: 100%; background: rgba(255,255,255,.1); }
    .pill-progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg,#fde047,#fb7185,#38bdf8); box-shadow: 0 0 8px rgba(253,224,71,.75); }

    #toastMsg {
      position: fixed; bottom: 64px; left: 50%; transform: translate(-50%,16px); z-index: 200;
      background: rgba(15,23,42,.92); color: #fef08a; border: 1px solid rgba(253,224,71,.55);
      border-radius: 12px; padding: 9px 18px; font-size: .85rem; font-weight: 600; backdrop-filter: blur(12px);
      opacity: 0; pointer-events: none; transition: opacity .3s, transform .3s;
    }
    #toastMsg.show { opacity: 1; transform: translate(-50%,0); }

    /* 4. XẤP 42 ẢNH POLAROID */
    #stackArea { position: fixed; z-index: 30; display: none; flex-direction: column; align-items: center; justify-content: center; pointer-events: none; transform: translateX(-50%); }
    .stack-deck { position: relative; width: clamp(172px,21.5vw,240px); height: clamp(214px,26.5vw,296px); perspective: 1100px; }
    .polaroid-card {
      position: absolute; top: 0; left: 0; width: 100%; height: 100%; padding: 9px 9px 36px; border-radius: 8px;
      background: linear-gradient(160deg,#fffdf9 0%,#f8f5ee 100%); cursor: pointer; pointer-events: none;
      box-shadow: 0 16px 36px rgba(0,0,0,.82), 0 0 0 1px rgba(253,224,71,.25), 0 0 22px rgba(251,191,36,.22);
      transform-origin: center center; transition: transform 2.4s cubic-bezier(.22,1,.36,1), opacity .7s ease;
      opacity: 0; will-change: transform, opacity; overflow: hidden;
    }
    .polaroid-card::after { content: ""; position: absolute; inset: 0; background: linear-gradient(125deg,rgba(255,255,255,.28) 0%,transparent 40%); pointer-events: none; }
    .polaroid-card.ready-flip { transform-origin: center bottom; transition: transform .4s cubic-bezier(.22,.9,.25,1), opacity .35s ease; }
    .polaroid-card img { width: 100%; height: 100%; object-fit: cover; border-radius: 5px; display: block; background: #0f172a; pointer-events: none; }
    .polaroid-card .label { position: absolute; bottom: 9px; left: 0; width: 100%; text-align: center; font-family: 'Chakra Petch', sans-serif; font-size: clamp(10.5px,1.15vw,12.5px); font-weight: 700; color: #1e293b; letter-spacing: .8px; }
    .stack-guide {
      margin-top: 14px; font-family: 'Chakra Petch', sans-serif; font-size: 12px; font-weight: 700; color: #fef08a;
      background: rgba(10,18,36,.86); backdrop-filter: blur(10px); padding: 7px 18px; border-radius: 999px;
      border: 1px solid rgba(253,224,71,.65); box-shadow: 0 6px 20px rgba(0,0,0,.5), 0 0 16px rgba(251,191,36,.2);
      letter-spacing: .6px; cursor: pointer; pointer-events: auto; opacity: 0; transform: translateY(10px);
      transition: opacity .4s ease, transform .4s ease, background .25s, box-shadow .25s;
    }
    .stack-guide.visible { opacity: 1; transform: translateY(0); }
    .stack-guide:hover { background: rgba(30,58,95,.95); box-shadow: 0 8px 24px rgba(251,191,36,.4); transform: translateY(-2px); }

    /* 5. OVERLAY VIDEO KỶ NIỆM */
    #videoOverlay {
      position: fixed; inset: 0; z-index: 150; display: none; padding: 20px; opacity: 0; perspective: 1200px;
      flex-direction: column; align-items: center; justify-content: center; backdrop-filter: blur(14px);
      background: radial-gradient(circle at center, rgba(16,36,78,.92) 0%, rgba(2,6,16,.97) 100%);
      transition: opacity .55s ease;
    }
    .video-spotlight {
      position: absolute; inset: 0; pointer-events: none;
      background: conic-gradient(from 0deg at 50% 50%,
        transparent 0 30deg, rgba(253,224,71,.09) 45deg, transparent 60deg 120deg,
        rgba(244,63,94,.08) 135deg, transparent 150deg 210deg,
        rgba(56,189,248,.08) 225deg, transparent 240deg 300deg,
        rgba(253,224,71,.09) 315deg, transparent 330deg 360deg);
      animation: spinRaysFull 22s linear infinite;
    }
    @keyframes spinRaysFull { to { transform: rotate(360deg); } }
    .video-frame-shell {
      position: relative; padding: 3px; border-radius: 22px; width: min(910px,95vw);
      background: linear-gradient(135deg,#fde047,#fb7185,#38bdf8,#34d399,#fde047);
      background-size: 300% 300%; animation: borderFlow 4.8s linear infinite;
      box-shadow: 0 0 75px rgba(251,191,36,.38), 0 30px 80px rgba(0,0,0,.92);
      transform: scale(.68) translateY(38px) rotateX(14deg); opacity: 0;
      transition: transform .72s cubic-bezier(.22,1.25,.36,1), opacity .55s ease, filter .45s ease;
    }
    #videoOverlay.show .video-frame-shell { transform: scale(1) translateY(0) rotateX(0); opacity: 1; }
    #videoOverlay.closing .video-frame-shell { transform: scale(.82) translateY(-20px); opacity: 0; filter: blur(10px) brightness(1.8); }
    @keyframes borderFlow { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }
    .video-frame {
      position: relative; background: linear-gradient(160deg,#0b162d,#060d1b);
      border-radius: 19px; padding: 14px; text-align: center; overflow: hidden;
    }
    .video-corner-star {
      position: absolute; font-size: 16px; color: #fde047; text-shadow: 0 0 14px #facc15;
      animation: cornerTwinkle 1.6s ease-in-out infinite alternate; pointer-events: none; z-index: 3;
    }
    .video-corner-star.tl { top: 8px; left: 12px; }
    .video-corner-star.tr { top: 8px; right: 12px; animation-delay: .4s; }
    @keyframes cornerTwinkle { from { transform: scale(.8); opacity: .6; } to { transform: scale(1.25); opacity: 1; } }
    .video-header {
      font-family: 'Chakra Petch', sans-serif; font-size: clamp(1.02rem,2.4vw,1.38rem); margin-bottom: 12px; letter-spacing: 1.4px;
      background: linear-gradient(90deg,#fffbeb,#fde047,#fda4af); -webkit-background-clip: text; background-clip: text; color: transparent;
      filter: drop-shadow(0 0 16px rgba(253,224,71,.35));
    }
    .video-stage-wrap { position: relative; border-radius: 11px; overflow: hidden; background: #000; }
    #memoryVideo { width: 100%; max-height: 70vh; display: block; outline: none; background: #000; }
    .video-intro-flash {
      position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; pointer-events: none; opacity: 0;
      background: radial-gradient(circle, rgba(253,224,71,.46), rgba(6,12,28,.94));
      color: #fef08a; font-family: 'Chakra Petch', sans-serif; font-size: clamp(1.1rem,3vw,1.7rem); font-weight: 700; letter-spacing: 2px;
      text-shadow: 0 0 24px rgba(253,224,71,.95);
    }
    .video-intro-flash.play { animation: cinemaReveal 1.4s cubic-bezier(.22,1,.36,1) forwards; }
    @keyframes cinemaReveal { 0% { opacity: 1; transform: scale(1.16); letter-spacing: 5px; } 55% { opacity: .92; transform: scale(1); letter-spacing: 2px; } 100% { opacity: 0; transform: scale(.95); } }
    .video-footer-note { margin-top: 12px; font-size: 12.5px; color: #cbd5e1; display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
    .btn-skip-video {
      background: rgba(251,191,36,.16); color: #fef08a; border: 1px solid rgba(253,224,71,.55);
      padding: 6px 14px; border-radius: 999px; font-family: 'Be Vietnam Pro', sans-serif; font-size: 12px; font-weight: 600;
      cursor: pointer; transition: background .2s, transform .2s;
    }
    .btn-skip-video:hover { background: rgba(251,191,36,.34); transform: translateY(-1px); }

    /* 6. LỜI CHÚC CUỐI (GRAND FINALE) */
    #finalWishOverlay {
      position: fixed; inset: 0; z-index: 160; display: none; padding: 20px; opacity: 0; overflow: hidden;
      align-items: center; justify-content: center; backdrop-filter: blur(14px);
      background:
        radial-gradient(ellipse 75% 55% at 50% 18%, rgba(251,191,36,.24), transparent 65%),
        radial-gradient(ellipse 65% 45% at 20% 80%, rgba(244,63,94,.16), transparent 60%),
        radial-gradient(ellipse 65% 45% at 80% 80%, rgba(16,185,129,.16), transparent 60%),
        radial-gradient(circle at center, rgba(16,37,76,.94) 0%, rgba(3,7,18,.98) 100%);
      transition: opacity .65s ease;
    }
    .wish-halo {
      position: absolute; width: min(820px,125vw); height: min(820px,125vw); border-radius: 50%; filter: blur(16px); pointer-events: none;
      background: conic-gradient(from 0deg,
        transparent 0 22deg, rgba(253,224,71,.16) 30deg, transparent 40deg 90deg,
        rgba(244,63,94,.12) 100deg, transparent 110deg 180deg,
        rgba(253,224,71,.16) 190deg, transparent 200deg 270deg,
        rgba(52,211,153,.12) 280deg, transparent 290deg 360deg);
      animation: spinRaysFull 20s linear infinite;
    }
    .wish-card-shell {
      position: relative; z-index: 2; padding: 3px; border-radius: 25px; max-width: 680px; width: 95%;
      background: linear-gradient(125deg,#fde047,#fb7185,#fef08a,#34d399,#fde047);
      background-size: 320% 320%; animation: borderFlow 4s linear infinite;
      box-shadow: 0 0 90px rgba(251,191,36,.38), 0 30px 80px rgba(0,0,0,.9);
      transform: translateY(38px) scale(.78); opacity: 0;
      transition: transform .72s cubic-bezier(.22,1.32,.36,1), opacity .6s ease;
    }
    #finalWishOverlay.show .wish-card-shell { transform: translateY(0) scale(1); opacity: 1; }
    .wish-card {
      position: relative; overflow: hidden; border-radius: 22px; padding: clamp(24px,4.5vw,38px); text-align: center;
      background: linear-gradient(155deg, rgba(13,26,54,.97) 0%, rgba(24,22,58,.97) 100%);
      box-shadow: inset 0 1px 0 rgba(255,255,255,.22);
    }
    .wish-card::before {
      content: ""; position: absolute; inset: -120%; pointer-events: none;
      background: linear-gradient(115deg, transparent 42%, rgba(255,251,224,.11) 50%, transparent 58%);
      animation: cardSheen 5.2s ease-in-out infinite;
    }
    .wish-stagger { opacity: 0; transform: translateY(14px); transition: opacity .65s ease, transform .65s cubic-bezier(.22,1,.36,1); }
    #finalWishOverlay.show .wish-stagger { opacity: 1; transform: translateY(0); }
    #finalWishOverlay.show .d1 { transition-delay: .16s; }
    #finalWishOverlay.show .d2 { transition-delay: .32s; }
    #finalWishOverlay.show .d3 { transition-delay: .48s; }
    #finalWishOverlay.show .d4 { transition-delay: .66s; }
    #finalWishOverlay.show .d5 { transition-delay: .84s; }
    .wish-badge {
      display: inline-block; background: rgba(251,191,36,.16); border: 1px solid rgba(253,224,71,.7);
      color: #fde047; font-family: 'Chakra Petch', sans-serif; font-size: 12px; font-weight: 700;
      padding: 5px 18px; border-radius: 999px; margin-bottom: 16px; letter-spacing: 1.5px;
      box-shadow: 0 0 22px rgba(251,191,36,.28);
    }
    .wish-card h2 {
      font-weight: 800; font-size: clamp(1.24rem,2.7vw,1.72rem); margin-bottom: 18px; line-height: 1.38;
      background: linear-gradient(95deg,#fffbeb 0%,#fde047 45%,#fda4af 100%);
      background-size: 200% auto; -webkit-background-clip: text; background-clip: text; color: transparent;
      animation: goldShimmer 4s linear infinite;
    }
    .wish-body { font-size: clamp(.94rem,1.8vw,1.04rem); line-height: 1.82; color: #f1f5f9; text-align: justify; margin-bottom: 20px; }
    .wish-body p { margin-bottom: 12px; }
    .wish-signature { font-weight: 700; color: #6ee7b7; font-size: 1.03rem; margin-bottom: 22px; text-shadow: 0 0 16px rgba(52,211,153,.52); }
    .wish-actions { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    .btn-wish {
      font-family: 'Chakra Petch', sans-serif; font-weight: 700; padding: 11px 22px; border-radius: 12px;
      cursor: pointer; font-size: .95rem; border: 1.5px solid transparent; transition: transform .22s, background .22s, box-shadow .22s;
    }
    .btn-wish-close { background: linear-gradient(135deg,#16a34a,#047857); color: #fff; border-color: rgba(167,243,208,.75); box-shadow: 0 8px 22px rgba(16,185,129,.35); }
    .btn-wish-close:hover { transform: translateY(-2px) scale(1.03); box-shadow: 0 12px 28px rgba(16,185,129,.55); }
    .btn-wish-replay { background: rgba(251,191,36,.12); color: #fde047; border-color: rgba(253,224,71,.65); }
    .btn-wish-replay:hover { background: rgba(251,191,36,.26); transform: translateY(-2px) scale(1.03); }
  </style>
</head>
<body>

  <div id="giftScreen">
    <div class="aurora-layer"></div>
    <div id="giftStars"></div>
    <div class="gift-content">
      <div class="school-pill">✦ PTDTNT TỈNH CAO BẰNG • 10A4 ✦</div>
      <div class="main-title">GIÁNG SINH A4K67</div>
      <div class="sub-title" id="giftSubTitle">Chạm vào hộp quà Giáng sinh bí mật bên dưới để mở điều kỳ diệu!</div>
      <div class="gift-wrapper" id="giftBtn">
        <div class="gift-rays"></div>
        <div class="gift-orbit-ring"></div>
        <div class="gift-box" id="giftIcon">🎁</div>
        <div class="gift-hint-text">✦ BẤM ĐỂ MỞ QUÀ ✦</div>
      </div>
      <div class="result-popup" id="giftResult">
        <h3 id="giftTitle"></h3>
        <p id="giftMessage"></p>
        <button class="btn-enter-tree" id="btnEnterTree">🎄 MỞ CÂY THÔNG A4K67 🎄</button>
      </div>
    </div>
  </div>

  <div id="stackArea">
    <div class="stack-deck" id="stackDeck"></div>
    <div class="stack-guide" id="stackGuide">👉 Lật tiếp (1/42)</div>
  </div>

  <div id="songHeroOverlay">
    <div class="np-badge">
      <span class="eq-bars"><span></span><span></span><span></span><span></span></span>
      <span>NOW PLAYING • GIÁNG SINH A4K67</span>
    </div>
    <div class="hero-song-title" id="heroSongTitle">CẦN GÌ NÓI IU</div>
    <div class="hero-divider"><span class="line"></span><span class="gem">✦</span><span class="line"></span></div>
    <div class="hero-song-artist"><span class="dot">✦</span><span id="heroSongArtist">Wxrdie feat. 2pillz</span><span class="dot">✦</span></div>
  </div>

  <div id="spotifyLyrics">
    <div class="sp-backdrop"></div>
    <div class="sp-track" id="spTrack"></div>
  </div>

  <div id="nowPlayingPill">
    <span class="eq-bars"><span></span><span></span><span></span><span></span></span>
    <div class="pill-info">
      <span class="pill-title" id="pillSongTitle">CẦN GÌ NÓI IU</span>
      <span class="pill-artist" id="pillSongArtist">Wxrdie feat. 2pillz</span>
    </div>
    <span class="pill-time" id="pillTime">0:00</span>
    <button type="button" class="pill-btn" id="btnToggleLyrics" title="Ẩn/hiện lời bài hát">👁</button>
    <button type="button" class="pill-btn stop" id="btnStopMusic" title="Tắt nhạc">⏹</button>
    <div class="pill-progress"><div class="pill-progress-fill" id="pillProgressFill"></div></div>
  </div>

  <div id="videoOverlay">
    <div class="video-spotlight"></div>
    <div class="video-frame-shell">
      <div class="video-frame">
        <span class="video-corner-star tl">✦</span>
        <span class="video-corner-star tr">✦</span>
        <div class="video-header">🎬 KỶ NIỆM THANH XUÂN • 10A4 - A4K67 🎄</div>
        <div class="video-stage-wrap">
          <video id="memoryVideo" controls playsinline></video>
          <div class="video-intro-flash" id="videoIntroFlash">✦ KỶ NIỆM A4K67 ✦</div>
        </div>
        <div class="video-footer-note">
          <span>✨ Hết video sẽ mở ra điều bất ngờ cuối cùng...</span>
          <button type="button" class="btn-skip-video" id="btnSkipVideo">Xem lời chúc luôn ⏭</button>
        </div>
      </div>
    </div>
  </div>

  <div id="finalWishOverlay">
    <div class="wish-halo"></div>
    <div class="wish-card-shell">
      <div class="wish-card">
        <div class="wish-badge wish-stagger d1">🎄 GIÁNG SINH AN LÀNH • PTDTNT TỈNH CAO BẰNG • A4K67 🎄</div>
        <h2 class="wish-stagger d2">GỬI CÔ HOÀNG KHÁNH DIỆP &amp; 35 MẢNH GHÉP THƯƠNG YÊU CỦA 10A4</h2>
        <div class="wish-body wish-stagger d3">
          <p>Từ những buổi đứng nghiêm trang dưới cổng trường PTDTNT Tỉnh Cao Bằng, những tiết mục <i>"Vũ điệu Tự hào"</i> cháy hết mình trên sân khấu, cho đến những tiếng cười giòn tan ngày 19/11, chiếc bánh kem vẽ đủ gương mặt cả lớp hay những chuyến đi đầy nắng gió… tất cả đã dệt nên một thanh xuân rực rỡ mang tên <b>A4K67</b>.</p>
          <p>Mùa Giáng sinh này, chúng em xin kính chúc <b>cô Hoàng Khánh Diệp</b> luôn dồi dào sức khỏe, thật nhiều niềm vui, hạnh phúc và mãi giữ trọn ngọn lửa nhiệt huyết để dìu dắt tập thể <b>10A4</b> trên hành trình khôn lớn. Đồng thời chúc đại gia đình <b>A4K67</b> luôn đoàn kết, ấm áp như một mái nhà chung, tự tin chinh phục mọi mục tiêu học tập và viết tiếp thật nhiều ký ức thanh xuân tươi đẹp bên nhau!</p>
        </div>
        <div class="wish-signature wish-stagger d4">❤️ Tri ân Cô và mãi là một gia đình — A4K67 Mãi Đỉnh! ❤️</div>
        <div class="wish-actions wish-stagger d5">
          <button type="button" class="btn-wish btn-wish-replay" id="btnReplayVideo">🔁 Xem lại video</button>
          <button type="button" class="btn-wish btn-wish-close" id="btnCloseWish">🎄 Quay lại cây thông</button>
        </div>
      </div>
    </div>
  </div>

  <div id="toastMsg"></div>
  <canvas id="scene"></canvas>
  <canvas id="fxCanvas"></canvas>
  <canvas id="celeCanvas"></canvas>
  <div class="hint" id="hint">⭐ Chạm vào ngôi sao trên đỉnh cây để thắp sáng điều kỳ diệu ⭐</div>

  <script>
    const VIDEO_URL = "https://files.catbox.moe/ncvc8j.mp4";
    const BAG_AUDIO_URL = "https://files.catbox.moe/6bjnpg.mp4";
    const SNEAKY_CHAR_URL = "https://i.postimg.cc/h46QbDZD/image.png";
    const BAG_SONG_TITLE = "CẦN GÌ NÓI IU";
    const BAG_SONG_ARTIST = "Wxrdie feat. 2pillz";

    // Bù trừ toàn bộ lời: số ÂM (-1.5) = sớm hơn, số DƯƠNG (+1.5) = trễ hơn
    const LYRIC_OFFSET = 0;
    let syncDebug = false; // Nhấn 'D' khi đang phát nhạc để bật/tắt căn giây (←/→ ±0.5s, Space in giây)

    // Full 66 dòng lyrics bạn gửi + 2 câu thoại giữa bài (đã che từ nhạy cảm bằng *)
    const BAG_LYRICS = [
      { t: 14.0,  text: "Hoodie lông gấu, baby girl em thật ngầu" },
      { t: 15.5,  text: "Trời hôm nay hơi rét nên má em đậm màu" },
      { t: 17.2,  text: "Hỏi where do we go?, baby chỉ gật đầu" },
      { t: 18.9,  text: "Baby chỉ lặng im, bấm thang lên tầng lầu" },
      { t: 21.0,  text: "Nhân dịp Noel, nên em sẽ r*n như thể hôm nay mới là lần đầu" },
      { t: 24.0,  text: "Thỏ thẻ vào tai anh rằng hôm nay em muốn" },
      { t: 25.8,  text: "Những trang giấy trắng của em phải thật nhàu" },
      { t: 27.8,  text: "Ừ thì em cũng ng*n, trông em cũng cool" },
      { t: 29.6,  text: "Eo cũng thon, trông cũng đúng gu" },
      { t: 31.4,  text: "Môi này bao nhiêu son thì cũng dư" },
      { t: 33.2,  text: "Hình xăm con nai trên vai em trông cũng hư" },
      { t: 35.0,  text: "(Nhìn) Dòng người hoà vào tiếng chuông" },
      { t: 38.8,  text: "Còn giáng sinh này anh chỉ muốn" },
      { t: 41.8,  text: "Và đêm nay Noel" },
      { t: 43.0,  text: "Giá như được chill trên m*ng em" },
      { t: 44.6,  text: "Thì chắc phải là êm như bông kem" },
      { t: 46.2,  text: "Em bật netflix nhưng anh không xem" },
      { t: 48.0,  text: "Baby bật công tắc, thì anh mới xông lên" },
      { t: 49.5,  text: "Đêm nay chắc chắn sẽ là 1 đêm không quên" },
      { t: 51.4,  text: "Nàng ngắm anh 1 lúc rồi bảo nhìn anh trông quen" },
      { t: 53.3,  text: "Còn vài cuộc hẹn khác nhưng em lại không đến" },
      { t: 55.2,  text: "Em yêu bảo làm thế để cho anh không ghen" },
      { t: 57.0,  text: "Đ* này khá trôi" },
      { t: 57.9,  text: "Em cũng khá say" },
      { t: 58.8,  text: "Em đòi khoá môi" },
      { t: 59.5,  text: "Em cho tôi khoá tay" },
      { t: 60.2,  text: "Em bảo muốn tôi" },
      { t: 61.0,  text: "Vì nhạc tôi quá hay" },
      { t: 61.8,  text: "Còn bạn trai em thì sao" },
      { t: 62.7,  text: "Em bảo \"thích em đá ngay\"" },
      { t: 64.0,  text: "Và vậy thì cần gì nói iuuu" },
      { t: 68.0,  text: "Bởi vì I want for Christmas is you" },
      { t: 75.5,  text: "Tất cả cái đống LV, Gucci, Prada, Balenci, hay Bape..." },
      { t: 80.8,  text: "Đều không nằm trong danh sách điều ước của anh năm nay" },
      { t: 85.6,  text: "Chỉ muốn" },
      { t: 86.2,  text: "Ngắm em b*n em, b*n em cắn em" },
      { t: 88.0,  text: "Người khiến cho th*ng em của anh qu*n lên" },
      { t: 90.0,  text: "Để anh ra ngoài qu*n b*n" },
      { t: 91.2,  text: "Nay xác định trắng đêm" },
      { t: 92.5,  text: "Bởi vì" },
      { t: 93.2,  text: "M*t môi em còn ngọt hơn cả mật" },
      { t: 95.0,  text: "Nên anh vẫn chưa thể nào tin đây là thật" },
      { t: 96.8,  text: "Nhắm mắt lại để anh có thể cảm nhận" },
      { t: 98.5,  text: "Anh biết em là 1 tác phẩm nghệ thuật" },
      { t: 100.5, text: "Tattoo trên người em đang lộ dần" },
      { t: 102.0, text: "Làm anh muốn hôn thật nhẹ lên từng b* ph*n" },
      { t: 104.0, text: "Anh cảm thấy ta như được chữa lành bội phần" },
      { t: 106.0, text: "Anh cảm thấy ta như hiểu nhau hơn mọi lần" },
      { t: 107.8, text: "C*ỡi l*n trên người anh như tuần lộc" },
      { t: 109.5, text: "Con quỷ dữ trong anh như được bibi thuần phục" },
      { t: 111.2, text: "Lắng nghe từng nhịp yêu trong lồng ngực" },
      { t: 113.0, text: "Anh đang t*i đây, bibi gơn không cần giục" },
      { t: 115.0, text: "Chỉ cần thế thôi cũng đủ khiến phải anh mê òi" },
      { t: 116.8, text: "Thế thôi cũng đủ khiến anh phải ph* l*i" },
      { t: 118.6, text: "Thế thôi chẳng còn chi để mà chê nổi" },
      { t: 120.5, text: "Bạn bè vẫn khuyên nhưng mà anh không thèm nghe lời" },
      { t: 122.2, text: "Ghé tai nghe giọng em có vị đường mật" },
      { t: 124.0, text: "Giống y trong bài hát anh thường bật" },
      { t: 125.8, text: "Biết ơn vũ trụ cho anh được gặp" },
      { t: 127.6, text: "Chỉ muốn kế bên đến khi con tim ngừng đập" },
      { t: 129.6, text: "Mời em chốt đi, cho lệnh yêu này được ban hành" },
      { t: 131.4, text: "Chốt đi, khi mà anh vẫn còn đang rảnh" },
      { t: 133.2, text: "Chốt đi, khi mùa đông này còn đang lạnh" },
      { t: 135.0, text: "Chúc em 1 mùa Giáng Sinh thật an lành" },
      { t: 136.8, text: "Lượn khắp nơi để hôm nay mới nhận ra" },
      { t: 138.6, text: "Là mình đã lỡ yêu cô em ngay gần" },
      { t: 140.4, text: "Tính anh tuy vô tư nhưng thật thà" },
      { t: 142.2, text: "Trái tim anh trao em như phần quà" }
    ];

    const PHOTO_URLS = [
      "https://i.postimg.cc/5twqdBLm/1-jpg.jpg",
      "https://i.postimg.cc/nLvYb4BW/10-jpg.jpg",
      "https://i.postimg.cc/7LgM830c/11-jpg.jpg",
      "https://i.postimg.cc/0NpdRYDF/12-jpg.jpg",
      "https://i.postimg.cc/QMpkGQ1v/13-jpg.jpg",
      "https://i.postimg.cc/ZqrFt8pG/14-jpg.jpg",
      "https://i.postimg.cc/pTRQ2mJs/15-jpg.jpg",
      "https://i.postimg.cc/ydshVDyQ/16-jpg.jpg",
      "https://i.postimg.cc/7Z1Mj1gC/1797142194345-757873559715490477-5758223057004364480-40a87c6a37b8ae5976b744bc13cf4523.jpg",
      "https://i.postimg.cc/Qdj08nN4/1797142434834-757873559715490477-5758223057004364480-36d4b668779c3c80639f048834a15fa6.jpg",
      "https://i.postimg.cc/63tV98fg/19-jpg.jpg",
      "https://i.postimg.cc/MGyb27Vd/2-jpg.jpg",
      "https://i.postimg.cc/50b5xXSD/20-jpg.jpg",
      "https://i.postimg.cc/QMpkGQ1S/3-jpg.jpg",
      "https://i.postimg.cc/jjzQ0HPc/4-jpg.jpg",
      "https://i.postimg.cc/254FRQhw/5-jpg.jpg",
      "https://i.postimg.cc/hG9bWLT2/6-jpg.jpg",
      "https://i.postimg.cc/ZqrFt8pD/7-jpg.jpg",
      "https://i.postimg.cc/fbxjncmq/8-jpg.jpg",
      "https://i.postimg.cc/s2p9dY7n/9-jpg.jpg",
      "https://i.postimg.cc/BvVDRP99/1797174426233-4077231949967034812-4077231949967034812-13ac34b188ae9a7f6974e5b02afd0239.jpg",
      "https://i.postimg.cc/pd6835bN/1797174426259-4077231949967034812-4077231949967034812-018481e654843fb7f774dba7907381cf.jpg",
      "https://i.postimg.cc/R0Df2J5z/1797174426279-4077231949967034812-4077231949967034812-0e67187af98c1fbfb48bc95a841db6ea.jpg",
      "https://i.postimg.cc/N0MmN7nN/1797174426378-4077231949967034812-4077231949967034812-4245b48907768021a17e462687c0f149.jpg",
      "https://i.postimg.cc/jj5P8Q9b/1797174426456-4077231949967034812-4077231949967034812-34c93f801b0d97a5e5480f4bbd28c68b.jpg",
      "https://i.postimg.cc/VN6n7BTY/1797174426471-4077231949967034812-4077231949967034812-791f8e65f60335c2aa9e1c162258c0ef.jpg",
      "https://i.postimg.cc/8C5MyB3g/1797174426486-4077231949967034812-4077231949967034812-71094ebbcf6340c82535db8c0c1c86a4.jpg",
      "https://i.postimg.cc/QMt16kzy/1797174426532-4077231949967034812-4077231949967034812-ce09b2e1db30f2bcb83243b5a1de505e.jpg",
      "https://i.postimg.cc/jj5P8Q1k/1797174426562-4077231949967034812-4077231949967034812-5899cecc96e03778fbeb0fd9cc82e358.jpg",
      "https://i.postimg.cc/mrDCdNnS/1797174755529-8622412837714459521-8622412837714459521-2c87eaf8e348dbb25a1c5a8edcd86ef2.jpg",
      "https://i.postimg.cc/vmBfPLK5/1797174755661-8622412837714459521-8622412837714459521-2b2bb65b064edd229f4ef42111836703.jpg",
      "https://i.postimg.cc/2STnFX00/1797174755828-8622412837714459521-8622412837714459521-164ad7f99d03df64fff78bf883f63744.jpg",
      "https://i.postimg.cc/K8Qtrs0q/1797174756196-8622412837714459521-8622412837714459521-e7ae026a0586cb4ab69c5b31319c3658.jpg",
      "https://i.postimg.cc/pLkKY1sD/1797174756491-8622412837714459521-8622412837714459521-526183fa7c5571ac7c72b570cc96ccec.jpg",
      "https://i.postimg.cc/XYx9cDsg/1797174756693-8622412837714459521-8622412837714459521-1e0311446ac8ef107e2def97b1db5af2.jpg",
      "https://i.postimg.cc/qvQ2XZ1y/1797174757264-8622412837714459521-8622412837714459521-96a034d91185246b8d247e7eebe39f4c.jpg",
      "https://i.postimg.cc/y8n0XrL9/1797174757497-8622412837714459521-8622412837714459521-837ec5909e2b700109d79b975683af6f.jpg",
      "https://i.postimg.cc/QdScknfW/1797174757735-8622412837714459521-8622412837714459521-0c38c35013dfacd70d18a05152ba20fe.jpg",
      "https://i.postimg.cc/Dw51dYx4/1797174758168-8622412837714459521-8622412837714459521-e66b92ef15e0fe4b2c0f64bb1e24511e.jpg",
      "https://i.postimg.cc/dVnGmS5k/1797174758239-8622412837714459521-8622412837714459521-9ad892e1f3641b546705d53739665551.jpg",
      "https://i.postimg.cc/dVnGmS5t/1797174758383-8622412837714459521-8622412837714459521-63cc7885bc0b67fb445a062fdd672f56.jpg",
      "https://i.postimg.cc/Vk4XBHKS/1797174758464-8622412837714459521-8622412837714459521-4586462bc411de1faf112f140f98ed3d.jpg"
    ];

    const MEMBERS = [
      "Cô Hoàng Khánh Diệp",
      "Nông Thị Thục An", "Đàm Châu Anh", "Ma Thế Hoàng Anh", "Phùng Quốc Bảo",
      "Đinh Thùy Dương", "Đinh Thị Trà Giang", "Ngân Hoàng Giang", "Sầm Mạnh Hải",
      "Nông Trung Hiếu", "Mạc Trung Khiêm", "Trương Tuấn Khôi", "Trần Trung Kiên",
      "Hoàng Vương Bảo Lâm", "Hoàng Khánh Ly", "Lý Thị Xuân Mai", "Chu Thị Trà My",
      "Hứa Huyền My", "Lương Quỳnh Nga", "Phùng Phương Nga", "Trương Thị Thúy Nga",
      "Lương Thị Tuyết Ngân", "Nguyễn Đăng Nhật", "Bế Thị Tuyết Nhi", "Lương Trúc Quỳnh",
      "Lương Thị Hồng Thắm", "Ban Thị Thân", "Đàm Bảo Thi", "Hoàng Bảo Thi",
      "Triệu Quốc Thịnh", "Ban Duy Thuận", "Nông Thị Anh Thư", "Phùng Thị Ngân Thương",
      "Triệu Lý Thương", "Phạm Huyền Trang", "Man Thị Thảo Uyên"
    ];
    const LEAF_MEMBERS = MEMBERS.slice(0, 31);
    const TRUNK_MEMBERS = MEMBERS.slice(31);

    // Elements
    const $ = id => document.getElementById(id);
    const canvas = $("scene"), ctx = canvas.getContext("2d");
    const fxCanvas = $("fxCanvas"), fctx = fxCanvas.getContext("2d");
    const celeCanvas = $("celeCanvas"), cctx = celeCanvas.getContext("2d");
    const hint = $("hint"), giftScreen = $("giftScreen"), giftStars = $("giftStars");
    const giftSubTitle = $("giftSubTitle"), giftBtn = $("giftBtn"), giftIcon = $("giftIcon");
    const giftResult = $("giftResult"), btnEnterTree = $("btnEnterTree");
    const stackArea = $("stackArea"), stackDeck = $("stackDeck"), stackGuide = $("stackGuide");
    const songHeroOverlay = $("songHeroOverlay"), spotifyLyricsEl = $("spotifyLyrics"), spTrackEl = $("spTrack");
    const nowPlayingPill = $("nowPlayingPill"), pillTimeEl = $("pillTime"), pillProgressFill = $("pillProgressFill");
    const btnToggleLyrics = $("btnToggleLyrics"), btnStopMusic = $("btnStopMusic"), toastMsg = $("toastMsg");
    const videoOverlay = $("videoOverlay"), videoIntroFlash = $("videoIntroFlash");
    const memoryVideo = $("memoryVideo"), btnSkipVideo = $("btnSkipVideo");
    const finalWishOverlay = $("finalWishOverlay"), btnReplayVideo = $("btnReplayVideo"), btnCloseWish = $("btnCloseWish");

    $("heroSongTitle").textContent = BAG_SONG_TITLE;
    $("heroSongArtist").textContent = BAG_SONG_ARTIST;
    $("pillSongTitle").textContent = BAG_SONG_TITLE;
    $("pillSongArtist").textContent = BAG_SONG_ARTIST;

    const GREETING_LINES = ["MERRY CHRISTMAS", "A4K67"];
    const BAUBLE_COLORS = ["#ff3b69","#ffd43b","#38bdf8","#c084fc","#fb7185","#4ade80"];
    const FIREWORK_PALETTES = [
      { c1:"#fffdf0", c2:"#fde047", c3:"#f59e0b", glow:"rgba(250,204,21,.85)", sparks:["#fffbeb","#fde047","#f59e0b","#ffedd5"] },
      { c1:"#fff1f2", c2:"#fda4af", c3:"#f43f5e", glow:"rgba(251,113,133,.85)", sparks:["#fff","#fda4af","#fb7185","#fde047"] },
      { c1:"#f0f9ff", c2:"#7dd3fc", c3:"#0ea5e9", glow:"rgba(56,189,248,.85)", sparks:["#fff","#bae6fd","#38bdf8","#e879f9"] },
      { c1:"#ecfdf5", c2:"#6ee7b7", c3:"#10b981", glow:"rgba(52,211,153,.85)", sparks:["#fff","#a7f3d0","#34d399","#fde047"] }
    ];

    let width = innerWidth, height = innerHeight, dpr = 1;
    let treeCells = [], treeOutlinePath = [], tierGarlands = [], treeTopY = 0, treeBottomY = 0;
    let trunkPath = {}, borderBulbs = [], skyStars = [], snowParticles = [], shootingStars = [];
    let nextShootTime = 0, rainDrops = [], baubles = [];
    let burstParticles = [], shockwaves = [], spiralSparks = [];
    let centerFlash = 0, starFlashX = 0, starFlashY = 0, starAnamorphic = 0;
    let celeParticles = [], celeRings = [], celeFlash = 0, celeFlashColor = "255,248,200";
    let celeLastTime = performance.now(), finaleSalvoTimer = null;
    let triggered = false, triggerTime = 0, starWaveStartTime = 0, starPortalTime = 0;
    let growthProgress = 0, treeActive = false, currentFontSize = 11;
    let treeCenterX = 0, rightPanelCenterX = 0, starCenterY = 0, isWideScreen = true;
    let stackStarted = false, stackReadyToFlip = false, flippedCount = 0;
    let lastFrameTime = performance.now(), toastTimer = null;

    function showToast(text, ms = 2600) {
      toastMsg.textContent = text; toastMsg.classList.add("show");
      clearTimeout(toastTimer); toastTimer = setTimeout(() => toastMsg.classList.remove("show"), ms);
    }
    function formatTime(sec) {
      if (!isFinite(sec) || sec < 0) return "0:00";
      return `${Math.floor(sec / 60)}:${String(Math.floor(sec % 60)).padStart(2, "0")}`;
    }

    // HỆ THỐNG HIỆU ỨNG LỄ HỘI TOÀN MÀN HÌNH (#celeCanvas)
    function sizeCeleCanvas() {
      const cdpr = Math.min(devicePixelRatio || 1, 2);
      celeCanvas.width = innerWidth * cdpr; celeCanvas.height = innerHeight * cdpr;
      cctx.setTransform(cdpr, 0, 0, cdpr, 0, 0);
    }
    sizeCeleCanvas();

    function spawnCeleConfetti(cx, cy, count = 110, speedMax = 14) {
      const colors = ["#fde047","#fb7185","#38bdf8","#4ade80","#f472b6","#fffbeb","#c084fc"];
      const shapes = ["rect","circle","star","heart"];
      for (let i = 0; i < count; i++) {
        const ang = Math.random() * Math.PI * 2, spd = 3 + Math.random() * speedMax;
        celeParticles.push({
          kind: "confetti", shape: shapes[i % 4], x: cx, y: cy,
          vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - (2 + Math.random() * 5),
          size: 5 + Math.random() * 7, rot: Math.random() * Math.PI * 2, vrot: (Math.random() - .5) * .25,
          color: colors[Math.floor(Math.random() * colors.length)],
          gravity: .14 + Math.random() * .08, drag: .975, life: 1, decay: .0055 + Math.random() * .0055
        });
      }
      celeRings.push({ x: cx, y: cy, r: 10, maxR: Math.max(innerWidth, innerHeight) * .46, color: "#fde047", lw: 6, life: 1 });
      celeRings.push({ x: cx, y: cy, r: 6, maxR: Math.max(innerWidth, innerHeight) * .3, color: "#fb7185", lw: 3.5, life: 1 });
    }
    function spawnCeleFirework(cx, cy, colorSet, count = 64, power = 1) {
      for (let i = 0; i < count; i++) {
        const ang = (Math.PI * 2 * i) / count + (Math.random() - .5) * .2;
        const tier = i % 3 === 0 ? 1 : (i % 3 === 1 ? .72 : .42);
        const spd = (2.8 + Math.random() * 7.8) * tier * power;
        celeParticles.push({
          kind: "spark", x: cx, y: cy, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - .3,
          size: (1.8 + Math.random() * 2.5) * power, color: colorSet[Math.floor(Math.random() * colorSet.length)],
          gravity: .055, drag: .968, life: 1, decay: .009 + Math.random() * .008,
          phase: Math.random() * Math.PI * 2, trail: [{ x: cx, y: cy }]
        });
      }
      celeRings.push({ x: cx, y: cy, r: 8, maxR: 155 * power, color: colorSet[1] || "#fde047", lw: 3.2, life: 1 });
    }
    function spawnCelePortalFlash(rgb = "255,248,200", strength = .78) {
      celeFlashColor = rgb; celeFlash = Math.max(celeFlash, strength);
    }
    function startFinaleSalvo() {
      stopFinaleSalvo();
      const launch = () => {
        const w = innerWidth, h = innerHeight;
        const p1 = FIREWORK_PALETTES[Math.floor(Math.random() * 4)].sparks;
        const p2 = FIREWORK_PALETTES[Math.floor(Math.random() * 4)].sparks;
        spawnCeleFirework(w * (.12 + Math.random() * .16), h * (.18 + Math.random() * .32), p1, 52, .95);
        spawnCeleFirework(w * (.72 + Math.random() * .16), h * (.18 + Math.random() * .32), p2, 52, .95);
        if (Math.random() < .65) spawnCeleConfetti(w * (.2 + Math.random() * .6), -10, 20, 6);
      };
      spawnCelePortalFlash("255,246,196", .85);
      spawnCeleConfetti(innerWidth * .5, innerHeight * .38, 130, 15);
      launch();
      finaleSalvoTimer = setInterval(launch, 1650);
    }
    function stopFinaleSalvo() {
      if (finaleSalvoTimer) { clearInterval(finaleSalvoTimer); finaleSalvoTimer = null; }
    }
    function drawMiniHeart(c, s) {
      c.beginPath(); c.moveTo(0, s * .3);
      c.bezierCurveTo(-s, -s * .4, -s * .55, -s * 1.15, 0, -s * .4);
      c.bezierCurveTo(s * .55, -s * 1.15, s, -s * .4, 0, s * .3);
      c.closePath(); c.fill();
    }
    function drawMiniStar(c, r) {
      c.beginPath();
      for (let i = 0; i < 10; i++) {
        const rad = i % 2 === 0 ? r : r * .45, a = -Math.PI / 2 + (i * Math.PI) / 5;
        i === 0 ? c.moveTo(Math.cos(a) * rad, Math.sin(a) * rad) : c.lineTo(Math.cos(a) * rad, Math.sin(a) * rad);
      }
      c.closePath(); c.fill();
    }
    // ===== MÀN TRÌNH DIỄN PHÁO HOA LỚN (tên nhạc & tác giả) — vẽ trên #celeCanvas =====
    const SHOW_PALETTES = [
      ["#fff7d6","#fde047","#f59e0b"], ["#ffe4e6","#fb7185","#f43f5e"], ["#e0f2fe","#38bdf8","#818cf8"],
      ["#dcfce7","#4ade80","#fde047"], ["#fae8ff","#e879f9","#fda4af"], ["#ffffff","#fef08a","#fb923c"]
    ];
    let showRockets = [], showSparks = [], showTimers = [], showGlows = [];
    const showAfter = (ms, fn) => showTimers.push(setTimeout(fn, ms));
    function clearShow() { showTimers.forEach(clearTimeout); showTimers = []; showRockets = []; showSparks = []; showGlows = []; }
    function addSpark(o) {
      showSparks.push(Object.assign({ life: 1, trail: [], phase: Math.random() * 6.28, trailLen: 8, gravity: .05, drag: .97, size: 2.2, decay: .011, delay: 0 }, o));
      if (showSparks.length > 4600) showSparks.splice(0, showSparks.length - 4600);
    }
    function launchRocket(x0, tx, ty, type, pal, scale = 1, T = .85 + Math.random() * .25, opts) {
      showRockets.push({ x0, y0: innerHeight + 12, x: x0, y: innerHeight + 12, tx, ty, t: 0, T, type, pal, scale, trail: [], opts });
    }
    function showBurst(x, y, type, pal, sc = 1) {
      const R = Math.max(.55, Math.min(1.25, Math.min(innerWidth, innerHeight) / 640)), S = sc * R;
      const pick = () => pal[Math.floor(Math.random() * pal.length)];
      const shape = (pts, k, col) => pts.forEach(pt => addSpark({ x, y, vx: pt[0] * k * S, vy: pt[1] * k * S, color: col || pick(), drag: .944, gravity: .018, decay: .0105, size: 2.3, trailLen: 6 }));
      if (type === "ring") {
        const n = 70; for (let i = 0; i < n; i++) { const a = i / n * 6.283; addSpark({ x, y, vx: Math.cos(a) * 7 * S, vy: Math.sin(a) * 7 * S, color: pal[1], drag: .955, gravity: .02, decay: .0105, size: 2.4 }); }
        for (let i = 0; i < 36; i++) { const a = i / 36 * 6.283 + .1; addSpark({ x, y, vx: Math.cos(a) * 3.8 * S, vy: Math.sin(a) * 3.8 * S, color: pal[0], drag: .955, gravity: .02, decay: .012, size: 2 }); }
      } else if (type === "planet") {
        for (let i = 0; i < 60; i++) { const a = Math.random() * 6.283, v = 2.2 + Math.random() * 3.2; addSpark({ x, y, vx: Math.cos(a) * v * S, vy: Math.sin(a) * v * S, color: pal[1], drag: .958, decay: .011 }); }
        for (let i = 0; i < 64; i++) { const a = i / 64 * 6.283; addSpark({ x, y, vx: Math.cos(a) * 8.2 * S, vy: Math.sin(a) * 2.6 * S - .4, color: pal[0], drag: .955, gravity: .02, decay: .0105, size: 2.2 }); }
      } else if (type === "heart") {
        const pts = []; for (let i = 0; i < 70; i++) { const t = i / 70 * 6.283; pts.push([16 * Math.pow(Math.sin(t), 3), -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t))]); }
        shape(pts, .58, "#fb7185");
        shape(pts.filter((_, i) => i % 2 === 0), .3, "#ffe4e6");
      } else if (type === "star") {
        const V = [], pts = [];
        for (let i = 0; i < 10; i++) { const a = -Math.PI / 2 + i * Math.PI / 5, r = i % 2 === 0 ? 1 : .42; V.push([Math.cos(a) * r, Math.sin(a) * r]); }
        for (let i = 0; i < 10; i++) { const A = V[i], B = V[(i + 1) % 10]; for (let k = 0; k < 8; k++) pts.push([(A[0] + (B[0] - A[0]) * k / 8) * 15, (A[1] + (B[1] - A[1]) * k / 8) * 15]); }
        shape(pts, .5, "#fde047"); shape(pts.filter((_, i) => i % 3 === 0), .26, "#ffffff");
      } else if (type === "willow") {
        for (let i = 0; i < 80; i++) { const a = Math.random() * 6.283, v = 1.6 + Math.random() * 5.2; addSpark({ x, y, vx: Math.cos(a) * v * S, vy: Math.sin(a) * v * S, color: i % 5 === 0 ? "#fff" : "#fcd34d", drag: .984, gravity: .042, decay: .0048 + Math.random() * .002, size: 1.9, trailLen: 18 }); }
      } else if (type === "palm") {
        const arms = 9; for (let k = 0; k < arms; k++) { const a = k / arms * 6.283 + Math.random() * .1; for (let j = 0; j < 9; j++) { const v = (2.6 + j * .62) * S; addSpark({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v, color: j % 2 ? pal[1] : pal[0], drag: .965, gravity: .05, decay: .0095, size: 2.2, trailLen: 10 }); } }
      } else if (type === "spiral") {
        for (let arm = 0; arm < 3; arm++) for (let j = 0; j < 26; j++) { const a = arm * 2.094 + j * .22, v = (1.4 + j * .24) * S; addSpark({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v, color: pal[arm % 3], drag: .96, gravity: .025, decay: .0105, size: 2.2 }); }
      } else { // peony / crackle
        const n = Math.round(82 * sc + 28); for (let i = 0; i < n; i++) { const a = Math.random() * 6.283, v = (2.2 + Math.random() * 5.6) * S; addSpark({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v, color: pick(), drag: .968, gravity: .05, decay: .0085 + Math.random() * .005, size: 1.8 + Math.random() * 1.6, strobe: type === "crackle" || Math.random() < .35, crackle: type === "crackle" }); }
      }
      celeRings.push({ x, y, r: 6, maxR: 120 * S, color: pal[1], lw: 2.6, life: 1 });
      if (sc >= 1.1) celeFlash = Math.max(celeFlash, .1);
    }
    function textBurst(text, cx, cy, fontPx, pal) {
      const off = document.createElement("canvas"), oc = off.getContext("2d");
      const font = `900 ${fontPx}px 'Be Vietnam Pro',Arial,sans-serif`; oc.font = font;
      const w = Math.ceil(oc.measureText(text).width) + 24, h = Math.ceil(fontPx * 1.35); off.width = w; off.height = h;
      oc.font = font; oc.fillStyle = "#fff"; oc.textAlign = "center"; oc.textBaseline = "middle"; oc.fillText(text, w / 2, h / 2);
      const data = oc.getImageData(0, 0, w, h).data, step = Math.max(3, Math.round(fontPx / 18)), hold = 2.6;
      const cols = ["#ffffff", "#fff7d6", "#fde047", "#fbbf24", pal[1]];
      for (let y = 0; y < h; y += step) for (let x = 0; x < w; x += step) {
        if (data[(y * w + x) * 4 + 3] < 140) continue;
        addSpark({ form: true, big: true, sx: cx, sy: cy, x: cx, y: cy, tx: cx - w / 2 + x, ty: cy - h / 2 + y, ft: 0, fdur: .7 + Math.random() * .4, hold: hold + Math.random() * .5,
          color: cols[Math.floor(Math.random() * cols.length)], size: 2.6 + Math.random() * .6, delay: Math.random() * .15, trailLen: 6, strobe: Math.random() < .1 });
      }
      showGlows.push({ x: cx, y: cy, w: w * 1.35, h: h * 2.1, t: 0, T: .7 + .4 + hold + 1.1 });
      celeRings.push({ x: cx, y: cy, r: 6, maxR: Math.min(innerWidth * .5, 320), color: "#fde047", lw: 4, life: 1 });
      celeRings.push({ x: cx, y: cy, r: 4, maxR: Math.min(innerWidth * .36, 220), color: "#fff", lw: 2.5, life: 1 });
      celeFlash = Math.max(celeFlash, .22);
    }
    function explodeRocket(r) {
      if (r.type === "text") { const L = r.opts.lines; L.forEach((ln, k) => textBurst(ln, r.tx, r.ty + (k - (L.length - 1) / 2) * r.opts.font * 1.28, r.opts.font, r.pal)); }
      else showBurst(r.tx, r.ty, r.type, r.pal, r.scale);
    }
    function shatterHeroText() {
      const items = [[document.getElementById("heroSongTitle"), ["#fffbeb", "#fde047", "#fbbf24", "#fda4af"], 120], [document.querySelector(".hero-song-artist"), ["#fff1f2", "#fda4af", "#fb7185", "#fde047"], 70]];
      items.forEach(([el, cols, dens]) => {
        if (!el) return; const r = el.getBoundingClientRect(); if (r.width < 5) return;
        const n = Math.min(190, Math.round(r.width * r.height / dens)), mx = r.left + r.width / 2, my = r.top + r.height / 2;
        for (let i = 0; i < n; i++) {
          const x = r.left + Math.random() * r.width, y = r.top + Math.random() * r.height;
          const a = Math.atan2((y - my) * 1.4, (x - mx) * .7) + (Math.random() - .5) * .7, v = 1.8 + Math.random() * 6.5;
          addSpark({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v - 1.4, color: cols[Math.floor(Math.random() * cols.length)], gravity: .06, drag: .963, size: 1.5 + Math.random() * 2.2, decay: .011 + Math.random() * .012, trailLen: 6, strobe: Math.random() < .4 });
        }
      });
    }
    function runPreShow() {
      clearShow(); const W = innerWidth, H = innerHeight, P = i => SHOW_PALETTES[i % SHOW_PALETTES.length];
      const plan = [[80, .12, .24, .38, "peony"], [80, .88, .76, .36, "peony"], [650, .1, .16, .22, "ring"], [650, .9, .84, .24, "ring"], [1150, .25, .3, .3, "crackle"], [1150, .75, .7, .28, "crackle"], [1600, .5, .5, .14, "planet"]];
      plan.forEach(([ms, bx, tx, ty, type], i) => showAfter(ms, () => launchRocket(W * bx, W * tx, H * ty, type, P(i), .8)));
    }
    function runGrandFinale() {
      const W = innerWidth, H = innerHeight, cx = W / 2, P = i => SHOW_PALETTES[i % SHOW_PALETTES.length];
      const narrow = W < 640, bigFont = Math.min(W * .2, 190), midFont = Math.min(W * (narrow ? .13 : .068), 82);
      showAfter(0, () => { shatterHeroText(); spawnCelePortalFlash("255,240,180", .92); spawnCeleConfetti(cx, H * .5, 110, 15); });
      // Đợt 1: dàn pháo hình quạt
      [[.16, .34, "ring"], [.84, .34, "ring"], [.33, .18, "peony"], [.67, .18, "peony"], [.5, .1, "planet"]].forEach(([tx, ty, type], i) =>
        showAfter(260 + i * 140, () => launchRocket(cx + (tx - .5) * W * .5, W * tx, H * ty, type, P(i), 1.05)));
      // Đợt 2: pháo xếp thành chữ A4K67 và lời chúc
      showAfter(1500, () => launchRocket(cx, cx, H * (narrow ? .24 : .27), "text", P(0), 1, .95, { lines: ["A4K67"], font: bigFont }));
      // Đợt 3: tim & sao hai bên
      showAfter(2700, () => { launchRocket(W * .3, W * .2, H * .42, "heart", P(1), 1.1); launchRocket(W * .7, W * .8, H * .42, "heart", P(1), 1.1); });
      showAfter(3000, () => { launchRocket(W * .15, W * .12, H * .13, "star", P(0), 1.1); launchRocket(W * .85, W * .88, H * .13, "star", P(0), 1.1); });
      // Đợt 4: rèm liễu vàng
      [.08, .2, .8, .92].forEach((fx, i) => showAfter(3700 + i * 160, () => launchRocket(W * fx, W * fx, H * (.16 + (i % 2) * .08), "willow", P(5), 1.1)));
      // Đợt 5: dòng chữ MERRY CHRISTMAS
      showAfter(5700, () => launchRocket(cx, cx, H * (narrow ? .2 : .22), "text", P(2), 1, .95, { lines: narrow ? ["MERRY", "CHRISTMAS"] : ["MERRY CHRISTMAS"], font: midFont }));
      // Đợt 6: đại tiệc kết thúc
      for (let i = 0; i < 10; i++) showAfter(8600 + i * 120, () => launchRocket(W * (.08 + Math.random() * .84), W * (.08 + Math.random() * .84), H * (.12 + Math.random() * .3), ["crackle", "peony", "palm", "spiral", "ring"][i % 5], P(i), 1 + Math.random() * .2));
      showAfter(9300, () => { spawnCelePortalFlash("255,246,196", .6); spawnCeleConfetti(cx, -10, 60, 6); });
    }
    function drawShow(dt, time) {
      const step = dt * 60, ctxS = cctx;
      for (let i = showGlows.length - 1; i >= 0; i--) {
        const g = showGlows[i]; g.t += dt; const f = g.t / g.T; if (f >= 1) { showGlows.splice(i, 1); continue; }
        const al = f < .12 ? f / .12 : (f > .72 ? (1 - f) / .28 : 1);
        ctxS.save(); ctxS.translate(g.x, g.y); ctxS.scale(1, g.h / g.w);
        let gr = ctxS.createRadialGradient(0, 0, 0, 0, 0, g.w / 2); gr.addColorStop(0, `rgba(3,6,20,${.62 * al})`); gr.addColorStop(.6, `rgba(3,6,20,${.34 * al})`); gr.addColorStop(1, "rgba(3,6,20,0)");
        ctxS.fillStyle = gr; ctxS.fillRect(-g.w / 2, -g.w / 2, g.w, g.w);
        ctxS.globalCompositeOperation = "lighter";
        gr = ctxS.createRadialGradient(0, 0, 0, 0, 0, g.w * .42); gr.addColorStop(0, `rgba(253,224,71,${.2 * al})`); gr.addColorStop(1, "rgba(253,224,71,0)");
        ctxS.fillStyle = gr; ctxS.fillRect(-g.w / 2, -g.w / 2, g.w, g.w); ctxS.restore();
      }
      ctxS.save(); ctxS.globalCompositeOperation = "lighter"; ctxS.lineCap = "round";
      for (let i = showRockets.length - 1; i >= 0; i--) {
        const r = showRockets[i]; r.t += dt; const p = Math.min(1, r.t / r.T), e = 1 - Math.pow(1 - p, 2.2);
        r.x = r.x0 + (r.tx - r.x0) * e + Math.sin(r.t * 20 + i) * 2.2 * (1 - p); r.y = r.y0 + (r.ty - r.y0) * e;
        r.trail.push({ x: r.x, y: r.y }); if (r.trail.length > 20) r.trail.shift();
        for (let k = 1; k < r.trail.length; k++) {
          const f = k / r.trail.length; ctxS.strokeStyle = `rgba(255,${190 + Math.round(f * 60)},${110 + Math.round(f * 90)},${f * .85})`; ctxS.lineWidth = 3.2 * f;
          ctxS.beginPath(); ctxS.moveTo(r.trail[k - 1].x, r.trail[k - 1].y); ctxS.lineTo(r.trail[k].x, r.trail[k].y); ctxS.stroke();
        }
        ctxS.fillStyle = "#fff"; ctxS.beginPath(); ctxS.arc(r.x, r.y, 3, 0, 6.283); ctxS.fill();
        ctxS.fillStyle = "rgba(253,224,71,.4)"; ctxS.beginPath(); ctxS.arc(r.x, r.y, 8, 0, 6.283); ctxS.fill();
        if (Math.random() < .8) addSpark({ x: r.x, y: r.y, vx: (Math.random() - .5) * .9, vy: .5 + Math.random() * .9, gravity: .03, drag: .95, size: 1.2, decay: .055, color: "#fde68a", trailLen: 3 });
        if (p >= 1) { showRockets.splice(i, 1); explodeRocket(r); }
      }
      for (let i = showSparks.length - 1; i >= 0; i--) {
        const q = showSparks[i];
        if (q.delay > 0) { q.delay -= dt; continue; }
        if (q.form) {
          q.ft += dt; const f = q.ft / q.fdur;
          if (f < 1) { const e = 1 - Math.pow(1 - f, 3); q.x = q.sx + (q.tx - q.sx) * e; q.y = q.sy + (q.ty - q.sy) * e; q.trail.push({ x: q.x, y: q.y }); if (q.trail.length > q.trailLen) q.trail.shift(); }
          else if (q.ft < q.fdur + q.hold) { q.x = q.tx; q.y = q.ty; q.trail.length = 0; }
          else { q.form = false; q.vx = (Math.random() - .5) * 1.1; q.vy = -.2; q.gravity = .05; q.drag = .97; q.decay = .013 + Math.random() * .01; }
        } else {
          q.trail.push({ x: q.x, y: q.y }); if (q.trail.length > q.trailLen) q.trail.shift();
          q.x += q.vx * step; q.y += q.vy * step; q.vx *= Math.pow(q.drag, step); q.vy = q.vy * Math.pow(q.drag, step) + q.gravity * step; q.life -= q.decay * step;
        }
        if (q.life <= 0) {
          if (q.crackle) for (let c = 0; c < 4; c++) addSpark({ x: q.x, y: q.y, vx: (Math.random() - .5) * 4.5, vy: (Math.random() - .5) * 4.5, color: "#fff", size: 1.3, decay: .05, gravity: .03, drag: .94, trailLen: 3, strobe: true });
          showSparks.splice(i, 1); continue;
        }
        const al = Math.max(0, q.life * (q.strobe ? .4 + .6 * Math.abs(Math.sin(time * .03 + q.phase)) : 1));
        if (q.trail.length >= 2) {
          ctxS.globalAlpha = al * .6; ctxS.strokeStyle = q.color; ctxS.lineWidth = Math.max(.8, q.size * .7 * Math.min(1, q.life + .2));
          ctxS.beginPath(); ctxS.moveTo(q.trail[0].x, q.trail[0].y); for (let k = 1; k < q.trail.length; k++) ctxS.lineTo(q.trail[k].x, q.trail[k].y); ctxS.lineTo(q.x, q.y); ctxS.stroke();
        }
        ctxS.globalAlpha = al; ctxS.fillStyle = "#fff"; ctxS.beginPath(); ctxS.arc(q.x, q.y, Math.max(.8, q.size * .6), 0, 6.283); ctxS.fill();
        ctxS.globalAlpha = al * .4; ctxS.fillStyle = q.color; ctxS.beginPath(); ctxS.arc(q.x, q.y, q.size * 1.9, 0, 6.283); ctxS.fill();
        if (q.big) { ctxS.globalAlpha = al * .22; ctxS.beginPath(); ctxS.arc(q.x, q.y, q.size * 3.6, 0, 6.283); ctxS.fill(); }
      }
      ctxS.restore();
    }

    function renderCele(time) {
      const dt = Math.min(.05, Math.max(.001, (time - celeLastTime) / 1000));
      celeLastTime = time;
      const step = dt * 60, cw = innerWidth, ch = innerHeight;
      cctx.clearRect(0, 0, cw, ch);

      if (celeFlash > .004) {
        const fg = cctx.createRadialGradient(cw * .5, ch * .48, 20, cw * .5, ch * .48, Math.max(cw, ch) * .78);
        fg.addColorStop(0, `rgba(${celeFlashColor},${celeFlash})`);
        fg.addColorStop(.5, `rgba(${celeFlashColor},${celeFlash * .35})`);
        fg.addColorStop(1, "rgba(0,0,0,0)");
        cctx.fillStyle = fg; cctx.fillRect(0, 0, cw, ch);
        celeFlash = Math.max(0, celeFlash - dt * 1.3);
      }
      for (let i = celeRings.length - 1; i >= 0; i--) {
        const ring = celeRings[i];
        ring.r += (ring.maxR - ring.r) * Math.min(1, dt * 6.2); ring.life -= dt * 1.35;
        if (ring.life <= 0) { celeRings.splice(i, 1); continue; }
        cctx.save(); cctx.globalAlpha = Math.max(0, ring.life * .8); cctx.strokeStyle = ring.color;
        cctx.lineWidth = ring.lw * ring.life; cctx.beginPath(); cctx.arc(ring.x, ring.y, ring.r, 0, Math.PI * 2); cctx.stroke(); cctx.restore();
      }
      for (let i = celeParticles.length - 1; i >= 0; i--) {
        const p = celeParticles[i];
        if (p.kind === "spark") { p.trail.push({ x: p.x, y: p.y }); if (p.trail.length > 7) p.trail.shift(); }
        p.x += p.vx * step; p.y += p.vy * step;
        p.vx *= Math.pow(p.drag, step); p.vy = p.vy * Math.pow(p.drag, step) + p.gravity * step;
        p.life -= p.decay * step;
        if (p.life <= 0 || p.y > ch + 45) { celeParticles.splice(i, 1); continue; }
        if (p.kind === "confetti") {
          p.rot += p.vrot * step;
          cctx.save(); cctx.globalAlpha = Math.max(0, Math.min(1, p.life * 1.2));
          cctx.translate(p.x, p.y); cctx.rotate(p.rot); cctx.fillStyle = p.color; cctx.shadowColor = p.color; cctx.shadowBlur = 8;
          if (p.shape === "rect") cctx.fillRect(-p.size * .5, -p.size * .28, p.size, p.size * .56);
          else if (p.shape === "circle") { cctx.beginPath(); cctx.arc(0, 0, p.size * .36, 0, Math.PI * 2); cctx.fill(); }
          else if (p.shape === "star") drawMiniStar(cctx, p.size * .62);
          else drawMiniHeart(cctx, p.size * .68);
          cctx.restore();
        } else {
          const al = Math.max(0, p.life * (.4 + .6 * Math.abs(Math.sin(time * .03 + p.phase))));
          if (p.trail.length >= 2) {
            cctx.save(); cctx.globalAlpha = al * .6; cctx.strokeStyle = p.color; cctx.lineWidth = Math.max(.9, p.size * .72 * p.life);
            cctx.lineCap = "round"; cctx.beginPath(); cctx.moveTo(p.trail[0].x, p.trail[0].y); cctx.lineTo(p.x, p.y); cctx.stroke(); cctx.restore();
          }
          cctx.save(); cctx.globalAlpha = al; cctx.fillStyle = "#fff";
          cctx.beginPath(); cctx.arc(p.x, p.y, Math.max(.8, p.size * .6 * p.life), 0, Math.PI * 2); cctx.fill(); cctx.restore();
        }
      }
      drawShow(dt, time);
      if (celeParticles.length > 520) celeParticles.splice(0, celeParticles.length - 520);
      requestAnimationFrame(renderCele);
    }
    requestAnimationFrame(renderCele);

    // Tuyết nền hộp quà
    for (let i = 0; i < 48; i++) {
      const el = document.createElement("div"); el.className = "gift-flake";
      const s = Math.random() * 5 + 2;
      Object.assign(el.style, {
        width: `${s}px`, height: `${s}px`, left: `${Math.random() * 100}%`,
        opacity: (Math.random() * .65 + .25).toFixed(2),
        animationDuration: `${Math.random() * 8 + 7}s`, animationDelay: `${Math.random() * -12}s`
      });
      giftStars.appendChild(el);
    }

    // NHẠC & SPOTIFY SYNCED LYRICS
    const bagAudio = new Audio(BAG_AUDIO_URL); bagAudio.preload = "auto";
    let bagAudioPlaying = false, dynamicOffset = LYRIC_OFFSET, bagShowState = "idle";
    let bagShowStartTime = 0, activeLyricIdx = -2, lyricsUserHidden = false;
    let activeFillEl = null, waitBarFillEl = null, lastLyricBurstTime = 0;

    function findActiveLyricIndex(curT) {
      let idx = -1;
      for (let i = 0; i < BAG_LYRICS.length; i++) {
        if (curT >= BAG_LYRICS[i].t + dynamicOffset) idx = i; else break;
      }
      return idx;
    }
    function stopBagShow() {
      bagAudio.pause(); bagAudioPlaying = false; bagShowState = "idle";
      clearShow();
      activeLyricIdx = -2; activeFillEl = null; waitBarFillEl = null;
      songHeroOverlay.classList.remove("visible", "explode-out");
      spotifyLyricsEl.classList.remove("visible");
      nowPlayingPill.classList.remove("visible");
    }
    bagAudio.addEventListener("ended", () => {
      bagAudioPlaying = false; bagShowState = "idle";
      nowPlayingPill.classList.remove("visible"); spotifyLyricsEl.classList.remove("visible");
    });
    btnToggleLyrics.addEventListener("click", e => {
      e.stopPropagation(); lyricsUserHidden = !lyricsUserHidden;
      spotifyLyricsEl.classList.toggle("hidden-by-user", lyricsUserHidden);
      btnToggleLyrics.textContent = lyricsUserHidden ? "🙈" : "👁";
      showToast(lyricsUserHidden ? "Đã ẩn lời bài hát" : "Đã hiện lời bài hát");
    });
    btnStopMusic.addEventListener("click", e => { e.stopPropagation(); stopBagShow(); });
    addEventListener("keydown", e => {
      if (bagShowState === "idle") return;
      if (e.code === "KeyD") {
        syncDebug = !syncDebug;
        showToast(syncDebug ? "Bật căn giây (←/→ ±0.5s, Space in giây)" : "Đã tắt căn giây");
      } else if (syncDebug && e.code === "ArrowLeft") {
        dynamicOffset -= .5; activeLyricIdx = -2; console.log("LYRIC_OFFSET =", dynamicOffset.toFixed(1));
      } else if (syncDebug && e.code === "ArrowRight") {
        dynamicOffset += .5; activeLyricIdx = -2; console.log("LYRIC_OFFSET =", dynamicOffset.toFixed(1));
      } else if (syncDebug && e.code === "Space") {
        e.preventDefault(); console.log(`t = ${(bagAudio.currentTime || 0).toFixed(2)}s`);
      }
    });

    function triggerBagFireworkSequence() {
      if (!BAG_AUDIO_URL) return;
      if (bagShowState !== "idle" || !bagAudio.paused) { stopBagShow(); return; }
      bagAudio.currentTime = 0; dynamicOffset = LYRIC_OFFSET; activeLyricIdx = -2;
      lyricsUserHidden = false; btnToggleLyrics.textContent = "👁";
      spotifyLyricsEl.classList.remove("hidden-by-user", "visible");
      songHeroOverlay.classList.remove("visible", "explode-out");
      nowPlayingPill.classList.remove("visible");
      bagShowState = "waiting";
      bagAudio.play().then(() => {
        if (bagShowState !== "waiting") return;
        bagAudioPlaying = true; bagShowState = "growing"; bagShowStartTime = performance.now();
        songHeroOverlay.classList.add("visible"); runPreShow();
      }).catch(() => {
        bagAudioPlaying = false; bagShowState = "idle";
        showToast("Không phát được nhạc — kiểm tra mạng hoặc bấm lại túi nhé!");
      });
    }

    function buildSpotifyLineEl(text, cls) {
      const div = document.createElement("div"); div.className = `sp-line ${cls}`; div.textContent = text; return div;
    }
    function renderSpotifyLyricsDOM(idx) {
      spTrackEl.innerHTML = ""; activeFillEl = null; waitBarFillEl = null;
      const pal = FIREWORK_PALETTES[Math.max(0, idx) % FIREWORK_PALETTES.length];
      spotifyLyricsEl.style.setProperty("--sp-c1", pal.c1);
      spotifyLyricsEl.style.setProperty("--sp-c2", pal.c2);
      spotifyLyricsEl.style.setProperty("--sp-c3", pal.c3);
      spotifyLyricsEl.style.setProperty("--sp-glow", pal.glow);

      if (idx - 2 >= 0) spTrackEl.appendChild(buildSpotifyLineEl(BAG_LYRICS[idx - 2].text, "prev-2"));
      if (idx - 1 >= 0) spTrackEl.appendChild(buildSpotifyLineEl(BAG_LYRICS[idx - 1].text, "prev-1"));

      if (idx < 0) {
        const box = document.createElement("div"); box.className = "sp-intro-wait";
        box.innerHTML = `<div class="sp-dots"><span></span><span></span><span></span></div>`;
        const bar = document.createElement("div"); bar.className = "sp-wait-bar";
        waitBarFillEl = document.createElement("div"); bar.appendChild(waitBarFillEl); box.appendChild(bar);
        spTrackEl.appendChild(box);
      } else {
        const activeDiv = document.createElement("div"); activeDiv.className = "sp-line active";
        const wrap = document.createElement("span"); wrap.className = "sp-karaoke";
        const stroke = document.createElement("span"); stroke.className = "sp-stroke"; stroke.textContent = BAG_LYRICS[idx].text;
        activeFillEl = document.createElement("span"); activeFillEl.className = "sp-fill"; activeFillEl.textContent = BAG_LYRICS[idx].text;
        wrap.append(stroke, activeFillEl); activeDiv.appendChild(wrap); spTrackEl.appendChild(activeDiv);
      }

      if (idx + 1 < BAG_LYRICS.length) {
        const n1 = document.createElement("div"); n1.className = "sp-line next-1";
        if (idx < 0) {
          const b = document.createElement("span"); b.className = "sp-next-tag"; b.textContent = "SẮP HÁT";
          n1.append(b, document.createElement("br"));
        }
        n1.appendChild(document.createTextNode(BAG_LYRICS[idx + 1].text));
        spTrackEl.appendChild(n1);
      }
      if (idx + 2 < BAG_LYRICS.length) spTrackEl.appendChild(buildSpotifyLineEl(BAG_LYRICS[idx + 2].text, "next-2"));

      spTrackEl.classList.remove("shift-anim"); void spTrackEl.offsetWidth; spTrackEl.classList.add("shift-anim");
    }

    function updateSpotifyLyrics(curT, nowMs) {
      const dur = bagAudio.duration || 164.16;
      pillTimeEl.textContent = `${formatTime(curT)} / ${formatTime(dur)}`;
      pillProgressFill.style.width = `${Math.min(100, Math.max(0, (curT / dur) * 100)).toFixed(2)}%`;

      const idx = findActiveLyricIndex(curT);
      if (idx !== activeLyricIdx) {
        const wasInit = activeLyricIdx !== -2;
        activeLyricIdx = idx; renderSpotifyLyricsDOM(idx);
        if (wasInit && idx >= 0 && !lyricsUserHidden) {
          const pal = FIREWORK_PALETTES[idx % FIREWORK_PALETTES.length];
          const gapMs = nowMs - lastLyricBurstTime; lastLyricBurstTime = nowMs;
          const cx = width * .5, cy = height * .49;
          if (gapMs > 1250) {
            spawnFireworkBurst(cx, cy, pal.sparks, 58, 3, 9.8, 1.05, true);
            spawnShockwave(cx, cy, Math.min(width, height) * .34, pal.c2, 4);
            const sp = Math.min(width * .34, 340);
            spawnFireworkBurst(cx - sp, cy - height * .14, pal.sparks, 24, 2, 5.8, .82, true);
            spawnFireworkBurst(cx + sp, cy - height * .12, pal.sparks, 24, 2, 5.8, .82, true);
            centerFlash = Math.max(centerFlash, .25);
          } else {
            spawnFireworkBurst(cx, cy, pal.sparks, 24, 2.5, 7.6, .85, false);
            spawnShockwave(cx, cy, Math.min(width, height) * .22, pal.c2, 2.4);
          }
        }
      }
      if (activeLyricIdx < 0 && waitBarFillEl) {
        const pct = Math.min(100, Math.max(0, (curT / Math.max(1, BAG_LYRICS[0].t + dynamicOffset)) * 100));
        waitBarFillEl.style.width = `${pct.toFixed(1)}%`;
      } else if (activeLyricIdx >= 0 && activeFillEl) {
        const sT = BAG_LYRICS[activeLyricIdx].t + dynamicOffset;
        const eT = activeLyricIdx + 1 < BAG_LYRICS.length ? BAG_LYRICS[activeLyricIdx + 1].t + dynamicOffset : sT + 4.4;
        const pct = Math.min(102, Math.max(0, ((curT - sT) / Math.max(.45, Math.min(eT - sT, 6.5))) * 100));
        activeFillEl.style.setProperty("--p", `${pct.toFixed(1)}%`);
      }
    }

    function drawSantaSack(c, baseR, time, charge) {
      c.save();
      const backGlow = c.createRadialGradient(0, baseR * .1, baseR * .1, 0, baseR * .1, baseR * 1.9);
      backGlow.addColorStop(0, `rgba(253,224,71,${.42 + charge * .4})`);
      backGlow.addColorStop(.45, `rgba(244,63,94,${.26 + charge * .25})`);
      backGlow.addColorStop(1, "rgba(244,63,94,0)");
      c.fillStyle = backGlow; c.beginPath(); c.arc(0, baseR * .1, baseR * 1.9, 0, Math.PI * 2); c.fill();

      const neckY = -baseR * .56;
      c.beginPath(); c.moveTo(-baseR * .26, neckY);
      c.bezierCurveTo(-baseR * .52, neckY - baseR * .34, -baseR * .24, neckY - baseR * .48, 0, neckY - baseR * .36);
      c.bezierCurveTo(baseR * .26, neckY - baseR * .48, baseR * .54, neckY - baseR * .32, baseR * .26, neckY);
      c.closePath();
      const tg = c.createLinearGradient(0, neckY - baseR * .48, 0, neckY);
      tg.addColorStop(0, "#fb7185"); tg.addColorStop(1, "#9f1239");
      c.fillStyle = tg; c.fill(); c.strokeStyle = "rgba(253,224,71,.7)"; c.lineWidth = 2; c.stroke();

      c.beginPath(); c.moveTo(-baseR * .28, neckY);
      c.bezierCurveTo(-baseR * .92, -baseR * .18, -baseR * 1.08, baseR * .78, -baseR * .32, baseR * .92);
      c.quadraticCurveTo(0, baseR * .99, baseR * .32, baseR * .92);
      c.bezierCurveTo(baseR * 1.08, baseR * .78, baseR * .92, -baseR * .18, baseR * .28, neckY);
      c.closePath();
      const bg = c.createRadialGradient(-baseR * .28, -baseR * .08, baseR * .12, 0, baseR * .25, baseR * 1.15);
      bg.addColorStop(0, charge > .6 ? "#fef08a" : "#ff4d6d");
      bg.addColorStop(.28, "#e11d48"); bg.addColorStop(.75, "#9f1239"); bg.addColorStop(1, "#4c0519");
      c.fillStyle = bg; c.fill();
      c.strokeStyle = `rgba(253,224,71,${.55 + charge * .45})`; c.lineWidth = 2.6 + charge * 1.5; c.stroke();

      c.strokeStyle = "rgba(255,255,255,.28)"; c.lineWidth = baseR * .11; c.lineCap = "round";
      c.beginPath(); c.arc(-baseR * .06, baseR * .18, baseR * .62, Math.PI * .92, Math.PI * 1.32); c.stroke();

      c.fillStyle = "#fffbeb"; c.shadowColor = "rgba(255,255,255,.6)"; c.shadowBlur = 10;
      for (let i = -3; i <= 3; i++) { c.beginPath(); c.arc(i * baseR * .085, neckY - 1, baseR * .088, 0, Math.PI * 2); c.fill(); }
      c.shadowBlur = 0;

      const rg = c.createLinearGradient(-baseR * .35, neckY, baseR * .35, neckY);
      rg.addColorStop(0, "#ca8a04"); rg.addColorStop(.5, "#fef08a"); rg.addColorStop(1, "#ca8a04");
      c.strokeStyle = rg; c.lineWidth = Math.max(5, baseR * .11);
      c.beginPath(); c.moveTo(-baseR * .3, neckY + baseR * .03); c.quadraticCurveTo(0, neckY + baseR * .12, baseR * .3, neckY + baseR * .03); c.stroke();

      const sw = Math.sin(time * .01) * baseR * .08;
      c.lineWidth = Math.max(3, baseR * .065);
      c.beginPath();
      c.moveTo(0, neckY + baseR * .08); c.quadraticCurveTo(-baseR * .22 + sw, neckY + baseR * .28, -baseR * .18 + sw * 1.4, neckY + baseR * .44);
      c.moveTo(0, neckY + baseR * .08); c.quadraticCurveTo(baseR * .22 - sw, neckY + baseR * .28, baseR * .2 - sw * 1.4, neckY + baseR * .42);
      c.stroke();

      c.font = `900 ${Math.round(baseR * .78)}px 'Be Vietnam Pro',sans-serif`;
      c.textAlign = "center"; c.textBaseline = "middle";
      c.shadowColor = "rgba(253,224,71,.95)"; c.shadowBlur = 16 + charge * 18;
      c.fillStyle = "#fef08a"; c.fillText("♪", 0, baseR * .28);
      c.restore();
    }

    function spawnFireworkBurst(x, y, colors, count, sMin, sMax, scale = 1, strobe = true) {
      for (let i = 0; i < count; i++) {
        const a = (Math.PI * 2 * i) / count + (Math.random() - .5) * .22;
        const ring = i % 3 === 0 ? 1 : (i % 3 === 1 ? .68 : .42);
        const spd = (sMin + Math.random() * (sMax - sMin)) * ring;
        burstParticles.push({
          x, y, vx: Math.cos(a) * spd, vy: Math.sin(a) * spd - .35,
          size: (Math.random() * 2.8 + 1.4) * scale, color: colors[Math.floor(Math.random() * colors.length)],
          life: 1, decay: .0085 + Math.random() * .006, gravity: .055, drag: .972,
          strobe: strobe && Math.random() < .48, phase: Math.random() * Math.PI * 2, trail: [{ x, y }]
        });
      }
      if (burstParticles.length > 680) burstParticles.splice(0, burstParticles.length - 680);
    }
    function spawnShockwave(x, y, maxR, color, lineWidth = 4) {
      shockwaves.push({ x, y, r: 8, maxR, color, lineWidth, life: 1 });
    }
    function spawnStarSpiralCascade() {
      spiralSparks = [];
      for (let i = 0; i < 68; i++) {
        spiralSparks.push({
          t: -i * .026, speed: .52 + Math.random() * .14, turns: 4.5,
          phase: (i % 2) * Math.PI, size: 2.3 + Math.random() * 2.2,
          color: i % 3 === 0 ? "#fff" : (i % 3 === 1 ? "#fde047" : "#6ee7b7")
        });
      }
    }

    function drawBagShowOverlay(time, dt) {
      const cx = width * .5, cy = height * .5;
      // Anamorphic supernova flare khi bấm ngôi sao
      if (starAnamorphic > .008) {
        fctx.save();
        const beamH = 14 + starAnamorphic * 30, beamW = width * (.7 + starAnamorphic * .68);
        const hg = fctx.createLinearGradient(starFlashX - beamW, starFlashY, starFlashX + beamW, starFlashY);
        hg.addColorStop(0, "rgba(255,250,210,0)");
        hg.addColorStop(.35, `rgba(253,224,71,${starAnamorphic * .5})`);
        hg.addColorStop(.5, `rgba(255,255,255,${Math.min(1, starAnamorphic)})`);
        hg.addColorStop(.65, `rgba(253,224,71,${starAnamorphic * .5})`);
        hg.addColorStop(1, "rgba(255,250,210,0)");
        fctx.fillStyle = hg; fctx.fillRect(starFlashX - beamW, starFlashY - beamH / 2, beamW * 2, beamH);

        const vg = fctx.createLinearGradient(starFlashX, starFlashY - height * .72, starFlashX, starFlashY + height * .72);
        vg.addColorStop(0, "rgba(255,250,210,0)");
        vg.addColorStop(.5, `rgba(255,255,232,${starAnamorphic * .84})`);
        vg.addColorStop(1, "rgba(255,250,210,0)");
        fctx.fillStyle = vg; fctx.fillRect(starFlashX - beamH * .45, starFlashY - height * .72, beamH * .9, height * 1.44);

        const cR = 100 + starAnamorphic * 225;
        const cg = fctx.createRadialGradient(starFlashX, starFlashY, 4, starFlashX, starFlashY, cR);
        cg.addColorStop(0, `rgba(255,255,255,${Math.min(1, starAnamorphic * 1.2)})`);
        cg.addColorStop(.35, `rgba(253,224,71,${starAnamorphic * .62})`);
        cg.addColorStop(1, "rgba(253,224,71,0)");
        fctx.fillStyle = cg; fctx.beginPath(); fctx.arc(starFlashX, starFlashY, cR, 0, Math.PI * 2); fctx.fill();
        fctx.restore();
        starAnamorphic = Math.max(0, starAnamorphic - dt * .85);
      }

      if (centerFlash > .005) {
        const fg = fctx.createRadialGradient(cx, height * .44, 10, cx, height * .44, Math.max(width, height) * .78);
        fg.addColorStop(0, `rgba(255,250,210,${centerFlash})`);
        fg.addColorStop(.4, `rgba(253,224,71,${centerFlash * .35})`);
        fg.addColorStop(1, "rgba(0,0,0,0)");
        fctx.fillStyle = fg; fctx.fillRect(0, 0, width, height);
        centerFlash = Math.max(0, centerFlash - dt * 1.35);
      }

      if (bagShowState === "waiting") {
        fctx.save(); fctx.fillStyle = "rgba(3,7,18,.45)"; fctx.fillRect(0, 0, width, height);
        const sp = time * .006;
        fctx.strokeStyle = "#fde047"; fctx.lineWidth = 3.5; fctx.lineCap = "round";
        fctx.beginPath(); fctx.arc(cx, cy - 22, 24, sp, sp + Math.PI * 1.35); fctx.stroke();
        fctx.font = "700 17px 'Be Vietnam Pro',sans-serif"; fctx.fillStyle = "#fef08a";
        fctx.textAlign = "center"; fctx.textBaseline = "middle";
        fctx.fillText("Đang tải nhạc Giáng sinh...", cx, cy + 28); fctx.restore();
        return;
      }

      if (bagShowState === "growing") {
        const elapsed = (time - bagShowStartTime) / 1000, growDur = 2.25;
        const p = Math.min(1, elapsed / growDur);
        const ease = p < 1 ? 1 + 2.1 * Math.pow(p - 1, 3) + 1.1 * Math.pow(p - 1, 2) : 1;
        const charge = Math.max(0, (p - .55) / .45);
        const sx = charge > 0 ? Math.sin(time * .085) * charge * 9 : 0;
        const sy = charge > 0 ? Math.cos(time * .075) * charge * 6 : 0;
        const sackY = height * .36, baseR = Math.max(46, Math.min(72, height * .095));
        const sc = Math.max(.2, .3 + ease * .78 + charge * .14 * Math.sin(time * .04));

        fctx.save();
        const dg = fctx.createRadialGradient(cx, sackY, 20, cx, cy, Math.max(width, height) * .85);
        dg.addColorStop(0, `rgba(28,12,34,${.42 + p * .28})`);
        dg.addColorStop(.5, `rgba(5,10,26,${.62 + p * .22})`);
        dg.addColorStop(1, `rgba(2,4,12,${.78 + p * .12})`);
        fctx.fillStyle = dg; fctx.fillRect(0, 0, width, height);

        fctx.save(); fctx.translate(cx + sx, sackY + sy);
        fctx.save(); fctx.rotate(time * .0009); fctx.strokeStyle = `rgba(253,224,71,${.42 + charge * .4})`;
        fctx.lineWidth = 2; fctx.setLineDash([12, 10]); fctx.beginPath(); fctx.arc(0, 0, baseR * (1.58 + p * .18), 0, Math.PI * 2); fctx.stroke(); fctx.restore();
        fctx.save(); fctx.rotate(-time * .00065); fctx.strokeStyle = `rgba(251,113,133,${.35 + charge * .35})`;
        fctx.lineWidth = 1.6; fctx.setLineDash([4, 14]); fctx.beginPath(); fctx.arc(0, 0, baseR * (1.88 + p * .22), 0, Math.PI * 2); fctx.stroke(); fctx.restore();

        const bars = 40, eqR = baseR * 1.24;
        for (let i = 0; i < bars; i++) {
          const ang = (i / bars) * Math.PI * 2 + time * .0006;
          const wv = Math.abs(Math.sin(time * .011 + i * .55) * Math.cos(time * .006 + i * .28));
          const len = (10 + wv * 28 + charge * 18) * Math.min(1, p * 2.2);
          fctx.strokeStyle = i % 2 === 0 ? `rgba(253,224,71,${.55 + wv * .45})` : `rgba(253,164,175,${.5 + wv * .45})`;
          fctx.lineWidth = 3.2; fctx.lineCap = "round";
          fctx.beginPath(); fctx.moveTo(Math.cos(ang) * eqR, Math.sin(ang) * eqR);
          fctx.lineTo(Math.cos(ang) * (eqR + len), Math.sin(ang) * (eqR + len)); fctx.stroke();
        }
        for (let s = 0; s < 12; s++) {
          const a = (s / 12) * Math.PI * 2 + time * .0022, r = baseR * (1.52 + .16 * Math.sin(time * .005 + s));
          fctx.fillStyle = s % 2 === 0 ? "#fef08a" : "#fff";
          fctx.beginPath(); fctx.arc(Math.cos(a) * r, Math.sin(a) * r, 2.5 + (s % 2), 0, Math.PI * 2); fctx.fill();
        }
        fctx.scale(sc, sc); drawSantaSack(fctx, baseR, time, charge);
        fctx.restore(); fctx.restore();

        if (elapsed >= growDur) {
          bagShowState = "exploded";
          runGrandFinale();
          songHeroOverlay.classList.remove("visible"); songHeroOverlay.classList.add("explode-out");
          nowPlayingPill.classList.add("visible"); spotifyLyricsEl.classList.add("visible");
          lastLyricBurstTime = time; centerFlash = .88;
          spawnFireworkBurst(cx, sackY, FIREWORK_PALETTES[0].sparks, 110, 4, 14, 1.35, true);
          spawnFireworkBurst(cx, sackY, FIREWORK_PALETTES[1].sparks, 70, 3, 11, 1.15, true);
          spawnShockwave(cx, sackY, Math.max(width, height) * .45, "#fde047", 7);
          spawnShockwave(cx, sackY, Math.max(width, height) * .3, "#fb7185", 4);
        }
      } else if (bagShowState === "exploded") {
        fctx.fillStyle = lyricsUserHidden ? "rgba(4,8,20,0)" : "rgba(4,8,20,.22)";
        fctx.fillRect(0, 0, width, height);
        updateSpotifyLyrics(bagAudio.currentTime || 0, time);
      }

      if (syncDebug && bagShowState !== "idle") {
        fctx.save(); fctx.fillStyle = "rgba(2,6,23,.88)"; fctx.strokeStyle = "rgba(253,224,71,.65)"; fctx.lineWidth = 1.5;
        fctx.beginPath(); fctx.roundRect(14, 14, 348, 56, 10); fctx.fill(); fctx.stroke();
        fctx.font = "700 13px 'Chakra Petch',monospace"; fctx.fillStyle = "#fde047"; fctx.textAlign = "left"; fctx.textBaseline = "top";
        fctx.fillText(`t = ${(bagAudio.currentTime || 0).toFixed(2)}s  |  offset = ${dynamicOffset >= 0 ? "+" : ""}${dynamicOffset.toFixed(1)}s`, 26, 22);
        fctx.font = "500 11.5px 'Be Vietnam Pro',sans-serif"; fctx.fillStyle = "#cbd5e1";
        fctx.fillText("←/→ chỉnh ±0.5s  •  Space in mốc giây (F12)  •  D ẩn", 26, 44);
        fctx.restore();
      }
    }

    function drawFxParticles(time, dt) {
      const step = dt * 60;
      for (let i = spiralSparks.length - 1; i >= 0; i--) {
        const sp = spiralSparks[i]; sp.t += sp.speed * dt;
        if (sp.t < 0) continue;
        if (sp.t > 1.05) { spiralSparks.splice(i, 1); continue; }
        const pr = Math.min(1, sp.t), y = treeTopY + (treeBottomY - treeTopY) * pr;
        const maxR = 24 + pr * (isWideScreen ? Math.min(205, width * .2) : Math.min(165, width * .4));
        const ang = pr * Math.PI * 2 * sp.turns + sp.phase, x = treeCenterX + Math.cos(ang) * maxR;
        const al = Math.max(0, (.55 + .45 * Math.sin(ang)) * (pr > .85 ? (1 - pr) / .15 : 1));
        fctx.save(); fctx.globalAlpha = al; fctx.shadowColor = sp.color; fctx.shadowBlur = 14;
        fctx.fillStyle = "#fff"; fctx.beginPath(); fctx.arc(x, y, sp.size, 0, Math.PI * 2); fctx.fill();
        fctx.fillStyle = sp.color; fctx.beginPath(); fctx.arc(x, y, sp.size * 1.9, 0, Math.PI * 2); fctx.fill(); fctx.restore();
      }
      for (let i = shockwaves.length - 1; i >= 0; i--) {
        const sw = shockwaves[i]; sw.r += (sw.maxR - sw.r) * Math.min(1, dt * 6.5); sw.life -= dt * 1.25;
        if (sw.life <= 0) { shockwaves.splice(i, 1); continue; }
        fctx.save(); fctx.globalAlpha = Math.max(0, sw.life * .8); fctx.strokeStyle = sw.color;
        fctx.lineWidth = sw.lineWidth * sw.life; fctx.beginPath(); fctx.arc(sw.x, sw.y, sw.r, 0, Math.PI * 2); fctx.stroke(); fctx.restore();
      }
      for (let i = burstParticles.length - 1; i >= 0; i--) {
        const p = burstParticles[i]; p.trail.push({ x: p.x, y: p.y }); if (p.trail.length > 7) p.trail.shift();
        p.x += p.vx * step; p.y += p.vy * step;
        p.vx *= Math.pow(p.drag, step); p.vy = p.vy * Math.pow(p.drag, step) + p.gravity * step;
        p.life -= p.decay * step;
        if (p.life <= 0) { burstParticles.splice(i, 1); continue; }
        const st = p.strobe && p.life < .55 ? (.35 + .65 * Math.abs(Math.sin(time * .03 + p.phase))) : 1;
        const al = Math.max(0, p.life * st);
        if (p.trail.length >= 2) {
          fctx.save(); fctx.globalAlpha = al * .65; fctx.strokeStyle = p.color; fctx.lineWidth = Math.max(.8, p.size * .75 * p.life);
          fctx.lineCap = "round"; fctx.beginPath(); fctx.moveTo(p.trail[0].x, p.trail[0].y); fctx.lineTo(p.x, p.y); fctx.stroke(); fctx.restore();
        }
        fctx.save(); fctx.globalAlpha = al; fctx.fillStyle = "#fff";
        fctx.beginPath(); fctx.arc(p.x, p.y, Math.max(.8, p.size * .62 * p.life), 0, Math.PI * 2); fctx.fill();
        fctx.globalAlpha = al * .45; fctx.fillStyle = p.color;
        fctx.beginPath(); fctx.arc(p.x, p.y, p.size * 1.9 * p.life, 0, Math.PI * 2); fctx.fill(); fctx.restore();
      }
    }

    // NHÂN VẬT LẤP LÓ GÓC TRÁI
    let sneakyCharOut = false, sneakySlideProgress = 0;
    let sneakyBounds = { x:0,y:0,w:0,h:0 }, sneakyBagBounds = { x:0,y:0,w:0,h:0 }, sneakyReadyImg = null;
    function createFallbackSneakyCharSvg() {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 180 220" width="180" height="220"><path d="M22,120 Q8,150 25,180 Q55,195 75,165 L65,112 Z" fill="#d4b483" stroke="#5c4033" stroke-width="4"/><path d="M52,110 L42,95 L72,92 L66,112 Z" fill="#c19a6b" stroke="#5c4033" stroke-width="3"/><text x="38" y="160" font-family="monospace" font-weight="bold" font-size="34" fill="#4a3520" transform="rotate(-15 38 160)">$</text><path d="M52,102 Q95,95 135,115 L145,215 L45,215 Z" fill="#1e242b" stroke="#0b0e11" stroke-width="4"/><rect x="64" y="24" width="62" height="74" rx="30" fill="#171a1e" stroke="#050607" stroke-width="4"/><rect x="74" y="45" width="46" height="17" rx="7" fill="#f5cba7"/><rect x="76" y="47" width="18" height="12" rx="3" fill="rgba(255,255,255,0.35)" stroke="#cbd5e1" stroke-width="2.5"/><rect x="100" y="47" width="18" height="12" rx="3" fill="rgba(255,255,255,0.35)" stroke="#cbd5e1" stroke-width="2.5"/><circle cx="85" cy="53" r="2.2" fill="#111"/><circle cx="109" cy="53" r="2.2" fill="#111"/><ellipse cx="97" cy="74" rx="14" ry="8" fill="#f5cba7"/><path d="M88,73 Q97,81 106,73 Z" fill="#fff"/></svg>`;
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
    }
    function processTransparentBlackBg(imgEl) {
      try {
        const off = document.createElement("canvas"); off.width = imgEl.naturalWidth || imgEl.width; off.height = imgEl.naturalHeight || imgEl.height;
        const octx = off.getContext("2d"); octx.drawImage(imgEl, 0, 0);
        const imgData = octx.getImageData(0, 0, off.width, off.height), d = imgData.data, w = off.width, h = off.height;
        const vis = new Uint8Array(w * h), stk = [0, w - 1, (h - 1) * w, h * w - 1];
        while (stk.length) {
          const cur = stk.pop(); if (vis[cur]) continue; vis[cur] = 1;
          const p = cur * 4; if (d[p] >= 24 || d[p + 1] >= 24 || d[p + 2] >= 24) continue;
          d[p + 3] = 0; const cx = cur % w, cy = (cur - cx) / w;
          if (cx > 0) stk.push(cur - 1); if (cx < w - 1) stk.push(cur + 1);
          if (cy > 0) stk.push(cur - w); if (cy < h - 1) stk.push(cur + w);
        }
        for (let y = Math.floor(h * .85); y < h; y++) for (let x = Math.floor(w * .78); x < w; x++) d[(y * w + x) * 4 + 3] = 0;
        octx.putImageData(imgData, 0, 0); sneakyReadyImg = off;
      } catch { sneakyReadyImg = imgEl; }
    }
    function initSneakyCharacter() {
      const img = new Image(); img.crossOrigin = "anonymous";
      img.onload = () => processTransparentBlackBg(img);
      img.onerror = () => { const fb = new Image(); fb.onload = () => sneakyReadyImg = fb; fb.src = createFallbackSneakyCharSvg(); };
      img.src = SNEAKY_CHAR_URL || createFallbackSneakyCharSvg();
    }
    function isHitSneakyBag(x, y) {
      return sneakyReadyImg && growthProgress > .45 && sneakyCharOut && sneakySlideProgress >= .7 &&
        x >= sneakyBagBounds.x - 10 && x <= sneakyBagBounds.x + sneakyBagBounds.w + 10 &&
        y >= sneakyBagBounds.y - 10 && y <= sneakyBagBounds.y + sneakyBagBounds.h + 10;
    }
    function isHitSneakyChar(x, y) {
      return sneakyReadyImg && growthProgress > .45 &&
        x >= sneakyBounds.x - 10 && x <= sneakyBounds.x + sneakyBounds.w + 10 &&
        y >= sneakyBounds.y - 10 && y <= sneakyBounds.y + sneakyBounds.h + 10;
    }
    function drawSneakyCharacter(time) {
      if (!sneakyReadyImg || growthProgress <= .45 || treeOutlinePath.length < 10) return;
      sneakySlideProgress += ((sneakyCharOut ? 1 : 0) - sneakySlideProgress) * .09;
      const lc = treeOutlinePath[8], charH = Math.max(88, Math.min(132, height * .172));
      const aspect = sneakyReadyImg.width && sneakyReadyImg.height ? sneakyReadyImg.width / sneakyReadyImg.height : .78;
      const charW = charH * aspect;
      const hideX = lc.x + charW * .12 - Math.sin(time * .004) * (1 - sneakySlideProgress) * 5;
      const outX = Math.max(14, lc.x - charW * .74), drawX = hideX + (outX - hideX) * sneakySlideProgress;
      const drawY = lc.y - charH * .74 + (sneakyCharOut ? -Math.abs(Math.sin(time * .0075)) * 6 : Math.sin(time * .003) * 2);
      sneakyBounds = { x: drawX, y: drawY, w: charW, h: charH };
      sneakyBagBounds = { x: drawX, y: drawY + charH * .3, w: charW * .42, h: charH * .38 };

      if (sneakySlideProgress > .65 && bagShowState === "idle") {
        const bx = sneakyBagBounds.x + sneakyBagBounds.w * .5, by = sneakyBagBounds.y + sneakyBagBounds.h * .5;
        const r = 24 + 8 * Math.sin(time * .007), bg = ctx.createRadialGradient(bx, by, 4, bx, by, r);
        bg.addColorStop(0, "rgba(253,224,71,.5)"); bg.addColorStop(1, "rgba(253,224,71,0)");
        ctx.fillStyle = bg; ctx.beginPath(); ctx.arc(bx, by, r, 0, Math.PI * 2); ctx.fill();
      }
      ctx.save(); ctx.translate(drawX + charW / 2, drawY + charH);
      ctx.rotate((-.16 + Math.sin(time * .004) * .04) * (1 - sneakySlideProgress));
      ctx.shadowColor = "rgba(0,0,0,.85)"; ctx.shadowBlur = 14;
      ctx.drawImage(sneakyReadyImg, -charW / 2, -charH, charW, charH); ctx.restore();

      if (bagAudioPlaying && sneakySlideProgress > .65) {
        const pr = (time * .032) % 28;
        ctx.save(); ctx.font = "bold 17px sans-serif"; ctx.fillStyle = "#fde047";
        ctx.globalAlpha = Math.max(0, 1 - pr / 28);
        ctx.fillText("🎵", sneakyBagBounds.x + sneakyBagBounds.w * .45 + Math.sin(time * .01) * 6, sneakyBagBounds.y - 6 - pr);
        ctx.restore();
      }
      if (sneakySlideProgress > .65) {
        ctx.save(); ctx.globalAlpha = Math.min(1, (sneakySlideProgress - .65) / .35);
        const msg = bagAudioPlaying ? "♪ Đang phát nhạc (Bấm túi để tắt)" : "Ông già Noel A4K67! Bấm túi nhé 💰";
        ctx.font = "700 11.5px 'Be Vietnam Pro',sans-serif";
        const bw = ctx.measureText(msg).width + 22, bh = 30;
        const bx = Math.max(10, drawX + charW * .5 - bw / 2), by = drawY - bh - 10;
        ctx.fillStyle = "rgba(255,251,235,.96)"; ctx.strokeStyle = "#f59e0b"; ctx.lineWidth = 1.8;
        ctx.shadowColor = "rgba(251,191,36,.35)"; ctx.shadowBlur = 12;
        drawRoundedRect(bx, by, bw, bh, 10); ctx.fill(); ctx.stroke(); ctx.shadowBlur = 0;
        ctx.beginPath(); ctx.moveTo(drawX + charW * .45 - 5, by + bh); ctx.lineTo(drawX + charW * .45, by + bh + 7);
        ctx.lineTo(drawX + charW * .45 + 5, by + bh); ctx.closePath(); ctx.fill();
        ctx.fillStyle = "#1e293b"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
        ctx.fillText(msg, bx + bw / 2, by + bh / 2 + .5); ctx.restore();
      }
    }

    // 1. MỞ QUÀ & VÀO CÂY THÔNG
    const surprises = [
      { title: "🌟 LỜI CHÚC TỪ A4K67", msg: "Chúc cô Hoàng Khánh Diệp cùng 35 mảnh ghép tuyệt vời của A4K67 một mùa Giáng sinh ấm áp, ngập tràn tiếng cười và rực rỡ thành tích nhé! 💖" },
      { title: "🎁 THÔNG ĐIỆP MAY MẮN", msg: "Mùa đông này kính chúc cô Hoàng Khánh Diệp và đại gia đình A4K67 thật nhiều sức khỏe, niềm vui và những điều ngọt ngào nhất! ✨" },
      { title: "🎄 THANH XUÂN A4K67", msg: "A4K67 cùng cô Hoàng Khánh Diệp mãi là mái nhà chung ấm áp nhất, lưu giữ những kỷ niệm tuổi học trò rực rỡ nhất của chúng mình! 🎅" }
    ];
    let giftState = "idle";
    giftBtn.addEventListener("click", () => {
      if (giftState !== "idle") return;
      giftState = "charging"; giftBtn.classList.add("charging"); giftSubTitle.classList.add("hide");
      setTimeout(() => {
        giftState = "opened"; giftBtn.classList.remove("charging"); giftBtn.classList.add("opened"); giftIcon.innerText = "🎊";
        const r = giftIcon.getBoundingClientRect(), gx = r.left + r.width / 2, gy = r.top + r.height / 2;
        spawnCelePortalFlash("255,245,190", .78);
        spawnCeleConfetti(gx, gy, 145, 16);
        spawnCeleFirework(gx - Math.min(240, innerWidth * .28), gy - 65, FIREWORK_PALETTES[1].sparks, 48, .95);
        spawnCeleFirework(gx + Math.min(240, innerWidth * .28), gy - 55, FIREWORK_PALETTES[2].sparks, 48, .95);
        const m = surprises[Math.floor(Math.random() * surprises.length)];
        $("giftTitle").innerText = m.title; $("giftMessage").innerText = m.msg;
        giftResult.classList.add("reveal");
      }, 520);
    });
    btnEnterTree.addEventListener("click", () => {
      if (treeActive) return; treeActive = true; initSneakyCharacter();
      spawnCelePortalFlash("200,255,225", .72);
      spawnCeleConfetti(innerWidth * .5, innerHeight * .55, 80, 13);
      giftScreen.classList.add("portal-exit");
      setTimeout(() => {
        giftScreen.style.display = "none"; canvas.style.display = "block"; fxCanvas.style.display = "block"; hint.style.display = "block";
        resize();
        if (document.fonts && document.fonts.ready) document.fonts.ready.then(() => { if (treeActive) buildTree(); });
        for (let i = 0; i < 10; i++) spawnBauble();
        lastFrameTime = performance.now(); nextShootTime = lastFrameTime + 2600;
        requestAnimationFrame(render);
      }, 600);
    });

    // 2. DỰNG CÂY THÔNG & MÔI TRƯỜNG
    function resize() {
      sizeCeleCanvas();
      if (!treeActive) return;
      dpr = Math.min(devicePixelRatio || 1, 2); width = innerWidth; height = innerHeight;
      canvas.width = width * dpr; canvas.height = height * dpr; ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      fxCanvas.width = width * dpr; fxCanvas.height = height * dpr; fctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      isWideScreen = width >= 820;
      treeCenterX = isWideScreen ? width * .35 : width * .5;
      rightPanelCenterX = isWideScreen ? width * .74 : width * .5;
      stackArea.style.left = `${isWideScreen ? rightPanelCenterX : width * .5}px`;
      stackArea.style.top = `${height * (isWideScreen ? .355 : .48)}px`;
      buildTree(); initEnvironment();
    }
    function buildTree(startFont = 11.5) {
      treeCells = []; treeOutlinePath = []; tierGarlands = []; trunkPath = {}; borderBulbs = [];
      const baseRows = [
        [[0],[1],[2,3],[4,5,6]],
        [[7,8],[9,10,11],[12,13,14],[15,16,17]],
        [[18,19,20],[21,22,23,24],[25,26,27],[28,29,30]]
      ];
      // Bố cục hẹp: tách hàng 4 tên thành 2 hàng để không tràn màn hình nhỏ
      const narrowRows = [
        [[0],[1],[2,3],[4,5,6]],
        [[7,8],[9,10,11],[12,13,14],[15,16,17]],
        [[18,19,20],[21,22],[23,24],[25,26,27],[28,29,30]]
      ];
      const maxW = isWideScreen ? width * .56 : width * .92;
      let tightGap = 10;
      const fitFont = (rowsSet, minFont) => {
        currentFontSize = startFont;
        while (currentFontSize >= minFont) {
          ctx.font = `700 ${currentFontSize}px "Be Vietnam Pro",sans-serif`;
          tightGap = Math.max(6, Math.round(currentFontSize * .85));
          let widest = 0;
          rowsSet.forEach(rows => rows.forEach(ri => {
            const rw = ri.reduce((a, idx) => a + ctx.measureText(LEAF_MEMBERS[idx]).width, 0) + (ri.length - 1) * tightGap;
            if (rw > widest) widest = rw;
          }));
          if (widest + 68 <= maxW) return true;
          currentFontSize -= .5;
        }
        currentFontSize = minFont; return false;
      };
      let tierRows = baseRows;
      if (!fitFont(baseRows, 9)) { tierRows = narrowRows; fitFont(narrowRows, 7.5); }
      ctx.font = `700 ${currentFontSize}px "Be Vietnam Pro",sans-serif`;
      tightGap = Math.max(6, Math.round(currentFontSize * .85));
      const rowInfo = [];
      const topY = height * .145, tierH = (height * .625) / 3, halfLH = currentFontSize * .65;
      let globalRow = 0; const tb = [];
      tierRows.forEach((rows, tIdx) => {
        const ty = topY + tIdx * tierH, rowGap = (tierH - 10) / rows.length;
        let maxHW = 0, firstY = 0, lastY = 0;
        rows.forEach((ri, rIdx) => {
          const y = ty + 16 + rIdx * rowGap; if (rIdx === 0) firstY = y; if (rIdx === rows.length - 1) lastY = y;
          const tws = ri.map(i => ctx.measureText(LEAF_MEMBERS[i]).width);
          const rw = tws.reduce((a, b) => a + b, 0) + (ri.length - 1) * tightGap;
          if (rw / 2 > maxHW) maxHW = rw / 2;
          rowInfo.push({ tier: tIdx, y, hw: rw / 2 });
          let cx = treeCenterX - rw / 2;
          ri.forEach((mIdx, c) => {
            treeCells.push({ name: LEAF_MEMBERS[mIdx], x: cx + tws[c] / 2, y, r: globalRow, isTrunk: false, isTeacher: mIdx === 0, isEdge: c === 0 || c === ri.length - 1, phase: Math.random() * Math.PI * 2 });
            cx += tws[c] + tightGap;
          });
          globalRow++;
        });
        tb.push({ firstY, botY: lastY + halfLH + 12, maxHW });
      });
      const r0HW = ctx.measureText(LEAF_MEMBERS[0]).width / 2 + 22, r0Top = tb[0].firstY - halfLH - 4;
      const t1B = tb[0].botY, t1W = Math.max(tb[0].maxHW + 28, r0HW + 38);
      treeTopY = Math.max(height * .068, Math.min(topY - 22, r0Top - ((t1B - r0Top) * r0HW) / Math.max(12, t1W - r0HW) - 8));
      starCenterY = treeTopY - 14;
      const PAD = isWideScreen ? 16 : 9; // khoảng đệm giữa chữ và viền cây
      let t1Wf = t1W;
      rowInfo.filter(r => r.tier === 0).forEach(r => {
        const yt = Math.max(treeTopY + 4, r.y - halfLH);
        t1Wf = Math.max(t1Wf, (r.hw + PAD) * (t1B - treeTopY) / (yt - treeTopY));
      });
      const t1WFinal = t1Wf;
      const solveTier = (tier, prevW, prevB, base) => {
        // điểm bắt đầu cạnh xiên (inner) và độ rộng đáy đảm bảo mọi hàng tên nằm trọn trong viền
        const rows = rowInfo.filter(r => r.tier === tier);
        const y0 = prevB - 3;
        let inner = Math.min(prevW - 6, prevW * .68);
        let bottomW = base;
        const yb = tier === 1 ? tb[1].botY : tb[2].botY;
        rows.forEach(r => {
          const yt = r.y - halfLH, need = r.hw + PAD, f = (yt - y0) / (yb - y0);
          if (f < .3) inner = Math.max(inner, Math.min(prevW - 6, need));
        });
        rows.forEach(r => {
          const yt = r.y - halfLH, need = r.hw + PAD, f = Math.max(.05, (yt - y0) / (yb - y0));
          if (need > inner) bottomW = Math.max(bottomW, inner + (need - inner) / f);
        });
        return { inner, bottomW: Math.max(bottomW, prevW + 14) };
      };
      const s2 = solveTier(1, t1WFinal, t1B, Math.max(tb[1].maxHW + 28, t1WFinal + 22));
      const s3 = solveTier(2, s2.bottomW, tb[1].botY, Math.max(tb[2].maxHW + 30, s2.bottomW + 24));
      const t2W = s2.bottomW, t2B = tb[1].botY;
      const t3W = s3.bottomW, t3B = tb[2].botY; treeBottomY = t3B;
      const peak = { x: treeCenterX, y: treeTopY };
      treeOutlinePath = [
        peak, { x: treeCenterX + t1WFinal, y: t1B }, { x: treeCenterX + s2.inner, y: t1B - 3 },
        { x: treeCenterX + t2W, y: t2B }, { x: treeCenterX + s3.inner, y: t2B - 3 },
        { x: treeCenterX + t3W, y: t3B }, { x: treeCenterX + 46, y: t3B }, { x: treeCenterX - 46, y: t3B },
        { x: treeCenterX - t3W, y: t3B }, { x: treeCenterX - s3.inner, y: t2B - 3 }, { x: treeCenterX - t2W, y: t2B },
        { x: treeCenterX - s2.inner, y: t1B - 3 }, { x: treeCenterX - t1WFinal, y: t1B }, peak
      ];
      tierGarlands = [
        { x1: treeCenterX - t1WFinal * .76, y1: (treeTopY + t1B) * .54, x2: treeCenterX + t1WFinal * .85, y2: t1B - 16, sag: 28 },
        { x1: treeCenterX + t2W * .78, y1: (t1B + t2B) * .5, x2: treeCenterX - t2W * .88, y2: t2B - 18, sag: 34 },
        { x1: treeCenterX - t3W * .76, y1: (t2B + t3B) * .48, x2: treeCenterX + t3W * .86, y2: t3B - 16, sag: 40 }
      ];
      for (let i = 0; i < treeOutlinePath.length - 1; i++) {
        const p1 = treeOutlinePath[i], p2 = treeOutlinePath[i + 1], steps = Math.max(1, Math.floor(Math.hypot(p2.x - p1.x, p2.y - p1.y) / 34));
        for (let s = 0; s < steps; s++) {
          const t = s / steps;
          borderBulbs.push({ x: p1.x + (p2.x - p1.x) * t, y: p1.y + (p2.y - p1.y) * t, color: BAUBLE_COLORS[(i + s) % BAUBLE_COLORS.length], phase: i * .7 + s * .5 });
        }
      }
      const trunkY = t3B + 14, tStep = Math.min(22, (height * .16) / TRUNK_MEMBERS.length);
      let maxTW = 0;
      TRUNK_MEMBERS.forEach((name, idx) => {
        const w = ctx.measureText(name).width; if (w > maxTW) maxTW = w;
        treeCells.push({ name, x: treeCenterX, y: trunkY + idx * tStep, r: globalRow + idx, isTrunk: true, isTeacher: false, isEdge: false, phase: Math.random() * Math.PI * 2 });
      });
      trunkPath = { x: treeCenterX - (maxTW + 44) / 2, y: t3B + 1, w: maxTW + 44, h: TRUNK_MEMBERS.length * tStep + 12 };
      // Nếu cây rộng hơn khung nhìn thì thu nhỏ chữ một chút rồi dựng lại cho vừa màn hình
      const halfExtent = Math.max(...treeOutlinePath.map(p => Math.abs(p.x - treeCenterX)), (maxTW + 44) / 2);
      if (halfExtent > treeCenterX - 6 && currentFontSize > 7.5) return buildTree(currentFontSize - .5);
    }
    function initEnvironment() {
      skyStars = Array.from({ length: 115 }, () => ({ x: Math.random() * width, y: Math.random() * height * .72, r: Math.random() * 1.4 + .4, phase: Math.random() * Math.PI * 2, speed: .002 + Math.random() * .004, cross: Math.random() < .14 }));
      snowParticles = Array.from({ length: 145 }, (_, i) => {
        const layer = i < 70 ? 0 : (i < 120 ? 1 : 2);
        return {
          layer, x: Math.random() * width, y: Math.random() * height,
          r: layer === 0 ? Math.random() * 1.1 + .5 : (layer === 1 ? Math.random() * 1.8 + 1.1 : Math.random() * 3.8 + 2.2),
          vy: layer === 0 ? .35 + Math.random() * .25 : (layer === 1 ? .7 + Math.random() * .45 : 1.05 + Math.random() * .6),
          driftPhase: Math.random() * Math.PI * 2, driftAmp: layer === 0 ? .2 : (layer === 1 ? .45 : .75),
          alpha: layer === 0 ? .38 : (layer === 1 ? .68 : .42)
        };
      });
      rainDrops = Array.from({ length: 50 }, () => ({ x: Math.random() * width, y: Math.random() * height, len: Math.random() * 90 + 40, speed: Math.random() * 5 + 3 }));
    }
    function drawNightBackdrop(time) {
      const sg = ctx.createLinearGradient(0, 0, 0, height);
      sg.addColorStop(0, "#020614"); sg.addColorStop(.45, "#061129"); sg.addColorStop(.82, "#0b1a34"); sg.addColorStop(1, "#071324");
      ctx.fillStyle = sg; ctx.fillRect(0, 0, width, height);

      const wA = Math.sin(time * .00035) * 40, wB = Math.cos(time * .00028) * 55;
      const a1 = ctx.createRadialGradient(width * .32 + wA, height * .16, 10, width * .32 + wA, height * .16, width * .46);
      a1.addColorStop(0, "rgba(16,185,129,.17)"); a1.addColorStop(.5, "rgba(56,189,248,.07)"); a1.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = a1; ctx.fillRect(0, 0, width, height * .65);
      const a2 = ctx.createRadialGradient(width * .72 + wB, height * .18, 10, width * .72 + wB, height * .18, width * .42);
      a2.addColorStop(0, "rgba(192,132,252,.14)"); a2.addColorStop(.5, "rgba(244,63,94,.06)"); a2.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = a2; ctx.fillRect(0, 0, width, height * .65);

      const mx = isWideScreen ? width * .88 : width * .84, my = height * .11;
      const mh = ctx.createRadialGradient(mx, my, 8, mx, my, 96);
      mh.addColorStop(0, "rgba(255,251,224,.44)"); mh.addColorStop(.4, "rgba(186,230,253,.12)"); mh.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = mh; ctx.beginPath(); ctx.arc(mx, my, 96, 0, Math.PI * 2); ctx.fill();
      ctx.fillStyle = "#fefce8"; ctx.beginPath(); ctx.arc(mx, my, 22, 0, Math.PI * 2); ctx.fill();
      ctx.fillStyle = "#061129"; ctx.beginPath(); ctx.arc(mx - 8, my - 5, 19, 0, Math.PI * 2); ctx.fill();

      for (const st of skyStars) {
        const tw = .45 + .55 * Math.sin(time * st.speed + st.phase);
        ctx.fillStyle = `rgba(255,253,240,${tw})`; ctx.beginPath(); ctx.arc(st.x, st.y, st.r * (.85 + tw * .25), 0, Math.PI * 2); ctx.fill();
        if (st.cross && tw > .72) {
          ctx.strokeStyle = `rgba(255,253,230,${tw * .65})`; ctx.lineWidth = .8;
          ctx.beginPath(); ctx.moveTo(st.x - 5, st.y); ctx.lineTo(st.x + 5, st.y); ctx.moveTo(st.x, st.y - 5); ctx.lineTo(st.x, st.y + 5); ctx.stroke();
        }
      }
      if (time > nextShootTime) {
        shootingStars.push({ x: Math.random() * width * .65 + width * .15, y: Math.random() * height * .22, vx: -(6 + Math.random() * 4), vy: 2.5 + Math.random() * 2, life: 1 });
        nextShootTime = time + 4800 + Math.random() * 5200;
      }
      for (let i = shootingStars.length - 1; i >= 0; i--) {
        const ss = shootingStars[i]; ss.x += ss.vx; ss.y += ss.vy; ss.life -= .02;
        if (ss.life <= 0) { shootingStars.splice(i, 1); continue; }
        const g = ctx.createLinearGradient(ss.x, ss.y, ss.x - ss.vx * 14, ss.y - ss.vy * 14);
        g.addColorStop(0, `rgba(255,251,224,${ss.life})`); g.addColorStop(1, "rgba(255,251,224,0)");
        ctx.strokeStyle = g; ctx.lineWidth = 2; ctx.beginPath(); ctx.moveTo(ss.x, ss.y); ctx.lineTo(ss.x - ss.vx * 14, ss.y - ss.vy * 14); ctx.stroke();
      }
      const hy = trunkPath.y ? trunkPath.y + trunkPath.h - 6 : height * .9;
      ctx.beginPath(); ctx.moveTo(0, height); ctx.lineTo(0, hy + 26);
      ctx.quadraticCurveTo(treeCenterX, hy - 22, width * .72, hy + 24);
      ctx.quadraticCurveTo(width * .9, hy + 14, width, hy + 32); ctx.lineTo(width, height); ctx.closePath();
      const shg = ctx.createLinearGradient(0, hy - 20, 0, height);
      shg.addColorStop(0, "rgba(186,230,253,.24)"); shg.addColorStop(.5, "rgba(30,58,95,.45)"); shg.addColorStop(1, "rgba(10,20,42,.92)");
      ctx.fillStyle = shg; ctx.fill();
      const pg = ctx.createRadialGradient(treeCenterX, hy + 8, 12, treeCenterX, hy + 8, 220);
      pg.addColorStop(0, "rgba(74,222,128,.16)"); pg.addColorStop(.55, "rgba(251,191,36,.08)"); pg.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = pg; ctx.fillRect(treeCenterX - 240, hy - 80, 480, 180);
    }

    // 3. XẤP 42 ẢNH POLAROID
    let deckCards = [], isFlipping = false;
    function fallbackCardUri(idx, total) {
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" width="400" height="500" viewBox="0 0 400 500"><rect width="400" height="500" fill="#0f294a"/><rect x="18" y="18" width="364" height="464" rx="14" fill="none" stroke="#ffd700" stroke-width="2" stroke-dasharray="8 6"/><text x="200" y="210" text-anchor="middle" font-size="64">🎄</text><text x="200" y="280" text-anchor="middle" fill="#ffd700" font-family="monospace" font-weight="bold" font-size="26">A4K67 • #${idx}/${total}</text></svg>`);
    }
    function updateDeckOrder() {
      const total = deckCards.length;
      deckCards.forEach((c, pos) => { c.style.zIndex = total - pos; c.style.pointerEvents = stackReadyToFlip && pos === 0 ? "auto" : "none"; });
      if (total > 0) stackGuide.innerText = `👉 Lật tiếp (${deckCards[0].dataset.photoNum}/${total})`;
    }
    function initPhotoStack() {
      if (stackStarted || !PHOTO_URLS.length) return;
      stackStarted = true; stackReadyToFlip = false; stackArea.style.display = "flex"; stackDeck.innerHTML = ""; deckCards = [];
      const total = PHOTO_URLS.length, dr = stackDeck.getBoundingClientRect();
      const dcx = dr.left + dr.width / 2, dcy = dr.top + dr.height / 2;
      const stag = Math.min(110, Math.round(3000 / total)), gatherStart = 5800, gStag = Math.min(55, Math.round(1100 / total));

      PHOTO_URLS.forEach((url, i) => {
        const card = document.createElement("div"); card.className = "polaroid-card"; card.dataset.photoNum = i + 1;
        const fRot = ((i % 5) - 2) * 2.5 + (Math.random() - .5) * 1.5; card.dataset.rot = fRot;
        const img = document.createElement("img"); img.alt = `A4K67 Kỷ niệm ${i + 1}`;
        img.onerror = () => { img.onerror = null; img.src = fallbackCardUri(i + 1, total); }; img.src = url;
        const lbl = document.createElement("div"); lbl.className = "label"; lbl.textContent = `A4K67 • ${i + 1}/${total}`;
        card.append(img, lbl);
        card.addEventListener("click", e => { e.stopPropagation(); if (stackReadyToFlip) flipTopPhoto(); });
        card.style.transition = "none"; card.style.opacity = "0";
        // Ảnh rơi như mưa khắp màn hình, kích thước nhỏ
        const SC = isWideScreen ? .3 : .34;
        const lx = (.04 + Math.random() * .92) * width, ly = (.1 + Math.random() * .82) * height;
        const ox = lx - dcx, oy = ly - dcy;
        const sx = ox + (Math.random() - .5) * 70, sy = -dcy - 150 - Math.random() * 120;
        const r0 = (Math.random() - .5) * 50, rEnd = (Math.random() - .5) * 40, sway = (Math.random() < .5 ? -1 : 1) * (8 + Math.random() * 14);
        const at = f => sy + (oy - sy) * f, ax = f => sx + (ox - sx) * f;
        card.style.transform = `translate(${sx}px,${sy}px) rotate(${r0}deg) scale(${SC})`;
        stackDeck.appendChild(card); deckCards.push(card);
        const fallDur = 900 + (ly / height) * 1100 + Math.random() * 300;
        setTimeout(() => {
          card.style.opacity = "1";
          if (!card.animate) { card.style.transition = "transform 1.6s cubic-bezier(.4,0,.9,.6)"; card.style.transform = `translate(${ox}px,${oy}px) rotate(${rEnd}deg) scale(${SC})`; return; }
          const anim = card.animate([
            { offset: 0, transform: `translate(${sx}px,${sy}px) rotate(${r0}deg) scale(${SC})`, opacity: 0 },
            { offset: .08, opacity: 1 },
            { offset: .32, transform: `translate(${ax(.14) + sway}px,${at(.14)}px) rotate(${r0 * .5}deg) scale(${SC})` },
            { offset: .62, transform: `translate(${ax(.46) - sway}px,${at(.46)}px) rotate(${r0 * -.2 + rEnd * .4}deg) scale(${SC})` },
            { offset: .86, transform: `translate(${ax(.84) + sway * .4}px,${at(.84)}px) rotate(${rEnd * .8}deg) scale(${SC})` },
            { offset: 1, transform: `translate(${ox}px,${oy}px) rotate(${rEnd}deg) scale(${SC})`, opacity: 1 }
          ], { duration: fallDur, easing: "linear", fill: "forwards" });
          anim.onfinish = () => { try { anim.commitStyles(); } catch (e) {} anim.cancel(); };
        }, i * stag);
        setTimeout(() => {
          card.style.transition = "transform 1.15s cubic-bezier(.34,1.35,.64,1)";
          card.style.transform = `translate(0,0) rotate(${fRot}deg) scale(1)`;
        }, gatherStart + (total - i) * gStag);
      });
      updateDeckOrder();
      setTimeout(() => {
        stackReadyToFlip = true; deckCards.forEach(c => c.classList.add("ready-flip"));
        stackGuide.classList.add("visible");
        hint.innerText = "👉 Lật xem kỷ niệm hoặc bấm lại ngôi sao ⭐ (đang tỏa sáng!) để mở video • Góc trái giữ nhạc!";
        updateDeckOrder();
      }, gatherStart + total * gStag + 1200);
    }
    function flipTopPhoto() {
      if (!stackReadyToFlip || isFlipping || deckCards.length <= 1) return;
      isFlipping = true; flippedCount++;
      const top = deckCards[0], rot = top.dataset.rot;
      top.style.transform = "translateX(148%) rotate(22deg) scale(.92)"; top.style.opacity = ".22";
      setTimeout(() => {
        deckCards.push(deckCards.shift()); updateDeckOrder();
        top.style.transform = `translateX(0) rotate(${rot}deg) scale(1)`; top.style.opacity = "1";
        if (flippedCount >= 3) hint.innerText = "⭐ Bấm ngôi sao trên đỉnh cây lần nữa để xem video kỷ niệm 10A4 ⭐";
        setTimeout(() => isFlipping = false, 120);
      }, 360);
    }
    stackGuide.addEventListener("click", e => { e.stopPropagation(); flipTopPhoto(); });

    // 4. VIDEO & KẾT THÚC VIDEO (GRAND FINALE)
    function openMemoryVideo() {
      stopBagShow(); stopFinaleSalvo();
      starPortalTime = performance.now(); starFlashX = treeCenterX; starFlashY = starCenterY; starAnamorphic = 1.15;
      spawnCelePortalFlash("255,244,188", .82);
      spawnCeleFirework(innerWidth * .18, innerHeight * .32, FIREWORK_PALETTES[0].sparks, 46, .95);
      spawnCeleFirework(innerWidth * .82, innerHeight * .32, FIREWORK_PALETTES[1].sparks, 46, .95);
      spawnCeleConfetti(innerWidth * .5, innerHeight * .5, 65, 11);

      if (!memoryVideo.src) memoryVideo.src = VIDEO_URL;
      memoryVideo.currentTime = 0;
      videoOverlay.classList.remove("closing"); videoOverlay.style.display = "flex";
      videoIntroFlash.classList.remove("play"); void videoIntroFlash.offsetWidth; videoIntroFlash.classList.add("play");
      requestAnimationFrame(() => { videoOverlay.style.opacity = "1"; videoOverlay.classList.add("show"); });
      memoryVideo.play().catch(() => {});
    }
    function showFinalWish() {
      memoryVideo.pause();
      videoOverlay.classList.add("closing"); videoOverlay.style.opacity = "0";
      setTimeout(() => {
        videoOverlay.style.display = "none"; videoOverlay.classList.remove("show", "closing");
        finalWishOverlay.style.display = "flex";
        requestAnimationFrame(() => { finalWishOverlay.style.opacity = "1"; finalWishOverlay.classList.add("show"); });
        startFinaleSalvo();
      }, 480);
    }
    memoryVideo.addEventListener("ended", showFinalWish);
    btnSkipVideo.addEventListener("click", showFinalWish);
    btnReplayVideo.addEventListener("click", () => {
      stopFinaleSalvo(); finalWishOverlay.classList.remove("show"); finalWishOverlay.style.opacity = "0";
      setTimeout(() => { finalWishOverlay.style.display = "none"; openMemoryVideo(); }, 400);
    });
    btnCloseWish.addEventListener("click", () => {
      stopFinaleSalvo(); finalWishOverlay.classList.remove("show"); finalWishOverlay.style.opacity = "0";
      setTimeout(() => {
        finalWishOverlay.style.display = "none";
        hint.innerText = "✨ Chúc mừng Giáng sinh A4K67! Bấm ngôi sao để xem lại video hoặc lật thẻ ✨";
      }, 450);
    });

    // 5. NGÔI SAO SIÊU TÂN TINH & TƯƠNG TÁC
    function spawnBauble(cx, cy) {
      if (!treeCells.length) return;
      let chosen = null;
      if (cx !== undefined && cy !== undefined) {
        let best = 110;
        for (const c of treeCells) { const d = Math.hypot(c.x - cx, c.y - cy); if (d < best) { best = d; chosen = c; } }
      }
      if (!chosen) chosen = treeCells[Math.floor(Math.random() * treeCells.length)];
      baubles.push({ x: chosen.x + (Math.random() - .5) * 14, y: chosen.y - 10, color: BAUBLE_COLORS[Math.floor(Math.random() * 6)], radius: Math.random() * 2.5 + 3.2, phase: Math.random() * Math.PI * 2 });
      if (baubles.length > 48) baubles.shift();
    }
    function triggerStarMagic() {
      if (triggered) return;
      triggered = true; triggerTime = performance.now(); starWaveStartTime = triggerTime;
      hint.innerText = "✨ Ngôi sao A4K67 bùng sáng! Đang thả những kỷ niệm... ✨";
      for (let i = 0; i < 16; i++) spawnBauble();
      starFlashX = treeCenterX; starFlashY = starCenterY; starAnamorphic = 1.45; centerFlash = .72;
      spawnStarSpiralCascade();
      spawnShockwave(treeCenterX, starCenterY, Math.min(width, height) * .56, "#fde047", 6);
      spawnShockwave(treeCenterX, starCenterY, Math.min(width, height) * .42, "#fff", 3.5);
      spawnShockwave(treeCenterX, starCenterY, Math.min(width, height) * .30, "#fb7185", 4);
      spawnShockwave(treeCenterX, starCenterY, Math.min(width, height) * .20, "#34d399", 3);
      spawnFireworkBurst(treeCenterX, starCenterY, FIREWORK_PALETTES[0].sparks, 120, 3.6, 12.8, 1.25, true);
      spawnFireworkBurst(treeCenterX, starCenterY, FIREWORK_PALETTES[1].sparks, 65, 2.4, 9.2, 1.0, true);
      spawnFireworkBurst(treeCenterX, height * .46, FIREWORK_PALETTES[3].sparks, 60, 2.2, 7.8, .92, true);
      setTimeout(() => initPhotoStack(), 1050);
    }
    const isHitStar = (x, y) => Math.hypot(x - treeCenterX, y - starCenterY) <= 50;
    canvas.addEventListener("pointermove", e => {
      if (!treeActive) return;
      const r = canvas.getBoundingClientRect(), x = e.clientX - r.left, y = e.clientY - r.top;
      canvas.style.cursor = (((!triggered || stackReadyToFlip) && isHitStar(x, y)) || isHitSneakyBag(x, y) || isHitSneakyChar(x, y)) ? "pointer" : "default";
    });
    canvas.addEventListener("pointerdown", e => {
      const r = canvas.getBoundingClientRect(), x = e.clientX - r.left, y = e.clientY - r.top;
      if (isHitStar(x, y)) { if (!triggered) triggerStarMagic(); else if (stackReadyToFlip) openMemoryVideo(); }
      else if (isHitSneakyBag(x, y)) triggerBagFireworkSequence();
      else if (isHitSneakyChar(x, y)) sneakyCharOut = !sneakyCharOut;
      else {
        spawnBauble(x, y); spawnShockwave(x, y, 46, "#fde047", 2.2);
        spawnFireworkBurst(x, y, FIREWORK_PALETTES[Math.floor(Math.random() * 4)].sparks, 18, 1.2, 4, .75, false);
      }
    });

    function drawFivePointStar(cx, cy, oR, iR, time) {
      const fb = triggered ? Math.max(0, 1 - ((time - triggerTime) / 1000) / 1.8) : 0;
      const pBoost = starPortalTime ? Math.max(0, 1 - ((time - starPortalTime) / 1000) / 1.1) : 0;
      const ready = triggered && stackReadyToFlip;
      const pulse = .92 + .14 * Math.sin(time * .0055);
      const scale = triggered ? (1.38 + (fb + pBoost) * .72 + (ready ? .11 * Math.sin(time * .0075) : 0)) : (.98 + .1 * Math.sin(time * .005));
      const rO = oR * pulse * scale, rI = iR * pulse * scale;

      ctx.save(); ctx.translate(cx, cy);
      const hR = triggered ? rO * (3.8 + (fb + pBoost) * 3.4) : rO * 2.5;
      const gg = ctx.createRadialGradient(0, 0, 2, 0, 0, hR);
      gg.addColorStop(0, "rgba(255,255,240,1)");
      gg.addColorStop(.2, "rgba(253,224,71,.78)");
      gg.addColorStop(.52, "rgba(251,146,60,.26)");
      gg.addColorStop(.82, "rgba(244,63,94,.08)");
      gg.addColorStop(1, "rgba(255,200,0,0)");
      ctx.fillStyle = gg; ctx.beginPath(); ctx.arc(0, 0, hR, 0, Math.PI * 2); ctx.fill();

      // 2 vòng hào quang xoay ngược chiều sau khi bấm ngôi sao
      if (triggered) {
        ctx.save(); ctx.rotate(time * .0014); ctx.strokeStyle = `rgba(253,224,71,${.42 + fb * .5})`;
        ctx.lineWidth = 1.8; ctx.setLineDash([8, 8]); ctx.beginPath(); ctx.arc(0, 0, rO * 1.68, 0, Math.PI * 2); ctx.stroke(); ctx.restore();
        ctx.save(); ctx.rotate(-time * .001); ctx.strokeStyle = `rgba(255,255,255,${.3 + fb * .55})`;
        ctx.lineWidth = 1.4; ctx.setLineDash([3, 10]); ctx.beginPath(); ctx.arc(0, 0, rO * 2.15, 0, Math.PI * 2); ctx.stroke(); ctx.restore();
      }

      // 16 tia sáng Bethlehem tỏa rực rỡ
      ctx.save(); ctx.rotate(time * .0006);
      for (let k = 0; k < 16; k++) {
        const ang = (k * Math.PI) / 8, maj = k % 2 === 0;
        const len = rO * (maj ? (triggered ? 3.4 + (fb + pBoost) * 2.8 : 2.1) : (triggered ? 2.1 + fb : 1.35));
        ctx.strokeStyle = `rgba(255,248,200,${maj ? .68 + fb * .32 : .34 + fb * .3})`;
        ctx.lineWidth = maj ? 2.4 : 1.2;
        ctx.beginPath(); ctx.moveTo(0, 0); ctx.lineTo(Math.cos(ang) * len, Math.sin(ang) * len); ctx.stroke();
      }
      ctx.restore();

      // Sao 5 cánh vát khối 3D
      for (let i = 0; i < 5; i++) {
        const aT = -Math.PI / 2 + (i * Math.PI * 2) / 5, aL = aT - Math.PI / 5, aR = aT + Math.PI / 5;
        ctx.beginPath(); ctx.moveTo(0, 0); ctx.lineTo(Math.cos(aT) * rO, Math.sin(aT) * rO); ctx.lineTo(Math.cos(aL) * rI, Math.sin(aL) * rI); ctx.closePath();
        ctx.fillStyle = "#fffde7"; ctx.fill();
        ctx.beginPath(); ctx.moveTo(0, 0); ctx.lineTo(Math.cos(aT) * rO, Math.sin(aT) * rO); ctx.lineTo(Math.cos(aR) * rI, Math.sin(aR) * rI); ctx.closePath();
        ctx.fillStyle = "#f59e0b"; ctx.fill();
      }
      ctx.beginPath();
      for (let i = 0; i < 10; i++) {
        const r = i % 2 === 0 ? rO : rI, a = -Math.PI / 2 + (i * Math.PI) / 5;
        i === 0 ? ctx.moveTo(Math.cos(a) * r, Math.sin(a) * r) : ctx.lineTo(Math.cos(a) * r, Math.sin(a) * r);
      }
      ctx.closePath(); ctx.strokeStyle = "#fff"; ctx.lineWidth = 1.6; ctx.stroke();
      ctx.restore();
    }

    function drawRoundedRect(x, y, w, h, r) {
      ctx.beginPath(); ctx.moveTo(x + r, y); ctx.arcTo(x + w, y, x + w, y + h, r);
      ctx.arcTo(x + w, y + h, x, y + h, r); ctx.arcTo(x, y + h, x, y, r); ctx.arcTo(x, y, x + w, y, r); ctx.closePath();
    }
    function drawGreeting(time) {
      if (!triggered) return;
      const al = Math.min(1, Math.max(0, ((time - triggerTime) / 1000 - .35) / .6));
      if (al <= 0) return;
      ctx.save(); ctx.globalAlpha = al;
      const fs = isWideScreen ? Math.max(20, Math.min(30, Math.floor(width * .025))) : Math.max(17, Math.min(24, Math.floor(width * .048)));
      const sfs = Math.max(10.5, Math.min(12.5, Math.floor(fs * .44))), lh = fs * 1.25;
      const tx = isWideScreen ? rightPanelCenterX : width * .5, sy = isWideScreen ? height * .145 : height * .28;
      const pw = isWideScreen ? Math.min(370, width * .35) : Math.min(350, width * .9), ph = lh * 2 + sfs * 2.2 + 24;
      const px = tx - pw / 2, py = sy - lh * .78;
      const cg = ctx.createLinearGradient(px, py, px + pw, py + ph);
      cg.addColorStop(0, "rgba(12,24,52,.86)"); cg.addColorStop(1, "rgba(24,18,48,.82)");
      ctx.fillStyle = cg; ctx.strokeStyle = "rgba(253,224,71,.72)"; ctx.lineWidth = 1.6;
      ctx.shadowColor = "rgba(251,191,36,.28)"; ctx.shadowBlur = 22;
      drawRoundedRect(px, py, pw, ph, 16); ctx.fill(); ctx.stroke();
      ctx.textAlign = "center"; ctx.textBaseline = "middle"; ctx.font = `700 ${fs}px 'Chakra Petch',sans-serif`;
      GREETING_LINES.forEach((line, idx) => {
        const y = sy + idx * lh, g = ctx.createLinearGradient(tx - 120, y, tx + 120, y);
        g.addColorStop(0, "#fffbeb"); g.addColorStop(.5, idx === 1 ? "#fde047" : "#fef08a"); g.addColorStop(1, idx === 1 ? "#fda4af" : "#fffbeb");
        ctx.shadowColor = idx === 1 ? "rgba(253,224,71,.88)" : "rgba(255,243,176,.65)"; ctx.shadowBlur = 16;
        ctx.fillStyle = g; ctx.fillText(line, tx, y);
      });
      ctx.shadowBlur = 0; ctx.font = `600 ${sfs}px 'Be Vietnam Pro',sans-serif`; ctx.fillStyle = "#6ee7b7";
      ctx.fillText("✨ Tập thể A4K67 đoàn kết & rực rỡ! ✨", tx, sy + lh * 1.9);
      ctx.restore();
    }
    function traceTreeOutline() {
      ctx.beginPath(); ctx.moveTo(treeOutlinePath[0].x, treeOutlinePath[0].y);
      for (let i = 1; i < treeOutlinePath.length; i++) ctx.lineTo(treeOutlinePath[i].x, treeOutlinePath[i].y);
      ctx.closePath();
    }

    function render(time) {
      if (!treeActive) return;
      const dt = Math.min(.05, Math.max(.001, (time - lastFrameTime) / 1000)); lastFrameTime = time;
      drawNightBackdrop(time);

      for (const s of snowParticles) {
        s.y += s.vy * dt * 60; s.x += Math.sin(time * .001 + s.driftPhase) * s.driftAmp * dt * 60;
        if (s.y > height + 8) { s.y = -8; s.x = Math.random() * width; }
        if (s.x < -8) s.x = width + 8; if (s.x > width + 8) s.x = -8;
        if (s.layer === 2) {
          const g = ctx.createRadialGradient(s.x, s.y, .5, s.x, s.y, s.r);
          g.addColorStop(0, `rgba(255,255,255,${s.alpha})`); g.addColorStop(1, "rgba(255,255,255,0)"); ctx.fillStyle = g;
        } else ctx.fillStyle = `rgba(255,255,255,${s.alpha})`;
        ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2); ctx.fill();
      }

      growthProgress = Math.min(1, growthProgress + dt * .95);
      if (growthProgress < 1) {
        for (const d of rainDrops) {
          d.y += d.speed * dt * 60; if (d.y > height) { d.y = -d.len; d.x = Math.random() * width; }
          const g = ctx.createLinearGradient(d.x, d.y - d.len, d.x, d.y);
          g.addColorStop(0, "rgba(52,211,153,0)"); g.addColorStop(.85, "rgba(74,222,128,.55)"); g.addColorStop(1, "rgba(253,224,71,.88)");
          ctx.strokeStyle = g; ctx.lineWidth = 1.6; ctx.beginPath(); ctx.moveTo(d.x, d.y - d.len); ctx.lineTo(d.x, d.y); ctx.stroke();
        }
      }

      const waveAge = starWaveStartTime ? (time - starWaveStartTime) / 1000 : -1;
      const waveY = waveAge >= 0 && waveAge <= 2.8 ? treeTopY + (treeBottomY + 120 - treeTopY) * (waveAge / 1.9) : -9999;

      if (growthProgress > .25 && treeOutlinePath.length > 0) {
        drawSneakyCharacter(time);
        ctx.save();
        const pulse = .8 + .2 * Math.sin(time * .0045);
        const tg = ctx.createLinearGradient(trunkPath.x, trunkPath.y, trunkPath.x, trunkPath.y + trunkPath.h);
        tg.addColorStop(0, "#3b2316"); tg.addColorStop(1, "#1e110a");
        ctx.fillStyle = tg; drawRoundedRect(trunkPath.x, trunkPath.y, trunkPath.w, trunkPath.h, 10); ctx.fill();
        ctx.strokeStyle = `rgba(217,179,140,${.8 * pulse})`; ctx.lineWidth = 2; ctx.stroke();

        ctx.lineJoin = "round"; ctx.lineCap = "round"; traceTreeOutline();
        const fg = ctx.createLinearGradient(treeCenterX, treeTopY, treeCenterX, treeBottomY);
        fg.addColorStop(0, "rgba(10,56,32,.84)"); fg.addColorStop(.45, "rgba(6,40,24,.9)"); fg.addColorStop(1, "rgba(3,26,16,.95)");
        ctx.fillStyle = fg; ctx.fill();
        ctx.strokeStyle = `rgba(74,222,128,${.95 * pulse})`; ctx.lineWidth = 2.6; ctx.shadowColor = "#10b981"; ctx.shadowBlur = 16; ctx.stroke();
        ctx.strokeStyle = "rgba(253,224,71,.36)"; ctx.lineWidth = 1.2; ctx.shadowBlur = 0; ctx.stroke();

        ctx.save(); traceTreeOutline(); ctx.rect(trunkPath.x, trunkPath.y, trunkPath.w, trunkPath.h); ctx.clip();
        for (const gar of tierGarlands) {
          const mx = (gar.x1 + gar.x2) / 2, my = (gar.y1 + gar.y2) / 2 + gar.sag;
          ctx.strokeStyle = "rgba(253,224,71,.44)"; ctx.lineWidth = 2.4; ctx.shadowColor = "#facc15"; ctx.shadowBlur = 10;
          ctx.beginPath(); ctx.moveTo(gar.x1, gar.y1); ctx.quadraticCurveTo(mx, my, gar.x2, gar.y2); ctx.stroke(); ctx.shadowBlur = 0;
          for (let g = 0; g <= 10; g++) {
            const t = g / 10, gx = (1 - t) ** 2 * gar.x1 + 2 * (1 - t) * t * mx + t ** 2 * gar.x2;
            const gy = (1 - t) ** 2 * gar.y1 + 2 * (1 - t) * t * my + t ** 2 * gar.y2;
            const tw = .55 + .45 * Math.sin(time * .008 + g * 1.1);
            ctx.fillStyle = g % 2 === 0 ? `rgba(255,251,235,${tw})` : `rgba(253,224,71,${tw})`;
            ctx.beginPath(); ctx.arc(gx, gy, 1.9 + tw * 1.2, 0, Math.PI * 2); ctx.fill();
          }
        }
        for (const b of baubles) {
          const bl = .78 + .22 * Math.sin(time * .007 + b.phase);
          const bg = ctx.createRadialGradient(b.x - b.radius * .35, b.y - b.radius * .35, .5, b.x, b.y, b.radius);
          bg.addColorStop(0, "#fff"); bg.addColorStop(.35, b.color); bg.addColorStop(1, "rgba(0,0,0,.6)");
          ctx.fillStyle = bg; ctx.beginPath(); ctx.arc(b.x, b.y, b.radius, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = `rgba(253,224,71,${.85 * bl})`; ctx.fillRect(b.x - 1.5, b.y - b.radius - 1.8, 3, 2.2);
        }
        ctx.restore(); // kết thúc vùng clip: tên được vẽ bên ngoài để không bao giờ bị cắt chữ
        const visRows = Math.floor(growthProgress * 19);
        ctx.font = `700 ${currentFontSize}px "Be Vietnam Pro",sans-serif`; ctx.textAlign = "center"; ctx.textBaseline = "middle"; ctx.lineJoin = "round";
        for (const c of treeCells) {
          if (c.r > visRows) continue;
          const tw = .88 + .12 * Math.sin(time * .005 + c.phase);
          const waveLit = waveY > 0 ? Math.max(0, 1 - Math.abs(c.y - waveY) / 56) : 0;
          ctx.save(); ctx.lineWidth = 3; ctx.strokeStyle = "rgba(2,12,8,.94)"; ctx.strokeText(c.name, c.x, c.y);
          if (waveLit > .2) {
            ctx.shadowColor = "rgba(255,250,200,1)"; ctx.shadowBlur = 14 + waveLit * 14; ctx.fillStyle = "#fffde7";
          } else if (c.isTeacher) { ctx.shadowColor = "rgba(253,224,71,1)"; ctx.shadowBlur = 14 * tw; ctx.fillStyle = "#fde047"; }
          else if (c.isTrunk) { ctx.shadowColor = "rgba(255,224,178,.75)"; ctx.shadowBlur = 6 * tw; ctx.fillStyle = "#ffedd5"; }
          else if (c.isEdge) { ctx.shadowColor = "rgba(253,224,71,.75)"; ctx.shadowBlur = 8 * tw; ctx.fillStyle = "#fef08a"; }
          else { ctx.shadowColor = "rgba(110,231,183,.7)"; ctx.shadowBlur = 7 * tw; ctx.fillStyle = "#d1fae5"; }
          ctx.fillText(c.name, c.x, c.y); ctx.restore();
        }

        for (const bulb of borderBulbs) {
          const wLit = waveY > 0 ? Math.max(0, 1 - Math.abs(bulb.y - waveY) / 60) : 0;
          const bl = .55 + .45 * Math.sin(time * .008 + bulb.phase) + wLit * .8;
          const r = 9 * bl, bg = ctx.createRadialGradient(bulb.x, bulb.y, .5, bulb.x, bulb.y, r);
          bg.addColorStop(0, "#fff"); bg.addColorStop(.35, wLit > .35 ? "#fef08a" : bulb.color); bg.addColorStop(1, "rgba(0,0,0,0)");
          ctx.fillStyle = bg; ctx.beginPath(); ctx.arc(bulb.x, bulb.y, r, 0, Math.PI * 2); ctx.fill();
        }
        ctx.restore();
      }

      if (treeCells.length > 0 && growthProgress > .35) drawFivePointStar(treeCenterX, starCenterY, 25, 10.5, time);
      drawGreeting(time);
      fctx.clearRect(0, 0, width, height);
      drawBagShowOverlay(time, dt); drawFxParticles(time, dt);
      requestAnimationFrame(render);
    }
    addEventListener("resize", resize);
  </script>
</body>
</html>
