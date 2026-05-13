# Slide Insights Background Effect

> **Source:** [aura.build design system](https://www.aura.build/design-systems/slide-insights-background-effect)
> **Source filename:** `slide-insights-background-effect-DESIGN.md`
> **Views:** 48 · **Forks:** 1 · **Featured:** yes
> **Aura ID:** `44d57bce-6d97-41bd-937b-548adb29c0eb`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/slide-insights-background-effect.png

**Description:** Slide Insights Background Effect is designed for adding visual depth with decorative background effects. Key features include layered visual treatments and atmospheric effects. Built with Tailwind CSS, it is suitable for hero backdrops and visual-first marketing layouts. It includes animated visual treatment for strong

---

---
version: "neuform-top-creators-featured"
name: "Slide Insights Background Effect"
description: "Slide Insights Background Effect is designed for adding visual depth with decorative background effects. Key features include layered visual treatments and atmospheric effects. Built with Tailwind CSS, it is suitable for hero backdrops and visual-first marketing layouts. It includes animated visual treatment for strong"
colors:
  primary: "#059669"
  secondary: "#1A1A1A"
  accent: "#059669"
  background: "#1A1A1A"
  surface: "#F5F4F0"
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
# Slide Insights Background Effect
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 4; favorites: 1; remixes: 0.
Tags: background, animated, webgl, effect, dither.
## Overview
Slide Insights Background Effect is designed for adding visual depth with decorative background effects. Key features include layered visual treatments and atmospheric effects. Built with Tailwind CSS, it is suitable for hero backdrops and visual-first marketing layouts. It includes animated visual treatment for strong

Design Slide UX Insights Visual Hierarchy design.co/resources 01 05 pixels that tell a story Vol. 01 — Edition @design.mastery Save for later
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Follow the rendered preview for headline scale, supporting copy, navigation density, and component placement.
## Colors
Anchor the palette in primary #059669, secondary #1A1A1A, accent #059669, background #1A1A1A, surface #F5F4F0, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Inter for display moments and Playfair Display for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
## Layout
Keep spacing deliberate and stable. Favor the same grid direction, max-width behavior, card density, and responsive stacking seen in the HTML. Do not replace distinctive source structures with generic SaaS sections.
## Components
Cards, buttons, badges, navigation, and repeated blocks should preserve the source geometry, border treatment, and hover feel.
## Motion
Preserve existing motion cues such as masked reveals, staggered entrance, hover lift, scroll-triggered transitions, and ambient movement. Keep easing smooth and restrained.
## WebGL & Effects

If the source includes canvas, WebGL, Three.js, gradients, particles, or atmospheric effects, rebuild them as supporting layers behind the content. Keep effects performant, responsive, and secondary to the interface.

## Guardrails
- Do not flatten the source into a generic card grid.
- Do not swap the color mode unless the source clearly supports it.
- Preserve the first viewport signal, focal object, and visual density.
- Keep buttons, cards, and badges aligned to the same radius and border language.