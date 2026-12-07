# Project memory

## Product intent & audience

- Web app built with Vite + React.
- Includes scroll-to-top functionality; likely page content long enough to benefit from it. Audience not yet specified.

## Brand personality & voice

- Not yet inferred; no copy or branding provided so far.

## Visual design & UX direction

- Floating action button pattern adopted: fixed bottom-right corner placement for icon actions.
- Interactions: hover and keyboard focus states expected on interactive elements; smooth scrolling animation for scroll-to-top.
- Responsive: floating button adapts positioning/sizing on smaller screens.
- Accessibility: keyboard focus support is a baseline expectation going forward.

## Decisions, constraints & rationale

- Icons may be supplied by the user as provided assets/inline SVGs rather than an icon library (so far).
- Floating button implemented as accessible interactive control with focus states.

## Open questions & assumptions

- Assumption: bottom-right is the preferred FAB position; unconfirmed.
- No styling system (Tailwind, CSS modules, etc.) confirmed yet.
- Whether more icons/actions will join the floating button (e.g., turning it into a small action stack) is unknown.