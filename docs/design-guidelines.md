# Design Guidelines — JSystems brand

Extracted from <https://jsystems.pl/> on 2026-12-03 with the `create-design-system` skill (Playwright CLI, computed styles). The cookie banner was declined and the third-party live-chat widget was hidden before extraction. Machine-readable tokens: [`assets/design-tokens.json`](../assets/design-tokens.json).

## Assets

| File | Purpose |
|---|---|
| [`../assets/homepage.png`](../assets/homepage.png) | Full-page brand reference screenshot (used in Manual QA comparisons) |
| [`../assets/logo.svg`](../assets/logo.svg) | JSystems wordmark + dot-ring mark, colored (gray `#656263` + red `#ED1C24`), 230×72 |
| [`../assets/favicon.png`](../assets/favicon.png) | Favicon (PNG) |
| [`../assets/design-tokens.json`](../assets/design-tokens.json) | Colors, typography, spacing, radii, shadows, components |

> Logo and favicon are JSystems brand assets. Verify usage rights before using or redistributing them outside the course.

## Colors

### Brand

| Token | Hex | Usage |
|---|---|---|
| `brand.primary` | `#800000` | Main brand maroon: top bar, primary buttons, active nav link, footer contact band, button text on white |
| `brand.primaryHover` | `#A00000` | Hover / gradient middle |
| `brand.primaryBright` | `#C00000` | Gradient end (HOT badge, brand gradient) |
| `brand.logoRed` | `#ED1C24` | Logo accent only — not a UI color |
| `brand.logoGray` | `#656263` | Logo wordmark gray |
| `brand.accent` | `#EDC82B` | Star ratings, highlights on dark backgrounds |
| `brand.info` | `#006EE9` | Informational links / badges (soft bg `rgba(0,110,233,0.1)`) |
| `brand.success` | `#4CAF50` / `#2E7D32` | "Termin gwarantowany" status, confirmations (soft bg `#E8F5E9`) |
| `brand.warning` | `#F57F17` | Warnings (soft bg `#FFF8E1`) |
| `brand.error` | `#C23B3B` | Errors and destructive states |

### Backgrounds

| Token | Value | Usage |
|---|---|---|
| `background.default` | `#FFFFFF` | Light page sections |
| `background.dark` | `#0D1117` | Hero container |
| `background.darkSection` | `#0B0F1A` | Dark listing sections (guaranteed dates) |
| `background.darkSurface` | `#111827` | Dark panels |
| `background.glass` | `rgba(255,255,255,0.06)` + border `rgba(255,255,255,0.10)` | Glass cards on dark sections |
| `background.topBar` | `rgba(128,0,0,0.92)` | Sticky promo/contact bar |

### Text

| Token | Value | Usage |
|---|---|---|
| `text.primary` | `#000000` | Body and nav on light backgrounds |
| `text.secondary` | `#333333` | Input text |
| `text.muted` | `#888888` | Captions, meta |
| `text.onDark` | `#FFFFFF` | Text on maroon/dark |
| `text.onDarkSoft` | `#F0F0F0` | Headings on dark sections |
| `text.onDarkMuted` | `rgba(255,255,255,0.6)` | Secondary text on dark |

## Typography

- **Primary family:** `Poppins, "Poppins Fallback", Arial, sans-serif` — loaded from Google Fonts (weights 400, 500, 700, 800; italic 400, 700). The site defines metric-adjusted `Poppins Fallback` faces over local Arial to reduce layout shift.
- **Secondary:** `Inter` (fallback only on the homepage). **Icons:** Font Awesome 6 (self-hosted by the site, not downloaded — use the npm package if icons are needed).
- **No font files were downloaded** — Poppins comes from a third-party CDN; load it from Google Fonts (or `@fontsource/poppins`) in the app. Poppins is licensed under the SIL Open Font License.

| Role | Size | Weight | Notes |
|---|---|---|---|
| Hero motto | 25.6px | 800 | Uppercase, `letter-spacing: 4px` |
| Section heading (h2) | 32px | 800 | |
| Slide/card title | 22px | 800 | line-height 1.3 |
| Row title (h3) | 18px | 700 | line-height 1.25 |
| Nav link | 18px | 700 | |
| Top bar / CTA | 17px | 400–600 | `letter-spacing: 0.3px` in top bar |
| Body | 16px | 400 | |
| Input / small | 14px | 500 | |
| Badge | 9px | 700 | |

Weight scale: 400 regular · 500 medium · 600 semibold · 700 bold · 800 extrabold (headings are heavy — default to 700/800).

## Spacing

Base unit **4px**. Common values: 4, 8, 12, 16, 20, 24, 32, 40, 50px; large section padding **90px** vertical. Header padding `20px 50px`; inputs `14px 18px`; pill buttons `12–14px × 35–40px`.

## Border radius

| Token | Value | Usage |
|---|---|---|
| `xs` | 4px | Badges |
| `sm` | 8px | Form inputs, textarea |
| `md` | 12px | Cards, list rows |
| `lg` | 16px | Larger cards, images |
| `xl` | 20px | Panels |
| `pill` | 50px | Buttons, hero container, motto banner, search — the dominant shape |
| `circle` | 50% | Icon buttons, carousel arrows, avatars |

The hero search submit button is the exception: square corners (`0px`) on a solid maroon block.

## Components

- **Top bar:** full-width `rgba(128,0,0,0.92)`, 45px tall, white 17px text, phone and e-mail on the right with small circular icon chips.
- **Header:** transparent over the hero, `20px 50px` padding, white-filtered logo (`filter: brightness(0) invert(1)`) 72px high on the left, bold 18px nav links (`→` chevrons for dropdowns), "Kontakt" in brand maroon, cart icon. A small "HOT" badge uses the brand gradient.
- **Hero:** dark rounded container (`#0D1117`, radius 50px) with a tech background image; centered maroon glass "motto" pill (gradient, white uppercase 800 text, 1px white 30% border).
- **Primary button:** `#800000` background, white bold 16px, `16px 30px` padding.
- **Pill button (on dark/maroon):** white background, maroon bold text, radius 50px, `0 4px 25px rgba(0,0,0,0.25)` shadow.
- **Secondary button:** white, maroon 600 text, `12px 35px`, radius 50px.
- **Icon / carousel button:** white circle, maroon icon, 1px `#E6E6E6` border, soft shadow.
- **Dark glass cards / rows:** `rgba(255,255,255,0.06)` bg, 1px `rgba(255,255,255,0.1)` border, radius 12px, `0 2px 12px rgba(0,0,0,0.3)` shadow; status chips in green (`#4CAF50`) for guaranteed dates; prices and CTAs in maroon.
- **Inputs:** white, radius 8px, `14px 18px`, 16px text, no border (placed on colored/dark bands).
- **Footer contact band:** solid `#800000` with a particle texture, `90px 20px` padding, white text.

## Logo usage

- Use [`assets/logo.svg`](../assets/logo.svg) (colored) on white or light backgrounds.
- On dark or maroon backgrounds, render it white with `filter: brightness(0) invert(1)` — this is exactly what jsystems.pl does in its header. No separate inverted file exists.
- Keep clear space of at least the dot-ring's height around the logo; minimum height ~32px. Do not recolor the red dot accents except via the full-white treatment.

## Visual style summary

JSystems presents itself as a serious, enterprise-grade IT training provider: a deep maroon (`#800000`) carries the brand, paired with near-black tech-themed dark sections and clean white content areas. Typography is Poppins at heavy weights (700–800), with uppercase, widely tracked headlines for emphasis. Shapes are soft and modern — pill buttons, 50px-rounded containers and 12–16px cards — while glassy translucent cards on dark backgrounds add a contemporary, "tech" feel. Green status chips ("termin gwarantowany") and gold star ratings signal reliability and trust.
