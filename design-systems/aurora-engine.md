# Aurora Engine

> **Source:** [aura.build design system](https://www.aura.build/design-systems/aurora-engine)
> **Source filename:** `aurora-engine-DESIGN.md`
> **Views:** 202 · **Forks:** 5 · **Featured:** yes
> **Aura ID:** `c4eb1ae6-8c1a-46e2-a1c6-8837f53e82c3`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/aurora-engine.jpg

**Description:** Aurora Engine Pricing Section is designed for comparing plans and supporting conversion decisions. Key features include plan comparison blocks and conversion-oriented actions. Built with custom CSS, it is suitable for subscription pricing pages and plan comparison experiences.

---

---
version: "neuform-top-creators-featured"
name: "Aurora Engine"
description: "Aurora Engine Pricing Section is designed for comparing plans and supporting conversion decisions. Key features include plan comparison blocks and conversion-oriented actions. Built with custom CSS, it is suitable for subscription pricing pages and plan comparison experiences."
colors:
  primary: "#2DD4BF"
  secondary: "#0A0A0A"
  accent: "#2DD4BF"
  background: "#0A0A0A"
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
# Aurora Engine
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 158; favorites: 17; remixes: 3.
Tags: pricing, section, billing, cta, animated.
## Overview
Aurora Engine Pricing Section is designed for comparing plans and supporting conversion decisions. Key features include plan comparison blocks and conversion-oriented actions. Built with custom CSS, it is suitable for subscription pricing pages and plan comparison experiences.

Aurora Features Documentation Showcase Pricing Log in Sign up Introducing Engine v2.0 Architect the future of interaction. Harness the power of fluid dynamics in your browser. Build immersive, performant digital environ…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Architect the future of interaction..
## Colors
Anchor the palette in primary #2DD4BF, secondary #0A0A0A, accent #2DD4BF, background #0A0A0A, surface #18181B, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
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