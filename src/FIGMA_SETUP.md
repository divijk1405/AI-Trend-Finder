# Figma Setup Guide
## Step-by-Step Instructions for Designers

This guide walks you through setting up a Figma design file that perfectly matches the Trend Radar codebase.

---

## Prerequisites

- Figma account (Professional or higher for full variables support)
- Access to the Trend Radar codebase or `design-tokens.json` file
- Inter font family installed (or accessible via Google Fonts in Figma)

---

## Step 1: Create New Figma File

1. **Create a new Figma design file** named "Trend Radar Design System"
2. **Set up pages**:
   - Cover
   - Design Tokens
   - Components
   - Desktop (1440px)
   - Tablet (768px)
   - Mobile (390px)
   - Handoff Notes

---

## Step 2: Import Design Tokens (Recommended)

### Option A: Using Tokens Studio Plugin

1. **Install Tokens Studio for Figma**:
   - Go to Plugins → Browse plugins
   - Search for "Tokens Studio for Figma"
   - Install and open

2. **Import `design-tokens.json`**:
   - Click "Import" in Tokens Studio
   - Select `/design-tokens.json` from the project root
   - Tokens will be automatically created as Figma variables

3. **Sync to Figma Variables**:
   - In Tokens Studio, click "Push to Figma"
   - Review the variable collections
   - Confirm sync

### Option B: Manual Setup (if no plugin)

Continue to Step 3 for manual variable creation.

---

## Step 3: Create Variable Collections (Manual)

### 3.1 Color Variables

1. **Go to "Design Tokens" page**
2. **Open Local Variables panel** (Ctrl/Cmd + /)
3. **Create a new collection** named "Color"
4. **Add color variables**:

#### Surface Colors
```
background:           #0a0a0f
foreground:           #f5f5f7
card:                 #151519
card-foreground:      #f5f5f7
popover:              #151519
popover-foreground:   #f5f5f7
primary:              #f5f5f7
primary-foreground:   #0a0a0f
secondary:            #1f1f24
secondary-foreground: #f5f5f7
muted:                #2a2a31
muted-foreground:     #a1a1aa
input:                transparent
input-background:     #1f1f24
switch-background:    #3f3f46
```

#### Semantic Colors
```
accent:               #0066FF
accent-foreground:    #ffffff
accent-secondary:     #0052cc
destructive:          #ef4444
destructive-foreground: #ffffff
border:               rgba(255, 255, 255, 0.1)
ring:                 #0066FF
```

#### Chart Colors
```
chart-1:              #3b82f6
chart-2:              #10b981
chart-3:              #f59e0b
chart-4:              #8b5cf6
chart-5:              #ef4444
```

**Tip**: Use folders/groups to organize: `color/surface/`, `color/semantic/`, `color/charts/`

### 3.2 Typography Variables

**Create a new collection** named "Typography"

#### Font Size
```
display:  56px
h1:       44px
h2:       32px
h3:       24px
base:     16px
small:    14px
```

#### Line Height
```
display-lh:  64px
h1-lh:       52px
h2-lh:       40px
h3-lh:       32px
base-lh:     24px
small-lh:    20px
```

#### Font Weight
```
semibold:  600
medium:    500
normal:    400
```

### 3.3 Spacing Variables

**Create a new collection** named "Spacing"

```
1:   4px
2:   8px
3:   12px
4:   16px
5:   20px
6:   24px
8:   32px
10:  40px
12:  48px
16:  64px
20:  80px
24:  96px
```

### 3.4 Radius Variables

**Create a new collection** named "Radius"

```
sm:  8px
md:  10px
lg:  12px
xl:  16px
```

### 3.5 Shadow Effect Styles

**Create Effect Styles** (not variables, as Figma handles shadows differently):

1. **Go to Local Styles → Effects**
2. **Create new effect styles**:

#### Elevation/Sm
- Type: Drop Shadow
- X: 0, Y: 1, Blur: 2
- Color: #000000 at 6% opacity

#### Elevation/Md
- Type: Drop Shadow
- X: 0, Y: 4, Blur: 10
- Color: #000000 at 10% opacity

#### Elevation/Lg
- Type: Drop Shadow
- X: 0, Y: 10, Blur: 24
- Color: #000000 at 14% opacity

#### Glow/Accent
- Type: Drop Shadow
- X: 0, Y: 0, Blur: 20
- Color: #0066FF at 30% opacity

---

## Step 4: Create Text Styles

1. **Go to Local Styles → Text**
2. **Create text styles referencing your typography variables**:

### Display
- **Font**: Inter
- **Weight**: Semibold (600)
- **Size**: 56px (or `{display}` variable)
- **Line Height**: 64px (or `{display-lh}` variable)
- **Letter Spacing**: 0

### H1
- **Font**: Inter
- **Weight**: Semibold (600)
- **Size**: 44px
- **Line Height**: 52px
- **Letter Spacing**: 0

### H2
- **Font**: Inter
- **Weight**: Semibold (600)
- **Size**: 32px
- **Line Height**: 40px
- **Letter Spacing**: 0

### H3
- **Font**: Inter
- **Weight**: Semibold (600)
- **Size**: 24px
- **Line Height**: 32px
- **Letter Spacing**: 0

### Body
- **Font**: Inter
- **Weight**: Regular (400)
- **Size**: 16px
- **Line Height**: 24px
- **Letter Spacing**: 0

### Body/Medium
- **Font**: Inter
- **Weight**: Medium (500)
- **Size**: 16px
- **Line Height**: 24px
- **Letter Spacing**: 0

### Small
- **Font**: Inter
- **Weight**: Regular (400)
- **Size**: 14px
- **Line Height**: 20px
- **Letter Spacing**: 0

**Important**: Apply these styles to all text layers. Never use local overrides.

---

## Step 5: Set Up Grid System

### Desktop Frames (1440px width)
1. **Create a frame**: 1440px wide
2. **Add Layout Grid**:
   - Type: Columns
   - Count: 12
   - Margin: 120px (centers 1200px content)
   - Gutter: 24px
   - Color: Accent at 10% opacity

### Tablet Frames (768px width)
1. **Create a frame**: 768px wide
2. **Add Layout Grid**:
   - Type: Columns
   - Count: 12
   - Margin: 32px
   - Gutter: 16px

### Mobile Frames (390px width)
1. **Create a frame**: 390px wide
2. **Add Layout Grid**:
   - Type: Columns
   - Count: 4
   - Margin: 16px
   - Gutter: 16px

**Save these as reusable frame templates**.

---

## Step 6: Build Component Library

Follow the **[COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)** document to build each component.

### Component Naming Convention

Use forward slashes for hierarchy:

```
Comp/Button/Primary
Comp/Button/Secondary
Comp/Button/Ghost
Comp/Input/Text
Comp/Card/Default
Comp/Badge/Default
Comp/Navbar
Comp/Footer
```

### Creating Component Variants

#### Example: Button Component

1. **Create base button** (40px height, padding 12px 24px)
2. **Convert to component** (Ctrl/Cmd + Alt + K)
3. **Name it** `Comp/Button`
4. **Add variant properties**:
   - `variant`: default, secondary, ghost, destructive, outline, link
   - `size`: sm, md, lg, icon
   - `state`: default, hover, focus, disabled

5. **Style each variant**:
   - Use **color variables** for backgrounds/text
   - Use **spacing variables** for padding
   - Use **radius variables** for border radius
   - Use **effect styles** for shadows

6. **Create all combinations** in the variant matrix

#### Repeat for All Components

See [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md) for detailed specs on:
- Button
- Input
- Card
- Badge
- Select
- Switch
- Checkbox
- Navbar
- Footer
- ProductCard
- StepCard
- TrendBadge
- And all ShadCN UI components

---

## Step 7: Use Auto Layout Everywhere

**Critical**: Never use absolute positioning.

### For Every Component/Frame:

1. **Select the frame**
2. **Press Shift + A** to add Auto Layout
3. **Set direction**: Horizontal or Vertical (match the layout)
4. **Set gap**: Use spacing variables (e.g., 16px, 24px)
5. **Set padding**: Use spacing variables
6. **Set alignment**: Left/Center/Right, Top/Center/Bottom
7. **Set resizing**: Hug contents or Fill container

### Setting Constraints

For responsive elements:
- **Desktop**: Pin Left & Right for full-width; center for content
- **Tablet**: Scale or Left & Right
- **Mobile**: Left & Right (full-width), stack vertically

---

## Step 8: Design Pages

### 8.1 Create Page Layouts

For each of the 9 pages (Home, How It Works, Product, Pricing, About, FAQ, Contact, Privacy, Terms):

1. **Create Desktop frame** (1440px)
2. **Create Tablet frame** (768px) for key pages
3. **Create Mobile frame** (390px)

### 8.2 Reference Components

**Never detach components**. Always use instances.

1. **Insert component**: Assets panel → Drag component
2. **Swap variants**: Use right sidebar to change properties
3. **Override text/icons**: Select nested layers, change content
4. **Keep styles intact**: Don't modify colors/spacing locally

### 8.3 Apply Grid

- Snap all content to the 12-column grid
- Use Auto Layout for all sections
- Maintain consistent vertical rhythm (use spacing scale)

---

## Step 9: Export Assets

### Icons (SVG)
1. **Select icon layer**
2. **Add export setting**: SVG
3. **Name semantically**: `icon-check`, `icon-arrow-right`
4. **Mark for export**

### Images (PNG)
1. **Select image layer**
2. **Add export settings**: PNG @1x, PNG @2x
3. **Use exact pixel dimensions** from code
4. **Name semantically**: `hero-illustration@1x.png`

### Cleanup
- **Delete hidden layers**
- **Remove off-canvas elements**
- **Remove unused components**

---

## Step 10: Create Handoff Page

On the "Handoff Notes" page, include:

1. **Token Table**: List all variables with values
2. **Component Map**: Table of components with variant properties
3. **Breakpoint Rules**: How layouts respond at each size
4. **Font Sources**: Link to Google Fonts or WOFF2 files
5. **Export List**: All assets, formats, sizes
6. **Success Statement**: "Zero visual diffs vs. running code"

Example layout:
```
┌─────────────────────────────────────┐
│ TREND RADAR DESIGN HANDOFF          │
│ Version 1.0 | September 30, 2025    │
├─────────────────────────────────────┤
│                                     │
│ [Token Tables]                      │
│ [Component Matrix]                  │
│ [Breakpoints & Responsive Rules]    │
│ [Font Sources]                      │
│ [Asset Export List]                 │
│                                     │
└─────────────────────────────────────┘
```

---

## Step 11: Quality Assurance Checklist

Before handing off to engineers:

### Variables & Styles
- [ ] All colors use variables (no hardcoded hex)
- [ ] All text uses named text styles (no local overrides)
- [ ] All spacing uses Auto Layout with variable-based gaps/padding
- [ ] All border radii reference radius variables
- [ ] All shadows use effect styles

### Components
- [ ] All components have complete variant matrices
- [ ] Component names match code paths
- [ ] No detached component instances
- [ ] All states documented (hover, focus, disabled)

### Layout
- [ ] All frames use Auto Layout (no absolute positioning)
- [ ] Grids applied to all page frames
- [ ] Content aligns to grid columns
- [ ] Responsive constraints set correctly

### Pages
- [ ] All 9 pages designed at Desktop, Tablet, Mobile sizes
- [ ] Line wrapping matches expected behavior
- [ ] Vertical rhythm consistent (spacing scale)
- [ ] No content extends beyond frame bounds

### Assets
- [ ] All icons exported as SVG
- [ ] All images exported at @1x and @2x
- [ ] Semantic filenames used
- [ ] No hidden or duplicate layers

### Documentation
- [ ] Handoff page created with all required info
- [ ] Annotations added where needed
- [ ] Edge cases documented
- [ ] Known limitations noted

---

## Step 12: Share with Engineers

### Publish to Figma
1. **Publish component library** (if separate file)
2. **Share link** with "Can view" access
3. **Enable Dev Mode** for engineers

### Provide Alongside
- `design-tokens.json` file
- Link to `DESIGN_HANDOFF_GUIDE.md`
- Link to `COMPONENT_SPECIFICATIONS.md`
- Any custom fonts (if self-hosting)

### Developer Handoff
Engineers should be able to:
1. **Inspect** any element and see variable names (not just hex values)
2. **Map** variable names directly to CSS variables in code
3. **Export** assets with correct naming and formats
4. **Build** components with exact Tailwind classes
5. **Achieve** pixel-perfect parity at all breakpoints

---

## Step 13: Iteration & Updates

### When Code Changes
1. **Engineer updates** `/styles/globals.css`
2. **Engineer runs** `npm run export-tokens`
3. **Designer imports** new `design-tokens.json`
4. **Tokens auto-update** in Figma (if using plugin)

### When Design Changes
1. **Designer proposes** new token/component
2. **Designer creates** in Figma using new variable
3. **Engineer reviews** and implements in code first
4. **Designer updates** Figma to match final code implementation

**Principle**: Code is source of truth. Figma reflects code.

---

## Troubleshooting

### Variables Not Showing in Inspect
- Make sure you're using Figma Professional or higher
- Check that variables are published to the file (not just collection)
- Restart Figma if variables don't appear

### Text Styles Not Applying
- Ensure Inter font is loaded (check missing fonts panel)
- Verify text style references correct variables
- Check for local overrides (remove them)

### Auto Layout Not Working as Expected
- Ensure all nested elements also use Auto Layout
- Check resizing constraints (Hug vs. Fill)
- Verify gap/padding values use spacing scale

### Component Variants Missing
- Check variant property names match exactly
- Ensure all combinations are created in matrix
- Verify no detached instances exist

### Colors Look Different
- Check color space (RGB vs. RGBA)
- Verify opacity values (especially for `border`)
- Ensure dark mode is active if applicable

---

## Resources

- **Design Handoff Guide**: [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)
- **Component Specs**: [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
- **Design Tokens**: [design-tokens.json](./design-tokens.json)
- **Figma Variables Docs**: https://help.figma.com/hc/en-us/articles/15339657135383
- **Tokens Studio Plugin**: https://www.figma.com/community/plugin/843461159747178978
- **Inter Font**: https://fonts.google.com/specimen/Inter
- **Lucide Icons**: https://lucide.dev/

---

## Quick Reference

### Key Variable Collections
- **Color**: Surface, semantic, charts
- **Typography**: Size, line height, weight
- **Spacing**: 1-24 scale (4px - 96px)
- **Radius**: sm, md, lg, xl
- **Shadows**: Effect styles (Elevation/Sm, Md, Lg)

### Breakpoints
- **Desktop**: 1440px
- **Tablet**: 768px
- **Mobile**: 390px

### Grid
- **Desktop**: 12 columns, 1200px content, 120px margin
- **Tablet**: 12 columns, 32px margin
- **Mobile**: 4 columns, 16px margin

### Text Styles
- Display (56/64), H1 (44/52), H2 (32/40), H3 (24/32), Body (16/24), Small (14/20)

### Component Naming
- `Comp/[Component]/[Variant]`
- Example: `Comp/Button/Primary`

---

**Good luck! If you encounter any issues, refer to the codebase at `/styles/globals.css` and `/components/` for the source of truth.**