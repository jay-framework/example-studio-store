---
name: Studio Brutalist
colors:
  bg: '#ffffff'
  surface: '#f0f0f0'
  hover: '#e8e8e8'
  inverse: '#0a0a0a'
  text: '#0a0a0a'
  text-secondary: '#4a4a4a'
  text-muted: '#8a8a8a'
  text-inverse: '#ffffff'
  border: '#0a0a0a'
  border-light: '#cccccc'
  accent:
    base: '#00e5ff'
    hover: '#00b8cc'
    dark: '#00a3b3'
  accent-alt: '#ff00e5'
  success: '#00ff88'
  warning: '#ffe500'
  error: '#ff3d3d'
  success-text: '#007a3d'
  warning-text: '#7a6500'
  error-text: '#c40000'
  success-bg: '#d9ffed'
  warning-bg: '#fffbd9'
  error-bg: '#ffe2e2'
typography:
  display:
    fontFamily: Space Grotesk
    fontSize: 96px
    fontWeight: 700
    lineHeight: 1
  display-sm:
    fontFamily: Space Grotesk
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1
  headline:
    fontFamily: Space Grotesk
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
  title-lg:
    fontFamily: Space Grotesk
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
  title:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
  subtitle:
    fontFamily: Space Grotesk
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.5
  body:
    fontFamily: Space Grotesk
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: Space Mono
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.5
  label-sm:
    fontFamily: Space Mono
    fontSize: 11px
    fontWeight: 700
    lineHeight: 1.5
spacing:
  '4': 4px
  '6': 6px
  '8': 8px
  '10': 10px
  '12': 12px
  '16': 16px
  '20': 20px
  '24': 24px
  '32': 32px
  '40': 40px
  '48': 48px
  '64': 64px
  '80': 80px
  '120': 120px
rounded:
  none: 0
breakpoints:
  small: 480px
  mobile: 600px
  tablet: 768px
  desktop: 1024px
animations:
  fast:
    duration: 100ms
    easing: ease
  base:
    duration: 150ms
    easing: ease
  slow:
    duration: 250ms
    easing: ease
components:
  button-primary:
    backgroundColor: '{colors.inverse}'
    textColor: '{colors.text-inverse}'
    rounded: '{rounded.none}'
rules:
  max-font-weights: 2
  require-contrast-aa: true
---

# Studio Brutalist

The design system of the Studio Store example: bold, high-contrast, industrial. Black on white with an
electric cyan accent, thick black borders and no rounded corners. The tokens mirror the CSS custom
properties in `src/styles/brutalist-theme.css`; prefer those `var(--…)` names in page CSS.

- **Colors:** text is `text` on `bg`; `text-secondary` for supporting copy. `accent` (cyan) is a fill or
  highlight color, never body-text color on white (it fails contrast). `accent-alt` (pink) is for rare
  emphasis only.
- **Status colors:** `success` / `warning` / `error` are neon fills (and text on the black `inverse`
  surface). For status text on white or on a status tint (`success-bg` / `warning-bg` / `error-bg`) use
  `success-text` / `warning-text` / `error-text`.
- **Shape:** every corner is square (`rounded.none`). Depth comes from hard offset shadows with no blur
  (`4px 4px 0`, `6px 6px 0`, `8px 8px 0`), in `border` black or `accent` cyan on hover.
- **Borders:** 3px solid `border` on cards, buttons and inputs.
- **Type:** Space Grotesk for display and body, Space Mono uppercase (`label`, `label-sm`) for labels, prices and metadata. Fluid display headings may use `clamp()` capped at a scale size, marked `/* design-system: allow */`. Only
  two weights: 400 for body text, 700 for everything else.
- **Spacing:** stay on the spacing scale (token names are the pixel values); 12–24px inside components,
  48px between page sections, 32px page padding.
- **Motion:** snappy and short (`fast` / `base` / `slow`); no smooth scrolling. Gate any movement behind
  `prefers-reduced-motion: no-preference`.
