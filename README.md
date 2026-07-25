# killing_frequency
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Killing Frequency — Little Star</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;0,900;1,400;1,700&family=EB+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=DM+Mono:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&display=swap');

:root {
  --beige:       #f5efe6;
  --beige-warm:  #ede4d8;
  --beige-mid:   #e0d4c4;
  --beige-deep:  #c8baa8;
  --cream:       #faf6f0;
  --parchment:   #f2ead8;

  --aya-pink:    #d4608a;
  --aya-soft:    #e8a0bc;
  --aya-pale:    #fce8f0;
  --aya-bg:      #fdf0f5;

  --yunho-blue:  #1a2d4a;
  --yunho-mid:   #2a3d5e;
  --yunho-soft:  #4a6080;
  --yunho-pale:  #d8e4f0;
  --yunho-bg:    #eef3f8;

  --ink:         #2a2018;
  --ink-soft:    #3a3028;
  --ink-mid:     #5a4e40;
  --ink-light:   #8a7a68;
  --ink-ghost:   #b0a090;

  --gold:        #c09040;
  --gold-soft:   #d8b870;
  --border:      rgba(90,70,50,0.12);
  --border-warm: rgba(90,70,50,0.18);
  --shadow:      rgba(42,32,24,0.08);
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

body {
  background: var(--beige);
  background-image:
    radial-gradient(ellipse at 20% 10%, rgba(212,96,138,0.04) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 90%, rgba(26,45,74,0.04) 0%, transparent 50%),
    url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c8baa8' fill-opacity='0.08'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  background-attachment: fixed;
  min-height: 100vh;
  font-family: 'EB Garamond', Georgia, serif;
  color: var(--ink-soft);
}

/* ═══════════════════════════════════════
   COVER
═══════════════════════════════════════ */
.cover {
  min-height: 100vh;
  background: linear-gradient(160deg, #1a1208 0%, #0e1820 50%, #1a1208 100%);
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  text-align: center; padding: 80px 40px;
  position: relative; overflow: hidden;
}
.cover::before {
  content: '';
  position: absolute; inset: 0;
  background:
    radial-gradient(ellipse at 35% 40%, rgba(212,96,138,0.08) 0%, transparent 55%),
    radial-gradient(ellipse at 65% 65%, rgba(42,61,94,0.15) 0%, transparent 50%),
    radial-gradient(ellipse at 50% 90%, rgba(192,144,64,0.06) 0%, transparent 40%);
  pointer-events: none;
}
/* tiny stars */
.cover::after {
  content: '✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦  ·  ✦';
  position: absolute; top: 40px; left: 0; right: 0;
  text-align: center;
  font-family: 'DM Mono', monospace; font-size: 0.38rem;
  letter-spacing: 0.5em; color: rgba(255,255,255,0.08);
  pointer-events: none;
}
.cover-series {
  font-family: 'DM Mono', monospace;
  font-size: 0.48rem; letter-spacing: 0.7em; text-transform: uppercase;
  color: rgba(255,255,255,0.2); margin-bottom: 50px;
  position: relative; z-index: 1;
}
.cover-chapter {
  font-family: 'DM Mono', monospace;
  font-size: 0.5rem; letter-spacing: 0.6em; text-transform: uppercase;
  color: var(--aya-soft); margin-bottom: 16px;
  position: relative; z-index: 1;
  text-shadow: 0 0 20px rgba(212,96,138,0.3);
}
.cover-title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(2.8rem, 9vw, 7rem);
  font-weight: 900; line-height: 0.95;
  color: #f0e8d8; letter-spacing: -0.01em;
  margin-bottom: 8px; position: relative; z-index: 1;
  text-shadow: 0 4px 40px rgba(0,0,0,0.4);
}
.cover-title em {
  display: block; font-style: italic;
  font-size: 0.45em; font-weight: 400;
  color: rgba(212,184,112,0.7);
  letter-spacing: 0.12em; margin-top: 10px;
}
.cover-star {
  font-size: 0.9rem; color: rgba(212,96,138,0.4);
  margin: 28px 0; position: relative; z-index: 1;
  letter-spacing: 1.2em;
}
.cover-sub {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic; font-size: 1rem;
  color: rgba(255,255,255,0.25); max-width: 440px; line-height: 2.0;
  position: relative; z-index: 1;
  border-top: 1px solid rgba(255,255,255,0.08);
  border-bottom: 1px solid rgba(255,255,255,0.08);
  padding: 20px 0;
}
.cover-sub strong { color: rgba(212,96,138,0.5); font-weight: 400; }
.cover-meta {
  font-family: 'DM Mono', monospace; font-size: 0.45rem;
  letter-spacing: 0.5em; text-transform: uppercase;
  color: rgba(255,255,255,0.12); margin-top: 32px;
  position: relative; z-index: 1;
}

/* ═══════════════════════════════════════
   PROFILES
═══════════════════════════════════════ */
.profiles-section {
  background: var(--parchment);
  border-bottom: 1px solid var(--border-warm);
  padding: 80px 40px;
}
.profiles-inner { max-width: 900px; margin: 0 auto; }
.profiles-label {
  font-family: 'DM Mono', monospace;
  font-size: 0.46rem; letter-spacing: 0.65em; text-transform: uppercase;
  color: var(--ink-ghost); text-align: center; margin-bottom: 50px;
}
.profiles-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 32px;
}
@media (max-width: 640px) { .profiles-grid { grid-template-columns: 1fr; } }

.profile-card {
  border-radius: 12px; overflow: hidden;
  box-shadow: 0 6px 30px var(--shadow);
}
.profile-card-head {
  padding: 28px 28px 20px;
}
.profile-card-aya .profile-card-head { background: linear-gradient(135deg, #f8e8f0, #f0d8e8); }
.profile-card-yunho .profile-card-head { background: linear-gradient(135deg, #1a2d4a, #0e1c30); }

.profile-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.3rem; font-weight: 700;
  letter-spacing: 0.02em; margin-bottom: 4px;
}
.profile-card-aya .profile-name { color: var(--aya-pink); }
.profile-card-yunho .profile-name { color: #d0e0f0; }

.profile-alias {
  font-family: 'DM Mono', monospace;
  font-size: 0.46rem; letter-spacing: 0.4em; text-transform: uppercase;
  margin-bottom: 14px;
}
.profile-card-aya .profile-alias { color: rgba(212,96,138,0.6); }
.profile-card-yunho .profile-alias { color: rgba(160,192,224,0.5); }

.profile-stats { display: flex; gap: 16px; flex-wrap: wrap; }
.profile-stat { text-align: center; }
.profile-stat-n {
  font-family: 'Playfair Display', serif;
  font-size: 0.8rem; font-weight: 700; display: block;
}
.profile-stat-l {
  font-family: 'DM Mono', monospace;
  font-size: 0.38rem; letter-spacing: 0.35em; text-transform: uppercase;
  display: block; margin-top: 1px;
}
.profile-card-aya .profile-stat-n { color: var(--aya-pink); }
.profile-card-aya .profile-stat-l { color: rgba(212,96,138,0.5); }
.profile-card-yunho .profile-stat-n { color: #a0c0e0; }
.profile-card-yunho .profile-stat-l { color: rgba(160,192,224,0.4); }

.profile-card-body {
  padding: 22px 28px 26px;
  background: var(--cream);
}
.profile-card-body p {
  font-size: 0.9rem; line-height: 1.9; color: var(--ink-mid);
  margin-bottom: 0.8em;
}
.profile-card-body p:last-child { margin-bottom: 0; }
.profile-card-body strong { color: var(--ink); font-weight: 600; }

/* ═══════════════════════════════════════
   LITHIC SYSTEM
═══════════════════════════════════════ */
.lithic-bar {
  background: var(--yunho-blue);
  padding: 28px 40px;
  text-align: center;
}
.lithic-inner {
  max-width: 700px; margin: 0 auto;
  display: flex; gap: 40px; justify-content: center; flex-wrap: wrap;
}
.lithic-unit { text-align: center; }
.lithic-symbol {
  font-family: 'Playfair Display', serif;
  font-size: 1.4rem; color: var(--gold-soft);
  display: block; margin-bottom: 4px;
}
.lithic-name {
  font-family: 'DM Mono', monospace;
  font-size: 0.44rem; letter-spacing: 0.5em; text-transform: uppercase;
  color: rgba(160,192,224,0.5); display: block; margin-bottom: 4px;
}
.lithic-val {
  font-family: 'EB Garamond', serif;
  font-size: 0.8rem; color: rgba(208,224,240,0.5);
  font-style: italic;
}

/* ═══════════════════════════════════════
   BOOK / CHAPTER
═══════════════════════════════════════ */
.book { max-width: 760px; margin: 0 auto; padding: 70px 28px 120px; }

.ch-meta { text-align: center; margin-bottom: 60px; }
.ch-eye {
  font-family: 'DM Mono', monospace; font-size: 0.46rem;
  letter-spacing: 0.65em; text-transform: uppercase;
  color: var(--ink-ghost); margin-bottom: 16px;
}
.ch-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.6rem, 4.5vw, 2.8rem);
  font-weight: 900; line-height: 1.1; color: var(--ink);
  margin-bottom: 16px; letter-spacing: -0.01em;
}
.ch-sub {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic; font-size: 1rem; color: var(--ink-light);
  max-width: 440px; margin: 0 auto; line-height: 1.9;
}
.ch-rule {
  display: flex; align-items: center; gap: 18px;
  margin: 22px auto 0; max-width: 280px;
}
.ch-rule-line { flex: 1; height: 1px; background: var(--beige-mid); }
.ch-rule-gem { font-size: 0.6rem; color: var(--beige-deep); }

/* ═══════════════════════════════════════
   PROSE
═══════════════════════════════════════ */
p {
  font-size: 1.08rem; line-height: 2.1;
  margin-bottom: 1.5em; color: var(--ink-soft);
}
.chapter-body > p:first-of-type::first-letter {
  font-family: 'Playfair Display', serif;
  font-size: 4.2rem; font-weight: 900;
  float: left; line-height: 0.75;
  margin-right: 10px; margin-top: 12px;
  color: var(--aya-pink);
}
em { font-style: italic; }

/* DIALOGUE */
.a {
  font-style: italic; font-weight: 500;
  color: var(--aya-pink);
}
.y {
  font-style: italic; font-weight: 500;
  color: var(--yunho-blue);
}

/* ═══════════════════════════════════════
   DIALOGUE BUBBLES (special exchanges)
═══════════════════════════════════════ */
.exchange {
  margin: 32px 0;
  display: flex; flex-direction: column; gap: 10px;
}
.bubble {
  max-width: 82%; padding: 14px 20px;
  border-radius: 18px; line-height: 1.75;
  font-size: 0.98rem;
  position: relative;
}
.bubble-a {
  align-self: flex-start;
  background: var(--aya-bg);
  border: 1px solid rgba(212,96,138,0.18);
  border-bottom-left-radius: 4px;
  color: var(--aya-pink);
  font-style: italic; font-weight: 500;
}
.bubble-a::before {
  content: 'Aya';
  font-family: 'DM Mono', monospace;
  font-size: 0.42rem; letter-spacing: 0.4em; text-transform: uppercase;
  color: var(--aya-soft); display: block; margin-bottom: 5px;
  font-style: normal;
}
.bubble-y {
  align-self: flex-end;
  background: var(--yunho-bg);
  border: 1px solid rgba(26,45,74,0.15);
  border-bottom-right-radius: 4px;
  color: var(--yunho-blue);
  font-style: italic; font-weight: 500;
}
.bubble-y::before {
  content: 'Yunho';
  font-family: 'DM Mono', monospace;
  font-size: 0.42rem; letter-spacing: 0.4em; text-transform: uppercase;
  color: var(--yunho-soft); display: block; margin-bottom: 5px; text-align: right;
  font-style: normal;
}

/* ═══════════════════════════════════════
   SPECIAL SCENES
═══════════════════════════════════════ */
.scene-box {
  background: var(--cream);
  border: 1px solid var(--border-warm);
  border-radius: 10px;
  padding: 30px 34px; margin: 36px 0;
  position: relative;
}
.scene-box::before {
  content: '';
  position: absolute; top: 0; left: 24px; right: 24px; height: 2px;
  background: linear-gradient(90deg, transparent, var(--aya-soft), var(--yunho-soft), transparent);
  border-radius: 2px;
}
.scene-box p { font-size: 1.04rem; line-height: 2.1; margin-bottom: 1.3em; }
.scene-box p:last-child { margin-bottom: 0; }

/* INTERNAL */
.internal {
  border-left: 2px solid var(--beige-mid);
  padding: 16px 22px; margin: 28px 0;
  font-size: 0.92rem; font-style: italic;
  color: var(--ink-light); line-height: 2.0;
  border-radius: 0 8px 8px 0;
  background: rgba(255,255,255,0.5);
}
.int-y {
  border-left-color: var(--yunho-soft);
  background: rgba(26,45,74,0.03);
  color: var(--yunho-mid);
}
.int-a {
  border-left-color: var(--aya-soft);
  background: rgba(212,96,138,0.03);
  color: var(--aya-pink);
}

/* BREAK */
.break { display: flex; align-items: center; gap: 20px; margin: 48px 0; }
.break-line { flex: 1; height: 1px; background: var(--beige-mid); }
.break-mark { font-size: 0.65rem; color: var(--beige-deep); letter-spacing: 0.3em; }

.round {
  font-family: 'DM Mono', monospace;
  font-size: 0.46rem; letter-spacing: 0.55em; text-transform: uppercase;
  color: var(--ink-ghost); margin: 28px 0 10px;
}

/* WORLD NOTE */
.world-note {
  background: linear-gradient(135deg, var(--yunho-bg), #f0f4f8);
  border: 1px solid rgba(26,45,74,0.12);
  border-left: 3px solid var(--yunho-blue);
  border-radius: 0 8px 8px 0;
  padding: 18px 22px; margin: 28px 0;
  font-family: 'DM Mono', monospace; font-size: 0.68rem;
  line-height: 1.9; color: var(--yunho-mid);
}
.world-note-stamp {
  font-size: 0.42rem; letter-spacing: 0.55em; text-transform: uppercase;
  color: var(--yunho-soft); margin-bottom: 8px; display: block;
}

/* PENTHOUSE INVENTORY */
.inventory {
  background: var(--aya-bg);
  border: 1px solid rgba(212,96,138,0.15);
  border-radius: 10px; padding: 22px 26px; margin: 28px 0;
  font-family: 'DM Mono', monospace; font-size: 0.68rem;
  line-height: 1.95; color: var(--aya-pink);
}
.inventory-stamp {
  font-size: 0.42rem; letter-spacing: 0.55em; text-transform: uppercase;
  color: var(--aya-soft); margin-bottom: 10px; display: block;
}
.inventory li {
  list-style: none; padding: 4px 0;
  border-bottom: 1px solid rgba(212,96,138,0.08);
  color: var(--ink-mid);
}
.inventory li::before { content: '✦ '; color: var(--aya-soft); }
.inventory li:last-child { border-bottom: none; }

/* END */
.end-cap {
  text-align: center; margin: 70px 0 20px;
  padding: 28px 0; border-top: 1px solid var(--border);
}
.end-cap p {
  font-family: 'DM Mono', monospace; font-size: 0.48rem;
  letter-spacing: 0.45em; text-transform: uppercase;
  color: var(--ink-ghost); margin: 0; line-height: 2.0;
}
.end-cap em {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic; font-size: 0.9rem;
  color: var(--aya-pink); letter-spacing: 0.08em;
  display: block; margin-top: 12px;
}
</style>
</head>
<body>

<!-- ═══ COVER ═══ -->
<section class="cover">
  <p class="cover-series">Killing Frequency · Earth, 2026 · Seoul · Where Realms Breathe Through the Walls</p>
  <p class="cover-chapter">Chapter One</p>
  <h1 class="cover-title">
    Little Star
    <em>or: why the God-Architect keeps her anyway</em>
  </h1>
  <p class="cover-star">✦ · ✦ · ✦</p>
  <p class="cover-sub">
    She is twelve Decays old and she has decided<br>
    his penthouse is hers now.<br><br>
    He has not corrected this.<br>
    <strong>He is working on a response.</strong>
  </p>
  <p class="cover-meta">Jeong Yunho Stefano · Aya · 2026 · The Lithic Age System · Comedy · Warmth</p>
</section>

<!-- ═══ LITHIC SYSTEM ═══ -->
<div class="lithic-bar">
  <div class="lithic-inner">
    <div class="lithic-unit">
      <span class="lithic-symbol">𝛿</span>
      <span class="lithic-name">One Decay</span>
      <span class="lithic-val">= 1 billion years</span>
    </div>
    <div class="lithic-unit">
      <span class="lithic-symbol">Ω</span>
      <span class="lithic-name">One Stable Isotope</span>
      <span class="lithic-val">= 100 billion years</span>
    </div>
    <div class="lithic-unit">
      <span class="lithic-symbol">⬡</span>
      <span class="lithic-name">Density</span>
      <span class="lithic-val">weight of accumulated years</span>
    </div>
    <div class="lithic-unit">
      <span class="lithic-symbol">◌</span>
      <span class="lithic-name">The Solvent</span>
      <span class="lithic-val">the one exception. her.</span>
    </div>
  </div>
</div>

<!-- ═══ PROFILES ═══ -->
<div class="profiles-section">
  <div class="profiles-inner">
    <p class="profiles-label">The Two of Them · As They Are</p>
    <div class="profiles-grid">

      <!-- AYA -->
      <div class="profile-card profile-card-aya">
        <div class="profile-card-head">
          <p class="profile-alias">Lirielle · The Solvent · The Embodiment of Endings (She Doesn't Know Yet)</p>
          <h2 class="profile-name">Aya</h2>
          <div class="profile-stats">
            <div class="profile-stat">
              <span class="profile-stat-n">4'11"</span>
              <span class="profile-stat-l">Height</span>
            </div>
            <div class="profile-stat">
              <span class="profile-stat-n">12 𝛿</span>
              <span class="profile-stat-l">Age (12 Billion Years)</span>
            </div>
            <div class="profile-stat">
              <span class="profile-stat-n">The Seventh</span>
              <span class="profile-stat-l">Birth Order</span>
            </div>
            <div class="profile-stat">
              <span class="profile-stat-n">Zero</span>
              <span class="profile-stat-l">Lithic Density</span>
            </div>
          </div>
        </div>
        <div class="profile-card-body">
          <p><strong>Physical:</strong> 4'11" of something that has chosen to be exactly this small, which is if you think about it arguably the most powerful choice in any room. Pale as unglazed porcelain, with the particular, uncanny quality of something precisely arranged — features that are beautiful in a way that takes a moment to fully process. Black hair falling long and straight with soft bangs that curl gently at her cheekbones. Dark eyes that are a little too bright sometimes, the brightness of something processing twelve billion years of accumulated sensory data before snapping back to <em>oh, you said something.</em> Small hands. Small wrists. She moves through spaces like water — not pushing, not asserting, simply flowing, with the serenity of something that has never been threatened by anything. She has simply forgotten to translate this into normal human social confidence.</p>
          <p><strong>Personality:</strong> Jolly. Whimsical. Irrepressibly, relentlessly delighted by things. She asks <em>why</em> the way other beings breathe. She knits. She steals things — not for the things, for the cleverness of it. She is bratty in the specific way of someone who grew up knowing exactly which buttons to press and finding this tremendously funny. She wants cuddles and says so directly. She is not naive. She has existed for twelve billion years and she has chosen joy anyway. This is not stupidity. Yunho suspects it is the most radical act available to her. He has never told her this. The file is large.</p>
          <p><strong>Speech:</strong> <em>"e-eh... I wanted more cookies."</em> / <em>"yuyu, did you miss meee?"</em> / <em>"I want cuddles, yuyu."</em> Warm, rambling, jolly — the speech of someone who finds every sentence an adventure. She uses his nickname relentlessly. She tested seventeen variations when she was very small and that was the one that made his eye twitch.</p>
        </div>
      </div>

      <!-- YUNHO -->
      <div class="profile-card profile-card-yunho">
        <div class="profile-card-head">
          <p class="profile-alias">The God-Architect · Caelum · The Lithic Law Made Patient</p>
          <h2 class="profile-name" style="color:#d0e0f0;">Jeong Yunho Stefano</h2>
          <div class="profile-stats">
            <div class="profile-stat">
              <span class="profile-stat-n">6'8"</span>
              <span class="profile-stat-l">Height</span>
            </div>
            <div class="profile-stat">
              <span class="profile-stat-n">12,000 𝛿</span>
              <span class="profile-stat-l">Age (120 Stable Isotopes)</span>
            </div>
            <div class="profile-stat">
              <span class="profile-stat-n">Predates</span>
              <span class="profile-stat-l">The Progenitors</span>
            </div>
            <div class="profile-stat">
              <span class="profile-stat-n">Maximum</span>
              <span class="profile-stat-l">Lithic Density</span>
  
