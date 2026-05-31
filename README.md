# The Design Harness — AI-Native Design System Starter Kit

**Your harness has a blind spot.**

The harness engineering conversation is about CLAUDE.md files, skills, MCP tools, context management. All of it focuses on making the agent smarter about code, architecture, and workflows.

Nobody talks about the design layer.

Every team with a CLAUDE.md and no `design_system.html` has an agent that writes correct code that looks wrong. Then a human spends 30 minutes fixing colors and spacing the agent would have gotten right with the right context.

A **design harness** is three files that complete your harness. The agent that already knows how to build your features now also knows how to make them look like your product.

Based on the `design_system.html` pattern from [Thariq Shihipar](https://www.chatprd.ai/how-i-ai/claude-code-anthropic-thariq-shihipar-on-replacing-markdown-with-html) (Engineering Lead, Claude Code at Anthropic).

## What's Included

```
├── design_system.html      # Visual context — colors, typography, spacing, components
├── DESIGN.md               # Rules — dos, don'ts, constraints the AI can't see
├── CLAUDE_MD_SNIPPET.md    # Wiring — paste into your CLAUDE.md
├── LICENSE                 # MIT
└── README.md
```

| File | What it gives the AI |
|------|---------------------|
| `design_system.html` | Visual patterns: color palette, type scale, component examples. The AI reads this to match your brand. |
| `DESIGN.md` | Constraints: spacing grid, icon library, things to avoid. Rules the AI follows. |
| `CLAUDE_MD_SNIPPET.md` | Wiring: tells Claude Code / Cursor / Codex where to find the design system files. |

## Quick Start (15 minutes)

### Step 1: Copy to your repo

```bash
git clone https://github.com/Epistemic-Me/ai-native-design-system-starter-kit.git

cp ai-native-design-system-starter-kit/design_system.html /path/to/your/repo/
cp ai-native-design-system-starter-kit/DESIGN.md /path/to/your/repo/
```

### Step 2: Customize for your brand

Open `design_system.html` and replace the CSS variables:

```css
:root {
  --primary: #5B785E;       /* ← Your accent color */
  --surface: #FAF8F3;       /* ← Your background */
  --text-primary: #2B2B2B;  /* ← Your text color */
  --font-sans: 'Inter', system-ui, sans-serif;  /* ← Your font */
}
```

Update `DESIGN.md` with your specific rules, icon library, and constraints.

**Or let Claude do it:**

```
Analyze the existing frontend codebase — CSS variables, component patterns,
color usage, typography, spacing. Update design_system.html and DESIGN.md
to match what you find in the code.
```

### Step 3: Wire up CLAUDE.md

Copy the section from `CLAUDE_MD_SNIPPET.md` into your project's `CLAUDE.md`.

### Step 4: Commit

```bash
git add design_system.html DESIGN.md CLAUDE.md
git commit -m "feat: add design harness"
```

Your design harness is complete. Every future AI coding session has visual context.

## Why this compounds

Every developer who adds a component also updates `design_system.html`. The next developer (or the next AI session) gets that component as context. The system gets more accurate with every PR instead of drifting.

Ryan Lopopolo at OpenAI calls this "encoding leverage." Your design_system.html is leverage encoded into the repo.

## Why HTML instead of Markdown?

With 1M+ token context windows, HTML's 2-4x token cost is irrelevant. The cognitive return is higher. An HTML design system shows the AI what components look like, not just what they are named. Color swatches are rendered, not described.

Markdown tells the AI "use `#5B785E` for primary." HTML shows it.

## Preview

Open `design_system.html` in your browser:

- Color palette with swatches (brand, surfaces, text, semantic)
- Typography scale with specimens (H1-H4, body, small, code)
- Spacing system visualization (8px grid)
- Component demos (buttons, inputs, cards, badges)
- Empty "Custom Components" section for your team to fill

## The time difference

What used to take 2.5 days of calendar time (build, async designer review, fix, re-review) now takes 5 minutes of effort. The async review cycles disappear when the AI gets it right the first time.

## Contributing

PRs welcome. Ideas:
- Framework-specific variants (`design_system_tailwind.html`, `design_system_shadcn.html`)
- Dark mode template
- Figma-to-HTML extraction script
- Automated generation from existing components

## Learn More

- [Read the full newsletter](https://selfaligned.me/newsletter/the-living-design-system) — the design harness concept, workflow comparison, and why medieval guild lodge books are relevant
- [Subscribe to Self Aligned](https://selfaligned.me) — weekly AI clarity for founders and builders
- [@therobertta](https://x.com/therobertta_) on X

## License

MIT
