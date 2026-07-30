---
name: Fit Training Academia
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#bcc8d0'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#879299'
  outline-variant: '#3d484e'
  surface-tint: '#69d3ff'
  primary: '#69d3ff'
  on-primary: '#003546'
  primary-container: '#00b4e6'
  on-primary-container: '#004156'
  inverse-primary: '#006684'
  secondary: '#fff3d4'
  on-secondary: '#3b2f00'
  secondary-container: '#fed400'
  on-secondary-container: '#6f5c00'
  tertiary: '#b2c6f4'
  on-tertiary: '#1b3055'
  tertiary-container: '#93a7d3'
  on-tertiary-container: '#283c62'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#bee9ff'
  primary-fixed-dim: '#69d3ff'
  on-primary-fixed: '#001f2a'
  on-primary-fixed-variant: '#004d64'
  secondary-fixed: '#ffe177'
  secondary-fixed-dim: '#ebc300'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#554500'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#b2c6f4'
  on-tertiary-fixed: '#021a3f'
  on-tertiary-fixed-variant: '#33466d'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Anton
    fontSize: 80px
    fontWeight: '400'
    lineHeight: 80px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Anton
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 48px
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Anton
    fontSize: 36px
    fontWeight: '400'
    lineHeight: 36px
  headline-md:
    fontFamily: Anton
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  emphasis-accent:
    fontFamily: Caveat
    fontSize: 24px
    fontWeight: '400'
    lineHeight: 24px
spacing:
  base: 8px
  container-margin: 24px
  gutter: 16px
  section-gap: 80px
  stack-sm: 4px
  stack-md: 12px
  stack-lg: 24px
---

## Brand & Style
The design system for this gym brand is built on a "High-Contrast Kinetic" aesthetic. It targets dedicated athletes and newcomers alike in Goiânia, evoking a sense of discipline, energy, and immediate action. The visual language is intentionally raw and high-impact, moving away from soft fitness trends toward a more "street-performance" and architectural style.

The emotional response is one of urgency and motivation. By utilizing a dark, absolute-black foundation paired with electric accents, the UI mimics the atmosphere of a premium, high-intensity training facility. The style avoids all decorative gradients or soft blurs, favoring sharp transitions, heavy borders, and massive typography to reflect the "unrefined" strength and focus of the community.

## Colors
The palette is rooted in an "Absolute Black" environment to minimize visual noise and maximize the vibration of the accent colors. 

- **Primary (Electric Cyan):** Used for primary calls to action, progress indicators, and the 'F' in the brand monogram. It represents the "energy" of the training.
- **Secondary (Bright Yellow):** Used for secondary accents, warnings, "New" badges, and the 'T' in the brand monogram. It provides a sharp, high-visibility contrast.
- **Surface (Deep Navy):** Reserved for alternative sections and card backgrounds to provide subtle depth without breaking the dark mode.
- **Strict Logic:** Never blend Cyan and Yellow via gradients. They must remain distinct, adjacent blocks of color to maintain a "graphic" and "athletic" look.

## Typography
The typographic hierarchy is the primary driver of the brand's motivational tone. 

- **Headlines:** Use Anton in all caps. The tight leading (equal to the font size) creates a "blocky," powerful appearance. These should be treated as graphic elements, often breaking across the layout.
- **Body:** Inter provides a systematic and highly legible counterpoint to the aggressive headlines. It remains grounded and professional.
- **Emphasis:** Use Caveat sparingly. It should only be used for single-word callouts (e.g., "Focus!", "Go!") placed at a slight angle to break the rigid grid and add a human, coaching touch.

## Layout & Spacing
This design system utilizes a **Fixed 12-Column Grid** for desktop and a **4-Column Grid** for mobile. The philosophy is "Intentional Density."

- **Symmetry:** Layouts should be strictly aligned to the grid to convey discipline. 
- **Large Margins:** Use generous outer margins (24px+) to prevent the high-impact typography from feeling claustrophobic.
- **Section Breaks:** Horizontal rules (1px solid #C8C8C8 at 20% opacity) should be used to separate content blocks, reinforcing the structural feel.
- **Mobile Reflow:** For mobile, font sizes for headlines must scale down significantly (see `headline-lg-mobile`) while maintaining the all-caps, condensed style.

## Elevation & Depth
In this system, depth is conveyed through **Tonal Layers** and **Bold Borders** rather than shadows. 

- **Level 0:** Base Background (#0A0A0A).
- **Level 1:** Deep Navy (#12284D) used for section containers or cards.
- **Level 2:** Strict Outlines. Instead of shadows, use 1px or 2px solid borders in Electric Cyan or White (low opacity) to define cards.
- **Interaction Depth:** When a user interacts with a card, do not lift it with a shadow. Instead, change the border color to Bright Yellow or increase the border thickness. This maintains the "Brutalist" and tactile nature of the gym environment.

## Shapes
The shape language is **Sharp and Rigid**. 

Rounded corners are strictly forbidden to ensure the UI feels tough and uncompromising. All buttons, cards, input fields, and images must use 0px border-radius. This angularity complements the condensed, vertical nature of the Anton typeface and mirrors the iron and equipment found in the gym.

## Components

- **Buttons:** Primary buttons are solid Electric Cyan with black text, strictly rectangular. Secondary buttons are outlined in Bright Yellow with yellow text. All text in buttons must be All Caps.
- **Chips/Badges:** Small rectangular blocks with solid Bright Yellow backgrounds and black text. Used for status labels like "FULL" or "NEW CLASS."
- **Input Fields:** Absolute black background with a 1px solid White border. On focus, the border changes to Electric Cyan.
- **Lists:** Workout lists should use alternating row colors (Absolute Black and Deep Navy) with 2px Cyan vertical bars on the far left of the active item.
- **Cards:** Used for training programs. Cards should have a 1px #C8C8C8 (low opacity) border. Images within cards should use a high-contrast black and white filter to match the brand aesthetic.
- **Progress Bars:** Thick, horizontal blocks. The track is Deep Navy and the indicator is Electric Cyan. No rounded ends.