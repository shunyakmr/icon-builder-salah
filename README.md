# Prayer Time WhatsApp Icon Builder

Simple static editor for creating a WhatsApp-ready prayer time profile image for any masjid, musalla, Islamic society, or prayer space.

## What it does

- Lets you edit the title, location, and prayer times in one page
- Shows a live preview instantly
- Downloads the design as `SVG` or `PNG`
- Auto-saves your latest values in the browser
- Works with no build step and no dependencies
- Can be deployed directly with GitHub Pages

## Run locally

Open [index.html](/home/skimura/projects/prayer-time/index.html) in a browser.

## Use it for your own organisation

Change the fields in the browser, or edit the `defaults` object in [index.html](/home/skimura/projects/prayer-time/index.html) if you want different starting values.

## Put it on GitHub

1. Create a GitHub repo.
2. Upload the files in this folder.
3. Commit and push.

## Deploy with GitHub Pages

1. In your GitHub repo, go to `Settings`.
2. Open `Pages`.
3. Under `Build and deployment`, choose `Deploy from a branch`.
4. Select your main branch and `/ (root)`.
5. Save.

GitHub Pages will serve `index.html` automatically.

## Editing defaults and styling

If you want the page to open with different starting values, edit the `defaults` object near the bottom of [index.html](/home/skimura/projects/prayer-time/index.html).

If you want a different look, you can ask an AI tool to change the aesthetics, layout, typography, or colour scheme of [index.html](/home/skimura/projects/prayer-time/index.html). Because this project is a single static file, design changes are straightforward.

## Notes

- The current design is inspired by a dark premium editorial style.
- Fajr and Maghrib support text like `15 MIN AFTER ADHAN` and `AT ADHAN`.
- SVG is best if you want to keep editing later.
