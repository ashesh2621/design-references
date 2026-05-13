# UI Design System

> **Source:** [aura.build skill](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/creative-design/ui-design-system/SKILL.md)
> **Views:** 25 · **Forks:** 0 · **Featured:** no
> **Aura ID:** `60a8b7b7-b6fe-46ed-9992-abfc27caf45a`

**Description:** A professional toolkit for creating scalable design systems, generating tokens, and documenting components with a focus on accessibility and handoff.

---

---
name: ui-design-system
description: UI design system toolkit for Senior UI Designer including design token generation, component documentation, responsive design calculations, and developer handoff tools. Use for creating design systems, maintaining visual consistency, and facilitating design-dev collaboration.
keywords: design-system, ui-design, typography, color, layout, responsive, accessibility, documentation
---

# UI Design System

Professional toolkit for creating and maintaining scalable design systems.

## Core Capabilities
- Design token generation (colors, typography, spacing)
- Component system architecture
- Responsive design calculations
- Accessibility compliance
- Developer handoff documentation

## Key Scripts

### design_token_generator.py
Generates complete design system tokens from brand colors.

**Usage**: `python scripts/design_token_generator.py [brand_color] [style] [format]`
- Styles: modern, classic, playful
- Formats: json, css, scss

**Features**:
- Complete color palette generation
- Modular typography scale
- 8pt spacing grid system
- Shadow and animation tokens
- Responsive breakpoints
- Multiple export formats