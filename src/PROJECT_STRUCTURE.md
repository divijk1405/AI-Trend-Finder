# 📁 Project Structure - Trend Radar

Visual guide to the complete project structure.

---

## 🎯 Target Structure (After Organization)

This is what your project should look like after moving files to `src/`:

```
trend-radar/
│
├── 📂 src/                              ⭐ MAIN SOURCE CODE
│   ├── 📄 App.tsx                       Main application component
│   ├── 📄 main.tsx                      Entry point (ReactDOM.render)
│   │
│   ├── 📂 components/                   All React components
│   │   │
│   │   ├── 📂 pages/                    ⭐ 9 PAGE COMPONENTS
│   │   │   ├── 📄 Home.tsx              Homepage with hero
│   │   │   ├── 📄 HowItWorks.tsx        6-step process
│   │   │   ├── 📄 Product.tsx           Tabbed features
│   │   │   ├── 📄 Pricing.tsx           3 pricing tiers
│   │   │   ├── 📄 About.tsx             Team info
│   │   │   ├── 📄 FAQ.tsx               Accordion Q&A
│   │   │   ├── 📄 Contact.tsx           Contact form
│   │   │   ├── 📄 Privacy.tsx           Privacy policy
│   │   │   └── 📄 Terms.tsx             Terms of service
│   │   │
│   │   ├── 📂 ui/                       ⭐ 50+ UI COMPONENTS (shadcn)
│   │   │   ├── 📄 accordion.tsx         Accordion component
│   │   │   ├── 📄 alert-dialog.tsx      Alert dialogs
│   │   │   ├── 📄 alert.tsx             Alerts
│   │   │   ├── 📄 aspect-ratio.tsx      Aspect ratios
│   │   │   ├── 📄 avatar.tsx            User avatars
│   │   │   ├── 📄 badge.tsx             Badges
│   │   │   ├── 📄 breadcrumb.tsx        Breadcrumbs
│   │   │   ├── 📄 button.tsx            Buttons ⭐
│   │   │   ├── 📄 calendar.tsx          Date picker
│   │   │   ├── 📄 card.tsx              Cards ⭐
│   │   │   ├── 📄 carousel.tsx          Image carousel
│   │   │   ├── 📄 chart.tsx             Charts (Recharts)
│   │   │   ├── 📄 checkbox.tsx          Checkboxes
│   │   │   ├── 📄 collapsible.tsx       Collapsible sections
│   │   │   ├── 📄 command.tsx           Command palette
│   │   │   ├── 📄 context-menu.tsx      Right-click menus
│   │   │   ├── 📄 dialog.tsx            Modal dialogs
│   │   │   ├── 📄 drawer.tsx            Side drawers
│   │   │   ├── 📄 dropdown-menu.tsx     Dropdown menus
│   │   │   ├── 📄 form.tsx              Form helpers
│   │   │   ├── 📄 hover-card.tsx        Hover cards
│   │   │   ├── 📄 input-otp.tsx         OTP inputs
│   │   │   ├── 📄 input.tsx             Text inputs
│   │   │   ├── 📄 label.tsx             Form labels
│   │   │   ├── 📄 menubar.tsx           Menu bars
│   │   │   ├── 📄 navigation-menu.tsx   Navigation
│   │   │   ├── 📄 pagination.tsx        Pagination
│   │   │   ├── 📄 popover.tsx           Popovers
│   │   │   ├── 📄 progress.tsx          Progress bars
│   │   │   ├── 📄 radio-group.tsx       Radio buttons
│   │   │   ├── 📄 resizable.tsx         Resizable panels
│   │   │   ├── 📄 scroll-area.tsx       Custom scrollbars
│   │   │   ├── 📄 select.tsx            Select dropdowns
│   │   │   ├── 📄 separator.tsx         Dividers
│   │   │   ├── 📄 sheet.tsx             Side sheets
│   │   │   ├── 📄 sidebar.tsx           Sidebars
│   │   │   ├── 📄 skeleton.tsx          Loading skeletons
│   │   │   ├── 📄 slider.tsx            Range sliders
│   │   │   ├── 📄 sonner.tsx            Toast notifications
│   │   │   ├── 📄 switch.tsx            Toggle switches
│   │   │   ├── 📄 table.tsx             Tables
│   │   │   ├── 📄 tabs.tsx              Tabs ⭐
│   │   │   ├── 📄 textarea.tsx          Text areas
│   │   │   ├── 📄 toggle-group.tsx      Toggle groups
│   │   │   ├── 📄 toggle.tsx            Toggles
│   │   │   ├── 📄 tooltip.tsx           Tooltips
│   │   │   ├── 📄 use-mobile.ts         Mobile detection hook
│   │   │   └── 📄 utils.ts              Utility functions
│   │   │
│   │   ├── 📂 figma/                    Figma utilities
│   │   │   └── 📄 ImageWithFallback.tsx Image component
│   │   │
│   │   ├── 📄 Navbar.tsx                ⭐ Navigation bar
│   │   ├── 📄 Footer.tsx                ⭐ Footer component
│   │   ├── 📄 ProductCard.tsx           Product feature cards
│   │   ├── 📄 StepCard.tsx              Process step cards
│   │   └── 📄 TrendBadge.tsx            Trend stage badges
│   │
│   └── 📂 styles/                       ⭐ GLOBAL STYLES
│       └── 📄 globals.css               Tailwind + CSS variables
│
├── 📂 public/                           Public assets
│   └── 📄 favicon.svg                   Site icon
│
├── 📂 node_modules/                     Dependencies (auto-generated)
│   └── (installed by npm)
│
├── 📂 Documentation/                    ⭐ 12 DOCUMENTATION FILES
│   ├── 📄 START_HERE.md                 ⭐ START HERE!
│   ├── 📄 EXPORT_SUMMARY.md             What you received
│   ├── 📄 QUICK_START.md                5-min setup
│   ├── 📄 SETUP.md                      Detailed setup
│   ├── 📄 README.md                     Project overview
│   ├── 📄 FILE_ORGANIZATION.md          File structure guide
│   ├── 📄 DOWNLOAD_PACKAGE.md           Package contents
│   ├── 📄 EXPORT_INSTRUCTIONS.md        Export guide
│   ├── 📄 INSTALLATION_CHECKLIST.md     Setup checklist
│   ├── 📄 DEPLOYMENT.md                 Deploy to production
│   ├── 📄 DOCUMENTATION_INDEX.md        Find any doc
│   ├── 📄 PROJECT_STRUCTURE.md          This file
│   └── 📄 Attributions.md               Credits
│
├── 📄 index.html                        ⭐ HTML entry point
├── 📄 package.json                      ⭐ Dependencies & scripts
├── 📄 package-lock.json                 Locked versions (auto-generated)
├── 📄 vite.config.ts                    Vite configuration
├── 📄 tsconfig.json                     TypeScript config
├── 📄 tsconfig.node.json                TypeScript for Node
├── 📄 postcss.config.js                 PostCSS config
├── 📄 .gitignore                        Git ignore rules
└── 📄 verify-setup.js                   Setup verification script
```

---

## 🎨 Component Hierarchy

### App Component Tree
```
App.tsx (Root)
├── Navbar
│   ├── Logo (with routing)
│   ├── Desktop Navigation
│   │   └── Navigation Links (Home, How It Works, etc.)
│   └── Mobile Navigation
│       ├── Hamburger Button
│       └── Mobile Menu (Sheet)
│
├── Main Content (AnimatePresence)
│   │
│   ├── Home Page
│   │   ├── Hero Section
│   │   │   ├── Sparkles Badge
│   │   │   ├── Display Heading
│   │   │   ├── Description
│   │   │   └── CTA Buttons
│   │   ├── Trust Bullets
│   │   │   └── 3x Feature Cards (Shield, Zap, Check icons)
│   │   └── How It Works Preview
│   │       ├── Section Header
│   │       └── 3x ProductCards
│   │
│   ├── How It Works Page
│   │   ├── Hero Section
│   │   └── 6x StepCards
│   │
│   ├── Product Page
│   │   ├── Hero Section
│   │   ├── Tabs (Timeline, Clusters, Influencers, Alerts)
│   │   │   ├── TabsList
│   │   │   └── TabsContent (for each)
│   │   │       └── Feature Details + TrendBadges
│   │   └── CTA Section
│   │
│   ├── Pricing Page
│   │   ├── Hero Section
│   │   ├── 3x Pricing Cards
│   │   │   ├── Card Header (name, price)
│   │   │   ├── Feature List (with Check icons)
│   │   │   └── CTA Button
│   │   └── FAQ Link
│   │
│   ├── About Page
│   │   ├── Hero Section
│   │   ├── Mission Statement
│   │   └── 3x Founder Cards
│   │       ├── Avatar Circle
│   │       ├── Name & Role
│   │       └── Bio
│   │
│   ├── FAQ Page
│   │   ├── Hero Section
│   │   └── Accordion
│   │       └── 8x AccordionItems
│   │
│   ├── Contact Page
│   │   ├── Hero Section
│   │   ├── Contact Info
│   │   └── Contact Form
│   │       ├── Name Input
│   │       ├── Email Input
│   │       ├── Message Textarea
│   │       └── Submit Button
│   │
│   ├── Privacy Page
│   │   └── Policy Content
│   │
│   └── Terms Page
│       └── Terms Content
│
└── Footer
    ├── Logo & Description
    ├── Legal Links (Privacy, Terms, Contact)
    └── Copyright
```

---

## 📦 Import/Export Map

### App.tsx imports:
```tsx
// React & Router
import { useState, useEffect } from "react"
import { motion, AnimatePresence } from "motion/react"

// Components
import { Navbar } from "./components/Navbar"
import { Footer } from "./components/Footer"

// Pages
import { Home } from "./components/pages/Home"
import { HowItWorks } from "./components/pages/HowItWorks"
import { Product } from "./components/pages/Product"
import { Pricing } from "./components/pages/Pricing"
import { About } from "./components/pages/About"
import { FAQ } from "./components/pages/FAQ"
import { Contact } from "./components/pages/Contact"
import { Privacy } from "./components/pages/Privacy"
import { Terms } from "./components/pages/Terms"
```

### Page components import:
```tsx
// UI Components (example)
import { Button } from "../ui/button"
import { Card } from "../ui/card"
import { Tabs, TabsContent, TabsList, TabsTrigger } from "../ui/tabs"

// Icons
import { TrendingUp, Zap, Shield } from "lucide-react"

// Motion
import { motion } from "motion/react"

// Custom Components
import { TrendBadge } from "../TrendBadge"
import { ProductCard } from "../ProductCard"
```

---

## 🎨 Styling Architecture

### CSS Variables (in globals.css)
```
:root {
  /* Colors */
  --background: #0a0a0f       (Dark background)
  --foreground: #f5f5f7       (Light text)
  --accent: #0066FF           (Blue accent)
  --card: #151519             (Card background)
  --border: rgba(255,255,255,0.1)
  
  /* Typography */
  --text-display: 3.5rem
  --text-h1: 2.75rem
  --text-h2: 2rem
  --text-h3: 1.5rem
  --text-base: 1rem
  
  /* Spacing */
  --radius: 0.75rem
}
```

### Tailwind Classes Used
- Layout: `flex`, `grid`, `max-w-[1200px]`
- Spacing: `px-6`, `py-20`, `gap-8`
- Colors: `bg-background`, `text-foreground`, `bg-accent`
- Effects: `hover:scale-105`, `transition-all`
- Responsive: `lg:px-8`, `md:flex`

---

## 🔧 Configuration Files Explained

### package.json
```json
{
  "dependencies": {
    "react": "^18.3.1",           // UI library
    "react-dom": "^18.3.1",       // DOM renderer
    "motion": "^11.15.0",         // Animations
    "lucide-react": "^0.469.0",   // Icons
    "@radix-ui/*": "...",         // UI primitives
    // ... more
  },
  "devDependencies": {
    "vite": "^6.0.5",             // Build tool
    "typescript": "^5.7.2",       // Type checking
    "tailwindcss": "^4.0.0-beta", // CSS framework
    // ... more
  }
}
```

### vite.config.ts
```typescript
export default defineConfig({
  plugins: [react()],        // React support
  resolve: {
    alias: {
      '@': path.resolve('./src')  // @ = src/
    }
  }
})
```

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",      // Modern JS
    "jsx": "react-jsx",      // React JSX
    "module": "ESNext",      // ES modules
    "strict": true,          // Strict mode
    // ... more
  }
}
```

---

## 📊 File Sizes (Approximate)

### Source Code
```
src/App.tsx                    ~2 KB
src/main.tsx                   ~0.5 KB
src/components/pages/*         ~150 KB total
src/components/ui/*            ~200 KB total
src/styles/globals.css         ~10 KB
```

### After Build (Production)
```
dist/assets/index.js           ~150 KB (gzipped)
dist/assets/index.css          ~50 KB (gzipped)
dist/index.html                ~1 KB
Total:                         ~200 KB
```

### Documentation
```
All .md files                  ~500 KB total
```

---

## 🔍 Finding Specific Code

### "Where is the homepage?"
→ `src/components/pages/Home.tsx`

### "Where is the navigation?"
→ `src/components/Navbar.tsx`

### "Where are the buttons?"
→ `src/components/ui/button.tsx`

### "Where is the dark theme defined?"
→ `src/styles/globals.css` (CSS variables)

### "Where is the main routing logic?"
→ `src/App.tsx` (renderPage function)

### "Where is the form validation?"
→ `src/components/pages/Contact.tsx`

### "Where are the animations?"
→ Throughout pages, using `motion` from `motion/react`

---

## 🎯 Component Usage Examples

### Using Button
```tsx
import { Button } from "../ui/button"

<Button variant="default">Click Me</Button>
<Button variant="outline">Outline</Button>
```

### Using Card
```tsx
import { Card } from "../ui/card"

<Card>
  <h3>Title</h3>
  <p>Content</p>
</Card>
```

### Using Tabs
```tsx
import { Tabs, TabsContent, TabsList, TabsTrigger } from "../ui/tabs"

<Tabs defaultValue="tab1">
  <TabsList>
    <TabsTrigger value="tab1">Tab 1</TabsTrigger>
    <TabsTrigger value="tab2">Tab 2</TabsTrigger>
  </TabsList>
  <TabsContent value="tab1">Content 1</TabsContent>
  <TabsContent value="tab2">Content 2</TabsContent>
</Tabs>
```

---

## 🚀 Development Workflow

### File Changes → Browser
```
1. Edit file in src/
2. Save (Ctrl+S / Cmd+S)
3. Vite Hot Module Replacement (HMR)
4. Browser updates instantly
5. See changes immediately
```

### Adding a New Page
```
1. Create: src/components/pages/NewPage.tsx
2. Import in: src/App.tsx
3. Add route in: renderPage() function
4. Add link in: src/components/Navbar.tsx
5. Done!
```

### Adding a New Component
```
1. Create: src/components/MyComponent.tsx
2. Import where needed
3. Use: <MyComponent />
```

---

## 📈 Dependency Tree

```
App.tsx
├─→ Navbar
│   └─→ Sheet (from ui/sheet)
│       └─→ Dialog (from @radix-ui)
├─→ Pages
│   ├─→ Button (from ui/button)
│   ├─→ Card (from ui/card)
│   ├─→ Tabs (from ui/tabs)
│   ├─→ Accordion (from ui/accordion)
│   ├─→ Motion (from motion/react)
│   └─→ Icons (from lucide-react)
└─→ Footer
```

---

## ✅ Organization Checklist

After organizing, verify this structure:

```
✓ src/ folder exists
✓ src/App.tsx exists
✓ src/main.tsx exists
✓ src/components/ folder exists
  ✓ src/components/pages/ with 9 files
  ✓ src/components/ui/ with 50+ files
  ✓ src/components/Navbar.tsx
  ✓ src/components/Footer.tsx
✓ src/styles/ folder exists
  ✓ src/styles/globals.css exists
✓ public/favicon.svg exists
✓ index.html at root
✓ package.json at root
✓ All config files at root
```

**Verify:** Run `npm run verify`

---

## 🎉 Next Steps

Now that you understand the structure:

1. **Read:** [`QUICK_START.md`](./QUICK_START.md)
2. **Organize:** Move files to `src/`
3. **Install:** `npm install`
4. **Run:** `npm run dev`
5. **Build:** Start customizing!

---

**Questions about structure?**
- Email: help@trendradar.com
- Check: `FILE_ORGANIZATION.md` for move instructions

---

*Last Updated: January 2025*
