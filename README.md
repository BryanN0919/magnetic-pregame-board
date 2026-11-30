# Magnetic Pregame Board

A digital magnetic board that basketball officials can use for pregame conferences and mentoring. You can lay out players, coaches and officials on a half or full court, show 2- and 3-person primary coverage areas (PCA) and fields of vision, draw plays, add notes, and save the result as an image.

It works on computers, tablets and phones. Everything runs in the browser: there is no account, no server and no build step.

**Live site:** https://bryann0919.github.io/magnetic-pregame-board/ (once GitHub Pages is turned on; see [Publishing](#publishing))

## Features

### Court
- **Half or full court** with NFHS markings: lane spaces, a 19'9" three-point line, free-throw circles and 28-foot coaching box marks.
- **Auto / Sideways / Upright** sets which way the court runs. Auto picks the best fit for the screen.
- **Flip left/right** and **Flip top/bottom** mirror the court. Labels stay readable.
- **Table & benches** (full court only) adds the scorer's table and the Home and Visitor benches along the sideline. **Swap benches** switches which end each team's bench is on.
- **Heavy boundary lines** are drawn just outside the playing court, so you can see at a glance whether a magnet is in or out.

### Officials and coverage
- **2-person or 3-person crew.**
- **PCA overlay** shades the Lead, Trail and Center areas, following IAABO Co3 mechanics:
  - **Lead:** from the end line up to the free-throw line extended, and from the Lead's sideline to the middle of the lane. The Lead's area stops at the three-point arc.
  - **Trail:** everything above the free-throw line extended, from the Trail's sideline to the far lane line. Below the free-throw line extended, the Trail also covers the area behind the three-point line on the Lead/Trail side.
  - **Center:** from the end line to the division line, covering the far half of the lane below the free-throw line extended and everything from the far lane line to the Center's sideline.
- **Switch Lead side**, **Switch end** and **Set officials** reposition the crew and the overlay. Switch end and Table & benches work on the full court only, and say so when they're unavailable.
- **Color-coded officials:** each badge matches its PCA color, with the Lead in orange, the Trail in blue and the Center in green.
- **L/C/T or R/U1/U2 labels.** Officials can be labeled by position or by crew title. Tap an official to assign R, U1 or U2. In a 2-person crew the titles are R and U.
- **Fields of vision:** tap an official to turn on an adjustable vision cone. Drag the cone's handle to aim it and set its length, or use the Width and Length sliders. The cone's color can be changed. **Vision cones** shows or hides every official's cone at once.

### Players and coaches
- **Home and Visitor players:** choose 0–5 players per team. Tap a player to relabel them, for example with a jersey number.
- **Coaches:** choose 0–2 per team (HC, AC). Coaches are drawn as rounded squares, and they line up in front of their own bench.
- **Ball:** shows or hides the ball.

### Drawing and notes
- **Pen**, **Arrow** and **Eraser** tools, in red, blue or black. The Eraser removes one stroke or arrow at a time. **Erase ink** clears every drawing.
- **Text boxes:** tap **+ Text** and type directly on the board. Tap a box to edit it, drag it to move it, and drag any edge or corner to resize it. The Text Box row sets the font size (8–72), color, word wrap, left/center/right alignment and background.

### Keyboard control
Officials who can't drag, or would rather not, can do everything from the keyboard:

| Key | What it does |
|---|---|
| **Tab** | Move focus onto the board. A black-and-white outline shows it's active. |
| **]** or **N** / **[** or **P** | Select the next / previous magnet: officials (Lead, Center, Trail), then Home players, Visitor players, coaches, the ball and text boxes. |
| **Arrow keys** | Move the selected magnet or text box 1 ft in that direction on screen, even when the court is flipped or turned. |
| **Shift + arrow** / **Alt + arrow** | Move 5 ft / move ¼ ft. |
| **Enter** | Edit the selected text box, rename the selected player or coach, or jump to the selected official's controls. |
| **Delete** | Remove the selected text box. |
| **Esc** | Clear the selection. |
| **Tab** first, then **Enter** | The first Tab stop is a “Skip to the board” link. |

**Drawing without a mouse.** Choose **Pen** or **Arrow**, focus the board, and press **Enter** (or just an arrow key) to start at the middle of the court, or where your last line ended. The arrow keys draw (Shift 5 ft, Alt ¼ ft), **Enter** finishes the line and **Esc** cancels it. With **Eraser** chosen, **Delete** erases the last line or arrow drawn. Undo works on all of these.

A burst of arrow presses on one magnet undoes as a single step. Screen readers announce each magnet as it's selected.

### Where the controls are
The controls sit in the tray under the board, ordered by how often you use them:
- **Status line** (top): tells you what to do next. When an official or text box is selected, its controls appear here.
- **Tools and Edit**: always visible.
- **Board setup**: the court, crew, coverage and player settings, plus **Reset board**. Open and close it with the **Board setup** button. It starts open on wide screens and closed on phones, and the board remembers your choice.

**Reset board** and **Erase ink** ask you to confirm first. Press Escape or Cancel to keep the board. After you confirm, a notice at the bottom of the board offers **Undo**.

### Saving and editing
- **Save image** saves the board as a PNG. The file is named after the board name entered at the top. If the name is blank, the file is named `pregame-board-YYYY-MM-DD.png`. The board name and the crew details are printed along the bottom of the image.
- **Undo / Redo** work for every change. On a computer, use Ctrl+Z / ⌘+Z to undo, and Ctrl+Y or Shift+Ctrl+Z / Shift+⌘+Z to redo.
- **Autosave:** each device remembers its last board in the browser.

## Design system

The app is styled as **the magnetic board on a locker-room wall**: a white melamine board in a brushed-aluminum frame, with the controls in a marker tray under it. The interface itself is black, white and metal, like a referee's shirt, so the only color on screen is the coverage diagram.

- [`DESIGN-PLAN.md`](design-system/magnetic-pregame-board/DESIGN-PLAN.md) is the plan, written with the [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) skill before any code changed. It includes the review of which first ideas were too generic.
- [`MASTER.md`](design-system/magnetic-pregame-board/MASTER.md) holds the rules: palette, typography (Big Shoulders for headings, Atkinson Hyperlegible Next for every control and number), spacing, components, accessibility and anti-patterns.
- `tokens.css` has the same values as CSS variables. `generated-baseline.md` keeps the earlier ui-ux-pro-max output for reference.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app. The page, its styles and its code are all in this one file. |
| `favicon.svg` | The striped referee icon shown in the browser tab. |
| `apple-touch-icon.png` | The icon used when someone adds the board to a phone or tablet home screen. |

The only outside request is for two Google Fonts: **Big Shoulders** for headings and **Atkinson Hyperlegible Next** for everything else, including every number. If those fonts can't load, the board falls back to the device's system fonts.

## Running it locally

Double-click `index.html`, or serve the folder with any static web server. For example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publishing

**GitHub Pages (this repository)**
1. In the repository, open **Settings → Pages**.
2. Under "Build and deployment," choose **Deploy from a branch**, then select **main** and **/ (root)**.
3. After a minute or two, the site is live at `https://bryann0919.github.io/magnetic-pregame-board/`.

GitHub Pages only works on a public repository unless you have a paid GitHub plan.

**Other free hosts:** this repository's files can also be uploaded to Netlify Drop (https://app.netlify.com/drop), Cloudflare Pages, or any web host.

## Using it on a phone or tablet

Open the site and choose **Add to Home Screen**, which opens the board like an app. On iPhone and iPad this is in the Share menu. On Android it's in the browser's ⋮ menu.

## Notes

- **Boards stay on each device.** Nothing is sent to a server, so each official you mentor keeps their own board in their own browser.
- **If a browser blocks the download,** Save image shows the picture on screen instead. Press and hold it (or right-click it) and choose Save Image.
