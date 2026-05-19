# Saf & Co Beauty — safind.co

Premium eyebrow tattooing and eyelash extensions · Wodonga, VIC

---

## Project structure

```
safind-co/
├── public/
│   ├── index.html        ← Main landing page
│   ├── thank-you.html    ← Netlify form success redirect
│   ├── 404.html          ← Custom 404 page
│   ├── robots.txt        ← SEO crawler rules
│   └── sitemap.xml       ← SEO sitemap
├── netlify.toml          ← Netlify build + redirect + header config
├── .gitignore
└── README.md
```

---

## Deployment (GitHub → Netlify continuous deployment)

### Step 1 — Push to GitHub

1. Create a new repository at [github.com/new](https://github.com/new)
   - Name: `safind-co`
   - Visibility: Private (recommended)
   - Do NOT initialise with README (you already have one)

2. In your terminal, from this project folder:

```bash
git init
git add .
git commit -m "Initial site — Saf & Co Beauty"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/safind-co.git
git push -u origin main
```

---

### Step 2 — Connect Netlify to GitHub

1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import an existing project**
2. Choose **GitHub** → authorise Netlify → select `safind-co`
3. Build settings (Netlify auto-detects from `netlify.toml`):
   - **Branch to deploy:** `main`
   - **Build command:** *(leave blank)*
   - **Publish directory:** `public`
4. Click **Deploy site**

Netlify builds and publishes in ~30 seconds. Every `git push` to `main` triggers a new deploy automatically.

---

### Step 3 — Connect your GoDaddy domain (safind.co)

**In Netlify:**
1. Site settings → **Domain management → Add custom domain**
2. Enter `safind.co` → confirm
3. Netlify provides two values — either:
   - **Option A (recommended): Netlify DNS** — copy the 4 nameservers Netlify gives you
   - **Option B: External DNS** — add a CNAME record pointing `www` → your Netlify subdomain, and an ALIAS/ANAME for the apex `safind.co`

**In GoDaddy:**
1. Log in → **My Products → DNS → Manage**
2. If using Option A (Netlify DNS):
   - Scroll to **Nameservers → Change → Custom**
   - Replace all existing nameservers with the 4 Netlify provides
   - DNS propagation takes 24–48 hrs

**Enable HTTPS:** Netlify auto-provisions a free Let's Encrypt SSL certificate once your domain is connected.

---

### Step 4 — Enable Netlify Forms

1. In Netlify dashboard → **Site → Forms**
2. You should see `booking-request` appear after the first deploy
3. Click **booking-request → Form notifications → Add notification**
4. Choose **Email notification** → enter `hello@safind.co`
5. Every form submission now sends you an instant email with all client details

---

## Making updates

To update the site after initial deployment:

```bash
# Edit public/index.html (or any other file) then:
git add .
git commit -m "Update: describe what you changed"
git push
```

Netlify detects the push and redeploys automatically. No manual uploads needed.

---

## Checklist before going live

- [ ] Replace `0400 000 000` with your real phone number in `index.html`
- [ ] Replace `hello@safind.co` with your real email (or confirm it's active)
- [ ] Replace `@safandcobeauty` with your real Instagram handle
- [ ] Add your real address once council-registered (or keep "address on confirmation")
- [ ] Embed Google Maps in the location section (replace the placeholder SVG grid)
- [ ] Add a real profile photo / before & after images to the hero and about sections
- [ ] Set up Netlify form email notifications (Step 4 above)
- [ ] Confirm HTTPS is active (green padlock in browser)
- [ ] Submit `https://safind.co/sitemap.xml` to Google Search Console

---

## Tech stack

| Layer | Tool |
|---|---|
| Hosting | Netlify (free tier) |
| Forms | Netlify Forms (free — 100 submissions/month) |
| Domain | GoDaddy (safind.co) |
| SSL | Let's Encrypt via Netlify (free, auto-renews) |
| Fonts | Google Fonts — Cormorant Garamond + Jost |
| Framework | Vanilla HTML/CSS/JS — no dependencies |

---

## Upgrading form submissions (optional)

Netlify free tier includes 100 form submissions/month. If you need more:
- Upgrade to Netlify Pro ($19/month) for 1,000/month
- Or integrate a free alternative like [Formspree](https://formspree.io) or [Web3Forms](https://web3forms.com) by replacing the `netlify` attribute with their endpoint

---

*© 2025 Saf & Co Beauty · safind.co · Wodonga, VIC*
