# AI-Native Design System Starter Kit

**Your AI coding tool does not open Figma.** It does not browse Storybook. It does not ask your designer on Slack.

If your design system is not in the codebase, it does not exist for the AI.

This starter kit gives you three files that fix that in 15 minutes. Every Claude Code, Cursor, and Codex session in your repo will generate UI components that match your brand.

Based on the `design_system.html` pattern described by [Thariq Shihipar](https://www.chatprd.ai/how-i-ai/claude-code-anthropic-thariq-shihipar-on-replacing-markdown-with-html) (Engineering Lead, Claude Code at Anthropic).

## The Problem

Traditional design system workflow per new component:

1. Developer checks Figma (if they remember) — 5 min
2. Cross-references with Storybook (if it exists) — 5 min
3. Builds component from memory/approximation — 20 min
4. Designer reviews, flags inconsistencies — 1 day wait
5. Developer fixes — 15 min
6. Re-review — 1 day wait

**Total: ~2.5 days** accounting for async review cycles.

AI-native workflow with `design_system.html`:

1. Developer prompts Claude: "Build a settings card following our design system" — 30 sec
2. Claude reads `design_system.html`, generates matching component — 2 min
3. Visual check — 2 min

**Total: ~5 minutes.**

## What's Included

```
├── design_system.html      # Visual reference — colors, typography, spacing, components
├── DESIGN.md               # Non-visual rules — dos, don'ts, constraints
├── CLAUDE_MD_SNIPPET.md    # Copy-paste section for your CLAUDE.md
├── LICENSE                 # MIT
└── README.md               # You're reading it
```

| File | What AI reads it for |
|------|---------------------|
| `design_system.html` | Visual patterns: color palette, type scale, component examples. Open in browser to preview. |
| `DESIGN.md` | Constraints: spacing grid, icon library, things to avoid. Rules the AI follows. |
| `CLAUDE_MD_SNIPPET.md` | Wiring: tells Claude Code / Cursor / Codex where to find the design system files. |

## Quick Start (15 minutes)

### Step 1: Copy to your repo

```bash
# Clone this repo
git clone https://github.com/Epistemic-Me/ai-native-design-system-starter-kit.git

# Copy the three files to your project root
cp ai-native-design-system-starter-kit/design_system.html /path/to/your/repo/
cp ai-native-design-system-starter-kit/DESIGN.md /path/to/your/repo/
```

Or just download the files directly from this repo.

### Step 2: Customize for your brand

Open `design_system.html` and replace the CSS variables at the top:

```css
:root {
  --primary: #5B785E;       /* ← Your accent color */
  --surface: #FAF8F3;       /* ← Your background */
  --text-primary: #2B2B2B;  /* ← Your text color */
  --font-sans: 'Inter', system-ui, sans-serif;  /* ← Your font */
}
```

Open `DESIGN.md` and update:
- Your design philosophy (1-2 sentences)
- Your icon library choice
- Your specific "Do NOT" rules

**Pro tip:** Instead of doing this manually, ask Claude Code:

```
Analyze the existing frontend codebase — CSS variables, component patterns,
color usage, typography, spacing. Update design_system.html and DESIGN.md
to match what you find in the code.
```

### Step 3: Wire up CLAUDE.md

Open `CLAUDE_MD_SNIPPET.md`, copy the "Design System" section, paste it into your project's `CLAUDE.md`.

If you don't have a `CLAUDE.md` yet, create one at your repo root and paste the snippet as the starting content.

### Step 4: Commit and go

```bash
git add design_system.html DESIGN.md CLAUDE.md
git commit -m "feat: add AI-native design system"
```

Every future AI coding session in your repo now has visual context.

## The Compounding Trick

The last rule in `DESIGN.md`:

> After adding a new component, **update design_system.html** with the new component.

This is what makes the system living. Every developer who builds a component also documents it. The next developer (or the next AI session) gets that component as context. The system gets more accurate with every PR instead of drifting further from reality.

[Ryan Lopopolo at OpenAI](https://www.youtube.com/watch?v=example) calls this "encoding leverage." Every improvement to the harness makes every future session better.

## Why HTML instead of Markdown?

Thariq Shihipar's argument: with 1M+ token context windows, HTML's 2-4x token cost is irrelevant. The cognitive return is higher. An HTML design system shows the AI what components look like, not just what they are named. Color swatches are rendered, not described. Typography specimens are visible, not listed.

Markdown tells the AI "use `#5B785E` for primary." HTML shows it.

## Preview

Open `design_system.html` in your browser to see the full template:

- Color palette with swatches (brand, surfaces, text, semantic)
- Typography scale with specimens (H1-H4, body, small, code)
- Spacing system visualization (8px grid)
- Component demos (buttons, inputs, cards, badges)
- Empty "Custom Components" section for your team to fill

## Real-World Examples

This pattern is used in production by:
- **Anthropic** — Thariq's team uses design_system.html for Claude Code development
- **Clarity / Mystica** — Our own design system HTML file drives consistency across 3 products
- **OpenAI** — Ryan Lopopolo's harness structure (agents.md + docs tree) follows the same "context in the codebase" principle

## Contributing

Found a better component template? Have a variant for Tailwind, shadcn, or another framework? PRs welcome.

Ideas for contributions:
- Framework-specific variants (`design_system_tailwind.html`, `design_system_shadcn.html`)
- Dark mode template
- Figma-to-HTML extraction script
- Automated design_system.html generation from existing components

## Learn More

- [Read the full newsletter](https://selfaligned.me/newsletter/the-living-design-system) — workflow comparison, paper napkin math on time savings, and the CULTURE section on medieval guild lodge books
- [Subscribe to Self Aligned](https://selfaligned.me) — weekly AI clarity for founders and builders
- [@therobertta](https://x.com/therobertta_) on X

## License

MIT — use it however you want.
