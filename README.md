# ABC Play Box

A learning and play app for young children: about 570 picture words in 30 groups, letters A to Z with tracing, phonics and blending, counting 1 to 20, eight quick games (Word Snake, Rocket Rush, Match Lines, Memory Cards, Bubble Pop, Odd One Out, Word Builder, Sort It), and Ollie the talking owl.

Everything is one web page (`index.html`). Words are spoken by the device's own voice, so turn the volume up.

## Put it online with GitHub Pages

1. Upload every file in this folder to the main branch of a public repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**, pick **main** and **/(root)**, then **Save**.
4. After a minute or two the app is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Add it to a phone's home screen

- **Android (Chrome):** open the link, tap the ⋮ menu, then **Add to Home screen** or **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

It opens full screen with the owl icon and keeps working offline after the first visit.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Lets the app open without internet |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Owl app icons |
| `thumb.png` | Preview picture for links |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
