# Aethel - Architectural Concepts

> **Source:** [aura.build design system](https://www.aura.build/design-systems/aethel-architectural-concepts-3)
> **Source filename:** `aethel-architectural-concepts-3-DESIGN.md`
> **Views:** 132 · **Forks:** 0 · **Featured:** yes
> **Aura ID:** `f7c3b3f6-4b3a-4301-a815-182a8cc3fc0f`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/aethel-architectural-concepts-3.jpg

**Description:** Aethel Architectural Dashboard Section is designed for demonstrating application workflows and interface hierarchy. Key features include clear information density, modular panels, and interface rhythm. It is suitable for product showcases, admin panels, and analytics experiences.

---

---
version: "neuform-top-creators-featured"
name: "Aethel - Architectural Concepts"
description: "Aethel Architectural Dashboard Section is designed for demonstrating application workflows and interface hierarchy. Key features include clear information density, modular panels, and interface rhythm. It is suitable for product showcases, admin panels, and analytics experiences."
colors:
  primary: "#1C1917"
  secondary: "#18181B"
  accent: "#1C1917"
  background: "#1C1917"
  surface: "#18181B"
  text-primary: "#FFFFFF"
  text-secondary: "#A1A1AA"
  border: "#27272A"
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: "64px"
    fontWeight: 500
    lineHeight: "1.04"
    letterSpacing: "0"
  body-md:
    fontFamily: "Inter"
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
  card: "16px"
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
# Aethel - Architectural Concepts
Source: Neuform Featured templates from top creators. Author: Vanh DesignCode (@vanh). Views: 86; favorites: 2; remixes: 0.
Tags: dashboard, animated, webgl, threejs, charts, billing, navigation, links.
## Overview
Aethel Architectural Dashboard Section is designed for demonstrating application workflows and interface hierarchy. Key features include clear information density, modular panels, and interface rhythm. It is suitable for product showcases, admin panels, and analytics experiences.

Aethel Concepts Archives Initiatives 02 Prism Construct Dimensional Metrics: Total Elevation: >450m Base Footprint: 200m x 200m Volume: Classified Core Materials: Primary: Photonic Obsidian Glass Framework: Anodized Tit…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Prism Construct.
## Colors
Anchor the palette in primary #1C1917, secondary #18181B, accent #1C1917, background #1C1917, surface #18181B, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Inter for display moments and Inter for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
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