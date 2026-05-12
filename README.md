# Nucleus Consultants — Website

A modern, responsive, multi-page static website for **Nucleus Consultants** (`nucleusconsultants.in`), inspired in structure by `npaconsultant.in` but built with original copy and royalty-free imagery.

## 📁 Project structure

```
NimbusWebsite/
├── index.html              # Home
├── about.html              # About Us
├── services.html           # Services overview
├── contact.html            # Contact form + map
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── css/style.css
│   └── js/main.js
└── services/
    ├── debt-advisory.html
    ├── one-time-settlement.html
    ├── debt-restructuring.html
    ├── debt-syndication.html
    ├── private-equity.html
    └── ots-funding.html
```

## 🧪 Preview locally

Just double-click `index.html`, or for a proper local server:

```powershell
cd c:\Users\SandeepTiwari\NimbusWebsite
python -m http.server 8000
# then open http://localhost:8000
```

## ✏️ Things you should customise BEFORE going live

Search-and-replace these placeholders across all HTML files:

| Placeholder | Replace with |
|---|---|
| `+91-99999-99999` | Your real phone number (also update `tel:` and `wa.me/` links) |
| `info@nucleusconsultants.in` | Your real email |
| `[Your Office Address]` | Full office address |
| Hero / About / Founder images | Your own photos in `assets/img/` then update `<img src="...">` |
| Founder credentials | Real qualifications |
| Testimonials | Real client quotes (with permission) |
| Social media links (`href="#"`) | Real Facebook/X/LinkedIn/Instagram/YouTube URLs |
| Google Maps iframe in `contact.html` | Embed your actual office location |

### Make the contact form actually send email

The form is wired with a JS success message but no backend. Two easy options:

**Option A — Formspree (recommended, free tier):**
1. Sign up at https://formspree.io and create a form → get an endpoint like `https://formspree.io/f/abc123`.
2. In `contact.html`, change the form tag:
   ```html
   <form data-contact action="https://formspree.io/f/abc123" method="POST">
   ```
3. Remove the `e.preventDefault()` block in `assets/js/main.js` (or keep — Formspree handles native submits fine).

**Option B — GoDaddy PHP mail script:**  
GoDaddy's Linux shared hosting supports PHP. Create `send.php` with `mail()` and point the form `action` to it.

---

## 🚀 Deploying to GoDaddy (domain: `nucleusconsultants.in`)

There are 3 common GoDaddy products. Steps depend on which one you have:

### Option 1 — GoDaddy **cPanel / Web Hosting** (most common)

1. **Log in** to GoDaddy → **My Products** → next to your hosting plan click **Manage** → **cPanel Admin**.
2. Open **File Manager** → navigate to `public_html/`.
3. **Delete** any default placeholder files (`index.html`, `cgi-bin` is fine to leave).
4. Click **Upload** → select **all files and folders** from `c:\Users\SandeepTiwari\NimbusWebsite\` (or zip the folder, upload the zip, then right-click → Extract).
   - Make sure the structure inside `public_html/` looks like:
     ```
     public_html/
       index.html
       about.html
       services.html
       contact.html
       robots.txt
       sitemap.xml
       assets/...
       services/...
     ```
5. Visit `https://nucleusconsultants.in` — done.

### Option 2 — GoDaddy **Managed WordPress**
This is the wrong product for a static HTML site. Either:
- Switch to **Web Hosting (cPanel)** in your GoDaddy account, OR
- Use **Option 3** below.

### Option 3 — Any host with **FTP / FileZilla**

1. In GoDaddy cPanel → **FTP Accounts**, create or note an FTP user/password and the FTP host (often `ftp.nucleusconsultants.in`).
2. Install [FileZilla](https://filezilla-project.org).
3. Connect:
   - Host: your FTP host
   - Username / Password: from cPanel
   - Port: 21
4. On the right panel, navigate to `/public_html/`.
5. On the left panel, navigate to `c:\Users\SandeepTiwari\NimbusWebsite\`.
6. Select all files & folders → drag from left to right.
7. Done.

---

## 🌐 Connecting the domain `nucleusconsultants.in`

If you bought hosting + domain together at GoDaddy, this is automatic.  
If domain is at GoDaddy but hosting is elsewhere, in GoDaddy DNS:

- **A record** `@` → IP of your hosting server
- **CNAME** `www` → `@`

DNS propagation: up to 24h (usually under 1h).

## 🔒 Enable HTTPS (free SSL)

1. In cPanel → **SSL/TLS Status** → run **AutoSSL** (GoDaddy provides Let's Encrypt-style free SSL on most plans).
2. Once issued, force HTTPS by creating `.htaccess` in `public_html/`:

```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}/$1 [R=301,L]
```

## ✅ Pre-launch checklist

- [ ] All `[Your Office Address]` and `+91-99999-99999` placeholders replaced
- [ ] Real images uploaded to `assets/img/` and referenced
- [ ] Contact form connected (Formspree or PHP)
- [ ] Google Maps embed updated
- [ ] Social links updated
- [ ] Real testimonials added (with consent)
- [ ] Privacy Policy / Terms / Cookies policy pages added if needed
- [ ] HTTPS enforced via `.htaccess`
- [ ] `robots.txt` and `sitemap.xml` reachable at root
- [ ] Submit `sitemap.xml` to Google Search Console

---

## ⚠️ Legal / IP note

This site is **inspired by the structure** of `npaconsultant.in` but uses **original copy** and **royalty-free Unsplash imagery**. Do not copy proprietary text, branded assets, real client testimonials, or copyrighted photographs from the source site without written permission. Replace stock images with your own photography before launch.
