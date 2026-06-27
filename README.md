# Ouirgan — Website

Static website for **ouirgan.com** — built with pure HTML, CSS, and vanilla JavaScript.  
No framework. No build step. No server required.

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Markup | HTML5 |
| Styles | CSS3 (custom properties, Grid, Flexbox) |
| Scripts | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts (Syne + Inter) |
| Hosting | GitHub Pages |
| DNS / SSL | Cloudflare |

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | Main page — all sections |
| `style.css` | All styles |
| `script.js` | Navbar, fade-in, form, back-to-top, smooth scroll |
| `CNAME` | Custom domain for GitHub Pages |
| `README.md` | This file |

---

## Deployment Guide

### 1 — Upload Files to GitHub

**Option A — GitHub website (no terminal needed):**
1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it (e.g. `ouirgan`) and set it to **Public**
4. Click **Create repository**
5. Click **uploading an existing file**
6. Drag and drop all project files: `index.html`, `style.css`, `script.js`, `CNAME`, `README.md`
7. Click **Commit changes**

**Option B — Terminal (Git CLI):**
```bash
cd /path/to/ouirgan
git init
git branch -m main
git add .
git commit -m "Initial commit — ouirgan.com"
gh repo create YOUR_USERNAME/ouirgan --public --source=. --remote=origin --push
```

---

### 2 — Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top tab)
3. In the left sidebar, click **Pages**
4. Under **Source**, select **Deploy from a branch**
5. Under **Branch**, select **main**
6. Under **Folder**, select **/ (root)**
7. Click **Save**

GitHub will build the site in ~1 minute.  
It will be live at: `https://YOUR_USERNAME.github.io/ouirgan`

---

### 3 — Connect the Custom Domain

**Step 1 — Add the domain in GitHub Pages:**
1. In **Settings → Pages**, find the **Custom domain** field
2. Type `ouirgan.com` and click **Save**

**Step 2 — Verify the CNAME file:**  
The repository must contain a file named `CNAME` (no extension) with this content:
```
ouirgan.com
```
This file is already included in this project.

**Step 3 — Wait for DNS propagation** (15–60 minutes after setting DNS records).

**Step 4 — Enable HTTPS:**  
After DNS propagates, go back to **Settings → Pages** and check **Enforce HTTPS**.

---

### 4 — Connect the Domain Using Cloudflare

Cloudflare adds DNS management, SSL/TLS, caching, and HTTPS redirect on top of GitHub Pages.

**Step 1 — Add domain to Cloudflare:**
1. Go to [cloudflare.com](https://cloudflare.com) and sign in
2. Click **Add a Site**, enter `ouirgan.com`
3. Select the **Free plan**
4. Cloudflare will scan your existing DNS records

**Step 2 — Add DNS records pointing to GitHub Pages:**

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | @ | 185.199.108.153 | DNS only (grey cloud) |
| A | @ | 185.199.109.153 | DNS only (grey cloud) |
| A | @ | 185.199.110.153 | DNS only (grey cloud) |
| A | @ | 185.199.111.153 | DNS only (grey cloud) |
| CNAME | www | YOUR_USERNAME.github.io | DNS only (grey cloud) |

> **Important:** Set records to **DNS only** (grey cloud), not Proxied (orange cloud).  
> GitHub Pages needs to issue the SSL certificate directly.  
> After the certificate is issued, you can switch to Proxied if you want Cloudflare caching.

**Step 3 — Update nameservers at your registrar:**  
Cloudflare will give you two nameservers (e.g. `nina.ns.cloudflare.com`).  
Go to your domain registrar (Namecheap, GoDaddy, etc.) and replace the default nameservers with these.

**Step 4 — Enable SSL/TLS in Cloudflare:**
1. In Cloudflare dashboard, go to **SSL/TLS**
2. Set mode to **Full** (not Flexible, not Full Strict)
3. Under **Edge Certificates**, enable **Always Use HTTPS**
4. Enable **Automatic HTTPS Rewrites**

**Step 5 — Verify:**  
After propagation (up to 24 hours), `https://ouirgan.com` should load with a valid SSL certificate and automatic HTTP → HTTPS redirect.

---

### 5 — Contact Form on Static Hosting

> **Important:** Contact forms do not work on static hosting (GitHub Pages, Cloudflare Pages) without connecting an external form service.

The form in `index.html` is **UI only** by default. It shows a JavaScript alert on submit and does not send any email or store any data.

**To connect a real form service:**

| Service | Free tier | Setup |
|---------|-----------|-------|
| [Formspree](https://formspree.io) | 50 submissions/month | Add `action="https://formspree.io/f/YOUR_ID"` |
| [Getform](https://getform.io) | 50 submissions/month | Add `action="https://getform.io/f/YOUR_ID"` |
| [Web3Forms](https://web3forms.com) | 250 submissions/month | Add `action` + hidden `access_key` input |
| [Netlify Forms](https://www.netlify.com/products/forms/) | 100 submissions/month | Only works if hosted on Netlify |

**Formspree setup (recommended):**
1. Sign up at [formspree.io](https://formspree.io)
2. Create a new form → copy the endpoint URL
3. In `index.html`, find the `<form>` tag and update it:
   ```html
   <form
     class="contact-form fade-in"
     action="https://formspree.io/f/YOUR_FORM_ID"
     method="POST"
   >
   ```
4. In `script.js`, the `initForm()` function will automatically detect the real action URL and skip the JS alert — the form will submit natively to Formspree.
5. Formspree sends submissions to your email inbox.

---

## How to Update the Site

```bash
# Edit index.html, style.css, or script.js
# Then:
cd /path/to/ouirgan
git add .
git commit -m "Update: describe your change"
git push
# GitHub Pages redeploys automatically in ~1 minute
```

---

## How to Edit Content

| What | Where |
|------|-------|
| Site title / meta | `<head>` section in `index.html` |
| Logo name | `.logo` in the `<header>` |
| Hero headline & subtitle | `.hero-content` in `index.html` |
| About text | `.about-text` section |
| Service cards | `.services-grid` — edit `.sv-title` and `.sv-desc` |
| Contact email | `.ci-value` in contact info cards + `script.js` alert |
| WhatsApp number | `.ci-value` in contact info cards |
| Colors | `:root` variables in `style.css` |
| Fonts | Google Fonts `<link>` in `<head>` + `--font-head` / `--font-body` in `style.css` |

---

*© 2026 Ouirgan*
