---
name: "VoltGrid"
description: "High-contrast obsidian and electric-lime design system for a technical personal website."
---

## Overview

VoltGrid pairs deep obsidian surfaces with electric acid-lime accents to create a sharp, high-contrast digital presence for a freelance software developer. Inspired by modern technical product landing pages, it balances structured architectural grids and bold geometric typography with generous negative space so bio, engineering capabilities, and writing scan effortlessly.

The system is dark-first by default, using tonal charcoal layers and crisp hairline borders rather than heavy shadows. Electric lime is reserved strictly for primary calls to action, featured highlight cards, and key focal words in headlines.

## Colors

The palette anchors on an electric acid-lime primary (`#C4FE4C` in dark mode) paired with deep obsidian neutrals (`#0C0F0E` surface, `#171A19` card containers) and high-legibility off-white text (`#FBFDFA`).

- **Primary:** Electric lime drives primary buttons, active states, and featured spotlight cards.
- **Surface Hierarchy:** Deep charcoal tiers (`surface` -> `surface-container-low` -> `surface-container` -> `surface-container-high`) separate sections and cards without harsh contrast.
- **Muted Typography:** `on-surface-variant` (`#A9ABAA`) creates the characteristic two-tone headline and secondary metadata contrast seen in technical editorial layouts.

```yaml
colors:
  accent: "#B4F600"
  light:
    primary: "#486400"
    on-primary: "#DDFF9A"
    primary-container: "#C4FE4C"
    on-primary-container: "#445F00"
    secondary: "#5C5F00"
    on-secondary: "#F5FB6A"
    secondary-container: "#E4EA5B"
    on-secondary-container: "#525500"
    tertiary: "#665C00"
    on-tertiary: "#FFF4B4"
    tertiary-container: "#F8E54E"
    on-tertiary-container: "#5C5200"
    error: "#B02500"
    on-error: "#FFEFEC"
    error-container: "#F95630"
    on-error-container: "#520C00"
    background: "#F5F7F5"
    on-background: "#2C2F2E"
    surface: "#F5F7F5"
    surface-dim: "#D1D5D3"
    surface-bright: "#F5F7F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#EFF1EF"
    surface-container: "#E6E9E6"
    surface-container-high: "#E0E3E1"
    surface-container-highest: "#DADEDB"
    on-surface: "#2C2F2E"
    surface-variant: "#DADEDB"
    on-surface-variant: "#595C5B"
    outline: "#757776"
    outline-variant: "#ABAEAC"
    inverse-surface: "#0C0F0E"
    inverse-on-surface: "#9B9D9C"
    inverse-primary: "#C4FE4C"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#C4FE4C"
    on-primary: "#445F00"
    primary-container: "#8FC402"
    on-primary-container: "#263800"
    secondary: "#E4EA5B"
    on-secondary: "#525500"
    secondary-container: "#5F6200"
    on-secondary-container: "#FAFF82"
    tertiary: "#FFF2A3"
    on-tertiary: "#655B00"
    tertiary-container: "#F8E54E"
    on-tertiary-container: "#5C5200"
    error: "#FF7351"
    on-error: "#450900"
    error-container: "#B92902"
    on-error-container: "#FFD2C8"
    background: "#0C0F0E"
    on-background: "#FBFDFA"
    surface: "#0C0F0E"
    surface-dim: "#0C0F0E"
    surface-bright: "#282D2C"
    surface-container-lowest: "#000000"
    surface-container-low: "#111413"
    surface-container: "#171A19"
    surface-container-high: "#1C201F"
    surface-container-highest: "#222725"
    on-surface: "#FBFDFA"
    surface-variant: "#222725"
    on-surface-variant: "#A9ABAA"
    outline: "#737674"
    outline-variant: "#464847"
    inverse-surface: "#F8FAF7"
    inverse-on-surface: "#535654"
    inverse-primary: "#4A6800"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

**Space Grotesk** commands display and section headlines with crisp geometric proportions and tight tracking. **Ubuntu** handles body copy, navigation, and UI labels with open apertures for effortless reading on dark backgrounds. **Space Mono** provides tabular precision for step indices (`01.`, `02.`, `03.`), dates, and technical metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.75px
  display-md:
    fontFamily: "Space Grotesk"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -1px
  display-md-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.75px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Ubuntu"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Ubuntu"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Ubuntu"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Ubuntu"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Ubuntu"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Ubuntu"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.5px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.25px
```

## Layout & Spacing

The desktop layout uses a **Fixed-Max-Width 12-Column Grid** (`max-w-6xl` / `1152px`) centered with generous horizontal page margins (`32px` on desktop, `20px` on mobile). Sections are separated by wide vertical rhythm (`64px`–`96px`) over a subtle low-opacity architectural grid background. All spacing tokens follow a strict 4px/8px base unit.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** and **low-contrast hairline borders** (`outline-variant` at subtle opacity) rather than drop shadows.

- **Canvas:** `#0C0F0E` deep obsidian (never pure `#000000`, preventing light text halation) with a subtle architectural grid line pattern.
- **Standard Cards:** `surface-container` (`#171A19`) with a 1px `outline-variant` hairline border.
- **Featured / Spotlight Card:** Solid `primary` (`#C4FE4C`) fill with `on-primary` (`#445F00`) dark text, creating immediate visual lift without shadows.

## Shapes

Primary actions and status badges use full pill geometry (`9999px`) for crisp contrast against structured rectangular cards (`16px` radius). Inner elements step down to `8px` or `12px` so nested radii stay concentric.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, mechanical, and understated. Interactive hover transitions land within `150ms` using `transform`, `opacity`, and color shifts only—never animating layout properties. Respect `prefers-reduced-motion` across all transitions.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, confident, and grounded in craft. No inflated buzzwords ("reimagine", "elevate", "seamless"). Write in first person for bio and availability, and concrete technical terms for capabilities.
- **Capitalisation:** Sentence case for headlines, card titles, and button labels; uppercase only for micro-eyebrows and mono metadata tags.
- **Button labels:** Action-oriented verb phrases (`Book a call`, `Read article`, `Send message`), never `Submit` or `Click here`.
- **Numbers & dates:** Tabular monospace numerals (`tabular-nums`) for years of experience, reading time, and publication dates.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
