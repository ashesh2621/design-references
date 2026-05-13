# Mobile Job App Flow

> **Source:** [aura.build design system](https://www.aura.build/design-systems/mobile-job-app-flow)
> **Source filename:** `mobile-job-app-flow-DESIGN.md`
> **Views:** 83 · **Forks:** 3 · **Featured:** yes
> **Aura ID:** `58dd2ed9-3d49-47a6-982d-92163af8b51b`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/mobile-job-app-flow.jpg

**Description:** Mobile Job Hero Section is designed for introducing a product with clear above-the-fold messaging. Key features include headline hierarchy, supporting copy, and a primary call-to-action. It is suitable for homepage hero areas and campaign landing pages.

---

---
version: "neuform-top-creators-featured"
name: "Mobile Job App Flow"
description: "Mobile Job Hero Section is designed for introducing a product with clear above-the-fold messaging. Key features include headline hierarchy, supporting copy, and a primary call-to-action. It is suitable for homepage hero areas and campaign landing pages."
colors:
  primary: "#FFCF54"
  secondary: "#8E8E93"
  accent: "#1DB954"
  background: "#D19E15"
  surface: "#8E8E93"
  text-primary: "#FFFFFF"
  text-secondary: "#A1A1AA"
  border: "#8E8E93"
typography:
  display-lg:
    fontFamily: "ui-sans-serif"
    fontSize: "64px"
    fontWeight: 500
    lineHeight: "1.04"
    letterSpacing: "0"
  body-md:
    fontFamily: "ui-sans-serif"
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
  card: "40px"
  control: "20px"
  pill: "9999px"
components:
  card:
    background: "Use the surface token with subtle borders and HTML-matched shadow depth"
    radius: "Match the declared card radius token"
  button:
    background: "Use primary or accent colors for the main action"
    radius: "Use the control or pill radius based on the source HTML"
---
# Mobile Job App Flow
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 30; favorites: 10; remixes: 0.
Tags: hero, section, animated, threejs, cta, effect.
## Overview
Mobile Job Hero Section is designed for introducing a product with clear above-the-fold messaging. Key features include headline hierarchy, supporting copy, and a primary call-to-action. It is suitable for homepage hero areas and campaign landing pages.

Hello, Sarah! Wish you good day. Recent Jobs View all SoundWave Product Designer Fulltime Remote Browse Category View all Recommended 264+ Job Nearby 231+ Job Recently Added 250+ Job Applied Jobs See your applied jobs h…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Hello, Sarah!; Recent Jobs; Product Designer; Category; Recommended; Nearby.
## Colors
Anchor the palette in primary #FFCF54, secondary #8E8E93, accent #1DB954, background #D19E15, surface #8E8E93, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use ui-sans-serif for display moments and ui-sans-serif for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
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