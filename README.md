# Sticker Studio

A browser app for making WhatsApp stickers, still or animated. Everything runs in your browser; nothing is uploaded.

## Features

- **Create and edit:** add pictures (choose, drag and drop, or paste), move, resize, rotate and mirror them; add captions in sticker fonts with coloured edges; undo and redo
- **Cut-out:** remove plain backgrounds automatically or with a tap-to-erase magic eraser (works on every frame of a clip)
- **Border:** white die-cut outline, shadow, background fill, and circle, rounded-square or heart shapes
- **Animated stickers:** give each layer a motion (bounce, wiggle, shake, pulse, spin, float, pop in, slide in, blink, swing), or convert GIFs and short videos (MP4, WebM, MOV, up to 10 s) into moving stickers
- **Convert many at once:** turn a batch of pictures, GIFs and clips into stickers in one go
- **Export:** 512×512 WebP; still stickers under 100 KB, animated stickers under 500 KB (quality and frame rate are lowered automatically to fit); single files or a pack .zip (tray.png, title.txt, author.txt, numbered .webp files)
- **Sound:** WhatsApp stickers cannot play sound. The Sound tab adds a built-in effect (boing, pop, ding, whoosh, ba-dum-tss, air horn, laugh), an uploaded sound, a 5-second recording, or the clip's own audio, and saves the sticker as a short video with sound to send in the chat instead

## Use it

Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).
Animated WebP and video export work best in Chrome or Edge; Safari cannot create WebP files.

## Getting stickers into WhatsApp

- **WhatsApp Web / Desktop (still stickers):** open a chat → emoji button → Stickers → Create, and upload a saved sticker.
- **Phone (still or animated packs):** download a pack of 3–30 stickers and open it with a sticker-importer app (rename to `.wastickers` if the app asks). WhatsApp keeps animated and still stickers in separate packs, so when a pack contains any animated sticker, the still ones are saved as animated too.
