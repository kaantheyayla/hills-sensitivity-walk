# Lost in Sensitivity City (Hill’s three.js browser game)

You’re lost in a city of sensitivities. A Hill’s guide dog (blue Hill’s vest) leads you down city streets. Every ~7–10 s you reach
an intersection and the dog asks a question from the Hill’s sensitivity flowchart; walk down the street (under the sign) that fits your pet.
After 2–3 questions you arrive at the Hill’s Science Plan store with the right product.

- **Look:** clean animated-film style (soft sky light, warm sun, soft shadows, rounded toy-like buildings and cars, contact shadows). The old painted post-effect is gone.
- **Characters:** free CC0 animated models by Quaternius (see `assets/cc0/CREDITS.txt`): the player (woman), the guide dog (husky, `?dog=shiba` for a Shiba Inu), and re-dressed NPCs.
  Bystanders idle, turn to face you and clap/jump while they shout; pedestrians walk up and down the pavements.
- **Bystanders** on both pavements shout the client buzzwords (“Hypoallergenic!”, “Grain-free!”, … “My ex-boyfriend’s dog uses this!”) in comic bubbles: ignore them.
- **No obstacles on the road** (client feedback): trash, food scraps and pollen pots were all removed, along with the “Triggers hit” counter. The welcome copy still mentions triggers. The obstacle code (`hazardRows`, `flowerPot`, `foodScraps`) is kept but not called.
- **Sound:** a cheerful music loop generated live with Web Audio (`src/audio.js`, no audio files or licences) and the bystanders speak their buzzwords with the browser’s built-in voices (speech synthesis; voices differ per device/browser). Music ducks while they talk. Mute with the ♪ button or the M key.
- **Speech bubbles** stay on every bystander while they are on screen; the bubble turns red-edged while they shout. Hitting one (you or the dog) slows you down and counts on the “Triggers hit” chip.
- **Play:** steer with ← → / A D, or tap/hold the left or right side (on-screen arrows on touch). Hold ↑ / W / Shift (or Run) to hurry.
- **Hill’s brand:** UI and city use the brand palette (Dark Blue #003672, Brand Blue #0054A4, Brand Red #ED1B34, Light Blue #B1CAE4, greys).
  Hill’s logo banners on lamp posts, a Hill’s billboard, Hill’s vest on the dog, Hill’s store + stall at the finish. Buzzword bubbles are deliberately off-brand.
- **Copy:** welcome screen, questions (`Q`), products (`PRODUCTS`) and buzzwords (`BUZZ`) at the top of `src/game.js`, client copy word for word (incl. the typo “digestive issues.?”).

## Files
- `index.html`: **the deliverable**. One self-contained file (models + images embedded, ~7 MB). Needs internet for three.js and the Montserrat font (CDNs).
- `src/shell.html` (CSS + HUD shell), `src/engine.js` (renderer, lighting, helpers, character loading), `src/city.js` (city kit), `src/audio.js` (music + voices), `src/game.js` (game logic).
  `assemble.py` joins them into `game.src.html`; `node build.mjs` inlines the assets into `index.html`.
  Rebuild: `python3 assemble.py && node build.mjs`
- `park-version/`: the summer-park version. `painted-city-version/`: the first (painted) city version.

## Test links
- `?play`: skip the title. `?auto=2,1`: bot walks a route (street index per question). `?t=20`: fast-forward 20 s. `?still`: no CSS animation (for headless screenshots). `?ao`: experimental ambient occlusion (shows dark patches around moving characters). `?dog=shiba`. `?auto=...&sim`: logic-only run (console logs ANSWER/HIT/RESULT).

## Before sending
- Real packshots: the three packs are low-res crops (`assets/pack-*.png`).
- “Find out more” links all go to https://www.hillspet.co.uk/; replace with the product pages + UTM tags.
- Have Hill’s legal check our own lines (not client copy): “For guidance only. Always talk to your vet…”, the billboard “Follow the guide dog. Real answers for sensitive pets.”, “Nearly there! This way to your pet’s Hill’s.”, button labels, trigger toasts.
- Must be hosted on a web server (not opened as a file) because of the CDN imports; any static host works.
