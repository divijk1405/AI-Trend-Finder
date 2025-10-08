# Installation Steps - Quick Visual Checklist

**Print this or keep it open while installing!**

---

## ✅ Step-by-Step Checklist

### Before You Start
- [ ] Node.js v18+ installed → Check: `node --version`
- [ ] npm v9+ installed → Check: `npm --version`
- [ ] Code extracted to a folder
- [ ] Terminal open in project folder

---

### Installation Process

#### □ Step 1: Open Terminal
**Location**: Inside the `trend-radar` folder

**Verify you're in the right place**:
```bash
ls        # Mac/Linux
dir       # Windows
```
You should see: `package.json`, `App.tsx`, `components/`

---

#### □ Step 2: Fix Imports (ONE-TIME ONLY!)
```bash
npm run fix-imports
```

**Expected output**:
```
✅ Fixed X import(s) in [file].tsx
...
✨ Complete!
```

**Time**: 5-10 seconds

---

#### □ Step 3: Install Dependencies
```bash
npm install
```

**Expected output**:
```
added 1234 packages in 3m
```

**Time**: 2-5 minutes

**Note**: Warnings are normal!

---

#### □ Step 4: Start Development Server
```bash
npm run dev
```

**Expected output**:
```
➜  Local:   http://localhost:5173/
```

**Time**: 5 seconds

**Note**: Terminal stays open - this is normal!

---

#### □ Step 5: Open Browser
1. Open browser (Chrome, Firefox, Safari, Edge)
2. Go to: `http://localhost:5173`

---

## ✅ Success Indicators

You should see:

### In Terminal:
```
✅ VITE v6.0.5  ready in 450 ms
✅ ➜  Local:   http://localhost:5173/
✅ ➜  Network: use --host to expose
```

### In Browser:
- [✅] Dark background (very dark blue)
- [✅] "Trend Radar" logo in top-left
- [✅] Blue accent color (#0066FF)
- [✅] Navigation menu (Home, How It Works, Product, etc.)
- [✅] Hero section with large text
- [✅] Smooth animations when clicking
- [✅] No error messages

### In Browser Console (F12):
- [✅] No red error messages
- [✅] May see some info messages (normal)

---

## ❌ Common Errors & Quick Fixes

### "npm: command not found"
**Fix**: Install Node.js from https://nodejs.org/

---

### "Cannot find module '@radix-ui/...'"
**Fix**: You skipped Step 2!
```bash
npm run fix-imports
npm install
```

---

### "Port 5173 is already in use"
**Fix**: Use a different port:
```bash
npm run dev -- --port 3000
```

---

### Blank white screen
**Fix**: 
1. Press F12 in browser
2. Check Console tab for errors
3. Usually means Step 2 (fix-imports) was skipped

---

### "EACCES: permission denied"
**Fix** (Mac/Linux only):
```bash
sudo npm install
```

---

## 🔄 Daily Workflow (After Initial Setup)

**Next time you want to work**, just:

```bash
# 1. Open terminal in project folder
# 2. Run:
npm run dev

# 3. Open browser:
# http://localhost:5173
```

No need to run Steps 2-3 again!

---

## 🛑 How to Stop

**When done working**:
1. Go to terminal
2. Press `Ctrl + C` (or `Cmd + C` on Mac)
3. Or just close the terminal window

---

## 📚 Full Guides

For detailed explanations, see:

- **[FRESH_INSTALL_GUIDE.md](./FRESH_INSTALL_GUIDE.md)** - Complete step-by-step
- **[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)** - All error solutions
- **[QUICK_START.md](./QUICK_START.md)** - Alternative guide
- **[README.md](./README.md)** - Project overview

---

## ⏱️ Expected Timeline

| Step | Time | Total |
|------|------|-------|
| Open terminal | 30s | 30s |
| Fix imports | 10s | 40s |
| Install deps | 3m | 3m 40s |
| Start server | 10s | 3m 50s |
| Open browser | 10s | **4 minutes** |

**Total time**: About 4-5 minutes

---

## 💡 Tips

- **Keep terminal open** while working (server must run)
- **Auto-reload**: Changes to code update browser automatically
- **Multiple terminals**: You can open multiple terminals for different tasks
- **Hard refresh**: `Ctrl + Shift + R` clears browser cache

---

## 📞 Need Help?

1. **Read the error message** carefully
2. **Check this list** for your error
3. **See**: [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
4. **Check console**: Press F12 in browser

---

**Print this page and check off each step as you complete it!** ✅