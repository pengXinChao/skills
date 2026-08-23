---
name: diagram-design-overrides
description: Use when drawing a swimlane, 泳道图, IT-review call-chain diagram, adapter/starter/channel process, or whenever diagram-design would load type-swimlane.md. User overlay that survives diagram-design package updates.
user-invocable: false
---

# Diagram Design — user swimlane overlay

This skill is the durable hook. The `diagram-design` GitHub package may be replaced on upgrade. **This local skill is not that package.** CC Switch syncs it to Claude / Codex / Grok / OpenCode the same way as other `local:*` skills.

## Mandatory

When the task is a swimlane / 泳道 / cross-functional **call chain** (who owns each step, in code execution order):

1. **Read** `~/.diagram-design/overrides/type-swimlane.md` and follow it as the type reference.
2. **Do not** follow shipped `references/type-swimlane.md` if it disagrees (horizontal actor rows, “Publishing an article”, time left→right).
3. Copy examples from `~/.diagram-design/examples/example-swimlane.html` (and `-dark` / `-full`), not from the skill `assets/` if those have reverted.
4. Format the process guide below the diagram as a single ordered list in node order. In every outer step:
   - Put the step title or first sentence in `<strong>` on its own line.
   - Put implementation details in a following `<ul>`, with one distinct implementation point per `<li>`.
   - Keep each detail concise and action-first: state what the step does, and omit prose about what it does not do, bypasses, or does not support.
   - End prose sentences with the ASCII period `.` instead of the Chinese full stop `。`.

Use this structure:

```html
<div class="guide flow-guide">
  <ol>
    <li>
      <strong>Resolve the warehouse mapping.</strong>
      <ul>
        <li>Use the batch cache key <code>tenantCode + shopCode + warehouseCode</code>.</li>
        <li>Cache successful mappings and explicit misses.</li>
      </ul>
    </li>
  </ol>
</div>
```

Add scoped CSS so the rule does not change unrelated lists:

```css
.flow-guide li > strong { display: block; color: var(--color-ink); margin-bottom: 0.25rem; }
.flow-guide li > ul { margin: 0; padding-left: 1.15rem; }
.flow-guide li > ul > li { margin-bottom: 0.2rem; }
.flow-guide li > ul > li:last-child { margin-bottom: 0; }
```

If the overlay file is missing, stop and tell the user. Do not silently use the shipped horizontal grammar.

## Still use the installed diagram-design skill for

Everything else: tokens, connectors (SKILL.md §6), other visual types, style-guide / profiles resolution.

## vs process type

Shipped `type-process.md` is a horizontal step×lane matrix with I/O chips. Execution-order adapter/channel traces stay on this overlay swimlane.

## After a package update

The install’s SKILL.md may lose the overlay pointer. This skill still applies. Optionally re-run `~/.diagram-design/overrides/apply-to-install.sh` to put the pointer back into the live SKILL.md.
