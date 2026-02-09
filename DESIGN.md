# ZEXR Design System

## 1. Visual Style
- **Reference**: Nike.in (Structure, Spacing, Typography).
- **Theme**: Minimal, Bold, Premium.
- **Color Palette**:
    - Primary: #000000 (Black)
    - Secondary: #FFFFFF (White)
    - Background: #FFFFFF (White) or #F5F5F5 (Light Grey) for sections.
    - Text: #111111 (Almost Black) for headings, #757575 (Grey) for body.
    - Accents: Minimal use of color; rely on photography.

## 2. Typography
- **Headings**: Large, Bold, Sans-Serif (e.g., 'Helvetica Now Display', 'Inter', or similar system fonts).
    - H1: 72px+ (Hero)
    - H2: 48px
    - H3: 32px
- **Body**: Clean, readable sans-serif. 16px base size.

## 3. Layout & Grid
- **Container**: 1440px max-width, centered.
- **Grid**: 12-column grid with generous gutters (24px+).
- **Spacing**: Use multiples of 8px. Large vertical gaps (80px-120px) between sections.

## 4. Components
- **Buttons**:
    - Primary: Solid Black background, White text, Rounded pills or slight border-radius.
    - Secondary: White background, Black border, Black text.
- **Cards**:
    - Product Card: Large image aspect ratio (4:5 or 1:1), minimal details below (Title, Category, Price).
    - Hover: Subtle lift or image swap.

## 5. Navigation
- **Header**: Minimal height. Logo on left/center. Links (New & Featured, Men, Women, Kids, Sale) clear. Icons for Search, Favorites, Bag on right.
- **Footer**: Multi-column. Black background, White text (Inverse).

## 6. Design System Notes for Stitch Generation (COPY THIS TO PROMPT)
**DESIGN SYSTEM INSTRUCTIONS:**
- **Brand**: ZEXR (Replace all Nike branding).
- **Style**: Minimalist, Bold, High-Contrast.
- **Layout**: Full-width hero sections, clean product grids.
- **Typography**: System sans-serifs (Inter/Helvetica). Bold, uppercase headings.
- **Interaction**: Use standard CSS/Tailwind for hover states (e.g., underline on links, button invert).
- **Images**: Use placeholder service (e.g., source.unsplash.com) with keywords: 'fashion', 'sportswear', 'shoes', 'running'.
- **Components**:
  - `Navbar`: Sticky, white bg, black text.
  - `Hero`: Full viewport height or 80vh. Large bold headline. CTA button.
  - `ProductCard`: Image div, Title (bold), Subtitle (grey), Price (black).
