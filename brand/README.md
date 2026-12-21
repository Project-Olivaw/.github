<picture>
  <source media="(prefers-color-scheme: dark)" srcset="olivaw-lockup-project-dark.png">
  <img src="olivaw-lockup-project-light.png" alt="Project Olivaw" width="360">
</picture>

# Project Olivaw brand

The short public version of the brand guideline: enough to use the logo and the colours correctly.
White is most of it, orange is the accent, black holds it together, and ice blue, red and yellow
appear only in small doses.

## Logo

| File | Use |
| --- | --- |
| `olivaw-logo-1024.png`, `-512.png` | The badge on its own warm off-white ground |
| `olivaw-badge-{861,512,256,128}.png` | The badge, transparent outside its orange ring, for any ground |
| `olivaw-lockup-project-light.png`, `-dark.png` | Badge plus PROJECT OLIVAW: black type for light grounds, paper type for dark ones |
| `olivaw-lockup-light.png`, `-dark.png` | Badge plus OLIVAW, for tight spaces |
| `olivaw-badge-mono-black-861.png`, `-mono-white-861.png` | One colour: black ink, or a white knockout for dark grounds |
| `favicon.ico` | 16, 32 and 48 px |

- Keep a quarter of the badge's diameter clear on every side.
- Smallest badge with a readable word: 64 px on screen, 18 mm in print. Smallest lockup: 200 px.
- Place it on paper, white, light grey, black or a calm area of a photo; not on orange, red, busy
  photos or gradients.
- Do not redraw, recolour, stretch, rotate, outline or crop it, add shadows, or put text over it.
- Copy the files into your repository (for example `docs/brand/`) rather than linking here.

## Colours

| Name | Hex | Use |
| --- | --- | --- |
| Paper | `#F9F5EE` | Primary: most of every surface (measured from the logo) |
| White | `#FFFFFF` | Panels, pictures, printed robot bodies |
| Black | `#000000` | The wordmark, dark cards, the body when there is no white |
| Orange | `#F95B16` | The accent: one strong element per surface. Not for text on light grounds |
| Ice blue | `#78C4E0` | Minimal accent: a second rule, information |
| Red | `#DE2329` | Minimal accent: warnings, a frame part instead of orange |
| Yellow | `#FDC507` | Minimal accent: small highlights |
| Ink | `#1F1D1A` | Body text |
| Grey | `#6F6A62` | Secondary text |
| Orange ink | `#C84005` | Orange text and links on light grounds (4.6:1 on paper) |

Proportions: about 70 paper or white, 20 black, 10 orange and accents. All colours as CSS custom
properties in `tokens.css`, and with their roles in `tokens.json`.

## Type

**Saira Expanded ExtraBold** (`fonts/`, SIL Open Font License 1.1) for the wordmark, big titles and
thumbnails, in capitals; **Source Sans 3** for everything else.

## Robots

A white body (black when there is no white filament), the interesting external parts in orange or
red (legs, bumpers, frame rails), black tyres, feet and joints, and only small yellow or ice-blue
details.
