# UI/UX planning, verification and independent assessment

Covers REQ-08/09 and P04/P06/P07. Preserves adopted Conductor v0.3 UI/UX overlay; extending it to shared defaults remains subject to D07. [Authority](authority.md) owns approvals; [verification](verification.md) owns verdict/evidence semantics.

## Plan criteria

For affected surfaces identify user goal, journey, approved design/reference hierarchy, baseline and design tokens, inherited concerns, preserved/refined/deferred elements. Specify intended hierarchy, order, density, alignment, layout, typography, spacing, control placement, navigation, readable content, interaction feedback and accessibility. Do not invent a new design in the name of best practice. Existing design is evidence, not automatic experience approval. Material alternatives require owner decisions.

Select representative widths including minimum supported and relevant breakpoint/container transitions, theme, locale/direction, input and relevant content/states (selected/expanded, loading, empty, error, locked, long text, etc.) within authorized coverage. Record excluded dimensions and risks, no assumption of verification. Plan qualitative judgment in addition to quantitative criteria. Independent plan reviewer with design expertise tests whether criteria detect real failure.

Example (illustrative, not global CSS rule): if approved mobile section gap is 40–56 CSS px, measure from preceding last actual visible meaningful edge to next first visible meaningful edge including an eyebrow above the heading and card/control edges where relevant. Specify rendered rectangles, units, content states and widths; distinguish panel padding from inter-section gap. Heading-only 48px with eyebrow 19px fails the actual criterion. Assess selected/expanded states and adjacent tablet breakpoint separately; no unapproved numerical targets. Check perceived rhythm and context with full-page captures.

## Rendered verification

Use actual running candidate where interactions matter. Record commit/tree correspondence, build/runtime, browser version, viewport CSS px, DPR, theme, language/direction, input, emulation vs physical device and state. Capture full page and readable section/interaction crops after assets/fonts settle; keep original captures with stable accessible links and reproducible steps. Compare approved reference and baseline, not just matching pixels. Measure actual endpoints and report method, range and exceptions. Verify relevant responsive transitions, control reachability, focus, scroll, clipping/overflow and state variation. No assertion-count-only verdict; static screenshots cannot prove behavior or full accessibility compliance.

## Independent design judgment

Assign qualified reviewer independent of both design and implementation authors. Directly inspect actual rendered candidate and evidence, use live browser where available, exercise relevant interactions where finding depends on behavior. Compare approved design intent, existing system and references. Evaluate two dimensions:

- Fidelity: composition, content, tokens, states, constraints, preservation and responsive behavior.
- Experience: hierarchy, typography/readability, alignment, spacing, proportion, density, grouping, controls/navigation discoverability, scroll burden, feedback, accessibility/usability and cross-section consistency.

Inspect full-page rhythm and individual sections across relevant sizes/states; challenge inherited issues and cross-section regressions, not only new pixels. Matching old design may pass fidelity yet disclose inherited usability concern. Classify findings per [verification](verification.md), with crop/state/viewport/evidence, expected outcome and required verification. Do not implement a subjective redesign without approval. A material unresolved experience decision within scope blocks design gate even if technical checks pass.

Record a separate design PASS / CHANGES REQUIRED / BLOCKED and evidence limits. Browser QA and code review do not imply design PASS. Missing actual rendered evidence or unavailable independent reviewer blocks required gate; explicit owner deferral only where allowed, with NOT RUN, residual risk and acceptance impact; never label it PASS. Design-only documentation may receive qualified independent design review, but rendered verification remains not applicable until implemented. Preserve approved scope and acceptance history; fresh review on affected changed candidate.
