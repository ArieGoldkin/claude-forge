---
name: playground
description: "Build interactive HTML playgrounds as self-contained single-file explorers. Visual controls, live preview, and prompt copy. Templates for design, data, concept maps, document critique, diff review, code maps, strategy briefs (roadmaps, option matrices, mermaid diagrams), and decision boards (drag-to-prioritize). Use when: creating an interactive explorer, building a visual tool, prototyping with live controls, or presenting a roadmap/strategy doc. Triggers on: playground, explorer, interactive tool, visual builder, live preview, build a playground, HTML explorer, roadmap brief, strategy brief, user story player, decision board"
effort: low
paths:
  - "**/*.html"
  - "**/*playground*"
  - "**/*explorer*"
---

# Playground Builder

A playground is a self-contained HTML file with interactive controls on one side, a live preview on the other, and a prompt output at the bottom with a copy button. The user adjusts controls, explores visually, then copies the generated prompt back into Claude.

## How to use this skill

1. **Route to an archetype — decision, not vibe.** Count the operate-it signals (device mockup · playback/step controls · cause→effect flow · narrative story copy · drag-to-decide surface · copy-prompt bar). **≥2 true → an operate-it playground** governed by the Visual Standard (`${CLAUDE_SKILL_DIR}/references/visual-standard.md`, §0) — pick control panel, user-story player, or decision board. A roadmap/decision *document* → the strategy-brief genre. Fewer than 2 signals → a control-panel or data explorer. (Full routing: standard §0.)
2. **Load the matching template** from `${CLAUDE_SKILL_DIR}/templates/`:
   - `${CLAUDE_SKILL_DIR}/templates/design-playground.md` — Visual design decisions (components, layouts, spacing, color, typography)
   - `${CLAUDE_SKILL_DIR}/templates/data-explorer.md` — Data and query building (SQL, APIs, pipelines, regex)
   - `${CLAUDE_SKILL_DIR}/templates/concept-map.md` — Learning and exploration (concept maps, knowledge gaps, scope mapping)
   - `${CLAUDE_SKILL_DIR}/templates/document-critique.md` — Document review (suggestions with approve/reject/comment workflow)
   - `${CLAUDE_SKILL_DIR}/templates/diff-review.md` — Code review (git diffs, commits, PRs with line-by-line commenting)
   - `${CLAUDE_SKILL_DIR}/templates/code-map.md` — Codebase architecture (component relationships, data flow, layer diagrams)
   - `${CLAUDE_SKILL_DIR}/templates/strategy-brief.md` — Read-and-decide documents (roadmaps, build-vs-buy, option matrices, migration proposals) with sticky scroll-spy nav, KPI strip, before/after splits, sortable verdict matrix, and mermaid diagrams
   - `${CLAUDE_SKILL_DIR}/templates/decision-board.md` — Operate-it prioritization (drag items across an Impact×Effort matrix / ranked list / Now-Next-Later buckets with a live RICE score); accessible Pointer-Events drag-and-drop + keyboard + `aria-live`
3. **Follow the template** to build the playground. If the topic doesn't fit any template cleanly, use the one closest and adapt. For any operate-it playground (player, board, or a rich control panel), also follow the **Visual Standard** — it carries the token/glass/motion/a11y rules the templates assume.
4. **Self-audit, then open.** Run the standard's §8 self-audit before declaring done; then run `open <filename>.html` to launch it in the user's default browser.

## Core requirements (every playground)

- **Single HTML file.** Inline all CSS and JS. No external dependencies — with ONE exception: strategy briefs may load mermaid from CDN, but MUST include the offline fallback that renders the diagram source when the CDN is unreachable (see the template).
- **Live preview.** Updates instantly on every control change. No "Apply" button.
- **Prompt output.** Natural language, not a value dump. Only mentions non-default choices. Includes enough context to act on without seeing the playground. Updates live. (Strategy briefs are the exception — the brief itself is the deliverable; a prompt output is optional.)
- **Copy button.** Clipboard copy with brief "Copied!" feedback.
- **Sensible defaults + presets.** Looks good on first load. Include 3-5 named presets that snap all controls to a cohesive combination.
- **Dark theme, on the token scale.** System font for UI, monospace for code/values; minimal chrome. Use HSL `--pg-` tokens with one value per role (Visual Standard §1) — not eyeballed colors.
- **Accessible + reduced-motion.** Ship the `prefers-reduced-motion` gate verbatim (Visual Standard §4). Any drag-and-drop uses Pointer Events + keyboard + `aria-live`, never native HTML5 DnD (§5, and the `interaction-patterns` skill). Playgrounds that may render RTL use CSS logical properties (§6).
- **Charts defer to `/dataviz`.** Any quantitative data mark (bar, line, KPI tile) takes its colors from the bundled `/dataviz` validated palette — not the persona `--pg-accent` — per `references/chart-encoding.md` (probe-don't-require; simple/ASCII fallback if `/dataviz` is absent, so zero-dependency still holds).

## Three families

Pick the family first — it changes the layout, whether a prompt output exists, and the dependency rule above.

- **Control panel** (design, data, maps) — **adjust-and-copy**: controls on one side, live preview on the other.
- **Read-and-decide brief** (roadmaps, build-vs-buy, option matrices) — a narrative scrolled top-to-bottom where interactivity (sort, filter, scroll-spy) serves comprehension, not configuration. Uses `strategy-brief.md`; the brief itself is the deliverable (prompt output optional).
- **Operate-it playground** — the viewer *operates* something: a **decision board** (drag to prioritize with a live score) uses `templates/decision-board.md`; a **user-story player** (plays a flow over ≥2 steps) is built from the **Visual Standard** (`references/visual-standard.md`) §5 component specs. Both are governed by that standard.

## State management pattern

Keep a single state object. Every control writes to it, every render reads from it.

```javascript
const state = { /* all configurable values */ };

function updateAll() {
  renderPreview(); // update the visual
  updatePrompt();  // rebuild the prompt text
}
// Every control calls updateAll() on change
```

## Prompt output pattern

```javascript
function updatePrompt() {
  const parts = [];

  // Only mention non-default values
  if (state.borderRadius !== DEFAULTS.borderRadius) {
    parts.push(`border-radius of ${state.borderRadius}px`);
  }

  // Use qualitative language alongside numbers
  if (state.shadowBlur > 16) parts.push('a pronounced shadow');
  else if (state.shadowBlur > 0) parts.push('a subtle shadow');

  prompt.textContent = `Update the card to use ${parts.join(', ')}.`;
}
```

## Common mistakes to avoid

- Prompt output is just a value dump → write it as a natural instruction
- Too many controls at once → group by concern, hide advanced in a collapsible section
- Preview doesn't update instantly → every control change must trigger immediate re-render
- No defaults or presets → starts empty or broken on load
- External dependencies → if CDN is down, playground is dead
- Prompt lacks context → include enough that it's actionable without the playground
- "Generic AI" look (glow-halo cards, `#000` bg, animation everywhere, inconsistent spacing) → run the Visual Standard §7 falsifiable checklist + §8 self-audit before declaring done

## Related Skills

Three ftk skills answer "show me this" and the boundary is by **deliverable**, not by topic:

- **`playground`** (this) — a persisted, interactive HTML file the user opens and manipulates. Reach for it when the artifact outlives the conversation.
- **`quickviz`** — a diagram rendered inline in the chat reply, immediately, writing no file. Reach for it when the answer *is* the picture. If a request needs no interactivity and no persistence, it belongs there, not here.
- **`ascii-visualizer`** — a diagram written into a document. Bordered boxes use ASCII; file trees use Unicode.

---

Credit: changed from [Anthropic's playground plugin](https://github.com/anthropics/claude-plugins-official) (Apache-2.0), and adapted from [OrchestKit](https://github.com/yonatangross/orchestkit) (MIT). Details: `THIRD_PARTY_NOTICES.md` in the plugin folder.
