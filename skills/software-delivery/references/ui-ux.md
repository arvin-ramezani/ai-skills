# Material UI/UX assessment

Apply the [overlay](routing.md) to define intent before coding. Identify the user goal and journeys, baseline, accepted design/reference hierarchy and system, inherited concerns, and what must be preserved, refined or deferred. Specify intended content order, layout/density, alignment, typography, spacing, readability, navigation, control placement and interaction/accessibility states. Existing behavior is evidence, not design authority; material redesign needs [approval](authority.md).

Plan representative widths (including the minimum and relevant breakpoint/container transitions), theme, locale/direction, input and realistic content/states where applicable: long text, selected/expanded, loading, empty, error or locked. Record excluded dimensions and risk. Have [qualified independent planning review](roles.md) challenge misleading measures and missing states. Don't import global limits or tokens.

| Measure | Acceptance evidence |
| --- | --- |
| Inter-section spacing | Specify last actual meaningful visible edge of preceding section to first meaningful visible edge of next section, including eyebrow, label, intended divider or card/control edge. Use rendered CSS-px endpoints and state, not just wrapper heights or a later heading, unless it is the intended metric. Separate internal group spacing and panel padding; don't double-count. A heading gap can pass while the eyebrow fails. |
| Heights/density | Record rendered section/component bounds, units, viewport, state and approved targets if any. Interpret content-to-space balance, proportions, scroll effort, control discoverability and neighboring rhythm. Height is not a quality verdict; avoid unjustified fixed heights or screen-fit limits. |
| Typography/readability | Inspect text and diagram labels in real context; hierarchy, wrapping, scale and contrast. Fitting or being visible is not readable by itself. Distinguish measured contrast and hit geometry from judgment. |
| Behavior/accessibility | Distinguish hit area, visible focus, semantic state, visual feedback, discoverability and actual task completion. Exercise applicable mouse, touch, keyboard and reduced motion; report interaction/a11y evidence limits. |

Capture actual rendered full page and readable section/state crops after assets and fonts settle. Record matching exact commit/tree and environment/build, browser, viewport CSS px, DPR, theme, language/direction, input and state, and whether physical or emulated. Keep original captures with stable accessible references and reproducible steps. Check relevant responsive transitions, clipping, focus and scroll. Static screenshots alone cannot prove interaction or accessibility compliance.

A qualified independent reviewer, neither design nor implementation author, directly inspects actual renders and interacts with the running candidate where needed. Compare approved reference/design system, full-page rhythm, neighboring sections and detail states. Evaluate both:

- **Fidelity:** composition, content, tokens, constraints, state behavior, responsiveness and preservation.
- **Experience:** hierarchy, comfortable typography, alignment, spacing, density/proportion, grouping, usability/accessibility, feedback, discoverability and scroll effort. Matching baseline can pass fidelity while disclosing inherited weakness.

Use the [finding classes](verification.md#failure-and-review); distinguish inherited, unverified and subjective issues from confirmed defects or criteria gaps. A material unresolved design decision within required scope blocks design acceptance even if engineering passes. Record a separate PASS / CHANGES REQUIRED / BLOCKED with evidence and limits. Browser QA and code PASS do not imply design PASS. Missing renders or reviewer blocks required design assessment unless an explicit permitted deferral is recorded as NOT RUN with acceptance impact. Design-only documents proposing material changes require qualified independent design review; rendered verification is not applicable until implementation.
