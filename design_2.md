# DESIGN.md

## 0. INSTRUCTIONS FOR THE AI (READ THIS FIRST)
- Before generating any screen, read this whole file. This file is the single source of truth for the design.
- Use only the colors, fonts, icon style, card style, spacing, and layout rules in this file. Do not invent new colors, fonts, gradients, shadows, or decorations.
- Do not add extra elements, sections, illustrations, or effects that I did not ask for.
- Keep the white space and spacing exactly as specified. Do not make the layout more crowded or more empty.
- If a needed value is missing or marked Unclear, use the simplest neutral option and do not get creative.
- Reuse the same component styles on every screen so all screens look consistent.
- Follow my screen request literally. If my request conflicts with this file, follow this file and tell me about the conflict.

Source: one screenshot only ("My lists" screen, Lists tab). No style reference image, Calendar, or Map screen was provided. HEX values below were pixel-sampled from the screenshot (approximate, not from a palette sheet).

## 1. Colors
| Name | HEX (sampled) | Used for |
|---|---|---|
| Screen background | #FBFCFC | App screen, card fill, nav bar fill |
| Primary yellow | #FECA13 | "Create a new list" banner, "Active" badge, nav active underline |
| Soft yellow | #FED95B | Active list icon circle |
| Text primary | #000000 | Titles, headings, icons, button labels |
| Text secondary | Unclear (mid grey, approx #6B6B76) | Subtitle, list preview, dates, inactive nav labels |
| Neutral grey | #E0E3EA | Inactive list icon circle, "Done"/"Draft" badges |
| Template tag blue-grey | #CCD6E5 | "NeedAsk Official" tag |
| Card border | Unclear (very light grey, 1px) | Template and list cards |
| White | #FFFFFF | "+" circle button, pill buttons ("See all", "Use template") |

No gradients visible.

## 2. Typography
Font family: Unclear (clean geometric sans-serif, name not shown). Use a neutral sans-serif.
| Style | Size (est.) | Weight | Used for |
|---|---|---|---|
| Screen title | ~34 | Bold | "My lists" |
| Section heading | ~24 | Bold | "Templates", "Your lists" |
| Banner title | ~22 | Bold | "Create a new list" |
| Card title | ~20 | Bold/Semibold | "Weekly grocery", "Friday bazar market" |
| Body | ~16 | Regular | Subtitle, banner subtext, template preview |
| Caption | ~13-14 | Regular | List preview, update dates, "16 items" |
| Badge/tag | ~13 | Medium | "Active", "Done", "Draft", "NeedAsk Official", "New list" |
| Button label | ~16 | Semibold | "See all", "Use template" |
| Nav label | ~12 | Regular (active: Semibold) | Explore, Map, Lists, Profile |

Sizes are estimates from the image.

## 3. Spacing and Layout Rules (all estimates)
- Screen side padding: ~20dp
- Gap between sections: ~24dp
- Gap between list rows: ~8-12dp
- Template cards: horizontal scroll, ~12dp gap, next card cut off at the right edge
- Card inner padding: ~16dp

## 4. Shape, Border and Shadow
- Banner radius: ~24dp
- Cards radius: ~20dp
- Pill buttons, badges, tags: fully rounded
- Icon circles and "+" button: circle
- Cards: 1px very light border; shadow: none or barely visible (Unclear)
- Banner: no border, no shadow

## 5. Icons
- Outline style, ~2px stroke, rounded caps/corners
- Size: ~24dp (nav), ~28dp (list icon inside ~52dp circle)
- Color: black; active nav icon is filled black
- "+" icon: black, bold, on white circle

## 6. Components
- **Banner card:** yellow fill, tag chip top-left, title + subtext, white circle "+" button on right.
- **Template card:** screen-bg fill, light border, tag + item count on top row, title, 2-line preview, outlined white pill button with chevron.
- **List row:** circle icon left, title, preview (truncated with "..."), calendar icon + date line, status badge top-right, chevron at far right.
- **Status badges:** Active = yellow fill; Done and Draft = neutral grey fill; pill shape, dark text.
- **Text button/pill:** white fill, light border, black label, chevron on right ("See all", "Use template").
- **Search:** icon only, top-right, no field. Input fields: Unclear.
- **Bottom nav:** 4 items (Explore, Map, Lists, Profile), icon above label, white rounded floating bar. Active: black filled icon, bold label, short yellow underline. Inactive: outline icon, grey label.
- **Dividers:** none visible.

## 7. Screen Patterns
### Home
Unclear (not provided).
### Calendar
Unclear (not provided).
### Map
Unclear (not provided).
### Lists screen (the only screen provided)
1. Header: "My lists" title left, search icon right; "3 saved lists" subtitle below
2. Yellow "Create a new list" banner
3. "Templates" heading with "See all" pill on right
4. Horizontal template cards
5. "Your lists" heading
6. Three list rows (Active, Done, Draft)
7. Bottom nav bar

## 8. Do and Don't
- Do use yellow only for primary action, active state, and active nav indicator.
- Do keep backgrounds white/off-white with black text.
- Do use pill shapes for badges, tags, and small buttons.
- Do use outline icons with rounded corners.
- Don't use gradients.
- Don't add dividers between list rows.
- Don't add colors beyond yellow, neutral greys, blue-grey tag, black, and white.

## 9. Unclear Items
- Font family name and exact sizes/weights
- Exact HEX for secondary text and card border
- Shadow presence and softness
- Input field style, search bar style
- Calendar, Map, and Home screens
- Selected/unselected filter chip states
- Avatars, empty states, bottom sheets, map pins
