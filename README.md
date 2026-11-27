[deciopt_advisory_project_readme.md](https://github.com/user-attachments/files/35506930/deciopt_advisory_project_readme.md)
# DeciOpt Advisory — Official Website

**Clarity before commitment.**  
Official bilingual (`EN` / `ΕΛ`) multi-page website for **DeciOpt Advisory**, specializing in multi-criteria decision analysis, customer and employee satisfaction modeling, and operational efficiency consulting.

---

## Principal & Contact Information

- **Founder & Principal Consultant:** Stratos Kartsonakis, MSc *(Decision & Analytics Consultant)*
- **Brand:** DeciOpt Advisory
- **Location:** Chania, Crete, Greece
- **Phone:** `(+30) 697 665 7490`
- **Email:** `decioptadvisory@gmail.com`

---

## Overview & Architecture

The website is built as a self-contained, zero-build static web application (`index.html`) designed for fast loading, responsive presentation across desktop and mobile devices, and effortless deployment on any static hosting provider.

### Key Features

1. **Multi-Page Navigation (Hash Routing):**
   - `#home` — Overview, value proposition (*Clarity before commitment*), and core practice pillars.
   - `#services` — Detailed breakdown (*Problem → Analytical Approach → Deliverables*) for:
     - *Customer & Employee Satisfaction Analytics*
     - *Smart Decision Systems & Dashboards*
     - *Operational Efficiency & Process Optimization*
   - `#methodology` — 3-step engagement framework and selected work highlights.
   - `#about` — Executive profile, academic/applied background, and core competencies.
   - `#contact` — Direct contact card, one-click email copy, and interactive consultation request form.

2. **Bilingual Support (`EN | ΕΛ`):**
   - Instant client-side language toggle between **English** and **Greek** via `data-i18n` attributes, preserving the active page view, form selections, and language preference in `localStorage`.

3. **Visual Identity:**
   - **Primary Petrol:** `#385E61` / `#284649` / `#1D3537`
   - **Accent Amber:** `#E5A253` / `#D48E3D`
   - **Typography:** *Plus Jakarta Sans* & *Inter* (full Latin & Greek glyph support)

---

## Project Structure

```text
.
├── index.html      # Complete multi-page bilingual website (HTML, Tailwind CSS, JS router & i18n)
└── README.md       # Project documentation, brand identity, and maintainer details
```

---

## Local Preview & Deployment

### Running Locally
No build tools or package installations are required:
1. Download or clone the repository.
2. Open `index.html` directly in any modern web browser, or serve it locally using:
   ```bash
   npx serve .
   ```

### Hosting & Deployment
Upload `index.html` as the root file to any static hosting platform:
- **GitHub Pages**
- **Netlify** / **Vercel**
- **Cloudflare Pages**
- Standard cPanel / Apache / Nginx web hosting

---

## Updating Content & Contact Details

- **Text & Translations (`EN` / `ΕΛ`):** All bilingual strings are centralized inside the `translations` object in the `<script>` section of `index.html`.
- **Contact Information:** Phone number (`+30 697 665 7490`) and email (`decioptadvisory@gmail.com`) are configured in the `#page-contact` section and the form's `mailto:` handler inside `index.html`.

---

## License & Ownership

&copy; 2026 **DeciOpt Advisory** — Stratos Kartsonakis, MSc. All rights reserved.
