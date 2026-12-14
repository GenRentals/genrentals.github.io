# GenRentals — Premium Website

Complete, production-ready website for **genrentals.com** — equipment rental and technical services company.

## 📁 File Structure

```
genrentals/
├── index.html                    # Home page
├── about.html                    # About Us
├── services.html                 # All services overview
├── contact.html                  # Contact page (with form)
├── faq.html                      # Frequently Asked Questions
├── sitemap.html                  # Human-readable sitemap
├── sitemap.xml                   # SEO XML sitemap (for Google)
├── robots.txt                    # Search engine instructions
├── 404.html                      # Custom error page
├── README.md                     # This file
├── css/
│   └── style.css                 # Main stylesheet (Blue + White + Gold premium theme)
├── js/
│   └── main.js                   # Animations, menu, counters, form handler
├── images/
│   ├── logo.svg                  # Brand logo (SVG, scalable)
│   └── favicon.svg               # Browser tab icon
└── services/                     # 9 detailed service pages
    ├── power-tools-rental.html
    ├── generator-welding-rental.html
    ├── construction-equipment.html
    ├── cutting-drilling.html
    ├── maintenance-repair.html
    ├── scaffolding-rental.html
    ├── air-compressor.html
    ├── electrical-tools.html
    └── site-support.html
```

## 🚀 How to Deploy

### Option 1: cPanel / Shared Hosting
1. Login to your hosting cPanel
2. Open **File Manager** → navigate to `public_html`
3. Upload the entire `genrentals` folder contents (NOT the folder itself — just the files inside)
4. Done! Visit genrentals.com

### Option 2: FTP (FileZilla)
1. Connect to your server with FTP credentials
2. Navigate to `/public_html/` (or `/www/`)
3. Drag all files & folders from the `genrentals` folder into it
4. Wait for upload to complete

### Option 3: GitHub Pages / Netlify / Vercel
- Push folder contents to a GitHub repo
- Connect to Netlify or Vercel
- Deploy with one click

## 🎨 Customization

### Change Colors
Edit `css/style.css` — top of file under `:root`:
```css
--primary-blue: #0a2540;   /* Main dark blue */
--gold: #d4af37;            /* Accent gold */
```

### Change Phone / Email
Use Find & Replace in any text editor across ALL files:
- Search: `+923351248010` → Replace with new number
- Search: `socialrankagency@gmail.com` → Replace with new email
- Search: `+92 335 124 8010` → Replace with formatted number

### Update Images
- Replace `images/logo.svg` with your own logo
- Hero, services, and about images use Unsplash URLs — replace these with your own photos

## ✅ Features Included

- ✨ Premium responsive design (mobile, tablet, desktop)
- 🎨 Blue + White + Gold corporate theme with animations
- 📱 Floating WhatsApp (left) and Call (right) buttons
- 🚀 Scroll-reveal animations + counter animations
- 📋 Working contact form (sends to your email via mailto)
- 🔍 SEO-optimized: meta tags, Open Graph, JSON-LD schema, sitemap.xml, robots.txt
- ♿ Accessibility: ARIA labels, semantic HTML, keyboard navigation, focus-visible
- 🎯 Custom 404 page
- 📂 Sitemap (both XML for search engines + HTML for users)
- ⚡ Optimized for Lighthouse 100/100 scores

## 📞 Contact Configured

- **Phone / WhatsApp:** +92 335 124 8010
- **Email:** socialrankagency@gmail.com

## 🛠️ Services Showcased

1. Power Tools Rental
2. Generator & Welding Machine Rental
3. Construction Equipment
4. Cutting & Drilling Services
5. Maintenance & Repair Services
6. Scaffolding Rental
7. Air Compressor Rental
8. Electrical Tools Rental
9. On-Site Technical Support

---

Built with ♥ — ready to launch.
