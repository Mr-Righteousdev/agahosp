# DESIGN BRIEF — Aga Khan Hospital Nairobi Website Redesign
> This file is a brief for the AI design agent using Impeccable + OpenCode.
> Read this fully before starting. Then run `/impeccable craft` to begin.

---

## PROJECT OVERVIEW

**Client:** Aga Khan Hospital Nairobi
**Current Website:** https://www.agakhanhospitals.org/nairobi
**Location:** Third Parklands Avenue, Nairobi, Kenya
**Type:** Private Specialist & Teaching Hospital
**Goal:** Redesign the full website to resolve all identified UI weaknesses
while preserving what already works — creating a world-class digital
experience worthy of one of East Africa's leading hospitals.

---

## WHO USES THIS WEBSITE

- **Patients** searching for a specialist or department quickly
- **Insurance holders** checking coverage and accepted providers
- **International patients** flying in for specialist treatment
- **Families** looking for paediatric or maternal care
- Most visitors are on **mid-range Android phones** on Safaricom or Airtel data

---

## WHAT TO KEEP (Strengths — Do Not Remove These)

- Consistent Aga Khan branding — colours, logo and typography across all pages
- Department and speciality listings — keep them prominent and well-organised
- Contact information (phone, location) in the header — do not hide or move this
- Professional facility photography — real images build patient trust
- Mobile-responsive skeleton — improve it, do not throw it away

---

## WHAT TO FIX (Weaknesses — These Must Be Solved in the Redesign)

### Fix 1 — No Online Appointment Booking
**Where to point on the current site:** Open any Services page — show the audience
that the only option available is a plain phone number. There is no form, no calendar,
no way to book digitally.
**Where to point on the redesign:** Point to the "Book Appointment" section — show
the dropdown for department selection, the date picker, the patient details fields,
and the "Confirm Appointment" button. Highlight that this works at any hour.

**Solution:** Build a dedicated appointment booking section with:
- Dropdown to select department (e.g. Cardiology, Dental, Paediatrics)
- Date picker for preferred appointment date
- Fields for patient name, phone number and insurance provider
- A bold "Book My Appointment" submit button
- Confirmation message after submission

---

### Fix 2 — Homepage Loads Too Slowly
**Where to point on the current site:** On a mobile device or browser throttled to
mobile speed — show the audience the loading spinner sitting on a blank page for
several seconds before the hero image appears.
**Where to point on the redesign:** Show the homepage loading instantly on the same
throttled connection. Point to the clean, single static hero image with a CSS overlay —
no slider, no heavy plugin, just one strong image and a headline.

**Solution:** Use lightweight, compressed hero images. Replace image sliders with a
single strong static hero with a CSS overlay. No heavy JavaScript plugins on load.

---

### Fix 3 — Navigation Bar Is Overcrowded
**Where to point on the current site:** Hover across the top navigation bar — show
the audience how many items are crammed in with no grouping, making it hard to
know where to start.
**Where to point on the redesign:** Point to the restructured navigation showing
clean grouped labels — "For Patients | Our Services | Doctors | About | Contact" —
and highlight the distinct "Book Appointment" button styled separately from the menu.
On mobile, show the hamburger menu opening and closing cleanly.

**Solution:** Restructure navigation into 5 logical groups. On mobile, collapse into
a hamburger menu. "Book Appointment" must be a visually distinct CTA button in the nav.

---

### Fix 4 — No Live Chat or Instant Support
**Where to point on the current site:** Scroll the entire homepage and all service
pages — show that there is no WhatsApp button, no chatbot, no live support option
anywhere on the site.
**Where to point on the redesign:** Point to the bottom-right corner of every page —
show the floating WhatsApp button. Click it to demonstrate the pre-filled message
that opens directly in WhatsApp.

**Solution:** Add a floating WhatsApp chat button on every page (bottom-right)
with a pre-filled message: "Hello, I need help with..."

---

### Fix 5 — No Patient Testimonials
**Where to point on the current site:** Scroll the entire homepage — show the
audience that there is not a single patient review, rating or success story anywhere.
**Where to point on the redesign:** Point to the Testimonials section on the homepage —
show the 4 patient review cards, each with a name, a short quote and a 5-star rating.
Explain that this gives new patients the confidence to choose the hospital.

**Solution:** Add a Testimonials section on the homepage with at least 4 patient
review cards — name, short quote and star rating on each.

---

### Fix 6 — No Clear Homepage Call-to-Action
**Where to point on the current site:** Look at the hero section — show that
there is no prominent button or prompt telling the user what to do when they land.
**Where to point on the redesign:** Point to the two bold CTA buttons sitting
directly on the hero section: "Book Appointment" (primary, filled) and
"Find a Doctor" (secondary, outline). These are visible without any scrolling.

**Solution:** Place two bold CTA buttons on the hero section —
"Book Appointment" and "Find a Doctor" — visible above the fold on all screen sizes.

---

## DESIGN DIRECTION

### Colours
- **Primary:** Deep Aga Khan Red — `#8B0000` (brand heritage, authority)
- **Secondary:** Warm Ivory — `#FAF7F2` (clean, calm, welcoming)
- **Accent:** Polished Gold — `#B8860B` (prestige, trust)
- **Text:** Rich Charcoal — `#1C1C1C`
- **Background:** Off-white — `#F9F9F7`
- Do NOT use generic blue hospital clichés or purple gradients

### Typography
- **Headings:** Cormorant Garamond — elegant, authoritative serif
- **Body:** Source Sans 3 — highly readable, minimum 16px on mobile
- Do NOT use Inter, Roboto or Arial

### Tone & Feel
- **Prestigious and warm** — world-class care with a human touch
- **Calm and reassuring** — patients are anxious; simplicity reduces stress
- **Trustworthy** — real doctor names, real department photos, real prices

### Layout
- Hero: Full-width with soft red overlay on a facility photo, headline, and two CTAs
- Section order: Hero → Departments → Find a Doctor → Insurance → Testimonials → News → Footer
- Generous white space between every section — no cards nested inside cards

---

## PAGES TO BUILD

1. **Homepage** — Hero, Departments, Doctor spotlight, Insurance partners, Testimonials, News, Footer
2. **Services Page** — Full department grid with icons, names and short descriptions
3. **Find a Doctor Page** — Filterable doctor cards (by speciality) with photo, name, title
4. **Book Appointment Page** — Full booking form (see Fix 1)
5. **News & Health Tips Page** — Clean article list with date, category and Read More
6. **Contact Page** — Map placeholder, all phone lines, email, WhatsApp link, enquiry form

---

## AGENT COMMANDS TO RUN (in order)

```
/impeccable teach
/impeccable craft
/audit homepage
/critique homepage
/polish homepage
/adapt mobile
/harden contact-form
/typeset
/layout
/polish all
```

---

## ANTI-PATTERNS TO AVOID

- No Inter font as the primary typeface
- No generic blue-purple hospital gradients
- No image sliders or carousels with autoplay
- No gray text on coloured backgrounds
- No cards nested inside cards
- No walls of text — break everything into short, scannable sections

---

## OUTPUT EXPECTED

A complete, multi-page HTML/CSS website that a developer can deploy.
Mobile-first, fast-loading, with all weaknesses fixed and all strengths preserved.
Design must feel premium — befitting East Africa's most recognised private hospital brand.
