# Design System Rules

> This file gives AI coding tools (Claude Code, Cursor, Codex) the non-visual rules
> for your design system. Pair with `design_system.html` for visual reference.

## Philosophy

[1-2 sentences about your design approach.]
<!-- Example: "Warm, readable, Kindle-paper aesthetic. Calm interactions. Clear visual hierarchy." -->

## Color Rules

- Use CSS variables from `design_system.html` (e.g., `var(--primary)`) not raw hex values
- Surface hierarchy: `--surface` (page bg) → `--surface-raised` (cards) → `--surface-white` (modals, inputs)
- Never use pure black (#000000) for text. Use `--text-primary` (#2B2B2B)

## Typography Rules

- Headings: serif font (if using one) or sans-serif bold
- Body: sans-serif, 16px base, 1.6 line-height
- Code: monospace, 14px, with subtle background (`--surface-raised`)
- Maximum 3 font weights per page: regular (400), medium (500/600), bold (700)

## Spacing Rules

- Follow the 8px grid: 4, 8, 12, 16, 24, 32, 48, 64
- Component internal padding: 16-24px
- Section spacing: 32-64px
- Card border-radius: 12px (`--radius-lg`)
- Button border-radius: 8px (`--radius-md`)

## Component Rules

### Buttons
- Primary: `--primary` background, white text, `--radius-md` corners
- Secondary: transparent background, `--primary` border and text
- Ghost: transparent everything, `--text-secondary` text
- All buttons: 14px font, 600 weight, 10px 20px padding

### Cards
- Always: `--surface-white` background, 1px `--border` border, `--radius-lg` corners
- Standard padding: 24px
- Card titles: 16px, 600 weight

### Inputs
- 1px `--border` border, `--radius-md` corners
- Focus: `--border-focus` border + 3px `--primary-light` ring
- Placeholder: `--text-tertiary`

### Badges
- Pill shape: `--radius-full`
- Light background + dark text from same color family
- 12px font, 600 weight, 2px 10px padding

## Icon Library

<!-- Choose ONE icon library and stick to it -->
- Library: [Phosphor / Heroicons / Lucide / your choice]
- Default size: 20px
- Default weight: regular (not bold, not thin)
- Color: inherit from parent text color

## Do NOT

- Use blue (#0000FF or similar) for primary actions
- Mix icon libraries
- Use bento grid layouts
- Use gradient backgrounds on cards
- Invent new spacing values outside the 8px grid
- Add new colors without updating `design_system.html`

## When Adding New Components

1. Check `design_system.html` for existing patterns
2. Match the typography scale, spacing grid, and color variables
3. After building, **update design_system.html** with the new component
4. Add the component to the "Custom Components" section at the bottom of the HTML file

This last step is what makes the system living. Every developer contributes. Every AI session benefits.
