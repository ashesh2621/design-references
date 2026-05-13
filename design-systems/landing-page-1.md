# Landing Page

> **Source:** [aura.build design system](https://www.aura.build/design-systems/landing-page-1)
> **Source filename:** `landing-page-1-DESIGN.md`
> **Views:** 56 · **Forks:** 4 · **Featured:** yes
> **Aura ID:** `7611cc6c-a320-4b9b-a95d-bdf670b5cccd`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/landing-page-1.jpg

**Description:** Put Engineering Button Component is designed for building reusable UI components in modern web projects. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces.

---

---
version: "neuform-top-creators-featured"
name: "Landing Page"
description: "Put Engineering Button Component is designed for building reusable UI components in modern web projects. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces."
colors:
  primary: "#EF4444"
  secondary: "#111113"
  accent: "#EAB308"
  background: "#111113"
  surface: "#1C1414"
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
# Landing Page
Source: Neuform Featured templates from top creators. Author: Sourany Phomhome (@sou). Views: 20; favorites: 5; remixes: 4.
Tags: button, animated, cta, dither, action, effect.
## Overview
Put Engineering Button Component is designed for building reusable UI components in modern web projects. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces.

v2.0 Orchestration Put engineering workflows on autopilot Start building Read the docs DEV-1042 Reduce primary API latency DEV-1043 Implement global caching layer Infrastructure DEV-091 Fix dashboard hydration errors Bu…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Put engineering workflows on autopilot.
## Colors
Anchor the palette in primary #EF4444, secondary #111113, accent #EAB308, background #111113, surface #1C1414, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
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