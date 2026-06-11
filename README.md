<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AgroVerde Tech — Do campo ao dado, do dado à colheita.</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<style>
/* === RESET & VARIABLES === */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --verde: #1E4D1A;
  --verde-mid: #2E7026;
  --verde-light: #4A9B40;
  --verde-pale: #C8E6C4;
  --verde-mist: #EEF6ED;
  --terra: #8B5A2B;
  --terra-light: #C48A55;
  --terra-pale: #F2E4D4;
  --off-white: #F7F4EE;
  --cream: #FFFDF9;
  --dark: #0F1E0D;
  --mid: #3A4A38;
  --muted: #7A8C78;
  --border: rgba(30,77,26,0.12);
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Lato', sans-serif;
  --nav-h: 72px;
  --radius: 4px;
  --radius-lg: 12px;
  --shadow: 0 2px 24px rgba(15,30,13,0.10);
  --shadow-lg: 0 8px 48px rgba(15,30,13,0.18);
}

html { scroll-behavior: smooth; }

body {
  font-family: var(--font-body);
  background: var(--cream);
  color: var(--dark);
  overflow-x: hidden;
  line-height: 1.6;
}

/* === TYPOGRAPHY === */
h1, h2, h3, h4 { font-family: var(--font-display); line-height: 1.2; }
h1 { font-size: clamp(2.4rem, 6vw, 4.2rem); }
h2 { font-size: clamp(2rem, 4vw, 3rem); }
h3 { font-size: clamp(1.2rem, 2.5vw, 1.6rem); }
p { font-size: 1.05rem; line-height: 1.75; color: var(--mid); }

/* === UTILITIES === */
.container { max-width: 1200px; margin: 0 auto; padding: 0 1.5rem; }
.section { padding: 100px 0; }
.label {
  display: inline-block;
  font-family: var(--font-body);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--verde-light);
  margin-bottom: 1rem;
}
.label::before { content: '— '; color: var(--terra-light); }

/* Scroll animation */
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.reveal.visible { opacity: 1; transform: translateY(0); }
.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.2s; }
.reveal-delay-3 { transition-delay: 0.3s; }
.reveal-delay-4 { transition-delay: 0.4s; }

/* === NAVIGATION === */
/* SEÇÃO: nav */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
  height: var(--nav-h);
  background: rgba(247,244,238,0.94);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  transition: box-shadow 0.3s;
}
nav.scrolled { box-shadow: var(--shadow); }

.nav-inner {
  max-width: 1200px; margin: 0 auto; padding: 0 1.5rem;
  height: 100%;
  display: flex; align-items: center; justify-content: space-between;
}

.nav-logo {
  display: flex; align-items: center; gap: 10px;
  text-decoration: none;
}
.nav-logo-mark {
  width: 36px; height: 36px;
  background: var(--verde);
  border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
}
.nav-logo-mark svg { width: 20px; height: 20px; fill: var(--off-white); }
.nav-logo-text {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--verde);
}
.nav-logo-text span { color: var(--terra); }

.nav-links {
  display: flex; align-items: center; gap: 2rem;
  list-style: none;
}
.nav-links a {
  font-size: 0.88rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-decoration: none;
  color: var(--mid);
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--verde); }

.nav-cta {
  background: var(--verde);
  color: var(--off-white) !important;
  padding: 10px 22px;
  border-radius: var(--radius);
  transition: background 0.2s !important;
}
.nav-cta:hover { background: var(--verde-mid) !important; color: white !important; }

.hamburger {
  display: none;
  flex-direction: column; gap: 5px;
  cursor: pointer; background: none; border: none; padding: 6px;
}
.hamburger span {
  display: block; width: 24px; height: 2px;
  background: var(--verde);
  transition: all 0.3s;
}

/* === HERO === */
/* SEÇÃO: hero */
.hero {
  min-height: 100vh;
  background: var(--verde);
  position: relative;
  overflow: hidden;
  display: flex; align-items: center;
  padding-top: var(--nav-h);
}

/* Decorative grain texture overlay */
.hero::before {
  content: '';
  position: absolute; inset: 0;
  background-image:
    radial-gradient(ellipse 80% 60% at 70% 50%, rgba(74,155,64,0.25) 0%, transparent 70%),
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
}

/* Diagonal bottom crop */
.hero::after {
  content: '';
  position: absolute; bottom: -1px; left: 0; right: 0;
  height: 120px;
  background: var(--cream);
  clip-path: polygon(0 100%, 100% 100%, 100% 0);
}

.hero-inner {
  position: relative; z-index: 2;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  width: 100%; max-width: 1200px; margin: 0 auto; padding: 4rem 1.5rem 8rem;
}

.hero-label {
  font-size: 0.72rem; font-weight: 700;
  letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--verde-pale);
  display: block; margin-bottom: 1.2rem;
}
.hero-label::before { content: '// '; color: var(--terra-light); }

.hero h1 {
  color: var(--off-white);
  margin-bottom: 1.5rem;
  font-style: italic;
}
.hero h1 em { font-style: normal; color: var(--verde-pale); }

.hero-sub {
  color: rgba(247,244,238,0.72);
  font-size: 1.1rem;
  margin-bottom: 2.5rem;
  max-width: 480px;
}

.hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }

.btn-primary {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 14px 28px;
  background: var(--terra);
  color: var(--off-white);
  text-decoration: none;
  font-weight: 700; font-size: 0.9rem;
  letter-spacing: 0.03em;
  border-radius: var(--radius);
  transition: background 0.2s, transform 0.15s;
  border: none; cursor: pointer;
}
.btn-primary:hover { background: var(--terra-light); transform: translateY(-1px); }

.btn-outline {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 14px 28px;
  background: transparent;
  color: var(--off-white);
  text-decoration: none;
  font-weight: 700; font-size: 0.9rem;
  letter-spacing: 0.03em;
  border-radius: var(--radius);
  border: 1.5px solid rgba(247,244,238,0.4);
  transition: border-color 0.2s, background 0.2s;
}
.btn-outline:hover { border-color: rgba(247,244,238,0.8); background: rgba(247,244,238,0.08); }

.hero-visual {
  position: relative;
}

.hero-card {
  background: rgba(247,244,238,0.08);
  border: 1px solid rgba(247,244,238,0.15);
  border-radius: var(--radius-lg);
  padding: 2rem;
  backdrop-filter: blur(8px);
  position: relative;
  overflow: hidden;
}

.hero-card-field {
  width: 100%; aspect-ratio: 4/3;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 1.5rem;
  background: rgba(255,255,255,0.06);
  position: relative;
}

/* SVG field illustration */
.field-svg {
  width: 100%; height: 100%;
  object-fit: cover;
}

.hero-stats {
  display: grid; grid-template-columns: 1fr 1fr 1fr;
  gap: 1rem;
}

.hero-stat-item {
  text-align: center;
  padding: 0.75rem;
  background: rgba(255,255,255,0.06);
  border-radius: 6px;
}

.hero-stat-num {
  display: block;
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--verde-pale);
}
.hero-stat-label {
  font-size: 0.72rem;
  color: rgba(247,244,238,0.55);
  letter-spacing: 0.04em;
}

/* === SOLUTIONS === */
/* SEÇÃO: solucoes */
.solucoes { background: var(--cream); }

.section-head {
  text-align: center;
  max-width: 640px;
  margin: 0 auto 4rem;
}
.section-head h2 { color: var(--verde); margin-bottom: 1rem; }
.section-head p { color: var(--muted); }

.sol-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}

.sol-card {
  background: white;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  transition: transform 0.25s, box-shadow 0.25s, border-color 0.25s;
  position: relative;
  overflow: hidden;
}
.sol-card::after {
  content: '';
  position: absolute; bottom: 0; left: 0; right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--verde), var(--verde-light));
  transform: scaleX(0); transform-origin: left;
  transition: transform 0.3s ease;
}
.sol-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-lg); border-color: var(--verde-pale); }
.sol-card:hover::after { transform: scaleX(1); }

.sol-icon {
  width: 52px; height: 52px;
  background: var(--verde-mist);
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 1.25rem;
}
.sol-icon svg { width: 26px; height: 26px; stroke: var(--verde); fill: none; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }

.sol-card h3 { color: var(--verde); margin-bottom: 0.6rem; font-size: 1.15rem; }
.sol-card p { font-size: 0.93rem; color: var(--muted); margin: 0; }

/* === DIFERENCIAIS === */
/* SEÇÃO: diferenciais */
.diferenciais {
  background: var(--verde);
  position: relative;
  overflow: hidden;
}
.diferenciais::before {
  content: '';
  position: absolute; inset: 0;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='60' height='60'%3E%3Ccircle cx='30' cy='30' r='1' fill='%234A9B40' opacity='0.4'/%3E%3C/svg%3E");
  pointer-events: none;
}

.diff-inner {
  position: relative; z-index: 2;
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 6rem;
  align-items: center;
}

.diff-text .label { color: var(--verde-pale); }
.diff-text .label::before { color: var(--terra-light); }
.diff-text h2 { color: var(--off-white); margin-bottom: 1.25rem; }
.diff-text p { color: rgba(247,244,238,0.65); }

.diff-nums {
  display: grid; grid-template-columns: 1fr 1fr;
  gap: 2px;
}

.diff-num-item {
  padding: 2.5rem;
  background: rgba(247,244,238,0.05);
  transition: background 0.25s;
}
.diff-num-item:hover { background: rgba(247,244,238,0.09); }

.diff-num-item:nth-child(1) { border-radius: var(--radius-lg) 0 0 0; }
.diff-num-item:nth-child(2) { border-radius: 0 var(--radius-lg) 0 0; }
.diff-num-item:nth-child(3) { border-radius: 0 0 0 var(--radius-lg); }
.diff-num-item:nth-child(4) { border-radius: 0 0 var(--radius-lg) 0; }

.diff-big {
  font-family: var(--font-display);
  font-size: clamp(2.4rem, 4vw, 3.6rem);
  font-weight: 700;
  color: var(--verde-pale);
  line-height: 1;
  margin-bottom: 0.4rem;
  display: block;
}
.diff-big span { color: var(--terra-light); }

.diff-desc {
  font-size: 0.88rem;
  color: rgba(247,244,238,0.55);
  font-weight: 400;
}

/* === COMO FUNCIONA === */
/* SEÇÃO: como-funciona */
.como { background: var(--off-white); }

.steps-wrap {
  display: grid;
  grid-template-columns: 1fr 40px 1fr 40px 1fr;
  gap: 0;
  align-items: start;
  margin-top: 4rem;
}

.step {
  text-align: center;
  padding: 0 1rem;
}

.step-num {
  width: 64px; height: 64px;
  background: var(--verde);
  color: var(--off-white);
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 700;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  margin: 0 auto 1.5rem;
  position: relative;
  box-shadow: 0 0 0 8px rgba(30,77,26,0.1);
}

.step-arrow {
  display: flex; align-items: center; justify-content: center;
  padding-top: 24px;
  color: var(--verde-pale);
}
.step-arrow svg { width: 28px; height: 28px; stroke: var(--verde-light); fill: none; stroke-width: 2; }

.step h3 { color: var(--verde); margin-bottom: 0.6rem; font-size: 1.1rem; }
.step p { font-size: 0.9rem; color: var(--muted); }

.step-icon {
  width: 48px; height: 48px;
  background: var(--verde-mist);
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  margin: 1.25rem auto;
}
.step-icon svg { width: 24px; height: 24px; stroke: var(--verde); fill: none; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }

/* === CASES / DEPOIMENTOS === */
/* SEÇÃO: cases */
.cases { background: var(--cream); }

.cases-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  margin-top: 3.5rem;
}

.case-card {
  background: white;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 2rem;
  position: relative;
}

.case-quote-mark {
  font-family: var(--font-display);
  font-size: 4rem;
  line-height: 0.6;
  color: var(--verde-pale);
  display: block;
  margin-bottom: 1rem;
}

.case-text {
  font-style: italic;
  color: var(--mid);
  font-size: 0.95rem;
  margin-bottom: 1.5rem;
  line-height: 1.7;
}

.case-person {
  display: flex; align-items: center; gap: 12px;
  border-top: 1px solid var(--border);
  padding-top: 1rem;
}

.case-avatar {
  width: 44px; height: 44px;
  border-radius: 50%;
  background: var(--verde-mist);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display);
  font-weight: 700;
  color: var(--verde);
  font-size: 1rem;
  flex-shrink: 0;
}

.case-name {
  font-weight: 700;
  font-size: 0.9rem;
  color: var(--dark);
  display: block;
}
.case-role {
  font-size: 0.8rem;
  color: var(--muted);
}

.case-location {
  margin-left: auto;
  text-align: right;
}
.case-state {
  font-size: 0.75rem;
  color: var(--verde-light);
  font-weight: 700;
  letter-spacing: 0.05em;
  display: block;
}
.case-crop {
  font-size: 0.72rem;
  color: var(--muted);
}

/* === BLOG === */
/* SEÇÃO: blog */
.blog { background: var(--off-white); }

.blog-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 1.5rem;
  margin-top: 3.5rem;
}

.blog-main {
  background: white;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
}

.blog-thumb {
  width: 100%;
  aspect-ratio: 16/9;
  background: var(--verde-mist);
  display: flex; align-items: center; justify-content: center;
  position: relative;
  overflow: hidden;
}

.blog-thumb-bg {
  position: absolute; inset: 0;
  background: linear-gradient(135deg, var(--verde-mist), var(--terra-pale));
}
.blog-thumb svg {
  width: 64px; height: 64px;
  stroke: rgba(30,77,26,0.25);
  fill: none; stroke-width: 1; stroke-linecap: round; stroke-linejoin: round;
  position: relative; z-index: 1;
}

.blog-body { padding: 1.5rem; }
.blog-tag {
  font-size: 0.72rem; font-weight: 700; letter-spacing: 0.12em;
  text-transform: uppercase; color: var(--terra);
  margin-bottom: 0.5rem; display: block;
}
.blog-main h3 { font-size: 1.25rem; color: var(--verde); margin-bottom: 0.75rem; }
.blog-main p { font-size: 0.9rem; color: var(--muted); margin-bottom: 1rem; }
.blog-meta { font-size: 0.78rem; color: var(--muted); }

.blog-side {
  display: flex; flex-direction: column; gap: 1.5rem;
}

.blog-mini {
  background: white;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 1.25rem;
  flex: 1;
}
.blog-mini-thumb {
  width: 100%;
  aspect-ratio: 3/2;
  background: var(--verde-mist);
  border-radius: 6px;
  margin-bottom: 1rem;
  display: flex; align-items: center; justify-content: center;
  overflow: hidden;
  position: relative;
}
.blog-mini-thumb .mini-bg {
  position: absolute; inset: 0;
  background: linear-gradient(135deg, var(--verde-mist), var(--verde-pale));
}
.blog-mini-thumb svg {
  width: 32px; height: 32px;
  stroke: rgba(30,77,26,0.3); fill: none; stroke-width: 1.2;
  stroke-linecap: round; stroke-linejoin: round;
  position: relative; z-index: 1;
}
.blog-mini .blog-tag { font-size: 0.65rem; }
.blog-mini h3 { font-size: 0.95rem; color: var(--verde); margin-bottom: 0.4rem; }
.blog-mini .blog-meta { font-size: 0.73rem; color: var(--muted); }

/* === CONTATO === */
/* SEÇÃO: contato */
.contato { background: var(--cream); }

.contato-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: start;
}

.contato-info .label { }
.contato-info h2 { color: var(--verde); margin-bottom: 1rem; }
.contato-info > p { color: var(--muted); margin-bottom: 2rem; }

.contato-detail {
  display: flex; align-items: flex-start; gap: 12px;
  margin-bottom: 1.25rem;
}
.contato-detail-icon {
  width: 40px; height: 40px;
  background: var(--verde-mist);
  border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.contato-detail-icon svg { width: 20px; height: 20px; stroke: var(--verde); fill: none; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.contato-detail-text span { display: block; font-weight: 700; font-size: 0.88rem; color: var(--dark); }
.contato-detail-text small { font-size: 0.84rem; color: var(--muted); }

.social-links {
  display: flex; gap: 10px;
  margin-top: 2rem;
}
.social-btn {
  width: 40px; height: 40px;
  background: var(--verde-mist);
  border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  text-decoration: none;
  transition: background 0.2s;
}
.social-btn:hover { background: var(--verde-pale); }
.social-btn svg { width: 18px; height: 18px; stroke: var(--verde); fill: none; stroke-width: 1.6; stroke-linecap: round; stroke-linejoin: round; }

/* Form */
.form-group { margin-bottom: 1.25rem; }
.form-group label {
  display: block;
  font-size: 0.82rem; font-weight: 700;
  color: var(--mid);
  margin-bottom: 6px;
  letter-spacing: 0.02em;
}
.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 12px 14px;
  border: 1.5px solid var(--border);
  border-radius: var(--radius);
  background: white;
  font-family: var(--font-body);
  font-size: 0.95rem;
  color: var(--dark);
  transition: border-color 0.2s, box-shadow 0.2s;
  outline: none;
}
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  border-color: var(--verde);
  box-shadow: 0 0 0 3px rgba(30,77,26,0.08);
}
.form-group textarea { resize: vertical; min-height: 100px; }

.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }

/* === FOOTER === */
/* SEÇÃO: footer */
footer {
  background: var(--dark);
  padding: 60px 0 30px;
}

.footer-inner {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer-brand .nav-logo { margin-bottom: 1rem; }
.footer-brand .nav-logo-text { color: var(--off-white); }
.footer-brand p { font-size: 0.88rem; color: rgba(247,244,238,0.45); line-height: 1.7; max-width: 260px; }

.footer-col h4 {
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(247,244,238,0.4);
  margin-bottom: 1.25rem;
}

.footer-col ul { list-style: none; }
.footer-col ul li { margin-bottom: 0.7rem; }
.footer-col ul li a {
  font-size: 0.88rem;
  color: rgba(247,244,238,0.65);
  text-decoration: none;
  transition: color 0.2s;
}
.footer-col ul li a:hover { color: var(--verde-pale); }

.footer-bottom {
  border-top: 1px solid rgba(247,244,238,0.1);
  padding-top: 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}
.footer-bottom p { font-size: 0.82rem; color: rgba(247,244,238,0.3); margin: 0; }
.footer-certif {
  display: flex; gap: 12px;
}
.certif-badge {
  font-size: 0.7rem;
  padding: 4px 10px;
  border-radius: 4px;
  background: rgba(247,244,238,0.07);
  color: rgba(247,244,238,0.4);
  border: 1px solid rgba(247,244,238,0.1);
}

/* === RESPONSIVE === */
@media (max-width: 960px) {
  .hero-inner { grid-template-columns: 1fr; }
  .hero-visual { display: none; }
  .diff-inner { grid-template-columns: 1fr; gap: 3rem; }
  .steps-wrap { grid-template-columns: 1fr; gap: 2rem; }
  .step-arrow { display: none; }
  .blog-grid { grid-template-columns: 1fr; }
  .blog-side { flex-direction: row; }
  .contato-inner { grid-template-columns: 1fr; gap: 3rem; }
  .footer-inner { grid-template-columns: 1fr 1fr; }
}

@media (max-width: 640px) {
  .section { padding: 70px 0; }
  .nav-links { display: none; }
  .nav-links.open {
    display: flex; flex-direction: column;
    position: absolute; top: var(--nav-h); left: 0; right: 0;
    background: var(--off-white);
    padding: 1.5rem;
    border-bottom: 1px solid var(--border);
    gap: 1rem;
    box-shadow: var(--shadow);
  }
  .hamburger { display: flex; }
  .diff-nums { grid-template-columns: 1fr; }
  .form-row { grid-template-columns: 1fr; }
  .blog-side { flex-direction: column; }
  .footer-inner { grid-template-columns: 1fr; gap: 2rem; }
  .footer-bottom { flex-direction: column; align-items: flex-start; }
}
</style>
</head>
<body>

<!-- SEÇÃO: nav -->
<nav id="navbar" role="navigation" aria-label="Navegação principal">
  <div class="nav-inner">
    <a href="#" class="nav-logo" aria-label="AgroVerde Tech — página inicial">
      <div class="nav-logo-mark">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10S17.5 2 12 2zm0 0c0 5.5-4 9-4 9m4-9c0 5.5 4 9 4 9"/></svg>
      </div>
      <span class="nav-logo-text">Agro<span>Verde</span> Tech</span>
    </a>
    <ul class="nav-links" id="nav-links" role="list">
      <li><a href="#solucoes">Soluções</a></li>
      <li><a href="#como-funciona">Como Funciona</a></li>
      <li><a href="#cases">Cases</a></li>
      <li><a href="#blog">Insights</a></li>
      <li><a href="#contato" class="nav-cta">Fale Conosco</a></li>
    </ul>
    <button class="hamburger" id="hamburger" aria-label="Abrir menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<!-- SEÇÃO: hero -->
<section class="hero" aria-label="Apresentação">
  <div class="hero-inner">
    <div class="hero-content">
      <span class="hero-label">Agronegócio · Tecnologia · Inovação</span>
      <h1>Do campo ao dado,<br><em>do dado à colheita.</em></h1>
      <p class="hero-sub">Unimos inteligência artificial, sensores de precisão e conectividade rural para transformar o jeito que o Brasil produz alimentos.</p>
      <div class="hero-actions">
        <a href="#solucoes" class="btn-primary" aria-label="Ver soluções da AgroVerde Tech">
          Ver Soluções
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M5 12h14m-7-7 7 7-7 7"/></svg>
        </a>
        <a href="#cases" class="btn-outline">Cases de Sucesso</a>
      </div>
    </div>
    <div class="hero-visual" aria-hidden="true">
      <div class="hero-card">
        <div class="hero-card-field">
          <svg class="field-svg" viewBox="0 0 480 360" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#2E7026"/>
                <stop offset="100%" stop-color="#4A9B40"/>
              </linearGradient>
            </defs>
            <rect width="480" height="360" fill="url(#sky)" opacity="0.3"/>
            <!-- Field rows -->
            <g opacity="0.6">
              <ellipse cx="240" cy="310" rx="240" ry="60" fill="#1E4D1A" opacity="0.5"/>
              <rect x="0" y="200" width="480" height="160" fill="#1A4018" rx="0"/>
              <!-- Crop rows perspective -->
              <line x1="240" y1="200" x2="0" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="60" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="120" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="180" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="240" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="300" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="360" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="420" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <line x1="240" y1="200" x2="480" y2="360" stroke="#2E7026" stroke-width="2" opacity="0.6"/>
              <!-- Horizontal rows -->
              <line x1="0" y1="230" x2="480" y2="230" stroke="#4A9B40" stroke-width="1" opacity="0.3"/>
              <line x1="0" y1="260" x2="480" y2="260" stroke="#4A9B40" stroke-width="1" opacity="0.3"/>
              <line x1="0" y1="295" x2="480" y2="295" stroke="#4A9B40" stroke-width="1" opacity="0.3"/>
              <line x1="0" y1="330" x2="480" y2="330" stroke="#4A9B40" stroke-width="1" opacity="0.3"/>
            </g>
            <!-- Drone -->
            <g transform="translate(340,100)">
              <rect x="-18" y="-4" width="36" height="8" rx="4" fill="rgba(247,244,238,0.9)"/>
              <circle cx="-18" cy="0" r="8" fill="none" stroke="rgba(247,244,238,0.7)" stroke-width="1.5"/>
              <circle cx="18" cy="0" r="8" fill="none" stroke="rgba(247,244,238,0.7)" stroke-width="1.5"/>
              <circle cx="0" cy="-10" r="6" fill="none" stroke="rgba(247,244,238,0.7)" stroke-width="1.5"/>
              <circle cx="0" cy="10" r="6" fill="none" stroke="rgba(247,244,238,0.7)" stroke-width="1.5"/>
              <!-- Signal waves -->
              <circle cx="0" cy="0" r="16" fill="none" stroke="rgba(200,230,196,0.4)" stroke-width="1"/>
              <circle cx="0" cy="0" r="28" fill="none" stroke="rgba(200,230,196,0.2)" stroke-width="1"/>
            </g>
            <!-- Data points on field -->
            <circle cx="180" cy="280" r="4" fill="rgba(200,230,196,0.8)"/>
            <circle cx="280" cy="260" r="4" fill="rgba(200,230,196,0.8)"/>
            <circle cx="150" cy="320" r="3" fill="rgba(200,230,196,0.6)"/>
            <circle cx="360" cy="290" r="3" fill="rgba(200,230,196,0.6)"/>
          </svg>
        </div>
        <div class="hero-stats">
          <div class="hero-stat-item">
            <span class="hero-stat-num">200k</span>
            <span class="hero-stat-label">hectares</span>
          </div>
          <div class="hero-stat-item">
            <span class="hero-stat-num">98%</span>
            <span class="hero-stat-label">uptime</span>
          </div>
          <div class="hero-stat-item">
            <span class="hero-stat-num">+32%</span>
            <span class="hero-stat-label">produtiv.</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: solucoes -->
<section class="solucoes section" id="solucoes" aria-labelledby="sol-title">
  <div class="container">
    <div class="section-head">
      <span class="label">Soluções</span>
      <h2 id="sol-title">Tecnologia que entende o campo</h2>
      <p>Ferramentas desenvolvidas por especialistas em agronegócio e engenharia de dados para cada etapa da sua produção.</p>
    </div>
    <div class="sol-grid">
      <div class="sol-card reveal">
        <div class="sol-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 2v3m0 14v3M2 12h3m14 0h3M4.22 4.22l2.12 2.12m11.32 11.32 2.12 2.12M4.22 19.78l2.12-2.12M17.66 6.34l2.12-2.12"/></svg>
        </div>
        <h3>Monitoramento em Tempo Real</h3>
        <p>Sensores IoT integrados monitoram solo, clima e culturas 24/7. Alertas inteligentes direto no seu celular, antes que o problema vire prejuízo.</p>
      </div>
      <div class="sol-card reveal reveal-delay-1">
        <div class="sol-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 2a8 8 0 1 0 0 16A8 8 0 0 0 12 2zm0 3v5l4 2"/><path d="M2 12h2m16 0h2M12 2v2m0 16v2"/></svg>
        </div>
        <h3>IA Preditiva</h3>
        <p>Modelos de machine learning analisam histórico, satélite e clima para prever produtividade e recomendar a janela ideal de plantio e colheita.</p>
      </div>
      <div class="sol-card reveal reveal-delay-2">
        <div class="sol-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M1 6h22M1 12h22M5 6v12m14-12v12"/><rect x="1" y="3" width="22" height="18" rx="2"/></svg>
        </div>
        <h3>Conectividade Rural</h3>
        <p>Rede privada de baixa latência via LoRaWAN e satélite. Conectividade mesmo nas áreas mais remotas do Brasil, sem depender de sinal 4G.</p>
      </div>
      <div class="sol-card reveal reveal-delay-3">
        <div class="sol-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M9 21V9"/></svg>
        </div>
        <h3>Gestão de Safras</h3>
        <p>Plataforma integrada para planejamento de talhões, controle de insumos, rastreabilidade e emissão de relatórios para cooperativas e certificadoras.</p>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: diferenciais -->
<section class="diferenciais section" id="diferenciais" aria-labelledby="diff-title">
  <div class="container">
    <div class="diff-inner">
      <div class="diff-text reveal">
        <span class="label">Impacto real</span>
        <h2 id="diff-title">Números que o campo respeita</h2>
        <p>Cada dado é resultado de produtores reais, usando nossa tecnologia todos os dias em todo o Brasil.</p>
      </div>
      <div class="diff-nums reveal reveal-delay-1">
        <div class="diff-num-item">
          <span class="diff-big">200<span>k</span></span>
          <span class="diff-desc">hectares monitorados ativamente</span>
        </div>
        <div class="diff-num-item">
          <span class="diff-big">+32<span>%</span></span>
          <span class="diff-desc">aumento médio de produtividade</span>
        </div>
        <div class="diff-num-item">
          <span class="diff-big">1.2<span>k</span></span>
          <span class="diff-desc">produtores e cooperativas parceiras</span>
        </div>
        <div class="diff-num-item">
          <span class="diff-big">98<span>%</span></span>
          <span class="diff-desc">disponibilidade da plataforma</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: como-funciona -->
<section class="como section" id="como-funciona" aria-labelledby="como-title">
  <div class="container">
    <div class="section-head">
      <span class="label">Processo</span>
      <h2 id="como-title">Simples como plantar, poderoso como a tecnologia</h2>
      <p>Em três etapas, você transforma dados do campo em decisões mais inteligentes.</p>
    </div>
    <div class="steps-wrap">
      <div class="step reveal">
        <div class="step-num" aria-hidden="true">01</div>
        <div class="step-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 2C8 2 4 6 4 10c0 5 8 12 8 12s8-7 8-12c0-4-4-8-8-8z"/><circle cx="12" cy="10" r="3"/></svg>
        </div>
        <h3>Instale os Sensores</h3>
        <p>Instalamos os sensores IoT na sua propriedade em menos de um dia. Zero obra, zero complicação.</p>
      </div>
      <div class="step-arrow" aria-hidden="true">
        <svg viewBox="0 0 24 24"><path d="M5 12h14m-7-7 7 7-7 7"/></svg>
      </div>
      <div class="step reveal reveal-delay-1">
        <div class="step-num" aria-hidden="true">02</div>
        <div class="step-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8m-4-4v4"/></svg>
        </div>
        <h3>Acompanhe no Painel</h3>
        <p>Acesse todos os dados da sua fazenda em tempo real pelo computador ou celular, com alertas personalizados.</p>
      </div>
      <div class="step-arrow" aria-hidden="true">
        <svg viewBox="0 0 24 24"><path d="M5 12h14m-7-7 7 7-7 7"/></svg>
      </div>
      <div class="step reveal reveal-delay-2">
        <div class="step-num" aria-hidden="true">03</div>
        <div class="step-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
        </div>
        <h3>Decida com Dados</h3>
        <p>Receba recomendações da nossa IA e tome decisões mais precisas sobre irrigação, defensivos e colheita.</p>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: cases -->
<section class="cases section" id="cases" aria-labelledby="cases-title">
  <div class="container">
    <div class="section-head">
      <span class="label">Depoimentos</span>
      <h2 id="cases-title">Quem já colhe os resultados</h2>
      <p>Produtores de todo o Brasil que transformaram suas fazendas com a AgroVerde Tech.</p>
    </div>
    <div class="cases-grid">
      <div class="case-card reveal">
        <span class="case-quote-mark" aria-hidden="true">"</span>
        <p class="case-text">Depois de implementar o monitoramento de solo da AgroVerde, minha produção de soja aumentou 28% na primeira safra. O alerta de estresse hídrico salvou metade do meu talhão numa seca inesperada em agosto.</p>
        <div class="case-person">
          <div class="case-avatar" aria-hidden="true">JB</div>
          <div>
            <span class="case-name">José Borges</span>
            <span class="case-role">Produtor de Soja e Milho</span>
          </div>
          <div class="case-location">
            <span class="case-state">MT</span>
            <span class="case-crop">Soja · 4.200 ha</span>
          </div>
        </div>
      </div>
      <div class="case-card reveal reveal-delay-1">
        <span class="case-quote-mark" aria-hidden="true">"</span>
        <p class="case-text">A gestão de safras integrada facilitou muito a prestação de contas com a cooperativa. Antes levava dias para fechar relatórios; hoje é automático e rastreável do plantio à entrega.</p>
        <div class="case-person">
          <div class="case-avatar" aria-hidden="true">CR</div>
          <div>
            <span class="case-name">Carla Rezende</span>
            <span class="case-role">Gerente Técnica — Coop. Nova Terra</span>
          </div>
          <div class="case-location">
            <span class="case-state">GO</span>
            <span class="case-crop">Grãos · 38 associados</span>
          </div>
        </div>
      </div>
      <div class="case-card reveal reveal-delay-2">
        <span class="case-quote-mark" aria-hidden="true">"</span>
        <p class="case-text">Mesmo na área de cerrado sem sinal de celular, a rede LoRaWAN funciona perfeitamente. Os dados chegam em tempo real e a IA preditiva acertou em cheio o melhor momento para colher o algodão este ano.</p>
        <div class="case-person">
          <div class="case-avatar" aria-hidden="true">RA</div>
          <div>
            <span class="case-name">Rodrigo Almeida</span>
            <span class="case-role">Produtor de Algodão</span>
          </div>
          <div class="case-location">
            <span class="case-state">BA</span>
            <span class="case-crop">Algodão · 2.100 ha</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: blog -->
<section class="blog section" id="blog" aria-labelledby="blog-title">
  <div class="container">
    <div class="section-head">
      <span class="label">Insights</span>
      <h2 id="blog-title">Agro inteligente em pauta</h2>
      <p>Análises, tendências e novidades do setor para você tomar decisões mais informadas.</p>
    </div>
    <div class="blog-grid reveal">
      <div class="blog-main">
        <div class="blog-thumb" aria-hidden="true">
          <div class="blog-thumb-bg"></div>
          <svg viewBox="0 0 64 64"><circle cx="32" cy="32" r="16"/><path d="M32 4v8m0 40v8M4 32h8m40 0h8M11.3 11.3l5.7 5.7m30 30 5.7 5.7M11.3 52.7l5.7-5.7m30-30 5.7-5.7"/></svg>
        </div>
        <div class="blog-body">
          <span class="blog-tag">Inteligência Artificial</span>
          <h3>Como a IA está prevendo safras com 3 meses de antecedência no Cerrado brasileiro</h3>
          <p>Novos modelos de aprendizado de máquina treinados com dados climáticos históricos e imagens de satélite estão mudando o planejamento agrícola em escala.</p>
          <span class="blog-meta">12 de maio, 2025 · 8 min leitura</span>
        </div>
      </div>
      <div class="blog-side">
        <div class="blog-mini">
          <div class="blog-mini-thumb" aria-hidden="true">
            <div class="mini-bg"></div>
            <svg viewBox="0 0 48 48"><path d="M24 6v12m0 12v12M6 24h12m12 0h12" stroke-linecap="round"/><circle cx="24" cy="24" r="6"/></svg>
          </div>
          <span class="blog-tag">Conectividade</span>
          <h3>LoRaWAN no campo: como funciona e por que é a melhor escolha para o agro</h3>
          <span class="blog-meta">8 de maio · 5 min</span>
        </div>
        <div class="blog-mini">
          <div class="blog-mini-thumb" aria-hidden="true">
            <div class="mini-bg" style="background: linear-gradient(135deg, #F2E4D4, #C48A55);"></div>
            <svg viewBox="0 0 48 48"><rect x="8" y="8" width="32" height="32" rx="4"/><path d="M16 24h16M24 16v16"/></svg>
          </div>
          <span class="blog-tag">Mercado</span>
          <h3>Agtech no Brasil: investimentos batem recorde e crescem 47% em 2024</h3>
          <span class="blog-meta">3 de maio · 4 min</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: contato -->
<section class="contato section" id="contato" aria-labelledby="contato-title">
  <div class="container">
    <div class="contato-inner">
      <div class="contato-info reveal">
        <span class="label">Contato</span>
        <h2 id="contato-title">Vamos cultivar o futuro juntos?</h2>
        <p>Fale com nossos especialistas. Entendemos o campo e a tecnologia — e ajudamos você a unir os dois.</p>

        <div class="contato-detail">
          <div class="contato-detail-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
          </div>
          <div class="contato-detail-text">
            <span>Cuiabá, MT — Brasil</span>
            <small>Av. do Cerrado, 4200 · Sala 310</small>
          </div>
        </div>

        <div class="contato-detail">
          <div class="contato-detail-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12a19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 3.6 1.2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 8.91A16 16 0 0 0 15 15.91l.77-.77a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          </div>
          <div class="contato-detail-text">
            <span>(65) 3200-4800</span>
            <small>Seg–Sex, 8h às 18h</small>
          </div>
        </div>

        <div class="contato-detail">
          <div class="contato-detail-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
          </div>
          <div class="contato-detail-text">
            <span>contato@agroverde.tech</span>
            <small>Resposta em até 24h</small>
          </div>
        </div>

        <div class="social-links" aria-label="Redes sociais">
          <a href="#" class="social-btn" aria-label="Instagram">
            <svg viewBox="0 0 24 24"><rect x="2" y="2" width="20" height="20" rx="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
          <a href="#" class="social-btn" aria-label="LinkedIn">
            <svg viewBox="0 0 24 24"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
          </a>
          <a href="#" class="social-btn" aria-label="YouTube">
            <svg viewBox="0 0 24 24"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.95-1.97C18.88 4 12 4 12 4s-6.88 0-8.59.46a2.78 2.78 0 0 0-1.95 1.96A29 29 0 0 0 1 12a29 29 0 0 0 .46 5.58 2.78 2.78 0 0 0 1.95 1.97C5.12 20 12 20 12 20s6.88 0 8.59-.46a2.78 2.78 0 0 0 1.95-1.97A29 29 0 0 0 23 12a29 29 0 0 0-.46-5.58z"/><polygon points="9.75 15.02 15.5 12 9.75 8.98 9.75 15.02" fill="currentColor"/></svg>
          </a>
        </div>
      </div>

      <div class="reveal reveal-delay-1">
        <form id="contact-form" novalidate aria-label="Formulário de contato">
          <div class="form-row">
            <div class="form-group">
              <label for="nome">Nome completo</label>
              <input type="text" id="nome" name="nome" placeholder="João da Silva" required autocomplete="name">
            </div>
            <div class="form-group">
              <label for="email">E-mail</label>
              <input type="email" id="email" name="email" placeholder="joao@fazenda.com.br" required autocomplete="email">
            </div>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label for="telefone">Telefone</label>
              <input type="tel" id="telefone" name="telefone" placeholder="(65) 99999-0000" autocomplete="tel">
            </div>
            <div class="form-group">
              <label for="estado">Estado</label>
              <select id="estado" name="estado" aria-label="Selecione seu estado">
                <option value="">Selecione...</option>
                <option>Mato Grosso</option>
                <option>Mato Grosso do Sul</option>
                <option>Goiás</option>
                <option>Minas Gerais</option>
                <option>Bahia</option>
                <option>Paraná</option>
                <option>São Paulo</option>
                <option>Rio Grande do Sul</option>
                <option>Outro</option>
              </select>
            </div>
          </div>
          <div class="form-group">
            <label for="interesse">Qual solução te interessa?</label>
            <select id="interesse" name="interesse">
              <option value="">Selecione...</option>
              <option>Monitoramento em Tempo Real</option>
              <option>IA Preditiva</option>
              <option>Conectividade Rural</option>
              <option>Gestão de Safras</option>
              <option>Solução Completa</option>
            </select>
          </div>
          <div class="form-group">
            <label for="mensagem">Mensagem</label>
            <textarea id="mensagem" name="mensagem" placeholder="Conte sobre sua fazenda, tamanho da área, culturas..." rows="4"></textarea>
          </div>
          <button type="submit" class="btn-primary" style="width:100%; justify-content:center; font-size:1rem; padding: 16px;">
            Enviar Mensagem
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
          </button>
          <p id="form-msg" role="status" aria-live="polite" style="margin-top:.75rem; font-size:.88rem; text-align:center; color: var(--verde-mid); min-height:1.2rem;"></p>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- SEÇÃO: footer -->
<footer role="contentinfo">
  <div class="container">
    <div class="footer-inner">
      <div class="footer-brand">
        <a href="#" class="nav-logo" aria-label="AgroVerde Tech">
          <div class="nav-logo-mark">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10S17.5 2 12 2zm0 0c0 5.5-4 9-4 9m4-9c0 5.5 4 9 4 9"/></svg>
          </div>
          <span class="nav-logo-text">AgroVerde Tech</span>
        </a>
        <p>Tecnologia de precisão para o agronegócio brasileiro. Do campo ao dado, do dado à colheita.</p>
      </div>
      <div class="footer-col">
        <h4>Soluções</h4>
        <ul>
          <li><a href="#solucoes">Monitoramento</a></li>
          <li><a href="#solucoes">IA Preditiva</a></li>
          <li><a href="#solucoes">Conectividade</a></li>
          <li><a href="#solucoes">Gestão de Safras</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Empresa</h4>
        <ul>
          <li><a href="#">Sobre nós</a></li>
          <li><a href="#cases">Cases</a></li>
          <li><a href="#blog">Blog</a></li>
          <li><a href="#">Carreiras</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Suporte</h4>
        <ul>
          <li><a href="#">Central de Ajuda</a></li>
          <li><a href="#">Documentação</a></li>
          <li><a href="#contato">Contato</a></li>
          <li><a href="#">Status</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2025 AgroVerde Tech. Todos os direitos reservados.</p>
      <div class="footer-certif" aria-label="Certificações">
        <span class="certif-badge">ISO 27001</span>
        <span class="certif-badge">LGPD Conformidade</span>
        <span class="certif-badge">SOC 2 Type II</span>
      </div>
    </div>
  </div>
</footer>

<script>
// SEÇÃO: scripts

// Nav scroll effect
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
  navbar.classList.toggle('scrolled', window.scrollY > 20);
}, { passive: true });

// Hamburger menu
const hamburger = document.getElementById('hamburger');
const navLinks = document.getElementById('nav-links');
hamburger.addEventListener('click', () => {
  const isOpen = navLinks.classList.toggle('open');
  hamburger.setAttribute('aria-expanded', isOpen);
});
navLinks.querySelectorAll('a').forEach(a => {
  a.addEventListener('click', () => {
    navLinks.classList.remove('open');
    hamburger.setAttribute('aria-expanded', 'false');
  });
});

// Intersection Observer — reveal animations
const revealEls = document.querySelectorAll('.reveal');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
revealEls.forEach(el => observer.observe(el));

// Animated counter for stats
function animateCounter(el, target, suffix) {
  let start = 0;
  const duration = 1800;
  const step = timestamp => {
    if (!start) start = timestamp;
    const progress = Math.min((timestamp - start) / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3);
    el.textContent = Math.floor(eased * target) + suffix;
    if (progress < 1) requestAnimationFrame(step);
  };
  requestAnimationFrame(step);
}

const diffNums = document.querySelectorAll('.diff-big');
const diffObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const counters = [
        { el: diffNums[0], target: 200, suffix: 'k' },
        { el: diffNums[1], target: 32, suffix: '%' },
        { el: diffNums[2], target: 1.2, suffix: 'k' },
        { el: diffNums[3], target: 98, suffix: '%' }
      ];
      counters.forEach(c => {
        c.el.textContent = '0';
        animateCounter(c.el, c.target, '<span>' + c.suffix + '</span>');
        c.el.innerHTML = '0';
        let start = null;
        const duration = 1800;
        const run = ts => {
          if (!start) start = ts;
          const p = Math.min((ts - start) / duration, 1);
          const e = 1 - Math.pow(1 - p, 3);
          const v = c.target <= 2 ? (e * c.target).toFixed(1) : Math.floor(e * c.target);
          c.el.innerHTML = v + '<span>' + c.suffix + '</span>';
          if (p < 1) requestAnimationFrame(run);
        };
        requestAnimationFrame(run);
      });
      diffObserver.disconnect();
    }
  });
}, { threshold: 0.4 });
if (diffNums.length) diffObserver.observe(diffNums[0].closest('section'));

// Contact form
const form = document.getElementById('contact-form');
const formMsg = document.getElementById('form-msg');
form.addEventListener('submit', e => {
  e.preventDefault();
  const nome = form.nome.value.trim();
  const email = form.email.value.trim();
  if (!nome || !email) {
    formMsg.style.color = '#A32D2D';
    formMsg.textContent = 'Por favor, preencha nome e e-mail.';
    return;
  }
  const btn = form.querySelector('button[type=submit]');
  btn.disabled = true;
  btn.textContent = 'Enviando...';
  setTimeout(() => {
    formMsg.style.color = 'var(--verde-mid)';
    formMsg.textContent = '✓ Mensagem enviada! Nossa equipe entrará em contato em breve.';
    form.reset();
    btn.disabled = false;
    btn.innerHTML = 'Mensagem Enviada ✓';
    setTimeout(() => {
      btn.innerHTML = 'Enviar Mensagem <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>';
    }, 3000);
  }, 1200);
});
</script>
</body>
</html># alura
