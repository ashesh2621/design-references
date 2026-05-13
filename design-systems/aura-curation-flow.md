# Aura - Curation Flow

> **Source:** [aura.build design system](https://www.aura.build/design-systems/aura-curation-flow)
> **Source filename:** `aura-curation-flow-DESIGN.md`
> **Views:** 204 · **Forks:** 7 · **Featured:** yes
> **Aura ID:** `78b2cc7f-8076-4851-8bb8-c2997a33a603`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/aura-curation-flow.jpg

**Description:** Aura Curation Dashboard Section is designed for demonstrating application workflows and interface hierarchy. Key features include clear information density, modular panels, and interface rhythm. It is suitable for product showcases, admin panels, and analytics experiences.

---

---
version: "neuform-top-creators-featured"
name: "Aura - Curation Flow"
description: "Aura Curation Dashboard Section is designed for demonstrating application workflows and interface hierarchy. Key features include clear information density, modular panels, and interface rhythm. It is suitable for product showcases, admin panels, and analytics experiences."
colors:
  primary: "#7A9E7E"
  secondary: "#E1E5DF"
  accent: "#7A9E7E"
  background: "#E1E5DF"
  surface: "#7A9E7E"
  text-primary: "#111827"
  text-secondary: "#4B5563"
  border: "#2C3B31"
typography:
  display-lg:
    fontFamily: "Geist"
    fontSize: "64px"
    fontWeight: 500
    lineHeight: "1.04"
    letterSpacing: "0"
  body-md:
    fontFamily: "Playfair Display"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "1.6"
  label-md:
    fontFamily: "JetBrains Mono"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: "1.2"
spacing:
  base: "8px"
  gap: "16px"
  card-padding: "24px"
  section-padding: "80px"
rounded:
  card: "8px"
  control: "8px"
  pill: "9999px"
components:
  card:
    background: "Use the surface token with subtle borders and HTML-matched shadow depth"
    radius: "Match the declared card radius token"
  button:
    background: "Use primary or accent colors for the main action"
    radius: "Use the control or pill radius based on the source HTML"
---
# Aura - Curation Flow
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 143; favorites: 31; remixes: 5.
Tags: dashboard, animated, webgl, threejs, bento, dither, charts, navigation.
## Overview
Aura Curation Dashboard Section is designed for demonstrating application workflows and interface hierarchy. Key features include clear information density, modular panels, and interface rhythm. It is suitable for product showcases, admin panels, and analytics experiences.

1853 • 1890 Vincent van Gogh A Dutch post-impressionist pioneer, utilizing sweeping, emotional colorscapes that laid the groundwork for modern expression. Signature Works Archive Starry Night 1889 Sunflowers 1888 Elara…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Vincent van Gogh; Signature Works; Starry Night; Sunflowers; Elara Vance; Collection Insights.
## Colors
Anchor the palette in primary #7A9E7E, secondary #E1E5DF, accent #7A9E7E, background #E1E5DF, surface #7A9E7E, text-primary #111827. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Geist for display moments and Playfair Display for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
## Layout
Keep spacing deliberate and stable. Favor the same grid direction, max-width behavior, card density, and responsive stacking seen in the HTML. Do not replace distinctive source structures with generic SaaS sections.
## Components
Dashboard, chart, and data panels should preserve their compact operational hierarchy, nested surfaces, and metric emphasis.
## Motion
Preserve existing motion cues such as masked reveals, staggered entrance, hover lift, scroll-triggered transitions, and ambient movement. Keep easing smooth and restrained.
## WebGL & Effects

If the source includes canvas, WebGL, Three.js, gradients, particles, or atmospheric effects, rebuild them as supporting layers behind the content. Keep effects performant, responsive, and secondary to the interface.

## Guardrails
- Do not flatten the source into a generic card grid.
- Do not swap the color mode unless the source clearly supports it.
- Preserve the first viewport signal, focal object, and visual density.
- Keep buttons, cards, and badges aligned to the same radius and border language.