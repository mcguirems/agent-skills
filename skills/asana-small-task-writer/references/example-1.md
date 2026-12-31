# Example 1: Straightforward behavior fix

A fictional task that shows a short problem statement, observable acceptance criteria, and brief constraints and rationale.

---

# Header Logo – Route to App Home

## Description (Problem / Context)

The logo in the primary navigation links to the public marketing site and opens in the same tab. Signed-in users who click it expecting a "Home" action are taken out of the app and lose their place.

## Required Elements (Acceptance Criteria)

1. Clicking the logo while signed in opens the app's Home dashboard
2. The logo no longer links to the marketing site for signed-in users
3. Behavior is the same on desktop and mobile
4. The link opens in the current tab

## References / Constraints

- Keep the existing logo styling and placement
- Follow [Style Guide Link] for navigation patterns
- Parent project: [Project Link]

## Why This Is Needed (UX Rationale)

Makes the logo a predictable Home action and keeps users in the app.

- Matches a common web convention
- Prevents accidental context switching
- Reduces navigation errors

## Visual References (for context only)

- Mobile: [Screenshot Link]
- Desktop: [Screenshot Link]
