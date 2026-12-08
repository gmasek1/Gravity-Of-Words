# The Gravity of Words

*Feel the weight of your memories.*

A generative word-poem set in deep space. Each visit picks three personal themes, like *home*, *mother*, *time* or *family*, and turns them into glowing stars. Smaller words, the details that belong to those themes (*porch*, *humming*, *clock*), orbit them like planets, each in its own color. Stray words and color words belong to no star, so the visitor decides where they go. Now and then a black hole opens at the edge of space, and anything thrown into it is gone for good.

**Status:** draft 8 (works on desktop and on phones about 390–430px wide).

## How to use it
- The **title screen** explains the controls and how the sky works. *The Gravity* and *Words* drift as if weightless, while *of* sits still, carved into an asteroid. Press **Begin** (or Enter) and the title fades into the sky.
- **Hover** over a word: the cursor becomes an open hand and the word brightens slightly.
- **Drag** a word and let go to throw it. While you hold it, the cursor is a closed hand and the word glows a brighter version of its own color.
- **Click** empty space to add a word near the nearest star.
- **Color words** (red, blue, gold, black…) are drawn in their own color and belong to no star. Throw one close to the star whose memory it matches, and that star captures it.
- Every so often a **black hole** opens near the edge of the screen, out of the shadows. You hear a low hum that grows louder as words get close. Throw a word into it and the word spirals in, shrinks and disappears with a deep "whoomp".
- **Pause**, **Sound**, **Help (?)** and **Restart (↺)** buttons sit in the top-right corner. Help shows or hides the controls reminder; Restart returns to the title screen.
- Press **R** to fully reset and return to the title screen. The next Begin creates a brand-new sky.
- A reminder of the controls stays in the bottom-left corner while you play.

### Keyboard
| Key | Action |
|---|---|
| Tab / Shift+Tab | choose the next / previous word (after the last word, Tab moves on to the buttons) |
| Arrow keys | throw the chosen word (hold two arrows for a diagonal) |
| Enter | add a new word near the chosen word's star (on the title screen: Begin) |
| Escape | let go of the chosen word |
| Space or P | pause / resume |
| M | sound on / off |
| R | back to the title screen |

## On phones
The same files adapt to phones (tested at 390×844 and 430×932, with touch). The mobile version isn't a copy of the desktop one: it's laid out for a small screen and a finger.

| | Desktop | Phone |
|---|---|---|
| **Title** | one line: THE GRAVITY · of · WORDS | stacked in three lines, sized to the screen width (18vw) |
| **Instructions** | two columns, plus a keyboard row | one column with touch wording ("Tap", "Touch and drag"). "How it works" is folded behind a + so it doesn't push Begin away. No keyboard row. |
| **Begin** | centered under the panel | full-width and sticky at the bottom, so it stays visible while you scroll the instructions |
| **Stars** | spread in a rotated triangle, 58px | stacked top, middle and bottom with a random sideways nudge, about 36px, always kept fully on screen |
| **Orbits, black holes** | full size | scaled to the screen (orbits 56–128px, black hole reach about 140px) |
| **Buttons** | icon + word | 48×48 icons; the word stays available to screen readers |
| **Controls reminder** | open by default | closed by default, opened with ? |
| **Hover** | open-hand cursor and a soft brighten | no hover on touch: a word lights up, grows 22% (so it peeks out from under your finger) and gives a tiny vibration (Android) the moment you touch it |
| **Click to add** | click empty space | tap empty space; taps get a little extra wobble room, and a ring ripples out to confirm |
| **Return to title** | R key or ↺ | ↺ button |

Also for phones:
- Words have a larger touch area (16px around each word instead of 8).
- Words bounce off the bottom of the button row, so the buttons never cover them.
- Long-press menus, text selection and tap flashes are turned off on the sky.
- Text stays clear of the notch and home bar (safe areas).
- Rotating the phone keeps the stars and words in the same relative places.
- Nothing scrolls sideways.

## Run it
Open `index.html` in a browser. There's no build step. Fonts load from Google Fonts, and the page still works with fallback fonts when you're offline.

## Files
- `index.html`: the canvas, vignette, title screen, instructions (mouse and touch versions), Begin button, Pause, Sound, Help and Restart buttons, controls reminder and screen-reader announcer
- `style.css`: all colors and fonts as CSS variables, plus the title screen, buttons, vignette, fades, and the phone layout (`@media (max-width: 600px)`) and touch wording (`@media (hover: none) and (pointer: coarse)`)
- `script.js`: themes and word lists, gravity, black holes, sound, distant planets, drawing, mouse and keyboard input, pause, and switching between the title screen and the sky

## Make it yours
- **Words:** edit `THEMES`, `STRAY` and `COLORS` at the top of `script.js`. Each `THEMES` key is a star, and its list holds that star's planets.
- **Look:** edit the variables in `:root` in `style.css`. The JavaScript reads them, so the canvas follows your CSS.
- **Star font:** see "Fonts" below.

## How it works
Every planet **belongs** to one star, the theme it came from. Its home star pulls at full strength (force = G × mass ÷ distance²), and other stars pull at only 12%, so they can bend a planet's path but can't steal it. Each frame, the planet is eased gently toward a calm circular orbit at its own favorite distance. A thrown word gets about 1.5 seconds of freedom to slingshot, then drifts back home. Strays and color words have no theme, so another star can capture them if they fly close.

Trails come from speed. A calm orbit leaves no trail, and a fast slingshot leaves a faint streak in the planet's color.

### Black holes
A black hole appears 3–6 seconds after Begin, at a random spot near an edge, away from the stars and the controls. Each one stays 30–40 seconds, and the next appears 4.5–9 seconds after the last one closes. Inside its reach (220px) it pulls hard, and a word's urge to return home weakens the closer it gets. A word that crosses the catch radius spirals inward for about a second, and the black hole flares as it feeds.

### Sound
Sound uses the Web Audio API, so there are no audio files. The hum is three low tones (55, 82.7 and 110.4 Hz), slightly out of tune so they throb against each other, passed through a filter that muffles them. Its volume follows the black hole's fade plus how close the nearest word is: it gets louder as a word approaches, and the filter opens so the hum gets brighter too. A swallowed word plays a falling tone (180 Hz down to 32 Hz). Browsers only allow sound after the visitor clicks or presses a key, so sound starts when Begin is pressed.

### Pause
The sky has its own clock that stops while paused, so black holes, swallows, twinkling and orbits all wait and pick up exactly where they left off.

## Fonts
- Title screen, in-game words and interface: [Big Shoulders](https://fonts.google.com/specimen/Big+Shoulders) and Big Shoulders Stencil by Patric King (SIL Open Font License)
- Star words: Big Shoulders Inline (same family, a narrow gothic face with a neon-like stripe)
- **Optional:** the stars can use **FTY Delirium NCV** by The Fontry, which is free for non-commercial use. Download it, put the `.ttf` in a `fonts` folder, and uncomment the `@font-face` block at the top of `style.css`. Instructions are in that comment.

## Accessibility
- **Keyboard:** everything can be played with the keyboard (see the table above). The chosen word gets a clear dashed ring and full brightness.
- **Screen readers:**
  - The title, instructions and buttons are real HTML.
  - A hidden live region announces what happens in the sky: the chosen word and its star, black holes opening, words being swallowed or captured, pause and resume.
  - The title is read as one phrase, "The Gravity of Words".
- **Pause:** a visible Pause button (and Space or P) stops all motion.
- **Touch:** every mouse action has a touch equivalent (see "On phones"), and every button is at least 44px tall.
- **Sound:** the Sound button (and M) mutes everything, and the button shows its on or off state.
- **Reduced motion:** if the visitor's device asks for reduced motion, the sky moves at half speed, nothing twinkles or breathes, the title stops floating, and fades are shorter.
