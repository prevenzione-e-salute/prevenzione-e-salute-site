# Prevenzione e Salute · Choose a visit once

Cristian has confirmed the original Azzurro clinico palette. The proposal changes the structure, hierarchy and route to an appointment. Production stays untouched pending approval.

[Open the interactive prototype](concept.html). Select a visit, prepare the draft and use “Cambi visita” to change the selection. This single-page study needs JavaScript. It uses example content and does not open a mail app or send anything. Separate secondary pages and live navigation remain outside the prototype.

At 390 × 844 in local Chromium the first service control is at 369 px and the draft action starts at 663 px. All three choices and the schedule fit in the opening. The previous website required a separate Prenota page for the email action. This is a layout measurement, not a measured improvement in bookings.

## The opening is the service selector

A patient arriving from a gym can compare two €50 certificates, see when the studio is open and start the right request in the same place. Someone following a direct service link goes straight to the matching request.

| Today | Proposed |
| --- | --- |
| The first screen promotes one certificate alongside a runner. | The three visits share one aligned list. Show the difference between the two certificates where the choice is made. |
| A second section lists the services again in cards. | Each row shows name, scope and price. Keep the detailed explanation with the selected service. |
| Friday hours are near the bottom under “Dove”. | Give the weekly schedule and La Studioteca address a permanent place next to the choice. Keep the first clinic date separate so it can retire. |
| Prenota repeats three long descriptions before the mail action. | Carry the selection forward, show the selected service, price and draft, and offer “Cambia visita”. Never ask for the same decision twice. |
| The same pale banner introduces unrelated pages. | Open each page with its actual task. A comparison belongs on Servizi, directions on Contatti and a group inquiry on Partner. |

### How the layout should work

**Desktop.** Use a shared baseline for names and right-aligned prices, with figures aligned vertically. Give the operating hours their own column. Make the typography and space between groups establish the hierarchy. Reserve filled blue for the action. Remove the stock runner, price plaque, decorative ECG line, capsule buttons and separate promotional bands. An approved photograph of the actual entrance would be useful beside directions.

**Phone.** Keep the same reading order. Make the whole service row selectable and keep its price in sight. The active row must be recognisable without colour. The header scrolls away. Do not stack sticky bars. Let text grow naturally on narrow screens.

**Colour.** Inherit the existing tokens from `src/layouts/Base.astro`. White canvas, navy `#12385a`, brand blue `#1f6a9a`, primary action `#1f78b4`, soft blue `#e3f0f8` and wash `#eff7fc`. No new theme, logo or font dependency is required.

## What survives the two reviews

Opus and Gemini 4 Neon independently identified the anonymous runner, repeated card grids and scattered practical facts at `084148f`. Both favoured a printed price list and visible email draft. The earlier palette and door-plaque treatments are retired.

- **Opus** proposed a four-step form with preferred dates and personal fields. Keep its useful live draft preview. Leave personal details in the patient’s mail app and never present sample Fridays as available.
- **Gemini 4 Neon** proposed two steps, compact rows and a copy fallback. Use this sequence. Show the selected service and price beside the email action, with a selectable address if clipboard access fails.
- **Production routing** keeps `/prenota/` and existing service fragments. A preview can change the view in place. In Astro use the same request component for a selected service and direct links. Preserve the neutral draft when scripts are unavailable. Keep calendar activation separate.
- **Content** stays in `src/data/site.js`. Replace the hardcoded January wording in `VisitChoice.astro` and `contatti.astro` with the shared date during implementation. Test both against a changed date. Scope the in-studio resting ECG to the non-competitive visit.

## What the current site makes hard

Review of the local production build at `084148f` in Chromium, at 320, 390, 820 and 1440 CSS pixels. Measurements below are the vertical position of the top edge of each element from the start of the page, at default text size. These describe the layout. No patient analytics or user testing were available.

| Current element | 390 × 844 | 1440 × 960 |
| --- | ---: | ---: |
| Home · first request button in the main content | 475 px | 595 px |
| Home · first service in the comparison | 894 px | 829 px |
| Home · recurring hours | 2,274 px | 1,629 px |
| Prenota · button that opens the mail app | 1,206 px | 1,008 px |

- **Home** gives the runner roughly half the desktop opening. It tells us the subject is sport. The venue, weekly schedule and difference between the two €50 visits do more to help a patient decide. On phones the photo takes up most of the space between the first action and the other options.
- **Prenota** asks “Quale visita le serve?” even when someone has just chosen one. The correct radio is already checked. The three full descriptions and introductory text still push the email action beyond the first screen. The weekday hours a visitor needs to propose a time are missing from the main booking content.
- **The visual language changes mid-journey.** Home uses a rounded photo, pills and three white cards on blue. Servizi switches to a dense ruled list. Prenota goes back to three large boxes. The shared blue title bands give “Contatti” and “Contatti e orari” separate lines, yet provide no directions. On Partner the header's patient action competes with the group inquiry.

## Proposed work after approval

1. **Home and Prenota together.** Establish the typography, spacing and action hierarchy in the shared layout. Use the same service names, order and price alignment on both pages. Render the location and recurring hours from the same data. The launch date belongs in a removable line, with a specific review on 8 January 2027. Keep the launch notice off Servizi. Show what happens when the patient opens an email and who confirms the visit.
2. **Servizi, Contatti and Partner.** Give each a distinct first task. On Servizi compare the two certificates and make the scope of the resting ECG clear. Keep the release condition and FAQ in sync. On Contatti lead with La Studioteca, Viale Abruzzi 66, Milan, Friday hours and directions. On Partner give the group email the only filled action and keep individual requests accessible through navigation. Apply the shared shell to secondary pages without changing their legal text or indexing.
3. **Review and release.** Update the design guide once the direction is chosen. Compare the branch preview with this baseline, then seek Cristian’s approval for merge and deployment. Treat calendar activation as separate work.

## Acceptance checks for the build

- On 390 × 844 at default size, a visitor can find the primary certificate, €50, the Friday schedule, location and request action without scrolling. A direct visit to Prenota with a service selected shows its price and email action within that same height. Allow content to grow at larger text sizes.
- Follow each of the three service links. The selection, price and draft must agree. Change the selection and check the draft again. Verify recognised fragments, query fallback and a neutral draft with scripts disabled. Show a copyable email address, no request for health details and no suggestion that opening a draft confirms a time.
- Check keyboard focus, skip link, native selection controls, 44 px targets, readable contrast and reflow at 320 px and 200% zoom. Test the switch around 820 px. A sticky action must never cover content or duplicate the primary button in view.
- Check the separate group draft, directions, current structured data and the English placeholder. Run the Node 22 build. Check the email handoff in iOS Mail and Gmail before release without sending a real request.
- Give first-time readers two tasks without coaching. Ask one to find the price and hours for a non-competitive certificate. Ask another to choose a recreational certificate, then explain whether they have a confirmed appointment. If either reader cannot answer, revise before extending the layout to other pages.
