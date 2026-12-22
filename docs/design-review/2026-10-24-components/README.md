# Collection design components and spacing

The 2026-10-24 design pass applies the latest Figma comments to the collection screens and replaces repeated loose controls with native component instances. The shared library lives on `03 · Components` in [Jungle Tribe — Brand & MVP Design](https://www.figma.com/design/3xgloXQXZGH3PHQ8xtXKuA/Jungle-Tribe-Brand-MVP-Design). The design direction remains Friendly Canopy.

## Spacing contract

Use the approved project spacing values: **0, 2, 4, 6, 8, 12, 14, 16, 18, 20, 24, 30**, and appropriate larger Tailwind spacing values such as 32, 40, 48, and 64. Choose a consistent semantic gap, rather than nudging each instance independently.

| Element | Shared measurement |
| --- | --- |
| Pills and status badges | 12px horizontal padding, 4px vertical padding, 20px text line height; width hugs the label |
| Standard buttons | 24px horizontal padding, 12px vertical padding, 24px text line height; 48px total height |
| Compact buttons | 16px horizontal padding, 12px vertical padding, 20px text line height; 44px total height |
| General cards and notices | 20px padding; use the component's defined internal gaps |
| Batch review cards | 16px padding and 16px gaps |
| Plant photo cards | 8px photo/content inset where defined by the shared component |
| Empty collection cards | 24px padding, 24px major gaps, 12px text/action gaps |
| Disclosure cards | 16px padding; shared More details and Care instructions components |
| Text input fields | 20px label line height, 8px label/input gap, 48px input height; 76px total height |
| Form rows | 24px between fields or field rows |
| Page headings | 40px line height on mobile; 44px on tablet and desktop |
| Heading to subtitle | 12px gap; subtitle line height 20px |
| Subtitle to first content | 24px gap |
| Photo/form columns | 24px default gap; existing 30px and 32px layout variants remain on the approved scale |

These values describe padding and the distance between visible content bounds. Absolute canvas coordinates, device widths, photo dimensions, cropping, and fractional positions produced by centering are separate geometry. Do not infer padding from an SVG text baseline or a font's natural glyph bounds. Use the actual text box and its explicit line height. Inside strokes must not silently add pixels to the component's specified padding or height.

## Reuse and review

- Keep buttons, pills, fields, notices, selectable cards, disclosures, plant cards, collection cards, batch items, sitter updates, privacy controls, and navigation connected to their shared masters. Change a master for a recurring issue; preserve instance content and meaningful appearance overrides.
- Use Auto Layout, text that fills its available width, automatic text height, and intentional image Fill/crop behavior. Do not detach an instance to fix spacing.
- Check mobile first, then tablet and desktop. Check the complete flow after wrapping changes, especially optional details, error messages, long forms, action rows, and mobile navigation.
- Preserve the marketplace-first navigation: **Find Plant Care**, **Collections**, **Messages**. Mobile uses the compact **Find Care** label. Collections remains the active item on collection screens.
- Recheck repeated instances after every master change. Inspect both internal component padding and the page-level gaps around the component.

## Evidence and scope

All 18 comments in this review round were addressed and resolved. The final visual pass covered all 42 collection states at mobile, tablet, and desktop sizes: 126 layouts. Checks covered native component reuse, measured heading/form gaps, repeated card padding, image crops, wrapping, and content/navigation clearance. This does not claim that every geometric value in all 126 layouts was independently measured.

This folder contains the shared component overview and representative saved checks for boards 01, 07–14, and 29–31. `board-31-tablet-final.png` supersedes the tablet sidebar spacing shown in the earlier comparison-board capture. The final pass also corrected the repeated tablet sharing-sidebar gap on 31–33 and 35, restored board 24 to its canvas column, and removed temporary construction layers.

Privacy wording follows the agreed policy: an accepted booking grants ongoing sitter view access to the customer's private collections until the customer revokes it. Public collections remain visible while published. Board 22's wording was aligned with that policy across all three sizes.

The screens remain design drafts for review. The user's removed prototype was not recreated during this pass.

![Shared native components](components.png)

![Collection overview at three sizes](board-13.png)
