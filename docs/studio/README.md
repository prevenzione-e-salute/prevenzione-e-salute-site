# Prevenzione e Salute · Design proposal

For review by Cristian. This study covers the patient journey from choosing a service to requesting a Friday appointment. The current website and booking system stay in place until the design is approved.

## Targa

[Open the interactive study](concept.html). Choose any service, change the selection, then expand “Anteprima dell’email”. The prototype uses static example copy, sends nothing and disables external links. Only Home and the request screen are represented.

Borrow the proportions of a Milanese door plaque for the €50 summary. Carry the navy ink through the name, headlines and fine rules. Use warm paper, a restrained brass accent, serif titles and sans-serif controls. These palette and type changes need design approval. Keep the runner out of the opening. Any future photograph should help patients recognise the actual entrance, with permission.

The prototype moves the email action to 645 px on a 390 × 844 phone, including the demo notice. The first screen shows location, hours and price. Keep the printed price list and draft preview. Omit calendar slots, personal-data fields and animated ECG decoration. In production, reuse the existing email drafts and keep the service data in one place. The complete website still needs navigation to Partner and Contatti, full legal information and working external links.

## Where Opus and Gemini 4 Neon agree

Both reviewed `084148f`. Opus designed the initial interactive study. Gemini 4 Neon completed a separate read-only review on Cristian’s MacBook Air. Both arrived at the same reference point, a Milanese studio door plate and a printed tariff sheet. Both would retire the generic runner, pill buttons and three equal cards, put Friday hours and the price in the opening, and let the patient see the email draft. Gemini also identified the abrupt shift from rounded cards to the ruled grid lower on Home. Use the same ruled rows throughout the journey.

## Where the proposals differ

| Decision | Opus · Targa | Gemini · Targa e Scheda | Recommendation |
| --- | --- | --- | --- |
| Opening | A brass plate beside a large headline | A compact, ruled fact sheet above the action | Keep a flat, lightly tinted plate. On phones put price, duration, validity and the in-studio ECG together before the button. Tie the ECG explicitly to the non-competitive visit. |
| Colour and identity | Navy, brass, animated ECG line | Slate, terracotta action, PS monogram | Keep navy and brass for continuity with the study. Use a simple wordmark, omit the animation and defer a new logo. Reserve the strongest colour for the action. |
| Type | System serif and sans | Newsreader or Source Serif 4 with IBM Plex Sans | Start with the study’s serif and existing self-hosted Inter for controls. Align prices and hours with tabular figures. Check line breaks on actual phones before adding fonts. |
| Email | Four steps including example Fridays, time band and contact fields | Two steps with compact service rows, draft and copy fallback | Adopt the two-step flow. Keep the selected visit and price immediately above “Apra la bozza email”. Expand the full draft on demand. Leave dates and personal details to the mail app. |

### Changes from the interactive study for implementation

- On mobile let the header scroll away. Keep one bottom action only while the main action is out of view. Place a short “Promemoria visita” below the email action on phones and beside it on desktop, with venue, hours, documents and changes to an appointment.
- Show a selectable address and “Copia indirizzo email” with confirmation and a manual fallback. The prototype only displays the address. Make it clear that the studio must reply to confirm the appointment.
- Gemini flagged a date mismatch risk, verified at `src/components/VisitChoice.astro:46`. The current paragraph hardcodes “dall’8 gennaio” while the draft reads `site.firstClinic.it`. Use the shared value and test a different start date in a preview. Remove the introductory date wording after launch.
- Test Gemini’s concern that a formal price sheet could feel austere. Ask a first-time visitor to identify the €50 visit, Friday hours and next action on a phone. Keep those facts prominent. If Medaid returns, review a clearly labelled handoff first and evaluate the embedded calendar separately.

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
