# 🚀 Deployment Guide - Trend Radar

This guide covers deploying your Trend Radar website to production.

---

## 📋 Pre-Deployment Checklist

Before deploying, ensure:

- [ ] Local development works (`npm run dev`)
- [ ] Production build works (`npm run build`)
- [ ] All pages tested and working
- [ ] No console errors
- [ ] Content reviewed and finalized
- [ ] Contact email updated
- [ ] Privacy policy reviewed
- [ ] Terms of service reviewed

---

## 🎯 Recommended: Vercel (Easiest)

**Best for:** Quick deployment with zero configuration

### Why Vercel?
- ✅ Free for personal/hobby projects
- ✅ Automatic deployments from Git
- ✅ Built-in CI/CD
- ✅ Free SSL certificate
- ✅ Global CDN
- ✅ Perfect for Vite projects
- ✅ Custom domains supported

### Step-by-Step Deployment

#### 1. Create GitHub Repository

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Trend Radar website"

# Create repository on GitHub, then:
git remote add origin https://github.com/yourusername/trend-radar.git
git branch -M main
git push -u origin main
```

#### 2. Deploy to Vercel

**Option A: Using Vercel Dashboard**
1. Go to [vercel.com](https://vercel.com)
2. Sign up/Login (can use GitHub account)
3. Click "Add New..." → "Project"
4. Import your GitHub repository
5. Vercel auto-detects Vite settings
6. Click "Deploy"
7. Done! ✅

**Option B: Using Vercel CLI**
```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Follow prompts, then production deploy:
vercel --prod
```

#### 3. Configure Custom Domain (Optional)

1. In Vercel Dashboard → Your Project
2. Go to "Settings" → "Domains"
3. Add your custom domain
4. Update DNS records as instructed
5. SSL automatically configured

**Result:** Your site is live! 🎉

---

## 🌊 Option 2: Netlify

**Best for:** Alternative to Vercel, great UI

### Step-by-Step Deployment

#### 1. Build Configuration

Create `netlify.toml` in project root:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

#### 2. Deploy

**Option A: Using Netlify Dashboard**
1. Go to [netlify.com](https://netlify.com)
2. Sign up/Login
3. Click "Add new site" → "Import an existing project"
4. Choose your Git provider (GitHub)
5. Select repository
6. Build settings auto-detected
7. Click "Deploy site"
8. Done! ✅

**Option B: Using Netlify CLI**
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Initialize
netlify init

# Deploy
netlify deploy --prod
```

#### 3. Custom Domain
1. Site settings → Domain management
2. Add custom domain
3. Update DNS records
4. SSL auto-configured

---

## 📄 Option 3: GitHub Pages

**Best for:** Free hosting on GitHub

### Step-by-Step Deployment

#### 1. Install gh-pages

```bash
npm install --save-dev gh-pages
```

#### 2. Update vite.config.ts

Add base URL:

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  base: '/trend-radar/', // Your repo name
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

#### 3. Add Deploy Script

In `package.json`, add:

```json
{
  "scripts": {
    "deploy": "vite build && gh-pages -d dist"
  }
}
```

#### 4. Deploy

```bash
npm run deploy
```

#### 5. Configure GitHub Pages

1. Go to GitHub repository
2. Settings → Pages
3. Source: "gh-pages" branch
4. Save

**Live at:** `https://yourusername.github.io/trend-radar/`

---

## ☁️ Option 4: AWS S3 + CloudFront

**Best for:** Enterprise-grade hosting with full control

### Overview
- S3: Static file hosting
- CloudFront: CDN for global distribution
- Route 53: DNS management (optional)

### Step-by-Step

#### 1. Build the Project

```bash
npm run build
```

#### 2. Create S3 Bucket

1. AWS Console → S3
2. Create bucket (e.g., `trend-radar-prod`)
3. Disable "Block all public access"
4. Enable static website hosting
5. Upload `dist/` contents

#### 3. Set Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::trend-radar-prod/*"
    }
  ]
}
```

#### 4. Create CloudFront Distribution

1. CloudFront → Create Distribution
2. Origin: Your S3 bucket
3. Enable HTTPS
4. Create distribution
5. Wait for deployment (~15 min)

#### 5. Configure Custom Domain

1. Request SSL certificate in ACM
2. Update CloudFront distribution
3. Update DNS (Route 53 or your provider)

**Cost:** ~$0.50-5/month depending on traffic

---

## 🔷 Option 5: Azure Static Web Apps

**Best for:** Microsoft/Azure users

### Step-by-Step

#### 1. Create Static Web App

```bash
# Install Azure CLI
npm install -g @azure/static-web-apps-cli

# Login
az login

# Create resource
az staticwebapp create \
  --name trend-radar \
  --resource-group my-resource-group \
  --location "westus2" \
  --source "https://github.com/yourusername/trend-radar" \
  --branch main \
  --app-location "/" \
  --output-location "dist"
```

#### 2. Configure GitHub Action

Azure auto-creates `.github/workflows/azure-static-web-apps.yml`

#### 3. Deploy

Push to GitHub → Auto-deploys via GitHub Actions

---

## 🐳 Option 6: Docker + Any Host

**Best for:** Self-hosting or specific infrastructure needs

### Dockerfile

Create `Dockerfile`:

```dockerfile
# Build stage
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### nginx.conf

Create `nginx.conf`:

```nginx
events {
  worker_connections 1024;
}

http {
  include /etc/nginx/mime.types;
  default_type application/octet-stream;

  server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
      try_files $uri $uri/ /index.html;
    }
  }
}
```

### Build & Run

```bash
# Build image
docker build -t trend-radar .

# Run container
docker run -p 80:80 trend-radar
```

### Deploy to

- **DigitalOcean App Platform**
- **Railway**
- **Fly.io**
- **Render**
- Any VPS with Docker

---

## 🔧 Build Optimization

### Before Production Build

1. **Update Environment Variables** (if any)

```bash
# Create .env.production
VITE_API_URL=https://api.trendradar.com
```

2. **Test Production Build Locally**

```bash
npm run build
npm run preview
```

3. **Check Bundle Size**

```bash
npm run build

# Output shows:
# dist/assets/index-[hash].js  150kb
# dist/assets/index-[hash].css 50kb
```

### Optimization Tips

**1. Code Splitting**
Already handled by Vite automatically!

**2. Image Optimization**
- Use WebP format
- Compress images before adding
- Use lazy loading

**3. Tree Shaking**
Already handled by Vite!

**4. Minification**
Production builds are auto-minified.

---

## 🔒 Security Checklist

Before going live:

- [ ] HTTPS enabled (via hosting provider)
- [ ] Content Security Policy headers (optional)
- [ ] No API keys in frontend code
- [ ] Privacy policy updated
- [ ] Terms of service updated
- [ ] Contact email functional
- [ ] GDPR compliance (if EU users)
- [ ] Cookie consent (if using cookies)

---

## 📊 Post-Deployment

### 1. Add Analytics

**Google Analytics:**
Add to `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

**Plausible (Privacy-friendly):**
```html
<script defer data-domain="trendradar.com" src="https://plausible.io/js/script.js"></script>
```

### 2. Set Up Monitoring

**Sentry (Error Tracking):**

```bash
npm install @sentry/react
```

In `src/main.tsx`:

```tsx
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "your-dsn-here",
  environment: "production",
});
```

### 3. Performance Monitoring

Use:
- [Lighthouse](https://web.dev/measure)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)

Target scores:
- Performance: 90+
- Accessibility: 95+
- Best Practices: 90+
- SEO: 90+

---

## 🔄 Continuous Deployment

### Auto-Deploy on Git Push

**Vercel/Netlify:**
- Already set up automatically!
- Push to `main` → Auto-deploys

**GitHub Actions (for other hosts):**

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: npm ci
      
    - name: Build
      run: npm run build
      
    - name: Deploy
      run: |
        # Add your deployment commands here
        # e.g., upload to S3, FTP, etc.
```

---

## 🌍 Custom Domain Setup

### General Steps (Any Provider)

1. **Buy domain** (GoDaddy, Namecheap, etc.)

2. **Get deployment URL** (from Vercel/Netlify/etc.)

3. **Add DNS records:**

**A Record:**
```
Type: A
Name: @
Value: [IP from hosting provider]
```

**CNAME Record:**
```
Type: CNAME
Name: www
Value: [your-site].vercel.app
```

4. **Wait for propagation** (5 min - 48 hrs)

5. **SSL auto-configured** by hosting provider

### Provider-Specific Guides

**Vercel:**
- Dashboard → Domains → Add
- Follow instructions
- SSL automatic

**Netlify:**
- Site settings → Domain management
- Add custom domain
- SSL automatic

---

## 📞 Support After Deployment

### Monitoring Checklist

- [ ] Site loads correctly
- [ ] All pages accessible
- [ ] Forms work
- [ ] Links work
- [ ] Mobile responsive
- [ ] Fast load times (<3s)
- [ ] No console errors
- [ ] Analytics tracking

### Maintenance Schedule

**Daily:**
- Check analytics
- Monitor errors (if Sentry set up)

**Weekly:**
- Review performance metrics
- Check uptime

**Monthly:**
- Update dependencies: `npm update`
- Security audit: `npm audit`
- Content updates

---

## 🎉 You're Live!

Congratulations! Your Trend Radar website is now live and accessible worldwide!

### Next Steps

1. Share your URL
2. Submit to search engines
3. Set up social media
4. Monitor analytics
5. Iterate and improve

---

## 📚 Additional Resources

- [Vite Deployment Docs](https://vitejs.dev/guide/static-deploy.html)
- [Vercel Docs](https://vercel.com/docs)
- [Netlify Docs](https://docs.netlify.com/)
- [GitHub Pages Docs](https://pages.github.com/)

---

**Need help with deployment?**
- Email: help@trendradar.com
- Check hosting provider documentation
- Search specific error messages

**Good luck with your launch! 🚀**
