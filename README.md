# Tiny Talk 🐥

A single-file web app for **3-year-olds** to learn **letters, numbers (0–20), colours and 105 animals** in
**British English (en-GB)**, **Spanish (es-ES)** and **German (de-DE)**.

Everything lives in [`index.html`](index.html). There is no build step, server or install: open the file in a browser.

## How to run

* **Easiest:** double-click `index.html` (Chrome, Edge, Safari or Firefox).
* **Tablet / phone:** host the file anywhere static (GitHub Pages, a NAS, `python3 -m http.server`), open it and use
  *Add to Home Screen* so it opens full screen.
* **First run online (once):** the app loads two child-friendly fonts (Fredoka, Andika) and the Noto Color Emoji font
  from Google Fonts so letters and animals look the same on every device. The browser caches them. Without a
  connection the app still works with the system fonts.

## What the child sees

Tap ▶ to start. That first tap also unlocks sound on iPad and iPhone. Big flag buttons switch the language at any time.

| Mode | What happens |
| --- | --- |
| 👂 **Listen & explore** | Tap any card to hear it. Letters say their name and an example word (“Bee… Bus!”). Animals say their name and their sound (“Perro… ¡Guau guau!”, “Hund… Wuff wuff!”). Colours splash the screen. |
| 🎯 **Listen & pick** | A spoken question (“Where is the duck?”, “¿Dónde está el pato?”, “Wo ist die Ente?”) and 3 big pictures. A right answer gets confetti, a cheerful jingle, praise and a star. A wrong answer gets a gentle boing, the card fades and the question is repeated. Ten stars bring a trophy. |
| ✏️ **Tracing** | A large faded letter, number or animal with a dotted guide: the centre line for letters and numbers, the outline for animals. Dots pop as they are traced. When enough are covered the shape turns rainbow-coloured and the app celebrates. |
| 🖍️ **Drawing & writing** | Free drawing on handwriting lines. The app checks the drawing against the target letter or number by itself after a short pause, or when ✔ is pressed. 💡 flashes the dotted shape as a hint. |

Drawing uses Pointer Events (touch, mouse and stylus), coalesced events for smooth lines, thick primary-colour
brushes plus a rainbow brush, and a large 🗑️ button that clears the board.

### Handwriting recognition (pure client-side)

There is no OCR download. The target glyph is drawn off-screen and thinned to a one-pixel centre line
(Zhang–Suen). The child's strokes are normalised to the same 64×64 grid. A chamfer distance transform then measures:

* **precision**: how much of the ink lies near the letter's centre line, and
* **recall**: how much of the centre line the ink covered.

A drawing is accepted when the combined score passes the level's threshold. *Normal* and *Tricky* also require the
target to rank near the top against every other letter or number. The thresholds were tuned on synthetic wobbly,
sloppy and scribbled drawings. On *Easy*, about 91 % of sloppy-but-correct letters pass and most random scribbles do not.

## Grown-ups' settings (locked)

Press and **hold the ⚙️ button for 2 seconds** (top right), then sign in:

* **Username:** `admin`
* **Password:** `happy`

This is a toddler lock, not real security. Anyone who reads the page source can find the password.

### Voices

1. **Built-in device voices (offline, default):** uses the Web Speech API with the voices already in macOS, Windows,
   iPadOS/iOS, Android or ChromeOS. Pick a voice per language, set speed and pitch, and press ▶ Test. *Only list
   offline voices* hides network voices. Microsoft Edge has free “Online (Natural)” voices for all three languages.
2. **OpenRouter AI voices (online):**
   1. Create an API key at [openrouter.ai](https://openrouter.ai/) and paste it in.
   2. Press **Find free voice models**. The app reads OpenRouter's public speech-model list and shows the free ones first.
      At the time of writing these included `fish-audio/s3-pro:free`, `fish-audio/s2.1-pro-free:free` and
      `heygen/heygen-voice-1-turbo:free`.
   3. Choose a voice per language and adjust the style instructions if you like (for example “British accent, slow and
      warm”). Then press ▶ Test.

   Speech comes from `POST https://openrouter.ai/api/v1/audio/speech`. Every clip is saved in the browser
   (IndexedDB), so each phrase is downloaded only once and then also works offline. Optional **Download clips ahead of
   time** fetches a whole language slowly, to stay within free-model limits. If a request fails, is rate-limited or is
   slower than the timeout, the app speaks with the device voice, so the child never waits in silence. The API key is
   stored only in this browser's `localStorage`.

### Learning options

Tracing and writing difficulty (Easy / Normal / Tricky), 2–4 quiz pictures, quiz animals (50 favourites or all 105),
sound-effect volume, word labels for grown-ups reading along, calm mode (less motion) and a star reset.

## Content

* **Letters:** A–Z in each language, plus Ñ in Spanish and Ä Ö Ü in German. Each letter has its spoken name in that
  language (British “zed”, Spanish “uve doble”, German “Üpsilon”…) and an example word with a picture.
* **Numbers:** 0–20 with counting dots in ten-frames.
* **Colours:** 14 colours (red … turquoise, gold, silver).
* **Animals:** 105, each with name and article (for correct grammar: “¿Dónde está **la** vaca?”, “Wo ist **die** Kuh?”)
  and a sound in each language. The first 50 are toddler favourites.

## Privacy

Nothing leaves the device unless OpenRouter voices are switched on. Then only the phrase being spoken is sent to
OpenRouter. Settings, stars and voice clips stay in the browser's local storage.
