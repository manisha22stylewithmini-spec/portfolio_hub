# Landing Page Studies — 32 designs, 32 styles

A portfolio of 28 single-page landing designs for imaginary brands. Each one is built from scratch in its own visual language, from neo-brutalist to Art Deco, claymorphism to live WebGL 3D.

Everything is **plain HTML, CSS and JavaScript**. There is no build step, no framework and no `node_modules`.

## The designs

| # | Folder | Brand | Style |
|---|--------|-------|-------|
| 01 | `01-salmon-sushi` | Salmon Sunrise | Torn paper, animated illustration |
| 02 | `02-brutalist-coffee` | Brewtal Coffee | Neo-brutalist |
| 03 | `03-glass-saas` | Nova AI | Glassmorphism SaaS |
| 04 | `04-retro-arcade` | Pixel Quest | 8-bit arcade |
| 05 | `05-3d-product` | Halo One | 3D product, Gen Z (WebGL) |
| 06 | `06-editorial-luxury` | Maison Véra | Editorial luxury |
| 07 | `07-playful-bento` | Juno Studio | Playful bento |
| 08 | `08-swiss-typographic` | Raster Studio | Swiss typographic |
| 10 | `10-luxury-watch` | Aurelia Genève | Dark luxury, 3D watch (WebGL) |
| 12 | `12-clay-kids` | Puffle | Claymorphism kids app (WebGL) |
| 14 | `14-memphis-pop` | Rad Fest '26 | Memphis 80s pop (physics) |
| 15 | `15-japanese-ink` | Shizuku 雫 | Japanese ink minimal |
| 16 | `16-art-deco` | The Emerald Room | Art Deco / Gatsby |
| 17 | `17-organic-nature` | Fern & Field | Organic nature (generative) |
| 18 | `18-synthwave` | Sunset Drive | Synthwave with a live synth (WebAudio) |
| 20 | `20-architecture-blueprint` | Atelier Noma | Architecture, scroll-built 3D (WebGL) |
| 21 | `21-poke-bowl-builder` | Tidebowl | Build-your-own order app: drag toppings onto the bowl, live receipt, checkout |
| 22 | `22-lemon-learning` | Zest | Personal site: a photo-real sticker lemon that turns and travels as you scroll; footer lists all projects |
| 23 | `23-kibori` | Kibori 木彫 | Kyoto woodshop landing page with eight interactive 3D crafts, fire transitions and a commission finale (source from ThreeUI) |
| 24 | `24-kage` | Kage 影 | Japanese temple scroll world: local Three.js scene, layered foreground, moonlit scenes (source from ThreeUI) |
| 25 | `25-dark-souls-card` | The Ashen One | Holographic 3D collector card beside a candlelit shrine, custom GLSL (source from ThreeUI) |
| 26 | `26-delhi-dusk` | Dilli दिल्ली | Real-time 3D scroll walk across nine Delhi monuments from golden hour into night, modelled in Three.js with no photos or 3D files |
| 27 | `27-toastie` | Toastie | A playable grilled-cheese diner game built from real food photos: spread, stack, grill, peek, serve and earn stars |
| 28 | `28-lucky-clover` | Lucky | A four-leaf clover made of "good luck" in 77 languages, spinning in 3D beside its own typing Python source (a study after a reel by @jin_22ee) |
| 29 | `29-christmas-gingerbread` | Merry Toastie | A Christmas gingerbread-toast decorating game on the Toastie engine (a study after a reel by @mikeesbored) |
| 30 | `30-mirror` | Mirror | Paint on a face map and see it on your live webcam face via MediaPipe face tracking (a study after a reel by @gnani.dev) |
| 31 | `31-leaf-mandala` | Leaf Mandala | A turtle-style generative leaf mandala drawn alongside its Python source (a study after a reel by @progzeina) |
| 32 | `32-ascii-tree` | Christmas Tree | An ASCII-art Christmas tree you can spin, light up and snow on, with gifts to open |
| 33 | `33-finger-garden` | Finger Garden | Wave your fingers at the camera and a flower garden grows from your fingertips; open palm plants, fist pauses; realistic butterflies, settings panel; MediaPipe hand tracking with mouse and touch fallback |
| 34 | `34-light-wall` | Light Wall | A projector-ready neon drawing wall: point one finger at the webcam to draw glowing light in the air; MediaPipe hand gestures with mouse, pen and touch fallback |
| 35 | `35-frost-window` | Frost Window | Write in frost on your webcam view with one finger, wipe it off with your palm, drips run and the writing melts away; MediaPipe hand gestures with mouse and touch fallback |
| 36 | `36-hologram-cube` | Hologram Cube | Two-hand 3D hologram: an L with the left hand opens a wireframe cube, the right hand dissolves and rebuilds 22,000-particle creations; Three.js + MediaPipe, mouse fallback |

## Project structure

```
portolio/
├── index.html          # the gallery (filters, search, live previews)
├── README.md
└── designs/
    ├── 01-salmon-sushi/index.html
    ├── 02-brutalist-coffee/index.html
    └── …               # each design is ONE self-contained index.html
```

Each design is a single `index.html` with its CSS and JS inline, so any design can be copied out and used on its own.

## Run it locally

You need a **local web server**. Opening `index.html` by double-click (`file://`) mostly works, but the gallery's live previews are blocked from loading the designs in iframes by some browsers, and ES-module imports are more reliable over HTTP.

Pick whichever you have:

```bash
# Python 3 (nothing to install)
python3 -m http.server 8000
```

```bash
# Node
npx serve .
```

Then open <http://localhost:8000>.

## Requirements and good to know

- **Internet connection.** The designs load fonts from Google Fonts. The WebGL designs also load [three.js 0.160](https://threejs.org) from the jsDelivr CDN, and design 14 loads [Matter.js](https://brm.io/matter-js/) from cdnjs. Nothing else is fetched.
- **Browsers.** Current Chrome, Edge, Safari and Firefox. The WebGL designs need hardware acceleration enabled.
- **Gallery performance.** The gallery loads each preview iframe only while its card is near the screen and unloads it afterwards. This keeps the number of live WebGL contexts low.
- **Reduced motion.** Every design honours `prefers-reduced-motion`.
- **Audio.** Design 18 makes its music live with the Web Audio API. Nothing plays until you press play.
- **Everything is fictional.** All brands, people, prices and places are made up for portfolio purposes.

### Make it work fully offline (optional)

Download the CDN files into the project and point the `importmap` / `<script src>` / font links at the local copies:

- `three@0.160.0/build/three.module.js` and the `examples/jsm/*` files each design imports
- `matter-js@0.19.0/build/matter.min.js`
- the Google Fonts CSS and font files (for example with [google-webfonts-helper](https://gwfh.mranftl.com/fonts))

## Deploy

Because the site is entirely static, it can be hosted anywhere. Deploy the **project root** (the folder containing `index.html`). No build command and no output directory are needed.

### Vercel

```bash
npm i -g vercel
vercel          # first run: accept the defaults, framework = "Other"
vercel --prod
```

Or import the repository in the Vercel dashboard and leave the build settings empty.

### Netlify

- **Drag and drop:** open <https://app.netlify.com/drop> and drop the project folder, or
- **CLI:**

```bash
npm i -g netlify-cli
netlify deploy --dir=. --prod
```

### GitHub Pages

1. Push the project to a GitHub repository.
2. Go to **Settings → Pages**.
3. Set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
4. The site appears at `https://<user>.github.io/<repo>/`.

All links in the site are relative, so it works in a sub-folder like this.

### Cloudflare Pages

Create a project from your Git repository (or upload the folder directly). Leave the build command empty and set the output directory to `/`.

### Any static host

Upload the files over SFTP or to S3, Firebase Hosting, Render, and so on. Make sure `index.html` is served from the root.

## Add your own design

1. Create `designs/21-your-name/index.html` (copy any existing design as a starting point).
2. Add one line to the `D` array at the top of the script in the root `index.html`:

   ```js
   ['21','your-name','Brand Name','Short style label','One-sentence description.',['dark','3d'],1,['Tag','Tag','Tag']],
   ```

   The fields are: number, folder name, title, style label, description, filter tags, is-3D (`1` or `0`) and display tags.
3. Update the counts in the page heading if you like. Filter chips and counts update themselves.

Available filter tags: `3d`, `dark`, `light`, `playful`, `minimal`, `luxury`, `retro`, `organic`.

## The mascot (the character in the hero)

The hero character follows your cursor with its head, blinks, naps when idle and reacts when you click it ("boop"). A smaller copy docks in the corner after you scroll and comments on the card you hover.

It is the `glasses` character from the [page-mascot](https://koboyo.com/page-mascot) set, built from two 3×3 sprite sheets in `mascots/`:

```
mascots/glasses-directions.webp   # nine head directions
mascots/glasses-reactions.webp    # nine expressions
```

**To swap in a different character,** drop two new sheets in `mascots/` and change the two paths in the `MASCOT` constant near the top of the gallery script. The fifty-two ready-made characters are listed in the skill's `reference/characters.md`.

**To make the mascot look like you,** the skill can redraw a photo of you in the same format. That needs a photo and either an image-capable agent or an `OPENAI_API_KEY`.

## Theme

The gallery has a dark and a light theme. The first visit follows your system setting, and the toggle (top right) remembers your choice. On browsers that support View Transitions, the switch reveals the new theme in a circle from the button.

## Gallery tips

- Press <kbd>/</kbd> to jump to search and <kbd>Esc</kbd> to clear it.
- Filters and search are saved in the URL (for example `#3d` or `#dark&q=gold`), so you can link straight to a filtered view.

## Credits

- Typefaces from [Google Fonts](https://fonts.google.com) (SIL Open Font License).
- 3D by [three.js](https://threejs.org) (MIT). Physics by [Matter.js](https://brm.io/matter-js/) (MIT).
- All artwork, textures, planets, products and sounds are generated in code.

## Find me

- [LinkedIn](https://www.linkedin.com/in/manisha-baroliya-488016265/)
- [Behance](https://www.behance.net/manishabarol2023)
- [Dribbble](https://dribbble.com/manisha_baroliya)
- [Instagram](https://www.instagram.com/offical_manisha_baroliya/)
- [Facebook](https://www.facebook.com/uxdesignermanisha/)
- [X](https://x.com/Manisha_Offical)
- [Pinterest](https://in.pinterest.com/uxdesignermanisha/)
- [GitHub](https://github.com/manisha22stylewithmini-spec)
- [UI.Live](https://ui.live/profile/Manishabaroliya)
- [Muzli](https://me.muz.li/manisha_baroliya)

## Designer's Kitchen signature

Every design page loads `designs/_shared/dk.js`, which adds my logo (`designs/_shared/logo.webp`) in the bottom-left corner and a **My take** card: a short first-person note about that design's theme, plus links back to the gallery and to the previous and next design. The notes live in the `NOTES` object at the top of `dk.js`; edit them there to change the wording. The script stays out of the gallery's live-preview iframes.
