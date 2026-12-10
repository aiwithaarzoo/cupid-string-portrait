# 💘 Cupid String Portrait

Turn any photo into a **portrait woven out of colourful threads in a night sky**, stitched live by a team
of tiny pink cupids, like AI agents working together. Each cupid takes its own patch of the picture and
weaves it thread by thread with a golden needle; the threads follow the shapes of your face (along the
hair, around the eyes and lips) in the photo's own colours. When the last thread is in, the portrait
blooms with light, the cupids fly away, and one stays behind to write your name in glowing script,
letter by letter. A gentle lullaby plays along.

Plain HTML + CSS + JavaScript on a `<canvas>`. No libraries, no build step, no install, no server,
and **your photo never leaves your computer**.

Follow [@aiwithaarzoo](https://www.instagram.com/aiwithaarzoo/) on Instagram for more AI builds like this.

---

## 1. Try it in 30 seconds

1. Download this repo (**Code → Download ZIP**, then unzip) or `git clone` it.
2. Double-click **`index.html`** to open it in Chrome, Edge, Firefox or Safari.
3. Type the name you want the cupid to write (optional), click **Choose a photo** (or drop a photo
   onto the page).
4. Watch the cupids weave. Click anywhere once to start the music.

## 2. Make it permanent (so it opens straight to your portrait)

Browsers can't read the pixels of a local image file on their own, so a tiny script bakes your
photo into a file the page can load. It needs [Node.js](https://nodejs.org) (no packages).

1. Copy your photo into this folder, e.g. `my-photo.jpg`.
2. In a terminal, in this folder, run:
   ```bash
   node tools/embed-photo.js my-photo.jpg "Your Name"
   ```
   This creates **`my-portrait.js`** (your photo + name). The name is optional.
3. Double-click `index.html`. Your cupids start weaving right away.

> 🔒 `my-portrait.js` and photo files are listed in `.gitignore`, so they are **never committed**.
> Your photo stays private even if you push this repo to GitHub.

## 3. Customise it (optional)

| How | What it does | Example |
|---|---|---|
| The `N` key | Change the name the cupid writes (empty = no name) | `Priya` |
| `?name=` in the address | Same, from a link | `index.html?name=Happy%20Birthday` |
| `?cupids=` in the address | How many cupids (default 28 on a laptop, 16 on a phone) | `index.html?cupids=40` |
| `?seconds=` in the address | How long the weave takes (default 15) | `index.html?seconds=25` |
| `name` / `cupids` in `portrait.js` or `my-portrait.js` | Default name and cupid count | `name: "Rahul"` |

## Tips for the best result

- **Background:** a plain, light background (white, cream, grey) gives the cleanest cut-out: the hair's
  edge is unmixed from the backdrop, so there is no white rim and nothing of you is cropped. Other plain
  backgrounds work too; a busy scene keeps the whole photo.
- **Framing:** one person, head and shoulders. Crop group or full-body photos to one person first.
- **Size:** any size works; the photo is read at about 460 px.

## Controls

There are no buttons on screen, so nothing covers the picture. Use the keyboard and taps:

| Key / tap | What happens |
|---|---|
| `U` | Choose a different photo (or drop one on the page) |
| `N` | Change the name the cupid writes |
| `R` | Start again: the cupids fly in and weave from the first thread |
| `S` | Save a PNG of the finished portrait and name glowing in the sky |
| `M` | Music on/off (it starts on your first click or tap; your choice is remembered) |
| Tap while they weave | The cupids finish the picture at once |
| Tap afterwards | A little burst of hearts |

## What's in the show

- **The night sky**: stars and sparkles, dim drifting clouds, a soft cloud bank, rising glitter
- **The cupids**: original little cherubs drawn in code (golden curls, sparkly eyes, rosy cheeks, pink
  skin, a heart-tipped golden needle and a soft glow); each one flies on a smooth spring, turns round
  gently and leans into its flight, so nothing ever jumps
- **The weave**: a thick soft underlay of threads that leaves no gaps, then fine strings, then the finest
  threads on the eyes, brows, lips and hair; the picture floats gently, like threads in a breeze
- **Colours**: each thread takes the photo's own colour, a little richer; the darkest hair leans toward
  plum, wine, rose and copper, with silky highlights
- **The wow**: a soft bloom of light and a shower of sparkles when the last thread is in
- **Your name**, written by one cupid stroke by stroke along the real letter shapes, in glowing script
- **A lullaby**, made live in the browser: string pads, bass, music box and bells, with harp plucks in
  tune as the threads are finished
- Works on laptop and phone screens

## Share it

- **Privately:** zip the folder (including `my-portrait.js`) and send it. The receiver just
  double-clicks `index.html`.
- **As a screen recording:** click once for music, record your screen, and post it.
- **As a public web page (GitHub Pages):** the page works without `my-portrait.js`, so anyone who opens
  it can choose their own photo. Only if you're happy for *your* photo to be public, delete the
  `my-portrait.js` line from `.gitignore` and commit it; then go to *Settings → Pages* and deploy
  from the main branch.

## Make it with one prompt

[`CUPID_PORTRAIT_PROMPT.md`](CUPID_PORTRAIT_PROMPT.md) has a single prompt you can paste into Claude Code,
Antigravity or Codex to build this from scratch.

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `style.css` | The welcome screen and layout |
| `cupid-strings.js` | Everything else: cut-out, threads, cupids, name writing, music (commented) |
| `portrait.js` | Default settings, no photo (safe to commit) |
| `my-portrait.js` | *Created by you*: your photo + name (git-ignored) |
| `tools/embed-photo.js` | Bakes a photo into `my-portrait.js` |
| `CUPID_PORTRAIT_PROMPT.md` | The one-prompt version |

## How it works

1. **Cut-out.** The background colour is learned from the photo's top and sides and flood-filled from
   the edges. Around the edge, a soft matte works out how much of each pixel is person: it takes the colour
   of the nearest solid person pixel `F` and computes `alpha = (C−B)·(F−B) / |F−B|²`, then unmixes the
   pixel's true colour. Hair over a white backdrop keeps its real dark colour and fine wisps stay faint.
2. **Flow.** A smoothed structure tensor gives the direction of the picture at every point. Each thread is a
   streamline along it (across the gradient), stopping where the colour changes, so threads follow shapes.
3. **Work split.** Threads are ordered along a Hilbert curve and split into equal amounts of work, one
   patch per cupid, so the cupids finish together and never fly far.
4. **Motion.** Cupids fly on critically damped springs in small sub-steps; turning and leaning are smoothed
   too. Finished threads are baked into an offscreen layer, drawn in thin strips with a gentle sine offset.
5. **Name.** The name is thinned to centre-lines (Zhang-Suen), split at junctions into strokes and ordered
   left to right; a pen point travels along them and a soft brush reveals the glowing letters behind it.
6. **Music.** Oscillators, filters and a generated reverb in the Web Audio API, scheduled a few notes
   ahead so the timing is exact.

## Credits

Icons: [Material Icons](https://fonts.google.com/icons) by Google, Apache License 2.0.

## License

[MIT](LICENSE): free to use, change and share.
