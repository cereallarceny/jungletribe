# Friendly Canopy brand and color variables

The `01 · Brand` page in [Jungle Tribe — Brand & MVP Design](https://www.figma.com/design/3xgloXQXZGH3PHQ8xtXKuA/Jungle-Tribe-Brand-MVP-Design?node-id=3-58) now contains only the selected Friendly Canopy identity, its logo/button masters, typography, and labeled palette. The two unselected directions and their unused variables were removed.

## Color contract

The **Jungle Tribe** variable collection has a **Light** mode, 18 palette primitives, and 22 semantic color aliases. The two existing size variables remain. Use `color/*` aliases for application paints; keep literal values in `palette/*` definitions. Web code syntax is `var(--color-<name>)` or `var(--palette-<name>)`.

| Primitive | Value | Semantic aliases |
| --- | --- | --- |
| `palette/forest` | `#20483F` | `color/ink`, `color/primary`, `color/ink-subtle` |
| `palette/cream` | `#FBF7EA` | `color/background`, `color/background-faint` |
| `palette/sage` | `#DEE7C2` | `color/accent` |
| `palette/apricot` | `#F4B58B` | `color/highlight` |
| `palette/white` | `#FFFFFF` | `color/surface`, `color/primary-foreground` |
| `palette/gray-green` | `#576B62` | `color/text-muted` |
| `palette/line` | `#D9DED3` | `color/border` |
| `palette/mist` | `#E9ECE5` | `color/divider` |
| `palette/pale-sage` | `#F2F5EA` | `color/surface-subtle` |
| `palette/rust` | `#9D443A` | `color/danger` |
| `palette/peach` | `#FFF0EA` | `color/danger-subtle` |
| `palette/warm-peach` | `#FFF0E9` | `color/danger-warm` |
| `palette/leaf` | `#78916A` | `color/illustration-leaf` |
| `palette/olive` | `#8E9F69` | `color/illustration-olive` |
| `palette/terracotta` | `#E29361` | `color/illustration-pot` |
| `palette/canvas` | `#F4F3ED` | `color/canvas` |
| `palette/disabled` | `#EAEDE3` | `color/disabled` |
| `palette/black` | `#000000` | `color/mask` |

`color/ink-subtle` applies 15% opacity to forest for the brand swatch outlines. `color/background-faint` preserves the existing 0.1% cream paint. All other aliases use 100% opacity. Keep the two error background colors distinct to preserve the existing application artwork.

Primary buttons use `color/primary` and `color/primary-foreground`. Cards and inputs use `color/surface`; body ink uses `color/ink`, secondary text uses `color/text-muted`, and imported vector borders use `color/border`. Variable scopes limit choices to appropriate text, shape, frame, or stroke properties.

## Verification

- Expanded Selection colors across all 42 application boards, covering 126 mobile, tablet, and desktop layouts: 21 distinct bound color groups, no remaining raw solid paint groups. The faint paint still reads 0.1%.
- Checked 36 standalone component masters, three component sets, the component documentation, and its example: no raw solid paint groups. Updated masters retain their instances.
- Bound the five collection reference/section boards and the retained brand board/logo/button paints. The brand page's old neutral colors were normalized to the shared ink, muted text, and canvas aliases.
- Visually checked the populated collection at all three sizes and mobile save recovery after migration. Layout, wrapping, images, navigation clearance, and the existing shared component spacing remain intact.
- Brand layout uses 48px outer padding, 32px section gaps, 40px identity-card padding, 24px content gaps, and 12px palette gaps. Palette labels and their parents hug content so the names, variable paths, and hex references remain visible.
- Searched `apps/` and `packages/` for hex, RGB, and HSL literals: none were present in the current scaffold. This pass changed Figma paints; it did not add an application theme implementation.

Continue following the [component and spacing contract](../2026-10-24-components/README.md). The removed prototype was not recreated.

![Selected brand](brand.png)

![Named semantic color variables](variables.png)
