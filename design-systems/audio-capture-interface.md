# Audio Capture Interface

> **Source:** [aura.build design system](https://www.aura.build/design-systems/audio-capture-interface)
> **Source filename:** `audio-capture-interface-DESIGN.md`
> **Views:** 19 · **Forks:** 3 · **Featured:** yes
> **Aura ID:** `55aa97df-c0b3-40f3-b7a1-e9999ebf7ed0`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/audio-capture-interface.jpg

**Description:** Audio Capture Button Component is designed for building reusable UI components in modern web projects. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces.

---

---
version: "neuform-top-creators-featured"
name: "Audio Capture Interface"
description: "Audio Capture Button Component is designed for building reusable UI components in modern web projects. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces."
colors:
  primary: "#FA3E3E"
  secondary: "#FFFFFF"
  accent: "#F55D2C"
  background: "#FFFFFF"
  surface: "#303033"
  text-primary: "#111827"
  text-secondary: "#4B5563"
  border: "#303033"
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
  card: "3px"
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
# Audio Capture Interface
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 9; favorites: 9; remixes: 3.
Tags: button, animated, action, effect, cta.
## Overview
Audio Capture Button Component is designed for building reusable UI components in modern web projects. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces.

Session Active Capturing spatial audio. 02:34 Active Voice Session...
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Session Active.
## Colors
Anchor the palette in primary #FA3E3E, secondary #FFFFFF, accent #F55D2C, background #FFFFFF, surface #303033, text-primary #111827. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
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