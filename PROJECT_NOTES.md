# Project notes (status as of 10 Dec 2026)

Live: https://l904tech.github.io/PictureWall/ (published by GitHub Actions on every push to main).
Version label in the panel ("Version 10 Dec 21:30"); add ?v=NNNN to the address if the headset shows an old one.

## What's in it
- WebXR mixed-reality photo wall for the Quest 3: curved wall, three rows, endless scroll with glide,
  pinch to open a photo full size and swipe, two-handed pinch to move/resize. Layout and photos remembered.
- Photos: "Browse folders" opens the full file browser (Download, Pictures…); "Choose photos" opens the gallery picker
  (only shows catalogued media). Photos are resized to 1600 px and stored in the browser (IndexedDB) on the headset.
  Choosing again REPLACES the set.
- three.js bundled in vendor/. Offline support (sw.js) and installable manifest + icons.

## Open ideas / next steps (owner is thinking about enhancements)
- Add more photos without replacing; remove single photos; slideshow mode; frame styles.
- Original goal was a sideloaded APK: could be built on GitHub Actions with Meta's Bubblewrap (see the T5 repo notes).
- Possible self-hosting on the owner's Synology NAS over Tailscale.
