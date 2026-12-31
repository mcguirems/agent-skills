# Example 2: Mobile-specific UI update

A fictional task that shows platform-specific criteria, an explicit "must not change" item, and a rationale tied to clarity and scanability.

---

# Mobile Navigation – Collapse Secondary Links

## Description (Problem / Context)

The mobile navigation drawer shows every link at once, as the desktop menu does. On small screens this makes a long list, pushes primary items down, and makes the menu harder to scan. The links under "Resources" add most of the length.

## Required Elements (Acceptance Criteria)

1. "Resources" is collapsed by default in the mobile drawer
2. Tapping "Resources" expands or collapses its links in place
3. The primary items (Home, Projects, Reports) are visible without scrolling on common phone sizes
4. The expanded or collapsed state is announced to screen readers
5. The Profile and Account sections are unchanged
6. Desktop navigation is unchanged

## References / Constraints

- Use the existing accordion pattern in [Style Guide Link]
- Do not change link names or destinations
- Parent project: [Project Link]

## Why This Is Needed (UX Rationale)

Makes the mobile menu faster to scan without a redesign.

- Fewer choices visible at once
- Primary items are no longer buried
- Secondary links stay one tap away

## Visual References (for context only)

- Proposed menu: [Mockup Link]
