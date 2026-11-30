# Pickup · v0.1 (testing)

Write **guitar sheet music**, with **tablature** under the staff in any tuning. Pickup is a sibling of codeABC, built on its skeleton: the same layout, the 34 themes and 32 typefaces, the same settings, **PDF export**, and the same **GitHub sync with up to three repositories**. It's made to be added to the Home Screen on iPhone and iPad.

This is a testing version. There is no way to write notes in yet. You can link repositories, make and organise pieces, choose tunings and export PDFs.

---

## One view
Pickup has no separate Write and Score pages. Each piece opens as its score, with tablature when **TAB** is on.

## Tuning
Tap **Tuning** in the top bar (or press **⌘⇧T**).

- **Saved**: your favourite tunings. Tap one to use it, or tap its ★ to remove it.
- **Other tunings**: 27 tunings, including drop, open, lowered and alternative ones. Tap one to use it, or tap ☆ to add it to Saved.
- **Add custom tuning**: **Add tuning to favourites** sits at the top. Below it, six columns run from **string one** to **string six**. In each column, the top button opens a menu of the twelve notes from A to G♯, and the bottom button opens a menu of the octaves 1–5. Tap **Use this tuning** to apply it.

As on a guitar, string one is the highest (thinnest) string and string six is the lowest.

The chosen tuning is saved in the open piece as a `%%tuning` line, so it travels with the file to GitHub. New pieces also start in it. Saved tunings are kept on the device.

## Setting up GitHub
1. On github.com, create a **private** repository for your music, for example `my-guitar`.
2. Under **Settings → Developer settings → Personal access tokens → Fine-grained tokens**, generate a key. Give it access to only that repository, with **Contents** set to **Read and write**.
3. In Pickup, tap **link github repository**, paste the key and enter the repository as `owner/name`.

You can link up to three repositories, each with a name you choose. Pieces are `.abc` files, and folders in the repository are folders in the app. Pins, order and dates are kept in `.pickup.json`. Changes are committed automatically a few seconds after you make them. Pickup keeps its own settings and storage, separate from codeABC, even when both are hosted under the same GitHub Pages address.

## Install on iPhone / iPad
1. In this repository, open **Settings → Pages**, choose **Deploy from branch**, then `main` / root.
2. Open `https://<you>.github.io/Pickup/` in Safari.
3. Tap **Share → Add to Home Screen**.

## Files
| Path | What |
| --- | --- |
| `index.html` | The whole app |
| `sw.js`, `manifest.webmanifest` | Offline cache and install manifest |
| `icons/` | App icon (`icon.svg` is the source): the series' `❯` prompt and cursor, with a guitar pick |
| `vendor/` | abcjs, jsPDF, svg2pdf.js (and xml2abc / jQuery for MusicXML import) |
| `sounds/` | The seven guitar sounds (see `sounds/CREDITS.txt`) |

## Credits
- [abcjs](https://github.com/paulrosen/abcjs) by Paul Rosen and Gregory Dyke, MIT licence.
- Guitar samples from [tonejs-instruments](https://github.com/Makefully-Studios/tonejs-instruments) (MIT) and GeneralUser GS by S. Christian Collins (licence in `sounds/`).
- [jsPDF](https://github.com/parallax/jsPDF) and [svg2pdf.js](https://github.com/yWorks/svg2pdf.js), MIT licence.
