---
name: Lists App
colors:
  surface: '#FBFCFC'
  surface-dim: '#d7dae1'
  surface-bright: '#f7f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4fb'
  surface-container: '#ebeef5'
  surface-container-high: '#e5e8ef'
  surface-container-highest: '#dfe2e9'
  on-surface: '#181c21'
  on-surface-variant: '#4e4632'
  inverse-surface: '#2d3136'
  inverse-on-surface: '#eef1f8'
  outline: '#807660'
  outline-variant: '#d2c5ab'
  surface-tint: '#755b00'
  primary: '#755b00'
  on-primary: '#ffffff'
  primary-container: '#feca13'
  on-primary-container: '#6e5600'
  inverse-primary: '#f3c000'
  secondary: '#725c00'
  on-secondary: '#ffffff'
  secondary-container: '#ffda5c'
  on-secondary-container: '#755f00'
  tertiary: '#006875'
  on-tertiary: '#ffffff'
  tertiary-container: '#00e5fe'
  on-tertiary-container: '#00626e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffe08f'
  primary-fixed-dim: '#f3c000'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#584400'
  secondary-fixed: '#ffe07f'
  secondary-fixed-dim: '#e7c348'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#564500'
  tertiary-fixed: '#9af0ff'
  tertiary-fixed-dim: '#00daf2'
  on-tertiary-fixed: '#001f24'
  on-tertiary-fixed-variant: '#004f58'
  background: '#f7f9ff'
  on-background: '#181c21'
  surface-variant: '#dfe2e9'
  primary-dark: '#725B00'
  tertiary-dark: '#1F6876'
  inverted: '#2D3136'
  error-red: '#B21612'
  surface-grey: '#E5E8EF'
  tag-blue-grey: '#CCD6E5'
  text-primary: '#000000'
  text-secondary: '#4D4631'
typography:
  screen-title:
    fontFamily: Inter
    fontSize: 34px
    fontWeight: '700'
    lineHeight: 40px
  section-heading:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-lg:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 28px
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 26px
  body:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  caption:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  badge:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
  button-label:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  nav-label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  nav-label-active:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 12px
  margin: 20px
  space-xs: 4px
  space-sm: 8px
  space-md: 16px
  space-lg: 24px
  space-xl: 32px
---

# DESIGN.md

## 0. INSTRUCTIONS FOR THE AI (READ THIS FIRST)
- Before generating any screen, read this whole file. This file is the single source of truth for the design.
- Use only the colors, fonts, icon style, card style, spacing, and layout rules in this file. Do not invent new colors, fonts, gradients, shadows, or decorations.
- Do not add extra elements, sections, illustrations, or effects that I did not ask for.
- Keep the white space and spacing exactly as specified. Do not make the layout more crowded or more empty.
- If a needed value is missing or marked Unclear, use the simplest neutral option and do not get creative.
- Reuse the same component styles on every screen so all screens look consistent.
- Follow my screen request literally. If my request conflicts with this file, follow this file and tell me about the conflict.
- Priority: where the style reference and the "My lists" screen pattern differ, copy the "My lists" screen (Section 7).

Sources: "Lists App" style reference + "My lists" screen. No Home, Calendar, or Map screen was provided. Brand HEX codes are exact (printed in the style reference); other values are pixel-sampled and approximate.

## 1. Colors
| Name | HEX | Used for |
|---|---|---|
| Primary | #FECA13 | Banner, "Active" badge, nav underline, yellow label button |
| Secondary | #FED95B | Active list icon circle |
| Tertiary | #00E5FE | Cyan icon button (edit). Not used on the "My lists" screen |
| Neutral | #E0E3EA | Inactive icon circles, "Done"/"Draft" badges |
| Primary dark (sampled) | #725B00 | Style-ref primary button, progress bars, circle icon buttons |
| Tertiary dark (sampled) | #1F6876 | Teal progress bar, tag icon button |
| Inverted (sampled) | #2D3136 | Inverted button fill |
| Error red (sampled) | #B21612 | Delete icon button |
| Surface (sampled) | #FBFCFC | Screen and card background |
| Surface grey (sampled) | #E5E8EF | Secondary button, search field, nav pill, progress track |
| Tag blue-grey (sampled) | #CCD6E5 | "NeedAsk Official" tag |
| Text primary | #000000 | Titles, headings, icons |
| Text secondary | Unclear (mid grey; label text sampled ~#4D4631) | Subtitle, previews, dates |
| White | #FFFFFF | "+" circle, pill buttons |

Each brand color has a tonal ramp (black to color to light tint to white). Ramp step HEX values: Unclear. No gradients.

## 2. Typography
Font family: **Inter** (all styles: Headline, Body, Label).
| Style | Font | Size (est.) | Weight | Used for |
|---|---|---|---|---|
| Screen title | Inter | ~34 | Bold | "My lists" |
| Section heading | Inter | ~24 | Bold | "Templates", "Your lists" |
| Banner / card title | Inter | ~20-22 | Bold | "Create a new list", "Weekly grocery" |
| Body | Inter | ~16 | Regular | Subtitle, banner subtext, previews |
| Caption | Inter | ~13-14 | Regular | Dates, "16 items", list preview |
| Badge/tag | Inter | ~13 | Medium | "Active", "Done", "Draft", tags |
| Button label | Inter | ~16 | Semibold | "See all", "Use template" |
| Nav label | Inter | ~12 | Regular (active: Semibold) | Explore, Map, Lists, Profile |

Sizes and weights are estimates (style reference shows no sizes).

## 3. Spacing and Layout Rules (estimates)
- Screen side padding ~20dp; section gap ~24dp; list row gap ~8-12dp
- Template cards: horizontal scroll, ~12dp gap, next card cut off at right edge
- Card inner padding ~16dp

## 4. Shape, Border and Shadow
- "My lists" screen: banner ~24dp radius, cards ~20dp, badges/tags/pill buttons fully rounded, icon circles round
- Style-ref components (buttons, search, icon buttons) have small radius ~4-6dp (estimate)
- Cards: 1px very light border; shadow none or barely visible
- Banner: no border, no shadow

## 5. Icons
- Outline, ~2px stroke, rounded caps and corners; ~24dp
- Color: black on light surfaces; white on dark/colored circles
- Style-ref examples: home, search, person, pencil, magic wand, shapes, tag, trash

## 6. Components
- **Primary button:** #725B00 fill, white text, small radius.
- **Secondary button:** #E5E8EF fill, dark text, small radius.
- **Inverted button:** #2D3136 fill, white text.
- **Outlined button:** 1px grey-tan border, no fill, dark text.
- **Label button:** #FECA13 fill, pencil icon + "Label", dark text.
- **Icon buttons:** cyan square with pencil; circles in #725B00, #1F6876, #B21612 with white icons.
- **Search field:** #E5E8EF fill, 1px light tan border, search icon left, "Search" placeholder.
- **Progress bar:** thin rounded bar, #725B00 or #1F6876 fill, #E5E8EF track.
- **Banner card:** #FECA13 fill, tag chip top-left, title + subtext, white circle "+" right.
- **Template card:** surface fill, light border, tag + item count, title, 2-line preview, white outlined pill with chevron.
- **List row:** circle icon left, title, truncated preview, calendar icon + date, status badge top-right, chevron.
- **Status badges:** Active = #FECA13; Done/Draft = #E0E3EA; pill, dark text.
- **Bottom nav (My lists screen):** 4 items (Explore, Map, Lists, Profile), icon above label, white rounded floating bar; active = black filled icon, bold label, short yellow underline; inactive = outline icon, grey label.
- **Nav pill (style ref variant):** #E5E8EF pill, active = #725B00 circle with white icon. Use only if requested.
- **Dividers:** none.

## 7. Screen Patterns
### Home
Unclear (not provided).
### Calendar
Unclear (not provided).
### Map
Unclear (not provided).
### My lists
1. Header: "My lists" left, search icon right, "3 saved lists" below
2. Yellow "Create a new list" banner
3. "Templates" heading + "See all" pill
4. Horizontal template cards
5. "Your lists" heading
6. Three list rows (Active, Done, Draft)
7. Bottom nav

## 8. Do and Don't
- Do use Inter everywhere.
- Do use yellow only for primary action, active state, and nav indicator.
- Do keep backgrounds off-white with black text.
- Do use pill shapes for badges, tags, small buttons on the "My lists" screen.
- Do use outline icons with rounded corners.
- Don't use gradients.
- Don't add dividers between list rows.
- Don't add colors outside Section 1.

## 9. Unclear Items
- Font sizes and weights (only estimated)
- Secondary text HEX, card border HEX, tonal ramp HEX values
- Shadow presence and softness
- Style-ref button radius vs pill buttons on screen (conflict; screen wins)
- Style-ref nav pill vs "My lists" bottom nav (conflict; screen wins)
- Home, Calendar, Map screens; filter chip states; avatars; empty states; pins; bottom sheets
