---
name: Executive Crimson
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#5a403c'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#8e706b'
  outline-variant: '#e3beb8'
  surface-tint: '#b52619'
  primary: '#610000'
  on-primary: '#ffffff'
  primary-container: '#8b0000'
  on-primary-container: '#ff907f'
  inverse-primary: '#ffb4a8'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e4e2e1'
  on-secondary-container: '#656464'
  tertiary: '#2b2d2d'
  on-tertiary: '#ffffff'
  tertiary-container: '#414343'
  on-tertiary-container: '#afafb0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#920703'
  secondary-fixed: '#e4e2e1'
  secondary-fixed-dim: '#c8c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
The design system is engineered for high-stakes business environments, conveying authority, precision, and confidence. The aesthetic is **Corporate Modern** with a lean toward high-end editorial clarity. By utilizing a sophisticated red-centric palette, the UI transitions from standard corporate neutrality to a commanding, executive presence. 

The target audience is C-suite executives and senior sales directors who require immediate data density without sacrificing elegance. The emotional response is one of trust and "prestige performance"—the digital equivalent of a bespoke suit. The design emphasizes structured layouts, ample whitespace to allow the deep red accents to pop, and a meticulous focus on typographic hierarchy.

## Colors
The color strategy replaces cold blues with a **Deep Crimson (#8B0000)** as the primary brand anchor. This red is used purposefully for primary actions, critical data highlights, and brand signifiers to maintain a "power" aesthetic without overwhelming the user. 

- **Primary:** Deep Crimson, used for core CTAs and active states.
- **Secondary:** Charcoal Grey, providing a grounded, professional contrast to the red.
- **Tertiary/Surface:** Soft Alabaster, used for container backgrounds to separate content from the pure white page background.
- **Success/Error:** Semantic greens are muted to avoid clashing with the primary red, while error states utilize a brighter, more urgent scarlet to differentiate from the brand crimson.

## Typography
This design system utilizes **Hanken Grotesk** across all tiers to ensure a sharp, contemporary, and highly legible experience. The weight distribution is intentional: heavier weights (600-700) are reserved for deep crimson headlines to anchor the page, while body text maintains a clean 400 weight for maximum readability in long-form reports.

Letter spacing is slightly tightened on display styles to create a "locked-in" executive feel, while small labels use increased tracking and uppercase styling to denote metadata and secondary categories clearly.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a 12-column structure for desktop and a 4-column structure for mobile. A standard 8px base unit governs all spatial relationships.

- **Desktop:** 64px outer margins provide an expansive, premium feel. Gutters are fixed at 24px to maintain data density.
- **Mobile:** Margins shrink to 16px. Typography-heavy cards stack vertically, while data tables transition to horizontal swipe-areas or simplified list views.
- **Rhythm:** Vertical rhythm is strictly enforced using the `md` (24px) unit for component spacing and `lg` (48px) for section headers.

## Elevation & Depth
Elevation is handled through **Tonal Layers** and extremely subtle **Ambient Shadows**. This design system avoids heavy shadows to maintain a clean, flat-modern professional look.

- **Level 0 (Base):** White (#FFFFFF) for the primary canvas.
- **Level 1 (Cards/Containers):** Light grey surface (#F9F9F9) with a 1px stroke in #E0E0E0.
- **Level 2 (Dropdowns/Modals):** White background with a 12% opacity shadow (Blur: 16px, Y: 4px) tinted with the primary Crimson color to create a warm, integrated depth effect.
- **Interactive Depth:** Buttons use a slight vertical offset on hover rather than a shadow increase, maintaining the tactile integrity of the "executive" interface.

## Shapes
Following the "Round Four" requirement, the design system utilizes a **Pill-shaped (3)** radius logic. This softens the intensity of the crimson color and the sharpness of the Hanken Grotesk typeface, creating a balance between "Aggressive Sales" and "Approachable Leadership."

- **Standard Elements:** Buttons and Input fields use a 1rem radius.
- **Large Elements:** Cards and Modals use `rounded-xl` (3rem) to create distinct "pods" of information.
- **Small Elements:** Chips and badges are fully pill-shaped.

## Components
- **Buttons:** Primary buttons are solid Deep Crimson (#8B0000) with white text. Secondary buttons use a Charcoal Grey outline. All buttons follow the pill-shaped geometry.
- **Input Fields:** Use a subtle Alabaster fill with a 1px border. On focus, the border transitions to a 2px Crimson stroke.
- **Cards:** Defined by high internal padding (24px) and `rounded-xl` corners. Headers within cards should use the `label-sm` uppercase style for a structured look.
- **Chips/Badges:** Small, high-contrast pills. Neutral status uses Charcoal with white text; active status uses Crimson with white text.
- **Lists:** Data lists feature subtle 1px horizontal dividers. Hover states for list items use a very faint Crimson tint (2% opacity) to highlight selection without visual noise.
- **Executive Dashboard Widgets:** Specific components for KPIs that feature a large `display-lg` number in Charcoal with a Crimson trend indicator.