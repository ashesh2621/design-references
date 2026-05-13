# Mood Tracker Analytics

> **Source:** [aura.build design system](https://www.aura.build/design-systems/mood-tracker-analytics)
> **Source filename:** `mood-tracker-analytics-DESIGN.md`
> **Views:** 17 · **Forks:** 0 · **Featured:** yes
> **Aura ID:** `a60005dc-d14e-4783-98b4-b60e49aba0f9`
> **Thumbnail:** design-system-thumbnails/neuform-top-creators-featured/mood-tracker-analytics.jpg

**Description:** Mood Tracker UI Showcase Section is designed for demonstrating an application interface and hierarchy. Key features include dashboard-like visual hierarchy and dense but readable content organization. Built with custom CSS, it is suitable for product showcases and interface-first landing experiences.

---

---
version: "neuform-top-creators-featured"
name: "Mood Tracker Analytics"
description: "Mood Tracker UI Showcase Section is designed for demonstrating an application interface and hierarchy. Key features include dashboard-like visual hierarchy and dense but readable content organization. Built with custom CSS, it is suitable for product showcases and interface-first landing experiences."
colors:
  primary: "#F97316"
  secondary: "#161616"
  accent: "#F97316"
  background: "#F97316"
  surface: "#161616"
  text-primary: "#FFFFFF"
  text-secondary: "#A1A1AA"
  border: "#525252"
typography:
  display-lg:
    fontFamily: "JetBrains Mono"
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
  card: "36px"
  control: "35px"
  pill: "9999px"
components:
  card:
    background: "Use the surface token with subtle borders and HTML-matched shadow depth"
    radius: "Match the declared card radius token"
  button:
    background: "Use primary or accent colors for the main action"
    radius: "Use the control or pill radius based on the source HTML"
---
# Mood Tracker Analytics
Source: Neuform Featured templates from top creators. Author: Meng To (@mengto). Views: 5; favorites: 5; remixes: 0.
Tags: dashboard, charts, bento, animated, effect.
## Overview
Mood Tracker UI Showcase Section is designed for demonstrating an application interface and hierarchy. Key features include dashboard-like visual hierarchy and dense but readable content organization. Built with custom CSS, it is suitable for product showcases and interface-first landing experiences.

9:41 What's your current state? Logged today: 3 GREAT FAIR POOR Log History Stats 9:41 Recent Activity Tracked: 28 of 30 days GREAT: 8 • FAIR: 12 • POOR: 10 Log History Stats 9:41 Mood Analytics Past 30 days summary Gre…
## Composition
Use the attached HTML reference as the source of truth. Preserve the visible hierarchy, first-screen composition, section rhythm, density, and interaction tone before adapting copy or content.
Key visible headings include: What's your current state?; Recent Activity; Mood Analytics.
## Colors
Anchor the palette in primary #F97316, secondary #161616, accent #F97316, background #F97316, surface #161616, text-primary #FFFFFF. Keep background, surface, text, and border roles distinct so generated layouts retain the same contrast pattern as the source.
## Typography
Use JetBrains Mono for display moments and JetBrains Mono for body copy unless the HTML clearly demands a compatible fallback. Labels and technical metadata should use JetBrains Mono or an equivalent mono face.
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