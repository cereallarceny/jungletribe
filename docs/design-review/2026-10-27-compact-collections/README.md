# Compact collections review proposal

[Figma review page](https://www.figma.com/design/3xgloXQXZGH3PHQ8xtXKuA/Jungle-Tribe-Brand-MVP-Design?node-id=211-11&p=f)

This is an alternative review page. The existing `02 · Collections` page and shared masters were preserved. No prototype was created.

The proposal uses 10 primary screen families (30 full mobile/tablet/desktop layouts), with 25 local state examples at all three sizes. The examples show changed content and controls rather than repeating an entire application shell. They are additional native Figma frames, not additional application routes.

## Review order

1. Browse collections: overview and collection detail (P1–P2).
2. Add and edit plants: photo intake, shared review/editor form, and batch review (P3–P5).
3. Plant detail and timeline (P6).
4. Collection settings and sharing (P7), with shared confirmation matrix M1.
5. Customer-wide sitter access (P8).
6. Private sitter update composer (P9).
7. Sign-in and return to the interrupted task (P10; authentication remains a proposal).

Start with `00 · Start here · Review guide`. Use the numbered journey groups in Layers and Shift+2 to fit a selection. The two coverage panels map each original board to a primary layout and local example.

## Verification

Visually inspected all 30 full layouts and all 25 state examples. The pass covered mobile navigation clearance, dense forms, image crops, wrapping, repeated cards and controls, and confirmation scope. Restored nested desktop fallback actions missed during the initial crop; added explicit Cancel controls to move and timeline sheets; corrected revoked-access placeholders and owner-versus-sitter context. Photo-sheet relationships use Auto Layout: 24px mobile stack spacing, 32px wider photo/form columns, 8px date-label spacing, and 12px action spacing.

Final MCP audit: 75 responsive state fragments, no child overflow in their bounds, and no unbound solid fill/stroke paints anywhere on the compact page, including inactive paints. Existing component links remain native. This does not claim every geometric value on the original page was independently measured. All edits remain on the new page; instance overrides do not modify the shared masters.

## Original-state coverage

| Original state | Primary family | Example / location |
| --- | --- | --- |
| 01 | P2 | S01 |
| 02 | P2 | Primary layout |
| 03 | P3 | Primary layout |
| 04 | P4 | S02 |
| 05 | P4 | Primary layout |
| 06 | P4 | S03 |
| 07 | P4 | S04 |
| 08 | P4 | S05 (manual modes) |
| 09 | P5 | Primary layout |
| 10 | P6 | Primary layout |
| 11 | P3 | S06 |
| 12 | P4 | S07 |
| 13 | P1 | Primary layout |
| 14 | P1 | S08 |
| 15 | P7 | Primary layout |
| 16 | P4 | S09 |
| 17 | P2 | S10 |
| 18 | P6 | S11 |
| 19 | P7 | S12 |
| 20 | P7 | S23 |
| 21 | P2 | S13 |
| 22 | P7 | S12 / M1 |
| 23 | P6 | S14 |
| 24 | P7 | S15 |
| 25 | P10 | Primary layout |
| 26 | P10 | S16 |
| 27 | P2 | S17 |
| 28 | P2 | S18 |
| 29 | P6 | S14 / M1 |
| 30 | P7 | S14 / M1 |
| 31 | P8 | Primary layout |
| 32 | P8 | S14 / M1 |
| 33 | P8 | S19 |
| 34 | P6 | S20 |
| 35 | P8 | S24 |
| 36 | P3 | S05 |
| 37 | P4 | S05 (photo retained) |
| 38 | P6 | S20 |
| 39 | P9 | Primary layout |
| 40 | P9 | S21 |
| 41 | P9 | S22 |
| 42 | P6 | S25 |
