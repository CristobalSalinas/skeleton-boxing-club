# Design System Specification: Kinetic Noir

## 1. Overview & Creative North Star

**Creative North Star: "The Brutalist Ring"**

This design system rejects the "polite" UI of the modern web. It is built to mimic the atmosphere of a high-intensity boxing gym: dimly lit, high-stakes, and unapologetically raw. We move beyond generic templates by utilizing **Kinetic Asymmetry**—where elements feel like they are in mid-motion, leaning into the frame—and **High-Contrast Editorial** layouts.

The goal is to evoke the grit of a heavy bag session through deep tonal layering, sharp angles (0px radius), and a "Red-on-Black" hierarchy that commands immediate action. This is not just an interface; it is a digital adrenaline shot.

---

## 2. Colors

Our palette is rooted in the "void." We use deep blacks and desaturated grays to allow the **Primary Boxing Red** to hit with maximum impact.

### Surface Hierarchy & The "No-Line" Rule

To maintain a premium, editorial feel, **1px solid borders for sectioning are strictly prohibited.** Separation must be achieved through background shifts.

- **Base Layer:** Use `surface` (#131313) for the main background.
- **Sectioning:** Use `surface_container_low` (#1c1b1b) or `surface_container_lowest` (#0e0e0e) to define large content blocks.
- **Nesting:** Treat the UI as a series of physical plates. A `surface_container_high` card should sit atop a `surface_container` section to create a natural, "physical" lift.

### The Glass & Signature Texture Rule

- **Primary CTAs:** Do not use flat hex codes. Apply a subtle linear gradient from `primary` (#ffb3ac) to `primary_container` (#d32f2f) at a 135-degree angle to simulate the sheen of a leather boxing glove.
- **Overlays:** For navigation bars or floating modals, use `surface_container` with a `backdrop-filter: blur(20px)` at 85% opacity. This creates a "frosted obsidian" effect that feels custom and high-end.

---

## 3. Typography

We use typography as a structural element, not just for legibility.

- **Display & Headlines (`Space Grotesk`):** These are your "heavy hitters." Use `display-lg` for hero sections. The condensed, sharp nature of Space Grotesk should be set with tight letter-spacing (-0.05em) to convey bottled-up energy and aggression.
- **Body & Titles (`Inter`):** Inter provides the necessary "breathing room" and tactical clarity. It functions as the coach's voice—clear, authoritative, and functional.
- **Visual Hierarchy:** Headlines should always be `on_surface` (high contrast white/gray) or `primary_container` (red) to guide the eye through the "noise" of the gritty textures.

---

## 4. Elevation & Depth

In this system, "Elevation" does not mean "Drop Shadow." It means **Tonal Layering.**

- **The Layering Principle:** Depth is achieved by stacking surface tokens.
  - *Level 0:* `surface_dim` (The gym floor)
  - *Level 1:* `surface_container_low` (The ring mat)
  - *Level 2:* `surface_container_highest` (The athlete)
- **Ambient Shadows:** Standard shadows are banned. If an element must float, use a shadow with a `24px` blur, `0%` spread, and a color derived from `on_secondary_fixed_variant` at `6%` opacity. It should feel like a soft glow of light hitting a dark object, not a black smudge.
- **The "Ghost Border" Fallback:** If a layout requires a boundary for accessibility, use the `outline_variant` (#5b403d) at **15% opacity**. This creates a "whisper" of an edge that defines space without cluttering the visual field.

---

## 5. Components

### High-Impact Buttons

- **Primary:** `0px` border radius (sharp corners only). Background: Red gradient (`primary` to `primary_container`). Text: `on_primary_fixed` (all caps, bold).
- **Secondary:** Transparent background with a `Ghost Border` (1px `outline` at 20% opacity). On hover, fill with `surface_bright`.
- **States:** On press, the button should "sink" (scale 0.98) to provide tactile feedback.

### Narrative Cards

- **Construction:** Use `surface_container_high`.
- **The Rule:** No dividers. Separate the card header from the body using a `16` (4rem) vertical spacing unit or a subtle shift to `surface_container_highest` for the header background.
- **Imagery:** Cards should feature high-contrast, black-and-white photography with a `multiply` blend mode to let the background texture bleed through.

### Inputs & Fields

- **Style:** Underline-only or solid blocks. Avoid outlined boxes.
- **Active State:** The bottom border transforms from `outline_variant` to `primary_container` (Red) with a 2px thickness.
- **Error:** Use `error` (#ffb4ab) text with a `surface_container_lowest` background fill to make the error feel like an emergency alert.

### Kinetic Iconography

- Icons must be stroke-based, 2px weight, with sharp 90-degree joins. No rounded caps. Use `primary_container` for active icons to draw the eye.

---

## 6. Do's and Don'ts

### Do:

- **Use Asymmetry:** Place a large `display-lg` headline off-center, overlapping a high-contrast image.
- **Embrace the Dark:** Keep 90% of the UI in the `surface` and `surface_container` range.
- **Use Sharp Edges:** Every single component must have a `0px` radius. Roundness signals "softness," which is antithetical to this brand.

### Don't:

- **Don't use Dividers:** Never use a horizontal line to separate content. Use the spacing scale (`12` or `16`) to create "void-based" separation.
- **Don't use Soft Shadows:** Avoid the "Material Design" look. If it looks like a standard app, it has failed.
- **Don't use Color for Decoration:** Red (`#D32F2F`) is a weapon. Only use it for things that require immediate action or represent the "soul" of the brand (logos, CTAs, active states).
- **Don't use Full Opacity Borders:** High-contrast borders break the "Noir" immersion. Stick to the "Ghost Border" rule.
