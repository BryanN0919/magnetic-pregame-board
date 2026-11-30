# Magnetic Pregame Board: Design System (MASTER)

> **Source of truth** for how the app looks. `DESIGN-PLAN.md` explains the reasoning; this file holds the rules. `tokens.css` holds the same values as CSS variables.
>
> **Version 2: "the board on the locker-room wall"**, designed with the **frontend-design** skill (anthropics/skills). It replaces version 1, the teal Flat Design produced with ui-ux-pro-max. That skill's raw output stays in `generated-baseline.md` for reference.

---

## 1. Product

A digital version of the magnetic board in an officials' locker room. Officials place magnets for players, coaches and officials to show NFHS and NCAA coverage (PCA), rotations and fields of vision, then save the diagram as an image. The users are officials, crew chiefs and mentors, on laptops, tablets and phones, in the minutes before tip-off.

---

## 2. Visual concept

The screen is the wall:

1. **Title strip:** a name plate on the wall, left aligned, with actions at the right edge.
2. **Board:** a white melamine surface in a **brushed-aluminum frame**, with the court printed on it.
3. **Marker tray:** the controls ride in an aluminum tray **under** the board, as markers and magnets do on a real one.

Principles:
- **Spend the boldness in one place.** Only the frame and tray have gradients and depth. Everything else is flat.
- **Color belongs to the coverage.** The interface has no hue: black, white, grey and metal. Every color on screen means something on the diagram.
- **Black means "on."** The primary action, the selected tool and any active toggle are Stripe Black, the color of a referee's shirt.
- **Write like a crew chief.** Use sentence case and short, plain sentences: no all-caps labels, no middle-dot strings, no arrows tacked onto button text.

---

## 3. Color

### 3a. Palette

| Name | Hex | Role |
|---|---|---|
| **Stripe Black** | `#000000` | Primary action (Save image), selected toggles and segments, focus ring, primary text |
| **Melamine** | `#FBFBF8` | The board surface, buttons, inputs, swatch rims |
| **Brushed Aluminum** | `#B9C0C6` | Frame and tray. Gradient `#E3E7EA` → `#A9B1B8`; tray lip `#8E979E` |
| **Block Wall** | `#D6DCDF` | Page background |
| **Graphite** | `#3B4247` | Secondary text and placeholders (8.9:1 on Melamine) |

Supporting values:
- **Control outline `#737C83`.** 4.2:1 on Melamine, which meets the 3:1 WCAG rule for control boundaries.
- **Tray text `#22282C`.** At least 8:1 on the tray.
- **Hover on Save `#2B2F33`.**

### 3b. Dark mode (the chrome only)

| Token | Value |
|---|---|
| Wall | `#1C2023` |
| Controls (surface) | `#2A2F33` |
| Text / secondary | `#F4F6F7` / `#B7C0C6` |
| Outline | `#7D878E` |
| "On" state, focus | `#FFFFFF` with black text |
| Frame/tray aluminum | `#5A636A` → `#2F353A` (lip `#1E2225`) |

**The board stays Melamine white in both themes.** A whiteboard is white, and a saved image must look the same to everyone.

### 3c. Board, court and coverage colors (fixed in every theme and in saved images)

These are the board's "chart" series. They carry meaning and never change.

| Series | Fill | Label / text |
|---|---|---|
| Board surface | `#FBFBF8` | n/a |
| Court / out-of-bounds apron / paint | `#FBFAF5` / `#E4E8EC` / `#DFE8F3` | Lines `#1B2733`, rim `#D9480F` |
| **Lead** coverage | `#D98200` (20% tint) | Label `#9A5800` (4.4:1 on tint) |
| **Trail** coverage | `#2563EB` | Label `#1D4ED8` (4.9:1) |
| **Center** coverage | `#15913F` | Label `#0F6E2F` (4.8:1) |
| Home / Visitor | `#FFFFFF` with `#1B2733` rim / `#7D1D2C` with `#3E0B14` rim | Digits `#111111` / `#FFFFFF` |
| Ball | `#E8711C` | n/a |
| Markers | `#D62828`, `#1D4ED8`, `#111111` | n/a |
| Vision cones | `#2F9E44` `#E03131` `#1C7ED6` `#F08C00` `#7048E8` `#495057` | n/a |
| Selected magnet | `#FFD43B` ring inside a 5px black ring, so it shows on white | n/a |
| Selected text box | 1.5px black dashed outline with white square handles | n/a |
| Official badge letter | White on Trail and Center; **black on Lead** (6.4:1) | n/a |

**Never color alone:** every zone is labeled (Lead, Trail, Center), every official has a letter, teams differ by fill **and** rim, and coaches are squares.

---

## 4. Typography

| Face | Weights | Use |
|---|---|---|
| **Big Shoulders** | 700, 800 | Wordmark (31px), Save button (20px), coverage labels on the court, bench and table labels, saved-image caption title. **Never used for digits on magnets or controls.** |
| **Atkinson Hyperlegible Next** | 400, 500, 700 | Every control, the tray's group names, hints, toasts, text boxes, and **every number** (jersey numbers, counts, font sizes, slider readouts, the caption date), with `font-variant-numeric: tabular-nums` |

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible+Next:wght@400;500;700&family=Big+Shoulders:wght@700;800&display=swap">
```

- **Scale:** a 1.25 ratio from 14px: **12** (hint, the minimum), **14** (controls, group names), **16** (inputs and selects, which also prevents iOS zoom), **20** (Save), **25**, **31** (wordmark). Coverage labels scale with the court.
- **Case:** sentence case only. This covers the coverage labels (Lead, Trail, Center), the bench labels (Home bench, Visitor bench, Scorer's table) and the tray's group names (Tools, Edit, Court, Crew, Coverage, Players).
- **Fallbacks:** `"Big Shoulders","Big Shoulders Display","Arial Narrow",Arial,sans-serif` and `"Atkinson Hyperlegible Next","Atkinson Hyperlegible",system-ui,sans-serif`.

---

## 5. Layout and spacing

```
 Block wall
 [▮▯ Pregame Board] [ Board name ............................. ] [Undo] [Redo] [Save image]
 ┏━━━━━━━━━━━━━━━━━━━━━━━━━ aluminum frame (10px) ━━━━━━━━━━━━━━━━━━━━━━━━━┓
 ┃  melamine board, court printed on it, hint note bottom-left              ┃
 ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
   ╔═ tray (inset 12px from the frame, lip on top) ═══════════════════════╗
   ║ selected official / text box (context row, closest to the board)     ║
   ║ Tools …  Edit …                                                       ║
   ║ Court …  Crew …  Coverage …  Players …                               ║
   ╚══════════════════════════════════════════════════════════════════════╝
```

- **Spacing scale:** 4, 8, 12, 16, 24, 32px. There are 8px between controls and 24px between groups. Siblings are spaced with `gap`, never margins.
- **Alignment:** everything is left aligned. Only the title strip's actions sit at the right edge.
- **Radius by role:**
  - Frame: 14px (10px on phones).
  - Board: 3px.
  - Tray: 0 at the top, 12px at the bottom.
  - Buttons and inputs: 6px; segments inside a group: 4px.
  - Swatches: round, because they are magnets.
- **Depth:** the frame has an inner highlight, and the tray a 2px drop. Nothing else has a shadow. Toasts and modals are flat black or Melamine.
- **Touch targets:** 40px with a mouse and 44px on touch screens. Swatches are 28px (36px on touch), with 8px between targets.
- **Phones (≤ 560px):** group names are hidden, the frame gets thinner, and the tray scrolls inside itself (capped at `min(36vh, 280px)`) so the board keeps most of the height.

---

## 6. Components

| Component | Spec |
|---|---|
| **Save image (primary)** | Stripe Black fill, white text, Big Shoulders 800 at 20px, sentence case, 6px radius, 40/44px tall. Hover changes to `#2B2F33`. There is exactly one per screen. |
| **Button** | Melamine fill, 1px `#737C83` outline, black text in Atkinson 500 at 14px, 6px radius. Hover darkens the outline to black. |
| **Toggle on / selected segment** | Stripe Black fill, white text, weight 700. |
| **Segmented control** | Melamine track with a 1px outline and 2px padding; segments have a 4px radius. Used for mutually exclusive choices only. |
| **Field chip** (Home 5, Font size 12) | Melamine chip with an outline. The value is a `<select>` in Atkinson 700 at 16px with tabular figures. |
| **Swatch** | A round "magnet" with a 2px Melamine rim and a 1px outline. When selected, the outline becomes a 2px black ring. |
| **Tray group name** | Atkinson 700 at 14px in tray text color, sentence case, before the group's controls. |
| **Context row** | Full width at the top of the tray, separated from the rest by a dashed rule beneath it. |
| **Hint** | A black note at 78% opacity in the board's bottom-left corner. White Atkinson 500 at 12px, written as plain sentences. |
| **Toast** | A black chip with white bold text, just below the title strip so it never covers the tray. Its wording matches the action ("Image saved…" after Save image). |
| **Focus** | A 2px black ring with a 2px offset (white in dark mode). The board itself shows a black 3px outline inside a white 6px band. |
| **Saved-image caption** | A black band. The title is in Big Shoulders 800 at 36px. The details are in Atkinson 500 at 22px, written as a comma list ("3-person crew, coverage shown, Nov 29, 2026"). |

---

## 7. Motion

- No motion on load.
- Controls change color over 120ms in response to a press or hover.
- Magnets follow the pointer one to one.
- Under reduced motion, every transition is 0ms.

---

## 8. Accessibility checklist

- [x] Text ≥ 4.5:1 and control outlines ≥ 3:1, in light and dark.
- [x] Visible focus on every control and on the board.
- [x] 40/44px targets with 8px spacing.
- [x] Meaning is never shown by color alone.
- [x] Every number is set in Atkinson Hyperlegible Next. No text is under 12px.
- [x] Dragging is never the only way to move something. The board takes keyboard focus, `]`/`[` pick a magnet, and the arrow keys move it (Shift 5 ft, Alt ¼ ft) in screen direction, with a live region announcing each selection.
- [x] No horizontal page scroll from 360 to 1440px wide. Reduced motion is respected.

---

## 9. Anti-patterns for this app

**Visual**
- ❌ A hue in the interface (teal, blue, orange or green buttons). It competes with, or is mistaken for, Lead, Trail or Center.
- ❌ Tinted near-black standing in for black. The shirt is `#000`; secondary text is Graphite.
- ❌ All-caps eyebrow labels and tracked-out caps on group names or court labels.
- ❌ Middle-dot meta strings ("A · B · C") in hints or captions. Use sentences or commas.
- ❌ A condensed or display face for digits. Use Atkinson for all numbers.
- ❌ Gradients or shadows outside the frame and tray. Depth belongs to the aluminum only.
- ❌ Decorative court art (hardwood grain, logos, crowds), and theme-dependent board colors.
- ❌ One radius on everything. Radius follows role: frame, tray, button, segment, magnet.

**Interaction**
- ❌ The toolbar back above the board, or in a floating card. The tray lives under the board.
- ❌ Toasts or overlays that cover the tray or the court.
- ❌ Hover-only information, controls under 40px, or controls less than 8px apart.
- ❌ Dragging as the only way to move or remove something.
- ❌ Destructive actions that can't be undone, modals on open, or anything that needs an account.

---

## 10. Provenance

| Decision | Source |
|---|---|
| Concept, palette, type, layout and the "generic default" review | `DESIGN-PLAN.md` (frontend-design skill, two passes: plan → review → build) |
| Atkinson Hyperlegible Next for all numbers and small text | Kept from version 1, at the user's request that numbers and small text be highly readable |
| Coverage, team and marker colors | Unchanged from earlier versions, because they carry meaning |
| Keyboard control | Kept from the keyboard update; the ui-ux-pro-max rule for alternatives to dragging |
