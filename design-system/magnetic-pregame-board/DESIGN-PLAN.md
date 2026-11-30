# Redesign plan: "the board on the locker-room wall"

Written with the **frontend-design** skill (anthropics/skills) **before** any code changed. This plan replaces the earlier ui-ux-pro-max visual direction. MASTER.md and tokens.css are rewritten from this plan.

## Subject, audience, job

- **Subject:** the physical magnetic board that hangs in an officials' locker room before a game. It is a white melamine board in a brushed-aluminum frame, with a court printed on it, round magnets, and a marker tray along the bottom edge holding the markers and the eraser.
- **Audience:** basketball officials, crew chiefs and mentors (NFHS and NCAA), using laptops, tablets and phones in the minutes before tip-off.
- **Job:** set up a coverage diagram quickly, talk it through, save the picture.

Everything in the design comes from that object and from the officials' own uniform.

## Palette (5 named colors)

| Name | Hex | Role |
|---|---|---|
| **Stripe Black** | `#000000` | The black of the referee's shirt. Primary action (Save image), selected toggles, focus ring, text on light surfaces. It is true black, not a tinted near-black. |
| **Melamine** | `#FBFBF8` | The whiteboard surface. The court is printed on it, and buttons, inputs and panels use it. |
| **Brushed Aluminum** | `#B9C0C6` | The board frame and the marker tray. It gets a light-to-dark gradient (`#E3E7EA` → `#A9B1B8`) because it is a metal extrusion, not decoration. |
| **Block Wall** | `#D6DCDF` | The painted cinder-block wall the board hangs on: the page background. |
| **Graphite** | `#3B4247` | Secondary text, idle borders, and group names on the tray (8.9:1 on Melamine, 6.6:1 on Aluminum). |

**The interface has no hue of its own.** It is black, white, grey and metal, like the official's shirt and the board. Every color on screen comes from the diagram itself: the Lead, Trail and Center coverage areas, the two teams, the ball and the markers. These colors are unchanged from the current design because they carry meaning.

Dark mode keeps the same idea. The wall becomes `#1C2023`, the tray darker aluminum (`#4A5258` → `#2F353A`), and the controls become white-on-graphite. The **board stays white**, because a whiteboard is white and the saved image should look the same for everyone.

## Type

| Face | Role |
|---|---|
| **Big Shoulders** (700/800) | Built for Chicago civic signage: athletic, condensed and sturdy, close to gym banners and stenciled locker-room signs. Used for the wordmark, the Save button, the coverage labels on the court, bench and table labels, and the saved-image caption. **Never used for numbers.** |
| **Atkinson Hyperlegible Next** (400/500/700) | Every control, every number (jersey numbers, counts, font sizes, slider values) and all small text, with tabular figures. Kept from the last pass because it can't confuse 1/l/I or 0/O. |

The two faces are clearly distinct: a tall condensed display face and a wide, open humanist face.

- **Scale (Elements of Typographic Style, 1.25 ratio from 14px):** 12, 14, 16 (inputs), 20, 25, 31.
- **Case:** sentence case everywhere. The coverage labels become **Lead / Trail / Center**, the way the IAABO manual prints them. The tray's group names become **Tools, Court, Crew, Coverage, Players, Edit** instead of tracked-out all-caps labels.

## Layout concept

The page is that wall: a title strip, the framed board, and the **tray under the board**. On a real board the markers and magnets live in a tray below it, not in a toolbar above it.

```
 block wall ────────────────────────────────────────────────────────────
 ▮▯ Pregame Board   [ Board name ........................ ]  Undo  Redo  [ SAVE IMAGE ]
 ┏━━━━━━━━━━━━━━━━━━━━━━ brushed aluminum frame ━━━━━━━━━━━━━━━━━━━━━━┓
 ┃  melamine                                                            ┃
 ┃          ┌──────── printed court ────────┐                           ┃
 ┃          │  Lead   Trail   Center  ○ ● ○ │                           ┃
 ┃          └───────────────────────────────┘                           ┃
 ┃ (hint, bottom-left, plain sentences)                                 ┃
 ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
 ╔═ marker tray (aluminum lip, controls sit in it) ═════════════════════╗
 ║ [context row: selected official or text box, closest to the board]   ║
 ║ Tools [Move|Pen|Arrow|Eraser] ● ● ●  [+ Text]   Edit [Erase ink][Reset] Label [ ]
 ║ Court [Half|Full] …   Crew […]   Coverage […]   Players […]          ║
 ╚══════════════════════════════════════════════════════════════════════╝
```

- **Left aligned** throughout. The title strip reads left to right like a name plate, with actions pushed to the right edge.
- **Tray order** puts the most-used items closest to the board: the context row (selected official or text box), then Tools and Edit (the markers and eraser), then the setup groups (Court, Crew, Coverage, Players).
- **On phones** the tray sits under the board, within thumb reach. It scrolls inside itself (capped at about a third of the screen), so the board keeps most of the height.

## Principles

1. **Spend the boldness on one thing: the aluminum frame and tray.** It is the only place that has a gradient and depth. Everything else is flat: melamine buttons, 1px graphite borders, no shadows.
2. **Color belongs to the coverage.** The interface stays black and white so the eye goes to the Lead, Trail and Center areas.
3. **Black means "on."** The selected tool, an active toggle and the primary action are Stripe Black. You read state the way you read a striped shirt, as black or white.
4. **Write like a crew chief.** Plain sentences in the hints ("Drag a magnet to move it."), with no middle-dot strings or arrows tacked onto labels.
5. **Quality floor:** 40px targets (44px on touch screens), a visible black-and-white focus ring, reduced motion respected, contrast at least 4.5:1, and every number in Atkinson.

## Spacing, shape, motion

- **Spacing:** a 4px base (4, 8, 12, 16, 24, 32).
- **Radius by role, not one radius everywhere:**
  - The frame uses 14px, like an aluminum extrusion corner.
  - The tray uses 0 on top, where it meets the board, and 10px at the bottom.
  - Buttons use 6px.
  - Color swatches and player dots are round, because they are magnets.
- **Elevation:** only the frame (inset shadow onto the board) and the tray lip (a 1px highlight and a short drop shadow) have depth.
- **Motion:** none on load. Controls change color instantly on press, with a 120ms ease and none under reduced motion. A click on Save image is confirmed by a "Saved" toast.

## Review against the brief: what I changed after a first pass

| First instinct | Why it was generic | Changed to |
|---|---|---|
| Keep the teal primary and slate neutrals | That's the SaaS-tool default; teal has nothing to do with officiating | **Stripe Black** primary; the interface has no hue at all |
| A dark "scoreboard" theme with a bright accent | That's tell #2 (near-black plus one acid accent) | A light board on a block wall, the actual room officials use |
| Hardwood texture behind the court | Decoration that lowers magnet contrast; it was already listed as an anti-pattern | Plain melamine with the court printed on it |
| Barlow Condensed headings | The default "sports" pairing any generator returns | **Big Shoulders**, from signage rather than sportswear |
| Tracked all-caps group labels (COURT, PCA) | Tell #5 | Sentence-case group names in Atkinson 700 |
| "Drag magnets · tap a player · …" hints and the "3-person crew · PCA shown · date" caption | Middle-dot meta strings (tell #5) | Short sentences and commas |
| Toolbar on top, in a rounded card | The SaaS-card kit (tell #4) | A marker tray under the board, styled as the tray |
| `#0E1A1C` "ink" | A tinted near-black standing in for black | True black for the shirt, Graphite for secondary text |

## Scope notes

- This is a design change only. Every feature, control, sample magnet, saved-image size, keyboard shortcut and stored board carries over untouched.
- The app has one page (the board). It has no charts other than the coverage overlays and vision cones, and **no 12-week grid**. Rather than inventing one, which would add a feature, the "charts" in this plan are the coverage overlays: their label type and case change, and their colors don't.
