# Design System Strategy: The Ethereal Boutique

## 1. Overview & Creative North Star

**Creative North Star: The Digital Curator**

This design system is built to move away from the rigid, block-based layouts of traditional SaaS and move toward a high-end, editorial experience. It is defined by "The Digital Curator" philosophy: every element should feel placed with intention, utilizing expansive breathing room and sophisticated tonal layering rather than structural lines.

By leveraging the tension between an elegant, high-contrast Serif and a functional, modern Sans-Serif, we create a "Boutique Agency" feel—one that balances professional authority with creative soul. We break the "template" look through intentional asymmetry, where large-scale typography might overlap soft, organic background textures, and components float within nested surface containers rather than being bound by borders.

---

## 2. Colors & Surface Logic

The palette centers on a sophisticated interplay between **Soft Lavender (`primary`)** and **Vibrant Lime (`secondary`)**, set against a backdrop of muted, off-white neutrals.

### The "No-Line" Rule

To maintain a premium editorial feel, **1px solid borders are prohibited for sectioning.** Boundaries must be defined through:

- **Background Shifts:** Use `surface-container-low` for a hero section transitioning into `surface` for the body.
- **Tonal Transitions:** Creating soft zones of color to guide the eye without a hard "stop."

### Surface Hierarchy & Nesting

Think of the UI as physical layers of fine paper.

- **Surface Lowest (`#ffffff`):** Reserved for high-priority floating cards or modals.
- **Surface (`#faf9fd`):** The primary canvas.
- **Surface Container Low to Highest:** Use these to create "nested" depth. For instance, a list of services should sit in a `surface-container` (`#eeedf1`) to provide a soft, tactile container for the content.

### The Glass & Gradient Rule

To achieve a signature look, floating elements (like navigation bars or hovering action cards) should utilize **Glassmorphism**.

- **Implementation:** Use a semi-transparent `surface` color with a `backdrop-blur` of 12px-20px.
- **Gradients:** CTAs and hero backgrounds should utilize a subtle linear gradient from `primary` (`#644cb5`) to `primary_container` (`#a890fe`) at a 135-degree angle to add depth and "vibration" to the color.

---

## 3. Typography: The Editorial Contrast

The typography system is designed to convey both heritage (Serif) and innovation (Sans-Serif).

- **Display & Headline (Newsreader):** Use for large, emotive statements. The Newsreader serif provides an "established" feel. Use `display-lg` for hero statements with a negative letter-spacing of -0.02em to create a tighter, custom-type look.
- **Titles & Body (Manrope):** The Manrope sans-serif is clean and highly readable. It represents the "Digital" aspect of the agency.
- **Hierarchy Note:** Use `secondary` (Lime) for small, all-caps `label-md` tags to provide a "pop" of creative energy against the muted `on_surface_variant` text.

---

## 4. Elevation & Depth

We eschew traditional drop shadows in favor of **Tonal Layering**.

- **The Layering Principle:** Depth is achieved by stacking. Place a `surface-container-lowest` card on top of a `surface-container-low` section to create a soft lift.
- **Ambient Shadows:** If a shadow is required for a floating state, use a "Lavender Shadow": a large 32px blur, 0% spread, and 6% opacity using a color derived from `on_surface` mixed with a hint of `primary`.
- **The "Ghost Border" Fallback:** If accessibility requires a border, use `outline_variant` at **15% opacity**. Never use a 100% opaque border.
- **Organic Patterns:** Integrate subtle, line-art patterns (as seen in the reference) using the `primary_fixed` color at 10% opacity behind headline text to add texture without visual noise.

---

## 5. Components

### Buttons

- **Primary:** A gradient fill from `primary` to `primary_container`. Corner radius: `full` (pill-shaped) to lean into the "organic" feel.
- **Secondary:** Ghost style. No fill, `outline` at 20% opacity. Text color is `primary`.
- **Interaction:** On hover, the `secondary` (Lime) color should appear as a subtle 2px bottom glow.

### Cards

- **Rule:** Forbid divider lines.
- **Structure:** Use `spacing-6` (2rem) as the internal padding standard. Separate headers from body text using `spacing-3`. Use background shifts (`surface-container-low`) to define the card area.

### Input Fields

- **Style:** Minimalist. No border on three sides; only a 1px `outline_variant` bottom bar.
- **Focus State:** The bottom bar transitions to `secondary` (Lime) with a soft glow effect.

### Floating Signature Nav

- A "Glass" container (`surface` at 80% opacity + blur) with `rounded-xl`. It should appear to hover over content, allowing the "Organic Patterns" of the background to peek through.

---

## 6. Do's and Don'ts

### Do

- **Do** allow typography to overlap image containers slightly to break the "grid" feel.
- **Do** use `secondary_fixed` (Lime) sparingly as a "highlighter" for key words within a serif headline.
- **Do** use the `20` and `24` spacing tokens for section vertical margins to ensure a premium, airy feel.

### Don't

- **Don't** use pure black (`#000000`) for text. Use `on_surface` (`#1a1c1e`) to keep the palette soft.
- **Don't** use standard 4px or 8px corners. Stick to `md` (12px) and `xl` (24px) for a more modern, boutique aesthetic.
- **Don't** use a divider line to separate list items. Use a `0.5rem` background tint shift or simply vertical space.

---

## 7. Token Reference (Condensed)

| Role               | Token                      | Value                   |
| :----------------- | :------------------------- | :---------------------- |
| **Primary Accent** | `primary`                  | #644cb5 (Soft Lavender) |
| **Highlight**      | `secondary_container`      | #c6f346 (Vibrant Lime)  |
| **Base Canvas**    | `surface`                  | #faf9fd                 |
| **Card Elev.**     | `surface_container_lowest` | #ffffff                 |
| **Large Heading**  | `display-lg`               | Newsreader / 3.5rem     |
| **Body Copy**      | `body-lg`                  | Manrope / 1rem          |
| **Corner Radius**  | `xl`                       | 1.5rem                  |
