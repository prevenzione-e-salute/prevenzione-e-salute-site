# Prevenzione e Salute · Illustrated site

The website uses the Azzurro clinico palette and an illustrated sports poster style. The layout and shared tokens live in `src/layouts/Base.astro`. The prototype in [docs/studio](docs/studio/README.md) records the design work.

## Typography and layout

- Use the system serif stack for display headlines, with an italic phrase in brand blue. Keep price figures, instructions and controls in self-hosted Inter. Display type resets the Inter fallback adjustment.
- Keep a white background, navy headings and footer, azzurro primary action, and a pale blue band for practical information. Give each screen one main action.
- Header links stay in the document flow. At phone widths they form a second row. The three illustrated pages have their own actions. The quick-access bar can still show real phone and WhatsApp channels when configured.
- Use the spacing scale, fluid section padding and shared gutters. Keep visible keyboard focus and 44 px tap targets. Let controls wrap when text is enlarged.
- Page provides the standard title and introduction or accepts a custom hero slot. PrintSection positions a lead image to the right of the title or a smaller illustration beside supporting copy. Text comes first on phones.

## Illustrations

The six WebP prints in `public/sport/` are shared by the website and prototype. SportPrint reserves their 3:2 space, prioritises the lead image and defers supporting art. Use empty alt text for these decorative prints. Keep any essential information in text.

| Route | Opening | Supporting content |
| --- | --- | --- |
| Home | Swimmer and the €50 non-competitive visit | Minibasket beside the practical FAQs |
| Visite e prezzi | Tennis and the certificate choice | Pilates beside the reminder to check the course requirements |
| Palestre e aziende | Kettlebell and the group enquiry | Volleyball beside team arrangements |

## Services and appointments

PriceList uses native disclosures on Home and Servizi. The scope and price stay visible while the detail and service link expand. Keep service IDs aligned with `src/data/site.js` and the fragments accepted by VisitChoice.

Individual requests go to `/prenota/`. While online booking is paused the email action and preview use the same draft. Without scripts the neutral draft asks the visitor to specify the service. Copy buttons are progressive enhancements. Partner uses a distinct group email. Keep the legal footer, FAQ structured data and branch indexing rules intact.

## Review checklist

Build with Node 22. Check all nine routes at phone, tablet and desktop widths and enlarged text. Check the three service links on both pages, radio changes, query and fragment precedence, email line breaks, clipboard success and refusal, no-script draft, group mail, skip link and asset loading. Verify the email handoff on a real phone before release.
