# Lumina Art Gallery Flow

> **Source:** [aura.build design system](https://www.aura.build/design-systems/lumina-art-gallery-flow)
> **Source filename:** `lumina-art-gallery-flow-DESIGN.md`
> **Views:** 159 · **Forks:** 11 · **Featured:** yes
> **Aura ID:** `7ead052f-ccc2-415f-b015-9380a409e3af`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/lumina-art-gallery-flow.jpg

**Description:** Lumina Art Feature Section is designed for highlighting product capabilities and value points. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces.

---

---
version: "neuform-top-creators-featured"
name: "Lumina Art Gallery Flow"
description: "Lumina Art Feature Section is designed for highlighting product capabilities and value points. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces."
colors:
  primary: "#1A1A1A"
  secondary: "#E8E5DC"
  accent: "#1A1A1A"
  background: "#D4D1CA"
  surface: "#1A1A1A"
  text-primary: "#111827"
  text-secondary: "#4B5563"
  border: "#D4D1CA"
typography:
  display-lg:
    fontFamily: "Playfair Display"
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
  card: "40px"
  control: "40px"
  pill: "9999px"
components:
  card:
    background: "Use the surface token with subtle borders and HTML-matched shadow depth"
    radius: "Match the declared card radius token"
  button:
    background: "Use primary or accent colors for the main action"
    radius: "Use the control or pill radius based on the source HTML"
---
# Lumina Art Gallery Flow
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 94; favorites: 29; remixes: 7.
Tags: feature, section, animated, cta, bento, charts.
## Overview
Lumina Art Feature Section is designed for highlighting product capabilities and value points. Key features include reusable structure, responsive behavior, and production-ready presentation. It is suitable for component libraries and responsive product interfaces.

Hi, Elara Curator Curated Galleries View more Metropolitan Museum New York Uffizi Gallery Florence Renowned Artists View more Vincent van Gogh Claude Monet 1853 - 1890 Vincent van Gogh A Dutch Post-Impressionist painter…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Hi, Elara; Curated Galleries; Metropolitan Museum; Uffizi Gallery; Renowned Artists; Vincent van Gogh.
## Colors
Anchor the palette in primary #1A1A1A, secondary #E8E5DC, accent #1A1A1A, background #D4D1CA, surface #1A1A1A, text-primary #111827. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Playfair Display for display moments and Inter for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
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