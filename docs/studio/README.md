# Prevenzione e Salute · Sports certificates in Milan

[Open the new concept](concept.html). Use the navigation to compare Home, Visite e prezzi and Palestre e aziende. This historical prototype reads its artwork from `../../public/sport/`. See [the implementation guide](../../DESIGN.md) for the Astro site. The prototype simulates an appointment dialog. The site uses the existing Prenota route.

## Direction

Give the studio the visual character of an Italian sports poster. The swimmer’s outstretched arm leads the eye toward the visit information. A wave cut into the cross echoes the water in the illustration. The mark and AI-generated artwork are proposals for review. The type uses a system serif with a short italic phrase, and sans serif for every control. The interface keeps the existing Azzurro clinico colours.

The opening answers the most common request directly. It shows the €50 non-competitive visit, in-studio resting ECG and Friday schedule. The first action prepares that request. “Visite e prezzi” takes readers who need more context to a comparison. The scope of each certificate stays visible next to its price, with details and a specific request action available on expansion. A specialist inquiry has its own draft.

The original three-row form and brass plaque studies are retired. The earlier reviews agreed on keeping timing and price visible and showing the patient the email draft. The new design separates those tasks so that a first-time visitor can read the offer before interacting with a form.

## Illustration placements

Use one lead image and a smaller illustration where it helps the reader recognise a situation. Keep the email request and contact details free of artwork. Images use empty alt text because the surrounding copy conveys all the information. Each new print has 600 and 1200 px WebP versions. The existing swimmer stays on Home.

| View | Lead | Supporting scene |
| --- | --- | --- |
| Home | Swimming | Minibasket beside the parent and guardian FAQ |
| Visite e prezzi | Tennis beside the question of which certificate to request | Pilates beside the reminder to check the course requirements |
| Palestre e aziende | Weight training for gyms | Volleyball beside team enquiries |

### Editorial references

These are examples of programme requirements, with no implied partnership or blanket rule for a sport. [CUS Bicocca tennis](https://sport.cusunimib.it/attivita/adulti-bisettimanale) and [Pilates](https://sport.cusunimib.it/attivita/corso-di-pilates-base) list the non-competitive certificate. [AICS Sporting](https://asdaicssporting.net/) gives enrolment requirements for its youth courses. [Ascoli ASD](https://www.ascoliasd.it/f-a-q/) distinguishes volleyball training from competitions. [Sporting Club Milano 2](https://www.sportingclubmilano2.it/images/pdf/palestra/salafitness.pdf) documents its fitness room rules.

## Prototype boundaries

The dialog demonstrates preselection, switching visits, copying a draft and copying the address. It uses JavaScript and sends nothing. The full site should keep the existing `/prenota/` destination and a neutral no-script email fallback. Use `src/data/site.js` for hours and the launch date, including the text in VisitChoice and Contatti. The prototype uses static copy. The navigation switches between three studies. Full production routes, group email and legal footer remain separate work.

Checked in local Chromium at eight widths from 320 to 1440 px, including doubled root text. At 390 × 844 the main action, address and Friday hours fit on the first screen. Tested the three service paths, dialog dismissal, changed selection, fragment priority and simulated clipboard handling at four widths. No real email, device or patient testing.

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

## Original implementation plan

1. **Home and Prenota together.** Establish the typography, spacing and action hierarchy in the shared layout. Use the same service names, order and price alignment on both pages. Render the location and recurring hours from the same data. The launch date belongs in a removable line, with a specific review on 8 January 2027. Keep the launch notice off Servizi. Show what happens when the patient opens an email and who confirms the visit.
2. **Servizi, Contatti and Partner.** Give each a distinct first task. On Servizi compare the two certificates and make the scope of the resting ECG clear. Keep the release condition and FAQ in sync. On Contatti lead with La Studioteca, Viale Abruzzi 66, Milan, Friday hours and directions. On Partner give the group email the only filled action and keep individual requests accessible through navigation. Apply the shared shell to secondary pages without changing their legal text or indexing.
3. **Review and release.** Update the design guide once the direction is chosen. Compare the branch preview with this baseline, then seek Cristian’s approval for merge and deployment. Treat calendar activation as separate work.

## Acceptance checks for the build

- On 390 × 844 at default size, a visitor can find the primary certificate, €50, the Friday schedule, location and request action without scrolling. A direct visit to Prenota with a service selected shows its price and email action within that same height. Allow content to grow at larger text sizes.
- Follow each of the three service links. The selection, price and draft must agree. Change the selection and check the draft again. Verify recognised fragments, query fallback and a neutral draft with scripts disabled. Show a copyable email address, no request for health details and no suggestion that opening a draft confirms a time.
- Check keyboard focus, skip link, native selection controls, 44 px targets, readable contrast and reflow at 320 px and 200% zoom. Test the switch around 820 px. A sticky action must never cover content or duplicate the primary button in view.
- Check the separate group draft, directions, current structured data and the English placeholder. Run the Node 22 build. Check the email handoff in iOS Mail and Gmail before release without sending a real request.
- Give first-time readers two tasks without coaching. Ask one to find the price and hours for a non-competitive certificate. Ask another to choose a recreational certificate, then explain whether they have a confirmed appointment. If either reader cannot answer, revise before extending the layout to other pages.
