# Evolve Systems Hero Section

> **Source:** [aura.build design system](https://www.aura.build/design-systems/evolve-systems-hero-section)
> **Source filename:** `evolve-systems-hero-section-DESIGN.md`
> **Views:** 18 · **Forks:** 1 · **Featured:** yes
> **Aura ID:** `255257d9-804a-4baa-9e08-2d892f7ed9de`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/evolve-systems-hero-section.png

**Description:** Evolve Systems Hero Section is designed for introducing a product with a clear above-the-fold message. Key features include high-contrast headline hierarchy, supporting copy, and a primary action. Built with custom CSS, it is suitable for homepage headers and campaign landing pages. It includes animated visual treatmen

---

---
version: "neuform-top-creators-featured"
name: "Evolve Systems Hero Section"
description: "Evolve Systems Hero Section is designed for introducing a product with a clear above-the-fold message. Key features include high-contrast headline hierarchy, supporting copy, and a primary action. Built with custom CSS, it is suitable for homepage headers and campaign landing pages. It includes animated visual treatmen"
colors:
  primary: "#32F0D6"
  secondary: "#FFFFFF"
  accent: "#0066FF"
  background: "#FFFFFF"
  surface: "#FFFFFF"
  text-primary: "#111827"
  text-secondary: "#4B5563"
  border: "#E5E7EB"
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: "64px"
    fontWeight: 500
    lineHeight: "1.04"
    letterSpacing: "0"
  body-md:
    fontFamily: "JetBrains Mono"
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
  card: "4px"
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
# Evolve Systems Hero Section
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 8; favorites: 1; remixes: 1.
Tags: hero, section, animated, webgl, cta, effect.
## Overview
Evolve Systems Hero Section is designed for introducing a product with a clear above-the-fold message. Key features include high-contrast headline hierarchy, supporting copy, and a primary action. Built with custom CSS, it is suitable for homepage headers and campaign landing pages. It includes animated visual treatmen

A sleek, dark-themed landing page for NexusAI featuring dynamic, angled WebGL line animations and a minimalist interface.
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Capabilities that grow with your systems.
## Colors
Anchor the palette in primary #32F0D6, secondary #FFFFFF, accent #0066FF, background #FFFFFF, surface #FFFFFF, text-primary #111827. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Inter for display moments and JetBrains Mono for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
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