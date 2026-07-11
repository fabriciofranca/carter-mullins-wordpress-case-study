# Elementor customisation notes

> Sanitised notes describing how the layout adjustments were applied on the
> Carter Mullins website (WordPress + Elementor + Astra). No private site
> identifiers, IDs or credentials are included. Class names below are generic,
> readable stand-ins for the real selectors.

## Approach

The site is built with the Astra theme and the Elementor page builder. Where
Elementor's built-in controls could achieve the result cleanly, those were used
first (section spacing, column structure, responsive visibility). Custom CSS was
added only for adjustments that were easier to keep consistent and maintainable
in one place.

## Where custom CSS was added

Custom CSS was applied through the theme's dedicated **Additional CSS** area
(Astra / Customizer) and, where a rule was specific to one section, through the
relevant Elementor element's **Advanced -> Custom CSS** field.

## Naming and sanitisation

- Elementor auto-generates IDs such as `#elementor-element-xxxxx`.
- For this portfolio, those machine IDs have been **removed** and replaced with
  descriptive class names (e.g. `.event-poster`, `.hero-cta`, `.latest-release`).
- This keeps the examples readable and avoids exposing the production markup.

## Responsive strategy

- **Mobile-first checks:** test narrow widths early to catch overflow.
- **Breakpoints:** `max-width: 768px` for phones/small tablets, `min-width: 1025px`
  for desktop-only refinements.
- **Images:** always `max-width: 100%` and `height: auto` to prevent overflow.
- **CTAs:** stack full-width on mobile, inline with a gap on desktop.

## Files in this folder

| File | Purpose |
|------|---------|
| `responsive-poster.css` | Keep tall event posters inside their container. |
| `desktop-layout-fix.css` | Desktop-only hero spacing + two-column release. |
| `mobile-responsive-rules.css` | Mobile headline scaling, stacked CTAs, header spacing. |
| `image-containment.css` | Safe, responsive image/background containment. |

> These are **sanitised / reconstructed** examples for demonstration only and are
> not the verbatim production stylesheet.
