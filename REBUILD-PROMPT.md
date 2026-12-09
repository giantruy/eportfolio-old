# Prompt: rebuild the "Cooling Darwin" ePortfolio

Build a 3-page engineering ePortfolio (plain HTML/CSS/JS, no build step, GitHub Pages ready): `index.html` (about), `project.html` (case study), `reflection.html`. Student: Grant, APSC 169, UBC Okanagan. Project: "Cooling Darwin", a team of 5 testing green infrastructure to cool Darwin, Australia, in three prototypes.

## Visual language
- Editorial, high-contrast. Dark theme on project.html (bg #0c0b0a, ink #f3ece2, accent #e5805a, green #2f7a50); light warm theme (bg #efded9, accent #a83d1a) on the other pages.
- Instrument Serif (self-hosted woff2, regular + italic) for display; system sans for body; monospace uppercase micro-labels (.75rem, .1em tracking).
- Hairline dividers, oversized headings (up to 17vw), generous whitespace, 1500px max shell.

## project.html: modelled on unseen.co/projects/seascape-survey
Order of sections:
1. Fixed minimal header: wordmark, nav (about / project / reflection), email link.
2. **3D orbit hero** (raw WebGL/canvas, `city.js`): a procedurally generated city block (seeded RNG) pinned in a sticky stage inside a 300vh track; scrolling rotates it 180°. Existing / With-greening toggle (trees grow in, roofs turn green), degree meter, skip link, drag and arrow-key fallback.
3. **Case-study header**: "Projects/" crumb, giant uppercase title "COOLING DARWIN" (accent italic on Darwin), then a 5-column meta grid with hairline top border: Project overview (large serif paragraph), Tools, Date, Team, Course/role link. Full-width hero render below.
4. (Process snapshot removed.)
5. **Split sections** (sticky small label left, large serif statement + paragraph right): Project objectives; The results (4 big stats: 3 prototypes, 82% heat cut, 33–41 L/day, ~20% shade vs 90% assumed).
6. Contents list, embedded team video, "short version" three cards, design-evolution timeline (R1–R3, P1–P3 with a "what we found" line each).
7. Numbered sections 01–08: Problem & requirements (plain-terms vs engineer table DR1–DR5, stakeholder + WBS figures); Ideation & selection (endless drag-to-pan sketch wall (`wall.js`, tiles in both directions), decision matrix, sensitivity); Prototype 1 (city calculation model, bar charts); Prototype 2 (green heat shelter, layers, water need); Prototype 3 (Blender before/after pairs with an **eraser-wipe** scroll effect in `wipe.js`: four pinned scenes, an eraser sweeps rows to reveal the green city; falls back to before/after sliders); Results; My role (I built P1, modelled bus stop and park, edited the video).
8. **Next** block: reflective paragraph, then a giant "REFLECTION" link with hover slide and "(Keep scrolling)".
9. Footer with placeholders (YOUR-EMAIL, YOUR-USERNAME, YOUR-PROFILE).

## Behaviour and quality
- Scroll-reveal (`.rv` + IntersectionObserver), animated bars.
- Respect prefers-reduced-motion: orbit becomes drag-to-turn, wipe becomes sliders, no auto-drift.
- Semantic HTML, alt text on every image, skip link, focus states, responsive down to 360px (meta grid 2 col, splits stack).
- index.html: optional scroll-driven 3D parallax intro (raw WebGL, depth-map backdrop from city screenshots) with a "Skip intro" button.
- Honest reporting: all results are modelled, not measured; state limitations.
