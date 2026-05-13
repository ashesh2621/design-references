# Planetary Scale Infrastructure

> **Source:** [aura.build design system](https://www.aura.build/design-systems/planetary-scale-infrastructure)
> **Source filename:** `planetary-scale-infrastructure-DESIGN.md`
> **Views:** 25 · **Forks:** 2 · **Featured:** yes
> **Aura ID:** `27c00a78-a6a1-4c0e-82a6-02b54e512571`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/planetary-scale-infrastructure.png

**Description:** 

---

---
version: "neuform-top-creators-featured"
name: "Planetary Scale Infrastructure"
description: ""
colors:
  primary: "#D946EF"
  secondary: "#6366F1"
  accent: "#6366F1"
  background: "#0F1115"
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
# Planetary Scale Infrastructure
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 5; favorites: 1; remixes: 1.
Tags: section, bento, cta, effect.
## Overview
Planetary Scale Infrastructure is a Neuform Featured template imported as a reusable Aura DESIGN.md system.
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Follow the rendered preview for headline scale, supporting copy, navigation density, and component placement.
## Colors
Anchor the palette in primary #D946EF, secondary #6366F1, accent #6366F1, background #0F1115, surface #18181B, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Inter for display moments and Inter for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
## Layout
Keep spacing deliberate and stable. Favor the same grid direction, max-width behavior, card density, and responsive stacking seen in the HTML. Do not replace distinctive source structures with generic SaaS sections.
## Components
Authentication and CTA controls should preserve the source button hierarchy, input density, and focused conversion path.
## Motion
Preserve existing motion cues such as masked reveals, staggered entrance, hover lift, scroll-triggered transitions, and ambient movement. Keep easing smooth and restrained.
## WebGL & Effects

If the source includes canvas, WebGL, Three.js, gradients, particles, or atmospheric effects, rebuild them as supporting layers behind the content. Keep effects performant, responsive, and secondary to the interface.

## Guardrails
- Do not flatten the source into a generic card grid.
- Do not swap the color mode unless the source clearly supports it.
- Preserve the first viewport signal, focal object, and visual density.
- Keep buttons, cards, and badges aligned to the same radius and border language.