<style>
@import url('https://fonts.googleapis.com/css2?family=Alegreya:ital,wght@0,400;0,500;1,400&family=Cormorant+Garamond:ital,wght@0,500;0,700;1,500;1,600&family=IM+Fell+English:ital@0;1&family=Metamorphous&family=New+Rocker&family=Pirata+One&family=Share+Tech+Mono&family=Silkscreen:wght@400;700&display=swap');

:root {
--red-dark: #5a0a12;
--red-main: #8e1420;
--red-body: #c8423f;
--red-bright: #b8202c;
--f-title: "New Rocker", "Pirata One", cursive;
--f-pixel: "Silkscreen", monospace;
--f-text: "Share Tech Mono", "IBM3xalt2", monospace;
}

.astro-feature {
display: flex;
align-items: center;
margin: 56px 0 14px;
max-width: 100%;
}

/* ---------- IMAGE ---------- */
.astro-feature .astro-feature__art {
position: relative;
flex: 0 0 46%;
max-width: 46%;
margin: 0;
padding: 0;
border: 0 !important;
background: none !important;
box-shadow: none !important;
isolation: isolate;
}

.astro-feature__art::before {
content: "";
position: absolute;
inset: -10% 0 -10% -10%;
z-index: -1;
background: radial-gradient(circle at 45% 50%,
rgba(110, 12, 20, 0.5) 0%, rgba(50, 5, 10, 0.3) 40%, rgba(0, 0, 0, 0) 68%);
filter: blur(18px);
}

.astro-feature .astro-feature__art img {
display: block;
width: 100%;
height: auto;
margin: 0;
border: 0 !important;
border-radius: 0 !important;
box-shadow: none !important;
float: none !important;
background: transparent !important;
filter:
contrast(1.06) saturate(1.1)
drop-shadow(0 0 16px rgba(110, 12, 20, 0.55))
drop-shadow(0 10px 20px rgba(0, 0, 0, 0.8));

/* solid on the left, fully transparent before the text; soft top and bottom */
-webkit-mask-image:
linear-gradient(to right, #000 0%, #000 55%, transparent 100%),
linear-gradient(to bottom, transparent 0%, #000 10%, #000 90%, transparent 100%);
-webkit-mask-composite: source-in;
mask-image:
linear-gradient(to right, #000 0%, #000 55%, transparent 100%),
linear-gradient(to bottom, transparent 0%, #000 10%, #000 90%, transparent 100%);
mask-composite: intersect;
}

/* ---------- TEXT ---------- */
.astro-feature__text {
position: relative;
flex: 1 1 auto;
min-width: 0;
padding: 10px 0 10px 28px;
z-index: 1;
}

/* dark layer behind text so it never mixes with the art */
.astro-feature__text::before {
content: "";
position: absolute;
inset: 0 0 0 -12%;
z-index: -1;
background: linear-gradient(to right,
rgba(0, 0, 0, 0) 0%, rgba(0, 0, 0, 0.88) 22%, rgba(0, 0, 0, 0.88) 100%);
}

.astro-feature__kicker {
display: block;
margin-bottom: 10px;
color: var(--red-main);
font-family: var(--f-pixel);
font-size: 11px;
letter-spacing: 0.28em;
text-transform: uppercase;
}

.astro-feature .astro-feature__title {
margin: 0;
padding: 0;
border: 0;
color: var(--red-bright);
font-family: var(--f-title);
font-weight: normal;
font-style: normal;
font-size: clamp(40px, 5.4vw, 68px);
line-height: 1;
text-transform: none;
text-shadow: 0 2px 0 #3d050c, 0 0 22px rgba(150, 14, 24, 0.55);
}

.astro-feature__rule {
height: 1px;
margin: 18px 0 22px;
background: linear-gradient(90deg, var(--red-main), rgba(160, 20, 30, 0));
}

.astro-feature__text p {
margin: 0 0 16px;
color: var(--red-body);
font-family: var(--f-body);
font-style: normal;
font-size: 18px;
line-height: 1.8;
letter-spacing: 0.02em;
text-shadow: 0 1px 2px #000;
}

.astro-feature__text p:last-child { margin-bottom: 0; }

.astro-feature__text .astro-feature__lead {
font-weight: 600;
color: var(--lead);
font-size: 24px;
line-height: 1.5;
}

.astro-feature__text strong {
color: var(--copper);
font-family: var(--f-occult);
font-weight: normal;
border-bottom: 1px solid var(--red-dark);
}

.astro-feature__caption {
margin: 12px 0 22px;
color: var(--red-main);
font-family: var(--f-term);
font-size: 14px;
letter-spacing: 0.05em;
}

/* ---------- MOBILE ---------- */
@media (max-width: 800px) {
.astro-feature { flex-direction: column; margin-top: 36px; }
.astro-feature .astro-feature__art { flex: none; max-width: 380px; width: 86%; }
.astro-feature .astro-feature__art img {
-webkit-mask-image: linear-gradient(to bottom, #000 60%, transparent 100%);
mask-image: linear-gradient(to bottom, #000 60%, transparent 100%);
} .astro-feature__text { padding: 0; margin-top: -8%; }
.astro-feature__text::before { inset: -10% 0 0 0; background: linear-gradient(to bottom, rgba(0,0,0,0), rgba(0,0,0,0.88) 14%); }
}
.clippy-note {
display: flex;
flex-wrap: nowrap;
align-items: flex-end;
gap: 20px;
max-width: 900px;
margin: 36px 0;
}

/* Mascot stage: fixed width so it stays beside the bubble */
.clippy-note__stage {
position: relative;
flex: 0 0 170px;
width: 170px;
height: 170px;
display: flex;
align-items: flex-end;
justify-content: center;
}

.clippy-note__stage::before {
content: "";
position: absolute;
inset: 0;
border-radius: 50%;
background:
radial-gradient(
circle at 50% 38%,
rgba(90, 10, 16, 0.48) 0%,
rgba(48, 5, 10, 0.3) 48%,
rgba(0, 0, 0, 0) 72%
);
box-shadow:
inset 0 0 0 1px rgba(110, 12, 20, 0.3),
inset 0 0 22px rgba(0, 0, 0, 0.55);
}

.clippy-note__mascot {
position: relative;
width: 158px;
height: 158px;
object-fit: contain;
display: block;
margin: 0;

/* Slightly stronger inner rim: muted rose, not neon */
filter:
drop-shadow(0 2px 1px rgba(0, 0, 0, 0.72))
drop-shadow(0 0 1px rgba(200, 140, 100, 0.38))
drop-shadow(0 0 2px rgba(180, 100, 60, 0.16))
drop-shadow(0 0 10px rgba(110, 12, 20, 0.38));

animation: clippy-bob 5.5s ease-in-out infinite;
}

@keyframes clippy-bob {
0%,
100% {
transform: translateY(0);
filter:
drop-shadow(0 2px 1px rgba(0, 0, 0, 0.72))
drop-shadow(0 0 1px rgba(200, 140, 100, 0.34))
drop-shadow(0 0 2px rgba(180, 100, 60, 0.13))
drop-shadow(0 0 9px rgba(110, 12, 20, 0.34));
}

50% {
transform: translateY(-4px);
filter:
drop-shadow(0 3px 1px rgba(0, 0, 0, 0.72))
drop-shadow(0 0 1px rgba(200, 140, 100, 0.42))
drop-shadow(0 0 2px rgba(180, 100, 60, 0.18))
drop-shadow(0 0 12px rgba(110, 12, 20, 0.42));
}
}

/* Fancy but grounded retro bubble */
.clippy-note__bubble {
position: relative;
flex: 1 1 auto;
min-width: 0;
max-width: 800px;
margin: 0;
padding: 18px 22px 19px;

color: var(--red-body);
background:
linear-gradient(180deg, #140205 0%, #0b0001 55%, #070000 100%);
border: 1px solid #4a0a10;
border-radius: 2px;

font-family: "PxPlusRainbow100", "FixedSys", "IBM3xalt2", monospace;
box-shadow:
inset 0 0 0 1px rgba(110, 12, 20, 0.26),
inset 0 1px 0 rgba(255, 255, 255, 0.04),
inset 0 -12px 22px rgba(0, 0, 0, 0.35),
0 3px 14px rgba(0, 0, 0, 0.6);
}

/* Fine CRT texture */
.clippy-note__bubble::before {
content: "";
position: absolute;
inset: 0;
pointer-events: none;
background:
repeating-linear-gradient(
to bottom,
rgba(255, 255, 255, 0.018) 0 1px,
transparent 1px 3px
),
linear-gradient(
120deg,
rgba(255, 255, 255, 0.025) 0%,
transparent 28%,
transparent 72%,
rgba(110, 12, 20, 0.05) 100%
);
}

/* Restrained speech tail */
.clippy-note__bubble::after {
content: "";
position: absolute;
left: -9px;
bottom: 28px;
width: 0;
height: 0;
border-top: 7px solid transparent;
border-bottom: 7px solid transparent;
border-right: 9px solid #4a0a10;
}

.clippy-note__title {
display: block;
margin: 0 0 10px;
padding-bottom: 7px;
border-bottom: 1px solid rgba(110, 12, 20, 0.35);

color: var(--red-soft);
font-family: "FixedSys", "IBM3xalt2", monospace;
font-size: 12px;
line-height: 1;
letter-spacing: 0.2em;
text-transform: uppercase;
}

.clippy-note__text {
margin: 0;
color: var(--red-body);
font-family: "Cordata", "PxPlusRainbow100", monospace;
font-size: 16px;
line-height: 1.7;
}

.clippy-note__text strong,
.clippy-note__text b {
color: var(--ember);
font-family: "IBM3xalt2", "FixedSys", monospace;
font-weight: normal;
} /* Removes the global post-image frame */
.clippy-note .clippy-note__mascot {
border: 0 !important;
border-radius: 0 !important;
background: transparent !important;
box-shadow: none !important;
outline: none !important;

width: 158px;
height: 158px;
max-width: 158px;
max-height: 158px;
object-fit: contain;
display: block;
margin: 0;

/* Same grounded mascot effect as the video */
filter:
drop-shadow(0 2px 1px rgba(0, 0, 0, 0.72))
drop-shadow(0 0 1px rgba(200, 140, 100, 0.38))
drop-shadow(0 0 2px rgba(180, 100, 60, 0.16))
drop-shadow(0 0 10px rgba(110, 12, 20, 0.38));
}

/* Keeps the image beside the bubble */
.clippy-note .clippy-note__stage {
flex: 0 0 170px;
width: 170px;
height: 170px;
display: flex;
align-items: flex-end;
justify-content: center;
}

@media (max-width: 620px) {
.clippy-note {
align-items: flex-start;
gap: 12px;
}

.clippy-note__stage {
flex: 0 0 120px;
width: 120px;
height: 120px;
}

.clippy-note__mascot {
width: 112px;
height: 112px;
}

.clippy-note__bubble::after {
left: -7px;
bottom: 30px;
border-top-width: 5px;
border-bottom-width: 5px;
border-right-width: 7px;
}
}

@media (prefers-reduced-motion: reduce) {
.clippy-note__mascot {
animation: none;
}
}

/* =========================================
PHONE ASTROLOGY — LARGE, NO BUBBLE
========================================= */

.clippy-note--solo {
justify-content: center;
margin: 44px 0;
}

.clippy-note--solo .clippy-note__stage {
flex: 0 0 500px;
width: 500px;
height: 500px;
align-items: center;
justify-content: center;
}

.clippy-note--solo .clippy-note__mascot {
width: 500px;
height: 500px;
max-width: 500px;
max-height: 500px;
}

@media (max-width: 700px) {
.clippy-note--solo .clippy-note__stage {
flex: 0 0 280px;
width: 280px;
height: 280px;
}

.clippy-note--solo .clippy-note__mascot {
width: 250px;
height: 250px;
max-width: 250px;
max-height: 250px;
} }
/* Text beside the large phone astrology image */
.clippy-note--solo {
justify-content: flex-start;
max-width: 100%;
}

.clippy-note--solo .clippy-note__stage {
flex: 0 0 420px;
width: 420px;
height: 420px;
}

.clippy-note--solo .clippy-note__side-text {
flex: 1 1 auto;
min-width: 0;
max-width: none;
align-self: center;
padding: 0 8px 0 12px;
}

.clippy-note--solo .clippy-note__side-text p {
margin: 0;
max-width: none;
color: #8e1a22;
font-family: "IBM3xalt2", "Px437_IBM_Model3x_Alt2", monospace;
font-size: 17px;
line-height: 1.75;
}

.clippy-note--solo .clippy-note__side-text strong,
.clippy-note--solo .clippy-note__side-text b {
color: var(--ember);
font-family: "IBM3xalt2", "FixedSys", monospace;
font-weight: normal;
}

/* Mobile: stack vertically */
@media (max-width: 860px) {
.clippy-note--solo {
flex-wrap: wrap;
justify-content: center;
}

.clippy-note--solo .clippy-note__stage {
flex: 0 0 280px;
width: 280px;
height: 280px;
}

.clippy-note--solo .clippy-note__side-text {
flex: 1 1 100%;
max-width: 620px;
text-align: center;
} }

/* =========================================
POST COMPONENTS (headings, figures, lists, planets)
========================================= */
:root {
--red-soft: #9c2a32; --copper: #e0504a; --ember: #e0504a; --lead: #de4f4a; --smoke: #8a3a3e; --plum: #4a2c3c;
--f-body: "Alegreya", Georgia, serif;
--f-lead: "Cormorant Garamond", Georgia, serif;
--f-callout: "IM Fell English", Georgia, serif;
--f-occult: "Metamorphous", Georgia, serif;
--f-rune: "Pirata One", "New Rocker", cursive;
--f-term: "Share Tech Mono", monospace;
}

/* ---------- headings ---------- */
h2.astro-h2 {
display: block;
position: relative;
clear: both;
margin: 84px 0 30px;
padding: 0 0 16px;
border: 0;
color: var(--red-bright);
font-family: var(--f-title);
font-weight: normal;
font-style: normal;
font-size: clamp(38px, 5.6vw, 60px);
line-height: 1;
letter-spacing: 0.01em;
text-transform: none;
text-shadow: 0 3px 0 #3d050c, 0 0 28px rgba(150, 14, 24, 0.6);
}
h2.astro-h2::before {
content: "// SECTION";
display: block;
margin-bottom: 10px;
color: var(--red-dark);
font-family: var(--f-pixel);
font-size: 11px;
letter-spacing: 0.34em;
text-shadow: none;
}
h2.astro-h2::after {
content: "";
position: absolute;
left: 0;
right: 0;
bottom: 0;
height: 2px;
background: linear-gradient(90deg, var(--red-main), rgba(100, 12, 20, 0.5) 55%, rgba(100, 12, 20, 0));
box-shadow: 0 0 12px rgba(150, 14, 24, 0.45);
}

h3.astro-h3 {
display: flex;
align-items: center;
gap: 16px;
clear: both;
margin: 62px 0 24px;
padding: 0;
border: 0;
color: var(--red-bright);
font-family: var(--f-title);
font-weight: normal;
font-style: normal;
font-size: clamp(30px, 4.2vw, 44px);
line-height: 1;
letter-spacing: 0.02em;
text-transform: none;
text-shadow: 0 2px 0 #3d050c, 0 0 22px rgba(150, 14, 24, 0.55);
}
h3.astro-h3::before {
content: "\2726";
flex: 0 0 auto;
color: var(--red-main);
font-family: "Segoe UI Symbol", "DejaVu Sans", sans-serif;
font-size: 0.6em;
text-shadow: 0 0 12px rgba(150, 14, 24, 0.7);
}
h3.astro-h3::after {
content: "";
flex: 1 1 auto;
height: 1px;
background: linear-gradient(90deg, var(--red-dark), rgba(100, 12, 20, 0));
}

/* ---------- body text ---------- */
p.astro-p {
margin: 0 0 22px;
color: var(--red-body);
font-family: var(--f-body);
font-style: normal;
font-size: 18px;
line-height: 1.8;
letter-spacing: 0.015em;
text-shadow: 0 1px 2px #000;
}
p.astro-p strong, p.astro-p b {
color: var(--copper);
font-family: var(--f-occult);
font-weight: normal;
border-bottom: 1px solid var(--red-dark);
}
h2.astro-h2 + p.astro-p, h3.astro-h3 + p.astro-p {
font-weight: 600;
color: var(--lead);
font-size: 23px;
}

/* ---------- figures ---------- */
.astro-fig {
position: relative;
width: min(100%, 540px);
margin: 36px auto;
padding: 0;
border: 0;
background: none;
isolation: isolate;
}
.astro-fig::before {
content: "";
position: absolute;
inset: -6%;
z-index: -1;
background: radial-gradient(circle, rgba(90, 10, 16, 0.4) 0%, rgba(0, 0, 0, 0) 66%);
filter: blur(18px);
}
.astro-fig img {
display: block;
width: 100%;
height: auto;
max-height: 480px;
object-fit: contain;
margin: 0;
float: none !important;
border: 0 !important;
border-radius: 0 !important;
box-shadow: none !important;
background: transparent !important;
filter: contrast(1.05) saturate(1.05) drop-shadow(0 8px 18px rgba(0, 0, 0, 0.8));
-webkit-mask-image: radial-gradient(ellipse 74% 74% at 50% 50%, #000 62%, transparent 100%);
mask-image: radial-gradient(ellipse 74% 74% at 50% 50%, #000 62%, transparent 100%);
}
.astro-fig figcaption {
margin-top: 8px;
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 10px;
letter-spacing: 0.22em;
text-align: center;
text-transform: uppercase;
}
.astro-fig figcaption::before { content: "> "; color: var(--red-dark); }

.astro-fig--wide { width: min(100%, 620px); }
.astro-fig--right { margin-left: auto; margin-right: 0; }
.astro-fig--left { margin-left: 0; margin-right: auto; }

.astro-trio {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 18px;
margin: 36px 0;
}
.astro-trio .astro-fig { width: 100%; margin: 0; }
.astro-trio .astro-fig img { aspect-ratio: 1 / 1; max-height: none; }

/* ---------- axes ---------- */
.astro-axes {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 18px 26px;
margin: 26px 0 30px;
padding: 0;
list-style: none;
}
.astro-axes li {
display: flex;
flex-direction: column;
gap: 3px;
margin: 0;
padding: 2px 0 2px 16px;
border-left: 2px solid var(--red-dark);
list-style: none;
}
.astro-axes__code {
color: var(--copper);
font-family: var(--f-pixel);
font-size: 22px;
letter-spacing: 0.1em;
text-shadow: 0 0 12px rgba(150, 14, 24, 0.5);
}
.astro-axes__name {
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 10px;
letter-spacing: 0.22em;
text-transform: uppercase;
}
.astro-axes__text {
margin-top: 4px;
color: var(--red-body);
font-family: var(--f-body);
font-size: 17px;
line-height: 1.7;
}

/* ---------- 12 houses ---------- */
.astro-houses {
clear: both;
margin: 28px 0 34px;
padding: 0;
list-style: none;
}
.astro-houses li {
display: grid;
grid-template-columns: 56px 1fr;
gap: 16px;
margin: 0;
padding: 18px 0;
border-top: 1px solid rgba(100, 12, 20, 0.4);
list-style: none;
}
.astro-houses li:last-child { border-bottom: 1px solid rgba(100, 12, 20, 0.4); }
.astro-houses__num {
color: var(--red-main);
font-family: var(--f-pixel);
font-size: 26px;
line-height: 1;
text-shadow: 0 0 14px rgba(150, 14, 24, 0.45);
}
.astro-houses .astro-houses__name {
margin: 0 0 6px;
padding: 0;
border: 0;
color: var(--red-bright);
font-family: "Pirata One", "New Rocker", cursive;
font-weight: normal;
font-size: 25px;
line-height: 1.1;
letter-spacing: 0.02em;
}
.astro-houses p {
margin: 0 0 6px;
color: var(--red-body);
font-family: var(--f-body);
font-size: 17px;
line-height: 1.75;
}
.astro-houses p.astro-q { margin: 8px 0 0; color: var(--red-soft); font-size: 16.5px; }
.astro-houses p.astro-q::before { content: "> "; color: var(--red-dark); }

/* ---------- warnings ---------- */
.astro-warn {
clear: both;
margin: 26px 0;
padding: 16px 20px;
border-left: 3px solid var(--red-main);
background: linear-gradient(90deg, rgba(70, 8, 14, 0.3), rgba(0, 0, 0, 0));
}
.astro-warn__tag {
display: block;
margin-bottom: 8px;
color: var(--copper);
font-family: var(--f-pixel);
font-size: 13px;
letter-spacing: 0.24em;
text-shadow: 0 0 12px rgba(150, 14, 24, 0.5);
}
.astro-warn p {
margin: 0;
color: var(--red-body);
font-family: var(--f-callout);
font-size: 18px;
line-height: 1.75;
}

/* ---------- divider ---------- */
.astro-divider {
display: flex;
align-items: center;
gap: 14px;
margin: 38px 0 20px;
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 12px;
letter-spacing: 0.28em;
}
.astro-divider::before, .astro-divider::after {
content: "";
flex: 1 1 auto;
height: 1px;
background: linear-gradient(90deg, rgba(100, 12, 20, 0), var(--red-dark));
}
.astro-divider::after { background: linear-gradient(90deg, var(--red-dark), rgba(100, 12, 20, 0)); }

/* ---------- planet collage ---------- */
.astro-collage {
position: relative;
clear: both;
margin: 34px 0 40px;
padding: 26px 0 14px;
overflow: hidden;
background:
radial-gradient(ellipse at 50% 50%, rgba(70, 8, 14, 0.42) 0%, rgba(30, 2, 6, 0.6) 45%, #000 80%);
border-top: 1px solid rgba(100, 12, 20, 0.5);
border-bottom: 1px solid rgba(100, 12, 20, 0.5);
}
/* tiny stars */
.astro-collage::before {
content: "";
position: absolute;
inset: 0;
pointer-events: none;
background-image:
radial-gradient(1px 1px at 8% 22%, rgba(170, 30, 36, 0.8), transparent),
radial-gradient(1px 1px at 22% 78%, rgba(170, 30, 36, 0.6), transparent),
radial-gradient(1px 1px at 41% 14%, rgba(170, 30, 36, 0.7), transparent),
radial-gradient(1px 1px at 63% 84%, rgba(170, 30, 36, 0.7), transparent),
radial-gradient(1px 1px at 78% 18%, rgba(170, 30, 36, 0.8), transparent),
radial-gradient(1px 1px at 92% 70%, rgba(170, 30, 36, 0.6), transparent);
}
/* orbit line */
.astro-collage::after {
content: "";
position: absolute;
left: 4%;
right: 4%;
top: 50%;
height: 56%;
transform: translateY(-58%);
border: 1px solid rgba(100, 12, 20, 0.38);
border-radius: 50%;
pointer-events: none;
}
.astro-collage__row {
position: relative;
z-index: 1;
display: flex;
align-items: center;
justify-content: center;
}
.astro-collage__item {
flex: 0 0 auto;
margin: 0;
text-align: center;
}
.astro-collage__item img {
display: block;
width: 100%;
aspect-ratio: 1 / 1;
object-fit: contain;
height: auto;
margin: 0;
float: none !important;
border: 0 !important;
border-radius: 0 !important;
box-shadow: none !important;
background: transparent !important;
mix-blend-mode: screen;
filter: drop-shadow(0 0 14px rgba(110, 12, 20, 0.5));
-webkit-mask-image: radial-gradient(circle at 50% 50%, #000 58%, transparent 100%);
mask-image: radial-gradient(circle at 50% 50%, #000 58%, transparent 100%);
}
.astro-collage__item figcaption {
margin-top: 2px;
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 9px;
letter-spacing: 0.2em;
text-transform: uppercase;
}
.astro-collage__item--s1 { width: 10.5%; }
.astro-collage__item--s2 { width: 13%; }
.astro-collage__item--s3 { width: 15.5%; }
.astro-collage__item--s4 { width: 20%; }
.astro-collage__item--s1 img { transform: translateY(-14px); }
.astro-collage__item--s3 img { transform: translateY(10px); }

/* ---------- planet cards ---------- */
.astro-planet {
display: grid;
grid-template-columns: 84px 1fr;
gap: 20px;
align-items: start;
margin: 0;
padding: 20px 0;
border-top: 1px solid rgba(100, 12, 20, 0.35);
}
.astro-planet__icon {
position: relative;
width: 84px;
height: 84px;
display: flex;
align-items: center;
justify-content: center;
overflow: hidden;
background: #000;
border-radius: 50%;
box-shadow:
0 0 0 1px rgba(160, 20, 30, 0.55),
0 0 0 4px #000,
0 0 0 5px rgba(100, 12, 20, 0.35),
0 0 18px rgba(110, 12, 20, 0.45);
}
.astro-planet__icon img {
display: block;
width: 100%;
height: 100%;
margin: 0;
object-fit: cover;
float: none !important;
border: 0 !important;
border-radius: 50% !important;
box-shadow: none !important;
background: #000 !important;
}
.astro-planet__glyph {
color: var(--red-bright);
font-family: "Segoe UI Symbol", "DejaVu Sans", sans-serif;
font-size: 38px;
line-height: 1;
text-shadow: 0 0 14px rgba(150, 14, 24, 0.6);
}
.astro-planet__tag {
display: block;
margin-bottom: 4px;
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 10px;
letter-spacing: 0.24em;
text-transform: uppercase;
}
.astro-planet .astro-planet__name {
margin: 0 0 8px;
padding: 0;
border: 0;
color: var(--red-bright);
font-family: "Pirata One", "New Rocker", cursive;
font-weight: normal;
font-size: 30px;
line-height: 1;
letter-spacing: 0.03em;
text-shadow: 0 0 14px rgba(150, 14, 24, 0.4);
}
.astro-planet__body p {
margin: 0 0 8px;
color: var(--red-body);
font-family: var(--f-body);
font-size: 17px;
line-height: 1.75;
}
.astro-planet__body p:last-child { margin-bottom: 0; }

/* ---------- responsive ---------- */
@media (max-width: 700px) {
.astro-fig, .astro-fig--wide { width: 100%; }
.astro-trio { grid-template-columns: 1fr; }
.astro-axes { grid-template-columns: 1fr; }
.astro-houses li { grid-template-columns: 40px 1fr; gap: 12px; }
.astro-houses__num { font-size: 20px; }
.astro-planet { grid-template-columns: 64px 1fr; gap: 14px; }
.astro-planet__icon { width: 64px; height: 64px; }
.astro-planet__glyph { font-size: 28px; }
.astro-collage__item figcaption { display: none; }
.astro-collage__item--s1 img, .astro-collage__item--s3 img { transform: none; }
}

/* =========================================
v3 — ORGANISATION COMPONENTS
========================================= */
.astro-split {
display: grid;
grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr);
align-items: center;
gap: 32px;
margin: 40px 0;
}
.astro-split--rev { grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr); }
.astro-split--rev .astro-fig { order: 2; }
.astro-split .astro-fig { width: 100%; margin: 0; }
.astro-split__text p.astro-p:last-child { margin-bottom: 0; }

.astro-key {
position: relative;
clear: both;
margin: 34px 0;
padding: 22px 26px 22px 28px;
border-left: 3px solid var(--red-main);
background: linear-gradient(90deg, rgba(70, 8, 14, 0.4), rgba(0, 0, 0, 0) 85%);
}
.astro-key__tag {
display: block;
margin-bottom: 10px;
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 11px;
letter-spacing: 0.3em;
}
.astro-key p {
margin: 0;
color: var(--lead);
font-family: var(--f-callout);
font-size: 20px;
line-height: 1.75;
}

.astro-trio__item { display: block; text-decoration: none; border: 0 !important; transition: transform 0.25s ease, filter 0.25s ease; }
.astro-trio__item:hover { transform: translateY(-3px); filter: brightness(1.15); }
.astro-trio__item figcaption { color: var(--red-bright); font-size: 12px; }
.astro-trio__item figcaption span {
display: block;
margin-top: 4px;
color: var(--red-soft);
font-size: 9px;
letter-spacing: 0.18em;
}

.astro-examples {
display: grid;
grid-template-columns: repeat(3, minmax(0, 1fr));
gap: 16px;
margin: 28px 0;
}
.astro-example {
padding: 16px 16px 18px;
border-top: 2px solid var(--red-main);
background: linear-gradient(180deg, rgba(70, 8, 14, 0.35), rgba(0, 0, 0, 0) 90%);
}
.astro-example__tag {
display: block;
margin-bottom: 10px;
color: var(--red-soft);
font-family: var(--f-pixel);
font-size: 10px;
letter-spacing: 0.16em;
line-height: 1.5;
}
.astro-example p {
margin: 0;
color: var(--red-body);
font-family: var(--f-callout);
font-size: 17px;
line-height: 1.7;
}

.astro-notes {
clear: both;
margin: 30px 0 38px;
padding: 0;
list-style: none;
counter-reset: none;
}
.astro-notes li {
display: grid;
grid-template-columns: 56px 1fr;
gap: 16px;
margin: 0;
padding: 22px 0;
border-top: 1px solid rgba(100, 12, 20, 0.7);
list-style: none;
}
.astro-notes li:last-child { border-bottom: 1px solid rgba(100, 12, 20, 0.7); }
.astro-notes__num {
color: var(--red-main);
font-family: var(--f-pixel);
font-size: 26px;
line-height: 1;
}
.astro-notes .astro-notes__title {
margin: 0 0 8px;
padding: 0;
border: 0;
color: var(--red-bright);
font-family: "Pirata One", "New Rocker", cursive;
font-weight: normal;
font-size: 27px;
line-height: 1.1;
}
.astro-notes p {
margin: 0;
color: var(--red-body);
font-family: var(--f-body);
font-size: 17px;
line-height: 1.8;
}

@media (max-width: 760px) {
.astro-split, .astro-split--rev { grid-template-columns: 1fr; gap: 18px; }
.astro-split--rev .astro-fig { order: 0; }
.astro-examples { grid-template-columns: 1fr; }
.astro-notes li { grid-template-columns: 40px 1fr; gap: 12px; }
.astro-notes__num { font-size: 20px; }
}

/* =========================================
MUTED OCCULT PALETTE OVERRIDES (incl. clippy)
========================================= */
.clippy-note__bubble {
color: var(--red-body);
border-color: #4a0d10;
background: linear-gradient(180deg, #100305 0%, #080102 55%, #050000 100%);
}
.clippy-note__title { color: var(--red-soft); border-bottom-color: rgba(100, 12, 20, 0.6); }
.clippy-note__text { color: var(--red-body); }
.clippy-note__text strong, .clippy-note__text b { color: var(--copper); }
.clippy-note__bubble::after { border-right-color: #4a0d10; }
.clippy-note--solo .clippy-note__side-text p { color: #b02a30; }
.clippy-note--solo .clippy-note__side-text strong,
.clippy-note--solo .clippy-note__side-text b { color: var(--copper); }

/* =========================================
v4 — MYSTIC TOUCHES
========================================= */
h2.astro-h2 + p.astro-p::first-letter,
h3.astro-h3 + p.astro-p::first-letter {
float: left;
margin: 6px 12px 0 0;
color: var(--ember);
font-family: var(--f-rune);
font-weight: normal;
font-size: 3.7em;
line-height: 0.82;
text-shadow: 0 0 16px rgba(170, 30, 36, 0.55), 0 2px 0 #2a0502;
}

h2.astro-h2::before { content: "\2020 CHAPTER \2020"; color: var(--red-soft); }
h2.astro-h2 { text-shadow: 0 3px 0 #1c0302, 0 0 26px rgba(150, 14, 24, 0.6); }

/* terminal-style corner brackets around illustrations */
.astro-fig::after {
content: "";
position: absolute;
inset: 0 0 26px 0;
pointer-events: none;
--b: rgba(160, 20, 30, 0.75);
background:
linear-gradient(var(--b), var(--b)) top left / 18px 1px no-repeat,
linear-gradient(var(--b), var(--b)) top left / 1px 18px no-repeat,
linear-gradient(var(--b), var(--b)) top right / 18px 1px no-repeat,
linear-gradient(var(--b), var(--b)) top right / 1px 18px no-repeat,
linear-gradient(var(--b), var(--b)) bottom left / 18px 1px no-repeat,
linear-gradient(var(--b), var(--b)) bottom left / 1px 18px no-repeat,
linear-gradient(var(--b), var(--b)) bottom right / 18px 1px no-repeat,
linear-gradient(var(--b), var(--b)) bottom right / 1px 18px no-repeat;
}
.astro-fig figcaption { font-family: var(--f-pixel); color: var(--red-soft); }

.astro-houses .astro-houses__name,
.astro-notes .astro-notes__title,
.astro-planet .astro-planet__name { font-family: var(--f-rune); color: var(--red-bright); text-shadow: 0 0 14px rgba(150, 14, 24, 0.5); }
.astro-houses__num, .astro-notes__num { color: var(--red-dark); text-shadow: 0 0 10px rgba(150, 14, 24, 0.6); -webkit-text-stroke: 1px var(--red-main); }
.astro-axes__code { font-family: var(--f-rune); font-size: 30px; letter-spacing: 0.06em; }
.astro-axes__name, .astro-planet__tag, .astro-key__tag, .astro-warn__tag, .astro-example__tag { color: var(--red-soft); }
.astro-warn__tag { color: var(--ember); }
.astro-key p::first-line { color: var(--lead); }
.astro-example__tag { font-family: var(--f-term); letter-spacing: 0.12em; }

/* clippy bubble typography in the same family system */
.clippy-note__title { font-family: var(--f-pixel); color: var(--red-soft); letter-spacing: 0.22em; font-size: 11px; }
.clippy-note__text { font-family: var(--f-body); font-size: 17px; line-height: 1.7; color: var(--red-body); }
.clippy-note__text strong, .clippy-note__text b { font-family: var(--f-occult); color: var(--ember); }
.clippy-note--solo .clippy-note__side-text p { font-family: var(--f-body); font-size: 18px; line-height: 1.8; color: var(--red-body); }
.clippy-note--solo .clippy-note__side-text strong, .clippy-note--solo .clippy-note__side-text b { font-family: var(--f-occult); color: var(--ember); }

@media (max-width: 760px) {
h2.astro-h2 + p.astro-p, h3.astro-h3 + p.astro-p { font-size: 20px; }
}

/* =========================================
v5 — BLACK + BLOOD RED, RETRO PC + GOTHIC
========================================= */
:root {
--f-pc: "IBM3xalt2", "Px437_IBM_Model3x_Alt2", "Share Tech Mono", monospace;
--f-body: var(--f-pc);
--f-lead: var(--f-pc);
--f-callout: var(--f-pc);
}

/* all reading text = retro PC font */
p.astro-p,
.astro-feature__text p,
.astro-houses p,
.astro-planet__body p,
.astro-axes__text,
.astro-notes p,
.astro-example p,
.astro-warn p {
font-family: var(--f-pc);
font-size: 16px;
line-height: 1.85;
letter-spacing: 0.01em;
font-weight: normal;
}
h2.astro-h2 + p.astro-p, h3.astro-h3 + p.astro-p,
.astro-feature__text .astro-feature__lead {
font-family: var(--f-pc);
font-weight: normal;
font-size: 18px;
line-height: 1.8;
color: var(--lead);
}
p.astro-p strong, p.astro-p b,
.astro-feature__text strong {
font-family: var(--f-pc);
color: var(--ember);
border-bottom: 1px solid var(--red-dark);
}
.astro-houses p.astro-q { font-family: var(--f-pc); font-size: 15px; color: var(--red-soft); }
.astro-key p { font-family: "IM Fell English", Georgia, serif; font-size: 21px; line-height: 1.7; color: var(--lead); }

/* AC / IC / DC / MC showcase: back to retro PC */
.astro-axes__code { font-family: var(--f-pixel); font-size: 24px; letter-spacing: 0.1em; color: var(--ember); text-shadow: 0 0 12px rgba(170, 30, 36, 0.5); }
.astro-axes__name { font-family: var(--f-pixel); font-size: 10px; letter-spacing: 0.22em; color: var(--red-soft); }
.astro-axes li { border-left: 2px solid var(--red-main); }

/* clippy: back to your original fonts */
.clippy-note__title { font-family: "FixedSys", "IBM3xalt2", monospace; font-size: 12px; letter-spacing: 0.2em; color: var(--red-soft); }
.clippy-note__text { font-family: "Cordata", "PxPlusRainbow100", monospace; font-size: 16px; line-height: 1.7; color: var(--red-body); }
.clippy-note__text strong, .clippy-note__text b { font-family: "IBM3xalt2", "FixedSys", monospace; color: var(--ember); }
.clippy-note--solo .clippy-note__side-text p { font-family: "IBM3xalt2", "Px437_IBM_Model3x_Alt2", monospace; font-size: 17px; line-height: 1.75; color: var(--red-body); }
.clippy-note--solo .clippy-note__side-text strong, .clippy-note--solo .clippy-note__side-text b { font-family: "IBM3xalt2", "FixedSys", monospace; color: var(--ember); }

/* drop caps: gothic, blood red */
h2.astro-h2 + p.astro-p::first-letter, h3.astro-h3 + p.astro-p::first-letter {
color: var(--red-bright); text-shadow: 0 0 16px rgba(170, 30, 36, 0.6), 0 2px 0 #1c0204;
}

/* terminal-window callouts */
.astro-key, .astro-warn, .astro-example {
padding: 0;
border: 1px solid var(--red-dark);
border-left: 1px solid var(--red-dark);
background: linear-gradient(180deg, rgba(40, 4, 9, 0.75), rgba(8, 0, 1, 0.9));
box-shadow: 0 0 18px rgba(90, 10, 16, 0.35), inset 0 0 22px rgba(0, 0, 0, 0.6);
}
.astro-key__tag, .astro-warn__tag, .astro-example__tag {
display: block;
margin: 0;
padding: 6px 12px;
background: linear-gradient(90deg, #6a0f18, #2a0409 85%);
color: var(--ember);
font-family: var(--f-pixel);
font-size: 11px;
letter-spacing: 0.2em;
text-shadow: none;
}
.astro-key__tag::before, .astro-warn__tag::before, .astro-example__tag::before { content: "[ "; color: var(--red-soft); }
.astro-key__tag::after, .astro-warn__tag::after, .astro-example__tag::after { content: " ]"; color: var(--red-soft); }
.astro-key p, .astro-warn p, .astro-example p { margin: 0; padding: 16px 20px 18px; }
.astro-example__tag { font-size: 10px; letter-spacing: 0.12em; }
.astro-example { border-top: 1px solid var(--red-dark); }

/* index */
.astro-toc {
display: flex;
flex-wrap: wrap;
align-items: center;
gap: 8px 22px;
clear: both;
margin: 26px 0 8px;
padding: 12px 16px;
border-top: 1px solid var(--red-dark);
border-bottom: 1px solid var(--red-dark);
}
.astro-toc__tag { color: var(--red-soft); font-family: var(--f-pixel); font-size: 11px; letter-spacing: 0.24em; }
.astro-toc a {
color: var(--red-body);
font-family: var(--f-pc);
font-size: 15px;
text-decoration: none;
border: 0 !important;
}
.astro-toc a b { color: var(--red-main); font-weight: normal; margin-right: 6px; font-family: var(--f-pixel); font-size: 11px; }
.astro-toc a:hover { color: var(--ember); }

.astro-quad {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4px;
  padding: 8px;
  background: radial-gradient(ellipse at 50% 50%, rgba(70, 8, 14, 0.45) 0%, #000 85%);
  border: 1px solid rgba(100, 12, 20, 0.6);
  box-shadow: 0 0 22px rgba(90, 10, 16, 0.35), inset 0 0 18px rgba(0, 0, 0, 0.7);
}
.astro-split--rev .astro-quad { order: 2; }

.astro-quad .astro-fig,
.astro-split--rev .astro-quad .astro-fig {
  order: 0;
  width: 100%;
  margin: 0;
}
.astro-quad .astro-fig::before,
.astro-quad .astro-fig::after { display: none; }

.astro-quad .astro-fig img {
  aspect-ratio: 1 / 1;
  max-height: none;
  object-fit: contain;
  mix-blend-mode: screen;
  -webkit-mask-image: radial-gradient(circle at 50% 50%, #000 60%, transparent 100%);
  mask-image: radial-gradient(circle at 50% 50%, #000 60%, transparent 100%);
}
.astro-quad .astro-fig figcaption {
  margin-top: 0;
  padding-bottom: 4px;
}

@media (max-width: 760px) {
  .astro-split--rev .astro-quad { order: 0; }
}
.astro-elem { padding: 6px 0; }

.astro-elem__kicker {
  display: block;
  margin-bottom: 10px;
  color: var(--red-soft);
  font-family: var(--f-pixel);
  font-size: 11px;
  letter-spacing: 0.3em;
}

.astro-elem .astro-elem__title {
  margin: 0;
  color: var(--red-bright);
  font-family: var(--f-title);
  font-size: clamp(40px, 5vw, 62px);
  line-height: 1;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  text-shadow: 0 3px 0 #1c0204, 0 0 24px rgba(150, 14, 24, 0.55);
}

.astro-elem__rule {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 14px 0 18px;
  color: var(--red-main);
  font-size: 14px;
}
.astro-elem__rule::before,
.astro-elem__rule::after {
  content: "";
  flex: 1 1 auto;
  height: 1px;
  background: linear-gradient(90deg, rgba(100, 12, 20, 0), var(--red-main));
}
.astro-elem__rule::after {
  background: linear-gradient(90deg, var(--red-main), rgba(100, 12, 20, 0));
}

.astro-elem .astro-elem__lead {
  margin: 0 0 20px;
  color: var(--lead);
  font-family: "IM Fell English", Georgia, serif;
  font-size: 21px;
  line-height: 1.6;
  letter-spacing: 0.01em;
  text-shadow: 0 1px 2px #000;
}

.astro-elem__list {
  margin: 0;
  padding: 0;
  list-style: none;
}
.astro-elem__list li {
  display: grid;
  grid-template-columns: 34px 92px 1fr;
  align-items: baseline;
  gap: 8px;
  margin: 0;
  padding: 11px 0;
  border-top: 1px dashed rgba(100, 12, 20, 0.7);
  list-style: none;
}
.astro-elem__list li:last-child { border-bottom: 1px dashed rgba(100, 12, 20, 0.7); }

.astro-elem__num {
  color: var(--red-soft);
  font-family: var(--f-pixel);
  font-size: 11px;
  letter-spacing: 0.1em;
}
.astro-elem__name {
  position: relative;
  padding-left: 16px;
  color: var(--red-bright);
  font-family: "Pirata One", "New Rocker", cursive;
  font-size: 25px;
  line-height: 1;
  letter-spacing: 0.03em;
}
.astro-elem__name::before {
  content: "";
  position: absolute;
  left: 0;
  top: 50%;
  width: 8px;
  height: 8px;
  transform: translateY(-50%);
  background: var(--dot, #8e1420);
  box-shadow: 0 0 8px var(--dot, #8e1420);
}
.astro-elem__list li:nth-child(1) .astro-elem__name { --dot: #2f6aa8; }
.astro-elem__list li:nth-child(2) .astro-elem__name { --dot: #d2561a; }
.astro-elem__list li:nth-child(3) .astro-elem__name { --dot: #7a8a2e; }
.astro-elem__list li:nth-child(4) .astro-elem__name { --dot: #8a8aa8; }

.astro-elem__signs {
  color: var(--red-body);
  font-family: "IBM3xalt2", "Px437_IBM_Model3x_Alt2", "Share Tech Mono", monospace;
  font-size: 14.5px;
  letter-spacing: 0.03em;
}

@media (max-width: 760px) {
  .astro-elem__list li { grid-template-columns: 28px 84px 1fr; }
  .astro-elem__signs { font-size: 13.5px; }
}
</style>

<p class="astro-p">As a beginner it is easy to get lost in the amount of information, systems and stigma surrounding the wide topic of astrology. In this post we'll take a look on all basic concepts of astrology, which will help you embark on your own journey with it ! It is a very humble bite, compared to how much astrology offers. I hope You're in for a ride, because astrology is much more than just categorizing people into 12 zodiac signs.</p>

<div class="clippy-note">
<div class="clippy-note__stage">
<video
class="clippy-note__mascot"
src="/Animations/plushie_wave_alpha.webm"
autoplay
muted
loop
playsinline
></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">Did You Know?</span>
<p class="clippy-note__text">
<strong>Astrology</strong> used to be considered as a legitimate scientific discipline for a large chunk of human history. It has helped develop many scientific disciplines and It's STILL a part of many cultures and their customs around the world !
</p>
</div>
</div>

<div class="clippy-note clippy-note--solo">
<div class="clippy-note__stage">
<img
class="clippy-note__mascot"
src="/Images/custom/phone astrology.webp"
alt=""
>
</div>
<div class="clippy-note__side-text">
<p>
It is vital for any beginner to distinguish between <strong>mainstream</strong> astrology and real astrological systems and tools. Modern, mainstream astrology is a very limited version of what this craft is all about. It's easy to stumble online on silly posts judging and preassuming the character of zodiac signs, often putting some people in a negative light. This trend has definitely not came from real astrological understanding, and soon you will understand why. If You or people around you have gotten the impression that astrology is unreasonable, untrustworthy and silly - it's because it is ! The mainstream one at least...
</p>
</div>
</div>

<p class="astro-p">Given such innacurate representation of astrology in modern media, it's easy to doubt its reliability or even undermine the belief in it. That is not only because of the harsh stereotypes mainstream astrology represents and pushes onto people, but also because - just as all spiritual tools nowdays - it is viewed as a divination and fortune-telling medium, rather than genuine analytical and interprative tool, that it is !
That said, before we even begin deepening our understanding, I would like you to redefine how you plan on using astrogy in your practice. Astrology is an interprative tool, which means that its outcome is an estimate, rather than a set in stone characteristics or event.
The accuracy of "predictions" depends on how detailed our analysis and data is. Which makes astrology a data and analysis centered tool, rather than something inherently magical or imaginative.
Since it's a interpretion based tool, we need to think about it in terms of "potentials". Wether we interprate an event, life or personality using astrology - we are estimating a potential, a <strong>spectrum</strong>.</p>

<p class="astro-p">To help You illustrate what Im trying to convey, let's imagine a color, like black. Is black an inherently wrong or right color? It's obviously not inherintely wrong or right. It's a color with it's own meaning, properties and usage.
Due to its nature, we often see it in darker contexts, it's not inheritely a "happy" color. At the same time, in other contexts, is it also not considered elegant, mysterious or even protective and cleansing ?

Let's take on a symbol this time. What about a heart ? It symbolises love. Can love be inherently wrong or right ? No, it cannot. Can love be both joyous or painful ? Yes, it can. See, it's exactly like a spectrum. Everything in astrology is a symbol, an archetype - to be interprated. But its spectrum, flavor and application will vary based on many circumstances.

That's why mainstream astrology will never represent real astrological craft. It's too shallow and stygmitized, and doesn't reflect reality of how astrology is interprated. We cannot say one zodiac sign is right or wrong, thus neither can it be better or worse.</p>

<section class="astro-feature">
<figure class="astro-feature__art">
<img src="/Images/posts-img/void4-6.webp" alt="Alt text" loading="lazy">
</figure>
<div class="astro-feature__text">
<span class="astro-feature__kicker">// ...</span>
<h2 class="astro-feature__title">Structure of Astrology</h2>
<div class="astro-feature__rule"></div>
<p class="astro-feature__lead">Right now I would like to explain the most fascinating part of astrology: its structure and interpretation. It turns mainstream astrology on its head, and shows just how far apart those two worlds are.</p>
<p>Mainstream astrology focuses on 12 zodiac signs: Aries, Taurus, Gemini, Cancer, Leo, Virgo, Libra, Scorpio, Sagittarius, Capricorn, Aquarius and Pisces. Every person is handed just one, depending on their time of birth.</p>
<p>The most shocking part of learning real astrology is discovering that <strong>everyone has all 12 zodiac signs.</strong> No one is defined by a single sign. We possess them all.</p>
</div>
</section>
<p class="astro-feature__caption">> Here is an example of a basic astrological birth chart:</p>

<div class="clippy-note">
<div class="clippy-note__stage">
<video
class="clippy-note__mascot"
src="/Animations/plushie_wave_alpha.webm"
autoplay
muted
loop
playsinline
></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">As You can see,</span>
<p class="clippy-note__text">
it is much more complicated than media likes to show. But don't worry ! After reading this article, you will understand the structure of this chart.
</p>
</div>
</div>

<div class="astro-key">
<span class="astro-key__tag">THE KEY IDEA</span>
<p>As a beginner, what really interests us, is understanding that every person has a chart made of 3 elements: 12 houses, 12 zodiacs and planets/sky elements. The only thing that differs from person to person is the placement of zodiac and planets on the wheel. Meaning: every person has a box, with the same ingridients and same quantity. The only thing that matters is how those ingridients are combined and distributed, It's a game of probability !</p>
</div>

<p class="astro-p">Before we dive deep into understanding the structure of a common birth chart, let's clarify, that there are hundred of ways and techniques of interprating astrology, besides the birth chart. From solar returns, relocational astrology, relationship astrology and so much more. Some of them can have a completely different layout. Fortunately a lot of them can be viewed through a common chart, as shown above.</p>
<p class="astro-p">Not only that, but also there are multiple astrological systems which can be wildly different from one another. There is western, hellinistic, Indian or Chinese astrology, amongst others. Some of those systems date very far into the past.</p>

<div class="clippy-note">
<div class="clippy-note__stage">
<video
class="clippy-note__mascot"
src="/Animations/plushie_wave_alpha.webm"
autoplay
muted
loop
playsinline
></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">Indian astrology</span>
<p class="clippy-note__text">
Indian astrology orginates from ancient Sanskrit scrolls and Vedas themselves, they come from foundamentals of Hindu religions and scripts.</p>
</div>
</div>

<p class="astro-p">We cannot truly encapsulate astrology into one system, or generalize astrology as one craft, while it can come from so many different disciplines and cultures. It's like only ever trying basketball, and assuming basketball represents all sport disciplines in the world.</p>
<p class="astro-p">Lets have this in mind !</p>

<h2 class="astro-h2">STRUCTURE OF A COMMON CHART</h2>

<p class="astro-p">Common birth chart consists of 3 most important parts, which will be really useful for majority of your astrological study.</p>

<div class="astro-trio">
<a class="astro-trio__item" href="#houses">
<figure class="astro-fig">
<img src="/Images/posts-img/c4.webp" alt="01 // Houses" loading="lazy">
<figcaption>01 // Houses<span>areas</span></figcaption>
</figure>
</a>
<a class="astro-trio__item" href="#zodiacs">
<figure class="astro-fig">
<img src="/Images/posts-img/c6.webp" alt="02 // Zodiacs" loading="lazy">
<figcaption>02 // Zodiacs<span>flavour & expression</span></figcaption>
</figure>
</a>
<a class="astro-trio__item" href="#planets">
<figure class="astro-fig">
<img src="/Images/posts-img/c10.webp" alt="03 // Planets" loading="lazy">
<figcaption>03 // Planets<span>energy & activation</span></figcaption>
</figure>
</a>
</div>

<nav class="astro-toc">
<span class="astro-toc__tag">// INDEX</span>
<a href="#houses"><b>01</b>12 Houses</a>
<a href="#zodiacs"><b>02</b>12 Zodiacs</a>
<a href="#planets"><b>03</b>Planets</a>
<a href="#fine-print"><b>04</b>The Fine Print</a>
</nav>

<h3 class="astro-h3" id="houses">12 HOUSES</h3>

<div class="astro-split astro-split--rev">
<figure class="astro-fig">
<img src="/Images/posts-img/c4.webp" alt="The 12 houses" loading="lazy">
<figcaption>The 12 houses</figcaption>
</figure>
<div class="astro-split__text">
<p class="astro-p">The most prominent part of the chart is its 12 sections. In astrology we call those houses. They can represent specific areas of life or personality. Our 12 houses are fixed - meaning - their position is always the same, they never change, they are like a chart template. A box for our information.</p>
<p class="astro-p">Those 12 sections are very important, because they will determine the domain in which our further elements play role in - an area in which they are active.</p>
</div>
</div>

<div class="astro-split">
<figure class="astro-fig">
<img src="/Images/posts-img/c8.webp" alt="The four axes" loading="lazy">
<figcaption>The four axes</figcaption>
</figure>
<div class="astro-split__text">
<p class="astro-p">The easiest way to understand this sectioning is by defining main 4 axis of a chart, which are made of AC, IC, DC and MC.</p>
</div>
</div>

<ul class="astro-axes">
<li><span class="astro-axes__code">AC</span><span class="astro-axes__name">The Ascendant</span><span class="astro-axes__text">It is built of houses 1-3 and represents how we appear, interact and express ourselves outwardly to the world.</span></li>
<li><span class="astro-axes__code">IC</span><span class="astro-axes__name">Imum Coeli</span><span class="astro-axes__text">It represents our most inner self, our psychology and home life.</span></li>
<li><span class="astro-axes__code">DC</span><span class="astro-axes__name">Descendant</span><span class="astro-axes__text">It represents our 1-on-1 relationships with others and how we share expiriences and resources.</span></li>
<li><span class="astro-axes__code">MC</span><span class="astro-axes__name">Midheaven</span><span class="astro-axes__text">It represents our public, career and community life.</span></li>
</ul>

<div class="astro-split astro-split--rev">
<figure class="astro-fig">
<img src="/Images/posts-img/c7.webp" alt="The 12 sections, separated by axis" loading="lazy">
<figcaption>The 12 sections, separated by axis</figcaption>
</figure>
<div class="astro-split__text">
<p class="astro-p">Now that we understand the basic meaning of those sections, it will be easier for you to memorize their content. Since it is pretty much imposible to fully encapsulate the meaning of each house in an introductory post as such, we will need to focus today on mere basic understanding. Have in mind, that understanding full meaning of those houses takes much more study and practice. Don't take the given below explanations as an absolute.</p>
</div>
</div>

<ol class="astro-houses">
<li>
<span class="astro-houses__num">01</span>
<div>
<h4 class="astro-houses__name">1st House</h4>
<p>First house represents our outter appearance and behaviour</p>
<p class="astro-q">How do You appear to the world and people (especially at first impression) ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">02</span>
<div>
<h4 class="astro-houses__name">2nd House</h4>
<p>Second house represents our survival and material well being</p>
<p class="astro-q">How do you survive, manage your finances and what role material world plays in your life ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">03</span>
<div>
<h4 class="astro-houses__name">3rd House</h4>
<p>Third house represents our close surroundings and how we absorb information, our interaction with the things close to us</p>
<p class="astro-q">How do you absorb near by people, places and information ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">04</span>
<div>
<h4 class="astro-houses__name">4th House</h4>
<p>Fourth house represents our inner life and psychology</p>
<p class="astro-q">How do you feel when you're in home ? What drives your internal states ? What role does family and people you live with play ? What are Your orgins ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">05</span>
<div>
<h4 class="astro-houses__name">5th House</h4>
<p>5th house represents our self expression, child like whimsy, our creative abilities and pleasure</p>
<p class="astro-q">How do you express yourself, where is your creativity most prominent ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">06</span>
<div>
<h4 class="astro-houses__name">6th House</h4>
<p>Sixth house represents daily life, habits and physical body</p>
<p class="astro-q">How does everything you do combine and appear in your daily life and routines ? How do You feel on daily basis ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">07</span>
<div>
<h4 class="astro-houses__name">7th House</h4>
<p>Seventh house represents our 1-on-1 relationships with others</p>
<p class="astro-q">How do you build relationships and interact with your closesnt friends, family and partners ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">08</span>
<div>
<h4 class="astro-houses__name">8th House</h4>
<p>Eighth house represents our shared expiriences, resources and our personal transformations</p>
<p class="astro-q">How do you share expiriences and resources with others ? How do you expirience personal transformations ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">09</span>
<div>
<h4 class="astro-houses__name">9th House</h4>
<p>Nineth house represents Outer World - Culture, travel, philosophy, religions</p>
<p class="astro-q">How do You expirience external world and exploring out of your comfort zone ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">10</span>
<div>
<h4 class="astro-houses__name">10th House</h4>
<p>Tenth house represents career and public life</p>
<p class="astro-q">What role do You play in your professional life ? What is your public image ? How do You navigate in your professional life ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">11</span>
<div>
<h4 class="astro-houses__name">11th House</h4>
<p>Eleventh house represents our communal and social life - your town community, school community, internet communities, friend group, any larger or smaller assembly of people</p>
<p class="astro-q">How do you appear in communities ? How do people percieve you in communities ? What role do You take on as a community member ?</p>
</div>
</li>
<li>
<span class="astro-houses__num">12</span>
<div>
<h4 class="astro-houses__name">12th House</h4>
<p>Twelveth house is one of the most vague and difficult houses to interprate. It represents isolation and detention, but it can just as well represent our individual self and who we are when we aren't infuenced or worried about our public image</p>
<p class="astro-q">How do you tolerate isolation ? Who are You when no one is watching ? Is alone time important for you ? When do You escape from the world ?</p>
</div>
</li>
</ol>

<div class="clippy-note">
<div class="clippy-note__stage">
<video class="clippy-note__mascot" src="/Animations/plushie_wave_alpha.webm" autoplay muted loop playsinline></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">Good to know</span>
<p class="clippy-note__text">The size of the 12 houses can vary or be fixed, based on the astrological system You're using.</p>
</div>
</div>

<p class="astro-p">Some of those houses are more tengible than others, which is totally normal. That's because those houses represent certain energies and how they appear in our life. Not all energy is predominently material, some energies in our life will be only seen internally, or behind the scenes, unless their effects will be strong enough for them to bleed into other areas. Some of those energies can only be expirienced and understood by You alone. It's normal if you're having trouble interpreting those houses; Particularly houses 8 and 12.</p>

<div class="astro-warn">
<span class="astro-warn__tag">WARNING !</span>
<p>Those interpretations and keywords are mainly vague pin points. There are thousands of ways to interprate the meaning of houses and axis sections. Most important is understanding that each house represents but an energy, which can have many spectrums. Understanding the core energy of a house, even if hard to put into words, is more important than memorizing keywords. Saying that 5th house represents your artistic ability and the way you expirience pleasure, would be a huge misunderstanding, and more than a simplification - it would be an isolated from reality statement. Any person serious about studying astrology, should know that. Later, I will present examples of this, once we have more coherent understanding of a chart.</p>
</div>
<div class="astro-warn">
<span class="astro-warn__tag">WARNING NO. 2 !</span>
<p>Those meanings of houses were derived from a Western astrological system. The meaning of houses may vary dramatically depending on which astrological system we are using !</p>
</div>

<p class="astro-p">As You can see, those sections are extremely practical in any interpretation, they add a ton of information !</p>

<h3 class="astro-h3" id="zodiacs">12 ZODIACS</h3>

<div class="astro-split">
<figure class="astro-fig">
<img src="/Images/posts-img/astro.webp" alt="Houses plus zodiac wheel" loading="lazy">
<figcaption>zodiac sigils</figcaption>
</figure>
<div class="astro-split__text">
<p class="astro-p">Now that we understand the 12 houses of a common chart, it's time to move on to our 12 zodiac signs which fall into our houses. Every common chart contains all 12 zodiac signs. They look exactly like our 12 houses - 12 seperations. But in most astrological systems we do not divide the chart into another 12 sections. Our 12 zodiac signs work in combination with our 12 houses. The placement of the zodical wheel depends on the time (e.g. birth time) we use. It defines where it is positioned WITHIN our 12 houses.</p>
</div>
</div>

<p class="astro-p">As we can see, our zodiac wheel is fixed in a specific order. The only thing that changes is its rotation. A house can be made out of one or two zodiac signs, so it can be a combination of two.</p>

<p class="astro-p">What does a zodiac sign actually do in the house ? Zodiac sign gives a house a flavour, an expression. The way this area appears in your life, or the way it will feel, will depend on a zodiac sign it's in.</p>

<div class="astro-examples">
<div class="astro-example">
<span class="astro-example__tag">EXAMPLE 01 // 1st house in Scorpio</span>
<p>For example, if Your 1st house (1st house - the way you appear to the outside world) is in scorpio, You may appear to others as intense, dark, dangerous, mysterious or maybe just cool ! You may also have a tendency to appear rabellious or defensive.</p>
</div>
<div class="astro-example">
<span class="astro-example__tag">EXAMPLE 02 // 1st house in Libra</span>
<p>If It's in Libra, You may really wanna appear proper to others and wouldn't wanna cause any disharmony in the way others percieve your bahaviour, You like to keep things calm and friendly and You may be very pleasant to look at and interact with.</p>
</div>
<div class="astro-example">
<span class="astro-example__tag">EXAMPLE 03 // 7th house in Aries</span>
<p>If You're interprating a zodiac sign in a 7th house (house of personal relationships), it may look like this; If It's in Aries, Your interpersonal relationships may feel very fiery and spontanous, You may like independence in your relationships, but may also get easily emotionally explosive.</p>
</div>
</div>

<div class="astro-warn">
<span class="astro-warn__tag">NOTE // EXAGGERATED</span>
<p>Those examples are clearly blown out of proportion and exaggereted. They range between positive and negative characteristics, where both can be true. I made them up based on what I know is the core meaning of those zodiac signs, and from that I can derive both positive and negative potentials. Let's remmeber that zodiac signs are archetypes and energies, not people and not personality traits. They are like elements. They ARE elements.</p>
</div>

<div class="astro-split astro-split--rev">
<div class="astro-quad">
<figure class="astro-fig">
<img src="/Images/posts-img/astrowater.webp" alt="Water" loading="lazy">
<figcaption>Water</figcaption>
</figure>
<figure class="astro-fig">
<img src="/Images/posts-img/astroearth.webp" alt="Earth" loading="lazy">
<figcaption>Earth</figcaption>
</figure>
<figure class="astro-fig">
<img src="/Images/posts-img/astroair.webp" alt="Air" loading="lazy">
<figcaption>Air</figcaption>
</figure>
<figure class="astro-fig">
<img src="/Images/posts-img/astrofire.webp" alt="Fire" loading="lazy">
<figcaption>Fire</figcaption>
</figure>
</div>
<div class="astro-split__text astro-elem">
<span class="astro-elem__kicker">// 4 ELEMENTS &#10022; 12 SIGNS</span>
<div class="astro-elem__title">Elements</div>
<div class="astro-elem__rule"><span>&#10022;</span></div>
<p class="astro-elem__lead">We can categorize our 12 zodiac signs into 4 basic elements.</p>
<ul class="astro-elem__list">
<li><span class="astro-elem__num">I</span><span class="astro-elem__name">Water</span><span class="astro-elem__signs">Cancer / Scorpio / Pisces</span></li>
<li><span class="astro-elem__num">II</span><span class="astro-elem__name">Fire</span><span class="astro-elem__signs">Aries / Leo / Sagittarius</span></li>
<li><span class="astro-elem__num">III</span><span class="astro-elem__name">Earth</span><span class="astro-elem__signs">Taurus / Virgo / Capricorn</span></li>
<li><span class="astro-elem__num">IV</span><span class="astro-elem__name">Air</span><span class="astro-elem__signs">Gemini / Libra / Aquarius</span></li>
</ul>
</div>
</div>

<p class="astro-p">And thus, our zodiac signs, are expressions of those elements. Just as those elements, they are neither good or bad, they can just be used in different ways. They are both life giving and deadly.
And element can be expressed in many ways. A person can have fiery temperament, but how that temprament expresses itself is dependent on the circumstance and placement in the chart. A socialy fiery person, can be very calm and distanced in their private space; pareil, someone very silent in social groups, can be the life of the party in their 1-on-1 relationships. A person can be mentally on fire, but physically earthy and calm. Astrology shows just how complex a person or life can really be.
Question is, where do those elements reside ?</p>

<p class="astro-p">Due to the reasons being the lengh of this "article", I will not be describing meanings of each zodiac sign in this post. There are already good books on this topic and as a beginner it's first important to understand the basic 4 element category to get started ! If there's enough of demand in the future, I will be making further articles on astrology in details.</p>

<h3 class="astro-h3" id="planets">PLANETS</h3>

<p class="astro-p">Planets are one of the most interesting elements of a common chart. They show where the energy resides and where it's activated. It's usually the most prominent and important part most astrologers first pay attention to. They represent some of the most archetypal energies.</p>

<div class="astro-collage">
<div class="astro-collage__row">
<figure class="astro-collage__item astro-collage__item--s1"><img src="/Images/posts-img/saturn.webp" alt="Saturn" loading="lazy"><figcaption>Saturn</figcaption></figure>
<figure class="astro-collage__item astro-collage__item--s2"><img src="/Images/posts-img/mars.webp" alt="Mars" loading="lazy"><figcaption>Mars</figcaption></figure>
<figure class="astro-collage__item astro-collage__item--s3"><img src="/Images/posts-img/venus.webp" alt="Venus" loading="lazy"><figcaption>Venus</figcaption></figure>
<figure class="astro-collage__item astro-collage__item--s4"><img src="/Images/posts-img/sun.webp" alt="Sun" loading="lazy"><figcaption>Sun</figcaption></figure>
<figure class="astro-collage__item astro-collage__item--s3"><img src="/Images/posts-img/moon.webp" alt="Moon" loading="lazy"><figcaption>Moon</figcaption></figure>
<figure class="astro-collage__item astro-collage__item--s2"><img src="/Images/posts-img/mercury.webp" alt="Mercury" loading="lazy"><figcaption>Mercury</figcaption></figure>
<figure class="astro-collage__item astro-collage__item--s1"><img src="/Images/posts-img/jupiter.webp" alt="Jupiter" loading="lazy"><figcaption>Jupiter</figcaption></figure>
</div>
</div>

<p class="astro-p">Notice that this title doesnt include a set number of planets. It's because this number is undefined. The number of planets used is dependent on a system you're using, and which astrologer you ask. Some astrologers don't limit themselves only to planets - they also analyze asteroids and other sky elements !</p>
<p class="astro-p">A somehow universal number of planets most astrologers use would vary between 7 to 13.</p>
<p class="astro-p">Those planets can be seen on the chart in specific houses. They are literal planet positions on sky, on the time given for the chart. They fall into speciifc houses and show where their specific energy is activated and how. This is very important because it shows us a lot of basic energies like where is our pleasure activated, where we are challanged with responsibility or what area makes us most energized.</p>

<p class="astro-p">Those sky elements are exptremely archetypal, and some take an intense amount of study to fully understand their spectrum.
Here are some vague meanings of those planets and stars.</p>

<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/sun.webp" alt="Sun" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">01 // Identity</span>
<h4 class="astro-planet__name">Sun</h4>
<p>Sun represents our gravity, what makes us who we are and what do we need in order to have integrity. It also represents our biggest focus and pursuit in life and who we are personality wise.</p>
</div>
</article>

<div class="clippy-note">
<div class="clippy-note__stage">
<video class="clippy-note__mascot" src="/Animations/plushie_wave_alpha.webm" autoplay muted loop playsinline></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">Fun fact !</span>
<p class="clippy-note__text">It's the <strong>sun</strong> that determines western mainstream astrology. It's used to determine your zodiac sign. When You say "Im a virgo" it just means Your sun is placed in virgo sign. In Indian astrology, the most important planet is the moon. They don't use the sun as their "zodiac sign", but the moon !</p>
</div>
</div>

<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/moon.webp" alt="Moon" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">02 // Emotion</span>
<h4 class="astro-planet__name">Moon</h4>
<p>Moon represents your most personal and emotional self. Only people closest to You see that part of You. It's how you express Your feelings and your inner self, and how You navigate intimate relationships.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/saturn.webp" alt="Saturn" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">03 // Structure</span>
<h4 class="astro-planet__name">Saturn</h4>
<p>Saturn is a huge archetypal planet. It was important in medival times and is a big part of kabbalh and jewish study. It represents reponsibility. It's a father figure, but more accurately, the opposite of a pregnant woman. According to mythology, saturn eats his child, and thus has a "pregnant belly". It represents transformation through death.</p>
<p>It's also important to note that planet's own physial properties matter in interpretations. Since saturn is the slowest moving planet, it is associated with slowness, delays and long life lessons/karma.</p>
<p>In a chart, Saturn will represent where most hardship or challenge is expirienced, but, potentially also, where the most long term growth will be rewarded as you get older.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/venus.webp" alt="Venus" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">04 // Pleasure</span>
<h4 class="astro-planet__name">Venus</h4>
<p>Venus is a feminine planet of pleasure, love and nourishment. It may show where we truly enjoy ourselves or can be most passionate about given matter. But it may also expose where we are prone to addictions.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/mars.webp" alt="Mars" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">05 // Action</span>
<h4 class="astro-planet__name">Mars</h4>
<p>Mars is a masculine planet of action and energy. It shows where our energy and initiative for action starts.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/jupiter.webp" alt="Jupiter" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">06 // Expansion</span>
<h4 class="astro-planet__name">Jupiter</h4>
<p>Jupiter, being the biggest planet, is the planet of growth and expansion.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><img src="/Images/posts-img/mercury.webp" alt="Mercury" loading="lazy"></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">07 // Mind</span>
<h4 class="astro-planet__name">Mercury</h4>
<p>Mercury is the planet of communication and knowledge.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><span class="astro-planet__glyph">♇</span></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">08 // Transformation</span>
<h4 class="astro-planet__name">Pluto</h4>
<p>Pluto is a planet of transformation but also unpredictble or explosive events. Equilavent of Tower in Tarot.</p>
</div>
</article>

<div class="astro-divider"><span>FURTHER...</span></div>

<p class="astro-p">We have a few more planets and sky elements which aren't deemed valid or as important as previous ones by some astrologers.</p>

<article class="astro-planet">
<div class="astro-planet__icon"><span class="astro-planet__glyph">♆</span></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">09 // Dissolution</span>
<h4 class="astro-planet__name">Neptune</h4>
<p>Neptune is a water ruled planet of dissolution. It dissolves every house it eneters. It may make things confusing, delusional, foggy, dreamy, fluid, undefined.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><span class="astro-planet__glyph">♅</span></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">10 // Disruption</span>
<h4 class="astro-planet__name">Uranus</h4>
<p>Uranus, similarly to pluto, is a house of sudden, disruptive energy. It can be both chaotic and innovative. It's fast, it's sudden and it fluctuates.</p>
</div>
</article>
<article class="astro-planet">
<div class="astro-planet__icon"><span class="astro-planet__glyph">⚲</span></div>
<div class="astro-planet__body">
<span class="astro-planet__tag">11 // The wound</span>
<h4 class="astro-planet__name">Chiron</h4>
<p>Chiron is a minor planet used especially in western astrology. It represents hurt, pain and trauma. In a chart, it will often show where does one hold the most traumatic childhood expiriences, and how they still affect given individual today.</p>
</div>
</article>

<p class="astro-p">As always, those descriptions are but a vague description. Anyone serious about pursuing astrology should take it upon themselves to properly study those planets and their possible meanings, according to astronomy, astrological systems, mythology and more.</p>

<p class="astro-p">And that concludes all basic elements of a common astrological chart ! Astrology is, of course, not limited to those elements, and as You explore astrology deeper you will surely realize that it gets far more complex than that. Astrology is a true rabbit hole !</p>

<h2 class="astro-h2" id="fine-print">BUT...</h2>

<div class="astro-split">
<figure class="astro-fig">
<img src="/Images/posts-img/void3-5.webp" alt="The fine print" loading="lazy">
<figcaption>The fine print</figcaption>
</figure>
<div class="astro-split__text">
<p class="astro-p">There is no way to write an article about astrology and not mention few important matters.</p>
</div>
</div>

<ol class="astro-notes">
<li>
<span class="astro-notes__num">01</span>
<div>
<h4 class="astro-notes__title">Know its limits</h4>
<p>Astrology, as much as it is fascinating, has certain downfalls, and there's a reason why it has been disregarded in scientific communities. It does not disvalidate it as a true carft and study, but it's important to remmeber that a lot of tools and measurments that astrology is based on, are simply outdated. Through the decades, there has also been much more discoveries in astronomy, and a lot of new constellations, planets and sky elements got discovered, making astrology more fluid and incomplete than we previously thought. It's important to have that in mind and know limits of astrology as an astrologer.</p>
</div>
</li>
<li>
<span class="astro-notes__num">02</span>
<div>
<h4 class="astro-notes__title">It does not define you</h4>
<p>Astrology doesn't define anyone or their life. Astrology is a tool that was created in order to interprate the energy and influences, which is reflected in its complexity. Not the other way around. We were not created based off a chart. We need to remmeber that as we interprate astrology for ourselves and others.</p>
</div>
</li>
<li>
<span class="astro-notes__num">03</span>
<div>
<h4 class="astro-notes__title">Protect your well being</h4>
<p>As a person who easily gets obsessed with interesting topics, I found it crusial to take breaks from incorporating or studying astrology in my life. It easily becomes an object of obsession and sometimes hyper-vigilance or paranoia. Let's remmeber that astrology is a tool meant to help us, not make our life harder. If You catch yourself obsessing over astrology or putting too much weight on it - take a break, kindly; Similarly we should never think of astrology as something that defines our life or happiness. It's easy to get scared when you can preview certain negative influences coming up in your life, but let's remmeber that life is a large web of energies, which can be executed in many ways. How You act and react to things, will always remain your choice. And sometimes estimating the impact of an event is a game of days of intense data analysis. Life is not meant to be analyzed, it's meant to be, most importantly, simply lived. You will not always be able to predict and explain every single thing that happens to you, and shouldn't study astrology with that belief.</p>
</div>
</li>
<li>
<span class="astro-notes__num">04</span>
<div>
<h4 class="astro-notes__title">Choose your sources</h4>
<p>It's also particularly important to mention, that if you decide to study astrology, you really need to choose right sources of your study material. I highly advice to never use mainstream sources or New Age content for this kind of study, and that goes for entirity of spiritual and esoteric topics. Mainstream and new age sources are very biased, usually specific in approach and very shallow. They don't allow you to properly understand core foundamentals of symbolism astrology is made of. If studing astrology, depend on legitimate sources of knowledge, like professionals, books (no New Age or modern ones ! Depend on legitimate astrological books, e.g, written by William Lilly, or others depending what astrology system you're using), astronomical study or mythological study. Only those can truly represent the core of astrological understanding and knowledge. Learning astrology from new age materials or mainstream sources is like Trying to learn football from playing Fifa.</p>
</div>
</li>
<li>
<span class="astro-notes__num">05</span>
<div>
<h4 class="astro-notes__title">Beware of scammers</h4>
<p>Nowdays You can find scammers in any discipline in this world. We tend to associate esoteric services with scams, but we forget that anyone can be scammed, even by a lawyer, travel company or MLM scheme. Be careful who You book for your astrological readings. Like with any service, if someone makes big claims or promises, it's probably not a reliable astrologer. Most scammers fish for desperate people, and make money out of hopeful claims and making people come back for more validation. Do not depend on astrology with your well being and life, and learn to spot scammers in esoteric communities. Most astrological readings are made in order to bring insight and understanding, to show strenghs and weaknesses, not to make exaggerated claims.</p>
</div>
</li>
</ol>

<div class="clippy-note">
<div class="clippy-note__stage">
<video class="clippy-note__mascot" src="/Animations/plushie_wave_alpha.webm" autoplay muted loop playsinline></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">Readings</span>
<p class="clippy-note__text">Check services to book an astrological reading.</p>
</div>
</div>

<div class="astro-split astro-split--rev">
<figure class="astro-fig">
<img src="/Images/posts-img/void3-5.webp" alt="Take it slowly" loading="lazy">
<figcaption>Take it slowly</figcaption>
</figure>
<div class="astro-split__text">
<p class="astro-p">I know it’s a lot to wrap your head around! And the best part, is that it never ends! Astrology is an extremely complex study, contrary to what it’s being presented as in mainstream media or what it represents in People’s minds. Even what I mentioned is somehow still tip of an iceberg, and mastering, and really understanding basic things like houses, zodiacs or planets can take more than years. It’s a lifelong study for many people. Non the less, it is extremely fascinating. Astrology is full of various, complex techniques, that range from day to months to years, to life time, relationships correlations, locational and bunch more! There’s also a lot of sources and traditions of astrology that can range dramatically. We have astrology from Europe, but also a completely different system of astrology from India, which derived from spirituality and other Indian traditions. We have to understand that astrology was not always derived from astrology itself but from many different conclusions and spiritual and scientific accomplishments, and not just for the purpose of reading life from stars.</p>
<p class="astro-p">It is a tool of analysis and energetical tendency of an individual, not a set in stone rule book of how your life will turn out. In fact, it has an immense potential of showing you your strengths and weaknesses which can have profound affect on how you choose to act in your life. This post is not made to convince anyone of astrology, but rather to shed light on how much more complex it is than it appears in mainstream.</p>
</div>
</div>

<div class="astro-divider"><span>END OF TRANSMISSION</span></div>

<p class="astro-p">Make sure to check out my other articles and videos, where you can find a lot of free, beginner friendly content on any spiritual topic. Feel free to leave suggestions in comments for future content.</p>

<p class="astro-p">If You enjoy my activity and content, and would like to support further development of VOID, here's a link where You can donate to the project, thanks !:</p>

<div class="clippy-note">
<div class="clippy-note__stage">
<video
class="clippy-note__mascot"
src="/Animations/plushie_wave_alpha.webm"
autoplay
muted
loop
playsinline
></video>
</div>
<div class="clippy-note__bubble">
<span class="clippy-note__title">Donation</span>
<p class="clippy-note__text">
<a href="https://example.com">DONATE HERE (PayPal)</a>
</p>
</div>
</div>
