# Design System: klob Standard Design

Projects made from this template start on klob Standard Design. The rules live in one place, and this file points at them instead of repeating them.

- Guide, the source of truth: https://design.klob.io/assets/standard-guide.md
- Token values as data: https://design.klob.io/assets/tokens.json
- Kit (CSS, scripts, fonts, 404 page, shared Compose theme): https://design.klob.io/assets/standard-design.zip
- Reference with live examples: https://design.klob.io/

Read the guide before any UI work, and copy kit files unchanged. Where this file and the guide differ, the guide wins. Record only what this product adds in section 2.

## 1. The Standard In Brief

- **Color.** Neutral surfaces: Paper `#FAFAF8` in light, Ink `#171717` in dark. One accent: Paradigm Green `#00FF00`, or `#007500` where green text sits on a light surface. Style with the role tokens (`--surface`, `--text`, `--muted`, `--line`, `--edge`, `--hover`, `--accent`, `--accent-soft`, `--accent-border`, `--error`, `--error-soft`, `--warning`, `--warning-soft`), not raw hex values. Error and warning are the only other status colors.
- **Type.** Space Grotesk, self-hosted on the web and bundled in apps, with its licence. Monospace only for code, key caps, hex values and small eyebrow labels.
- **Theme.** System, Light, Dark, in that order. System is the default, and dark applies when the device states no preference. One saved choice.
- **Shape.** Square corners and 1 px dividers. Shapes that are round by nature stay round.
- **Case.** Headings in Heading Case, written in the source. App and site names lowercase everywhere. Uppercase only on the one primary action of a view. Everything else in sentence case.
- **Separator.** `//` between a name and its context. No `|` and no middle dot.
- **Responsive.** No horizontal scrolling at 320 px. Touch targets of at least 44 by 44 CSS px, or 48 dp on Android. 16 px from the screen edge.
- **Motion.** Respect the reduced-motion setting for all motion.
- **Easter egg.** The hidden rainbow effect: the Konami key sequence, or seven taps on the version label. No visible trigger or hint.
- **Native apps.** Map every platform color role to a role token, keep dynamic color off, and use the shared Compose theme on Android.

## 2. Project Additions

List only what this product adds on top of the standard: domain components, data displays, chart or illustration colors, and layout patterns the guide does not cover. Give exact values and say where each one applies. Delete this note once the section has content, and leave the section empty if the product adds nothing.

## 3. Professional UI/UX Review Pass

Any ExecPlan that creates, changes, or can indirectly affect a browser UI,
Electron UI, rendered documentation surface, empty/loading/error state, layout,
copy, navigation, or frontend data presentation must include a final UI/UX
review pass before the work is called complete. This pass is not a casual visual
check. Judge the result against UX-professional-grade standards: the interface
should look intentional, support the user's real workflow, communicate hierarchy
clearly, behave predictably across states, and avoid rough edges that a product
designer or frontend lead would send back for revision.

The review must inspect screenshots or recordings captured after
implementation, and it should compare them to before evidence when the ExecPlan
changed an existing surface. The ExecPlan should make visual evidence capture
explicit by listing baseline screenshot capture before implementation,
matching after-implementation screenshot capture, and a screenshot UX review
using `.agents/skills/review-ui-screenshots/SKILL.md` before final acceptance
as separate execution steps. Cover desktop and mobile viewports, plus tablet or
narrow-desktop widths when layout behavior changes at intermediate sizes.
Inspect each screenshot section by section rather than judging the whole image
at a glance: headers, navigation, sidebars, dense panels, forms, buttons,
modals, tables, cards, canvas HUDs, selected-object menus, and footer regions
all need local attention. Look for interaction and presentation issues
including:

- unclear primary actions or weak visual hierarchy
- cramped, drifting, or inconsistent spacing
- text overflow, clipped controls, awkward wrapping, or illegible type
- inaccessible contrast, missing focus states, undersized touch targets, or
  keyboard-hostile flows
- confusing empty, loading, disabled, validation, and error states
- inconsistent component styling, icon use, copy tone, or affordances
- layout breakage at responsive boundaries
- unnecessary friction in the main workflow, including extra clicks, unclear
  recovery paths, or state changes that surprise the user

Make in-scope corrections immediately. If a remaining issue needs a product,
design, or technical decision outside the current ExecPlan, document it in the
ExecPlan's `Outcomes & Retrospective` section with the evidence path and the
reason it was deferred. The final review note should name the evidence paths,
viewports, interaction states, findings, fixes, and deferred concerns. If no
runnable visual target exists, state that the professional UI/UX pass is not
applicable and explain what validation replaced it.

## 4. Pre-Implementation UI Mockups

For substantial UI additions, UI refactors, major responsive/layout changes, or
new design directions, use `.agents/skills/ui-mockups/SKILL.md` during planning
before implementation begins. This workflow creates several Google
Stitch-backed mockup options under `plans/<plan-stem>/mockups/` so the user can
choose a direction before UI code is written. Open the generated
`index.html` preview page from the command's printed `file://` link to compare
the options in a browser before presenting a recommendation.

When a supplied sample is available, treat it as a style reference by default.
The sample may be a local image or a local Google Stitch export bundle with PNG
and HTML/CSS artifacts. Copy approved samples into
`plans/<plan-stem>/mockups/reference/` only after confirming they contain no
secrets or restricted third-party material. Use the sample to preserve design
language: palette, typography, spacing rhythm, density, corner radius, shadows,
icon feel, and component treatment. Do not copy the sample's layout or content
unless the user explicitly requests that.

The selected mockup direction should be recorded in the ExecPlan before
implementation starts. This does not replace the professional UI/UX review pass
above. After implementation, still capture before/after screenshots and review
the rendered result with `.agents/skills/review-ui-screenshots/SKILL.md` when a
runnable visual target exists.

## 5. Prompting Notes

- "Follow klob Standard Design: read the guide and use the role tokens."
- "Square panels with 1 px dividers on a neutral surface, and green only for the primary action and selected states."
- "Heading Case headings, lowercase names, sentence case everywhere else, and one uppercase primary action."

Avoid:

- raw hex colors, rounded panels and tinted surfaces
- uppercase labels, `|` or middle-dot separators
- a visible Rainbow button or hint

## 6. Open Questions

Track unresolved design decisions that are stable enough to deserve visibility but not yet settled.

- [Question]
