# Component Specifications
## Trend Radar Design System - Component Library Reference

> **For Figma Designers**: Use this document to build component libraries that match the codebase exactly.

---

## Component Organization

```
/components/
├── ui/                    # ShadCN UI Components (40+ components)
│   ├── button.tsx
│   ├── input.tsx
│   ├── card.tsx
│   └── ... (see full list below)
├── Navbar.tsx            # Main navigation
├── Footer.tsx            # Site footer
├── ProductCard.tsx       # Feature showcase card
├── StepCard.tsx          # How-it-works step card
├── TrendBadge.tsx        # Trend indicator badge
└── pages/                # Page-level components
    ├── Home.tsx
    ├── HowItWorks.tsx
    ├── Product.tsx
    ├── Pricing.tsx
    ├── About.tsx
    ├── FAQ.tsx
    ├── Contact.tsx
    ├── Privacy.tsx
    └── Terms.tsx
```

---

## 1. Button Component

**File**: `/components/ui/button.tsx`  
**Figma Name**: `Comp/Button`

### Variants

| Property | Values | Default |
|----------|--------|---------|
| **variant** | `default`, `secondary`, `ghost`, `destructive`, `outline`, `link` | `default` |
| **size** | `sm`, `md`, `lg`, `icon` | `md` |
| **state** | `default`, `hover`, `focus`, `disabled` | `default` |

### Specifications

#### Size: Small (`sm`)
- Height: `36px`
- Padding: `12px 16px`
- Font: Body/Medium (16px)
- Border Radius: `--radius-md` (10px)

#### Size: Medium (`md`) - Default
- Height: `40px`
- Padding: `12px 24px`
- Font: Body/Medium (16px)
- Border Radius: `--radius-md` (10px)

#### Size: Large (`lg`)
- Height: `48px`
- Padding: `16px 32px`
- Font: Body/Medium (16px)
- Border Radius: `--radius-md` (10px)

#### Size: Icon (`icon`)
- Width/Height: `40px`
- Padding: `0`
- Border Radius: `--radius-md` (10px)

### Variant Styles

#### Default
- **Background**: `--accent` (#0066FF)
- **Text**: `--accent-foreground` (#ffffff)
- **Hover**: `--accent-secondary` (#0052cc) + Glow/Accent shadow
- **Focus**: 2px ring `--ring`, 2px offset
- **Disabled**: 50% opacity

#### Secondary
- **Background**: `--secondary` (#1f1f24)
- **Text**: `--secondary-foreground` (#f5f5f7)
- **Hover**: Lighten background by 10%
- **Focus**: Same as default
- **Disabled**: 50% opacity

#### Ghost
- **Background**: `transparent`
- **Text**: `--foreground` (#f5f5f7)
- **Hover**: `--muted` (#2a2a31) background
- **Focus**: Same as default
- **Disabled**: 50% opacity

#### Destructive
- **Background**: `--destructive` (#ef4444)
- **Text**: `--destructive-foreground` (#ffffff)
- **Hover**: Darken 10%
- **Focus**: Same as default
- **Disabled**: 50% opacity

#### Outline
- **Background**: `transparent`
- **Border**: 1px solid `--border` (rgba(255,255,255,0.1))
- **Text**: `--foreground` (#f5f5f7)
- **Hover**: `--muted` (#2a2a31) background
- **Focus**: Same as default
- **Disabled**: 50% opacity

#### Link
- **Background**: `transparent`
- **Text**: `--accent` (#0066FF)
- **Hover**: `--accent-secondary` (#0052cc) + underline
- **Focus**: Ring + underline
- **Disabled**: 50% opacity

---

## 2. Input Component

**File**: `/components/ui/input.tsx`  
**Figma Name**: `Comp/Input`

### Variants

| Property | Values | Default |
|----------|--------|---------|
| **type** | `text`, `email`, `password`, `number` | `text` |
| **state** | `default`, `focus`, `error`, `disabled` | `default` |
| **size** | `sm`, `md`, `lg` | `md` |

### Specifications

#### Size: Small (`sm`)
- Height: `36px`
- Padding: `8px 12px`
- Font: Small (14px)

#### Size: Medium (`md`) - Default
- Height: `40px`
- Padding: `10px 16px`
- Font: Body (16px)

#### Size: Large (`lg`)
- Height: `48px`
- Padding: `12px 20px`
- Font: Body (16px)

### States

#### Default
- **Background**: `--input-background` (#1f1f24)
- **Border**: 1px solid `--border` (rgba(255,255,255,0.1))
- **Text**: `--foreground` (#f5f5f7)
- **Placeholder**: `--muted-foreground` (#a1a1aa)
- **Border Radius**: `--radius-md` (10px)

#### Focus
- **Border**: 2px solid `--ring` (#0066FF)
- **Ring**: 2px ring `--ring`, 2px offset
- **Background**: Same

#### Error
- **Border**: 1px solid `--destructive` (#ef4444)
- **Text**: `--foreground`
- **Helper Text**: `--destructive`

#### Disabled
- **Opacity**: 50%
- **Cursor**: not-allowed
- **Background**: Same

---

## 3. Card Component

**File**: `/components/ui/card.tsx`  
**Figma Name**: `Comp/Card`

### Specifications

- **Background**: `--card` (#151519)
- **Border**: 1px solid `--border` (rgba(255,255,255,0.1))
- **Border Radius**: `--radius-lg` (12px)
- **Padding**: `24px` (default, can vary)
- **Shadow**: Elevation/Md (optional, on hover)

### Subcomponents

#### CardHeader
- **Padding**: `24px 24px 16px`

#### CardTitle
- **Typography**: H3 (24px, Semibold)
- **Color**: `--card-foreground` (#f5f5f7)

#### CardDescription
- **Typography**: Body (16px, Normal)
- **Color**: `--muted-foreground` (#a1a1aa)

#### CardContent
- **Padding**: `24px`

#### CardFooter
- **Padding**: `16px 24px 24px`
- **Border Top**: Optional, 1px solid `--border`

---

## 4. Badge Component

**File**: `/components/ui/badge.tsx`  
**Figma Name**: `Comp/Badge`

### Variants

| Property | Values | Default |
|----------|--------|---------|
| **variant** | `default`, `secondary`, `destructive`, `outline`, `success`, `warning` | `default` |

### Specifications

- **Height**: Auto (inline)
- **Padding**: `4px 12px`
- **Font**: Small (14px, Medium)
- **Border Radius**: `--radius-sm` (8px)

### Variant Styles

#### Default
- **Background**: `--accent` (#0066FF)
- **Text**: `--accent-foreground` (#ffffff)

#### Secondary
- **Background**: `--secondary` (#1f1f24)
- **Text**: `--secondary-foreground` (#f5f5f7)

#### Destructive
- **Background**: `--destructive` (#ef4444)
- **Text**: `--destructive-foreground` (#ffffff)

#### Outline
- **Background**: `transparent`
- **Border**: 1px solid `--border`
- **Text**: `--foreground` (#f5f5f7)

#### Success (Custom)
- **Background**: `--chart-2` (#10b981)
- **Text**: `#ffffff`

#### Warning (Custom)
- **Background**: `--chart-3` (#f59e0b)
- **Text**: `#0a0a0f`

---

## 5. Select Component

**File**: `/components/ui/select.tsx`  
**Figma Name**: `Comp/Select`

### Specifications

#### Trigger (Closed)
- **Height**: `40px`
- **Padding**: `10px 16px`
- **Background**: `--input-background` (#1f1f24)
- **Border**: 1px solid `--border`
- **Border Radius**: `--radius-md` (10px)
- **Icon**: Chevron down (20px)

#### Trigger (Open/Focus)
- **Border**: 2px solid `--ring` (#0066FF)
- **Ring**: 2px ring `--ring`, 2px offset

#### Dropdown Menu
- **Background**: `--popover` (#151519)
- **Border**: 1px solid `--border`
- **Border Radius**: `--radius-md` (10px)
- **Shadow**: Elevation/Lg
- **Max Height**: `300px` (scroll if needed)

#### Menu Item
- **Padding**: `10px 16px`
- **Font**: Body (16px)
- **Hover**: `--muted` (#2a2a31) background
- **Selected**: `--accent` (#0066FF) background, white text

---

## 6. Switch Component

**File**: `/components/ui/switch.tsx`  
**Figma Name**: `Comp/Switch`

### Specifications

#### Container
- **Width**: `44px`
- **Height**: `24px`
- **Border Radius**: `9999px` (pill)
- **Background (Off)**: `--switch-background` (#3f3f46)
- **Background (On)**: `--accent` (#0066FF)

#### Thumb
- **Size**: `20px` circle
- **Background**: `#ffffff`
- **Offset (Off)**: 2px from left
- **Offset (On)**: 2px from right
- **Transition**: 150ms ease

#### States
- **Focus**: 2px ring `--ring`, 2px offset
- **Disabled**: 50% opacity

---

## 7. Checkbox Component

**File**: `/components/ui/checkbox.tsx`  
**Figma Name**: `Comp/Checkbox`

### Specifications

#### Container
- **Size**: `20px` square
- **Border**: 2px solid `--border`
- **Border Radius**: `4px`
- **Background (Unchecked)**: `transparent`
- **Background (Checked)**: `--accent` (#0066FF)

#### Check Icon
- **Size**: `16px`
- **Color**: `--accent-foreground` (#ffffff)
- **Stroke Width**: 2px

#### States
- **Hover**: Border color `--accent`
- **Focus**: 2px ring `--ring`, 2px offset
- **Disabled**: 50% opacity
- **Indeterminate**: Dash icon instead of check

---

## 8. Navbar Component

**File**: `/components/Navbar.tsx`  
**Figma Name**: `Comp/Navbar`

### Specifications

#### Desktop (≥1024px)
- **Height**: `80px`
- **Background**: `--background` (#0a0a0f) with blur
- **Border Bottom**: 1px solid `--border`
- **Position**: Fixed, top, full-width
- **Container**: Max-width 1200px, centered
- **Padding**: `0 32px`

#### Navigation Items
- **Font**: Body/Medium (16px)
- **Color**: `--muted-foreground` (#a1a1aa)
- **Hover**: `--foreground` (#f5f5f7)
- **Active**: `--accent` (#0066FF)
- **Gap**: `32px` between items

#### Logo
- **Font**: H3 (24px, Semibold)
- **Color**: `--foreground` (#f5f5f7)

#### CTA Button
- **Variant**: Button/Default
- **Size**: Medium

#### Mobile (≤1023px)
- **Height**: `64px`
- **Hamburger Icon**: 24px
- **Mobile Menu**: Full-screen overlay
  - **Background**: `--background` (#0a0a0f)
  - **Animation**: Slide from right, 300ms

---

## 9. Footer Component

**File**: `/components/Footer.tsx`  
**Figma Name**: `Comp/Footer`

### Specifications

- **Background**: `--card` (#151519)
- **Border Top**: 1px solid `--border`
- **Padding**: `64px 0` desktop, `48px 0` mobile

#### Layout
- **Container**: Max-width 1200px, centered
- **Columns**: 4 columns desktop, 1 column mobile
- **Gap**: `48px` desktop, `32px` mobile

#### Column Headings
- **Font**: H3 (24px, Semibold)
- **Color**: `--foreground` (#f5f5f7)
- **Margin Bottom**: `16px`

#### Links
- **Font**: Body (16px)
- **Color**: `--muted-foreground` (#a1a1aa)
- **Hover**: `--foreground` (#f5f5f7)
- **Gap**: `12px` vertical

#### Copyright
- **Font**: Small (14px)
- **Color**: `--muted-foreground` (#a1a1aa)
- **Margin Top**: `48px`
- **Border Top**: 1px solid `--border`
- **Padding Top**: `24px`

---

## 10. ProductCard Component

**File**: `/components/ProductCard.tsx`  
**Figma Name**: `Comp/ProductCard`

### Specifications

- **Base**: Card component
- **Padding**: `32px`
- **Border Radius**: `--radius-lg` (12px)
- **Hover Effect**: Lift (-4px) + Elevation/Lg shadow

#### Icon Container
- **Size**: `64px` square
- **Background**: Gradient (accent colors)
- **Border Radius**: `--radius-md` (10px)
- **Icon**: 32px, white

#### Title
- **Font**: H3 (24px, Semibold)
- **Color**: `--foreground` (#f5f5f7)
- **Margin Top**: `16px`

#### Description
- **Font**: Body (16px)
- **Color**: `--muted-foreground` (#a1a1aa)
- **Margin Top**: `8px`

#### CTA Link
- **Font**: Body/Medium (16px)
- **Color**: `--accent` (#0066FF)
- **Hover**: Underline + `--accent-secondary`
- **Margin Top**: `16px`

---

## 11. StepCard Component

**File**: `/components/StepCard.tsx`  
**Figma Name**: `Comp/StepCard`

### Specifications

#### Step Number
- **Size**: `48px` circle
- **Background**: `--accent` (#0066FF)
- **Text**: `--accent-foreground` (#ffffff)
- **Font**: H3 (24px, Semibold)

#### Title
- **Font**: H3 (24px, Semibold)
- **Color**: `--foreground` (#f5f5f7)
- **Margin Top**: `16px`

#### Description
- **Font**: Body (16px)
- **Color**: `--muted-foreground` (#a1a1aa)
- **Margin Top**: `8px`

#### Arrow Connector (Desktop)
- **Icon**: Arrow right (24px)
- **Color**: `--muted` (#2a2a31)
- **Position**: Between cards

---

## 12. TrendBadge Component

**File**: `/components/TrendBadge.tsx`  
**Figma Name**: `Comp/TrendBadge`

### Variants

| Property | Values | Default |
|----------|--------|---------|
| **trend** | `up`, `down`, `stable` | `up` |

### Specifications

- **Base**: Badge component
- **Padding**: `6px 12px`

#### Up
- **Background**: `--chart-2` (#10b981)
- **Text**: `#ffffff`
- **Icon**: Trending up (16px)

#### Down
- **Background**: `--destructive` (#ef4444)
- **Text**: `#ffffff`
- **Icon**: Trending down (16px)

#### Stable
- **Background**: `--muted` (#2a2a31)
- **Text**: `--foreground` (#f5f5f7)
- **Icon**: Minus (16px)

---

## 13. Additional ShadCN Components

All located in `/components/ui/`:

### Dialog
- **Overlay**: `rgba(10, 10, 15, 0.8)` backdrop
- **Content**: `--card` background, centered
- **Max Width**: `500px`
- **Border Radius**: `--radius-lg`
- **Shadow**: Elevation/Lg

### Accordion
- **Trigger**: Full-width, left-aligned
- **Icon**: Chevron down (20px), rotates 180° when open
- **Content**: Padding `16px 0`
- **Border Bottom**: 1px solid `--border`

### Tabs
- **Trigger List**: Border bottom 1px solid `--border`
- **Trigger**: Padding `12px 16px`, active has bottom border (2px, `--accent`)
- **Content**: Padding `24px 0`

### Alert
- **Padding**: `16px`
- **Border**: 1px solid `--border`
- **Border Radius**: `--radius-md`
- **Border Left**: 4px solid (variant color)
- **Icon**: 20px

### Table
- **Header**: Background `--muted`, font weight 600
- **Row**: Border bottom 1px solid `--border`
- **Cell Padding**: `12px 16px`
- **Hover**: `--muted` background

### Tooltip
- **Background**: `--popover` (#151519)
- **Border**: 1px solid `--border`
- **Padding**: `8px 12px`
- **Font**: Small (14px)
- **Border Radius**: `--radius-sm` (8px)
- **Shadow**: Elevation/Md
- **Arrow**: 8px

---

## 14. Component State Matrix

### Interactive States (All Components)

| State | Visual Treatment |
|-------|------------------|
| **Default** | Base styles |
| **Hover** | Background change + optional shadow/scale |
| **Focus** | 2px ring `--ring` (#0066FF), 2px offset |
| **Active/Pressed** | Slight scale down (0.98) |
| **Disabled** | 50% opacity, cursor: not-allowed |
| **Error** | Border color `--destructive`, helper text red |

### Animation Durations

| Interaction | Duration | Easing |
|-------------|----------|--------|
| Hover | 150ms | ease-in-out |
| Focus | 0ms | instant |
| Click/Active | 100ms | ease-in |
| Accordion expand | 200ms | ease-out |
| Dialog open | 300ms | ease-out |
| Tooltip | 150ms | ease-in-out |

---

## 15. Icon Usage

**Library**: Lucide React (https://lucide.dev/)

### Standard Sizes

| Context | Size |
|---------|------|
| Small text/inline | 16px |
| Body text/buttons | 20px |
| Card icons | 24px |
| Hero/feature icons | 32px |
| Large illustrations | 48px+ |

### Common Icons

- `Menu` - Hamburger menu
- `X` - Close
- `ChevronDown` - Dropdowns, accordions
- `Check` - Checkboxes, success
- `AlertCircle` - Warnings
- `Info` - Information
- `TrendingUp/Down` - Trends
- `ArrowRight` - CTAs, navigation
- `Search` - Search inputs
- `User` - Profile
- `Settings` - Settings

**Color**: Icons inherit text color unless specified otherwise.

---

## 16. Responsive Component Behavior

### Mobile (≤767px)
- Stack vertically
- Full-width buttons
- Larger touch targets (min 44px)
- Simplified navigation (hamburger)
- Single-column cards

### Tablet (768-1023px)
- 2-column grids
- Condensed spacing
- Hybrid navigation

### Desktop (≥1024px)
- Multi-column layouts
- Hover states active
- Full navigation visible
- Optimal spacing

---

## 17. Figma Component Checklist

When building components in Figma:

- [ ] Component name matches code path
- [ ] All variants match props in code
- [ ] States (hover, focus, disabled) are variants, not separate components
- [ ] All colors use variables (no hardcoded hex)
- [ ] All text uses named text styles
- [ ] All spacing uses Auto Layout with token-based gaps
- [ ] All border radii use radius variables
- [ ] All shadows use effect styles
- [ ] Icons are properly sized and colored
- [ ] Component is responsive (set constraints)
- [ ] Export settings configured if applicable

---

## 18. Component Import Guide

For engineers receiving Figma designs:

1. **Identify component** in Figma by name (e.g., `Comp/Button/Primary`)
2. **Map to code file** (e.g., `/components/ui/button.tsx`)
3. **Check variant props** match TypeScript interface
4. **Verify token usage** (colors, spacing, typography)
5. **Implement exactly** as designed (no interpretation)

---

**End of Component Specifications**

For questions or new component requests, consult the codebase first.