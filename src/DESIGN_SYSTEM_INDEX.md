# Trend Radar Design System Documentation Index

Welcome to the comprehensive design system documentation for **Trend Radar**. This index helps you navigate all design handoff materials.

---

## 📚 Documentation Overview

This documentation package enables **perfect code-to-Figma parity** by establishing the codebase as the source of truth.

### For Designers 🎨
Start here to create Figma designs that match the running code exactly.

### For Engineers 💻
Use these docs to understand the design system and implement new features consistently.

---

## 🗂️ Documentation Files

### 1. **[DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)**
**Primary Reference Document**

Complete guide covering:
- Token model (colors, typography, spacing, radius, shadows)
- Component system architecture
- Layout & responsive behavior
- Typography guidelines
- Color & accessibility standards
- Asset export specifications
- Animation & interaction specs
- Handoff deliverables checklist

**Read this first** to understand the principles and structure.

---

### 2. **[COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)**
**Component Library Reference**

Detailed specifications for all 50+ components:

#### ShadCN UI Components
- Button (6 variants, 4 sizes, 4 states)
- Input (4 types, 4 states, 3 sizes)
- Card (with subcomponents)
- Badge (6 variants)
- Select, Switch, Checkbox
- Dialog, Accordion, Tabs
- Alert, Table, Tooltip
- And 30+ more...

#### Custom Components
- Navbar (desktop + mobile)
- Footer
- ProductCard
- StepCard
- TrendBadge

Each component includes:
- Variant properties
- Size specifications
- State definitions
- Color usage
- Spacing/padding
- Typography
- Icons
- Hover/focus behaviors

---

### 3. **[FIGMA_SETUP.md](./FIGMA_SETUP.md)**
**Step-by-Step Designer Guide**

Complete walkthrough for setting up Figma:

**13 Steps to Perfect Parity**:
1. Create new Figma file
2. Import design tokens
3. Create variable collections (manual method)
4. Create text styles
5. Set up grid system
6. Build component library
7. Use Auto Layout everywhere
8. Design pages
9. Export assets
10. Create handoff page
11. QA checklist
12. Share with engineers
13. Iteration & updates

Includes:
- Tokens Studio plugin instructions
- Manual variable setup
- Grid configurations for all breakpoints
- Auto Layout best practices
- Troubleshooting section
- Quick reference

---

### 4. **[design-tokens.json](./design-tokens.json)**
**Machine-Readable Token File**

JSON export of all design tokens for import into Figma:

```json
{
  "color": { ... },
  "typography": { ... },
  "spacing": { ... },
  "radius": { ... },
  "shadow": { ... },
  "breakpoints": { ... }
}
```

**Compatible with**:
- Tokens Studio for Figma
- Style Dictionary
- Design token pipelines

**Generate fresh export**: `npm run export-tokens`

---

### 5. **[scripts/export-tokens.mjs](./scripts/export-tokens.mjs)**
**Token Export Script**

Node.js script that:
- Reads `/styles/globals.css`
- Extracts all CSS variables
- Categorizes into token types
- Exports to `design-tokens.json`

**Usage**:
```bash
npm run export-tokens
```

**Output**: Token summary + JSON file for Figma import

---

## 🎯 Quick Start by Role

### 👩‍🎨 I'm a Designer

**Goal**: Create Figma designs that match the code

1. **Read**: [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md) (overview)
2. **Follow**: [FIGMA_SETUP.md](./FIGMA_SETUP.md) (step-by-step setup)
3. **Reference**: [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md) (build components)
4. **Import**: [design-tokens.json](./design-tokens.json) (into Figma)

**Deliverable**: Figma file with zero visual diffs vs. running code

---

### 👨‍💻 I'm an Engineer

**Goal**: Implement designs with pixel-perfect accuracy

1. **Review**: [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md) (understand tokens)
2. **Map**: Figma variables → CSS variables in `/styles/globals.css`
3. **Build**: Components using [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
4. **Verify**: Visual QA at all breakpoints

**Tools**:
- CSS variables in `/styles/globals.css`
- Component files in `/components/`
- Design token export: `npm run export-tokens`

---

### 🤝 I'm a Product Manager / Stakeholder

**Goal**: Understand the design system

- **Design Principles**: Code is source of truth, Figma reflects code
- **Components**: 50+ reusable UI components
- **Pages**: 9 complete pages (Home, Product, Pricing, etc.)
- **Theme**: Dark theme with enterprise-clean aesthetic
- **Accessibility**: WCAG AA compliant

**Key Documents**:
- [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md) - System overview
- [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md) - What we can build with

---

## 📐 Design Token Categories

### Colors
- **Surface**: background, foreground, card, popover, primary, secondary, muted
- **Semantic**: accent (#0066FF), destructive, border, ring
- **Charts**: 5-color palette for data visualization

### Typography
- **Sizes**: Display (56px), H1 (44px), H2 (32px), H3 (24px), Body (16px), Small (14px)
- **Weights**: Semibold (600), Medium (500), Normal (400)
- **Family**: Inter (Google Fonts)

### Spacing
- **Scale**: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96px
- **Usage**: Padding, gaps, margins

### Radius
- **Sizes**: sm (8px), md (10px), lg (12px), xl (16px)

### Shadows
- **Elevation**: sm, md, lg
- **Accent Glow**: For interactive elements

### Breakpoints
- **Mobile**: 0-767px (390px design)
- **Tablet**: 768-1023px (768px design)
- **Desktop**: 1024px+ (1440px design)

---

## 🏗️ System Architecture

### File Structure
```
/
├── styles/
│   └── globals.css          # Source of truth for tokens
├── components/
│   ├── ui/                  # ShadCN UI components (40+)
│   ├── Navbar.tsx           # Custom navigation
│   ├── Footer.tsx           # Custom footer
│   ├── ProductCard.tsx      # Feature card
│   ├── StepCard.tsx         # Process step
│   └── pages/               # 9 page components
├── scripts/
│   └── export-tokens.mjs    # Token export script
├── design-tokens.json       # Machine-readable tokens
├── DESIGN_HANDOFF_GUIDE.md
├── COMPONENT_SPECIFICATIONS.md
└── FIGMA_SETUP.md
```

### Workflow

```
┌─────────────────────────────────────────────────────────┐
│                    CODE (Source of Truth)               │
│                   /styles/globals.css                   │
└─────────────────────┬───────────────────────────────────┘
                      │
                      │ npm run export-tokens
                      ▼
              ┌───────────────────┐
              │ design-tokens.json │
              └─────────┬─────────┘
                        │
                        │ Import to Figma
                        ▼
              ┌──────────────────────┐
              │   FIGMA (Reflection)  │
              │   Design Library      │
              └──────────┬────────────┘
                         │
                         │ Handoff
                         ▼
              ┌──────────────────────┐
              │   ENGINEER           │
              │   Implements design   │
              └──────────────────────┘
```

---

## ✅ Handoff Checklist

### Designer Deliverables
- [ ] Figma file with all 9 pages
- [ ] Desktop (1440px), Tablet (768px), Mobile (390px) layouts
- [ ] All colors use variables (no hardcoded hex)
- [ ] All text uses named text styles
- [ ] All spacing uses Auto Layout with token-based values
- [ ] Component library with complete variant matrices
- [ ] Handoff notes page with token tables
- [ ] Assets marked for export (SVG icons, PNG images @1x/@2x)
- [ ] Interactive states documented (hover, focus, disabled)
- [ ] Responsive behavior specified

### Engineer Acceptance Criteria
- [ ] Zero visual diffs vs. Figma at all breakpoints
- [ ] All tokens map 1:1 from Figma to CSS
- [ ] Components render with exact spacing/colors
- [ ] Fonts load correctly with exact weights
- [ ] Images/icons at correct intrinsic sizes
- [ ] Hover/focus states match specifications
- [ ] Responsive behavior matches Figma frames
- [ ] Accessibility standards met (WCAG AA)

---

## 🔄 Keeping In Sync

### When Code Changes
1. Engineer updates `/styles/globals.css` with new token
2. Engineer runs `npm run export-tokens`
3. Engineer shares updated `design-tokens.json`
4. Designer imports to Figma (via Tokens Studio or manually)
5. Designer updates affected components/pages

### When Design Changes
1. Designer proposes new component/token in Figma
2. Designer documents specification
3. Engineer reviews and implements in code first
4. Engineer exports tokens
5. Designer updates Figma to match final implementation

**Golden Rule**: Code is source of truth. Never ship a design token that doesn't exist in code.

---

## 🎨 Design Principles

### 1. Token-Driven Design
Every color, spacing, size, and shadow must reference a named token.

### 2. Component-Based
Build with reusable components; never duplicate or detach.

### 3. Auto Layout First
Use Auto Layout for all layouts; absolute positioning is forbidden.

### 4. Responsive by Default
Design at all three breakpoints; ensure graceful scaling.

### 5. Accessible
Meet WCAG AA contrast ratios; provide focus states.

### 6. Consistent Motion
Use defined durations/easings; document all animations.

### 7. Semantic Naming
Name components and tokens based on purpose, not appearance.

### 8. Code Parity
Figma must visually match running code at all times.

---

## 🛠️ Tools & Resources

### Required Tools
- **Figma** (Professional plan for full variables support)
- **Node.js** (v18+ for token export script)
- **VS Code** (or preferred code editor)

### Recommended Figma Plugins
- **Tokens Studio for Figma**: Import/export design tokens
- **Figma to Code**: Inspect CSS-like code output
- **A11y - Color Contrast Checker**: Verify accessibility

### Fonts
- **Inter**: https://fonts.google.com/specimen/Inter
- **Weights**: 400 (Regular), 500 (Medium), 600 (Semibold)
- **Hosting**: Google Fonts CDN or self-hosted WOFF2

### Icon Library
- **Lucide React**: https://lucide.dev/
- **Usage**: Import as React components
- **Sizes**: 16, 20, 24, 32px
- **Stroke**: 2px default

### Color Tools
- **Contrast Checker**: https://webaim.org/resources/contrastchecker/
- **Palette Generator**: https://coolors.co/

---

## 📞 Support & Questions

### For Token Questions
1. Check `/styles/globals.css` for current values
2. Refer to [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)
3. Run `npm run export-tokens` for fresh export

### For Component Questions
1. Check `/components/` directory for implementation
2. Refer to [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
3. Review component file directly for props/variants

### For Setup Questions
1. Follow [FIGMA_SETUP.md](./FIGMA_SETUP.md) step-by-step
2. Check troubleshooting section
3. Verify prerequisites (Figma plan, fonts, etc.)

### Process for New Additions
1. **Propose**: Document the new token/component need
2. **Review**: Discuss with team (design + engineering)
3. **Implement in Code**: Engineer adds to codebase first
4. **Export**: Run `npm run export-tokens`
5. **Update Figma**: Designer syncs to match code
6. **Document**: Update relevant markdown files

---

## 📊 Metrics & Success

### Visual Parity
- **Goal**: 0 pixel differences between Figma and running code
- **Measurement**: Side-by-side screenshot comparison at breakpoints
- **Acceptable Variance**: ±1px due to browser font rendering

### Token Coverage
- **Goal**: 100% of design uses named tokens (no hardcoded values)
- **Measurement**: Figma inspection + code review
- **Acceptable**: Emergency overrides documented as tech debt

### Component Reuse
- **Goal**: 95%+ of UI built from library components
- **Measurement**: Component instance count vs. unique designs
- **Acceptable**: New components for genuinely new patterns

### Handoff Efficiency
- **Goal**: Zero back-and-forth on token/spacing questions
- **Measurement**: Time from design handoff to implementation
- **Acceptable**: Clarification only on interaction/animation details

---

## 🗺️ Roadmap

### Current State (v1.0)
✅ Complete dark theme implementation  
✅ 9 pages fully designed and coded  
✅ 50+ components in library  
✅ Token system established  
✅ Comprehensive documentation  

### Future Enhancements
- [ ] Light theme mode (optional)
- [ ] Additional chart/visualization components
- [ ] Advanced animation library
- [ ] Accessibility audit and improvements
- [ ] Performance optimization tokens
- [ ] Internationalization support

---

## 📄 Version History

| Version | Date       | Changes                                    |
|---------|------------|--------------------------------------------|
| 1.0     | 2025-09-30 | Initial design system documentation        |

---

## 📝 License & Usage

This design system documentation is part of the Trend Radar project.

**For Internal Use**: These guidelines are for Trend Radar team members.

**External Designers**: Follow these specifications exactly when creating designs for Trend Radar.

**Attribution**: Inter font by Rasmus Andersson (SIL Open Font License), Lucide icons by Lucide Contributors (ISC License).

---

## 🚀 Getting Started (30-Second Summary)

### Designers
1. Open [FIGMA_SETUP.md](./FIGMA_SETUP.md)
2. Import [design-tokens.json](./design-tokens.json) to Figma
3. Build components using [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
4. Design pages following token/component system

### Engineers
1. Review [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)
2. Map Figma variables to `/styles/globals.css`
3. Build using components from `/components/`
4. QA against Figma at all breakpoints

**Remember**: Code is source of truth. Figma reflects code.

---

**Navigate to any document above to begin. Good luck!** 🎉