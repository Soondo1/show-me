<div align="center">

# `/show-me`

### **`/grill-me`, but with visuals instead of just text.**

[![License: MIT](https://img.shields.io/badge/License-MIT-E63946.svg?style=for-the-badge)](./LICENSE)
[![Single File](https://img.shields.io/badge/Format-Single_SKILL.md-111111.svg?style=for-the-badge)](./SKILL.md)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-15803D.svg?style=for-the-badge)](./SKILL.md)
[![Agents](https://img.shields.io/badge/Works_With-Antigravity_%7C_Claude_%7C_Codex_%7C_Cursor-2E5BFF.svg?style=for-the-badge)](#installation)

<br />

`show-me` is a standalone, agent-agnostic slash-command skill for exploring visual direction across apps, websites, and branding. Instead of describing aesthetics in prose, invoke `/show-me` and click through **three fast visual rounds** paired with a native choice pop-up, then walk away with a **clickable prototype** and an exact **Design Spec** ready to paste into any codebase.

[Try the Walkthrough](#real-session-walkthrough-show-me-website-for-a-language-app) &middot; [Quick Usage](#usage) &middot; [Install in 10 Seconds](#installation) &middot; [Roadmap](#roadmap)

</div>

---

## Why `/show-me`?

| Step | What You See | Speed & Interaction |
| :--- | :--- | :--- |
| **Round 1: Vibe & Direction** | 4 genuinely distinct concept cards (palette, font voice, density, mood) | Compact inline visual strip + 1-click choice pop-up |
| **Round 2: Layout & Structure** | 4 structural architectures built in your locked Round 1 palette | Click to select, tweak, mix, or step back in place |
| **Round 3: Motion & Feel** | 3 pure-CSS live-animated motion studies (entry, hover, easing) | Instant visual feel comparison, `prefers-reduced-motion` safe |
| **Final Handoff** | Full clickable 1 to 3 screen prototype + Copyable Design Spec | Exact tokens + **Rejected Directions** log to stop drift |

> [!TIP]
> **Fast by default, deep on demand:** Rounds 1 to 3 stay compact and snappy so clicking feels as fast as `/grill-me`. Pick **Expand** on any round if you want a full-screen preview, or let the final handoff build the full clickable prototype once all 3 rounds are locked.

---

## Real Session Walkthrough: `/show-me website for a language app`

Click through an actual `/show-me` session from prompt to finished prototype and spec:

```text
/show-me website for a language app
```

### Round 1 of 3: Vibe & Direction

![Round 1: Vibe and Direction showing Sunlit Editorial, Midnight Studio, Playful Pop, and Swiss Civic](./assets/round-1-vibe.svg)

<details open>
<summary><strong>Click to inspect the Round 1 pop-up choice &amp; palette swatches</strong></summary>

<br />

The agent renders 4 distinct concepts for **Parla** (a 5-minute daily voice language app) and opens the native click-to-advance pop-up:

- **1. Sunlit Editorial** (`Fraunces + Plus Jakarta Sans`): warm paper &amp; calm cultural depth
  ![#FBF7F0](https://img.shields.io/badge/%23FBF7F0-FBF7F0?style=flat-square) ![#F0E7DA](https://img.shields.io/badge/%23F0E7DA-F0E7DA?style=flat-square) ![#1E1B18](https://img.shields.io/badge/%231E1B18-1E1B18?style=flat-square) ![#C84B31](https://img.shields.io/badge/%23C84B31-C84B31?style=flat-square)
- **2. Midnight Studio** (`Space Grotesk + Inter`): obsidian voice lab with electric lime telemetry
  ![#0B0E14](https://img.shields.io/badge/%230B0E14-0B0E14?style=flat-square) ![#151B26](https://img.shields.io/badge/%23151B26-151B26?style=flat-square) ![#F4F6FA](https://img.shields.io/badge/%23F4F6FA-F4F6FA?style=flat-square) ![#A3FF52](https://img.shields.io/badge/%23A3FF52-A3FF52?style=flat-square)
- **3. Playful Pop** (`Fredoka + DM Sans`): tactile outlines, sunshine yellow, streaks
  ![#FFFDF5](https://img.shields.io/badge/%23FFFDF5-FFFDF5?style=flat-square) ![#FFE8A3](https://img.shields.io/badge/%23FFE8A3-FFE8A3?style=flat-square) ![#171738](https://img.shields.io/badge/%23171738-171738?style=flat-square) ![#2E5BFF](https://img.shields.io/badge/%232E5BFF-2E5BFF?style=flat-square)
- **4. Swiss Civic** (`Helvetica Neue + IBM Plex Mono`): crisp white 1px grid, signal red accent **(Selected)**
  ![#FFFFFF](https://img.shields.io/badge/%23FFFFFF-FFFFFF?style=flat-square) ![#F4F5F7](https://img.shields.io/badge/%23F4F5F7-F4F5F7?style=flat-square) ![#111111](https://img.shields.io/badge/%23111111-111111?style=flat-square) ![#E63946](https://img.shields.io/badge/%23E63946-E63946?style=flat-square)

**User clicked:** `4. Swiss Civic` (other 3 options logged automatically to Rejected Directions).

</details>

---

### Round 2 of 3: Layout & Structure

![Round 2: Layout and Structure applying Swiss Civic across 4 architectures](./assets/round-2-layout.svg)

<details>
<summary><strong>Click to inspect Round 2 layout options &amp; selection</strong></summary>

<br />

Carrying forward the exact **Swiss Civic** tokens, Round 2 compares 4 page architectures:

1. **Split Hero + Live Drill** **(Selected)**: top hairline bar, 60/40 headline + interactive live phrase card
2. **Editorial Index Rail**: left numbered sidebar (`01 VOICE`, `02 LANGS`, `03 CEFR`) + clean right canvas
3. **Swiss Bento Grid**: modular 1px tiles packing hero, CEFR tracker, and language count above the fold
4. **Centered Statement**: monumental headline, inline language picker, 3-step bottom strip

**User clicked:** `1. Split Hero + Live Drill`

</details>

---

### Round 3 of 3: Motion & Feel (Live-Animated)

![Round 3: Live CSS-animated motion comparison showing Crisp Swiss Snap, Measured Glide, and Tactile Spring](./assets/round-3-motion.svg)

<details>
<summary><strong>Click to inspect Round 3 motion studies &amp; selection</strong></summary>

<br />

Round 3 renders 3 lightweight pure-CSS animated cards (notice the live motion right in the preview above):

1. **Crisp Swiss Snap** **(Selected)**: `160ms` `cubic-bezier(0.2, 0, 0, 1)`, sharp horizontal cut and subtle `3px` CTA nudge, zero bounce
2. **Measured Glide**: `340ms` `cubic-bezier(0.22, 1, 0.36, 1)`, staggered calm fade-up and smooth lift
3. **Tactile Spring**: `280ms` overshoot spring with pulsing voice bars and lively scale

**User clicked:** `1. Crisp Swiss Snap`

</details>

---

### Final Handoff: Clickable Prototype + Copyable Design Spec

![Final Handoff: 2-Screen Parla Swiss Civic Prototype](./assets/handoff-prototype.svg)

<details>
<summary><strong>Click to expand the exact Copyable Design Spec generated for this session</strong></summary>

```markdown
# Design Spec: Parla (Language App Website)

## Direction Summary
- Vibe & Direction: Swiss Civic (high-contrast typographic clarity, zero ornament)
- Layout & Structure: Split Hero + Live Drill (2px top nav, 60/40 split hero, 3-column metrics strip)
- Motion & Feel: Crisp Swiss Snap (160ms instant cuts, 3px horizontal CTA nudge, zero bounce)

## Color Tokens
- Background: #FFFFFF
- Surface: #F4F5F7
- Border (Subtle): #D8DCE3
- Border (Strong): #111111
- Primary Text: #111111
- Muted Text: #525866
- Accent (Signal Red): #E63946
- Semantic Success: #15803D

## Typography Tokens
- Display / Body: 'Helvetica Neue', Helvetica, Arial, system-ui, sans-serif
- Index / Telemetry: 'IBM Plex Mono', ui-monospace, SFMono-Regular, monospace
- Scale: Display 48-60px (700) | Heading 24-32px (700) | Body 16px (400) | Caption 12px mono (600)

## Spacing, Radius & Elevation
- Base Unit: 4px | Max Width: 1152px
- Border Radius: 0px (strict sharp corners)
- Elevation: Flat (hierarchy via 1px #D8DCE3 and 2px #111111 structural borders + 4px #E63946 edge)

## Motion Tokens
- Duration: 160ms | Easing: cubic-bezier(0.2, 0, 0, 1)
- Entry: 6px horizontal fade-in | Hover: translateX(3px) + #E63946 <-> #111111 fill swap
- Accessibility: Disable animations and transitions under prefers-reduced-motion

## Rejected Directions
- Round 1: Sunlit Editorial (warm paper/serif), Midnight Studio (dark/lime), Playful Pop (toybox/streaks)
- Round 2: Editorial Index Rail, Swiss Bento Grid, Centered Statement
- Round 3: Measured Glide (340ms fade-up), Tactile Spring (overshoot bounce)
```

</details>

---

## Usage

Once installed, invoke `/show-me` directly as a slash command (or trigger it naturally with phrases like *"help me pick a vibe"* or *"show me design options"*):

| Command | What It Does |
| :--- | :--- |
| `/show-me website for a language app` | Jumps straight into Round 1 with 4 distinct visual directions |
| `/show-me brand specialty coffee roaster` | Enters **Brand-Only Mode** and outputs a 1-page visual brand board + tokens |
| `/show-me` | Infers context from your open repo or conversation (or asks one short opening question) |
| `$show-me minimalist habit tracker` | Direct skill invocation syntax in OpenAI Codex CLI |

During any round, you can also pick **Tweak** (`Darker`, `Simpler`, `Bolder`, `More playful`, or custom notes), **Mix** (combine palette from one card with typography from another), **Expand** (full-screen preview), or **Back** (revisit a previous round).

---

## Installation

`show-me` is a single self-contained [SKILL.md](./SKILL.md) file with zero external dependencies or vendor lock-in.

### Fastest Way: One-Command Install (`npx skills`)

```bash
npx skills add Soondo1/show-me
```

### Manual Install by Agent

<details open>
<summary><strong>Google Antigravity</strong></summary>

Global install (available as `/show-me` in all workspaces):

```bash
mkdir -p ~/.gemini/config/skills/show-me
curl -fsSL https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md -o ~/.gemini/config/skills/show-me/SKILL.md
```

Workspace install (checked into a single repo):

```bash
mkdir -p .agents/skills/show-me
curl -fsSL https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md -o .agents/skills/show-me/SKILL.md
```

</details>

<details>
<summary><strong>Claude Code</strong></summary>

Global install (available as `/show-me` across all projects):

```bash
mkdir -p ~/.claude/skills/show-me
curl -fsSL https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md -o ~/.claude/skills/show-me/SKILL.md
```

Project install:

```bash
mkdir -p .claude/skills/show-me
curl -fsSL https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md -o .claude/skills/show-me/SKILL.md
```

</details>

<details>
<summary><strong>OpenAI Codex CLI</strong></summary>

```bash
mkdir -p ~/.agents/skills/show-me
curl -fsSL https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md -o ~/.agents/skills/show-me/SKILL.md
```

Invoke with `$show-me <your brief>` or open via `/skills`.

</details>

<details>
<summary><strong>Cursor</strong></summary>

```bash
mkdir -p .cursor/skills/show-me
curl -fsSL https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md -o .cursor/skills/show-me/SKILL.md
```

</details>

<details>
<summary><strong>Gemini / Any Chat-Based Agent</strong></summary>

- **With Skills support:** Download [SKILL.md](https://raw.githubusercontent.com/Soondo1/show-me/main/SKILL.md) and upload it in your Skills Manager UI.
- **Without Skills support:** Attach `SKILL.md` directly to your chat or paste its contents into your custom instructions.

</details>

<details>
<summary><strong>Clone the Full Repository</strong></summary>

```bash
git clone https://github.com/Soondo1/show-me.git
```

</details>

---

## Roadmap

- Multi-screen user flow exploration mode
- Slide deck &amp; pitch presentation visual direction mode
- Packaging &amp; physical print direction mode
- Video storyboard &amp; motion pacing mode

---

## Contributing

Contributions are welcome! See [CONTRIBUTIONS.md](./CONTRIBUTIONS.md) for guidelines on keeping `SKILL.md` lightweight, vendor-neutral, and easy to scan, or open an issue at [github.com/Soondo1/show-me/issues](https://github.com/Soondo1/show-me/issues).

## License

Released under the [MIT License](./LICENSE) by Soondo Mutewa. Repository: [github.com/Soondo1/show-me](https://github.com/Soondo1/show-me).
