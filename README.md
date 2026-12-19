# USCPF Uniform Generator

Pick shirt and pants layers for USCPF uniforms (the USCPF GEN 2026 generator), preview the outfit, and download the finished PNGs for Roblox.

Site: https://smithingson.github.io/USCPFUniformGenerator/

Artwork: USCPF 2026 generator by kraft, sxpath, woods, bugly, vrwowe, matt, cedrelic, allowing & courier · Formatted by Smithingson · Built on the [Larovan Uniform Generator](https://github.com/Smithingson/LarovanUniformGenerator)

## Matching layers

Some layers only make sense together, so the site ticks them for you:

- **Pants** pick their **tucking in** layer and **belt loops** on the shirt, and their belt loops on the pants.
- **Belts** are kept the same on the shirt and the pants.
- **Tops and jackets** pick their **dropdown** on the pants, and jackets with a hood pick their **hood**.

Swapping or unticking the item takes its matching layers off again, unless another ticked item still uses them. A matching layer can still be unticked by hand. Items that do this say "Also picks N matching layers" (hover for the list).

Other rules come from the item names, as on the Larovan site: `(DO NOT USE WITH X)` warns when worn with anything whose name contains X (the Merell Quebecs with any `[TUCKED]` pants), and `(DO NOT USE WITHOUT THE X)` warns when X is missing (each generic loadout without its carrier).

## Your own PNGs (for players)

Players can press **Add PNG** under "Custom Shirt Layers" or "Custom Pants Layers" to layer their own 585×559 PNGs on top of the generator items. The ▲ ▼ arrows move a PNG up or down one layer at a time. The files stay in their browser, are never uploaded, and clear on reload.

**Download layers** saves the ticked items (not the frame) as a .zip of full 585×559 PNGs, numbered from the bottom layer (01) up, in the same format the Drive folder and Add PNG accept.

## Adding items (for clothing creators)

Drop PNGs into the shared Google Drive folder **USCPF Uniform Generator Uploads**. The site picks them up within an hour.

```
USCPF Uniform Generator Uploads/
  USCPF/
    Shirt/
      JACKETS/
        PT JACKET [DESERT].png      ← appears as "PT JACKET" with a DESERT badge
    Pants/
      ...
```

- **One item per PNG**, exactly **585×559** (the Roblox template), transparent everywhere except the item, just like a layer in the .pdn generator.
- **File name = item name.** Tags in brackets show as badges, e.g. `[MR] JAY-PC.png`.
- **Folder = section.** Put files in Shirt or Pants, then a section folder. A new section folder creates a new section.
- New items appear **on top of their section** and start unticked. They aren't in a pick-one group and have no matching layers until they're added to `data/layout.json`.
- Under 5 MB, and no two files with the same name in one section.
- To remove an item, delete the file from Drive. To update one, replace the file, keeping the same name.
- The original items live in these folders too. If Drive returns no items at all, the update stops and the site keeps its last version. Their stacking order, pick-one groups, starting picks and matching layers are remembered by name in `data/layout.json`, so renaming an original makes it a new, unticked item on top of its section.
- The background frame (the "Temp" layer with the credits) and the showcase card stay in this repo (`assets/uscpf/`) and can't be changed from Drive.

Files that break a rule are skipped. The reason is listed in the latest run under the repo's **Actions** tab.

## Setting up the Drive folder

1. Upload the `USCPF Uniform Generator Uploads` folder to Google Drive (drag the whole folder in).
2. Share it (Viewer) with the same service account the Larovan generator uses.
3. Paste the folder's id (the last part of its URL) into `DRIVE_FOLDER_ID` in `.github/workflows/pages.yml`.
4. In this repo's **Settings → Secrets and variables → Actions**, add `GDRIVE_SA_KEY` with the same key as the Larovan repo.
5. In **Settings → Pages**, set the source to **GitHub Actions**.

## How it updates

`.github/workflows/pages.yml` runs every hour, on every push to `main`, and on demand (Actions → Build and deploy site → Run workflow). It runs the tests, copies the site, runs `scripts/sync_drive.py` to pull and check the Drive PNGs into `uploads/` + `uploads.json`, and deploys to GitHub Pages.

## How the code is organised

A static site with no build step and one outside library (JSZip, for the layers .zip).

| Where | What |
| --- | --- |
| `data/branches.json` | The branches: name and slug. USCPF is the only one, so the branch buttons are hidden. Also read by the Drive sync. |
| `data/layout.json` | Per branch and garment: sections from the bottom of the stack up, each item's name, pick-one `group`, `default`, and `with`: the matching layers, written `"shirt: NAME"` or `"pants: NAME"`. |
| `assets/<slug>/` | Each branch's `button.png`, `shirt-frame.png`, `pants-frame.png` and `showcase.png` (a blank card the outfit is drawn on). |
| `js/catalog.js` | Builds the item list from the layout plus `uploads.json`, reads badges and rules from item names, and turns `with` into links. |
| `js/outfit.js` | What's ticked, matching layers (`followLinks`), defaults, Clear all, your own PNGs, and the drawing order (`stack`). |
| `js/rules.js` | "Do not use with / without" and mixed-branch warnings. |
| `js/render.js` | Drawing the template and showcase, and the PNG and .zip downloads. |
| `js/ui.js`, `js/main.js` | The interface pieces, and the page controller that connects everything. |
| `js/config.js` | Template size and showcase card geometry. |

**Layer order** (bottom to top): the branch's items (first section at the bottom), with your own PNGs placed just above the item they were moved onto (on top by default), then the frame. See `Outfit.stack` in `js/outfit.js`.

## Tests

- `npm test` (or `node --test tests/unit.test.mjs` and `python3 -m unittest discover -s tests -p "test_*.py"`) checks the catalog, matching layers, layer order, rules, that every `with` in the shipped layout matches an item, and the Drive file checks. The deploy runs both.
- `tests/regression.mjs` drives a served copy of the site through representative outfits (defaults, matching layers, rule warnings, your own PNGs, skin colour, Clear all) and saves every download. `tests/compare_runs.py` compares two such runs pixel by pixel, so a change can be checked against the live version. Steps (Node.js 20+ and Python 3 with Pillow):

```
npm install --no-save playwright && npx playwright install chromium
node tests/fetch_uploads.mjs                      # copies the Drive items from the live site
python -m http.server 8000                        # in a second terminal: serves this folder
node tests/regression.mjs https://smithingson.github.io/USCPFUniformGenerator/ out/live
node tests/regression.mjs http://localhost:8000/ out/local
python tests/compare_runs.py out/live out/local   # "No differences." or a list of what changed
```
