# Design-system-guide

# Understanding and Building a Comprehensive Design Token System

A design token system provides a single source of truth for design decisions, transforming abstract design concepts into concrete, usable data that can be consumed by various platforms and tools. It creates a structured, hierarchical approach to defining and managing visual attributes, ensuring consistency, scalability, and maintainability across all products.

## The Design Token Hierarchy

The image you provided effectively illustrates this hierarchy:

* **Raw Value:** The most basic, literal representation (e.g., `#FFDF38`).
* **Primitive (Global Constant):** A human-readable name for a raw value (e.g., `yellow-100`).
* **Semantic:** Assigns meaning or purpose to a value (e.g., `color-text-secondary`).
* **Component:** Specifies usage within a particular UI component (e.g., `color-button-text-secondary-active`).
* **Computational:** Values derived from calculations (e.g., `"calc({{spacing-base}} * 1.5)"`).
* **Adaptive:** Defines how a value changes based on context (e.g., light vs. dark mode).

This hierarchical approach promotes:

* **Consistency:** Standardized design choices across all products.
* **Maintainability:** Easier updates and modifications from a central point.
* **Scalability:** Supports growth without loss of control.
* **Flexibility:** Adapts to different themes, platforms, and contexts.
* **Collaboration:** Provides a shared language for designers and developers.

---

## I. Primitive Tokens (Foundational)

**Purpose:** These are the **absolute base values** of your design system. They are raw, unopinionated, and define the fundamental building blocks (e.g., specific shades of a color, fixed pixel values for spacing). They are typically context-agnostic.

**Use Case:** To establish the **core constraints and options** of your design. They are rarely used directly in UI code but serve as the source for all higher-level tokens. Think of them as the atoms of your design.

### **Structure:** `{property-type}-{value-descriptor}`

### **Property Types & Examples with Granular Use Cases:**

* **`color-` (Raw Hues/Grayscale)**
    * **Description:** Specific hexadecimal color codes for a brand's palette or a grayscale ramp.
    * `color-red-50`: `#FFF5F5`
        * **Use Case:** The lightest tint of red, potentially used for very subtle background highlights in success/error messages.
    * `color-red-100`: `#FFE5E5`
        * **Use Case:** A light tint of red, suitable for alert backgrounds or gentle warnings.
    * `color-red-900`: `7F0000`
        * **Use Case:** The deepest, most saturated red, often for critical errors or bold accents.
    * `color-grey-50`: `#F8F8F8`
        * **Use Case:** The lightest grey, ideal for subtle background shades or dividers.
    * `color-grey-900`: `#1A1A1A`
        * **Use Case:** The darkest grey, often used for primary body text or strong backgrounds in light mode.
    * `color-black`: `#000000`
        * **Use Case:** Pure black, for very deep backgrounds or specific text elements.
    * `color-white`: `#FFFFFF`
        * **Use Case:** Pure white, for primary backgrounds or inverted text.

* **`spacing-` (Atomic Units)**
    * **Description:** Fixed pixel or rem values for a consistent spacing scale (e.g., multiples of 4px or 8px).
    * `spacing-xxs`: `4px`
        * **Use Case:** Tiny gaps, such as between an icon and text within a small button.
    * `spacing-xs`: `8px`
        * **Use Case:** Small internal padding, like for tags or small buttons.
    * `spacing-sm`: `12px`
        * **Use Case:** Moderate padding, or small gaps between related elements.
    * `spacing-md`: `16px`
        * **Use Case:** Standard padding for forms, cards, or main content blocks.
    * `spacing-lg`: `24px`
        * **Use Case:** Larger gaps between distinct sections or components.
    * `spacing-xl`: `32px`
        * **Use Case:** Substantial spacing for major sections or large component gaps.
    * `spacing-xxl`: `48px`
        * **Use Case:** Very large spacing, often for vertical separation between hero sections.

* **`font-size-` (Base Sizes)**
    * **Description:** Raw pixel or rem values for a typographic scale.
    * `font-size-xxs`: `10px`
        * **Use Case:** The absolute smallest font size, suitable for footnotes or legal disclaimers.
    * `font-size-xs`: `12px`
        * **Use Case:** Small text, like captions or secondary labels.
    * `font-size-sm`: `14px`
        * **Use Case:** Standard body text size for good readability.
    * `font-size-md`: `16px`
        * **Use Case:** Default browser font size, often for primary body text.
    * `font-size-lg`: `18px`
        * **Use Case:** Slightly larger text for emphasis or subheadings.
    * `font-size-xl`: `20px`
        * **Use Case:** Smaller section titles or large paragraph openers.
    * `font-size-xxl`: `24px`
        * **Use Case:** Moderate heading sizes (e.g., H3).
    * `font-size-xxxl`: `32px`
        * **Use Case:** Large heading sizes (e.g., H2).
    * `font-size-xxxxl`: `48px`
        * **Use Case:** Extra-large heading sizes (e.g., H1 or display text).

* **`font-family-` (Specific Font Stacks)**
    * **Description:** Raw CSS font family stacks.
    * `font-family-sans`: `"Inter", sans-serif`
        * **Use Case:** The default typeface for most UI elements and body text.
    * `font-family-serif`: `"Georgia", serif`
        * **Use Case:** An alternative typeface for specific branding or editorial content.
    * `font-family-mono`: `"Fira Code", monospace`
        * **Use Case:** A monospace font specifically for code snippets or technical text.

* **`font-weight-` (Numeric or Descriptive)**
    * **Description:** Numeric or descriptive values for font boldness.
    * `font-weight-light`: `300`
        * **Use Case:** Thin text styles for subtle emphasis or modern aesthetics.
    * `font-weight-normal`: `400`
        * **Use Case:** The standard weight for most body text.
    * `font-weight-medium`: `500`
        * **Use Case:** Slightly bolder text, often for interactive elements like buttons.
    * `font-weight-semibold`: `600`
        * **Use Case:** A distinctly bolder weight, suitable for strong emphasis or section titles.
    * `font-weight-bold`: `700`
        * **Use Case:** The heaviest weight, commonly used for main headings and strong calls to action.

* **`line-height-` (Unitless Ratios)**
    * **Description:** Unitless ratios for text line heights, providing optimal readability.
    * `line-height-tight`: `1.2`
        * **Use Case:** Tighter line spacing, often for large headings to prevent awkward gaps.
    * `line-height-normal`: `1.5`
        * **Use Case:** Standard line spacing for body text, ensuring readability.
    * `line-height-loose`: `1.8`
        * **Use Case:** Looser line spacing, potentially for specific content blocks or quotes.

* **`letter-spacing-` (Absolute Units)**
    * **Description:** Raw pixel, em, or rem values for the spacing between characters.
    * `letter-spacing-tight`: `-0.01em`
        * **Use Case:** Slightly reduced letter spacing, sometimes used for all caps headings.
    * `letter-spacing-normal`: `0em`
        * **Use Case:** Standard letter spacing, no adjustment.
    * `letter-spacing-wide`: `0.05em`
        * **Use Case:** Increased letter spacing, used for decorative text or tracking.

* **`border-radius-` (Corner Roundness)**
    * **Description:** Fixed pixel or rem values for the roundness of corners.
    * `border-radius-none`: `0px`
        * **Use Case:** Sharp, square corners for specific UI elements or designs.
    * `border-radius-xs`: `2px`
        * **Use Case:** Very subtle rounding, barely noticeable.
    * `border-radius-sm`: `4px`
        * **Use Case:** Small, gentle rounding for buttons or input fields.
    * `border-radius-md`: `8px`
        * **Use Case:** Moderate rounding for cards or larger containers.
    * `border-radius-lg`: `12px`
        * **Use Case:** More pronounced rounding for distinct sections or elements.
    * `border-radius-xl`: `16px`
        * **Use Case:** Significant rounding, giving a soft, pill-like appearance.
    * `border-radius-full`: `9999px` (or `50%` for circles)
        * **Use Case:** Perfect circles (e.g., avatars) or pill-shaped buttons/tags.

* **`border-width-` (Thickness)**
    * **Description:** Fixed pixel values for border thickness.
    * `border-width-none`: `0px`
        * **Use Case:** Explicitly removing a border.
    * `border-width-sm`: `1px`
        * **Use Case:** Thin borders for inputs, dividers, or subtle outlines.
    * `border-width-md`: `2px`
        * **Use Case:** Medium borders, often for focus states or stronger divisions.
    * `border-width-lg`: `4px`
        * **Use Case:** Thick borders, used for emphasis or decorative purposes.

* **`opacity-` (Transparency Values)**
    * **Description:** Numeric values (0-1) for transparency.
    * `opacity-0`: `0`
        * **Use Case:** Completely transparent (invisible) elements.
    * `opacity-25`: `0.25`
        * **Use Case:** A quarter transparent, for very subtle overlays or disabled states.
    * `opacity-50`: `0.5`
        * **Use Case:** Half transparent, common for modal backdrops or semi-transparent backgrounds.
    * `opacity-75`: `0.75`
        * **Use Case:** Three-quarters transparent, for elements that need to show content underneath but retain some prominence.
    * `opacity-100`: `1`
        * **Use Case:** Fully opaque (solid) elements.

* **`shadow-` (Individual Shadow Components)**
    * **Description:** Raw values for individual shadow properties (offset X/Y, blur, spread, color).
    * `shadow-offset-x-sm`: `0px`
        * **Use Case:** No horizontal offset for a shadow.
    * `shadow-offset-y-sm`: `2px`
        * **Use Case:** A small vertical offset for a shadow, giving a slight lift.
    * `shadow-blur-sm`: `4px`
        * **Use Case:** A small blur radius for a crisp, defined shadow.
    * `shadow-spread-sm`: `0px`
        * **Use Case:** No spread for a shadow, maintaining its original size.
    * `shadow-color-sm`: `rgba(0,0,0,0.1)`
        * **Use Case:** A light, semi-transparent black for subtle shadows in light mode.

* **`z-index-` (Stacking Contexts)**
    * **Description:** Numeric values for z-index, controlling element stacking order.
    * `z-index-base`: `1`
        * **Use Case:** The default stacking order for most elements on the page.
    * `z-index-dropdown`: `100`
        * **Use Case:** Ensuring dropdown menus appear above standard content.
    * `z-index-sticky`: `1000`
        * **Use Case:** For sticky headers or footers that remain visible while scrolling.
    * `z-index-fixed`: `1010`
        * **Use Case:** For fixed position elements, ensuring they are always on top of sticky elements.
    * `z-index-overlay`: `1020`
        * **Use Case:** For semi-transparent backgrounds behind modals or side panels.
    * `z-index-modal`: `1030`
        * **Use Case:** For modal dialogs, ensuring they appear on top of everything else.

* **`breakpoint-` (Responsive Breakpoints)**
    * **Description:** Pixel values at which layout or styling changes for responsiveness.
    * `breakpoint-sm`: `640px`
        * **Use Case:** The breakpoint for small screens, often mobile landscape.
    * `breakpoint-md`: `768px`
        * **Use Case:** The breakpoint for medium screens, typically tablets in portrait.
    * `breakpoint-lg`: `1024px`
        * **Use Case:** The breakpoint for large screens, often the start of desktop layouts.
    * `breakpoint-xl`: `1280px`
        * **Use Case:** For extra-large screens, potentially for wider desktop experiences.
    * `breakpoint-xxl`: `1536px`
        * **Use Case:** For very large screens, catering to ultra-wide displays.

* **`duration-` (Animation/Transition Times)**
    * **Description:** Time values (ms or s) for animations and transitions.
    * `duration-shortest`: `50ms`
        * **Use Case:** Extremely fast feedback, like a ripple effect on a click.
    * `duration-short`: `100ms`
        * **Use Case:** Quick transitions for hover states or small changes.
    * `duration-medium`: `200ms`
        * **Use Case:** Standard transition speed for most UI interactions.
    * `duration-long`: `300ms`
        * **Use Case:** Slower transitions for more deliberate feedback or content changes.
    * `duration-longest`: `500ms`
        * **Use Case:** Long, graceful animations for complex state changes or page transitions.

* **`easing-` (Animation Timing Functions)**
    * **Description:** CSS timing functions for animation acceleration/deceleration.
    * `easing-linear`: `linear`
        * **Use Case:** Constant speed animation, suitable for progress bars.
    * `easing-ease-in`: `ease-in`
        * **Use Case:** Animation that starts slow and speeds up, for elements entering the screen.
    * `easing-ease-out`: `ease-out`
        * **Use Case:** Animation that starts fast and slows down, for elements exiting the screen.
    * `easing-ease-in-out`: `ease-in-out`
        * **Use Case:** Animation that starts slow, speeds up, and ends slow, ideal for most UI transitions.

* **`size-` (Generic Dimensions)**
    * **Description:** Fixed pixel or rem values for common component dimensions (e.g., icon sizes, avatar sizes).
    * `size-icon-sm`: `spacing-md` (`16px`)
        * **Use Case:** Standard size for small icons in buttons or list items.
    * `size-icon-md`: `spacing-lg` (`24px`)
        * **Use Case:** Standard size for medium icons, common in navigation or larger buttons.
    * `size-avatar-sm`: `spacing-xl` (`32px`)
        * **Use Case:** Standard size for small user avatars.
    * `size-avatar-md`: `spacing-xxl` (`48px`)
        * **Use Case:** Standard size for medium user avatars, often in profiles or comments.

---

## II. Semantic Tokens (Meaning & Role)

**Purpose:** These tokens translate primitive values into **meaningful design choices**. They answer "what is this color/spacing *for*?" and provide a layer of abstraction. Their names are context-agnostic, but their **values are often where contextual adaptation is defined**.

**Use Case:** To define a **shared vocabulary** between designers and developers. They promote consistency by ensuring elements with the same "purpose" share the same underlying token. They also make system-wide changes easier.

### **Structure:** `{property-type}-{category}-{sub-category/purpose}`

### **Property Types & Examples with Granular Use Cases:**

* **`color-`**
    * **Brand/Core Colors (Often references Primitive `color-` tokens directly)**
        * `color-brand-primary`: `color-blue-600`
            * **Description:** The dominant color representing your brand.
            * **Use Case:** Applied to primary calls to action (e.g., "Submit" button background), prominent branding elements like logos, or key interactive states.
        * `color-brand-secondary`: `color-teal-500`
            * **Description:** A complementary color to the primary brand color.
            * **Use Case:** Used for secondary actions, supporting brand elements, or differentiation in charts.
        * `color-brand-accent`: `color-pink-400`
            * **Description:** A vibrant, specific color used for emphasis or small highlights.
            * **Use Case:** Notification dots, small icons indicating new features, or progress indicators.
    * **Text Colors**
        * `color-text-primary`: `color-grey-900`
            * **Description:** Default color for main body text.
            * **Use Case:** All standard paragraphs, general labels, and primary content within components.
        * `color-text-secondary`: `color-grey-700`
            * **Description:** Color for less emphasized text.
            * **Use Case:** Subheadings, helper text below form fields, captions, meta-information like timestamps.
        * `color-text-tertiary`: `color-grey-500`
            * **Description:** Color for very subtle or disabled text.
            * **Use Case:** Placeholder text in input fields, copyright notices, or disabled states of text.
        * `color-text-inverted`: `color-white`
            * **Description:** Text color suitable for dark backgrounds.
            * **Use Case:** Text labels on primary (dark) buttons, text within dark headers or footers, text overlaying images.
        * `color-text-error`: `color-red-600`
            * **Description:** Specific color for error messages.
            * **Use Case:** Displaying validation errors under form fields, error states on icons, or warning messages.
        * `color-text-success`: `color-green-600`
            * **Description:** Specific color for success messages.
            * **Use Case:** Confirming successful actions, displaying positive status messages.
    * **Background Colors**
        * `color-background-page`: `color-grey-50`
            * **Description:** The overarching background color for the entire page/view.
            * **Use Case:** The main canvas color of your application, filling the entire viewport.
        * `color-background-primary`: `color-white`
            * **Description:** Primary background color for distinct content areas or prominent components.
            * **Use Case:** Backgrounds of cards, main content panels, or primary sections that need to stand out.
        * `color-background-secondary`: `color-grey-100`
            * **Description:** A secondary background color for supporting elements or sub-sections.
            * **Use Case:** Backgrounds of sidebars, distinct header/footer sections within a component, or alternate row shading in tables.
        * `color-background-overlay`: `color-black` (with `opacity-50`)
            * **Description:** A semi-transparent background color for elements that dim content underneath.
            * **Use Case:** The backdrop behind modals, side sheets, or full-screen menus.
        * `color-background-surface`: `color-white`
            * **Description:** Generic background color for container elements that appear "on top" of other backgrounds.
            * **Use Case:** Backgrounds of dropdown menus, tooltips, popovers, or default input fields.
        * `color-background-error`: `color-red-50`
            * **Description:** Background color for error states or messages.
            * **Use Case:** Light red background for an entire error alert component.
        * `color-background-success`: `color-green-50`
            * **Description:** Background color for success states or messages.
            * **Use Case:** Light green background for a success notification or banner.
    * **Border Colors**
        * `color-border-default`: `color-grey-300`
            * **Description:** Standard color for general borders.
            * **Use Case:** Borders of input fields, dividers between list items, table cell borders.
        * `color-border-strong`: `color-grey-500`
            * **Description:** A darker border color for emphasis or separation.
            * **Use Case:** Stronger borders around grouped form fields, or primary button outlines.
        * `color-border-focus`: `color-blue-400`
            * **Description:** Color for borders when an element is in a focused state.
            * **Use Case:** Outline for input fields, buttons, or links when they receive keyboard focus.
        * `color-border-error`: `color-red-500`
            * **Description:** Color for borders indicating an error.
            * **Use Case:** Red outline around invalid form fields.
    * **Icon Colors**
        * `color-icon-default`: `color-grey-700`
            * **Description:** Default color for standard icons.
            * **Use Case:** Most general-purpose icons in navigation, lists, or static content.
        * `color-icon-active`: `color-blue-500`
            * **Description:** Color for icons in an active or selected state.
            * **Use Case:** A selected tab icon, a "liked" heart icon.
        * `color-icon-disabled`: `color-grey-400`
            * **Description:** Color for disabled icons.
            * **Use Case:** Icons representing unavailable actions or greyed-out features.

* **`spacing-`**
    * **Stacking (Vertical)**
        * `spacing-stack-xxs`: `spacing-xs` (`8px`)
            * **Description:** Very small vertical space between stacked elements.
            * **Use Case:** Tight spacing between lines in a compact list, or between two very closely related text elements.
        * `spacing-stack-md`: `spacing-md` (`16px`)
            * **Description:** Standard vertical space between stacked elements.
            * **Use Case:** Separating paragraphs, common vertical gaps between form fields or list items.
    * **Inline (Horizontal)**
        * `spacing-inline-xxs`: `spacing-xxs` (`4px`)
            * **Description:** Very small horizontal space between inline elements.
            * **Use Case:** Tiny gap between an icon and its corresponding text label within a button or menu item.
        * `spacing-inline-md`: `spacing-md` (`16px`)
            * **Description:** Standard horizontal space between inline elements.
            * **Use Case:** Spacing between two separate inline buttons, or between input fields in a horizontal layout.
    * **Component Padding/Margin**
        * `spacing-container-padding-sm`: `spacing-md` (`16px`)
            * **Description:** Standard internal padding for smaller containers or components.
            * **Use Case:** Padding within alerts, small modals, or compact card components.
        * `spacing-container-padding-md`: `spacing-lg` (`24px`)
            * **Description:** Standard internal padding for larger containers or components.
            * **Use Case:** Padding within larger cards, full-page sections, or prominent panels.

* **`font-size-` (Typographic Scale)**
    * `font-size-heading-xxl`: `font-size-xxxxl` (`48px`)
        * **Description:** Font size for a very large heading (e.g., H1 on a hero section).
        * **Use Case:** Main page titles, prominent marketing headlines, or large display text.
    * `font-size-heading-md`: `font-size-xl` (`20px`)
        * **Description:** Font size for a medium-sized heading (e.g., H3 or H4).
        * **Use Case:** Section titles within a page, or bold subheadings.
    * `font-size-body-md`: `font-size-sm` (`14px`)
        * **Description:** Standard font size for main body text.
        * **Use Case:** All primary paragraph text, form labels, and general UI text.
    * `font-size-caption`: `font-size-xxs` (`10px`)
        * **Description:** Smallest font size for legal text or metadata.
        * **Use Case:** Copyright notices, timestamps on comments, very fine print, or small disclaimers.

* **`font-family-`**
    * `font-family-body`: `font-family-sans`
        * **Description:** Default font family for most text content.
        * **Use Case:** Applied to the `body` element or a base text class for all paragraphs, lists, and general UI text.
    * `font-family-heading`: `font-family-sans`
        * **Description:** Font family for headings.
        * **Use Case:** Applied to all heading elements (H1-H6) to ensure consistent brand typography for titles.
    * `font-family-code`: `font-family-mono`
        * **Description:** Font family for code snippets or technical text.
        * **Use Case:** Applied to `<pre>` or `<code>` tags for monospaced code display.

* **`font-weight-`**
    * `font-weight-heading`: `font-weight-bold`
        * **Description:** Standard font weight for all headings.
        * **Use Case:** Applying a consistent boldness to all levels of titles, from H1 to H6.
    * `font-weight-body`: `font-weight-normal`
        * **Description:** Standard font weight for body text.
        * **Use Case:** The default `font-weight` for all paragraph text and general content.
    * `font-weight-accent`: `font-weight-semibold`
        * **Description:** A slightly bolder weight for emphasizing certain text.
        * **Use Case:** Highlighting key phrases, sub-labels, or interactive elements like buttons.

* **`line-height-`**
    * `line-height-text`: `line-height-normal`
        * **Description:** Standard line height for general text.
        * **Use Case:** Applying optimal line spacing for readability in paragraphs and long-form content.
    * `line-height-heading`: `line-height-tight`
        * **Description:** Tighter line height for headings.
        * **Use Case:** Used for titles to prevent excessive vertical spacing and keep multi-line headings visually cohesive.

* **`letter-spacing-`**
    * `letter-spacing-heading`: `letter-spacing-tight`
        * **Description:** Standard letter spacing for headings.
        * **Use Case:** Used for all heading elements to slightly reduce spacing between characters for a polished look.
    * `letter-spacing-body`: `letter-spacing-normal`
        * **Description:** Standard letter spacing for body text.
        * **Use Case:** The default letter spacing for all regular text content, indicating no specific adjustment.

* **`border-radius-`**
    * `border-radius-component`: `border-radius-sm`
        * **Description:** Default border-radius for general UI components.
        * **Use Case:** Applied to the corners of standard buttons, input fields, and tags.
    * `border-radius-input`: `border-radius-md`
        * **Description:** Specific border-radius for input fields, often slightly more rounded.
        * **Use Case:** Applied to text inputs, textareas, and select elements.
    * `border-radius-card`: `border-radius-lg`
        * **Description:** Standard border-radius for card components.
        * **Use Case:** Applied to the corners of container cards, panels, or larger content blocks.

* **`border-width-`**
    * `border-width-component`: `border-width-sm`
        * **Description:** Default border width for interactive components.
        * **Use Case:** Used for the default border of outline buttons, input fields, or toggles.
    * `border-width-divider`: `border-width-sm`
        * **Description:** Standard border width for divider lines.
        * **Use Case:** Applied to horizontal or vertical rule lines separating content.

* **`shadow-` (Combined Shadows for common elevations)**
    * `shadow-elevation-1`: `0px 2px 4px rgba(0,0,0,0.1)` (or references to primitive shadow components)
        * **Description:** A subtle shadow for elements that appear slightly raised.
        * **Use Case:** Cards, subtle pop-ups, small floating elements like notification badges.
    * `shadow-elevation-2`: `0px 4px 8px rgba(0,0,0,0.15)`
        * **Description:** A more pronounced shadow for elements that need to stand out more.
        * **Use Case:** Larger cards on a busy background, or slightly elevated buttons.
    * `shadow-tooltip`: `0px 2px 8px rgba(0,0,0,0.2)`
        * **Description:** A specific shadow for tooltips or small floating elements.
        * **Use Case:** Applied to tooltip popups or small contextual menus to give them clear visual separation.
    * `shadow-dialog`: `0px 8px 24px rgba(0,0,0,0.25)`
        * **Description:** A strong, deep shadow for prominent, overlapping elements.
        * **Use Case:** Applied to modal dialogs, large dropdowns, or full-screen overlays to signify significant depth.

---

## III. Contextual/Adaptive Tokens (Theming/Platform Adaptation)

**Purpose:** These tokens are where **contextual logic is applied**. They take a semantic token's meaning and resolve it to a specific value based on the current context (e.g., light theme, dark theme, specific platform, high contrast). Their names are the same as semantic tokens, but their *definitions* contain the conditional logic.

**Use Case:** To allow the entire UI to **adapt its appearance** automatically based on user preferences or environment. This is crucial for supporting features like dark mode, different brand themes, or platform-specific styling without duplicating component code.

### **Implementation:** This is often achieved through a nested object structure or specific token tools that allow defining `modes` or `themes`.

### **Examples with Granular Use Cases:**

1.  **Theme-Based (Light/Dark Mode)**

    * **`color-text-primary`**
        * `light`: `color-grey-900`
        * `dark`: `color-white`
        * **Description:** The primary text color, whose actual hex value changes per theme.
        * **Use Case:** When the system switches to `light` mode, all primary text (e.g., paragraph content) uses `color-grey-900`. When it's `dark` mode, it automatically becomes `color-white`, ensuring readability on different backgrounds without a code change in the component.

    * **`color-text-secondary`**
        * `light`: `color-grey-700`
        * `dark`: `color-grey-300`
        * **Description:** The secondary text color, adapting to theme.
        * **Use Case:** Caption text, helper text, or subtle labels will appear as a medium grey in light mode and a lighter grey in dark mode.

    * **`color-background-page`**
        * `light`: `color-white`
        * `dark`: `color-black`
        * **Description:** The page background color that adapts to the theme.
        * **Use Case:** The entire application background visually shifts between a pure white or pure black canvas based on the active theme setting, providing a comfortable viewing experience.

    * **`color-background-surface`**
        * `light`: `color-white`
        * `dark`: `color-grey-900`
        * **Description:** Generic background color for container elements that appear "on top," adapting to theme.
        * **Use Case:** Cards, modals, and dropdowns will have a white background in light mode, but a very dark grey background in dark mode, maintaining consistency with their 'surface' semantic role.

    * **`color-brand-primary`** (Often remains the same, but its *usage* in other contextual tokens might adapt)
        * `light`: `color-blue-600`
        * `dark`: `color-blue-500` (or `color-blue-400` if the brand dictates a lighter version in dark mode)
        * **Description:** The brand's primary color, which might subtly adapt or remain constant per theme for optimal visibility.
        * **Use Case:** The core brand blue might remain consistent, but if it's too dark on a very dark background, this token allows it to resolve to a slightly lighter blue in dark mode for better contrast and accessibility without changing the fundamental brand color.

    * **`color-border-default`**
        * `light`: `color-grey-300`
        * `dark`: `color-grey-700`
        * **Description:** The standard border color, adapting to theme.
        * **Use Case:** Input fields and dividers will have a light grey border in light mode and a darker grey border in dark mode, ensuring they are visible and appropriate for the background.

    * **`shadow-elevation-1`**
        * `light`: `0px 2px 4px rgba(0,0,0,0.1)` (references opaque black)
        * `dark`: `0px 2px 4px rgba(255,255,255,0.05)` (references subtle white for dark shadows)
        * **Description:** A subtle shadow whose color or opacity changes to be appropriate for the current theme's background.
        * **Use Case:** Ensuring that lifted elements (like cards) still appear elevated in both light and dark modes, with shadow colors that blend appropriately without causing visual harshness or 'muddying' the dark theme.

2.  **Platform-Based (Example for Spacing if different on iOS/Android)**

    * **`spacing-container-padding-md`**
        * `web`: `spacing-lg` (`24px`)
        * `ios`: `spacing-xl` (`32px`)
        * `android`: `spacing-lg` (`24px`)
        * **Description:** Padding for containers that might differ slightly based on the platform.
        * **Use Case:** A card component might use `spacing-container-padding-md`. On a web browser, it would have 24px padding, but on an iOS native app, it might automatically get 32px padding to match typical iOS human interface guidelines, while Android might stick to 24px for consistency with its design principles.

---

## IV. Component Tokens (Specific Component Styling)

**Purpose:** These tokens define the **final, specific styling** for individual UI components. They **always reference semantic or contextual tokens** (never primitives directly) to ensure consistency and theme adaptability.

**Use Case:** To apply design decisions directly to components in your UI library or application code. This is the layer that developers consume directly. Changes at higher levels (primitive, semantic, contextual) cascade down, making component updates efficient.

### **Structure:** `{property-type}-{component}-{part}-{variant}-{state}` (Most robust and recommended)

### **Property Types & Examples with Granular Use Cases:**

* **`color-`**
    * **Button**
        * `color-button-background-primary-default`: `color-brand-primary`
            * **Description:** Default background color for a primary button.
            * **Use Case:** Applied to the `background-color` property of a primary button component when it's in its normal, un-interacted state, making it visually prominent.
        * `color-button-background-primary-hover`: `darken(color-brand-primary, 10%)`
            * **Description:** Background color for a primary button when hovered.
            * **Use Case:** Used in CSS `:hover` states or component logic to provide visual feedback when a user's mouse hovers over the primary button, indicating interactivity.
        * `color-button-background-primary-active`: `color-blue-800`
            * **Description:** Background color for a primary button when actively pressed.
            * **Use Case:** Applied in CSS `:active` or JavaScript `onMouseDown` states for primary buttons, indicating a direct user interaction.
        * `color-button-text-primary-default`: `color-text-inverted`
            * **Description:** Default text color for a primary button.
            * **Use Case:** Applied to the `color` property of the text label inside a primary button to ensure high contrast and readability against the button's background.
        * `color-button-background-secondary-default`: `color-background-surface`
            * **Description:** Default background color for a secondary (outline or ghost) button.
            * **Use Case:** Applied as the `background-color` for secondary style buttons, making them less prominent than primary ones, often for alternative actions.
        * `color-button-border-secondary-default`: `color-border-default`
            * **Description:** Default border color for a secondary button.
            * **Use Case:** Applied to the `border-color` of secondary buttons to give them an outlined appearance that complements their transparent background.
        * `color-button-text-secondary-default`: `color-text-primary`
            * **Description:** Default text color for a secondary button.
            * **Use Case:** Applied to the `color` property of the text label inside a secondary button, ensuring readability against the `color-background-surface`.
    * **Input Field**
        * `color-input-background-default`: `color-background-surface`
            * **Description:** Default background color for an input field.
            * **Use Case:** Applied to the `background-color` of standard text input fields, textareas, or select elements, providing a consistent input area.
        * `color-input-border-default`: `color-border-default`
            * **Description:** Default border color for an input field.
            * **Use Case:** Applied to the `border-color` of standard input fields when they are not focused or in an error state, defining their boundary.
        * `color-input-border-focus`: `color-border-focus`
            * **Description:** Border color for an input field when it receives focus.
            * **Use Case:** Applied to the `border-color` of input fields when they are active (e.g., on `focus` event), providing a strong visual indicator for user interaction.
        * `color-input-text-default`: `color-text-primary`
            * **Description:** Default text color within an input field.
            * **Use Case:** Applied to the `color` of user-typed text in input fields, ensuring it is clearly visible.
        * `color-input-placeholder-default`: `color-text-tertiary`
            * **Description:** Default color for placeholder text in an input field.
            * **Use Case:** Applied to the `color` of `::placeholder` pseudo-elements in input fields, making instructional text less prominent than user input.
    * **Card**
        * `color-card-background-default`: `color-background-surface`
            * **Description:** Default background color for a card component.
            * **Use Case:** Applied to the `background-color` of any standard card element, providing a distinct background for grouped content.
        * `color-card-border-default`: `color-border-default`
            * **Description:** Default border color for a card component.
            * **Use Case:** Applied to the `border-color` of a card for subtle separation from the page background, if a border is desired.
        * `color-card-header-background`: `color-background-secondary`
            * **Description:** Background color for the header section of a card.
            * **Use Case:** Applied to the `background-color` of a `<div>` or `<header>` element within a card that serves as its header, distinguishing it from the main card body.
    * **Link**
        * `color-link-default`: `color-blue-600`
            * **Description:** Default color for interactive text links.
            * **Use Case:** Applied to the `color` property of standard `<a>` tags for clickable text, making them visually distinct from regular text.
        * `color-link-hover`: `color-blue-700`
            * **Description:** Color for interactive text links when hovered.
            * **Use Case:** Used in CSS `:hover` states for links, providing visual feedback when the user's mouse is over them.
        * `color-link-visited`: `color-purple-600`
            * **Description:** Color for interactive text links that have been visited.
            * **Use Case:** Used in CSS `:visited` states for links to indicate previously accessed content, improving user navigation.

* **`spacing-`**
    * **Button**
        * `spacing-button-padding-x-sm`: `spacing-md`
            * **Description:** Horizontal padding for small-sized buttons.
            * **Use Case:** Applied as `padding-left` and `padding-right` for small button components, controlling their width and clickable area.
        * `spacing-button-padding-y-sm`: `spacing-xs`
            * **Description:** Vertical padding for small-sized buttons.
            * **Use Case:** Applied as `padding-top` and `padding-bottom` for small button components, controlling their height.
        * `spacing-button-gap-icon-text`: `spacing-xxs`
            * **Description:** Space between an icon and text within a button.
            * **Use Case:** Applied as `margin-right` to an icon element when positioned directly before a text label in a button, ensuring proper visual separation.
    * **Card**
        * `spacing-card-padding-default`: `spacing-lg`
            * **Description:** Default internal padding for a card.
            * **Use Case:** Applied as `padding` to the main content area of a card component to create internal breathing room around its contents.
    * **List Item**
        * `spacing-list-item-height`: `spacing-xxl`
            * **Description:** Fixed height for standard list items.
            * **Use Case:** Applied as `height` or `min-height` to individual list items for consistent vertical rhythm and touch target size, especially in menus or directories.

* **`font-size-`**
    * **Button**
        * `font-size-button-text-sm`: `font-size-body-sm`
            * **Description:** Font size for text inside a small-sized button.
            * **Use Case:** Applied to the `font-size` of labels within small button components, ensuring readability at smaller sizes.
        * `font-size-button-text-md`: `font-size-body-md`
            * **Description:** Font size for text inside a medium-sized button.
            * **Use Case:** Applied to the `font-size` of labels within standard button components, providing optimal readability for most buttons.
    * **Input Field**
        * `font-size-input-text`: `font-size-body-md`
            * **Description:** Font size for text within an input field.
            * **Use Case:** Applied to the `font-size` of user input and placeholder text in text input fields, matching standard body text size.

* **`font-family-`**
    * **Button**
        * `font-family-button-text`: `font-family-body`
            * **Description:** Font family for text within buttons.
            * **Use Case:** Ensures that all button text consistently uses the standard body font family, maintaining typographic harmony.
    * **Heading**
        * `font-family-heading`: `font-family-heading` (referencing semantic)
            * **Description:** Font family for component-specific headings.
            * **Use Case:** Applied to titles within specific components (e.g., modal headers, card titles) to ensure consistent heading typography that aligns with the overall system.

* **`font-weight-`**
    * **Button**
        * `font-weight-button-text`: `font-weight-semibold`
            * **Description:** Font weight for text inside buttons.
            * **Use Case:** Applied to the `font-weight` of button labels for a consistent level of emphasis, making them stand out as interactive elements.
    * **Heading**
        * `font-weight-heading-h1`: `font-weight-bold`
            * **Description:** Font weight for a component's main heading (H1).
            * **Use Case:** Applied to the most prominent title within a component (e.g., a large card title or a modal title) to establish strong visual hierarchy.

* **`border-radius-`**
    * **Button**
        * `border-radius-button-default`: `border-radius-md`
            * **Description:** Default corner roundness for buttons.
            * **Use Case:** Applied to the `border-radius` of all standard button components for consistent visual styling, giving them a slightly soft appearance.
    * **Card**
        * `border-radius-card-default`: `border-radius-lg`
            * **Description:** Default corner roundness for card components.
            * **Use Case:** Applied to the `border-radius` of all card components, giving them a consistent rounded appearance that often signifies discrete content blocks.

* **`border-width-`**
    * **Input Field**
        * `border-width-input-default`: `border-width-sm`
            * **Description:** Default border width for an input field.
            * **Use Case:** Applied to the `border-width` of standard input fields when not focused or in an error state, providing a subtle visual boundary.
        * `border-width-input-focus`: `border-width-md`
            * **Description:** Border width for an input field when it receives focus.
            * **Use Case:** Applied to the `border-width` of input fields on focus, often to make the outline more prominent and visually guide the user.

* **`shadow-`**
    * **Card**
        * `shadow-card-elevation`: `shadow-elevation-1`
            * **Description:** The specific shadow applied to a card component.
            * **Use Case:** Applied as `box-shadow` to card elements to give them a subtle lifted appearance and depth, making them stand out from the background.
    * **Dropdown**
        * `shadow-dropdown-elevation`: `shadow-elevation-2`
            * **Description:** The specific shadow applied to dropdown menus.
            * **Use Case:** Applied as `box-shadow` to dropdown menus to give them a distinct, more prominent floating effect, clearly separating them from content below.

This comprehensive structure will provide a robust and maintainable foundation for your design system, allowing for incredible consistency and flexibility across all your products and platforms. 🚀 
