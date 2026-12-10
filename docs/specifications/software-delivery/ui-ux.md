# UI/UX planning, verification and independent assessment

Covers REQ-08/09 and P04/P06/P07. Preserves adopted Conductor v0.3 UI/UX overlay; extending it to shared defaults remains subject to D07. [Authority](authority.md) owns approvals; [verification](verification.md) owns verdict/evidence semantics.

## Plan criteria

For affected surfaces identify user goal, journey, approved design/reference hierarchy, baseline and design tokens, inherited concerns, preserved/refined/deferred elements. Specify intended hierarchy, order, density, alignment, layout, typography, spacing, control placement, navigation, readable content, interaction feedback and accessibility. Do not invent a new design in the name of best practice. Existing design is evidence, not automatic experience approval. Material alternatives require owner decisions.

Select representative widths including minimum supported and relevant breakpoint/container transitions, theme, locale/direction, input and relevant content/states (selected/expanded, loading, empty, error, locked, long text, etc.) within authorized coverage. Record excluded dimensions and risks, no assumption of verification. Plan qualitative judgment in addition to quantitative criteria. Independent plan reviewer with design expertise tests whether criteria detect real failure.

Example (illustrative, not global CSS rule): if approved mobile section gap is 40–56 CSS px, measure from preceding last actual visible meaningful edge to next first visible meaningful edge including an eyebrow above the heading and card/control edges where relevant. Specify rendered rectangles, units, content states and widths; distinguish panel padding from inter-section gap. Heading-only 48px with eyebrow 19px fails the actual criterion. Assess selected/expanded states and adjacent tablet breakpoint separately; no unapproved numerical targets. Check perceived rhythm and context with full-page captures.

Preserve the complete Conductor v0.3 §6.1 measurement contract. These methods are not universal design tokens; apply approved project-specific ranges, exceptions and device requirements. Do not invent numerical targets, fixed heights or arbitrary screen-fit limits.

| Dimension | Required measurement and interpretation |
| --- | --- |
| Inter-section spacing | Identify visible divider/label/eyebrow or other intended boundary; measure actual meaningful edges and state. Distinguish wrapper bounds, group gaps and card padding; do not double-count neighboring padding. A later heading is valid only when explicitly intended. |
| Section and component heights | Record actual rendered bounds, CSS px and viewport/state; interpret visual density, content-to-space balance, scroll effort, control discoverability and consistency across comparable states. A height number is not a quality verdict. Avoid fixed heights or arbitrary screen-fit limits without approved rationale. |
| Typography/readability | Inspect actual rendered text, wrapping, hierarchy, scale and contrast in context (including diagrams/labels); text fitting a box or visible nodes is not proof of comfortable reading. Distinguish measured contrast/target geometry from subjective visual assessment. |
| Interaction and accessibility | Distinguish hit area, visible focus, semantic state, visual feedback, control discoverability and actual task completion. Exercise applicable mouse, touch and keyboard behavior and reduced-motion preference; verify relevant states and feedback, not merely visible controls. Record unverified dimensions and do not claim full accessibility compliance from appearance. |

## Rendered verification

Use actual running candidate where interactions matter. Record commit/tree correspondence, build/runtime, browser version, viewport CSS px, DPR, theme, language/direction, input, emulation vs physical device and state. Capture full page and readable section/interaction crops after assets/fonts settle; keep original captures with stable accessible links and reproducible steps. Compare approved reference and baseline, not just matching pixels. Measure actual endpoints and report method, range and exceptions. Verify relevant responsive transitions, control reachability, focus, scroll, clipping/overflow, state variation and the applicable interaction/reduced-motion checks above. Record measurements and qualitative interpretation separately; assess heights, density, typography and actual task behavior rather than inferring them from screenshot visibility. No assertion-count-only verdict; static screenshots cannot prove behavior or full accessibility compliance.

## Independent design judgment

Assign qualified reviewer independent of both design and implementation authors. Directly inspect actual rendered candidate and evidence, use live browser where available, exercise relevant interactions where finding depends on behavior. Compare approved design intent, existing system and references. Evaluate two dimensions:

- Fidelity: composition, content, tokens, states, constraints, preservation and responsive behavior.
- Experience: hierarchy, typography/readability, alignment, spacing, proportion, density, grouping, controls/navigation discoverability, scroll burden, feedback, accessibility/usability and cross-section consistency.

Inspect full-page rhythm and individual sections across relevant sizes/states; challenge inherited issues and cross-section regressions, not only new pixels. Matching old design may pass fidelity yet disclose inherited usability concern. Classify findings per [verification](verification.md), with crop/state/viewport/evidence, expected outcome and required verification. Do not implement a subjective redesign without approval. A material unresolved experience decision within scope blocks design gate even if technical checks pass.

Record a separate design PASS / CHANGES REQUIRED / BLOCKED and evidence limits. Browser QA and code review do not imply design PASS. Missing actual rendered evidence or unavailable independent reviewer blocks required gate; explicit owner deferral only where allowed, with NOT RUN, residual risk and acceptance impact; never label it PASS. Design-only documentation may receive qualified independent design review, but rendered verification remains not applicable until implemented. Preserve approved scope and acceptance history; fresh review on affected changed candidate.
