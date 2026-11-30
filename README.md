# Pregame Board

A magnetic pregame board for basketball officials. It works on computers, tablets and phones.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole app. The page, its styles and its code are all in this one file. |
| `favicon.svg` | The striped icon shown in the browser tab. |
| `apple-touch-icon.png` | The icon used when someone adds the board to an iPhone or iPad home screen. |

There is no build step and no server code. Any service that hosts plain web pages will work. The only outside request is for the two Google Fonts. If those fonts can't load, the board falls back to the device's system fonts.

## Publish it (free options)

Pick one of these:

**Netlify Drop (easiest, about 1 minute)**
1. Go to https://app.netlify.com/drop
2. Drag the whole `pregame-board` folder onto the page.
3. Netlify gives you a link right away. Create a free account to keep the link and give it a custom name, such as `yourboard.netlify.app`.

**GitHub Pages**
1. Create a new public repository and upload the three files (not the folder itself) to its root.
2. Open Settings → Pages, choose "Deploy from a branch," and select `main` / root.
3. The site goes live at `https://<your-username>.github.io/<repo-name>/`.

**Cloudflare Pages**
1. In the Cloudflare dashboard, go to Workers & Pages → Create → Pages → Upload assets.
2. Upload the folder. You get a link like `pregame-board.pages.dev`.

**Your own website or host**
Upload the three files to any folder on your web host, such as `/pregame-board/`.

To try the board without publishing, double-click `index.html` and it opens in your browser.

## Using it on a phone or tablet

Open the link and choose "Add to Home Screen." On iPhone and iPad this is in the Share menu. On Android it's in the browser's ⋮ menu. The board then opens like an app.

## Notes

- **Saved boards stay on each device.** Each device remembers its own board in the browser. Nothing is sent to a server, and the officials you mentor each have their own copy.
- **Save image.** This saves a PNG to the device's downloads. If a browser blocks the download, the image opens on screen instead, and you can press and hold it (or right-click it) and choose Save Image.
- **Table and benches.** On the full court, Table & benches adds the scorer's table and the Home and Visitor benches along the top sideline. Swap benches switches which end each team's bench is on. Use Flip ⇅ to put them along the bottom.
- **Fields of vision.** Tap an official, turn on Field of vision, then drag the round handle at the end of the cone to aim it and set its length. Use the sliders for width and length and the swatches for color. Vision cones (in the PCA row) turns every official's cone on or off at once.
- **Text boxes.** Tap + Text and type right in the box. Tap a box any time to edit its words, drag it to move it, and tap off it (or press Esc) when you're done. An empty box removes itself. Drag any edge or corner square to resize it. Use the Font size list, color swatches, Word wrap, Left/Center/Right alignment and Background button to style it. To remove a text box, use Delete text or tap it with the Eraser.
- **Undo.** Use the ↶ Undo / Redo ↷ buttons at the top, or Ctrl+Z / ⌘+Z on a computer.
