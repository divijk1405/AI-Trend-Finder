# ⚡ Quick Start Guide - Trend Radar

**Get your website running in 5 minutes!**

## 🎯 What You Need

- Computer (Windows, Mac, or Linux)
- Node.js installed (v18+) → [Download](https://nodejs.org/)
- A code editor (VS Code recommended) → [Download](https://code.visualstudio.com/)

---

## 📦 Setup in 5 Steps

### 1️⃣ Fix Imports (ONE-TIME ONLY!)

**IMPORTANT**: Run this command first to fix import errors:

```bash
npm run fix-imports
```

This removes versioned imports that don't work in local npm projects. See **[QUICK_FIX.md](./QUICK_FIX.md)** for details.

### 2️⃣ Organize Your Files

Your project folder structure is **already correct**:

```
trend-radar/
├── components/             ✅ (already here)
├── styles/                 ✅ (already here)
├── App.tsx                 ✅ (already here)
├── src/
│   └── main.tsx            ✅ (already created)
├── public/
│   └── favicon.svg         ✅ (already created)
├── index.html              ✅ (already created)
├── package.json            ✅ (already created)
└── ... (other config files)
```

**No action needed** - the structure is already optimized!

### 3️⃣ Open Terminal

**In VS Code:**
- Press `Ctrl + `` (backtick)
- Or: Menu → Terminal → New Terminal

**Make sure you're in the project folder:**
```bash
cd path/to/trend-radar
```

### 4️⃣ Install Everything

```bash
npm install
```

⏳ This takes 2-5 minutes. You'll see a progress bar.

### 5️⃣ Start the Server

```bash
npm run dev
```

✅ When you see this, you're ready:
```
➜  Local:   http://localhost:5173/
```

### 5️⃣ Open Your Browser

Go to: **http://localhost:5173**

🎉 **Done!** Your website should be running!

---

## ✅ Checklist

After opening the website, verify:

- [ ] Dark background visible
- [ ] Blue Trend Radar logo in navbar
- [ ] Click "Product" - tabs should work
- [ ] Click "How It Works" - steps should show
- [ ] Smooth animations when navigating
- [ ] Hover effects on buttons
- [ ] No errors in terminal

---

## 🐛 Problems?

### "Cannot find module 'react'" or similar

**Fix:** Run `npm install` again

### Files in wrong location

**Fix:** Make sure you moved files to `src/` as shown in Step 1

### Port already in use

**Fix:** Close other dev servers, or use the new port Vite shows

### Styles look wrong

**Fix:** 
1. Check `src/styles/globals.css` exists
2. Clear browser cache (Ctrl+Shift+R)
3. Restart dev server

---

## 🚀 Next Steps

**Making Changes:**
- Edit pages in: `src/components/pages/`
- Edit styles in: `src/styles/globals.css`
- Changes appear instantly in browser!

**Deploy Your Site:**
- Push to GitHub
- Deploy free on [Vercel](https://vercel.com) or [Netlify](https://netlify.com)

**Need More Help:**
- Read `SETUP.md` for detailed guide
- Read `EXPORT_INSTRUCTIONS.md` for file organization
- Check `README.md` for project overview

---

## 📞 Still Stuck?

1. Check browser console: Press `F12` → Console tab
2. Check terminal for error messages
3. Make sure Node.js v18+ installed: `node --version`
4. Try: Delete `node_modules`, run `npm install` again

---

## 🎨 What You Built

A complete, production-ready website with:

✅ **9 Pages:** Home, How It Works, Product, Pricing, About, FAQ, Contact, Privacy, Terms
✅ **Dark Theme:** Professional, high-contrast design
✅ **Responsive:** Works on mobile, tablet, desktop
✅ **Animated:** Smooth page transitions and hover effects
✅ **Modern Stack:** React, TypeScript, Vite, Tailwind CSS v4

---

**Enjoy building with Trend Radar! 🚀**
