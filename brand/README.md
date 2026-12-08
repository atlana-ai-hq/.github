# Atlana brand kit

SVG is the source format; PNG exports are included. The A is the organization mark. Each product keeps its own mark: Station is the orbital station, moons is the moon, Constellations is the stars.

- primary-dark: white/lavender A for dark surfaces
- primary-light: dark A for light surfaces
- flat-dark / flat-light: solid colors
- mono-white / mono-black: single-color marks
- github-avatar: square purple background, suitable for circular cropping
- favicon: SVG, ICO and PNG sizes 16–512

Palette: #7200FF purple, #D000FF magenta, #080612 deep space, #C9B5FF lavender, #FFFFFF white.

Use primary-dark on dark backgrounds and primary-light on light backgrounds. Keep clear space around the mark.

HTML: `<link rel="icon" href="/favicon.svg" type="image/svg+xml">`

`favicon.ico` is re-encoded with RGBA frames (16, 32, 48) so Next.js/Turbopack can read it.

Embed the mark in a README so it follows GitHub's light or dark theme:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlana-ai-hq/.github/main/brand/primary-dark.svg">
  <img src="https://raw.githubusercontent.com/atlana-ai-hq/.github/main/brand/primary-light.svg" alt="Atlana" width="96">
</picture>
```
