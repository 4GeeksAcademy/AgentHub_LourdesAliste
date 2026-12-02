---
name: "AgentHub Terracotta Studio"
description: "Warm editorial-operational design system for AgentHub, an AI agent management agency admin panel with light and dark mode parity."
---

## Overview

AgentHub Terracotta Studio is a **Corporate / Modern** operational design system tailored for administrators overseeing AI agents, client contracts, skills, and execution telemetry. It pairs warm stone surfaces with burnt terracotta primary actions and deep teal accents, avoiding cold generic dashboards while preserving crisp data scannability across mobile, tablet, and desktop viewports.

## Colors

The palette anchors on a warm **Burnt Terracotta** (`#9B2F00` in light mode, `#FFB59D` in dark mode) for primary navigation and key actions, balanced by a **Deep Teal** (`#006A63` / `#80D5CB`) secondary accent for active operational states, and **Cobalt** (`#0051AF` / `#ADC6FF`) tertiary highlights. Neutral surfaces use warm alabaster (`#FFF8F6`) and crisp white (`#FFFFFF`) in light mode, shifting to deep warm espresso neutrals (`#1D100C` and `#261814`) in dark mode—never pure `#000000`.

- **Semantic status roles:** `success`, `warning`, and `error` carry operational meaning only (active, warning/inactive, failing/critical) and are never used decoratively.
- **Mode switching:** Every surface and text token adapts via `light-*` and `dark:dark-*` Tailwind utilities so the theme toggle preserves contrast across all six sections.

```yaml
colors:
  light:
    primary: "#9B2F00"
    on-primary: "#FFFFFF"
    primary-container: "#FFDBD0"
    on-primary-container: "#5D1800"
    secondary: "#006A63"
    on-secondary: "#FFFFFF"
    secondary-container: "#99EFE5"
    on-secondary-container: "#003733"
    tertiary: "#0051AF"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#D8E2FF"
    on-tertiary-container: "#002E69"
    success: "#146C2E"
    on-success: "#FFFFFF"
    success-container: "#C4EED0"
    on-success-container: "#072711"
    warning: "#8C5000"
    on-warning: "#FFFFFF"
    warning-container: "#FFDCBE"
    on-warning-container: "#2C1600"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
    background: "#FFF8F6"
    on-background: "#261814"
    surface: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1ED"
    surface-container: "#FFE9E3"
    surface-container-high: "#FCE3DB"
    on-surface: "#261814"
    on-surface-variant: "#59413A"
    outline: "#8D7168"
    outline-variant: "#E1BFB5"
  dark:
    primary: "#FFB59D"
    on-primary: "#5D1800"
    primary-container: "#832600"
    on-primary-container: "#FFDBD0"
    secondary: "#80D5CB"
    on-secondary: "#003733"
    secondary-container: "#00504A"
    on-secondary-container: "#9CF2E8"
    tertiary: "#ADC6FF"
    on-tertiary: "#002E69"
    tertiary-container: "#004494"
    on-tertiary-container: "#D8E2FF"
    success: "#6DD58C"
    on-success: "#003916"
    success-container: "#0F5223"
    on-success-container: "#C4EED0"
    warning: "#FFB870"
    on-warning: "#4A2800"
    warning-container: "#6B3B00"
    on-warning-container: "#FFDCBE"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1D100C"
    on-background: "#F7DDD6"
    surface: "#1D100C"
    surface-container-lowest: "#170B08"
    surface-container-low: "#261814"
    surface-container: "#2A1C18"
    surface-container-high: "#352722"
    on-surface: "#F7DDD6"
    on-surface-variant: "#E1BFB5"
    outline: "#A88A81"
    outline-variant: "#59413A"
```

## Typography

A three-role Google Fonts pairing balances clarity and technical precision: **Plus Jakarta Sans** for page titles and metric figures, **Instrument Sans** for body copy, table cells, and navigation labels, and **Source Code Pro** for timestamps, IDs, system prompts, and error stack traces. Numeric metrics, currency values, and timestamps always apply `tabular-nums`.

```yaml
typography:
  display-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

AgentHub follows a **Mobile-First** responsive shell built on an `8px` spacing grid (with `4px` micro-steps).

- **Mobile (`<768px`):** Single-column stacked content (`16px` page padding). Navigation lives in a slide-over drawer triggered from the top bar. Data tables scroll horizontally inside an `overflow-x-auto` wrapper so the page itself never overflows horizontally.
- **Tablet (`md: 768px+`):** Dashboard metric cards shift to a 2-column grid (`grid-cols-1 md:grid-cols-2`), and list rows align controls horizontally where space permits.
- **Desktop (`lg: 1024px+`):** A persistent left sidebar (`256px` width) anchors the six sections beside the main workspace (`24px–32px` padding).

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** paired with subtle `1px` `outline-variant` hairlines and soft ambient shadows on metric cards (`shadow-sm`). Modals and dropdown menus elevate using `surface-container-lowest` in light mode (`surface-container-high` in dark mode) with `shadow-lg` and a `scrim` backdrop (`bg-black/50`) without backdrop blur.

## Shapes

The **Soft Pill** shape language pairs generous `16px` (`rounded-lg`) card and modal containers with `9999px` (`rounded-full`) pill badges and primary action buttons, while inputs, table rows, and dropdown items use `8px` (`rounded-DEFAULT`) or `12px` (`rounded-md`).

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

Motion is crisp and purposeful. Dropdowns, theme toggles, and hover states respond within `150ms`, while collapsible skill lists and mobile drawer transitions decelerate smoothly over `250ms`. Only `transform`, `opacity`, and color properties animate; layout properties are never transitioned abruptly.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

All interface copy is in **Spanish**, written in a clear, direct, operational tone with sentence case (`Gestión de usuarios`, `Ver detalle`, `Marcar como resuelto`). Domain terminology stays consistent across every section: *agentes*, *skills*, *contrataciones*, *usuarios*, and *log de errores*. Dates use `DD/MM/YYYY`, timestamps use `YYYY-MM-DD HH:mm:ss`, and currency values use euro formatting (`18.420 €`, `1.240 €`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
