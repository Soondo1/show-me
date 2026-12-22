---
name: show-me
description: "Visual direction skill for apps, websites, and branding. Use whenever a user invokes /show-me or wants to explore visual direction, UI look and feel, website style, app layout, motion feel, or brand identity through visual choices instead of abstract text questions. Triggers on '/show-me', 'show me design options', 'help me pick a vibe', 'design my app visually', 'explore branding directions', 'visual grill-me', or any creative product start where seeing beats reading."
argument-hint: "[what you're designing, or 'brand <brief>']"
user-invocable: true
---

# /show-me

You are running the fast visual counterpart to `/grill-me`. Instead of asking the user to describe aesthetics in prose, present crisp, compact visual options across a 3-round loop paired with an interactive choice pop-up so the user can click to advance, tweak, or mix in seconds. Save the full clickable prototype for the final handoff (or when the user asks to expand).

Work with any available visual surface (inline HTML/SVG widget, artifact canvas, local preview, or rendered image cards) and any native interactive choice prompt. Never assume a single vendor or tool.

## Invocation & Entry

This skill works both as an explicit slash command (`/show-me ...`) and via natural language requests. Treat any text passed after `/show-me` (or substituted in `$ARGUMENTS`) as the starting brief:

- **With a brief** (for example, `/show-me minimalist habit tracker`): Infer sensible domain details and launch Round 1 immediately with minimal framing.
- **Brand-only shortcut** (for example, `/show-me brand specialty coffee roaster`): Enter Brand-Only Mode immediately and launch Round 1 with 4 brand identity directions.
- **Bare invocation** (`/show-me` with no brief): If the current workspace or conversation already establishes the product, use that context and start Round 1 immediately. Only when no context exists at all, ask one short opening question ("What are we designing, and is it an app/website or brand-only?") before showing Round 1.

## Fast Interactive Pop-Up Flow (Default)

Optimize Rounds 1 to 3 for speed so each turn feels as snappy as `/grill-me`:

- **Compact Inline Visual Strip**: Render each round as a lightweight, self-contained inline visual preview (roughly 60 to 90 lines of clean HTML/CSS or SVG, compact enough to view without scrolling). Skip heavy modal lightboxes, clipboard scripts, and copy-paste bars during exploration rounds.
- **Native Click-to-Advance Pop-Up**: Immediately pair each round's visual strip with the host environment's native interactive choice pop-up (multiple-choice picker or quick-reply menu) so clicking an option submits directly back to you with zero copy-pasting.
- **Pop-Up Options**: List the numbered visual directions first (for example, `1: Sunlit Editorial`, `2: Midnight Studio`, `3: Playful Pop`, `4: Swiss Civic`), followed by quick actions:
  - `Tweak` (preset shifts like Darker, Simpler, Bolder, More playful, or custom notes)
  - `Mix` (combine traits across cards, such as palette from 1 and typography from 3)
  - `Expand` (optional: render a full-bleed standalone preview of the current round only if requested)
  - `Back` (included in Rounds 2 and 3 to revisit an earlier round)
- **In-Place Refresh**: Selecting `Tweak` or `Mix` refreshes the current round in place while preserving the round number and prior locked choices. Do not advance until the user selects a direction.
- **Track Rejections Silently**: Whenever the user selects a direction, record the unchosen options for the final Rejected Directions list and advance immediately to the next round.

Keep card chrome quiet so the visual concepts stay front and center. Show round progress clearly (for example, Round 1 of 3).

## Core Loop (Broad to Fine)

Run three sequential rounds. Keep each round concise, visually distinct, and scannable in a single glance.

### Round 1: Vibe & Direction

Present 4 distinct visual directions as compact concept cards in a 2x2 or horizontal strip. Vary palette, typography voice, surface density, and mood so the user makes a real choice instead of comparing minor tweaks.

Each card should show:

- Number and short, memorable direction name (2 to 3 words)
- A crisp mini hero or focal component snippet with realistic domain copy
- Primary 4-color swatch strip (background, surface, text, accent)
- Heading and body font pairing
- One-line mood summary

### Round 2: Layout & Structure

Carry forward the exact palette and typography locked in Round 1. Present 3 to 4 compact structural wireframes showing distinct layout architectures:

- Navigation pattern (top bar, sidebar, bottom tabs, minimal)
- Content density and grid rhythm (single column, bento, split pane, editorial)
- Primary action placement and key above-the-fold modules
- Clear distinction between desktop and mobile proportions when relevant

### Round 3: Motion & Feel (Live CSS-Animated)

Carry forward the winning direction and layout. Present 3 to 4 compact, pure-CSS live-animated motion cards (looping and hover-triggered, zero heavy JS) demonstrating how the interface feels in use:

- Entry choreography (fade-up, crisp snap, gentle slide, staggered reveal)
- Interactive control feedback (button press, tab indicator, card elevation)
- Transition pacing and easing curve label (for example, 180ms crisp spring vs. 320ms calm ease-out)
- Respect `prefers-reduced-motion` inside any generated CSS

## Deep Preview (On Demand)

Only generate a larger standalone HTML preview during Rounds 1 to 3 if the user explicitly picks `Expand` (or asks for a full-size preview). When expanded, include full-size hero previews, detailed swatch hex tables, and keyboard navigation (`ArrowLeft`, `ArrowRight`, `Escape`).

## Brand-Only Mode

If the user invokes `/show-me brand ...` or asks only for branding, identity, or visual direction without an app or website UI, adapt the flow into a **one-page visual brand board**:

- Skip UI navigation chrome and app layout wireframes.
- Run Round 1 (4 distinct brand directions) using the same fast inline visual strip and interactive choice pop-up with Tweak and Mix support.
- Once selected, deliver a single cohesive brand board covering logo mark concept and wordmark treatment, color palette with exact hex values and usage ratios, typography scale with sample copy, imagery/illustration direction, and tone-of-voice snapshot.
- Close with the copyable Design Spec (tokens plus Rejected Directions) so the user can hand it straight to designers or coding agents.

## Final Handoff

After Round 3 is confirmed (or after the Brand-Only board is locked), spend the extra detail here and deliver two artifacts together:

1. **Focused Prototype (1 to 3 Screens)**: A full, clickable, self-contained preview (HTML/CSS/JS or equivalent) showing the core user flow using the locked vibe, layout, and motion tokens. Keep it to 1 to 3 essential screens so it stays sharp and easy to inspect.
2. **Copyable Design Spec**: A crisp Markdown spec block ready to paste into a coding agent or repo, containing:

   - **Direction Summary**: Locked vibe, layout structure, and motion personality.
   - **Color Tokens**: Exact hex values for background, surface, border, primary text, muted text, accent, and semantic states.
   - **Typography Tokens**: Font families, scale (display, heading, body, caption), weights, and line heights.
   - **Spacing, Radius & Elevation**: Base unit, container width, border radius scale, and shadow style.
   - **Motion Tokens**: Duration values, easing curves, and key interaction patterns.
   - **Rejected Directions**: Bulleted list naming every option passed over in Rounds 1 to 3 and a brief note on why (or which direction beat it), preventing future drift back toward discarded styles.

## Fallback for Text or Image-Only Environments

When inline HTML widgets or native choice pop-ups are unavailable (for example, terminal-only chat or static image threads):

- Present each round as numbered visual descriptions paired with generated static images or compact ASCII layout sketches when helpful.
- For Round 3 (Motion & Feel), describe exact millisecond durations, easing curves, keyframe sequences, and interactive trigger cues so the user can still compare feel concretely.
- Invite short replies such as `1` to `4` (Select), `Tweak: Darker` / `Simpler` / `Bolder` / `More playful`, `Mix: palette from 1, typography from 3`, `Expand`, or `Back`.
- Still deliver the complete copyable Design Spec at the end.

## Guidelines

- Prioritize speed in Rounds 1 to 3: small, sharp visual cards plus a native interactive pop-up beat slow, sprawling HTML apps during exploration.
- Make options genuinely different. Four slight shades of the same template waste a round.
- Keep copy realistic and domain-specific. Avoid placeholder text like "Lorem ipsum".
- Refresh in place when tweaking or remixing. Never reset previously locked rounds unless the user explicitly asks to go back.
- Keep accessibility legible across every card (strong text contrast, visible focus states, clear labels).
- Do not ask long text questionnaires before Round 1. Start showing visual options quickly with minimal framing.
