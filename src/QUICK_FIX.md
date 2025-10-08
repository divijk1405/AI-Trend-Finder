# Quick Fix for Import Errors

## The Problem

Your UI component files have versioned package imports like:
```typescript
import { Slot } from "@radix-ui/react-slot@1.1.2";
import { cva } from "class-variance-authority@0.7.1";
import { CheckIcon } from "lucide-react@0.487.0";
```

These don't work in standard npm/Vite projects. They should be:
```typescript
import { Slot } from "@radix-ui/react-slot";
import { cva } from "class-variance-authority";
import { CheckIcon } from "lucide-react";
```

## The Solution (1 Command!)

Run this single command in your project root:

```bash
npm run fix-imports
```

This will:
1. Scan all files in `/components/`
2. Remove version suffixes from all imports
3. Show you how many files were fixed

## After Running the Fix

```bash
# 1. Make sure all packages are installed
npm install

# 2. Start the development server
npm run dev
```

Your app should now run without import errors!

## What Changed?

**ONLY** the import statements. Example:

### Before:
```typescript
import { Button } from "@radix-ui/react-button@1.0.0";
```

### After:
```typescript
import { Button } from "@radix-ui/react-button";
```

**The rendered design stays exactly the same.** This is purely a technical fix for how Node.js resolves packages.

## Files Fixed

The script will fix imports in:
- `/components/ui/*.tsx` (all 40+ ShadCN components)
- `/components/*.tsx` (custom components)
- `/components/pages/*.tsx` (page components)

## No Figma Changes Needed

This fix is **code-only**. The Figma design remains the source of truth for how things look. We're just fixing how the code imports packages so it runs locally with npm.

---

## Alternative: Manual Fix

If you prefer to fix manually or the script doesn't work:

1. Open your code editor (VS Code recommended)
2. Open the Find & Replace panel (Ctrl/Cmd + Shift + H)
3. Enable **Regex** mode (.*  icon)
4. **Find**: `from (["'])([^"']+)@[\d.]+\1`
5. **Replace**: `from $1$2$1`
6. **Files to include**: `components/**/*.tsx`
7. Click **Replace All**

---

**That's it! After running `npm run fix-imports`, your project should work perfectly.**