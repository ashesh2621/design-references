# Integration Section

> **Source:** [aura.build design system](https://www.aura.build/design-systems/integration-section)
> **Source filename:** `integration-section-DESIGN.md`
> **Views:** 8 · **Forks:** 0 · **Featured:** yes
> **Aura ID:** `8dd0d359-dc83-4857-9fef-f036ee53f62f`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/integration-section.jpg

**Description:** Integration Built Content Section is designed for structuring a full-width content block for landing pages. Key features include reusable layout structure, responsive behavior, and production-ready styling. Built with custom CSS, it is suitable for component libraries and responsive product interfaces.

---

---
version: "neuform-top-creators-featured"
name: "Integration Section"
description: "Integration Built Content Section is designed for structuring a full-width content block for landing pages. Key features include reusable layout structure, responsive behavior, and production-ready styling. Built with custom CSS, it is suitable for component libraries and responsive product interfaces."
colors:
  primary: "#60A5FA"
  secondary: "#FFFFFF"
  accent: "#EAB308"
  background: "#050505"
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
# Integration Section
Source: Neuform Featured templates from top creators. Author: Sourany Phomhome (@sou). Views: 2; favorites: 2; remixes: 0.
Tags: section, css, layout, content, responsive.
## Overview
Integration Built Content Section is designed for structuring a full-width content block for landing pages. Key features include reusable layout structure, responsive behavior, and production-ready styling. Built with custom CSS, it is suitable for component libraries and responsive product interfaces.

Integration Built for engineers. Integrate effortlessly via our unified CLI or REST APIs. Omi drops into your existing CI/CD pipelines, bringing instant spatial logic to legacy applications without a full rewrite. API O…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: Built for engineers.; API Orchestration; Real-Time Telemetry; Distributed Compute.
## Colors
Anchor the palette in primary #60A5FA, secondary #FFFFFF, accent #EAB308, background #050505, surface #18181B, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use Inter for display moments and JetBrains Mono for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
## Layout
Keep spacing deliberate and stable. Favor the same grid direction, max-width behavior, card density, and responsive stacking seen in the HTML. Do not replace distinctive source structures with generic SaaS sections.
## Components
Cards, buttons, badges, navigation, and repeated blocks should preserve the source geometry, border treatment, and hover feel.
## Motion
Preserve existing motion cues such as masked reveals, staggered entrance, hover lift, scroll-triggered transitions, and ambient movement. Keep easing smooth and restrained.
## Guardrails
- Do not flatten the source into a generic card grid.
- Do not swap the color mode unless the source clearly supports it.
- Preserve the first viewport signal, focal object, and visual density.
- Keep buttons, cards, and badges aligned to the same radius and border language.