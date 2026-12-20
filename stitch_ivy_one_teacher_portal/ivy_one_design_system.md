---
name: "IVY One Design System"
description: "Calm, high-clarity school management design system for IVY First School in Tanzania, built on a white canvas, subtle grey surfaces, and restrained IVY green actions."
---

## Overview

IVY One is a daily operational workspace for teachers at IVY First School in Tanzania. The system prioritizes speed of scanning, calm visual hierarchy, and touch-friendly reliability on both desktop computers and mobile phones.

- **Style:** Clean, utilitarian institutional UI with crisp 1px borders, white surfaces, subtle light-grey containers, and a single restrained IVY green accent for primary actions and active navigation.
- **Core rules:**
  - **Next action first:** At most one solid IVY green button per section or list; secondary actions use quiet outlined or text treatments.
  - **Say it once:** Counts, deadlines, and warnings appear in one place only—never repeated across banners and cards.
  - **Honest states:** `Planned`, `Ready`, `Taught`, `Partly taught`, `Not taught`, `Rescheduled`, `Not recorded`, and `Covered` are always distinct and labeled in words, never by color alone.
  - **Do's and Don'ts:** Do use sentence case, `tabular-nums` for times/counts, and minimum 44px touch targets. Do not use oversized hero cards, decorative gradients, glassmorphism, repeated warning boxes, or real pupil/staff personal data.

## Colors

Green signals "act here" or "current". Amber and red are reserved strictly for attention and error/unrecorded states so they remain immediately noticeable.

```yaml
colors:
  primary: "#39752f"
  on-primary: "#ffffff"
  primary-dark: "#2f6728"
  primary-deep: "#285923"
  primary-container: "#eaf3e7"
  on-primary-container: "#1f4a19"
  background: "#fbfbfc"
  on-background: "#0a0d12"
  surface: "#ffffff"
  on-surface: "#0a0d12"
  surface-container-low: "#f1f3f5"
  surface-container: "#e9ecef"
  on-surface-variant: "#3f4653"
  outline: "#6b7280"
  outline-variant: "#e5e7eb"
  warning: "#b45309"
  on-warning: "#ffffff"
  warning-container: "#fffbeb"
  on-warning-container: "#78350f"
  warning-border: "#fde68a"
  error: "#d13429"
  on-error: "#ffffff"
  error-container: "#fef2f2"
  on-error-container: "#991b1b"
  error-border: "#fecaca"
```

## Typography

**Nunito** is used across all UI roles for warm legibility on both desktop monitors and mobile phones, matching IVY Transit. Sentence case is used everywhere—headings, navigation, table headers, and buttons. Apply `tabular-nums` to all period times, dates, and lesson counts.

```yaml
typography:
  headline-lg:
    fontFamily: "Nunito"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: "Nunito"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: "Nunito"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.01em
  title-lg:
    fontFamily: "Nunito"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.005em
  title-md:
    fontFamily: "Nunito"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  title-sm:
    fontFamily: "Nunito"
    fontWeight: 700
    fontSize: 14px
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Nunito"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Nunito"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Nunito"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Nunito"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Nunito"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: "Nunito"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.02em
```

## Layout & Spacing

A 4px base unit governs all spacing, with 8px/12px/16px/24px as the primary layout rhythm.

- **Desktop (`>= 1024px`):** Persistent `240px` left sidebar on `#ffffff` with `1px` right border (`outline-variant`). Main content area uses a fluid container (`max-w-[1160px]`, `24px`–`32px` padding) and a 12-column CSS Grid (`24px` gap) for 8/4 or 7/5 primary-secondary splits.
- **Tablet (`768px–1023px`):** Sidebar collapses behind a top-bar menu drawer; 2-column splits stack when needed.
- **Mobile (`< 768px`, tested at `390px`):** `56px` sticky top bar with Menu trigger, centered IVY First logo, notification bell, and language switcher. Single-column stack with `16px` horizontal padding. All interactive controls meet a `44px` minimum height. On **My Timetable**, replace the multi-column desktop grid with a horizontal day-selector pill strip and focused single-day agenda.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
```

## Elevation & Depth

Hierarchy is achieved through surface contrast and crisp `1px` `outline-variant` (`#e5e7eb`) borders rather than heavy shadows. Primary cards sit on `surface` (`#ffffff`) over `background` (`#fbfbfc`) with a subtle `shadow-xs` (`0 1px 2px rgba(10,13,18,0.04)`). Next/upcoming or waiting items use `surface-container-low` (`#f1f3f5`) without extra elevation.

## Shapes

Corners are softly rounded to feel approachable yet structured.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, fast, and strictly functional. Only `opacity`, `transform`, and `background-color`/`border-color` animate, honoring `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Calm, direct, respectful of a teacher's limited time between periods.
- **Button labels:** Use specific verb phrases (`Record`, `Prepare`, `Mark ready`, `Submit report`, `Save draft`, `Try again`).
- **States:** Loading uses quiet skeleton bars; success (`Saved: ...`) appears only after confirmation; errors explain what happened and preserve any unsaved input alongside a `Try again` action.
- **Privacy:** Never name pupils in lesson remarks, classwork notes, or weekly report support needs.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
