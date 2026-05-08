# TBO Invoice Studio — Team Black Origins

A fully featured, premium invoice editor built for **Team Black Origins**.  
No backend needed. 100% static HTML — deploy to Vercel in under 2 minutes.

---

## 🚀 Deploy to Vercel (3 Methods)

### Method 1 — Vercel CLI (Fastest, Recommended)

```bash
# 1. Install Vercel CLI globally
npm install -g vercel

# 2. Navigate into this folder
cd tbo-invoice

# 3. Deploy (follow prompts — choose defaults)
vercel

# 4. For production deployment
vercel --prod
```

Your live URL will appear in the terminal:  
`✅  https://tbo-invoice-studio.vercel.app`

---

### Method 2 — GitHub + Vercel Dashboard (Easiest for Updates)

1. Create a new GitHub repository (e.g. `tbo-invoice`)
2. Push this folder to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial: TBO Invoice Studio"
   git remote add origin https://github.com/YOUR_USERNAME/tbo-invoice.git
   git push -u origin main
   ```
3. Go to [vercel.com](https://vercel.com) → **New Project**
4. Import your GitHub repo
5. Framework Preset: **Other** (leave all settings default)
6. Click **Deploy**

Every future `git push` auto-deploys. ✅

---

### Method 3 — Drag & Drop (No CLI or GitHub)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the `tbo-invoice` **folder** onto the page
3. Click **Deploy**

Done in 30 seconds.

---

## ✏️ Features

| Feature | Details |
|---|---|
| **10 Preset Themes** | Gold Black, Navy Blue, Forest Green, Crimson, Clean White, Royal Purple, Copper, Emerald, Midnight, Monochrome |
| **Full Color Control** | Accent, Background, Cards, Text (3 levels), Table Header, Grand Total Bar, Corner Decorations |
| **Logo Upload** | PNG / SVG / JPG — replaces hex monogram |
| **Inline Click-to-Edit** | Click any text on the invoice preview to edit it in a modal |
| **Sidebar Form** | Full control over every field via 4 tabs: Brand, Invoice, Items, Text |
| **Line Items** | Add/remove unlimited items with name, description, delivery, qty, price |
| **Auto-Calculations** | Subtotal, deposit, discount, tax %, balance due — all live |
| **Custom Labels** | Every label (From, Bill To, Notes, Terms, column headers) is editable |
| **Font Selector** | 5 font options changeable live |
| **Status Badge** | Awaiting Payment, Paid, Overdue, Draft, Partially Paid, Cancelled |
| **Zoom Controls** | Zoom in/out/fit the preview |
| **Export HTML** | Downloads a standalone print-ready HTML file |
| **Print to PDF** | Opens print dialog — Save as PDF for pixel-perfect A4 output |

---

## 📁 File Structure

```
tbo-invoice/
├── index.html      ← Entire app (editor + invoice engine)
├── vercel.json     ← Vercel deployment config
└── README.md       ← This file
```

---

## 🖨 Printing to PDF

1. Click **Print / PDF** in the sidebar
2. A new tab opens with the clean invoice (no editor UI)
3. Browser print dialog appears automatically
4. Set: **Destination → Save as PDF**, **Paper: A4**, **Margins: None**
5. Click Save

---

## 🎨 Custom Domain on Vercel

1. Go to your project → **Settings → Domains**
2. Add your domain (e.g. `invoice.teamblackorigins.com`)
3. Add the DNS record shown to your domain provider
4. Done — HTTPS is automatic

---

## ✅ Requirements

- No backend, no database, no Node.js runtime
- Just a static HTML file
- Works on any static host: Vercel, Netlify, GitHub Pages, Cloudflare Pages

---

**Team Black Origins — Crafting Digital Excellence**  
`teamblackorigins.com`
