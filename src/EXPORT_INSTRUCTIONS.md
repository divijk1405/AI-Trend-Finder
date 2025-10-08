# 📦 Export Instructions - Trend Radar

Follow these steps to export and run your Trend Radar website locally.

## 🎯 Quick Start (Recommended Method)

### Option A: Direct Download & Setup

1. **Download all files** from this project

2. **Organize the files** into this structure:

```
trend-radar/
├── src/
│   ├── components/          (move /components folder here)
│   ├── styles/              (move /styles folder here)
│   ├── App.tsx              (move /App.tsx here)
│   └── main.tsx             (already created)
├── public/
│   └── favicon.svg          (already created)
├── index.html               (already created at root)
├── package.json             (already created at root)
├── vite.config.ts           (already created at root)
├── tsconfig.json            (already created at root)
├── tsconfig.node.json       (already created at root)
├── postcss.config.js        (already created at root)
├── .gitignore               (already created at root)
└── README.md                (already created at root)
```

3. **Move files to src/ directory:**

   You need to move these files/folders:
   - Move `/App.tsx` → `/src/App.tsx`
   - Move `/components/` folder → `/src/components/`
   - Move `/styles/` folder → `/src/styles/`

4. **Open terminal** in the project root directory

5. **Install dependencies:**
   ```bash
   npm install
   ```

6. **Start the dev server:**
   ```bash
   npm run dev
   ```

7. **Open browser:** Go to `http://localhost:5173`

---

## 📋 Detailed Step-by-Step Instructions

### Step 1: Create Project Folder

Create a new folder on your computer:
```bash
mkdir trend-radar
cd trend-radar
```

### Step 2: Copy Configuration Files

Copy these files to the **root** of your project folder:

**✅ Already created for you:**
- `package.json` - Dependencies and scripts
- `vite.config.ts` - Vite configuration
- `tsconfig.json` - TypeScript configuration
- `tsconfig.node.json` - TypeScript for Node
- `postcss.config.js` - PostCSS configuration
- `index.html` - HTML entry point
- `.gitignore` - Git ignore rules
- `README.md` - Project documentation

### Step 3: Create src/ Directory

Create the following structure:

```
src/
├── components/
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── HowItWorks.tsx
│   │   ├── Product.tsx
│   │   ├── Pricing.tsx
│   │   ├── About.tsx
│   │   ├── FAQ.tsx
│   │   ├── Contact.tsx
│   │   ├── Privacy.tsx
│   │   └── Terms.tsx
│   ├── ui/
│   │   └── (all shadcn components)
│   ├── figma/
│   │   └── ImageWithFallback.tsx
│   ├── Navbar.tsx
│   ├── Footer.tsx
│   ├── ProductCard.tsx
│   ├── StepCard.tsx
│   └── TrendBadge.tsx
├── styles/
│   └── globals.css
├── App.tsx
└── main.tsx
```

### Step 4: Create public/ Directory

Create a `public/` folder and add:
- `favicon.svg` (already created for you)

### Step 5: File Organization Checklist

- [ ] Root config files in place (package.json, vite.config.ts, etc.)
- [ ] `src/` folder created
- [ ] `src/App.tsx` moved from root
- [ ] `src/components/` folder with all components
- [ ] `src/styles/globals.css` in place
- [ ] `src/main.tsx` created
- [ ] `public/favicon.svg` in place
- [ ] `index.html` at root

### Step 6: Install Dependencies

Open terminal in the project root and run:

```bash
npm install
```

This installs:
- React & React DOM
- Vite
- TypeScript
- Tailwind CSS v4
- Motion (Framer Motion)
- Radix UI components
- Lucide React icons
- All other dependencies

**Expected time:** 2-5 minutes depending on internet speed

### Step 7: Verify Installation

Check that `node_modules/` folder was created and contains packages.

### Step 8: Start Development Server

```bash
npm run dev
```

You should see:
```
VITE v6.0.5  ready in 500 ms

➜  Local:   http://localhost:5173/
```

### Step 9: Open in Browser

Navigate to: **http://localhost:5173**

**Expected result:**
- Dark theme applied
- Trend Radar logo in navbar
- Smooth animations
- All pages working
- Responsive design

---

## 🔍 Verification Checklist

After setup, verify these features:

### Visual
- [ ] Dark background (#0a0a0f)
- [ ] Blue accent color (#0066FF)
- [ ] Gradient backgrounds on hero sections
- [ ] Smooth animations on page load
- [ ] Icons displaying correctly

### Navigation
- [ ] Clicking "Home" loads homepage
- [ ] All menu items work (How It Works, Product, etc.)
- [ ] Footer navigation works
- [ ] Page transitions are smooth
- [ ] URL hash changes (e.g., #home, #product)

### Responsive Design
- [ ] Desktop view (1200px+) looks good
- [ ] Tablet view (768px-1199px) looks good
- [ ] Mobile view (<768px) has hamburger menu
- [ ] All content readable on mobile

### Components
- [ ] Buttons have hover effects
- [ ] Cards have shadow on hover
- [ ] Tabs work in Product page
- [ ] Accordion works in FAQ page
- [ ] Form inputs work in Contact page

### Performance
- [ ] Pages load instantly
- [ ] No console errors (F12 > Console)
- [ ] Smooth scrolling
- [ ] Quick navigation between pages

---

## 🚀 Alternative: Manual File Export

If you need to export files manually:

### 1. Export Component Files

Create these files in `src/components/`:

**Navigation & Layout:**
- `Navbar.tsx` - Navigation bar
- `Footer.tsx` - Footer component

**Reusable Components:**
- `ProductCard.tsx` - Product feature cards
- `StepCard.tsx` - Process step cards
- `TrendBadge.tsx` - Trend stage badges

**Page Components** (in `src/components/pages/`):
- `Home.tsx` - Homepage with hero
- `HowItWorks.tsx` - Process explanation
- `Product.tsx` - Product features with tabs
- `Pricing.tsx` - Pricing tiers
- `About.tsx` - Team and company info
- `FAQ.tsx` - Frequently asked questions
- `Contact.tsx` - Contact form
- `Privacy.tsx` - Privacy policy
- `Terms.tsx` - Terms of service

**UI Components** (in `src/components/ui/`):
- All shadcn components (button, card, tabs, etc.)

### 2. Export Styles

Copy `globals.css` to `src/styles/globals.css`

### 3. Export Main Files

- `App.tsx` → `src/App.tsx`
- Create `src/main.tsx` with:
  ```tsx
  import { StrictMode } from 'react'
  import { createRoot } from 'react-dom/client'
  import './styles/globals.css'
  import App from './App.tsx'

  createRoot(document.getElementById('root')!).render(
    <StrictMode>
      <App />
    </StrictMode>,
  )
  ```

---

## 🛠️ Troubleshooting

### Issue: "Cannot find module './components/...'"

**Solution:** Make sure import paths are relative:
```tsx
// Correct
import { Navbar } from "./components/Navbar"

// Wrong
import { Navbar } from "components/Navbar"
```

### Issue: Styles not loading

**Solution:** 
1. Check `src/main.tsx` imports `./styles/globals.css`
2. Verify `globals.css` is in `src/styles/`
3. Restart dev server

### Issue: Port 5173 already in use

**Solution:**
1. Close other Vite instances
2. Or use the auto-assigned port Vite provides
3. Or change port in `vite.config.ts`:
   ```ts
   export default defineConfig({
     server: { port: 3000 }
   })
   ```

### Issue: TypeScript errors

**Solution:**
1. Make sure all `.tsx` files are in `src/`
2. Check `tsconfig.json` has correct paths
3. Try `npm install` again
4. Restart VS Code

---

## 📦 What's Included

### Core Features
✅ React 18 with TypeScript
✅ Vite for fast development
✅ Tailwind CSS v4 (latest)
✅ Motion animations
✅ Radix UI components
✅ Dark theme optimized
✅ Fully responsive
✅ Hash-based routing
✅ 9 complete pages

### Pages
1. **Home** - Hero, features, trust signals
2. **How It Works** - 6-step process
3. **Product** - Timeline, clusters, influencers, alerts
4. **Pricing** - 3 tiers (Starter, Professional, Enterprise)
5. **About** - Team profiles
6. **FAQ** - Common questions
7. **Contact** - Contact form
8. **Privacy** - Privacy policy
9. **Terms** - Terms of service

### Components
- Navigation bar with mobile menu
- Footer with links
- Reusable cards
- Trend badges
- 40+ UI components from shadcn

---

## 🎉 Success!

If everything is working:
1. You should see the dark-themed Trend Radar website
2. Navigation should work smoothly
3. All animations should be smooth
4. The site should look exactly like the preview

**Next Steps:**
- Customize content
- Add your own images
- Deploy to Vercel/Netlify
- Connect to real APIs

**Need help?** Check SETUP.md for detailed troubleshooting.

---

## 📞 Support

If you encounter any issues:
1. Check the browser console for errors (F12)
2. Check the terminal for error messages
3. Verify all files are in the correct locations
4. Make sure Node.js v18+ is installed
5. Try deleting `node_modules` and running `npm install` again

**Email:** help@trendradar.com

---

**Happy coding! 🚀**
