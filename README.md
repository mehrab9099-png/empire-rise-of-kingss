# Empire: Rise of Kings — Royal Console prototype

A small browser prototype demonstrating a Persian-language free-form royal cheat console connected to a simple game state and a Three.js scene.

## Run
Open `index.html` in a modern browser. For best compatibility, serve this folder with a local web server:
- Python: `python -m http.server 8000`
- Then open `http://localhost:8000`

The 3D scene loads Three.js from a CDN, so internet access is required for the 3D rendering. The command console and UI logic are local.

## Supported command families
Treasury/gold, army/troops, population, city creation, governor loyalty, technology unlocks, country creation, forts/buildings, rebellion and peace. It accepts Persian numerals and common Persian phrasing.

This is an early prototype, not the complete game. The free-form console currently uses a small local command parser; it does not yet understand arbitrary natural-language instructions or generate unrestricted new game code/assets. State is saved in browser localStorage.
