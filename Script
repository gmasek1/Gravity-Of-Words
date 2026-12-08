// The Gravity of Words
// Each star is a personal theme. Its planets are the small details that orbit it.

// ---------------------------------------------------------------
// 1. THE STORY: themes and the words that belong to them
// ---------------------------------------------------------------
// Each key is a possible STAR word. Its list holds the PLANET words that belong to it.
// Add, remove or rewrite these to make the piece your own.
const THEMES = {
  home:       ["porch", "keys", "window", "stairs", "kitchen", "doorway", "dust"],
  mother:     ["voice", "hands", "hugs", "bread", "humming", "apron", "lullaby"],
  father:     ["smoke", "garage", "silence", "radio", "boots", "car rides"],
  family:     ["table", "photos", "holidays", "dinners", "laughter", "arguments"],
  time:       ["again", "wait", "clock", "almost", "birthday", "seasons"],
  childhood:  ["swing", "fever", "bike", "garden", "cartoons", "scraped knee"],
  love:       ["letter", "yes", "almost", "mirror", "first", "hands"],
  grief:      ["empty chair", "voicemail", "flowers", "again", "hospital", "wait"],
  memory:     ["smell", "song", "faded", "drawer", "photos", "postcards"],
  friendship: ["secrets", "road trip", "inside joke", "late night", "phone call"]
};
const STAR_WORDS = Object.keys(THEMES);

// "stray" words belong to no theme, so any star can capture them
const STRAY = ["rain", "stardust", "light", "maybe", "ocean", "quiet", "someday"];

// color words are strays too, drawn in their own color.
// Throw one to the star whose memory it matches: it gets captured there.
// [hue, saturation %, lightness %]
const COLORS = {
  red:    [0, 85, 62],
  orange: [28, 95, 60],
  yellow: [52, 95, 62],
  green:  [130, 65, 55],
  blue:   [215, 90, 66],
  purple: [275, 75, 70],
  pink:   [330, 85, 75],
  gold:   [45, 90, 58],
  white:  [0, 0, 96],
  black:  [0, 0, 16]
};

const COLOR_CHANCE = 0.15;  // 15% of new words are colors
const STRAY_CHANCE = 0.15;  // 15% are strays; the other 70% come from the star's theme
const START_COLORS = 3;     // every sky starts with at least this many color words

// ---------------------------------------------------------------
// 2. SETTINGS
// ---------------------------------------------------------------
const STAR_COUNT = 3;
const START_PLANETS = 12;
const MAX_PLANETS = 40;
const STAR_SIZE = 58;       // px (the star font is tall and narrow)
const PLANET_MIN = 20;      // px
const PLANET_MAX = 26;      // px
const DUST_COUNT = 340;     // background specks

const G = 2;                // gravity strength
const SOFT = 300;           // softening: stops huge forces at close range
const MAX_SPEED = 10;

// belonging: how strongly planets stick to the star they belong to
const OTHER_PULL = 0.12;    // other stars pull at only 12% strength, so planets don't get stolen
const SETTLE = 0.015;       // how quickly a planet eases back into a calm circular orbit
const SETTLE_THROWN = 0.002;// much weaker right after a throw, so the slingshot can play out
const THROW_FREEDOM = 90;   // frames (~1.5 s) of freedom after a throw
const BAND_PULL = 0.00006;  // gentle pull back toward each planet's own orbit distance
const CAPTURE_RATIO = 0.6;  // a stray switches stars if it gets this much closer to another one
const KEY_THROW = 9;        // speed of a throw made with the arrow keys

// trails: only appear when a planet moves fast
const TRAIL_LENGTH = 22;    // how many past positions to remember
const TRAIL_MIN_SPEED = 1.6;// below this speed (a calm orbit) there is no trail
const TRAIL_FULL_SPEED = 5; // this much faster than the minimum = full-strength trail

// black holes: appear now and then near the edges and swallow words thrown into them
const HOLE_FIRST = [3000, 6000];   // ms after Begin before the first one appears
const HOLE_GAP = [4500, 9000];     // ms of empty sky between black holes (twice as fast as before)
const HOLE_LIFE = [30000, 40000];  // ms each one stays (a little longer than before)
const HOLE_FADE = 1500;            // ms to fade in and out
const HOLE_SIZE = [18, 26];        // radius of the black center, px
const HOLE_REACH = 220;            // how far its pull reaches, px
const HOLE_STRENGTH = 420;         // how hard it pulls (bigger = hungrier)
const HOLE_CATCH = 1.9;            // a word this many radii from the center gets swallowed
const SWALLOW_TIME = 1100;         // ms for a word to spiral in and vanish
const HOLE_STAR_GAP = 330;         // black holes keep at least this far from stars

// sound
const HUM_BASE = 0.05;             // hum volume when a black hole is open but nothing is near
const HUM_NEAR = 0.35;             // extra volume when a word is right at the edge

// distant planets in the background (decoration only)
const DISTANT_PLANETS = [3, 5];    // how many per sky

// people who ask their device for less motion get a calmer sky
const REDUCED = matchMedia("(prefers-reduced-motion: reduce)").matches;
const DT = REDUCED ? 0.5 : 1; // time step: 0.5 = everything moves at half speed

// phones and tablets: a finger instead of a mouse
const COARSE = matchMedia("(pointer: coarse)").matches;
const HIT_PAD = COARSE ? 16 : 8;   // extra room around a word, so fingers don't miss
let K = 1;                         // size scale: 1 on computers, down to 0.55 on phones (set in resize)

// ---------------------------------------------------------------
// 3. READ THE LOOK FROM CSS
// ---------------------------------------------------------------
const css = getComputedStyle(document.documentElement);
const cssVar = name => css.getPropertyValue(name).trim();
const LOOK = {
  starWord:   cssVar("--star-word"),
  starGlow:   cssVar("--star-glow"),
  starHalo:   cssVar("--star-halo"),
  fontStar:   cssVar("--font-star"),
  fontPlanet: cssVar("--font-planet"),
  planetSat:  parseFloat(cssVar("--planet-saturation")),
  planetLit:  parseFloat(cssVar("--planet-lightness")),
  activeSat:  parseFloat(cssVar("--planet-active-saturation")) || 100,
  activeLit:  parseFloat(cssVar("--planet-active-lightness")) || 86,
  hoverAmt:   Number(cssVar("--planet-hover-amount")) || 0.35,
  trailAlpha: Number(cssVar("--trail-opacity")) || 0.35,
  dustHueMin: Number(cssVar("--dust-hue-min")),
  dustHueMax: Number(cssVar("--dust-hue-max")),
  dustSat:    parseFloat(cssVar("--dust-saturation")) || 25
};

// ---------------------------------------------------------------
// 4. CANVAS SETUP
// ---------------------------------------------------------------
const canvas = document.getElementById("c");
const ctx = canvas.getContext("2d");
let W, H;
let stars = [];    // big theme words: never move
let planets = [];  // small words: orbit the stars
let dust = [];     // tiny background stars
let distant = [];  // faraway background planets
let hole = null;   // the current black hole, or null

function resize() {
  const oldW = W, oldH = H;
  // draw at the screen's real pixel density so the glow stays crisp
  const dpr = Math.min(2, window.devicePixelRatio || 1);
  W = innerWidth;
  H = innerHeight;
  // everything that has a size (stars, orbits, black holes) scales with the smaller side of the screen
  K = Math.max(0.55, Math.min(1, Math.min(W, H) / 700));
  canvas.width = W * dpr;
  canvas.height = H * dpr;
  canvas.style.width = W + "px";
  canvas.style.height = H + "px";
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

  // rotating a phone or resizing the window: keep everything in the same relative place
  if (oldW && stars.length) {
    const fx = W / oldW, fy = H / oldH;
    for (const o of [...stars, ...planets, ...(hole ? [hole] : [])]) { o.x *= fx; o.y *= fy; }
    for (const p of planets) p.trail = [];
    stars.forEach(fitStar);
  }
  makeDust();
}
addEventListener("resize", resize);

const rand = (a, b) => a + Math.random() * (b - a);
const pick = arr => arr[Math.floor(Math.random() * arr.length)];
const shuffle = arr => [...arr].sort(() => Math.random() - 0.5);

// sizes that adapt to the screen (K is 1 on computers, smaller on phones)
const starSize = () => Math.round(STAR_SIZE * Math.max(0.62, K));
const planetScale = () => Math.max(0.9, K);
const orbitMin = () => 70 * Math.max(0.8, K);
const orbitMax = () => Math.max(125, 230 * K);
const clampOrbit = r => Math.min(orbitMax(), Math.max(orbitMin(), r));
const holeReach = () => HOLE_REACH * Math.max(0.65, K);
const maxPlanets = () => (W < 600 ? 24 : MAX_PLANETS);

// a tiny buzz on phones that support it (Android); ignored everywhere else
const buzz = ms => { try { navigator.vibrate?.(ms); } catch (e) { /* not supported */ } };

// keep a star's whole word on screen
function fitStar(s) {
  ctx.font = `800 ${starSize()}px ${LOOK.fontStar}`;
  ctx.letterSpacing = "4px";
  const half = ctx.measureText(s.word.toUpperCase()).width / 2 + 12;
  ctx.letterSpacing = "0px";
  s.x = Math.min(W - half, Math.max(half, s.x));
}

// ---------------------------------------------------------------
// 5. BACKGROUND: STAR DUST AND DISTANT PLANETS
// ---------------------------------------------------------------
function makeDust() {
  dust = [];
  for (let i = 0; i < DUST_COUNT; i++) {
    dust.push({
      x: rand(0, W),
      y: rand(0, H),
      r: Math.random() < 0.9 ? rand(0.3, 0.9) : rand(1, 1.6), // a few brighter ones
      hue: rand(LOOK.dustHueMin, LOOK.dustHueMax),
      alpha: rand(0.2, 0.85),
      phase: rand(0, Math.PI * 2),
      speed: rand(0.0006, 0.002)
    });
  }
  makeDistantPlanets();
}

function drawDust(t) {
  for (const d of dust) {
    const twinkle = REDUCED ? 1 : 0.6 + 0.4 * Math.sin(t * d.speed + d.phase);
    ctx.fillStyle = `hsla(${d.hue}, ${LOOK.dustSat}%, 88%, ${d.alpha * twinkle})`;
    ctx.beginPath();
    ctx.arc(d.x, d.y, d.r, 0, Math.PI * 2);
    ctx.fill();
  }
}

// a few dim, faraway planets: mostly tiny, sometimes one bigger one with a ring
function makeDistantPlanets() {
  distant = [];
  const count = Math.round(rand(DISTANT_PLANETS[0], DISTANT_PLANETS[1]));
  for (let i = 0; i < count; i++) {
    const big = Math.random() > 0.75;
    const r = big ? rand(16, 34) : rand(3, 10);
    // bigger planets stay near the left or right edge so they never sit behind the title or stars
    const x = big ? (Math.random() < 0.5 ? rand(0.04, 0.16) : rand(0.84, 0.96)) * W : rand(0.05, 0.95) * W;
    distant.push({
      x,
      y: rand(0.08, 0.92) * H,
      r,
      hue: rand(0, 360),
      sat: rand(15, 40),
      alpha: rand(0.35, 0.7),
      light: rand(0, Math.PI * 2),              // which side the sunlight comes from
      ring: r > 14 && Math.random() < 0.6,
      tilt: rand(-0.6, 0.6)
    });
  }
}

function drawDistantPlanets() {
  for (const p of distant) {
    ctx.globalAlpha = p.alpha;
    const lx = p.x + Math.cos(p.light) * p.r * 0.5;   // lit spot
    const ly = p.y + Math.sin(p.light) * p.r * 0.5;

    if (p.ring) drawRing(p, Math.PI, Math.PI * 2);    // back half of the ring

    // the sphere: bright where the light hits, falling into darkness on the far side
    const body = ctx.createRadialGradient(lx, ly, p.r * 0.1, p.x, p.y, p.r);
    body.addColorStop(0, `hsl(${p.hue}, ${p.sat}%, 55%)`);
    body.addColorStop(0.6, `hsl(${p.hue}, ${p.sat}%, 25%)`);
    body.addColorStop(1, `hsl(${p.hue}, ${p.sat}%, 6%)`);
    ctx.fillStyle = body;
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fill();

    if (p.ring) drawRing(p, 0, Math.PI);              // front half of the ring
  }
  ctx.globalAlpha = 1;
}

function drawRing(p, from, to) {
  ctx.strokeStyle = `hsla(${p.hue}, ${p.sat}%, 70%, 0.45)`;
  ctx.lineWidth = Math.max(1, p.r * 0.12);
  ctx.beginPath();
  ctx.ellipse(p.x, p.y, p.r * 1.9, p.r * 0.5, p.tilt, from, to);
  ctx.stroke();
}

// ---------------------------------------------------------------
// 6. STARS AND PLANETS
// ---------------------------------------------------------------
// the star that pulls hardest on a point
function strongestStar(x, y) {
  let best = null, bestPull = 0;
  for (const s of stars) {
    const pull = s.mass / ((s.x - x) ** 2 + (s.y - y) ** 2 + SOFT);
    if (pull > bestPull) { bestPull = pull; best = s; }
  }
  return best;
}

// roll the dice for what kind of word comes next: a color, a stray, or a word from the theme
function rollKind() {
  const r = Math.random();
  if (r < COLOR_CHANCE) return "color";
  if (r < COLOR_CHANCE + STRAY_CHANCE) return "stray";
  return "theme";
}

// choose a word of that kind, avoiding words already on screen when possible
function wordFor(star, kind) {
  const onScreen = new Set(planets.map(p => p.word));
  const pool = kind === "color" ? Object.keys(COLORS)
             : kind === "stray" ? STRAY
             : THEMES[star.word];
  const fresh = pool.filter(w => !onScreen.has(w));
  return pick(fresh.length ? fresh : pool);
}

// speed needed for a circular orbit at distance r from a star
const orbitSpeed = (star, r) => Math.sqrt(G * star.mass * r / (r * r + SOFT));

// add a planet already moving in a circle around the nearest star
function addPlanet(x, y, kind = rollKind()) {
  const home = strongestStar(x, y);           // the star this planet starts with
  const word = wordFor(home, kind);
  const size = rand(PLANET_MIN, PLANET_MAX) * planetScale();

  // color words wear their own color; everything else gets a random hue
  const [hue, sat, lit] = kind === "color"
    ? COLORS[word]
    : [Math.floor(rand(0, 360)), LOOK.planetSat, LOOK.planetLit];

  ctx.font = `700 ${size}px ${LOOK.fontPlanet}`;
  const w = ctx.measureText(word).width;      // used for clicking on it

  const dx = x - home.x, dy = y - home.y;
  const r = Math.hypot(dx, dy) || 1;
  const speed = orbitSpeed(home, r);
  const dir = Math.random() < 0.5 ? 1 : -1;   // clockwise or counter-clockwise

  const p = {
    word, kind, size, hue, sat, lit, w, x, y, dir,
    glow: 0,                                   // 0 = normal, 1 = fully lit (held or selected)
    vx: (-dy / r) * speed * dir,
    vy: (dx / r) * speed * dir,
    home,                                      // which star it belongs to
    stray: kind !== "theme",                   // strays and colors can be captured by other stars
    orbitR: clampOrbit(r),                     // the distance it likes to orbit at
    freeT: 0,                                  // countdown of freedom after a throw
    trail: []                                  // recent positions, for the trail
  };
  planets.push(p);
  if (planets.length > maxPlanets()) planets.shift();
  return p;
}

// drop a new word somewhere around a star (used by Enter and at the start)
function addPlanetNear(star, kind) {
  const a = rand(0, Math.PI * 2), r = rand(orbitMin() + 10, orbitMax() - 20);
  return addPlanet(star.x + Math.cos(a) * r, star.y + Math.sin(a) * r, kind);
}

function restart() {
  stars = [];
  planets = [];
  selected = null;

  // pick STAR_COUNT random themes
  const names = shuffle(STAR_WORDS).slice(0, STAR_COUNT);
  if (H > W * 1.2) {
    // tall phone screen: stars stacked top, middle and bottom, each nudged left or right at random
    names.forEach((word, i) => {
      stars.push({ word, mass: 50, phase: rand(0, Math.PI * 2),
                   x: W / 2 + rand(-0.14, 0.14) * W, y: H * (0.24 + i * 0.26) });
    });
  } else {
    // wide screen: spread evenly around the middle, the whole arrangement turned at random
    const R = Math.min(W, H) * 0.28;
    const turn = rand(0, Math.PI * 2);
    names.forEach((word, i) => {
      const a = turn + i * (Math.PI * 2 / STAR_COUNT);
      stars.push({ word, mass: 50, phase: rand(0, Math.PI * 2),
                   x: W / 2 + Math.cos(a) * R * 1.3, y: H / 2 + Math.sin(a) * R });
    });
  }
  stars.forEach(fitStar);

  // scatter the first planets near random stars; the first few are always colors
  const count = W < 600 ? 10 : START_PLANETS;
  for (let i = 0; i < count; i++) {
    addPlanetNear(pick(stars), i < START_COLORS ? "color" : rollKind());
  }
}

// ---------------------------------------------------------------
// 6b. BLACK HOLES
// ---------------------------------------------------------------
let nextHoleAt = Infinity;   // time (ms) when the next black hole may appear

// screen areas a black hole must not cover: the buttons and the controls panel
function blocked(x, y) {
  for (const el of [controls, hud]) {
    if (el.hidden || !el.classList.contains("shown")) continue;
    const r = el.getBoundingClientRect(), m = 60;
    if (x > r.left - m && x < r.right + m && y > r.top - m && y < r.bottom + m) return true;
  }
  return false;
}

// find a spot near an edge, far from the stars, and not under the controls
function spawnHole(t) {
  let best = null, bestGap = -1, bestSide = 0;
  for (let tries = 0; tries < 30; tries++) {
    const inset = rand(60, 110) * Math.max(0.7, K);
    const side = Math.floor(rand(0, 4));                       // 0 top, 1 right, 2 bottom, 3 left
    const x = side === 1 ? W - inset : side === 3 ? inset : rand(0.12, 0.88) * W;
    const y = side === 0 ? inset : side === 2 ? H - inset : rand(0.15, 0.85) * H;
    if (blocked(x, y)) continue;                               // leave the buttons and panel alone
    const gap = Math.min(...stars.map(s => Math.hypot(s.x - x, s.y - y)));
    if (gap > bestGap) { best = { x, y }; bestGap = gap; bestSide = side; }
    if (gap >= HOLE_STAR_GAP * Math.max(0.55, K)) break;      // good enough
  }
  if (!best) { nextHoleAt = t + 2000; return; }               // nowhere good: try again soon
  hole = {
    x: best.x, y: best.y,
    r: rand(HOLE_SIZE[0], HOLE_SIZE[1]) * Math.max(0.75, K),
    born: t,
    dies: t + rand(HOLE_LIFE[0], HOLE_LIFE[1]),
    alpha: 0,
    spin: rand(0, Math.PI * 2),
    flash: 0                                                   // brightens when it swallows a word
  };
  announce(`A black hole has opened near the ${["top", "right", "bottom", "left"][bestSide]} edge.`);
}

function updateHole(t) {
  if (!hole) {
    if (t > nextHoleAt) spawnHole(t);
    return;
  }
  // fade in after it's born, fade out before it dies
  const fadeIn = (t - hole.born) / HOLE_FADE;
  const fadeOut = (hole.dies - t) / HOLE_FADE;
  hole.alpha = Math.max(0, Math.min(1, fadeIn, fadeOut));
  hole.spin += 0.01 * DT;
  hole.flash *= 0.94;
  if (t > hole.dies) {
    hole = null;
    nextHoleAt = t + rand(HOLE_GAP[0], HOLE_GAP[1]);
  }
}

// a swallowed word spirals inward, shrinking and fading, then is removed
function swallow(p, t) {
  const dx = p.x - hole.x, dy = p.y - hole.y;
  p.dying = {
    start: t,
    angle: Math.atan2(dy, dx),
    dist: Math.hypot(dx, dy),
    dir: Math.sign(dx * p.vy - dy * p.vx) || 1,
    hole
  };
  if (hovered === p) hovered = null;
  if (selected === p) selected = null;
  playSwallow();
  buzz(30);
  announce(`"${p.word}" fell into the black hole.`);
}

function updateDying(p, t) {
  const d = p.dying;
  const k = Math.min(1, (t - d.start) / SWALLOW_TIME);   // 0 → 1 over the swallow
  d.angle += (0.08 + 0.25 * k) * d.dir * DT;             // spins faster as it falls in
  const r = d.dist * (1 - k) ** 1.5;
  p.x = d.hole.x + Math.cos(d.angle) * r;
  p.y = d.hole.y + Math.sin(d.angle) * r;
  p.scale = 1 - k;                                       // shrinks to nothing
  if (k >= 1) {
    p.gone = true;
    d.hole.flash = 1;                                    // the black hole flares as it feeds
  }
}

// ---------------------------------------------------------------
// 7. PHYSICS: every planet belongs to one star
// ---------------------------------------------------------------
function update(t) {
  updateHole(t);

  for (const p of planets) {
    if (p.dying) { updateDying(p, t); continue; }
    if (p === dragging) { remember(p); continue; }

    // (a) gravity: full pull from its home star, only a weak pull from the others
    for (const s of stars) {
      const dx = s.x - p.x, dy = s.y - p.y;
      const d2 = dx * dx + dy * dy + SOFT;
      const d = Math.sqrt(d2);
      const force = G * s.mass / d2 * (s === p.home ? 1 : OTHER_PULL);
      p.vx += (dx / d) * force * DT;
      p.vy += (dy / d) * force * DT;
    }

    // (b) strays and colors have no theme, so another star can capture one that flies close
    if (p.stray) {
      const dHome = Math.hypot(p.x - p.home.x, p.y - p.home.y);
      for (const s of stars) {
        const d = Math.hypot(p.x - s.x, p.y - s.y);
        if (s !== p.home && d < dHome * CAPTURE_RATIO && d < 160 * Math.max(0.7, K)) {
          p.home = s;
          p.orbitR = clampOrbit(d);
          if (p.kind === "color") announce(`"${p.word}" now orbits ${s.word}.`);
        }
      }
    }

    // (c) belonging: ease the planet toward a calm circular orbit around its home star
    const h = p.home;
    const rx = p.x - h.x, ry = p.y - h.y;
    const r = Math.hypot(rx, ry) || 1;
    const spin = Math.sign(rx * p.vy - ry * p.vx) || p.dir;  // keep its current direction
    const v = orbitSpeed(h, r);
    const targetVx = (-ry / r) * v * spin;
    const targetVy = (rx / r) * v * spin;
    let settle = p.freeT > 0 ? SETTLE_THROWN : SETTLE;

    // (c2) black hole: inside its reach, it pulls hard and the word stops wanting to go home
    if (hole && hole.alpha > 0.2) {
      const hx = hole.x - p.x, hy = hole.y - p.y;
      const hd = Math.hypot(hx, hy) || 1;
      const reach = holeReach();
      if (hd < reach) {
        const pull = HOLE_STRENGTH * hole.alpha / (hd * hd + 400);
        p.vx += (hx / hd) * pull * DT;
        p.vy += (hy / hd) * pull * DT;
        settle *= hd / reach;                           // weaker "homing" the closer it gets
      }
      if (hd < hole.r * HOLE_CATCH) { swallow(p, t); continue; }
    }

    p.vx += (targetVx - p.vx) * settle * DT;
    p.vy += (targetVy - p.vy) * settle * DT;
    if (p.freeT > 0) p.freeT -= DT;

    // (d) a soft spring pulls it back toward its favorite orbit distance
    const spring = -(r - p.orbitR) * BAND_PULL;
    p.vx += (rx / r) * spring * DT;
    p.vy += (ry / r) * spring * DT;

    // (e) speed limit, then move
    const sp = Math.hypot(p.vx, p.vy);
    if (sp > MAX_SPEED) { p.vx *= MAX_SPEED / sp; p.vy *= MAX_SPEED / sp; }
    p.x += p.vx * DT;
    p.y += p.vy * DT;

    // (f) bounce softly off the screen edges
    //     (on phones the "top" is just below the button row, so words never hide under the buttons)
    const top = W < 600 ? 76 : 0;
    if (p.x < 0 || p.x > W) { p.vx *= -0.6; p.x = Math.max(0, Math.min(W, p.x)); }
    if (p.y < top || p.y > H) { p.vy *= -0.6; p.y = Math.max(top, Math.min(H, p.y)); }

    remember(p);
  }

  planets = planets.filter(p => !p.gone);   // remove words the black hole has finished eating
}

// store where the planet is and how fast it's going, for its trail
function remember(p) {
  p.trail.push({ x: p.x, y: p.y, speed: Math.hypot(p.vx, p.vy) });
  if (p.trail.length > TRAIL_LENGTH) p.trail.shift();
}

// ---------------------------------------------------------------
// 8. SOUND: a low hum from the black hole (Web Audio API)
// ---------------------------------------------------------------
// Browsers only allow sound after the visitor clicks or presses a key,
// so the sound system is built the first time Begin is pressed.
const sound = { ctx: null, master: null, hum: null, filter: null, on: true };

function initSound() {
  if (sound.ctx) { sound.ctx.resume(); return; }
  const AC = window.AudioContext || window.webkitAudioContext;
  if (!AC) return;                                   // very old browser: no sound, everything else works
  const ac = new AC();

  const master = ac.createGain();                    // the volume knob for everything
  master.gain.value = sound.on ? 1 : 0;
  master.connect(ac.destination);

  // the hum: three low tones, slightly out of tune with each other so they "beat" and throb
  const hum = ac.createGain();                       // hum volume (changed every frame)
  hum.gain.value = 0;
  const filter = ac.createBiquadFilter();            // muffles the hum; opens up as words get close
  filter.type = "lowpass";
  filter.frequency.value = 220;
  hum.connect(filter);
  filter.connect(master);

  for (const [freq, level, type] of [[55, 1, "sine"], [82.7, 0.45, "sine"], [110.4, 0.3, "triangle"]]) {
    const osc = ac.createOscillator();
    osc.type = type;
    osc.frequency.value = freq;
    const g = ac.createGain();
    g.gain.value = level;
    osc.connect(g);
    g.connect(hum);
    osc.start();
  }

  Object.assign(sound, { ctx: ac, master, hum, filter });
}

// every frame: the hum follows the black hole's fade and how close the nearest word is
function updateSound() {
  if (!sound.ctx) return;
  let target = 0, closeness = 0;
  if (hole && mode === "playing" && !paused) {
    for (const p of planets) {
      const d = Math.hypot(p.x - hole.x, p.y - hole.y);
      closeness = Math.max(closeness, 1 - d / (holeReach() * 1.4)); // heard from a bit beyond its reach
    }
    closeness = Math.max(0, closeness);
    target = hole.alpha * skyAlpha * (HUM_BASE + HUM_NEAR * closeness * closeness);
  }
  const now = sound.ctx.currentTime;
  sound.hum.gain.setTargetAtTime(target, now, 0.12);                   // glide, don't jump
  sound.filter.frequency.setTargetAtTime(220 + 500 * closeness, now, 0.12);
}

// a deep falling "whoomp" when a word is swallowed
function playSwallow() {
  if (!sound.ctx || !sound.on) return;
  const ac = sound.ctx, now = ac.currentTime;
  const osc = ac.createOscillator();
  const g = ac.createGain();
  osc.type = "sine";
  osc.frequency.setValueAtTime(180, now);
  osc.frequency.exponentialRampToValueAtTime(32, now + 1.0);           // pitch falls, like falling in
  g.gain.setValueAtTime(0.0001, now);
  g.gain.exponentialRampToValueAtTime(0.45, now + 0.04);
  g.gain.exponentialRampToValueAtTime(0.0001, now + 1.1);
  osc.connect(g);
  g.connect(sound.master);
  osc.start(now);
  osc.stop(now + 1.2);
}

function setSound(on) {
  sound.on = on;
  if (sound.master) sound.master.gain.setTargetAtTime(on ? 1 : 0, sound.ctx.currentTime, 0.05);
  soundButton.setAttribute("aria-pressed", String(on));
  soundButton.querySelector(".label").textContent = on ? "Sound on" : "Sound off";
  soundButton.querySelector(".icon").textContent = on ? "♪" : "×";
}

// ---------------------------------------------------------------
// 9. DRAWING
// ---------------------------------------------------------------
function drawStar(s, t) {
  const pulse = REDUCED ? 1 : 1 + 0.07 * Math.sin(t * 0.0015 + s.phase); // slow "breathing"

  // soft halo of light behind the word
  const R = 120 * Math.max(0.65, K) * pulse;
  const halo = ctx.createRadialGradient(s.x, s.y, 0, s.x, s.y, R);
  halo.addColorStop(0, LOOK.starHalo);
  halo.addColorStop(1, "rgba(0, 0, 0, 0)");
  ctx.fillStyle = halo;
  ctx.beginPath();
  ctx.arc(s.x, s.y, R, 0, Math.PI * 2);
  ctx.fill();

  // the word in capitals, drawn twice with a glow: a wide soft pass, then a tight bright pass
  const word = s.word.toUpperCase();
  ctx.font = `800 ${starSize()}px ${LOOK.fontStar}`;
  ctx.letterSpacing = "4px";
  ctx.fillStyle = LOOK.starWord;
  ctx.shadowColor = LOOK.starGlow;
  ctx.shadowBlur = 30 * pulse;
  ctx.fillText(word, s.x, s.y);
  ctx.shadowBlur = 8;
  ctx.fillText(word, s.x, s.y);
  ctx.shadowBlur = 0;
  ctx.letterSpacing = "0px";
}

// a planet's color right now: same hue, brighter and more vivid the more it glows
function planetColor(p) {
  const grey = p.sat === 0;                                     // white and black stay colorless
  const activeSat = grey ? 0 : LOOK.activeSat;
  const activeLit = grey ? Math.min(100, p.lit + 25) : Math.max(p.lit, LOOK.activeLit);
  const sat = p.sat + (activeSat - p.sat) * p.glow;
  const lit = p.lit + (activeLit - p.lit) * p.glow;
  return `hsl(${p.hue}, ${sat}%, ${lit}%)`;
}

// a faint line through the planet's recent positions.
// each piece is only as visible as the planet was fast at that moment,
// so calm orbits leave nothing and slingshots leave a streak.
function drawTrail(p) {
  if (p.dying) return;               // no trail while falling into a black hole
  const n = p.trail.length;
  ctx.strokeStyle = planetColor(p);
  ctx.lineWidth = 1.5;
  ctx.lineCap = "round";
  for (let i = 1; i < n; i++) {
    const a = p.trail[i - 1], b = p.trail[i];
    const fast = Math.min(1, Math.max(0, (b.speed - TRAIL_MIN_SPEED) / TRAIL_FULL_SPEED));
    if (fast === 0) continue;
    ctx.globalAlpha = skyAlpha * LOOK.trailAlpha * fast * (i / n); // older pieces fade out
    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.stroke();
  }
  ctx.globalAlpha = 1;
}

function drawPlanet(p) {
  const color = planetColor(p);
  const dark = p.lit < 30;                                       // "black" needs a light outline
  const shrink = p.scale ?? 1;                                   // shrinks while being swallowed
  const scale = shrink * (1 + 0.22 * (p.lift || 0));             // grows a little while held, so it peeks out from under a finger
  ctx.save();
  ctx.translate(p.x, p.y);
  ctx.scale(scale, scale);
  ctx.globalAlpha *= Math.min(1, shrink * 1.5);
  ctx.font = `700 ${p.size}px ${LOOK.fontPlanet}`;
  ctx.shadowColor = dark ? "rgba(255, 255, 255, 0.55)" : color; // a glow in the planet's own color...
  ctx.shadowBlur = 6 + 14 * p.glow;                              // ...that grows while you hold it
  if (dark) {
    ctx.strokeStyle = "rgba(255, 255, 255, 0.6)";
    ctx.lineWidth = 2;
    ctx.strokeText(p.word, 0, 0);
  }
  ctx.fillStyle = color;
  ctx.fillText(p.word, 0, 0);

  // keyboard selection: a clear ring around the chosen word
  if (p === selected) {
    ctx.shadowBlur = 0;
    ctx.strokeStyle = "rgba(255, 255, 255, 0.9)";
    ctx.lineWidth = 2;
    ctx.setLineDash([5, 4]);
    ctx.beginPath();
    ctx.roundRect(-p.w / 2 - 10, -p.size / 2 - 8, p.w + 20, p.size + 16, 10);
    ctx.stroke();
    ctx.setLineDash([]);
  }
  ctx.restore();
}

// the black hole: a faint warm haze, a tilted glowing disk that swirls,
// a pure black center, then the front of the disk passing in front of it
function drawHole() {
  if (!hole) return;
  const { x, y, r } = hole;
  const a = hole.alpha * skyAlpha;
  const glow = 1 + hole.flash * 1.5;

  ctx.save();
  ctx.globalAlpha = a;

  // faint haze of light bent around it
  const haze = ctx.createRadialGradient(x, y, r, x, y, r * 5);
  haze.addColorStop(0, `rgba(255, 170, 90, ${0.16 * glow})`);
  haze.addColorStop(1, "rgba(0, 0, 0, 0)");
  ctx.fillStyle = haze;
  ctx.beginPath();
  ctx.arc(x, y, r * 5, 0, Math.PI * 2);
  ctx.fill();

  // the disk's color swirls around it (conic gradient, if the browser supports it)
  const diskColor = () => {
    if (!ctx.createConicGradient) return "rgba(255, 180, 100, 0.8)";
    const g = ctx.createConicGradient(hole.spin, x, y);
    g.addColorStop(0, "rgba(255, 240, 210, 0.95)");
    g.addColorStop(0.25, "rgba(255, 150, 60, 0.55)");
    g.addColorStop(0.5, "rgba(255, 220, 170, 0.9)");
    g.addColorStop(0.75, "rgba(220, 110, 40, 0.5)");
    g.addColorStop(1, "rgba(255, 240, 210, 0.95)");
    return g;
  };
  const disk = (from, to) => {
    ctx.strokeStyle = diskColor();
    ctx.lineWidth = r * 0.5;
    ctx.shadowColor = "rgba(255, 170, 90, 0.9)";
    ctx.shadowBlur = 18 * glow;
    ctx.beginPath();
    ctx.ellipse(x, y, r * 2.3, r * 0.7, -0.25, from, to);
    ctx.stroke();
    ctx.shadowBlur = 0;
  };

  disk(Math.PI, Math.PI * 2);                 // back half of the disk

  // thin bright ring right at the edge of the darkness
  ctx.strokeStyle = `rgba(255, 225, 180, ${0.7 * glow})`;
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(x, y, r * 1.08, 0, Math.PI * 2);
  ctx.stroke();

  // the event horizon: nothing comes back from here
  ctx.fillStyle = "#000";
  ctx.beginPath();
  ctx.arc(x, y, r, 0, Math.PI * 2);
  ctx.fill();

  disk(0, Math.PI);                           // front half of the disk, in front of the darkness

  ctx.restore();
}

// each frame, ease every planet's glow toward its target, so changes fade instead of snapping
function updateGlow() {
  for (const p of planets) {
    const target = p === dragging || p === selected ? 1 : p === hovered ? LOOK.hoverAmt : 0;
    p.glow += (target - p.glow) * 0.18;
    p.lift = (p.lift || 0) + ((p === dragging ? 1 : 0) - (p.lift || 0)) * 0.25;
  }
}

// a small ring that spreads out where you tap or click to add a word (feedback for fingers)
let ripples = [];
function addRipple(x, y) { ripples.push({ x, y, t: clock }); }
function drawRipples() {
  ripples = ripples.filter(r => clock - r.t < 500);
  for (const r of ripples) {
    const k = (clock - r.t) / 500;                 // 0 → 1 over half a second
    ctx.strokeStyle = `rgba(219, 232, 255, ${0.6 * (1 - k)})`;
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.arc(r.x, r.y, 8 + 36 * k, 0, Math.PI * 2);
    ctx.stroke();
  }
}

function draw(t) {
  ctx.clearRect(0, 0, W, H); // clear to transparent so the CSS sky shows through
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";

  drawDust(t);                             // the dust is always there, even on the title screen
  drawDistantPlanets();                    // so are the faraway planets
  drawHole();

  ctx.globalAlpha = skyAlpha;              // stars and planets fade in after Begin
  for (const p of planets) drawTrail(p);   // trails go underneath everything else
  ctx.globalAlpha = skyAlpha;
  for (const s of stars) drawStar(s, t);
  for (const p of planets) drawPlanet(p);
  ctx.globalAlpha = 1;
  drawRipples();
}

// ---------------------------------------------------------------
// 10. MOUSE AND TOUCH
// ---------------------------------------------------------------
let dragging = null, last = null, down = null;
let hovered = null;   // the planet under the pointer, if any
let pointer = null;   // where the mouse is ({x, y}), or null when it's off the page
let selected = null;  // the planet chosen with the keyboard, if any

// pick the cursor: closed hand while holding, open hand over a planet, arrow otherwise
function updateCursor() {
  hovered = !dragging && pointer && !paused ? hitPlanet(pointer.x, pointer.y) : null;
  canvas.classList.toggle("grabbing", !!dragging);
  canvas.classList.toggle("can-grab", !dragging && !!hovered);
}

function hitPlanet(x, y) {
  for (let i = planets.length - 1; i >= 0; i--) {
    const p = planets[i];
    if (p.dying) continue;                 // can't grab a word that's falling in
    if (Math.abs(p.x - x) < p.w / 2 + HIT_PAD && Math.abs(p.y - y) < p.size / 2 + HIT_PAD) return p;
  }
  return null;
}

canvas.addEventListener("pointerdown", e => {
  if (mode !== "playing" || paused) return;
  selected = null;                         // using the mouse clears the keyboard selection
  down = { x: e.clientX, y: e.clientY };
  dragging = hitPlanet(e.clientX, e.clientY);
  last = { x: e.clientX, y: e.clientY };
  if (dragging) {
    canvas.setPointerCapture(e.pointerId);  // keep holding even if the pointer leaves the window
    buzz(8);                                // a tiny tap of feedback on phones
  }
  updateCursor();
});

canvas.addEventListener("pointermove", e => {
  pointer = { x: e.clientX, y: e.clientY };
  if (!dragging) return;
  // remember how fast you're moving it, so letting go throws it
  dragging.vx = (e.clientX - last.x) * 0.5;
  dragging.vy = (e.clientY - last.y) * 0.5;
  dragging.x = e.clientX;
  dragging.y = e.clientY;
  last = { x: e.clientX, y: e.clientY };
});

canvas.addEventListener("pointerup", e => {
  // a click or tap (not a drag) on empty space adds a word near the nearest star.
  // fingers wobble more than mice, so a tap may move a little further and still count
  const slop = e.pointerType === "touch" ? 12 : 5;
  if (!dragging && down && Math.hypot(e.clientX - down.x, e.clientY - down.y) < slop) {
    addPlanet(e.clientX, e.clientY);
    addRipple(e.clientX, e.clientY);
  }
  if (dragging) dragging.freeT = THROW_FREEDOM; // let the throw fly before it settles
  dragging = null;
  down = null;
  updateCursor();
});

// if the browser interrupts a drag (e.g. a phone notification), let go cleanly
canvas.addEventListener("pointercancel", () => {
  dragging = null;
  down = null;
  updateCursor();
});

// mouse left the page: no hover
canvas.addEventListener("pointerleave", () => {
  pointer = null;
  updateCursor();
});

// ---------------------------------------------------------------
// 11. KEYBOARD
// ---------------------------------------------------------------
// While the sky (canvas) has keyboard focus:
//   Tab / Shift+Tab  choose the next / previous word (past the last one, Tab moves on to the buttons)
//   Arrow keys       throw the chosen word (hold two arrows for a diagonal)
//   Enter            add a new word near the chosen word's star
//   Escape           let go of the chosen word
// Anywhere while playing:  Space or P = pause,  M = sound,  R = back to the title screen
const held = new Set();     // arrow keys currently held down
const ARROWS = { ArrowUp: [0, -1], ArrowDown: [0, 1], ArrowLeft: [-1, 0], ArrowRight: [1, 0] };

function describe(p) {
  return `"${p.word}", orbiting ${p.home.word}. Use the arrow keys to throw it.`;
}

function selectStep(step) {
  const list = planets.filter(p => !p.dying);
  if (!list.length) return false;
  let i = selected ? list.indexOf(selected) + step : (step > 0 ? 0 : list.length - 1);
  if (i < 0 || i >= list.length) return false;   // past the end: let Tab leave the sky
  selected = list[i];
  announce(describe(selected));
  return true;
}

// only choose a word automatically when the sky was reached with the keyboard,
// not when someone clicks it with the mouse
canvas.addEventListener("focus", () => {
  if (mode === "playing" && !selected && canvas.matches(":focus-visible")) selectStep(1);
});

canvas.addEventListener("blur", () => {
  selected = null;
  held.clear();
});

canvas.addEventListener("keydown", e => {
  if (mode !== "playing" || paused) return;

  if (e.key === "Tab") {
    if (selectStep(e.shiftKey ? -1 : 1)) e.preventDefault();  // otherwise focus moves on normally
    else selected = null;
    return;
  }

  if (ARROWS[e.key]) {
    e.preventDefault();
    held.add(e.key);
    if (e.repeat || !selected) return;
    let dx = 0, dy = 0;
    for (const k of held) { dx += ARROWS[k][0]; dy += ARROWS[k][1]; }
    const len = Math.hypot(dx, dy) || 1;
    selected.vx = (dx / len) * KEY_THROW;
    selected.vy = (dy / len) * KEY_THROW;
    selected.freeT = THROW_FREEDOM;
    return;
  }

  if (e.key === "Enter") {
    e.preventDefault();
    const star = selected ? selected.home : pick(stars);
    const p = addPlanetNear(star);
    announce(`Added "${p.word}" near ${star.word}.`);
    return;
  }

  if (e.key === "Escape") {
    selected = null;
    announce("No word chosen.");
  }
});

canvas.addEventListener("keyup", e => held.delete(e.key));

// keys that work anywhere
addEventListener("keydown", e => {
  const onButton = e.target instanceof HTMLButtonElement;
  const key = e.key.toLowerCase();

  if (mode === "title") {
    if (e.key === "Enter" && !onButton) begin();
    return;
  }
  if (key === "r") showTitle();
  else if (key === "p" || (e.key === " " && !onButton)) { e.preventDefault(); togglePause(); }
  else if (key === "m") setSound(!sound.on);
});

// screen-reader announcements (a hidden "live region" that reads out new text)
const announcer = document.getElementById("announce");
function announce(text) {
  announcer.textContent = "";
  requestAnimationFrame(() => { announcer.textContent = text; });
}

// ---------------------------------------------------------------
// 12. TITLE SCREEN ↔ PLAYING, PAUSE
// ---------------------------------------------------------------
const intro = document.getElementById("intro");
const beginButton = document.getElementById("begin");
const hud = document.getElementById("hud");
const controls = document.getElementById("controls");
const pauseButton = document.getElementById("pause");
const soundButton = document.getElementById("sound");
const pausedLabel = document.getElementById("paused-label");
const helpButton = document.getElementById("help");
const restartButton = document.getElementById("restart");
let helpOpen = true;   // is the controls reminder showing?

let mode = "title";    // "title" or "playing"
let paused = false;
let skyAlpha = 0;      // how visible the stars and planets are (0 → 1)
const SKY_FADE = 0.02; // per frame: about 1 second to fade the sky in or out

// the sky's own clock: it stops while paused, so black holes and swallows wait too
let clock = 0, lastFrame = null;

function begin() {
  if (mode === "playing") return;
  mode = "playing";
  setPaused(false);
  restart();                          // a brand-new set of stars and planets
  hole = null;
  nextHoleAt = clock + rand(HOLE_FIRST[0], HOLE_FIRST[1]);
  initSound();                        // allowed now: the visitor just clicked or pressed a key
  intro.classList.add("faded");       // title fades into the sky (CSS transition)
  intro.inert = true;                 // its hidden button can't be reached with Tab
  hud.hidden = false;
  controls.hidden = false;
  requestAnimationFrame(() => {       // controls fade in
    setHelp(W >= 600);                // the reminder starts open on computers, closed on phones (tap ? to open)
    controls.classList.add("shown");
  });
  canvas.focus({ preventScroll: true });
  announce("The sky is open. Press Tab to choose a word.");
}

function showTitle() {
  mode = "title";
  setPaused(false);
  dragging = null;
  down = null;
  hovered = null;
  selected = null;
  intro.inert = false;
  intro.classList.remove("faded");    // title fades back in
  hud.classList.remove("shown");      // corner reminder and buttons fade out
  controls.classList.remove("shown");
  beginButton.focus({ preventScroll: true });
  // the stars and planets fade out in loop(), then get cleared
}

function setPaused(value) {
  paused = value;
  pauseButton.setAttribute("aria-pressed", String(paused));
  pauseButton.querySelector(".label").textContent = paused ? "Resume" : "Pause";
  pauseButton.querySelector(".icon").textContent = paused ? "▶" : "❚❚";
  pausedLabel.classList.toggle("shown", paused && mode === "playing");
  if (paused) { dragging = null; down = null; }
}

function setHelp(open) {
  helpOpen = open;
  helpButton.setAttribute("aria-expanded", String(open));
  hud.classList.toggle("shown", open && mode === "playing");
}

function togglePause() {
  if (mode !== "playing") return;
  setPaused(!paused);
  announce(paused ? "Paused." : "Resumed.");
}

beginButton.addEventListener("click", begin);
pauseButton.addEventListener("click", togglePause);
soundButton.addEventListener("click", () => setSound(!sound.on));
helpButton.addEventListener("click", () => setHelp(!helpOpen));
restartButton.addEventListener("click", showTitle);

// on small screens, "How it works" starts folded so Begin is close at hand
if (innerWidth < 600) document.getElementById("how").open = false;

// ---------------------------------------------------------------
// 13. START (after the fonts load, so words are measured correctly)
// ---------------------------------------------------------------
function loop(now) {
  const step = lastFrame === null ? 16 : Math.min(100, now - lastFrame);
  lastFrame = now;
  if (!(mode === "playing" && paused)) clock += step;   // pausing stops the sky's clock

  if (mode === "playing") {
    skyAlpha = Math.min(1, skyAlpha + SKY_FADE);
    if (!paused) update(clock);
    if (selected && (selected.dying || !planets.includes(selected))) selected = null;
    updateCursor();   // planets move under a still mouse, so check hover every frame
  } else {
    skyAlpha = Math.max(0, skyAlpha - SKY_FADE);
    if (skyAlpha === 0 && stars.length) {   // fully faded: completely reset
      stars = [];
      planets = [];
      hole = null;
      nextHoleAt = Infinity;
      makeDust();                           // even the background specks and distant planets are new
      hud.hidden = true;
      controls.hidden = true;
    }
    canvas.classList.remove("can-grab", "grabbing");
  }
  updateGlow();
  updateSound();
  draw(clock);
  requestAnimationFrame(loop);
}

resize();
const fontsLoaded = Promise.all([
  document.fonts.load(`800 ${STAR_SIZE}px ${LOOK.fontStar}`),
  document.fonts.load(`700 22px ${LOOK.fontPlanet}`)
]);
const timeout = new Promise(resolve => setTimeout(resolve, 2000)); // don't wait forever offline
Promise.race([fontsLoaded, timeout])
  .catch(() => {})
  .then(() => requestAnimationFrame(loop));
