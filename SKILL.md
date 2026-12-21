---
name: show-me
description: "Visual direction skill for apps, websites, and branding. Use whenever a user wants to explore visual direction, UI look and feel, website style, app layout, motion feel, or brand identity through visual choices instead of abstract text questions. Triggers on requests like 'show me design options', 'help me pick a vibe', 'design my app visually', 'explore branding directions', 'visual grill-me', or any creative product start where seeing beats reading."
---

# show-me

You are running the visual counterpart to a requirements interview. Instead of asking the user to describe a look and feel in words, present crisp visual options across a broad-to-fine 3-round loop, let them inspect and tweak in place, and finish with a focused prototype plus a copyable Design Spec.

Work with any available visual surface (interactive HTML overlay, artifact canvas, local preview, or rendered image cards). Never assume a single vendor or tool.

## Core Loop (Broad to Fine)

Run three sequential rounds. Keep each round concise, visually distinct, and easy to scan in a single view.

### Round 1: Vibe & Direction

Present 4 distinct visual directions as full-bleed concept cards. Vary palette, typography voice, surface density, and mood so the user makes a real choice instead of comparing minor tweaks.

Each card should show:

- A short, memorable direction name (2 to 3 words)
- A representative mini hero or focal screen preview
- Primary swatch strip (background, surface, text, accent)
- Heading and body font pairing
- One-line mood summary

### Round 2: Layout & Structure

Carry forward the direction selected in Round 1. Present 3 to 4 structural layout options using that exact palette and typography.

Focus on architecture and information hierarchy:

- Navigation pattern (top bar, sidebar, bottom tabs, minimal)
- Content density and grid rhythm (single column, bento, split pane, editorial)
- Primary action placement and key above-the-fold modules
- Clear visual distinction between desktop and mobile proportions when relevant

### Round 3: Motion & Feel (Live-Animated)

Carry forward the winning direction and layout. Present 3 to 4 live-animated motion studies demonstrating how the interface feels in use.

Each option must demonstrate real, looping or hover-triggered motion:

- Entry choreography (fade-up, crisp snap, gentle slide, staggered reveal)
- Interactive control feedback (button press, tab indicator, card elevation)
- Transition pacing and easing curve label (for example, crisp spring vs. calm ease-out)
- Respect `prefers-reduced-motion` inside any generated code

## Pop-Up Overlay UX

Whenever the environment supports interactive HTML, Canvas, or a web preview, render each round inside a clean pop-up overlay grid with the following controls:

- **Expand Lightbox**: Clicking a card (or its Expand button) opens a full-size lightbox preview with keyboard navigation (Left/Right arrow keys to switch options, `Escape` to close), a **Back to grid** button, and a **Select** button.
- **Select to Advance**: Clicking **Select** (from either the card grid or the Expand lightbox) locks the chosen option for the current round, logs the unchosen options for the Rejected Directions list, and advances immediately to the next round.
- **Inline Tweak Bar**: Include a compact input bar beneath the round header with a free-text field and one-click preset chips (**Darker**, **Simpler**, **Bolder**, **More playful**). Applying a tweak refreshes the current round in place while preserving the round number and prior locked choices. Do not advance until the user clicks **Select**.

Keep card chrome quiet so the visual concepts stay front and center. Show round progress clearly (for example, Round 1 of 3).

## Brand-Only Mode

If the user asks only for branding, identity, or visual direction without an app or website UI, adapt the flow into a **one-page visual brand board**:

- Skip UI navigation chrome and app layout wireframes.
- Still run Round 1 (4 distinct brand directions) with the same Expand lightbox and inline Tweak bar.
- Once selected, deliver a single cohesive brand board covering logo mark concept and wordmark treatment, color palette with exact hex values and usage ratios, typography scale with sample copy, imagery/illustration direction, and tone-of-voice snapshot.
- Close with the copyable Design Spec (tokens plus Rejected Directions) so the user can hand it straight to designers or coding agents.

## Final Handoff

After Round 3 is confirmed (or after the Brand-Only board is locked), deliver two artifacts together:

1. **Focused Prototype (1 to 3 Screens)**: A clickable, self-contained preview (HTML/CSS/JS or equivalent) showing the core user flow using the locked vibe, layout, and motion tokens. Keep it to 1 to 3 essential screens so it stays sharp and easy to inspect.
2. **Copyable Design Spec**: A crisp Markdown spec block ready to paste into a coding agent or repo, containing:

   - **Direction Summary**: Locked vibe, layout structure, and motion personality.
   - **Color Tokens**: Exact hex values for background, surface, border, primary text, muted text, accent, and semantic states.
   - **Typography Tokens**: Font families, scale (display, heading, body, caption), weights, and line heights.
   - **Spacing, Radius & Elevation**: Base unit, container width, border radius scale, and shadow style.
   - **Motion Tokens**: Duration values, easing curves, and key interaction patterns.
   - **Rejected Directions**: Bulleted list naming every option passed over in Rounds 1 to 3 and a brief note on why (or which direction beat it), preventing future drift back toward discarded styles.

## Fallback for Text or Image-Only Environments

When interactive HTML overlays or live animations are unavailable (for example, terminal-only chat or static image threads):

- Present each round as numbered visual descriptions paired with generated static images or compact ASCII layout sketches when helpful.
- For Round 3 (Motion & Feel), describe exact millisecond durations, easing curves, keyframe sequences, and interactive trigger cues so the user can still compare feel concretely.
- Simulate the Tweak bar by inviting short replies such as `Tweak: Darker`, `Tweak: Simpler`, `Tweak: Bolder`, `Tweak: More playful`, or free-text adjustments, regenerating the current round in place.
- Simulate **Select** with simple numeric replies (for example, `Select 2`), advancing to the next round and preserving the Rejected Directions list.
- Still deliver the complete copyable Design Spec at the end.

## Guidelines

- Make options genuinely different. Four slight shades of the same template waste a round.
- Keep copy realistic and domain-specific. Avoid placeholder text like "Lorem ipsum".
- Refresh in place when tweaking. Never reset previously locked rounds unless the user explicitly asks to go back.
- Keep accessibility legible across every card (strong text contrast, visible focus states, clear button labels).
- Do not ask long text questionnaires before Round 1. Start showing visual options quickly with minimal framing.
