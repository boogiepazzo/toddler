# Tiny Talk

A single-file web app for **3-year-olds** to learn **capital and small letters, numbers (0–20), colours and 105
animals** in **British English (en-GB)**, **Spanish (es-ES)** and **German (de-DE)**.

The design is deliberately calm: soft neutral and pastel colours, no animations, no confetti, stars, jingles or trophies.
The child gets plain spoken feedback (“Correct.” / “Not quite. Try again.”) and moves straight on to the next item.

Everything lives in [`index.html`](index.html). There is no build step, server or install.

**Open it online:** <https://boogiepazzo.github.io/toddler/> (GitHub Pages; on an iPad, AirDrop this link and then
use Share → Add to Home Screen).

## How to run

* **Mac, Windows, Chromebook, Android:** double-click `index.html` (Safari, Chrome, Edge or Firefox).
* **iPad / iPhone:** iPadOS and iOS cannot open a local HTML *file* in Safari or Chrome. An AirDropped or downloaded
  `.html` file goes to the Files app, which only shows a preview that cannot run scripts (the page then shows a short
  notice explaining this). Instead, put the page at a **web address** and send the **link**:
  * On the Mac, open the link in Safari, then Share → AirDrop → the iPad. The iPad opens it straight in Safari.
  * On the iPad, tap Share → **Add to Home Screen** so it opens full screen like an app.
  * Any static host works: GitHub Pages, Netlify, a NAS, or `python3 -m http.server` on the home network.
* **First run online (once):** the app loads the Nunito font and the Noto Color Emoji font from Google Fonts. The
  browser caches them. Without a connection the app still works with the system fonts.

## What the child sees

Tap ▶ to start. That first tap also unlocks sound on iPad and iPhone. The flag buttons switch the language at any time.

Letters come in three sets, available in every mode where they make sense:

* **ABC** – capital letters
* **abc** – small (“normal”) letters, in school print: single-storey *a* and *g*
* **Aa** – capital and small together

| Mode | What happens |
| --- | --- |
| **Listen** | Tap any card to hear it. Letters say their name and an example word (“Bee… Bus”). Animals say their name and their sound (“Perro… ¡Guau guau!”). |
| **Listen and find** | A spoken question (“Where is the small Bee?”, “¿Dónde está el pato?”, “Wo ist die Ente?”) and 2–4 pictures. In **Aa** the app shows a capital letter and asks which small letter goes with it. Right: “Correct.” and the next question. Wrong: the card greys out and the question is repeated. |
| **Trace** | The letter in faint grey on handwriting lines, with dots along each stroke and a number where each stroke starts. **Every stroke** must be traced (an A is not finished until its bar is traced). Then the next letter starts by itself. Animals are traced around their outline. |
| **Write** | Free writing on handwriting lines. The app checks the writing about 1.5 s after the pencil lifts, or when ✓ is pressed. The eye button shows the letter with its numbered strokes for a moment. A correct letter moves on to the next one automatically. |
| **Challenge** | Write the shown letter or number **five times** (3, 5 or 10 in settings). Five circles fill one by one, the app counts out loud (“One.”, “Two.” …), the board clears after each correct one, and after the last one the next item starts. |

Drawing uses Pointer Events (touch, mouse and stylus) with coalesced events for smooth lines. There are four muted
pencil colours (graphite, slate blue, terracotta, sage) and a clear button.

### Letter shapes and handwriting check (pure client-side)

All letters and digits are defined as the **strokes a child writes** (school print, with alternatives such as a
4 with an open or closed top or a 1 with or without its flag). The same strokes draw the cards, the tracing guides and
the reference for checking handwriting. There is no OCR download.

To check a drawing:

1. The drawing and the letter are scaled to the same box (aspect corrected up to ×1.6). Dots and accents (i, j, ä, ñ…)
   are placed relative to the letter body.
2. Every stroke of the letter is split into short pieces. **Each piece must be covered by ink running in the same
   direction.** So an A without its bar fails even though both legs pass close to where the bar should be, and so does
   an E without its middle bar.
3. Most of the ink must lie on the letter (no extra strokes or stray dots).
4. No other letter of the same set may fit the drawing clearly better (O vs Q, P vs R, 8 vs 3).
5. For **Aa** and two-digit numbers each character is checked on its own; a small letter such as *c* must be drawn
   smaller than its capital.

Tested on synthetic drawings of every character in all three alphabets, on the default **Normal** level:

| Drawings | Accepted |
| --- | --- |
| Neat, correct | 100 % |
| Sloppy (wobble, tilt, offset strokes), correct | about 89 % |
| One stroke missing (A without bar, E without middle bar, i without dot…) | about 0.5 % (only the optional flag of a 1) |
| Another letter of the same set | about 0.1 % |
| Scribbles | about 1 % |

*Easy* accepts about 96 % of sloppy letters but is more lenient with lookalikes. *Tricky* rejects nearly all
lookalikes and accepts about 72 % of sloppy letters.

## Grown-ups' settings (locked)

Press and **hold the settings button for 2 seconds** (top right), then sign in:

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
   3. Choose a voice per language and adjust the style instructions if you like. Then press ▶ Test.

   Speech comes from `POST https://openrouter.ai/api/v1/audio/speech`. Every clip is saved in the browser
   (IndexedDB), so each phrase is downloaded only once and then also works offline. Optional **Download clips ahead of
   time** fetches a whole language slowly, to stay within free-model limits. If a request fails, is rate-limited or is
   slower than the timeout, the app speaks with the device voice, so the child never waits in silence. The API key is
   stored only in this browser's `localStorage`. (Pages shown inside claude.ai cannot reach OpenRouter; use the file or
   your own web address for AI voices.)

### Learning options

Tracing and writing strictness (Easy / Normal / Tricky, default Normal), challenge repetitions (3 / 5 / 10), 2–4
pictures in *Listen and find*, animals used there (50 favourites or all 105), and word labels for grown-ups reading
along.

## Content

* **Letters:** A–Z in each language, plus Ñ in Spanish and Ä Ö Ü in German, as capitals, small letters and pairs.
  Each letter has its spoken name in that language (British “zed”, Spanish “uve doble”, German “Üpsilon”…) and an
  example word with a picture.
* **Numbers:** 0–20 with counting dots.
* **Colours:** 14 colours (red … turquoise, gold, silver), slightly softened.
* **Animals:** 105, each with name and article (for correct grammar: “¿Dónde está **la** vaca?”, “Wo ist **die** Kuh?”)
  and a sound in each language. The first 50 are toddler favourites.

## Privacy

Nothing leaves the device unless OpenRouter voices are switched on. Then only the phrase being spoken is sent to
OpenRouter. Settings and voice clips stay in the browser's local storage.
