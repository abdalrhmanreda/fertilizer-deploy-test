---
name: Agri-Market Intelligence
colors:
  surface: '#f7fafc'
  surface-dim: '#d7dadc'
  surface-bright: '#f7fafc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f6'
  surface-container: '#ebeef0'
  surface-container-high: '#e5e9eb'
  surface-container-highest: '#e0e3e5'
  on-surface: '#181c1e'
  on-surface-variant: '#43474e'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f3'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#455f88'
  primary: '#002045'
  on-primary: '#ffffff'
  primary-container: '#1a365d'
  on-primary-container: '#86a0cd'
  inverse-primary: '#adc7f7'
  secondary: '#0a6c44'
  on-secondary: '#ffffff'
  secondary-container: '#9ff5c1'
  on-secondary-container: '#167249'
  tertiary: '#002524'
  on-tertiary: '#ffffff'
  tertiary-container: '#003d3a'
  on-tertiary-container: '#34afa9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#adc7f7'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#2d476f'
  secondary-fixed: '#9ff5c1'
  secondary-fixed-dim: '#83d8a6'
  on-secondary-fixed: '#002111'
  on-secondary-fixed-variant: '#005231'
  tertiary-fixed: '#84f5ee'
  tertiary-fixed-dim: '#66d8d2'
  on-tertiary-fixed: '#00201e'
  on-tertiary-fixed-variant: '#00504d'
  background: '#f7fafc'
  on-background: '#181c1e'
  surface-variant: '#e0e3e5'
typography:
  h1:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  data-table:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.01em
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  container-margin: 40px
  gutter: 20px
---

## Brand & Style

The design system is engineered to bridge the gap between heavy industry and high-end financial intelligence. It targets commodity traders, large-scale distributors, and agricultural analysts who require a high-trust environment that balances biological growth with mathematical precision.

The style is **Corporate Modern** with a focus on high-density data visualization. It prioritizes clarity and authority, utilizing a structured layout that feels solid and dependable. By combining the deep, trustworthy tones of fintech with the vibrant, growth-oriented greens of agri-tech, the interface evokes an emotional response of "intelligent growth" and "market stability."

## Colors

The palette is anchored by **Deep Blue**, representing the analytical, financial backbone of the platform. This is contrasted by **Agriculture Green**, used strategically for growth indicators, seasonal trends, and primary actions related to market expansion.

**Neutral Gray** provides a clean, low-fatigue backdrop essential for long-form data analysis. Semantic colors for market fluctuations (up/down) are derived from the primary and secondary hues to maintain a cohesive brand experience even in technical charting.

## Typography

The design system utilizes **Inter** exclusively to ensure maximum readability across complex data sets. The typographic hierarchy is optimized for dashboards, featuring a specific "Data Table" style with slightly tighter vertical rhythm and a medium weight to ensure legibility when displaying dense numeric information. 

Large headlines use a tighter letter spacing to maintain a professional, editorial feel, while labels are often presented in uppercase to clearly differentiate them from interactive data points.

## Layout & Spacing

This design system employs a **Fixed Grid** philosophy for the main content areas to maintain a premium, dashboard-like structure. A 12-column grid is used for the main workspace, with a fixed sidebar for navigation.

Spacing follows a strict 4px baseline to ensure alignment in high-density tables and charts. Padding within cards is generous (24px) to provide "breathing room" against the high density of the data itself, preventing the interface from feeling overwhelming.

## Elevation & Depth

Hierarchy is established through **Ambient Shadows** and **Tonal Layers**. The background remains flat at the lowest level, while secondary information panels and primary cards sit on a subtle elevation.

Shadows are exceptionally soft, using a multi-layered approach with a hint of the Primary Blue color mixed into the shadow tint to maintain color harmony. This prevents the "muddy" look of pure black shadows. Interactive elements like hover states on data rows use a very subtle tonal shift (tinted background) rather than elevation change to maintain the user's focus.

## Shapes

The design system uses a **Rounded** shape language to soften the industrial nature of the fertilizer market. Standard UI elements like buttons and input fields use a 0.5rem radius, while large data containers and dashboards cards use a 1rem (rounded-lg) radius.

This geometry creates a approachable, modern "Fintech" feel that distinguishes the platform from older, more rigid legacy agricultural software.

## Components

**Buttons:** Primary buttons use the Agriculture Green to signify action and growth. Ghost buttons with Deep Blue borders are used for secondary actions.

**Cards:** All cards feature a white background, a 1px border in a light version of the primary blue (#E2E8F0), and a soft shadow. Header sections within cards are separated by a subtle divider.

**Data Tables:** Tables are the core of this design system. They feature high-density rows (32px-40px height), sticky headers, and clear zebra-striping using the Light Gray neutral. Values indicating market growth are shown in Agriculture Green, while declines are shown in a muted error red.

**Charts:** Professional charting components use a color-blind friendly palette derived from the primary and secondary hues. Lines are thick (2px) and use smoothed interpolation to suggest organic trends rather than jagged volatility.

**Chips:** Used for filtering market categories (e.g., Nitrogen, Potash, Phosphate). Chips are pill-shaped with light-tinted backgrounds and dark text to remain secondary to the data.

**Input Fields:** High-contrast borders that darken on focus. Labels are always positioned above the field for clear vertical scanning.