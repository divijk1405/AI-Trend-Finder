# Trend Radar

A social trend detection platform that unifies ToS-compliant public signals from Reddit, X, Instagram, TikTok, and licensed sources to detect spikes, cluster topics, and forecast lifecycle stages.

## 🚀 Quick Start

### 📖 First Time? Read This!

**NEW USER?** See **[FRESH_INSTALL_GUIDE.md](./FRESH_INSTALL_GUIDE.md)** for complete step-by-step instructions.

**TL;DR?** See **[TLDR.md](./TLDR.md)** for just the commands.

### First Time Setup (4 Commands)

```bash
# 1. Fix imports (ONE-TIME ONLY!)
npm run fix-imports

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open browser → http://localhost:5173
```

**Why fix imports?** The export includes versioned imports that need removal for npm. See **[QUICK_FIX.md](./QUICK_FIX.md)** or **[FIXES_APPLIED.md](./FIXES_APPLIED.md)**.

### Daily Workflow (After Initial Setup)

```bash
npm run dev         # Start development server
npm run build       # Build for production
npm run preview     # Preview production build
```

Visit `http://localhost:5173` to see the website.

---

## 📚 Documentation

### For First-Time Setup
- **[FRESH_INSTALL_GUIDE.md](./FRESH_INSTALL_GUIDE.md)** - 📖 Complete step-by-step guide (START HERE!)
- **[TLDR.md](./TLDR.md)** - ⚡ Just the commands (quick reference)
- **[INSTALLATION_STEPS.md](./INSTALLATION_STEPS.md)** - ✅ Visual checklist
- **[QUICK_FIX.md](./QUICK_FIX.md)** - ⚠️ Fix import errors
- **[FIXES_APPLIED.md](./FIXES_APPLIED.md)** - What was fixed and why
- **[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)** - Error solutions
- **[QUICK_START.md](./QUICK_START.md)** - Alternative setup guide

### For Designers
- **[DESIGN_SYSTEM_INDEX.md](./DESIGN_SYSTEM_INDEX.md)** - Design system overview
- **[DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)** - Code→Figma parity guide
- **[COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)** - Component library reference
- **[FIGMA_SETUP.md](./FIGMA_SETUP.md)** - Step-by-step Figma setup
- **[design-tokens.json](./design-tokens.json)** - Design tokens for import

### For Developers
- **[PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)** - Codebase organization
- **[FILE_ORGANIZATION.md](./FILE_ORGANIZATION.md)** - File structure details
- **[DOCUMENTATION_INDEX.md](./DOCUMENTATION_INDEX.md)** - All documentation files

### For Deployment
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - Deployment instructions
- **[EXPORT_INSTRUCTIONS.md](./EXPORT_INSTRUCTIONS.md)** - Export package guide

---

## 🎨 Design System

The project uses a **token-based design system** where the **code is the source of truth**.

### Design Tokens
- **Colors**: Dark theme with accent #0066FF
- **Typography**: Inter font, 6 sizes (Display, H1-H3, Body, Small)
- **Spacing**: 4-96px scale
- **Radius**: 8-16px scale
- **Shadows**: 3-level elevation system

### Export Tokens
```bash
npm run export-tokens
```
Generates `design-tokens.json` for Figma import.

---

## 🏗️ Tech Stack

- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS v4 with CSS Variables
- **UI Components**: ShadCN UI (40+ components)
- **Animations**: Motion/React (Framer Motion)
- **Icons**: Lucide React
- **Charts**: Recharts

---

## 📁 Project Structure

```
/
├── App.tsx                      # Main app component
├── components/
│   ├── ui/                      # ShadCN UI components (40+)
│   ├── Navbar.tsx               # Navigation
│   ├── Footer.tsx               # Footer
│   ├── ProductCard.tsx          # Feature cards
│   ├── StepCard.tsx             # Process steps
│   ├── TrendBadge.tsx           # Trend indicators
│   └── pages/                   # Page components
│       ├── Home.tsx
│       ├── HowItWorks.tsx
│       ├── Product.tsx
│       ├── Pricing.tsx
│       ├── About.tsx
│       ├── FAQ.tsx
│       ├── Contact.tsx
│       ├── Privacy.tsx
│       └── Terms.tsx
├── styles/
│   └── globals.css              # Design tokens (source of truth)
├── scripts/
│   └── export-tokens.mjs        # Token export script
├── public/
│   └── favicon.svg
└── [documentation files]
```

---

## 🌐 Pages

The website includes 9 complete pages:

1. **Home** - Hero, features, CTA
2. **How It Works** - Process explanation
3. **Product** - Feature showcase
4. **Pricing** - Pricing plans
5. **About** - Company information
6. **FAQ** - Frequently asked questions
7. **Contact** - Contact form
8. **Privacy** - Privacy policy
9. **Terms** - Terms of service

All pages are fully responsive (Desktop 1440px, Tablet 768px, Mobile 390px).

---

## 🎯 Features

- ✅ **Full Dark Theme** - Enterprise-clean aesthetic
- ✅ **Responsive Design** - Mobile, tablet, desktop optimized
- ✅ **Smooth Animations** - Motion/React page transitions
- ✅ **Component Library** - 50+ reusable components
- ✅ **Token System** - Design tokens for consistency
- ✅ **Hash-Based Routing** - Client-side navigation
- ✅ **Accessibility** - WCAG AA compliant
- ✅ **Type Safety** - Full TypeScript coverage

---

## 🛠️ Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm run verify       # Verify project setup
npm run export-tokens # Export design tokens to JSON
```

### Environment

- **Node.js**: v18+ required
- **Package Manager**: npm
- **Browser**: Modern browsers (Chrome, Firefox, Safari, Edge)

---

## 🎨 Design System Workflow

### For Designers Creating Figma Files

1. **Import tokens**: Use `design-tokens.json` with Tokens Studio plugin
2. **Follow guide**: [FIGMA_SETUP.md](./FIGMA_SETUP.md) for step-by-step instructions
3. **Build components**: Reference [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
4. **Maintain parity**: Use [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md) for guidelines

### For Engineers Implementing Designs

1. **Review handoff**: Check [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)
2. **Map tokens**: Figma variables → CSS variables in `/styles/globals.css`
3. **Use components**: Reuse existing components from `/components/`
4. **QA visually**: Compare running app to Figma at all breakpoints

**Golden Rule**: Code is source of truth. Figma reflects code.

---

## 📦 Component Library

### ShadCN UI Components (40+)
Accordion, Alert, Avatar, Badge, Breadcrumb, Button, Calendar, Card, Carousel, Chart, Checkbox, Collapsible, Command, Context Menu, Dialog, Drawer, Dropdown Menu, Form, Hover Card, Input, Label, Menubar, Navigation Menu, Pagination, Popover, Progress, Radio Group, Scroll Area, Select, Separator, Sheet, Sidebar, Skeleton, Slider, Sonner (Toast), Switch, Table, Tabs, Textarea, Toggle, Toggle Group, Tooltip

### Custom Components
- **Navbar**: Responsive navigation with mobile menu
- **Footer**: Multi-column footer with links
- **ProductCard**: Feature showcase card
- **StepCard**: Process step card
- **TrendBadge**: Trend indicator badge

---

## 🎨 Color Palette

### Primary Colors
- **Background**: `#0a0a0f` - Deep dark blue
- **Foreground**: `#f5f5f7` - Near white
- **Accent**: `#0066FF` - Bright blue (brand color)
- **Accent Secondary**: `#0052cc` - Darker blue (hover)

### Surface Colors
- **Card**: `#151519` - Slightly lighter than background
- **Secondary**: `#1f1f24` - Input backgrounds
- **Muted**: `#2a2a31` - Disabled states

### Semantic Colors
- **Destructive**: `#ef4444` - Error states
- **Border**: `rgba(255, 255, 255, 0.1)` - 10% white

### Chart Colors
- Blue (`#3b82f6`), Green (`#10b981`), Amber (`#f59e0b`), Purple (`#8b5cf6`), Red (`#ef4444`)

---

## 📱 Responsive Breakpoints

| Breakpoint | Width | Usage |
|------------|-------|-------|
| Mobile | 0-767px | Single column, stacked layout |
| Tablet | 768-1023px | 2-column layouts, condensed spacing |
| Desktop | 1024px+ | Multi-column, full navigation |

Design frames: **390px** (mobile), **768px** (tablet), **1440px** (desktop)

---

## ♿ Accessibility

- **WCAG AA Compliant**: All text meets contrast ratios
- **Keyboard Navigation**: Focus states on all interactive elements
- **Semantic HTML**: Proper heading hierarchy, landmarks
- **ARIA Labels**: Screen reader support
- **Focus Rings**: 2px ring on focus, `--ring` color

---

## 📄 License

This project is for Trend Radar. See individual component licenses:
- **Inter Font**: SIL Open Font License
- **Lucide Icons**: ISC License
- **ShadCN UI**: MIT License
- **React**: MIT License

---

## 🤝 Contributing

### For Team Members

1. **Design Changes**:
   - Propose in Figma with documented tokens
   - Get approval before implementation
   - Implement in code first
   - Export tokens and update Figma to match

2. **Code Changes**:
   - Follow existing token system
   - Use components from library
   - Maintain responsive behavior
   - Update documentation if needed

3. **New Components**:
   - Check if component exists in `/components/ui/`
   - Follow [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
   - Use token-based styling
   - Create Figma component to match

---

## 🐛 Troubleshooting

### Development server won't start
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Build fails
```bash
# Check TypeScript errors
npm run lint

# Verify all dependencies installed
npm run verify
```

### Styles not applying
- Clear browser cache
- Check `/styles/globals.css` is imported in `/src/main.tsx`
- Verify Tailwind v4 is configured in `vite.config.ts`

### Token export fails
```bash
# Ensure Node.js v18+
node --version

# Run script directly
node scripts/export-tokens.mjs
```

---

## 📞 Support

For questions or issues:

1. **Check documentation**: Start with [DOCUMENTATION_INDEX.md](./DOCUMENTATION_INDEX.md)
2. **Review design guide**: [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)
3. **Component reference**: [COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)
4. **Setup issues**: [QUICK_START.md](./QUICK_START.md)

---

## 🗺️ Roadmap

### Current Version (1.0)
- ✅ Complete dark theme
- ✅ 9 pages (all responsive)
- ✅ 50+ components
- ✅ Token system
- ✅ Design handoff documentation

### Future Enhancements
- [ ] Light theme (optional)
- [ ] Additional data visualization components
- [ ] Advanced animations
- [ ] Internationalization
- [ ] Performance optimizations

---

## 📊 Project Stats

- **Components**: 50+ (40+ ShadCN UI + custom)
- **Pages**: 9 (fully responsive)
- **Design Tokens**: 60+ (colors, typography, spacing, etc.)
- **Lines of Code**: ~10,000+
- **Documentation Files**: 15+

---

## 🎉 Getting Started (Quick Version)

```bash
# 1. Install
npm install

# 2. Run
npm run dev

# 3. Open browser
# Visit http://localhost:5173

# 4. (Optional) Export design tokens
npm run export-tokens
```

**That's it!** The website is now running locally.

For detailed setup, read [QUICK_START.md](./QUICK_START.md).  
For design work, read [DESIGN_SYSTEM_INDEX.md](./DESIGN_SYSTEM_INDEX.md).

---

**Built with ❤️ for Trend Radar**