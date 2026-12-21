# show-me
Visual counterpart to grill-me: an agent skill that locks in app, website, and branding direction via pop-up visual rounds, lightbox expand, and live tweak loops.  Suggested topics: agent-skill, ai-agents, design-tools, ui-ux, prototyping, open-source
# show-me

[https://img.shields.io/badge/License-MIT-blue.svg]

**grill-me, but with visuals instead of just text.**

`show-me` is a standalone, agent-agnostic skill for exploring visual direction across apps, websites, and branding. Instead of asking you to describe aesthetics in prose, your agent walks you through three fast visual rounds, lets you expand and tweak concepts in place, and hands off a focused prototype plus an exact Design Spec you can paste straight into any codebase.

## How It Works

1. **Round 1: Vibe & Direction**
   Compare 4 distinct visual directions side by side (palette, typography pairing, density, and mood).

2. **Round 2: Layout & Structure**
   Apply your chosen vibe to 3 to 4 layout architectures (navigation, grid rhythm, and focal hierarchy).

3. **Round 3: Motion & Feel**
   Preview 3 to 4 live-animated motion studies showing entry choreography, control feedback, and pacing.

4. **Prototype + Spec Handoff**
   Walk away with a focused 1 to 3 screen clickable prototype and a copyable Design Spec containing exact tokens and a **Rejected Directions** list so future prompts stay on track.

### Interactive Overlay UX

- **Expand Lightbox**: Click any card to inspect full-size with arrow keys, `Escape`, **Back to grid**, and **Select**.
- **Inline Tweak Bar**: Adjust the current round in place with one-click preset chips (**Darker**, **Simpler**, **Bolder**, **More playful**) or custom notes.
- **Select to Advance**: Lock a winner to move to the next round while automatically logging rejected options.
- **Brand-Only Mode**: Skip app layouts and output a single-page visual brand board when you only need identity direction.
- **Graceful Fallback**: Works in text-only or image-only environments using numbered options and `Tweak:` / `Select:` replies.

## Installation

`show-me` is a single self-contained `SKILL.md` file with zero external dependencies or vendor lock-in.

Clone the repository or pull `SKILL.md` directly:

```bash
git clone [https://github.com/Soondo1/show-me.git](https://github.com/Soondo1/show-me.git)
