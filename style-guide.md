# IRESOFT Style Guide
> Source: STYLE TOKENS v6.1

---

## Colors

### Brand

| Token | Hex | Preview |
|-------|-----|---------|
| `--iresoft-black` | `#272727` | Dark near-black |
| `--iresoft-red` | `#ce0b2d` | Primary red |
| `--iresoft-darkred` | `#900000` | Dark red |

### Neutrals

| Token | Hex | Usage |
|-------|-----|-------|
| `--white` | `#ffffff` | Backgrounds, button text |
| `--black` | `#00000c` | — |
| `--black--80` | `#484848` | — |
| `--black--60` | `#737373` | Secondary text |
| `--black--40` | `#a0a0a0` | Disabled / muted |
| `--black--20` | `#cfcfcf` | Borders, dividers |
| `--black--10` | `#e6e6e6` | Subtle backgrounds |

### Accent Palette

| Token | Hex |
|-------|-----|
| `--silver-100` | `#bccbd7` |
| `--silver-100-25` | `#bccbd740` |
| `--navy-100` | `#5a6684` |
| `--navy-100-10` | `#5a66841a` |
| `--blue-100` | `#7db7cd` |
| `--brick-100` | `#ce7665` |
| `--salmon-100` | `#e9aa8c` |
| `--yellow-100` | `#fad87d` |

### Contextual Usage

| Role | Value |
|------|-------|
| Body background | `#ffffff` |
| Body text | `#272727` |
| Link color | `#ce0b2d` |
| Section background (footer-top) | `#ffffff` |

---

## Typography

### Font Stacks

```
Primary:   Rubik, sans-serif
Icons:     'Font Awesome 6', sans-serif
           'Font Awesome 6 Brands', sans-serif
```

### Base

| Property | Value |
|----------|-------|
| Base font size | `14.67px` |
| Base weight | `400` |
| Base color | `#272727` |

### Scale

| Element | Size | Weight | Color | Letter-spacing | Line-height |
|---------|------|--------|-------|----------------|-------------|
| H2 (large) | `58.68px` | 600 | `#272727` | `−1.76px` | `61.62px` |
| H2 (standard) | `44.01px` | 700 | `#272727` | `−1.10px` | `48.41px` |
| H3 | `36.68px` | 700 | `#272727` | `−0.92px` | `45.85px` |
| Body (base) | `14.67px` | 400 | `#272727` | `+0.04px` | `22.01px` |
| Body (medium) | `25.67px` | 500 | `#272727` | `−0.51px` | `33.38px` |
| Nav link | `15.45px` | 600 | `#272727` | — | `21.63px` |
| Body link | `14px` | 400 | `#ce0b2d` | `+0.035px` | `22px` |

---

## Buttons

### BTN-1 — Primary (filled red)

| Property | Value |
|----------|-------|
| Font size | `14.67px` |
| Font weight | `500` |
| Text color | `#ffffff` |
| Background | `#ce0b2d` |
| Border radius | `22px` (pill) |
| Padding | `16.87px 33.01px` |

### BTN-2 — Icon / Round (transparent)

| Property | Value |
|----------|-------|
| Font size | `14.67px` |
| Font weight | `400` |
| Text color | `#ffffff` |
| Background | `transparent` |
| Border radius | `100%` (circle) |
| Padding | `10.27px` |

### BTN-3 — Ghost / Flat (transparent)

| Property | Value |
|----------|-------|
| Font size | `14.67px` |
| Font weight | `400` |
| Text color | `#272727` |
| Background | `transparent` |
| Border radius | `0` |
| Padding | `19.31px` |

---

## Motion & Animation

### Keyframes

| Name | Description |
|------|-------------|
| `spin` / `dKTtel` | Continuous 360° rotation |
| `eYuqoB` | Opacity pulse `0.4 → 1` |

### Transitions

| Target | Properties | Duration | Easing |
|--------|-----------|----------|--------|
| `.plyr__controls` | `opacity`, `transform` | `0.4s` | `ease-in-out` |
| `.plyr__tooltip` | `transform`, `opacity` | `0.2s` | `ease` |
| `.plyr__poster` | `opacity` | `0.2s` | `ease` |
| `.plyr__captions` | `transform` | `0.4s` | `ease-in-out` |
| `.plyr_cover` | `opacity` | `0.4s` | `ease` |
| `.plyr_cover-img.shape-image-guide` | `transform` | `0.4s` | `ease` |

**Reduced motion:** `prefers-reduced-motion` is respected — animation suppressed on `.dKFGhv`.

---

## Assets

| Asset | Value |
|-------|-------|
| Favicon | `IRESOFT_favicon_32x32.png` (32×32, CDN) |
| Logo | not detected |

---

## Layout

| Property | Value |
|----------|-------|
| Max width | none defined |
| Nav background | transparent |
| Body background | `#ffffff` |
