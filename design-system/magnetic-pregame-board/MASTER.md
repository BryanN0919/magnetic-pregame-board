# Magnetic Pregame Board: Design System (MASTER)

> **Source of truth.** Every page and canvas drawing in this project follows this file.
> If `pages/<page>.md` exists, its rules override this file for that page. No page overrides exist yet.
>
> Generated with the **ui-ux-pro-max** skill, then adapted for this product (see "Provenance" at the end).
> The skill's raw output is kept beside this file: `generated-baseline.md`, `generated-tokens.css` and `generated-tokens.json`.
> The tokens the app actually uses are in `tokens.css`.

---

## 1. Product

| | |
|---|---|
| **What it is** | A digital magnetic board. Officials place magnets for players, coaches and officials to show coverage areas (PCA), rotations and fields of vision, for **NFHS** (high school) and **NCAA** (college) mechanics. |
| **Who uses it** | Basketball officials, mentors and crew chiefs. They use it in pregame conferences, at clinics and in one-on-one mentoring, on laptops, tablets on a scorer's table, and phones in a locker room. |
| **Single job** | Build a clear diagram fast, then share it as an image. |
| **Product type** | Interactive tool (canvas editor), not a marketing site. There is no hero and no landing page. The board itself is the first screen. |

---

## 2. UI style: Flat Design (tool variant)

The skill matched this product to **Flat Design** (best for web apps, dashboards and tools: 2D, clean lines, simple shapes, low-risk accessibility).

How it applies here:

- **The chrome is flat.** Toolbars, buttons and panels use solid fills and 1px borders. Nothing in the chrome gets gradients, glass or drop shadows.
- **Only the magnets have depth.** Magnets get a soft shadow because they are physical objects sitting on a board, and the shadow tells the user they can be dragged. Nothing else gets a shadow.
- **The board is the hero.** It takes all remaining height, and the controls wrap above it.
- **Hover and press feedback** change color or background only, with no scaling that shifts the layout. Transitions last 150 ms.
- **Selected state is a solid ink fill** (`--ink` background with `--surface` text). This mirrors a referee's black-and-white stripes.

---

## 3. Color palette

### 3a. Interface colors (chrome)

The interface is a neutral slate with a slight teal tint and a deep **whistle-teal** primary. Teal was chosen because it is **not used by any coverage area, team or marker**. An interface color must never be confused with meaningful board color.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#EDF1F1` | `#0A1113` | Page background |
| `--surface` | `#FFFFFF` | `#121C1F` | Toolbar, panels, inputs |
| `--surface-2` | `#F3F6F6` | `#1A262A` | Buttons, segmented controls, chips |
| `--border` | `#C9D3D3` | `#2C3C40` | Dividers and control outlines (decorative) |
| `--border-strong` | `#8A9A9C` | `#4A5E63` | Hovered or active control outlines |
| `--ink` | `#0E1A1C` | `#E5EEEE` | Primary text; fill for the selected state |
| `--muted` | `#4A5A5D` | `#9DB0B2` | Group labels, secondary text (7.2:1 / 7.7:1) |
| `--primary` | `#0F766E` | `#2DD4BF` | Primary action (Save image), focus ring, slider accent |
| `--primary-hover` | `#115E59` | `#5EEAD4` | Primary action, hovered |
| `--on-primary` | `#FFFFFF` | `#042F2E` | Text on primary (5.5:1 / 7.8:1) |
| `--ring` | `#0F766E` | `#5EEAD4` | Keyboard focus outline (2px, 2px offset) |
| `--danger` | `#B42318` | `#F97066` | Destructive confirmations (reserved) |
| `--stage` | `#2E3A40` | `#2E3A40` | Area around the court inside the board frame |
| `--stage-rim` | `#7F8E93` | `#56666B` | Board frame (the "whiteboard" edge) |

All text pairs meet **WCAG AA (4.5:1)**. Measured values: ink on surface 17.8:1 (light) and 14.7:1 (dark); muted on surface-2 6.6:1 (light) and 6.9:1 (dark).

### 3b. Board and court colors (always the same; the court is a printed object)

| Token | Hex | Use |
|---|---|---|
| `court` | `#FBFAF5` | Playing surface |
| `out-of-bounds` | `#E4E8EC` | Area outside the lines |
| `paint` | `#DFE8F3` | Lane and center circle |
| `line` | `#1B2733` | Court lines (boundary lines drawn heavier, outside the court) |
| `rim` | `#D9480F` | Ring |

### 3c. Data and "chart" colors (coverage, teams, annotations)

These colors carry **meaning**, so they are fixed across the app and in saved images. They are this product's equivalent of chart series colors.

| Series | Fill / series color | Label text color (on its tint) | Notes |
|---|---|---|---|
| **Lead** PCA | `#D98200` | `#9A5800` (4.4:1) | Zone tint = fill at 20% alpha |
| **Trail** PCA | `#2563EB` | `#1D4ED8` (4.9:1) | |
| **Center** PCA | `#15913F` | `#0F6E2F` (4.8:1) | |
| Home team | `#FFFFFF` fill, `#1B2733` rim | `#111111` numbers | |
| Visitor team | `#7D1D2C` fill, `#3E0B14` rim | `#FFFFFF` numbers (10:1) | |
| Ball | `#E8711C` | n/a | |
| Marker: red / blue / black | `#D62828` / `#1D4ED8` / `#111111` | n/a | Pen and arrows |
| Vision cones (choices) | `#2F9E44` `#E03131` `#1C7ED6` `#F08C00` `#7048E8` `#495057` | n/a | Default to the official's PCA hue |
| Selection | `#FFD43B` | n/a | Selection ring and dashed outline |

**Rules for meaningful color:**
1. **Never use color alone.** Every PCA zone carries a text label (LEAD, TRAIL, CENTER). Every official carries a letter (L, C, T or R, U1, U2). Teams differ by fill **and** rim. Coaches differ by **shape**: rounded squares, not circles.
2. **Text on a colored badge is chosen by contrast.** Use white on Trail, Center and Visitor, and **ink `#111111` on Lead orange** (6.4:1; white would only reach 2.9:1).
3. **Zone labels use the darker label color**, never the fill color.

---

## 4. Typography

| Role | Family | Weights | Where |
|---|---|---|---|
| **Heading / display** | **Barlow Condensed** | 600, 700 | Wordmark, primary button label, PCA zone labels, bench and table labels, saved-image title |
| **Body / UI** | **Atkinson Hyperlegible Next** | 400, 500, 700 | All controls, inputs, hints, toasts, group labels, text boxes |
| **Numbers, stats, small text** | **Atkinson Hyperlegible Next** with `font-variant-numeric: tabular-nums` | 700 for magnets | Jersey numbers, official letters, counts, font sizes, slider readouts, captions |

**Why this pairing.** The skill's *Sports/Fitness* pairing gave us Barlow Condensed for headings. Its body slot is filled with **Atkinson Hyperlegible Next** (Braille Institute), which the skill's `google-fonts` search returned for "hyperlegible, low vision." Atkinson clearly separates **1 / l / I** and **0 / O / 8 / B**. That matters on a magnet the size of a fingertip, read from across a locker room.

**Rule: Atkinson Hyperlegible Next is required for every number and every piece of text 14px or smaller.** The condensed display face is only used at 16px and above, and never for digits on magnets.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible+Next:wght@400;500;700&family=Barlow+Condensed:wght@600;700&display=swap">
```

**Fallback stacks**
- Display: `"Barlow Condensed", "Arial Narrow", Arial, sans-serif`
- Body/data: `"Atkinson Hyperlegible Next", "Atkinson Hyperlegible", system-ui, -apple-system, "Segoe UI", sans-serif`

**Type scale (px)**

| Token | Size | Line height | Use |
|---|---|---|---|
| `--text-xs` | 12 | 1.35 | Uppercase group labels (700, +0.08em tracking). This is the **minimum** size. |
| `--text-sm` | 14 | 1.4 | Buttons, chips, hints, toasts |
| `--text-md` | 16 | 1.5 | Inputs (prevents iOS zoom), selects, label field |
| `--text-lg` | 20 | 1.2 | Primary button (display face) |
| `--text-xl` | 24 | 1.1 | Wordmark (display face) |

Magnet labels scale with the court. Their minimum on-screen magnet radius is 15px, which keeps digits at 11px or larger.

---

## 5. Spacing scale

The skill's density dial was set to 7 (standard). Base unit: 4px.

| Token | px | Use |
|---|---|---|
| `--space-1` | 4 | Gap inside a segmented control; swatch gap |
| `--space-2` | 8 | Gap between controls; minimum gap between touch targets |
| `--space-3` | 12 | Toolbar padding; header gap |
| `--space-4` | 16 | Page side gutter (minimum); gap between control groups |
| `--space-5` | 24 | Modal padding |
| `--space-6` | 32 | Reserved for page sections |
| `--space-7` | 48 | Reserved |

Spacing between siblings always uses `gap` in flex or grid layouts, never margins.

**Radius:** `--radius-sm` 6px (inner segment buttons, swatches), `--radius-md` 8px (buttons, inputs), `--radius-lg` 12px (toolbar panel, board frame, modal).

**Elevation:** the chrome has **no shadows** (Flat Design). Magnets use `0 r*0.12 r*0.35 rgba(0,0,0,.35)`. Modals and toasts use a single `0 8px 24px rgba(0,0,0,.25)` because they float above the page.

**Touch targets:** controls are at least **40px tall** with a mouse and at least **44px** on touch screens (`@media (pointer: coarse)`), with at least 8px between targets. Color swatches are 28px on desktop and 36px on touch screens.

---

## 6. Components

### Buttons

| Variant | Spec |
|---|---|
| **Primary** (Save image) | `--primary` fill, `--on-primary` text, Barlow Condensed 700 at 18–20px, uppercase, +0.04em tracking, radius 8px, height 40/44px, padding 0 18px. Hover changes to `--primary-hover`. **Exactly one primary button per screen.** |
| **Secondary** (Undo, Redo, Reset, toggles) | `--surface-2` fill, 1px `--border`, `--ink` text, Atkinson 500 at 14px, radius 8px. Hover changes the border to `--border-strong`. |
| **Toggle, on** (`aria-pressed="true"`) | `--ink` fill, `--surface` text, `--ink` border. |
| **Segmented control** | `--surface-2` track, 1px `--border`, 3px inset. Each segment has radius 6px; the selected segment uses an `--ink` fill. Use it for mutually exclusive choices only (Half/Full, crew size, tool). |
| **Disabled** | 45% opacity, default cursor; the button keeps its label. |
| **Focus** | 2px `--ring` outline with a 2px offset on every interactive element. Never remove it. |

```css
.btn-primary{background:var(--primary);color:var(--on-primary);font:700 var(--text-lg)/1 var(--font-display);
  text-transform:uppercase;letter-spacing:.04em;border:0;border-radius:var(--radius-md);min-height:var(--target);padding:0 18px;cursor:pointer;transition:background-color .15s ease}
.btn-primary:hover{background:var(--primary-hover)}
.btn{background:var(--surface-2);color:var(--ink);border:1px solid var(--border);border-radius:var(--radius-md);
  font:500 var(--text-sm)/1 var(--font-body);min-height:var(--target);padding:0 12px;cursor:pointer;transition:border-color .15s ease,background-color .15s ease}
.btn:hover{border-color:var(--border-strong)}
.btn[aria-pressed="true"]{background:var(--ink);color:var(--surface);border-color:var(--ink)}
:focus-visible{outline:2px solid var(--ring);outline-offset:2px}
```

### Cards and panels

| Variant | Spec |
|---|---|
| **Toolbar panel** | `--surface` fill, 1px `--border`, radius 12px, padding 12px, **no shadow**. Groups wrap and are separated by 16px gaps. Each group starts with a 12px uppercase `--muted` label. |
| **Context row** (vision, text box) | Full width inside the toolbar, separated by a 1px dashed `--border` top rule. It appears only while an official or text box is selected. |
| **Field chip** (Home 5, Font size 12) | `--surface-2` fill, 1px `--border`, radius 8px. The label is in Atkinson, and the value is a native `<select>` set in Atkinson 700 with tabular numbers. |
| **Board frame** | `--stage` fill, 6px `--stage-rim` border, radius 12px. The court sits centered inside it. |
| **Modal card** | `--surface`, radius 12px, padding 24px, the single floating shadow, max width 900px. |
| **Toast** | `--ink` fill, `--surface` text, 14px, radius 8px, pinned to the bottom center above the safe area. |

### Inputs
16px Atkinson text (so iOS doesn't zoom), `--surface` fill, 1px `--border`, radius 8px, height 40/44px. Placeholder text uses `--muted`. The focus state uses the `--ring` outline.

### Magnets (on-canvas components)
- **Player:** a circle with radius 1.6 ft, scaled to the court (minimum 15px on screen). Its number is Atkinson 700.
- **Coach:** a rounded square with the same footprint and HC/AC in Atkinson 700. It uses its team's colors.
- **Official:** a striped ring around an inner badge in the official's PCA color. The letter is chosen by contrast, per §3c.
- **Ball:** radius 1.05 ft, with seams.
- **Selection:** a 2.5px `#FFD43B` ring 4px outside the magnet's edge.

---

## 7. Motion

The skill's motion dial was set to 2 (subtle). This is a working tool, so it has **no scroll reveals and no entrance choreography**.
- Control hover and pressed states: 150 ms `ease` on color, background and border only.
- Magnets follow the pointer 1:1 with no easing.
- `prefers-reduced-motion: reduce` sets every transition to 0 ms.

---

## 8. Accessibility checklist (this product)

- [x] Text contrast ≥ 4.5:1 in light and dark. Large zone labels ≥ 3:1, and they actually reach ≥ 4.3:1.
- [x] Visible focus ring on every control.
- [x] Touch targets 40px with a mouse and 44px on touch screens, with ≥ 8px spacing.
- [x] Meaning is never conveyed by color alone (labels, letters, shapes).
- [x] Inputs are 16px (no iOS zoom). The viewport allows pinch-zoom.
- [x] No horizontal page scroll from 360px to 1440px wide. The board fills the remaining height.
- [x] `cursor: pointer` on every clickable control. The canvas cursor changes with the tool and the resize handle.
- [x] Reduced motion is respected.
- [x] Dragging is never the only way to move something (WCAG 2.1.1, 2.5.7). The board takes keyboard focus, `]`/`[` cycle through magnets, the arrow keys move them by 1 ft (Shift 5 ft, Alt ¼ ft) in screen direction, and a polite live region announces each selection.

---

## 9. Anti-patterns to avoid for this type of app

**Visual**
- ❌ **Interface color that matches a meaningful board color.** Don't use orange, blue or green buttons, or a red primary. They read as Lead, Trail, Center or the red marker.
- ❌ **Condensed or display fonts for numbers.** Narrow digits make 1/7 and 3/8 hard to tell apart on a small magnet. Use Atkinson Hyperlegible Next for all digits.
- ❌ **Text smaller than 12px** anywhere in the interface. That includes hints, captions and labels.
- ❌ **Gradients, glass or shadows on chrome.** They compete with the board. Only magnets get depth.
- ❌ **Emoji as icons.** Use text labels or simple glyph arrows (⇆ ⇅ ↶ ↷) that act as text.
- ❌ **Decorative court art** (wood grain, team logos, crowd photos). They lower contrast for the magnets, and the board must stay neutral for any team.

**Data and meaning**
- ❌ **Color-only coverage.** A zone without its LEAD/TRAIL/CENTER label, or an official without a letter.
- ❌ **Changing the meaning of PCA colors** between screens, themes or the saved image.
- ❌ **Theme-dependent board colors.** The court looks the same in dark mode, so the saved image matches every viewer.
- ❌ **Mixing NFHS and NCAA markings silently.** Label which rule set a diagram follows, for example in the board name or a text box.

**Interaction**
- ❌ **Hover-only controls or tooltips that hide required information.** Officials use this on tablets.
- ❌ **Tiny, tightly packed toggles** (under 40px, or less than 8px apart) in the toolbar.
- ❌ **Dragging as the only way to move a magnet.** Every magnet and text box must also be movable with the keyboard.
- ❌ **Dragging as the only way to remove something.** Every object can also be removed with a button (Delete text, the player count, Undo).
- ❌ **Destructive actions with no way back.** Reset, Erase ink and Delete can always be undone.
- ❌ **Blocking the board with modals or onboarding.** The board must work on first open, with sample magnets already placed.
- ❌ **Layout shift on hover or selection.** Context rows appear below the main controls and don't move the court sideways.
- ❌ **Auto-saving to a server or requiring an account.** Boards stay on the device.

---

## 10. Provenance

| Decision | Source |
|---|---|
| Flat Design style, density 7, motion 2 | `search.py "productivity whiteboard canvas tool" --design-system --density 7 --motion 2` → **Flat Design** |
| Rejected: "Vibrant & Block-based" with team red `#DC2626` | First query, "sports officiating coaching tool…": a fan-engagement landing pattern. Red collides with the red marker and the Visitor maroon. |
| Rejected: generated teal `#0D9488` + orange accent `#EA580C` used as is | The orange accent collides with **Lead**. The teal was darkened to `#0F766E` to give 5.5:1 contrast with white text. |
| Barlow Condensed heading | `--domain typography "sports athletic condensed"` → *Sports/Fitness* pairing |
| Atkinson Hyperlegible Next for body, numbers and small text | `--domain google-fonts "hyperlegible accessibility low vision"`, plus the user's rule that numbers and small text must be highly readable |
| Never color alone; legends and labels | `--domain ux "color only meaning"` and `--domain chart "categorical accessible colorblind"` |
| 44px touch targets, 8px spacing | `--domain ux "touch target size mobile"` |
