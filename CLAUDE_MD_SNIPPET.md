# CLAUDE.md Snippet — Design System Integration

> Copy the section below into your project's CLAUDE.md file.
> This tells Claude Code (and other AI coding tools that read CLAUDE.md)
> to use your design system for all frontend work.

---

## Design System

Before generating any frontend code, UI components, or styling changes:

1. **Read `design_system.html`** at the repo root for visual patterns:
   - Color palette with CSS variables
   - Typography scale and font families
   - Spacing system (8px grid)
   - Existing component examples (buttons, cards, inputs, badges)
   - Custom components added by the team

2. **Read `DESIGN.md`** for rules and constraints:
   - Color usage rules (always use CSS variables, never raw hex)
   - Typography rules (max 3 weights per page)
   - Spacing rules (8px grid only)
   - Component-specific rules (border radius, padding, etc.)
   - Icon library choice
   - Things to avoid

3. **Match existing patterns exactly.** Do not invent new styles, colors, spacing values, or component patterns unless explicitly asked.

4. **After adding a new component**, update `design_system.html`:
   - Add a visual example to the "Custom Components" section
   - Include the component name, visual demo, and key CSS classes
   - This ensures future sessions inherit the new component

### Quick Reference

| Element | Token | Value |
|---------|-------|-------|
| Primary color | `var(--primary)` | #5B785E |
| Background | `var(--surface)` | #FAF8F3 |
| Card radius | `var(--radius-lg)` | 12px |
| Button radius | `var(--radius-md)` | 8px |
| Body font | `var(--font-sans)` | Inter, system-ui |
| Base spacing | 8px grid | 4, 8, 12, 16, 24, 32, 48, 64 |

---

*From the AI-Native Design System Starter Kit — selfaligned.me/starter-kit/design-system*
