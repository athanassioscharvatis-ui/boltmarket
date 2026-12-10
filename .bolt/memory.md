# Project memory

## Product intent & audience

- Educational shopping/money-handling app (Greek-language, with speech support) simulating a shop and a payment stage where students handle money.
- Target devices: tablets, PCs, and interactive classroom boards — large touch surfaces, viewed from a distance, likely used by students with a teacher configuring via a settings panel.

## Brand personality & voice

- Classroom-friendly, large readable text; tone is instructional and playful (implied by Greek speech narration and student-facing flows).

## Visual design & UX direction

- Built-in zoom control (60%–130%) persisted in-app for readability on distant boards.
- Wide-screen layout at 1400px+ places the basket beside products; narrower layouts stack.
- Payment stage: money can be selected by tapping, not only dragging — key pattern for unreliable drag on touch boards.
- Touch UX rules in place: no tap delays, no tap flashes, double-tap zoom prevented on touch devices, viewport safe-area handling for notches/rounded corners.
- Prefer large touch targets and instant touch feedback; avoid drag-only interactions.
- Teacher settings panel: redesigned as large expandable accordion sections (wallet/rules, shopping list/budget, products/prices, speech) instead of small tabs; each header is a tall full-width button with icon, arrow, and a live status line (e.g. "Total: 12,50 €"); only the open section fills the screen to reduce scrolling/clutter.
- Minimum ~46–48px touch height enforced for buttons, dropdowns, and text fields inside the settings dialog via one scoped style rule applied only on touch devices.

## Decisions, constraints & rationale

- Framework: Vite + React.
- Tapping (not just dragging) chosen for money interaction because dragging is unreliable on interactive boards.
- Viewport tag adjusted to keep pinch-zoom predictable and prevent accidental zoom from rapid student taps; build verified after changes.
- Settings panel accordions with status lines chosen to minimize scrolling and on-screen clutter on boards; scoped CSS rule used instead of editing dozens of class strings to raise small touch targets inside the dialog.

## Open questions & assumptions

- Assumed single-device classroom use; multi-user/device sync unconfirmed.
- ~50 product images at 600–800 KB each slow first load on school Wi-Fi; compression offered but not approved.
- Drop-zone highlight for dragged coins could be more prominent on boards (offered, pending user choice).
- Redesigned settings panel not visually tested on an actual board; tap-through verification recommended, especially product category accordions opening under larger headers.