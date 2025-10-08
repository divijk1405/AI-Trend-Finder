# 📁 File Organization Guide

This document shows you exactly which files to move and where.

## 🎯 Current State vs. Target State

### Current State (Files at Root)
```
/
├── App.tsx                     ❌ NEEDS TO MOVE
├── components/                 ❌ NEEDS TO MOVE
│   ├── Footer.tsx
│   ├── Navbar.tsx
│   ├── ProductCard.tsx
│   ├── StepCard.tsx
│   ├── TrendBadge.tsx
│   ├── figma/
│   │   └── ImageWithFallback.tsx
│   ├── pages/
│   │   ├── About.tsx
│   │   ├── Contact.tsx
│   │   ├── FAQ.tsx
│   │   ├── Home.tsx
│   │   ├── HowItWorks.tsx
│   │   ├── Pricing.tsx
│   │   ├── Privacy.tsx
│   │   ├── Product.tsx
│   │   └── Terms.tsx
│   └── ui/
│       └── (all UI components)
├── styles/                     ❌ NEEDS TO MOVE
│   └── globals.css
└── (config files)              ✅ STAY AT ROOT
```

### Target State (Organized Structure)
```
/
├── src/                        👈 CREATE THIS
│   ├── App.tsx                 (moved from root)
│   ├── main.tsx                ✅ already created
│   ├── components/             (moved from root)
│   │   ├── Footer.tsx
│   │   ├── Navbar.tsx
│   │   ├── ProductCard.tsx
│   │   ├── StepCard.tsx
│   │   ├── TrendBadge.tsx
│   │   ├── figma/
│   │   │   └── ImageWithFallback.tsx
│   │   ├── pages/
│   │   │   ├── About.tsx
│   │   │   ├── Contact.tsx
│   │   │   ├── FAQ.tsx
│   │   │   ├── Home.tsx
│   │   │   ├── HowItWorks.tsx
│   │   │   ├── Pricing.tsx
│   │   │   ├── Privacy.tsx
│   │   │   ├── Product.tsx
│   │   │   └── Terms.tsx
│   │   └── ui/
│   │       └── (all UI components)
│   └── styles/                 (moved from root)
│       └── globals.css
├── public/
│   └── favicon.svg             ✅ already created
├── index.html                  ✅ stays at root
├── package.json                ✅ stays at root
├── vite.config.ts              ✅ stays at root
├── tsconfig.json               ✅ stays at root
├── tsconfig.node.json          ✅ stays at root
├── postcss.config.js           ✅ stays at root
└── .gitignore                  ✅ stays at root
```

---

## 📝 Step-by-Step Moving Instructions

### Step 1: Create src/ Directory

```bash
mkdir src
```

Or manually create a folder named `src` in your project root.

### Step 2: Move App.tsx

**From:** `/App.tsx`  
**To:** `/src/App.tsx`

### Step 3: Move components/ Folder

**From:** `/components/` (entire folder)  
**To:** `/src/components/`

This includes all subdirectories:
- `components/figma/`
- `components/pages/`
- `components/ui/`

### Step 4: Move styles/ Folder

**From:** `/styles/` (entire folder)  
**To:** `/src/styles/`

### Step 5: Verify main.tsx Exists

Check that `/src/main.tsx` exists (should already be created).

---

## 🔍 Verification Commands

After moving files, run these commands to verify:

### Check Directory Structure (Mac/Linux)
```bash
ls -la src/
```

Should show:
```
App.tsx
main.tsx
components/
styles/
```

### Check Directory Structure (Windows PowerShell)
```powershell
Get-ChildItem src
```

### Check All Component Files
```bash
ls -la src/components/pages/
```

Should show all 9 page files.

---

## 📋 Complete File List

### Files That MOVE to src/

#### Main Files
- ✅ `App.tsx` → `src/App.tsx`

#### Component Files (to src/components/)
- ✅ `Footer.tsx`
- ✅ `Navbar.tsx`
- ✅ `ProductCard.tsx`
- ✅ `StepCard.tsx`
- ✅ `TrendBadge.tsx`

#### Figma Components (to src/components/figma/)
- ✅ `ImageWithFallback.tsx`

#### Page Components (to src/components/pages/)
- ✅ `About.tsx`
- ✅ `Contact.tsx`
- ✅ `FAQ.tsx`
- ✅ `Home.tsx`
- ✅ `HowItWorks.tsx`
- ✅ `Pricing.tsx`
- ✅ `Privacy.tsx`
- ✅ `Product.tsx`
- ✅ `Terms.tsx`

#### UI Components (to src/components/ui/)
- ✅ `accordion.tsx`
- ✅ `alert-dialog.tsx`
- ✅ `alert.tsx`
- ✅ `aspect-ratio.tsx`
- ✅ `avatar.tsx`
- ✅ `badge.tsx`
- ✅ `breadcrumb.tsx`
- ✅ `button.tsx`
- ✅ `calendar.tsx`
- ✅ `card.tsx`
- ✅ `carousel.tsx`
- ✅ `chart.tsx`
- ✅ `checkbox.tsx`
- ✅ `collapsible.tsx`
- ✅ `command.tsx`
- ✅ `context-menu.tsx`
- ✅ `dialog.tsx`
- ✅ `drawer.tsx`
- ✅ `dropdown-menu.tsx`
- ✅ `form.tsx`
- ✅ `hover-card.tsx`
- ✅ `input-otp.tsx`
- ✅ `input.tsx`
- ✅ `label.tsx`
- ✅ `menubar.tsx`
- ✅ `navigation-menu.tsx`
- ✅ `pagination.tsx`
- ✅ `popover.tsx`
- ✅ `progress.tsx`
- ✅ `radio-group.tsx`
- ✅ `resizable.tsx`
- ✅ `scroll-area.tsx`
- ✅ `select.tsx`
- ✅ `separator.tsx`
- ✅ `sheet.tsx`
- ✅ `sidebar.tsx`
- ✅ `skeleton.tsx`
- ✅ `slider.tsx`
- ✅ `sonner.tsx`
- ✅ `switch.tsx`
- ✅ `table.tsx`
- ✅ `tabs.tsx`
- ✅ `textarea.tsx`
- ✅ `toggle-group.tsx`
- ✅ `toggle.tsx`
- ✅ `tooltip.tsx`
- ✅ `use-mobile.ts`
- ✅ `utils.ts`

#### Style Files (to src/styles/)
- ✅ `globals.css`

### Files That STAY at Root

#### Config Files (DO NOT MOVE)
- ✅ `package.json`
- ✅ `vite.config.ts`
- ✅ `tsconfig.json`
- ✅ `tsconfig.node.json`
- ✅ `postcss.config.js`
- ✅ `index.html`
- ✅ `.gitignore`

#### Documentation Files (DO NOT MOVE)
- ✅ `README.md`
- ✅ `SETUP.md`
- ✅ `QUICK_START.md`
- ✅ `EXPORT_INSTRUCTIONS.md`
- ✅ `FILE_ORGANIZATION.md`
- ✅ `Attributions.md`
- ✅ `verify-setup.js`

---

## 🔄 Using Command Line to Move Files

### Mac/Linux

```bash
# Create src directory
mkdir -p src

# Move App.tsx
mv App.tsx src/

# Move components folder
mv components src/

# Move styles folder
mv styles src/

# Verify
ls -la src/
```

### Windows (Command Prompt)

```cmd
:: Create src directory
mkdir src

:: Move App.tsx
move App.tsx src\

:: Move components folder
move components src\

:: Move styles folder
move styles src\

:: Verify
dir src
```

### Windows (PowerShell)

```powershell
# Create src directory
New-Item -ItemType Directory -Path src

# Move App.tsx
Move-Item -Path App.tsx -Destination src\

# Move components folder
Move-Item -Path components -Destination src\

# Move styles folder
Move-Item -Path styles -Destination src\

# Verify
Get-ChildItem src
```

---

## ✅ Post-Move Checklist

After moving all files:

- [ ] `src/App.tsx` exists
- [ ] `src/main.tsx` exists
- [ ] `src/components/` folder exists with all files
- [ ] `src/components/pages/` has 9 page files
- [ ] `src/components/ui/` has ~50+ UI component files
- [ ] `src/styles/globals.css` exists
- [ ] Root still has `package.json`, `vite.config.ts`, etc.
- [ ] Root still has `index.html`
- [ ] No duplicate files left at root

### Run Verification Script

```bash
npm run verify
```

This will check your file structure automatically.

---

## 🚀 After Organization

Once files are organized:

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start dev server:**
   ```bash
   npm run dev
   ```

3. **Open browser:**
   ```
   http://localhost:5173
   ```

---

## 🆘 Troubleshooting

### "Cannot find module './components/...'"

**Issue:** Import paths might be wrong.

**Fix:** All imports in your code should use relative paths:
```tsx
import { Navbar } from "./components/Navbar"
```

The `./` means "current directory's subdirectory".

### "Module not found: Can't resolve './styles/globals.css'"

**Issue:** CSS file not in correct location.

**Fix:** Ensure `globals.css` is at `src/styles/globals.css`.

### Files not moving

**Issue:** Permissions or file locks.

**Fix:**
1. Close VS Code
2. Move files using file explorer (drag and drop)
3. Reopen VS Code

---

## 💡 Tips

- **Use your file explorer:** The easiest way is to drag and drop folders in your file explorer (Finder on Mac, File Explorer on Windows)

- **Don't copy, move:** Make sure you're moving files, not copying them. You don't want duplicates.

- **Check for leftovers:** After moving, your root directory should NOT have `components/` or `styles/` folders anymore.

- **Git users:** If using Git, use `git mv` instead of regular `mv` to preserve history:
  ```bash
  git mv App.tsx src/
  git mv components src/
  git mv styles src/
  ```

---

**Need more help?** Check `SETUP.md` for detailed setup instructions.

**Ready to move files?** Follow the steps above, then run `npm install` and `npm run dev`!
