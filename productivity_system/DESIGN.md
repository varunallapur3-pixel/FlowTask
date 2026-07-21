---
name: Productivity System
colors:
  surface: '#f9f9fc'
  surface-dim: '#dadadc'
  surface-bright: '#f9f9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f6'
  surface-container: '#eeeef0'
  surface-container-high: '#e8e8ea'
  surface-container-highest: '#e2e2e5'
  on-surface: '#1a1c1e'
  on-surface-variant: '#474557'
  inverse-surface: '#2f3133'
  inverse-on-surface: '#f0f0f3'
  outline: '#787588'
  outline-variant: '#c8c4da'
  surface-tint: '#5531fe'
  primary: '#3e00e1'
  on-primary: '#ffffff'
  primary-container: '#5733ff'
  on-primary-container: '#dcd6ff'
  inverse-primary: '#c7bfff'
  secondary: '#00668a'
  on-secondary: '#ffffff'
  secondary-container: '#40c2fd'
  on-secondary-container: '#004d6a'
  tertiary: '#862516'
  on-tertiary: '#ffffff'
  tertiary-container: '#a73c2b'
  on-tertiary-container: '#ffd0c8'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4dfff'
  primary-fixed-dim: '#c7bfff'
  on-primary-fixed: '#170065'
  on-primary-fixed-variant: '#3d00dd'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7cd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#ffdad4'
  tertiary-fixed-dim: '#ffb4a6'
  on-tertiary-fixed: '#3f0300'
  on-tertiary-fixed-variant: '#842415'
  background: '#f9f9fc'
  on-background: '#1a1c1e'
  surface-variant: '#e2e2e5'
typography:
  h1:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  h2:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  h3:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin: 24px
---

## Brand & Style

This design system is built to transform the often-stressful nature of task management into an encouraging, lightweight experience. The brand personality is that of a "Productive Partner"—organized and professional, yet warm and optimistic. 

The aesthetic style is **Modern Minimalism** infused with subtle **Glassmorphism**. It prioritizes clarity through generous white space and high-quality typography, while using vibrant color accents to provide emotional "rewards" for completed tasks. The interface avoids unnecessary clutter, using depth and soft layering to guide the user's focus toward their most important work.

## Colors

The palette balances the deep, sophisticated stability of purples with the energetic spark of coral and teal. 

- **Primary (Deep Purple):** Used for navigation, brand moments, and primary interactive states. It provides a sense of focus and depth.
- **Secondary (Soft Blue):** Used for background surfaces, secondary icons, and supportive UI elements to keep the interface feeling airy.
- **Accent (Coral):** Reserved strictly for high-priority calls-to-action and urgent task indicators.
- **Success (Teal):** Used for completion states and "Done" indicators, providing a refreshing visual reward.
- **Neutrals:** Utilize a cool-toned slate for text and borders to maintain harmony with the primary purple.

## Typography

This design system utilizes **Plus Jakarta Sans** for its modern, friendly, and geometric characteristics. The high x-height and open counters ensure exceptional readability even at smaller sizes in dense task lists.

- **Headlines:** Set with tight line-heights and bold weights to create a clear entry point for views.
- **Body Text:** Uses a comfortable 1.5–1.6 line-height to reduce cognitive load during long periods of reading.
- **Labels:** Slightly increased letter-spacing is applied to small-caps or uppercase labels to maintain legibility in metadata and category tags.

## Layout & Spacing

The layout philosophy follows a **fluid grid** model with a base-8 spacing scale. This ensures vertical rhythm and consistent alignment across varying screen sizes.

- **Grid:** A 12-column system is used for desktop, collapsing to 4 columns on mobile.
- **Containers:** Content is housed in centered containers with a max-width of 1200px to maintain line-length readability.
- **Padding:** Generous internal padding (24px+) is encouraged for task cards to prevent the UI from feeling cramped. Elements should "breathe" to evoke a sense of calm organization.

## Elevation & Depth

Depth is communicated through **ambient shadows** and **tonal layering** rather than heavy borders.

- **Surface Levels:** The background uses a very faint tint of the secondary blue. Primary cards use a pure white surface to "pop" against the background.
- **Shadows:** Use a multi-layered shadow approach. A soft, large-blur shadow (Y: 10, Blur: 20, Opacity: 4%) combined with a tighter, primary-tinted shadow (Y: 2, Blur: 4, Opacity: 8%) creates a natural, "floating" effect.
- **Glassmorphism:** For overlays like navigation bars or modal backdrops, use a 20px background blur with a 60% white opacity fill to maintain context of the underlying content.

## Shapes

The shape language is consistently **rounded** to reinforce the friendly and encouraging brand persona.

- **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) radius.
- **Feature Cards:** Larger containers and task groups use 1rem (16px) to create a soft, inviting container.
- **Selection Indicators:** Checkboxes and radio buttons should be fully circular (pill-shaped) to feel more like "bubbles" rather than rigid boxes.

## Components

- **Buttons:** Primary CTAs use the Coral accent with white text. They should have a subtle scale-down transform on press to feel tactile.
- **Task Chips:** Small, rounded indicators for categories. Use low-opacity versions of the primary/secondary colors with high-contrast text.
- **List Items:** Tasks should have generous vertical height (min 56px). Use a "Success Teal" checkmark animation that triggers upon completion.
- **Checkboxes:** Custom-styled circular rings. When checked, they should fill with a gradient of Teal and Blue.
- **Input Fields:** Use a subtle "Soft Blue" border that transitions to "Deep Purple" on focus. Labels should float or be placed above the field in the `label-sm` style.
- **Progress Bars:** Thin, pill-shaped tracks with a gradient fill to visualize daily productivity momentum.
- **Empty States:** Use friendly, soft-colored illustrations with a clear "Add Task" button centered to encourage action.