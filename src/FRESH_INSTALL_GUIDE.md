# 🚀 Fresh Install Guide - From Download to Running

**Follow these exact steps after downloading the Trend Radar code.**

---

## ✅ Prerequisites (Check These First)

Before starting, verify you have:

```bash
# Check Node.js version (must be 18 or higher)
node --version
# Should show: v18.x.x or higher

# Check npm version (must be 9 or higher)
npm --version
# Should show: 9.x.x or higher
```

❌ **Don't have Node.js?** Download from: https://nodejs.org/

---

## 📦 Step-by-Step Installation

### Step 1: Extract the Downloaded Files

1. **Unzip/extract** the downloaded package
2. **Navigate** to the extracted folder (called `trend-radar` or similar)
3. You should see these files:
   ```
   trend-radar/
   ├── App.tsx
   ├── components/
   ├── styles/
   ├── package.json
   ├── DO_THIS_FIRST.txt
   └── ... (other files)
   ```

---

### Step 2: Open Terminal in Project Folder

#### On Windows:
1. Open the `trend-radar` folder in File Explorer
2. Type `cmd` in the address bar at the top
3. Press Enter → Terminal opens

**OR**

1. Right-click inside the folder
2. Click "Open in Terminal" (Windows 11) or "Git Bash Here" (if installed)

#### On Mac:
1. Open the `trend-radar` folder in Finder
2. Right-click the folder
3. Select "New Terminal at Folder"

**OR**

1. Open Terminal app
2. Type: `cd ` (with a space after cd)
3. Drag the folder into Terminal
4. Press Enter

#### On Linux:
1. Open the `trend-radar` folder in your file manager
2. Right-click → "Open in Terminal"

**OR**

1. Open terminal
2. Use `cd /path/to/trend-radar`

---

### Step 3: Verify You're in the Right Place

In the terminal, type:

```bash
ls
```

or on Windows Command Prompt:

```bash
dir
```

**You should see**: `package.json`, `App.tsx`, `components`, `styles`, etc.

✅ **Good!** You're in the right place.

❌ **Don't see these?** You're in the wrong folder. Go back to Step 2.

---

### Step 4: Fix Imports (CRITICAL - ONE TIME ONLY!)

⚠️ **This is the most important step!** Run this command:

```bash
npm run fix-imports
```

**What you'll see:**
```
🔧 Fixing versioned imports...

✅ Fixed 2 import(s) in button.tsx
✅ Fixed 3 import(s) in select.tsx
✅ Fixed 1 import(s) in checkbox.tsx
... (more files)

✨ Complete!
   Processed: 45 files
   Fixed: 127 imports

💡 Next steps:
   1. Run: npm install
   2. Run: npm run dev
   3. Check console for any remaining errors
```

**Why this is needed**: The export includes versioned imports (`@radix-ui/react-slot@1.1.2`) that don't work with npm. This script removes the version numbers.

**Only run this ONCE** after downloading. Never needed again.

---

### Step 5: Install Dependencies

```bash
npm install
```

**What happens**: npm downloads all required packages (React, Tailwind, etc.)

**How long**: 2-5 minutes depending on your internet speed

**What you'll see:**
```
npm WARN deprecated ...
added 1234 packages in 3m
```

⚠️ **Warnings are normal!** Deprecation warnings are safe to ignore.

✅ **Success** when you see: `added XXX packages`

❌ **If you get errors**:
- Make sure you ran `npm run fix-imports` first (Step 4)
- Check you're in the project folder
- See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)

---

### Step 6: Start the Development Server

```bash
npm run dev
```

**What you'll see:**
```
  VITE v6.0.5  ready in 450 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

✅ **Server is running!** The terminal will stay open - this is normal.

---

### Step 7: Open in Browser

1. Open your web browser (Chrome, Firefox, Safari, or Edge)
2. Go to: **http://localhost:5173**

**What you should see:**

✅ **Dark background** (#0a0a0f - very dark blue)
✅ **Navigation bar** at the top with "Trend Radar" logo
✅ **Blue accent color** (#0066FF) on logo and buttons
✅ **Hero section** with large headline
✅ **Smooth animations** when you click pages

---

## 🎉 Success Checklist

If everything worked, you should have:

- [✅] Terminal showing "Local: http://localhost:5173/"
- [✅] Browser showing the Trend Radar website
- [✅] Dark theme visible
- [✅] Navigation menu working
- [✅] No errors in terminal
- [✅] No errors in browser console (press F12 to check)

---

## 🔄 Daily Development Workflow

**After the initial setup**, you only need:

```bash
# 1. Open terminal in project folder
cd /path/to/trend-radar

# 2. Start server
npm run dev

# 3. Open browser
# http://localhost:5173
```

**That's it!** No need to run `fix-imports` or `npm install` again (unless you update packages).

---

## 🛑 How to Stop the Server

When you're done:

1. Go to the terminal where the server is running
2. Press `Ctrl + C` (Windows/Linux) or `Cmd + C` (Mac)
3. You'll see: `^C` and the prompt returns

**OR** just close the terminal window.

---

## 📝 Common Commands

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `npm run fix-imports` | Fix versioned imports | **Once** after download |
| `npm install` | Install dependencies | After download, or when packages update |
| `npm run dev` | Start dev server | Every time you want to work |
| `npm run build` | Build for production | When ready to deploy |
| `npm run preview` | Preview production build | After building |
| `npm run export-tokens` | Export design tokens | When tokens change |

---

## ❌ Troubleshooting

### "npm: command not found"
→ Node.js not installed. Get it from: https://nodejs.org/

### "Cannot find module '@radix-ui/react-slot'"
→ You forgot Step 4! Run: `npm run fix-imports`

### "Port 5173 is already in use"
→ Another server is running. Close it, or use: `npm run dev -- --port 3000`

### "EACCES: permission denied"
→ On Mac/Linux, try: `sudo npm install`

### Blank white screen
→ Open browser console (F12), check for errors. Usually means Step 4 was skipped.

### See more errors?
→ Check **[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)** for complete solutions

---

## 📂 Project Structure (For Reference)

After setup, here's what you have:

```
trend-radar/
├── App.tsx                  # Main app component
├── components/              # All React components
│   ├── Navbar.tsx          # Navigation
│   ├── Footer.tsx          # Footer
│   ├── pages/              # Page components (9 pages)
│   └── ui/                 # UI components (40+)
├── styles/
│   └── globals.css         # Design tokens & global styles
├── src/
│   └── main.tsx            # Entry point
├── public/
│   └── favicon.svg         # Site icon
├── package.json            # Dependencies
├── vite.config.ts          # Vite configuration
├── tsconfig.json           # TypeScript config
└── node_modules/           # Installed packages (after npm install)
```

---

## 🎨 Design System Files

If you're working on design:

- **[DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)** - Code→Figma guide
- **[COMPONENT_SPECIFICATIONS.md](./COMPONENT_SPECIFICATIONS.md)** - Component specs
- **[FIGMA_SETUP.md](./FIGMA_SETUP.md)** - Set up Figma to match code
- **[design-tokens.json](./design-tokens.json)** - Export for Figma

**Remember**: Code is source of truth. Figma reflects code.

---

## 📞 Need Help?

1. **Check the logs**: Read the terminal output carefully
2. **Browser console**: Press F12, check Console tab for errors
3. **Documentation**:
   - [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) - Error solutions
   - [QUICK_START.md](./QUICK_START.md) - Alternative guide
   - [README.md](./README.md) - Project overview

---

## 🔄 Starting Over (Full Reset)

If something went wrong and you want to start fresh:

```bash
# 1. Delete installed packages
rm -rf node_modules
rm -rf .vite
rm package-lock.json

# On Windows, use:
# rmdir /s node_modules
# rmdir /s .vite
# del package-lock.json

# 2. Start from Step 4
npm run fix-imports
npm install
npm run dev
```

---

## ⏱️ Expected Timeline

- **Step 1-3**: 1-2 minutes (setup)
- **Step 4**: 5-10 seconds (fix imports)
- **Step 5**: 2-5 minutes (npm install)
- **Step 6-7**: 30 seconds (start server)

**Total**: ~5-10 minutes from download to running website

---

## ✨ What's Next?

After getting the site running:

- **Explore pages**: Click through all 9 pages
- **Check responsive**: Resize browser to see mobile/tablet views
- **Open DevTools**: Press F12 to inspect
- **Read code**: Start with `/App.tsx` and `/components/pages/Home.tsx`
- **Make changes**: Edit files, save, and see instant updates!

---

**That's everything! You should now have a running Trend Radar website.** 🎉

If you followed all steps and it's not working, see [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) or check the error messages carefully.