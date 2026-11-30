# Q.E.D. — Quod Erat Demonstrandum

**▶ Play it in your browser: <https://paclikO.github.io/qed-game/>**

*A mathematical puzzle-platformer in a hand-drawn "dark academia" world.*
An elderly professor jumps, climbs, and dashes across desks, shelves, and ladders of an old university and collects numbers
and operators **in the right order**, so that the equation in the tray equals the **TARGET**.
A correct equation earns a golden key – and the key opens the classroom door.

![Gameplay – building 2 + 3 × 4 = 14](docs/screenshots/play.png)

The game runs entirely in the browser: HTML5 Canvas (960×540 logical resolution, DPR-scaled up to 3×) + plain JavaScript
(ES modules), zero external runtime dependencies, no build step, no server – published with GitHub Pages straight from
the `main` branch.

---

## How to play

1. **Choose your character** – Prof. Theodore or Prof. Margaret.
2. **Pick a school on the campus map.** Six schools, each with 8 classrooms (48 levels in total).
   Every completed room is worth ★; new schools open as you collect ★. Navigate with the mouse or arrow keys.
3. **Enter a classroom** in the school hallway. Completed rooms have open doors, and the recommended next
   room glows gold.
4. **Read the rules** on the chalkboard – the timer only starts when you press *Start Level*.
5. **Build the equation**, take the key to the door, and review your stars and typeset solution on the results screen.

| School | Opens at | Topics |
|---|---|---|
| School of Mathematics | start | arithmetic & precedence, negative numbers, powers, derivatives, integrals, probability, fractions |
| Academy of Algebra | 4 ★ | linear equations, brackets, (a + b)², a² − b², polynomials, exponents, logarithms, sequences |
| Institute of Geometry | 8 ★ | angles, perimeter, area, Pythagoras, triangle area, circles, volume, polygons |
| University of Calculus | 12 ★ | limits, power rule, second derivative, chain rule, extrema, definite integrals, area, series |
| Academy of Statistics | 16 ★ | mean, median, range, combinations, permutations, binomial, conditional probability, variance |
| Grand Mathematical University | 20 ★ | mixed challenges and the Final Exam |

<p>
  <img src="docs/screenshots/map.png" width="49%" alt="Campus map with the six schools">
  <img src="docs/screenshots/hallway.png" width="49%" alt="School hallway – one door per classroom">
</p>

### Controls (keyboard; menus also work with the mouse)

| Key | Action |
|---|---|
| ← → | move (and navigate menus) |
| Space (or ↑) | jump – hold for a higher jump (with coyote time and jump buffering) |
| X | dash – quick horizontal burst (works mid-air once per jump) |
| ↑ ↓ at a ladder | climb (also navigates the campus map) |
| ↓ | drop down through a shelf |
| F | pick up the symbol you are standing next to |
| E | eraser – put the last symbol back |
| R | restart the level (the clock keeps running) |
| Esc | leave the level / go back |
| Enter | confirm / start / next level |

### Rules

- The equation is checked **while you build it** using exact rational arithmetic: a symbol is a mistake only if
  the target can no longer be reached with the remaining tokens, so most levels have several correct solutions.
- A mistake costs **3 seconds**, and the classroom starts to "fade" – distant symbols become harder to see,
  so you have to remember where things were.
- In arithmetic rooms any correct expression up to the slot count works (`3 × −2 = −6` is fine); formula rooms
  (derivatives, integrals, limits, …) require every slot filled and are typeset live in the tray, rules board, and results screen.
- **Violet negative numbers** flip gravity for 3 seconds.
- **Yellow sponges** bounce you high, **chalk** gives +5 s, **erasers** let you undo a mistake
  (you start with none – find them in the room).
- Stars: ★★★ = no mistake and at least 40 % of the time left, ★★ = at most one mistake, ★ = solved.
- Progress is saved in your browser (`localStorage`, key `qed.progress.v1`).

![Level rules on the chalkboard – Room 5: Derivatives](docs/screenshots/rules.png)

---

## How it was made

The game was built iteratively together with **AI coding agents**, following the architecture and conventions in
[`AGENTS.md`](AGENTS.md):

1. **Python prototype** (`prototype/python/`, pygame) to try out the core idea: collect symbols, build an
   equation, penalties for wrong picks (time, a "fading" classroom, erasers).
2. **Browser version** in HTML5 Canvas (`960×540`, ES modules, zero dependencies), adding gravity-flipping negative
   numbers, ladders, sponges, dash movement with afterimages, chalk-dust effects, and the key/door animation.
3. **Art & animation**: concept art, props, the painted campus map, and 5×2 animated character sprite sheets
   (walk cycle, idle, jump, climb, dash) were generated with AI image tools (prompts in
   [`docs/art-prompts.md`](docs/art-prompts.md)) and cleaned/packed with [`tools/sprite-tool.mjs`](tools/sprite-tool.mjs)
   and [`tools/cutout.py`](tools/cutout.py). Collectible tokens are rendered as hand-sketched chalk circles, and
   equations are typeset on canvas via [`src/mathRender.js`](src/mathRender.js).
4. **Game structure**: character selection, painted campus map with keyboard & mouse navigation, school hallways,
   chalkboard rules screen, results screen with typeset solution plaque, saved progress, and star-gated school unlocks.
5. **Developer Sandbox & Verification**: [`dev.html`](dev.html) provides an isolated sandbox toolbar for testing any
   level, hitboxes, and physics telemetry, while [`tools/verify-levels.html`](tools/verify-levels.html) exhaustively
   verifies every ordering of every level's symbols and simulates jumps to confirm all 48 levels are solvable and reachable.

### Running locally

ES modules do not work from `file://`, so serve the folder with any static server:

```powershell
python -m http.server 8000
# or: npx serve .
```

and open <http://localhost:8000>.
- **Developer Sandbox:** open <http://localhost:8000/dev.html> (or `/?dev=1` / `/?sandbox=1`) to unlock all 6 schools,
  jump directly to any of the 48 levels (`[` / `]` steps levels, `` ` `` toggles the toolbar), switch professors, freeze
  the timer, inspect hitboxes/telemetry, grant erasers or the key, trigger gravity flip, and test safely in isolated
  `localStorage` (`qed.progress.dev.v1`).
- **Level checker:** open <http://localhost:8000/tools/verify-levels.html>.

### Project structure

```text
index.html, style.css        entry point and dark-academia framing
dev.html                     developer sandbox entry point (all levels unlocked, debug toolbar)
src/main.js                  game state machine, physics, input, HUD, 60fps loop
src/dev.js                   developer sandbox toolbar, hitbox/telemetry overlay & level jumper
src/screens.js               menus: character select, map, hallway, rules, results, time-up
src/ui.js                    UI kit (parchment, ribbons, buttons) + menu backgrounds
src/draw.js                  in-level rendering: chalkboard, props, chalk tokens, animated sprites, FX
src/mathRender.js            structured Canvas 2D math typesetter (tray, rules, results)
src/mathEngine.js            exact rational arithmetic (Frac), evaluators, solvability check
src/levels.js                all 48 levels (room layouts + mathematics)
src/schools.js               6 schools, level ID lists, unlock thresholds, map regions
src/progress.js              localStorage persistence, star & unlock helpers
src/constants.js             dimensions, physics, rule constants, palette, fonts
src/assets.js                sprite registry & async loader (procedural fallbacks in draw.js/ui.js)
assets/                      character portraits & 5×2 sheets, props, painted campus map
tools/                       verify-levels.html (level verifier), sprite-tool.mjs & cutout.py (sprite tools)
docs/                        art prompts, concept art, screenshots
prototype/python/            historical pygame prototype
```

### Adding a level

Add a level entry in `src/levels.js` (reuse or add an evaluator in `src/mathEngine.js`, a layout in `src/mathRender.js`,
and a check in `tools/verify-levels.html` if adding a new formula `kind`), list its `id` in `src/schools.js`, and open
`tools/verify-levels.html` to verify solvability and jump reachability.

### Notes on `AGENTS.md`

- Symbols are picked up with **F** instead of on touch (on touch they were hard to avoid);
  `PICKUP_ON_TOUCH = true` in `src/constants.js` switches it back.
- The game uses transparent PNG sprites and a painted WebP campus map for a hand-illustrated look; every asset retains
  its procedural canvas fallback.
