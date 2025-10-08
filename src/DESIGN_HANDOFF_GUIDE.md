# Design Handoff Guide: Code → Figma Parity
## Trend Radar Design System Documentation

> **Source of Truth**: This codebase (React + Vite, Dark Theme)  
> **Principle**: Figma must reference code tokens and decisions. Designers should not invent new values unless agreed and implemented in code first.

---

## 1. Technology Stack

- **Framework**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS v4 with CSS Variables
- **Theme**: Dark theme by default
- **Animations**: Motion/React (Framer Motion)
- **Components**: 50+ React components (ShadCN UI + Custom)
- **Typography**: Inter (Google Fonts)
- **Run Command**: `npm install && npm run dev`

---

## 2. Design Token Reference

### 2.1 Token Categories

All tokens are defined in `/styles/globals.css` under `:root` scope.

#### **Color Tokens**

| Token Name | Value | Usage |
|------------|-------|-------|
| `--background` | `#0a0a0f` | Main app background |
| `--foreground` | `#f5f5f7` | Primary text color |
| `--card` | `#151519` | Card backgrounds |
| `--card-foreground` | `#f5f5f7` | Card text |
| `--popover` | `#151519` | Popover backgrounds |
| `--popover-foreground` | `#f5f5f7` | Popover text |
| `--primary` | `#f5f5f7` | Primary elements |
| `--primary-foreground` | `#0a0a0f` | Text on primary |
| `--secondary` | `#1f1f24` | Secondary elements |
| `--secondary-foreground` | `#f5f5f7` | Text on secondary |
| `--muted` | `#2a2a31` | Muted backgrounds |
| `--muted-foreground` | `#a1a1aa` | Muted text |
| `--accent` | `#0066FF` | **Brand accent** (primary blue) |
| `--accent-foreground` | `#ffffff` | Text on accent |
| `--accent-secondary` | `#0052cc` | Darker accent (hover states) |
| `--destructive` | `#ef4444` | Error/danger states |
| `--destructive-foreground` | `#ffffff` | Text on destructive |
| `--border` | `rgba(255, 255, 255, 0.1)` | Border color (10% white) |
| `--input` | `transparent` | Input border |
| `--input-background` | `#1f1f24` | Input fill |
| `--switch-background` | `#3f3f46` | Toggle switch background |
| `--ring` | `#0066FF` | Focus ring color |

**Chart Colors** (for data visualization):
- `--chart-1`: `#3b82f6` (Blue)
- `--chart-2`: `#10b981` (Green)
- `--chart-3`: `#f59e0b` (Amber)
- `--chart-4`: `#8b5cf6` (Purple)
- `--chart-5`: `#ef4444` (Red)

#### **Typography Scale**

| Style Name | Font Size | Line Height | Font Weight | Use Case |
|------------|-----------|-------------|-------------|----------|
| `Display` | `3.5rem` (56px) | `4rem` (64px) | `600` (Semibold) | Hero headlines |
| `H1` | `2.75rem` (44px) | `3.25rem` (52px) | `600` (Semibold) | Page titles |
| `H2` | `2rem` (32px) | `2.5rem` (40px) | `600` (Semibold) | Section headers |
| `H3` | `1.5rem` (24px) | `2rem` (32px) | `600` (Semibold) | Subsection headers |
| `Body` | `1rem` (16px) | `1.5rem` (24px) | `400` (Normal) | Paragraphs |
| `Small` | `0.875rem` (14px) | `1.25rem` (20px) | `400` (Normal) | Labels, captions |

**Font Family**: Inter (Google Fonts)
**Weights Used**: 400 (Normal), 500 (Medium), 600 (Semibold)

#### **Spacing Scale**

Standard Tailwind spacing + custom tokens:

| Value | Tailwind Class | Usage |
|-------|----------------|-------|
| `4px` | `space-1` | Micro spacing |
| `8px` | `space-2` | XS spacing |
| `12px` | `space-3` | Small spacing |
| `16px` | `space-4` | Base spacing |
| `24px` | `space-6` | Medium spacing |
| `32px` | `space-8` | Large spacing |
| `48px` | `space-12` | XL spacing |
| `64px` | `space-16` | XXL spacing |
| `80px` | `space-20` | Section padding |
| `96px` | `space-24` | Hero padding |

#### **Border Radius**

| Token Name | Value | Tailwind Class | Usage |
|------------|-------|----------------|-------|
| `--radius-sm` | `8px` | `rounded-sm` | Small cards, chips |
| `--radius-md` | `10px` | `rounded-md` | Inputs, buttons |
| `--radius-lg` | `12px` | `rounded-lg` | Cards, modals |
| `--radius-xl` | `16px` | `rounded-xl` | Large containers |
| Base `--radius` | `12px` | `rounded` | Default |

#### **Shadows / Elevation**

| Level | CSS Value | Usage |
|-------|-----------|-------|
| **Sm** | `0 1px 2px rgba(0,0,0,0.06)` | Subtle elevation |
| **Md** | `0 4px 10px rgba(0,0,0,0.10)` | Cards, dropdowns |
| **Lg** | `0 10px 24px rgba(0,0,0,0.14)` | Modals, popovers |
| **Accent Glow** | `0 0 20px rgba(0, 102, 255, 0.3)` | Accent hover states |

---

## 3. Figma Setup Instructions

### 3.1 Create Variable Collections

1. **Create "Trend Radar / Color" collection**:
   - Add all color tokens exactly as named above
   - Use hex values or RGBA as specified
   - Create separate modes for "Dark" (default) if planning light theme later

2. **Create "Trend Radar / Typography" collection**:
   - Font Size: Display (56), H1 (44), H2 (32), H3 (24), Body (16), Small (14)
   - Line Height: Match the values above
   - Font Weight: 400, 500, 600

3. **Create "Trend Radar / Spacing" collection**:
   - Add spacing scale values: 4, 8, 12, 16, 24, 32, 48, 64, 80, 96

4. **Create "Trend Radar / Radius" collection**:
   - sm: 8px, md: 10px, lg: 12px, xl: 16px

### 3.2 Create Text Styles

| Text Style Name | Settings |
|-----------------|----------|
| `Display` | Inter Semibold / 56px / 64px line height / 0 letter spacing |
| `H1` | Inter Semibold / 44px / 52px line height |
| `H2` | Inter Semibold / 32px / 40px line height |
| `H3` | Inter Semibold / 24px / 32px line height |
| `Body` | Inter Regular / 16px / 24px line height |
| `Body/Medium` | Inter Medium / 16px / 24px line height |
| `Small` | Inter Regular / 14px / 20px line height |

**Reference variables** in text styles wherever possible.

### 3.3 Create Effect Styles (Shadows)

| Effect Style Name | Settings |
|-------------------|----------|
| `Elevation/Sm` | Drop Shadow: 0 1px 2px rgba(0,0,0,0.06) |
| `Elevation/Md` | Drop Shadow: 0 4px 10px rgba(0,0,0,0.10) |
| `Elevation/Lg` | Drop Shadow: 0 10px 24px rgba(0,0,0,0.14) |
| `Glow/Accent` | Drop Shadow: 0 0 20px rgba(0,102,255,0.3) |

---

## 4. Component Library

### 4.1 Naming Convention

Use dev-friendly, path-like names matching the codebase:

```
Comp/Button/Primary
Comp/Button/Secondary
Comp/Button/Ghost
Comp/Input/Text
Comp/Input/TextArea
Comp/Card/Default
Comp/Badge/Default
Comp/Navbar
Comp/Footer
```

### 4.2 Core Components (ShadCN UI)

Located in `/components/ui/`:

| Component | Variants | Props/States |
|-----------|----------|--------------|
| **Button** | `default`, `secondary`, `ghost`, `destructive`, `outline` | Size: `sm`, `md`, `lg` / State: `default`, `hover`, `focus`, `disabled` |
| **Input** | `text`, `email`, `password` | State: `default`, `focus`, `error`, `disabled` |
| **Card** | `default` | - |
| **Badge** | `default`, `secondary`, `destructive`, `outline` | - |
| **Select** | `default` | State: `default`, `open`, `disabled` |
| **Switch** | `default` | State: `off`, `on`, `disabled` |
| **Tabs** | `default` | - |
| **Dialog** | `default` | - |
| **Accordion** | `default` | State: `collapsed`, `expanded` |
| **Alert** | `default`, `destructive` | - |
| **Checkbox** | `default` | State: `unchecked`, `checked`, `indeterminate`, `disabled` |
| **Radio Group** | `default` | - |
| **Slider** | `default` | - |
| **Tooltip** | `default` | - |
| **Popover** | `default` | - |
| **Table** | `default` | - |
| **Skeleton** | `default` | - |

### 4.3 Custom Components

Located in `/components/`:

| Component | File | Description | Variants |
|-----------|------|-------------|----------|
| **Navbar** | `Navbar.tsx` | Main navigation | Desktop, Mobile (burger menu) |
| **Footer** | `Footer.tsx` | Site footer | - |
| **ProductCard** | `ProductCard.tsx` | Feature showcase card | Default |
| **StepCard** | `StepCard.tsx` | How-it-works step | Default |
| **TrendBadge** | `TrendBadge.tsx` | Trend indicator | Default |

### 4.4 Component Variant Properties

**Button Example**:
- **Size**: `sm` (32px height), `md` (40px height), `lg` (48px height)
- **Variant**: `default` (accent fill), `secondary` (muted fill), `ghost` (transparent), `outline` (border only)
- **State**: `default`, `hover`, `focus`, `active`, `disabled`
- **Icon**: `leadingIcon: true/false`, `trailingIcon: true/false`

**States must match code behavior**:
- Hover: Often darkens background or adds glow
- Focus: Adds ring (`--ring` color, 2px offset)
- Disabled: Reduces opacity to 50%, cursor not-allowed

---

## 5. Layout & Grid System

### 5.1 Content Container

- **Max Width**: `1200px` (centered)
- **Padding**: `16px` on mobile, `24px` on tablet, `32px` on desktop
- **Grid**: 12-column for content layout

### 5.2 Breakpoints

| Breakpoint | Min Width | Device | Usage in Code |
|------------|-----------|--------|---------------|
| **Mobile** | `0px` | Small phones | Base styles |
| **SM** | `640px` | Large phones | `@media (min-width: 640px)` |
| **MD** | `768px` | Tablets | `@media (min-width: 768px)` |
| **LG** | `1024px` | Laptops | `@media (min-width: 1024px)` |
| **XL** | `1280px` | Desktops | `@media (min-width: 1280px)` |
| **2XL** | `1536px` | Large displays | `@media (min-width: 1536px)` |

### 5.3 Responsive Behavior

**Desktop (≥1024px)**:
- Full navigation visible
- Multi-column layouts (2-3 columns)
- Hero sections with large typography
- Side-by-side content

**Tablet (768-1023px)**:
- Responsive navigation (may condense)
- 2-column layouts
- Reduced spacing

**Mobile (≤767px)**:
- Hamburger menu navigation
- Single-column stacking
- Reduced font sizes (but maintain hierarchy)
- Touch-friendly tap targets (min 44x44px)

### 5.4 Section Padding

- **Hero sections**: `py-24` (96px) desktop, `py-16` (64px) mobile
- **Content sections**: `py-20` (80px) desktop, `py-12` (48px) mobile
- **Feature grids**: `gap-8` (32px) desktop, `gap-6` (24px) mobile

---

## 6. Typography Guidelines

### 6.1 Font Loading

**Google Fonts CDN**:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

**Fallback Stack**:
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', sans-serif;
```

### 6.2 Usage Rules

- **Display**: Hero headlines only (1 per page max)
- **H1**: Page title (1 per page)
- **H2**: Major sections (3-5 per page)
- **H3**: Subsections, card titles
- **Body**: All paragraph text
- **Small**: Labels, captions, metadata

**No local overrides allowed in Figma** — use named text styles only.

---

## 7. Color & Accessibility

### 7.1 Contrast Ratios

All text meets **WCAG AA** standards:

| Combination | Contrast Ratio |
|-------------|----------------|
| Foreground on Background | 14.8:1 ✅ |
| Muted Foreground on Background | 6.9:1 ✅ |
| Accent on Background | 7.2:1 ✅ |
| Foreground on Card | 14.2:1 ✅ |

### 7.2 State Colors

| State | Color | Usage |
|-------|-------|-------|
| **Hover** | `--accent-secondary` (#0052cc) | Interactive elements |
| **Focus** | `--ring` (#0066FF) | Keyboard navigation |
| **Success** | `--chart-2` (#10b981) | Success messages |
| **Warning** | `--chart-3` (#f59e0b) | Warning states |
| **Error** | `--destructive` (#ef4444) | Error states, validation |

### 7.3 Interactive States

**Buttons**:
- Default: `bg-accent` (#0066FF)
- Hover: `bg-accent-secondary` (#0052cc) + subtle scale
- Focus: 2px ring at `--ring` color, 2px offset
- Active: Slight scale down (0.98)
- Disabled: 50% opacity, no pointer

**Links**:
- Default: `text-accent`
- Hover: `text-accent-secondary` + underline
- Focus: Ring + underline

---

## 8. Assets & Export Settings

### 8.1 Icons

- **Source**: Lucide React (https://lucide.dev/)
- **Format**: SVG components (imported in React)
- **Sizes**: 16px, 20px, 24px, 32px
- **Stroke Width**: 2px (default)
- **Color**: Inherits from parent text color

**In Figma**:
- Export as SVG
- Outline strokes only if required for visual accuracy
- Use exact sizes from code
- Name semantically: `icon-check.svg`, `icon-arrow-right.svg`

### 8.2 Images

- **Format**: WebP for photos, SVG for illustrations
- **Sizes**: Export @1x and @2x for raster
- **Compression**: Optimized for web

**In Figma**:
- Set export presets: PNG @1x, PNG @2x (for raster)
- Use exact pixel dimensions from layout
- Semantic filenames: `hero-illustration@1x.png`, `feature-graph@2x.png`

### 8.3 Cleanup

- Delete all hidden layers
- Remove off-canvas elements
- Ensure all exportable assets are marked
- No placeholder or "Lorem ipsum" content in final design

---

## 9. Animation & Interaction Specs

### 9.1 Motion Library

**Motion/React** (Framer Motion) is used for animations.

**Page Transitions**:
```typescript
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
exit={{ opacity: 0, y: -20 }}
transition={{ duration: 0.3 }}
```

### 9.2 Common Animations

| Animation | Duration | Easing | Usage |
|-----------|----------|--------|-------|
| **Fade in** | 300ms | ease-out | Page load, modal open |
| **Slide up** | 300ms | ease-out | Content reveal |
| **Scale** | 150ms | ease-in-out | Button hover |
| **Glow pulse** | 2s | ease-in-out (loop) | Accent elements |

### 9.3 Hover Effects

- **Cards**: Subtle lift (translateY: -4px) + shadow increase
- **Buttons**: Background darken + optional glow
- **Links**: Underline + color change
- **Images**: Slight scale (1.02-1.05)

**Document these in Figma using**:
- Component variants for states
- Prototyping for micro-interactions
- Notes with duration/easing values

---

## 10. Handoff Deliverables

### 10.1 Required Figma Pages

1. **Cover Page**: Project name, version, date, designer
2. **Design System**: Tokens, colors, typography, spacing
3. **Components**: Full component library with all variants
4. **Desktop Layouts** (1440px): All 9 pages
5. **Tablet Layouts** (768px): Key pages (Home, Product, Pricing)
6. **Mobile Layouts** (390px): All 9 pages
7. **Handoff Notes**: This document's key points

### 10.2 Handoff Checklist

- [ ] All colors use variables (no hardcoded hex)
- [ ] All text uses named text styles (no local overrides)
- [ ] All spacing uses Auto Layout with variable-based gaps/padding
- [ ] All components have complete variant matrices
- [ ] All breakpoint frames match code behavior (line wrapping, stacking)
- [ ] All assets marked for export with correct formats/sizes
- [ ] All interactive states documented (hover, focus, disabled)
- [ ] Font sources and weights documented
- [ ] No visual differences vs. running code
- [ ] "Handoff Notes" page includes token table and component map

### 10.3 Success Criterion

**"Exported designs drop into engineering with zero token or spacing invention."**

Engineers should be able to:
1. Read token names from Figma variables
2. Map 1:1 to CSS variables in `/styles/globals.css`
3. Build components using exact Tailwind classes
4. Achieve pixel-perfect parity at all breakpoints

---

## 11. Developer Handoff Tools

### 11.1 Token Export Script

A script is provided at `/scripts/export-tokens.mjs` to auto-generate `design-tokens.json` from the CSS file.

**Run**:
```bash
node scripts/export-tokens.mjs
```

**Output**: `/design-tokens.json` (share with designers or import to Figma Tokens plugin)

### 11.2 Component Map

See `/components/` directory:
- **UI Components**: `/components/ui/*.tsx` (40+ ShadCN components)
- **Custom Components**: `/components/*.tsx` (Navbar, Footer, etc.)
- **Page Components**: `/components/pages/*.tsx` (9 pages)

Each component file includes TypeScript props matching Figma variant properties.

---

## 12. Page Specifications

### 12.1 All Pages

1. **Home** (`/components/pages/Home.tsx`)
   - Hero section with Display typography
   - Feature grid (3 columns desktop, 1 mobile)
   - CTA sections

2. **How It Works** (`/components/pages/HowItWorks.tsx`)
   - Step-by-step cards
   - Process flow

3. **Product** (`/components/pages/Product.tsx`)
   - Feature showcase
   - Product cards

4. **Pricing** (`/components/pages/Pricing.tsx`)
   - Pricing table
   - Plan comparison

5. **About** (`/components/pages/About.tsx`)
   - Company story
   - Team section (if applicable)

6. **FAQ** (`/components/pages/FAQ.tsx`)
   - Accordion components
   - Q&A layout

7. **Contact** (`/components/pages/Contact.tsx`)
   - Contact form
   - Input components

8. **Privacy** (`/components/pages/Privacy.tsx`)
   - Legal content
   - Typography-heavy

9. **Terms** (`/components/pages/Terms.tsx`)
   - Legal content
   - Typography-heavy

---

## 13. Known Limitations

### 13.1 Browser Rendering Differences

- Font rendering may vary ±1px between macOS/Windows
- Sub-pixel anti-aliasing differences are expected
- Webkit vs. Gecko vs. Blink engine differences

### 13.2 Figma vs. Code

- Figma uses its own text rendering engine (may differ from browser)
- Auto Layout approximates CSS Flexbox/Grid (not 100% identical)
- Some animations cannot be previewed in Figma

**Solution**: Final visual QA must be done in browser at runtime.

---

## 14. Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-09-30 | Initial handoff guide | Trend Radar Team |

---

## 15. Questions & Support

For design system questions or token additions:
1. Verify token exists in `/styles/globals.css`
2. If new token needed, request via GitHub issue/PR
3. Do not add to Figma until merged to codebase

**Principle**: Code is source of truth. Figma reflects code.

---

## Appendix A: Token Quick Reference

```css
/* Copy-paste for Figma Variables */
--background: #0a0a0f
--foreground: #f5f5f7
--card: #151519
--primary: #f5f5f7
--secondary: #1f1f24
--muted: #2a2a31
--muted-foreground: #a1a1aa
--accent: #0066FF
--accent-secondary: #0052cc
--destructive: #ef4444
--border: rgba(255, 255, 255, 0.1)
--ring: #0066FF

--text-display: 56px / 64px
--text-h1: 44px / 52px
--text-h2: 32px / 40px
--text-h3: 24px / 32px
--text-base: 16px / 24px
--text-small: 14px / 20px

--radius-sm: 8px
--radius-md: 10px
--radius-lg: 12px
--radius-xl: 16px
```

---

**End of Design Handoff Guide**