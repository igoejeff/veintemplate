# 🏥 Medical Clinic Website — Template Guide
### Built by Genspark AI | Based on Atlanta Medical Clinic

---

## ⚠️ IMPORTANT — Read This First

This is a **production-ready medical clinic website template**.
- **DO NOT edit this template directly** for client work
- **Always start a fresh copy** for each new client
- The master template lives at: `github.com/igoejeff/atlantamedicalvein`

---

## 🚀 How to Start a New Client Site

1. Go to `github.com/igoejeff/atlantamedicalvein`
2. Click **"Use this template"** (green button)
3. Name the new repo after the client (e.g. `buckhead-vein-center`)
4. Download the ZIP of the new repo
5. Start a **brand new Genspark conversation**
6. Upload the ZIP and say:
   > *"Here is my medical clinic website template. Please rebuild this for [CLIENT NAME] using the details below..."*
7. Paste the Client Intake Checklist (below) filled out for that client

---

## 📋 Client Intake Checklist
*Send this to every new client before starting their site*

```
CLINIC BASICS
─────────────────────────────────────────
Clinic Name:
Tagline / Slogan:
Primary Phone:
Secondary Phone:
Email Address:
Website Domain (if they have one):

ADDRESS
─────────────────────────────────────────
Street Address:
Suite / Floor:
City, State, ZIP:
Google Maps Link:

HOURS
─────────────────────────────────────────
Monday–Friday:
Saturday:
Sunday:

BRANDING
─────────────────────────────────────────
Logo file: (attach PNG or SVG)
Primary brand color (hex): e.g. #1B75BB
Secondary/dark color (hex): e.g. #0d2b55
Accent color (hex): e.g. #0fa3b1
Font preference: (Modern / Classic / Bold)

DOCTORS & TEAM
─────────────────────────────────────────
Doctor 1 Name + Title:
Doctor 1 Bio (2–3 sentences):
Doctor 1 Photo: (attach)
Doctor 2 Name + Title:
Doctor 2 Bio:
Doctor 2 Photo: (attach)
Office Manager Name:
Total number of staff:

SERVICES OFFERED
─────────────────────────────────────────
(Check all that apply and add details)
[ ] Varicose Vein Treatment
[ ] Spider Vein Removal
[ ] Sclerotherapy
[ ] VENCLOSE RFA
[ ] Varithena Microfoam
[ ] ClariVein
[ ] Knee Pain Treatment
[ ] Neuropathy Treatment
[ ] Diabetes Management
[ ] Other:

STATS / SOCIAL PROOF
─────────────────────────────────────────
Years in business:
Number of patients treated:
Google review rating (e.g. 4.7):
Number of Google reviews:
Number of staff/team members:

INSURANCE ACCEPTED
─────────────────────────────────────────
[ ] BlueCross BlueShield
[ ] Aetna
[ ] Cigna
[ ] UnitedHealthcare
[ ] Humana
[ ] Medicare
[ ] Medicaid
[ ] Tricare
[ ] Other:

MEDIA & CONTENT
─────────────────────────────────────────
Hero/background photo: (attach)
Before & after photos: (attach, min 2–3)
Explainer video: (Vimeo URL or file)
Blog posts to include: (yes/no — topics?)

SOCIAL MEDIA
─────────────────────────────────────────
Facebook URL:
Instagram URL:
Google Business URL:
YouTube URL:
Yelp URL:

SEO / LOCAL
─────────────────────────────────────────
Primary city/area to target:
Top 3 services to rank for:
Competitors to be aware of:
```

---

## 🎨 How to Change the Color Scheme
*5 lines in `css/style.css` — change these and the whole site recolors*

Open `css/style.css` and find this section at the very top:

```css
:root {
  --blue:        #1B75BB;  /* PRIMARY — buttons, links, accents */
  --blue-dark:   #0d2b55;  /* DARK — hero bg, headings */
  --blue-mid:    #2a5fa0;  /* MID — hover states */
  --blue-light:  #e8f4ff;  /* LIGHT — backgrounds, badges */
  --teal:        #0fa3b1;  /* ACCENT — highlights, tags */
}
```

### Color Scheme Examples for Different Specialties

| Specialty | Primary | Dark | Accent |
|-----------|---------|------|--------|
| Vein Clinic (current) | #1B75BB | #0d2b55 | #0fa3b1 |
| Orthopedics | #2E7D32 | #1B5E20 | #FF8F00 |
| Dermatology | #AD1457 | #880E4F | #F06292 |
| Dental | #00838F | #005662 | #4DD0E1 |
| Chiropractic | #4527A0 | #1A0072 | #7C4DFF |
| General Practice | #1565C0 | #0D47A1 | #42A5F5 |
| Med Spa | #6A1B9A | #4A148C | #CE93D8 |

---

## 📝 Complete List of Things to Change Per Client

### In `index.html`
- [ ] `<title>` tag — clinic name + specialty + city
- [ ] `<meta name="description">` — unique description
- [ ] All instances of clinic name
- [ ] Phone number (search: `404-609-0870` / `4046090870` / `404.609.0870`)
- [ ] Address (search: `197 14th St`)
- [ ] Email address
- [ ] Hero headline (line ~111)
- [ ] Hero subheadline
- [ ] Stats bar numbers (patients, years, satisfaction %)
- [ ] Services section — treatment names & descriptions
- [ ] Doctor/team names and bios
- [ ] Testimonial quotes and patient names
- [ ] Insurance logos (add/remove as needed)
- [ ] Blog post content
- [ ] Footer social media links
- [ ] Google Maps link
- [ ] JSON-LD structured data (name, address, phone, services)
- [ ] Open Graph image URL
- [ ] Logo image (`images/amc-logo.png`)
- [ ] Hero background image (`images/hero-bg.jpg`)

### In `blog.html`
- [ ] `<title>` tag
- [ ] `<meta name="description">`
- [ ] Clinic name in header/footer
- [ ] Phone + address
- [ ] Blog post titles, images, and content
- [ ] Canonical URL

### In `services/*.html` (all 5 files)
- [ ] `<title>` tags
- [ ] Meta descriptions
- [ ] Clinic name, phone, address throughout
- [ ] Service descriptions
- [ ] FAQ answers
- [ ] Canonical URLs

### In `sitemap.xml`
- [ ] All `<loc>` URLs — replace domain name
- [ ] `<lastmod>` dates

### In `robots.txt`
- [ ] Sitemap URL at the bottom

### Images to Replace
| File | Replace With |
|------|-------------|
| `images/amc-logo.png` | Client logo |
| `images/hero-bg.jpg` | Client hero photo |
| `images/leg-pain.jpg` | Relevant condition photo |
| `images/ba-photo-1.jpg` | Client before/after #1 |
| `images/ba-photo-2.jpg` | Client before/after #2 |
| `images/ba-photo-3.jpg` | Client before/after #3 |
| `images/video-poster.jpg` | Video thumbnail |
| `images/insurance/*.png` | Update for accepted plans |

---

## 🔍 Quick Find & Replace Reference
*Search for these exact strings and replace with client info*

| Search For | Replace With |
|------------|-------------|
| `Atlanta Medical Clinic` | New clinic name |
| `197 14th St NW, Ste 300` | New street address |
| `Atlanta, GA 30318` | New city, state, ZIP |
| `404-609-0870` | New phone |
| `404.609.0870` | New phone (formatted) |
| `4046090870` | New phone (digits only) |
| `info@atlantamedicalclinic.com` | New email |
| `atlantamedicalclinic.com` | New domain |
| `ATLMedicalClinic` | New Twitter handle |
| `33.7838` | New latitude |
| `-84.3902` | New longitude |
| `Atlanta, GA` | New city, state |
| `30318` | New ZIP code |

---

## 📁 File Structure Reference

```
index.html                     ← Homepage (edit most content here)
blog.html                      ← Blog hub page
team-page.html                 ← Team/about page
sitemap.xml                    ← Update all URLs + domain
robots.txt                     ← Update sitemap URL only

css/
  style.css                    ← Change :root colors at top

js/
  main.js                      ← Usually no changes needed

services/
  varicose-vein-treatment.html ← Or replace with client services
  spider-vein-treatment.html
  venclose-rfa.html
  varithena.html
  sclerotherapy.html

images/
  amc-logo.png                 ← REPLACE with client logo
  hero-bg.jpg                  ← REPLACE with client photo
  leg-pain.jpg                 ← Replace if different specialty
  ba-photo-1.jpg               ← REPLACE before/after photos
  ba-photo-2.jpg               ← REPLACE before/after photos
  ba-photo-3.jpg               ← REPLACE before/after photos
  video-poster.jpg             ← REPLACE video thumbnail
  blog/                        ← Replace blog images
  insurance/                   ← Add/remove insurance logos
```

---

## ✅ Pre-Launch Checklist

Before going live with any new client site:

### Content
- [ ] All placeholder text replaced with real content
- [ ] All images replaced (no AMC photos)
- [ ] Phone numbers correct on every page
- [ ] Address correct on every page
- [ ] Doctor names and bios accurate
- [ ] Services match what clinic actually offers
- [ ] Insurance list verified with client

### SEO
- [ ] Unique title tag on every page
- [ ] Unique meta description on every page
- [ ] Canonical URLs updated to new domain
- [ ] Sitemap.xml updated with new domain
- [ ] robots.txt sitemap URL updated
- [ ] JSON-LD structured data updated (name, address, phone, coords)
- [ ] Open Graph image updated
- [ ] Google Maps link updated

### Technical
- [ ] All internal links working
- [ ] Video playing correctly (Vimeo embed)
- [ ] Contact form tested
- [ ] Mobile responsive (test on phone)
- [ ] All images loading
- [ ] No broken links
- [ ] HTTPS enforced on GitHub Pages

### Post-Launch
- [ ] Submit sitemap to Google Search Console
- [ ] Claim/update Google Business Profile
- [ ] Test on dnschecker.org
- [ ] Hard refresh to confirm live version
- [ ] Send client the live URL

---

## 💰 Suggested Pricing for Client Sites

| Package | Includes | Price |
|---------|----------|-------|
| **Starter** | Template customization, 1 revision | $1,500 |
| **Standard** | Template + custom blog posts, 3 revisions | $2,500 |
| **Premium** | Full custom content, SEO setup, Google Search Console | $4,000 |
| **Monthly Care** | Updates, new blog posts, SEO monitoring | $200/mo |

---

## 📞 Template Support

This template was built with:
- ✅ Gold-standard SEO (Schema.org, Open Graph, FAQ schema)
- ✅ Mobile responsive design
- ✅ Google-style star ratings
- ✅ Before/after photo sections
- ✅ Video embed support (Vimeo)
- ✅ Insurance logo strip
- ✅ Contact/consultation form
- ✅ Blog with 9 articles
- ✅ 5 dedicated service pages
- ✅ XML sitemap + robots.txt

*Last updated: March 2, 2026*
