# Telemetry Diagnostics

> **Source:** [aura.build design system](https://www.aura.build/design-systems/telemetry-diagnostics)
> **Source filename:** `telemetry-diagnostics-DESIGN.md`
> **Views:** 37 · **Forks:** 1 · **Featured:** yes
> **Aura ID:** `29a79563-b1ba-4c73-83d5-8dececc6551d`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/telemetry-diagnostics.png

**Description:** 

---

---
version: "neuform-top-creators-featured"
name: "Telemetry Diagnostics"
description: "UPLINK: STABLE"
colors:
  primary: "#8EB364"
  secondary: "#C3D1B6"
  accent: "#8EB364"
  background: "#C9D1C1"
  surface: "#C3D1B6"
  text-primary: "#111827"
  text-secondary: "#4B5563"
  border: "#C9D1C1"
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: "64px"
    fontWeight: 500
    lineHeight: "1.04"
    letterSpacing: "0"
  body-md:
    fontFamily: "DM Mono"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "1.6"
  label-md:
    fontFamily: "DM Mono"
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
# Telemetry Diagnostics
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 5; favorites: 2; remixes: 1.
Tags: dashboard, charts, bento, dither, action, animated, effect.
## Overview
Telemetry Diagnostics is a Neuform Featured template imported as a reusable Aura DESIGN.md system.

UPLINK: STABLE
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Diagnostics; System / Matrix.
## Colors
Anchor the palette in primary #8EB364, secondary #C3D1B6, accent #8EB364, background #C9D1C1, surface #C3D1B6, text-primary #111827. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Cormorant Garamond for display moments and DM Mono for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use DM Mono or an equivalent mono face.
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