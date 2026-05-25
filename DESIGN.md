---
name: Warmhearted Premium
colors:
  surface: '#fff8f3'
  surface-dim: '#e1d9cf'
  surface-bright: '#fff8f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2e8'
  surface-container: '#f6ece3'
  surface-container-high: '#f0e7dd'
  surface-container-highest: '#eae1d7'
  on-surface: '#1f1b15'
  on-surface-variant: '#4f4535'
  inverse-surface: '#343029'
  inverse-on-surface: '#f8efe5'
  outline: '#827563'
  outline-variant: '#d4c4af'
  surface-tint: '#7c5800'
  primary: '#7c5800'
  on-primary: '#ffffff'
  primary-container: '#f4b942'
  on-primary-container: '#6a4a00'
  inverse-primary: '#f8bd45'
  secondary: '#356668'
  on-secondary: '#ffffff'
  secondary-container: '#b9ecee'
  on-secondary-container: '#3c6c6e'
  tertiary: '#2d6a44'
  on-tertiary: '#ffffff'
  tertiary-container: '#91d1a3'
  on-tertiary-container: '#1c5b37'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdea7'
  primary-fixed-dim: '#f8bd45'
  on-primary-fixed: '#271900'
  on-primary-fixed-variant: '#5e4200'
  secondary-fixed: '#b9ecee'
  secondary-fixed-dim: '#9ecfd1'
  on-secondary-fixed: '#002021'
  on-secondary-fixed-variant: '#1a4e50'
  tertiary-fixed: '#b0f1c2'
  tertiary-fixed-dim: '#95d5a7'
  on-tertiary-fixed: '#00210e'
  on-tertiary-fixed-variant: '#10512e'
  background: '#fff8f3'
  on-background: '#1f1b15'
  surface-variant: '#eae1d7'
typography:
  display-lg:
    fontFamily: Quicksand
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Quicksand
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 42px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Quicksand
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Quicksand
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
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

The design system is built on the narrative of "Care Beyond Commerce." It targets pet owners who view their animals as family members, prioritizing a premium yet accessible experience. The aesthetic merges **Modern Minimalism** with **Tactile Playfulness**, avoiding the coldness of traditional retail in favor of a soft, welcoming environment. 

The UI should evoke feelings of warmth, reliability, and joy. This is achieved through generous whitespace, high-quality imagery of happy pets, and organic, non-linear decorative elements that break the rigid grid of standard e-commerce.

## Colors

The palette is anchored by **Warm Honey Yellow**, used primarily for high-intent actions and brand moments. **Soft Mint Green** and **Sky Blue** serve as functional secondary colors, used for trust-building sections like health features or reviews. **Playful Peach** acts as an energetic accent for sales, badges, and alerts.

The background is a textured **Cream Off-white**, which reduces eye strain and feels more "premium-organic" than pure digital white. Typography and icons use a deep **Warm Charcoal** instead of true black to maintain the soft aesthetic.

## Typography

The typographic hierarchy utilizes **Quicksand** for all display and headline levels to reinforce the friendly, rounded brand personality. To ensure maximum readability for product descriptions and editorial content, **Plus Jakarta Sans** is used for body copy and UI labels due to its clean terminals and modern proportions.

Headlines should use tighter letter-spacing to feel cohesive, while labels and captions benefit from slight tracking to maintain clarity on smaller screens.

## Layout & Spacing

This design system employs a **Fluid-Fixed Hybrid** grid. On desktop, content is contained within a 1280px max-width container with a 12-column grid. Mobile views transition to a single-column layout with generous 16px side margins to prevent a cramped feel.

Spacing follows an **8px base unit** rhythm. However, to emphasize the "Playful" aspect of the brand, vertical rhythm between major sections should be expansive (using the `xl` unit) to allow the organic "blob" background shapes to breathe without interfering with content legibility.

## Elevation & Depth

Depth is communicated through **Ambient Shadows** and **Tonal Layering**. Unlike harsh material shadows, the shadows in this design system are highly diffused with a slight color tint of the Primary or Secondary colors (e.g., a soft honey-tinted shadow under a yellow button).

Interactive surfaces use a subtle "lift" effect. Cards and containers use a very thin 1px border in a slightly darker cream than the background to define edges without adding visual weight. Soft, semi-transparent overlays (glassmorphism) may be used for mobile navigation menus to keep the pet-focused photography visible in the background.

## Shapes

The shape language is dominated by **Organic Geometry**. While buttons and primary containers follow a standard `0.5rem` to `1.5rem` radius, decorative elements should use asymmetric "blob" shapes. 

Images of pets should always be clipped with a rounded-corner mask or placed within a circular frame to avoid "sharp" edges that conflict with the friendly brand tone. Icons must be drawn with rounded caps and joins to match the Quicksand typeface.

## Components

### Buttons
Primary buttons are high-contrast Honey Yellow with a soft drop shadow. Hover states should involve a slight scale-up (1.02x) rather than a simple color darken. Tertiary buttons use the Peach accent for lower-priority actions.

### Cards
Product cards utilize a white background against the off-white page background. They feature a `rounded-lg` corner radius and a subtle 1px border. The price is always displayed in the Primary color for prominence.

### Input Fields
Forms use large, comfortable hit areas with a `rounded-md` radius. The focus state is a 2px stroke of Sky Blue, providing a calm, clear indication of the active field.

### Chips & Badges
Used for categories (e.g., "Dog", "Cat", "Organic"). These should be pill-shaped with light pastel backgrounds (using 10% opacity of the Primary/Secondary colors) and matching high-contrast text.

### Patterns
Incorporate a subtle, low-opacity (5%) repeating paw-print pattern in the footer or as a background for "Call to Action" sections to add a playful discovery element.