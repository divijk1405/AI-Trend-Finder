# Troubleshooting Guide

## Common Errors & Solutions

### ❌ Error: "Cannot find module '@radix-ui/react-slot'"

**Cause**: Versioned imports or missing TypeScript configuration.

**Solution**:
```bash
# 1. Fix imports
npm run fix-imports

# 2. Reinstall dependencies
npm install

# 3. Start dev server
npm run dev
```

See **[QUICK_FIX.md](./QUICK_FIX.md)** for details.

---

### ❌ Error: "Cannot find type definition file for @babel/core"

**Cause**: TypeScript configuration wasn't including all necessary directories.

**Solution**: Already fixed! The `tsconfig.json` now includes:
```json
"include": ["src", "App.tsx", "components", "styles"]
```

If you still see this error:
```bash
npm install
```

---

### ❌ Error: "Module not found: Can't resolve './components/Navbar'"

**Cause**: Import paths need updating after file reorganization.

**Solution**: The files are already in the correct locations. Make sure you:
1. Didn't move files manually
2. Ran `npm run fix-imports`
3. Ran `npm install`

---

### ❌ Error: "Vite Error: Failed to resolve import"

**Cause**: Usually versioned imports or missing dependencies.

**Solution**:
```bash
# 1. Fix imports
npm run fix-imports

# 2. Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install

# 3. Restart
npm run dev
```

---

### ❌ Error: "npm: command not found"

**Cause**: Node.js is not installed or not in your PATH.

**Solution**:
1. Download and install Node.js from https://nodejs.org/
2. Restart your terminal/computer
3. Verify: `node --version` (should show v18+)

---

### ❌ Port 5173 is already in use

**Cause**: Another Vite server is running.

**Solution**:

**Option A - Kill existing process:**
```bash
# macOS/Linux
lsof -ti:5173 | xargs kill -9

# Windows (PowerShell)
Get-Process -Id (Get-NetTCPConnection -LocalPort 5173).OwningProcess | Stop-Process
```

**Option B - Use different port:**
```bash
npm run dev -- --port 3000
```

---

### ❌ Blank screen / White screen

**Cause**: JavaScript errors in the browser console.

**Solution**:
1. Open browser DevTools (F12)
2. Check Console tab for errors
3. Common fixes:
   - Run `npm run fix-imports`
   - Clear browser cache (Ctrl+Shift+Delete)
   - Hard reload (Ctrl+Shift+R)

---

### ❌ "Failed to parse source map" warnings

**Cause**: Source maps from dependencies (harmless).

**Solution**: These warnings are safe to ignore. They don't affect functionality.

To hide them, add to `vite.config.ts`:
```typescript
build: {
  sourcemap: false
}
```

---

### ❌ TypeScript errors in editor (red squiggles)

**Cause**: Editor needs to reload TypeScript after changes.

**Solution**:

**VS Code:**
1. Press `Ctrl+Shift+P` (Cmd+Shift+P on Mac)
2. Type: "TypeScript: Restart TS Server"
3. Press Enter

Or simply restart VS Code.

---

### ❌ Build fails with "Out of memory"

**Cause**: Large build size or limited RAM.

**Solution**:
```bash
# Increase Node.js memory limit
export NODE_OPTIONS="--max-old-space-size=4096"
npm run build
```

Or add to `package.json`:
```json
"build": "NODE_OPTIONS='--max-old-space-size=4096' vite build"
```

---

### ❌ CSS not loading / Styles missing

**Cause**: Tailwind CSS not configured or globals.css not imported.

**Solution**:

1. Verify `/src/main.tsx` imports globals.css:
```typescript
import '../styles/globals.css'
```

2. Verify `postcss.config.js` exists:
```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

3. Restart dev server

---

### ❌ "Module format error" or "ESM/CJS conflict"

**Cause**: Mixing ESM and CommonJS imports.

**Solution**: The project uses ESM. Ensure `package.json` has:
```json
"type": "module"
```

---

## Still Having Issues?

### Checklist

- [ ] Node.js v18+ installed (`node --version`)
- [ ] Ran `npm run fix-imports`
- [ ] Ran `npm install` successfully
- [ ] No errors in terminal
- [ ] Browser console shows no errors (F12)
- [ ] Correct project structure (files not moved)

### Full Reset

If all else fails, do a complete reset:

```bash
# 1. Delete dependencies and caches
rm -rf node_modules
rm -rf .vite
rm package-lock.json

# 2. Fix imports
npm run fix-imports

# 3. Reinstall everything
npm install

# 4. Start fresh
npm run dev
```

### Check Versions

```bash
# Node.js (should be v18+)
node --version

# npm (should be v9+)
npm --version

# Verify packages installed
npm list
```

---

## Design-Related Issues

### ❌ Figma design doesn't match running code

**This is expected!** The principle is:

> **Code is source of truth. Figma reflects code.**

If you see differences:
1. The code is correct
2. Update Figma to match the running app
3. Use design tokens from `design-tokens.json`
4. Follow [DESIGN_HANDOFF_GUIDE.md](./DESIGN_HANDOFF_GUIDE.md)

**Never modify code to match Figma** unless it's a bug in the code.

---

### ❌ Colors look different in Figma vs. browser

**Cause**: Color space differences (Figma uses its own rendering).

**Solution**: 
1. Use the exact hex values from `/styles/globals.css`
2. Check in browser (source of truth), not Figma preview
3. Ensure Figma color profile is set to sRGB

---

### ❌ Fonts look different

**Cause**: Browser font rendering vs. Figma rendering.

**Solution**: This is normal. Differences of ±1px are acceptable due to:
- Different rendering engines (browser vs. Figma)
- Anti-aliasing differences
- Sub-pixel rendering

The code is correct. Adjust Figma if needed.

---

## Need More Help?

1. **Read documentation**:
   - [QUICK_START.md](./QUICK_START.md)
   - [QUICK_FIX.md](./QUICK_FIX.md)
   - [FIX_IMPORTS.md](./FIX_IMPORTS.md)

2. **Check configurations**:
   - `/tsconfig.json`
   - `/vite.config.ts`
   - `/package.json`

3. **Verify file structure** matches [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)

---

**Most issues are solved by running `npm run fix-imports` and `npm install`!**