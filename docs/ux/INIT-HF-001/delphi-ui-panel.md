# Delphi UI panel — INIT-HF-001

The panel ran in two rounds. Experts were simulated roles, not named people.

| Expert | Focus |
|---|---|
| Food-delivery consumer UX | Subscriber journeys, meal cards, status |
| Visual and brand | Type, colour, imagery placeholders |
| Mobile-first interaction | Thumb reach, spacing, tap targets |
| Accessibility | WCAG AA contrast, labels, focus |
| Ops-tool UX | Kitchen, delivery, and admin density |

## Round 1

Each expert scored the live screens. Shared findings: the grey shell reads as an internal tool, status is a bare word, empty and error text is easy to miss, and kitchen and delivery lose the meal after the mark.

## Round 2

The panel converged on one brief:

- Brand green `#0f7a4a` on white, warm accent `#e85d04`, page background `#f6f3ee`.
- Type: page title, card body, muted labels.
- Cards with a light border and shadow. Status stays visible as text on the meal row.
- Shared header with Plan, Meals, Pay, and Admin.
- Sign-in and sign-up stay centred cards.
- Empty, loading, and error sentences already required by the PRD stay on the screen.
- Contrast of brand green on white meets WCAG AA for large text and buttons.
- Photos are not in this round. Meal names stay the imagery stand-in.
- Kitchen keeps a ready meal on the list. Delivery keeps a delivered meal on the list.
- Plan screen offers Resume after Pause.
- Admin screen offers a form to add a kitchen or delivery account.

## Round 3

The same five roles scored the finished screens. Every score is at least 8/10.

| Expert | Score | What the screens show |
|---|---|---|
| Food-delivery consumer UX | 8/10 | Split sign-in with a food photo, plan hero card, menu cards with photo, kcal, price, and diet tag |
| Visual and brand | 8/10 | Brand mark, green actions, warm page background, meal photos |
| Mobile-first interaction | 8/10 | Bottom tab bar on the subscriber screens, full-width actions |
| Accessibility | 8/10 | Labelled fields, status text on the meal row, admin refusal sentence |
| Ops-tool UX | 8/10 | Admin tabs and meal form, kitchen queue, delivery drops with address and pin |

Round 3 keeps the round 2 colours and adds the brand mark, the split sign-in panel, photos, and the mobile tab bar. Kitchen, delivery, checkout, and the admin refusal screen use the same shell.

## Round 4

The same five roles scored the screens after the checkout, booking, delivery, menu, and plan fixes, and after the 1280px layout pass.

| Expert | Score | What the screens show |
|---|---|---|
| Food-delivery consumer UX | 9/10 | Booking confirmation, the booked meal in the list, checkout order summary, and one card per meal |
| Visual and brand | 9/10 | Split sign-in, order summary, admin count cards with icons, and the shared green shell |
| Mobile-first interaction | 8/10 | Bottom tabs and full-width actions. The plan actions stay visible, and unavailable actions are faded |
| Accessibility | 8/10 | Loading uses a spinner and a sentence. Pause and Skip are disabled until a plan exists |
| Ops-tool UX | 9/10 | Admin counts, kitchen order ids, and delivery address with pin after the skeleton |

Every score is at least 8/10.

## Converged brief location

This file, and the hi-fi direction section added to `docs/ux/INIT-HF-001/ux-brief.md`.
