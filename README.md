Gravity of Words

A generative word-poem for the browser. Big words (life themes like grief, home, ocean) sit still like stars, and small everyday words (keys, salt, sorry) orbit them like planets. Every visit makes a new arrangement, and the meaning comes from the pairings you notice.

Status: first draft / proof of concept.

How to use it
Drag a small word and let go to throw it.
Click empty space to add a new word.
Press R to start over with new words.
Run it

Open index.html in a browser. There's no build step and no libraries to install.

Files
index.html: the page and canvas
style.css: layout and colors
script.js: word lists, gravity, orbits and input
How it works

Each frame, every small word is pulled toward every big word (force = G × mass ÷ distance²). Big words never move, and small words don't pull on each other. New words start with just enough sideways speed to fall into a circular orbit. Math.random() picks the words, their starting positions and the direction they orbit.

Planned next
Pause button and prefers-reduced-motion support
Keyboard controls and a screen-reader text version of the orbits
Optional memory of past visits with localStorage
Ambient sound tied to orbit speed
