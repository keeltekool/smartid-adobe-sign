# Smart-ID + Adobe Sign Landing Page — Design System

**Project location:** `G:\My Drive\SK_RE\Adobe_Sign\Landing_Page\`
**Reference site:** https://www.smart-id.com/smart-id-plus/
**Brandbook:** `assets/Smart-ID_Brandbook_update.pdf` (6 pages)
**Approach:** Clone Smart-ID website style (like Allekirjoitus project at `G:\My Drive\SK_RE\Allekirjoitus_DesignSystem\`)

---

## Brand Colors (from Brandbook PDF + Elementor Kit CSS)

### Elementor Kit CSS Variables (AUTHORITATIVE — from post-97499.css)
```css
--e-global-color-primary: #00B5AC;    /* Teal — primary brand */
--e-global-color-secondary: #DDF0F0;  /* Light teal bg */
--e-global-color-text: #222222;        /* Body text */
--e-global-color-accent: #103A61;      /* Navy — headings, buttons */
```

### Brandbook Official Colors
| Color | Hex | Pantone | RGB | Usage |
|-------|-----|---------|-----|-------|
| **Primary Teal** | `#00B5AC` | 326 C | 0, 181, 173 | Brand primary, hover states, icons |
| **Secondary Navy** | `#103A61` | 534 C | 16, 58, 98 | Headings, buttons, dark sections |
| **Light Teal BG** | `#DDF0F0` | — | — | Secondary backgrounds |
| **Mint BG** | `#F0FAFA` | — | — | Section backgrounds (from page CSS) |
| **Light Gray BG** | `#f4f4f4` | — | — | Alternate section backgrounds |
| **Body Text** | `#222222` | — | — | Primary text color |
| **White** | `#FFFFFF` | — | — | White sections, text on dark |

### Adobe Sign Co-branding
| Color | Hex | Usage |
|-------|-----|-------|
| **Adobe Red** | `#EC1C24` | Adobe logo, partnership badge accent |

### Vector-extracted colors from brandbook pages
- Logo teal (rendering): `#05B7AD` (close to #00B5AC)
- Navy (rendering): `#183860` (close to #103A61)
- Green accent: `#69BD45` / `#72BF45` (secondary brand green)
- Pattern teal variations: `#049995`, `#069E99`, `#0DB2AA`, `#0FAFAA`

---

## Typography

### Brandbook Specification
- **Primary:** Gilroy ExtraBold + Light
- **Fallback:** Arial Black + Regular

### LIVE Website Implementation (from Elementor kit)
```css
/* Primary (headings, UI) */
--e-global-typography-primary-font-family: "Roboto";
--e-global-typography-primary-font-weight: 600;

/* Secondary (special headings) */
--e-global-typography-secondary-font-family: "Roboto Slab";
--e-global-typography-secondary-font-weight: 400;

/* Text (body) */
--e-global-typography-text-font-family: "Roboto";
--e-global-typography-text-font-weight: 400;

/* Accent (navigation, labels) */
--e-global-typography-accent-font-family: "Roboto";
--e-global-typography-accent-font-weight: 500;
```

### Google Fonts Loading
```html
<link href="https://fonts.googleapis.com/css?family=Roboto:100,200,300,400,500,600,700,800,900&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css?family=Roboto+Slab:100,200,300,400,500,600,700,800,900&display=swap" rel="stylesheet">
```

### Type Scale (from page CSS)
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| H1 (hero) | 7.4rem (~118px) | 700 | Huge hero headline |
| H2 (section) | 5.2rem (~83px) | 800 | Section titles |
| H3 (sub) | 4rem (~64px) | 700 | Subsection |
| H4/featured | 3rem (~48px) | 700 | Feature titles |
| Body large | 2rem (~32px) | — | Intro paragraphs |
| Body | 22px | 400 | Description text |
| Body small | 18px | 400 | Detail text |
| Button | 16px | 700 | CTA buttons |
| Nav | 16px | 500 | Navigation links |

---

## Layout

### Container
```css
max-width: 1140px;  /* from Elementor kit */
```

### Responsive Breakpoints
```css
@media (max-width: 1024px) { /* Tablet */ }
@media (max-width: 767px)  { /* Mobile */ }
```

### Widget Spacing
```css
--widgets-spacing: 20px 20px;
```

---

## Components

### Buttons (from Elementor kit)
```css
/* Primary button (navy) */
.button-primary {
  background-color: #103A61;  /* var(--e-global-color-accent) */
  color: #fff;
  font-size: 16px;
  font-weight: 700;
  line-height: 28px;
  border-radius: 100px;  /* Pill shape */
  padding: 12px 28px;
}

/* Primary button hover → teal */
.button-primary:hover {
  background-color: #00B5AC;  /* var(--e-global-color-primary) */
}
```

### Border Radius Values Used
| Value | Usage |
|-------|-------|
| `100px` / `300px` | Pill buttons |
| `30px` | Large rounded cards/sections |
| `12px` | Medium cards |
| `10px` | Small cards, mixed corners |
| `0px` | Sharp edges where needed |

### Section Backgrounds
| Pattern | Color | CSS |
|---------|-------|-----|
| White | `#FFFFFF` | Standard sections |
| Mint | `#F0FAFA` | Alternate sections |
| Light gray | `#f4f4f4` | Alternate sections |
| Light teal | `#DDF0F0` | Feature highlights |
| Navy | `#103A61` | Dark CTA sections |
| Transparent | `#02010100` | Overlay sections |

### Heading Colors
- All headings: `#103A61` (navy)
- On dark backgrounds: `#FFFFFF`

---

## Logo Assets

### SVG Files (in `assets/svg/`)
| File | Description |
|------|-------------|
| `logo.svg` | White Smart-ID logo (icon + wordmark) — 240x186 |
| `logo-teal.svg` | Teal version (created from white, fill: #00B5AC) |
| `logo-navy.svg` | Navy version (created from white, fill: #103A61) |

### Logo Variants (from brandbook page 4)
1. **Teal on white** — primary usage for light backgrounds
2. **White on black** — reversed for dark backgrounds
3. **Black on white** — monochrome option
4. **White on teal** — for teal background sections
5. **Teal on navy** — for navy background sections

### Logo Safe Area
- Minimum clear space: A × 1.5 on all sides (where A = height of the "A" letter)

### Logo PNGs (in `assets/images/`)
| File | Resolution |
|------|------------|
| `smart-id-logo-teal.png` | 1520×1120 — teal on white |
| `smart-id-logo-white-on-navy.png` | 2560×1600 — white on navy |
| `smart-id-logo-white-on-teal.png` | 2560×1600 — white on teal |

---

## SVG Icons Downloaded (in `assets/svg/`)

### Feature Icons (from Smart-ID+ page)
| File | Description |
|------|-------------|
| `device-binding.svg` | Device icon (848 bytes) |
| `qr.svg` | QR code icon (2,681 bytes) |
| `login.svg` | Login/same-device icon (3,293 bytes) |
| `cryptography-01.svg` | Lock/crypto icon (5,330 bytes) |

### Comparison Feature Icons
| File | Description |
|------|-------------|
| `feature-a.svg` | Auth/signing flows |
| `feature-b.svg` | User experience |
| `feature-c.svg` | Security level |
| `feature-d-1.svg` | Cryptography |
| `feature-e.svg` | Fraud prevention |
| `feature-f.svg` | Compliance |
| `feature-g.svg` | Documentation |

### Client/Partner Logos
| File | Size |
|------|------|
| `ria_1.svg` | 55KB — RIA logo |
| `rimi-2.svg` | 3KB — Rimi logo |
| `elenger_logo.svg` | 2KB — Elenger |
| `seesam-insurance-logo.svg` | 7KB — Seesam |

### Utility SVGs
| File | Description |
|------|-------------|
| `group-6.svg` | FAQ/support menu icon |
| `menu-business.svg` | Business menu illustration (14KB) |
| `online-support.svg` | Support menu icon |
| `en.svg` | English flag icon |

---

## Smart-ID+ Page Structure (from cloud scrape accessibility tree)

### Sections in order:
1. **Announcement bar** — "Smart-ID is now available in Belgium!" + "Take me there" link
2. **Header/Nav** — Logo (inline SVG, white fill), mega menu: My Smart-ID | For business | Help | About + Language selector (EN/ET/RU/LV/LT)
3. **Hero** — H1: "Smart-ID+", H2: "Built to prevent fraudulent transactions...", bullet list of features, phone mockup image
4. **What is Smart-ID+** — H2: "The next evolution of secure digital identity", long description paragraph, "Upgrade Now" CTA button
5. **Client logos** — H2: "E-service providers using Smart-ID+", logo row: RIA, Rimi, Elenger, Seesam
6. **Features** — H2: "Smart-ID+ features", subtitle, 4 feature cards with SVG icons + H3 + description
7. **How it works** — H2: "How Smart-ID+ authentication works", tabbed interface (QR code / Same device), each with 4-step walkthrough + screenshots
8. **Comparison table** — H2: "Compare Smart-ID and Smart-ID+ side by side", 7 feature rows with SVG icons
9. **Upgrade section** — H2: "Upgrade to Smart-ID+ with ease...", two cards: "Already using Smart-ID?" + "New to Smart-ID?"
10. **Demo CTA** — H2: "Easy Setup – Try for Free", description + "Try the Demo" button
11. **Pricing** — H2: "How Much Does It Cost?", description + "Contact us for details" button
12. **Contact** — H2: "Here to Help You Upgrade", Jana Arsenjeva photo + title + email
13. **FAQ** — H2: "Need more information?", link to FAQ, feature image
14. **Footer** — Download links (Play/App Store/Huawei), legal docs, language selector, nav sections

---

## Key Pattern: Smart-ID Page Uses WordPress + Elementor

- WordPress theme: `smartid`
- Theme CSS: `assets/main.min.css` (319KB)
- Page built with Elementor
- Elementor kit: `post-97499.css` (global kit)
- Page-specific: `post-97510.css` (94KB)

---

## Content Plan (from approved plan + Confluence materials)

### 9 Sections for Adobe Sign Landing Page:
1. **Hero** — "Qualified e-signatures in Adobe Sign with Smart-ID"
2. **The Problem** — AES ≠ QES, no Baltic eID in Adobe Sign, PAdES is legal
3. **How It Works** — 5-step visual flow
4. **Key Benefits** — 6 cards: QES, 3.3M users, no integration, inside Adobe Sign, €0.02, same-day
5. **Use Cases** — HR/Workday, Insurance, Contracts/Salesforce, Energy/Utilities
6. **Integration Ecosystem** — Salesforce, Workday, M365, SAP, ServiceNow (400+ platforms)
7. **Get Started** — 3 steps + pricing box (€0.10 standard / €0.02 volume)
8. **Competitive Edge** — SK vs other CSC providers comparison
9. **Contact/CTA** — info@sk.ee, demo request

### Content Sources:
- `G:\My Drive\SK_RE\Adobe_Sign\Define_as_BS\Adobe_Sign_Service_Description_Confluence_v2.html`
- `G:\My Drive\SK_RE\Adobe_Sign\Define_as_BS\Adobe_Sign_Technical_Overview_Confluence.html`
- 3 Confluence PDFs in `G:\My Drive\SK_RE\Adobe_Sign\Confluence_created_materials_\`
- Key data: 21 configured accounts, ~€3,700 revenue, Circle K/If Insurance/Elenger/Tallink customers
- Target: "Microsoft Houses" — companies using M365/Salesforce/Workday that likely have Adobe Sign

---

## File Structure

```
G:\My Drive\SK_RE\Adobe_Sign\Landing_Page\
├── index.html                    # Main landing page (TO BE REBUILT)
├── DESIGN_SYSTEM.md              # THIS FILE
├── assets/
│   ├── Smart-ID_Brandbook_update.pdf    # Brand guidelines
│   ├── smartid_page_source.html         # Saved page HTML source
│   ├── main.min.css                     # Theme CSS (319KB)
│   ├── post-97499.css                   # Elementor kit CSS (CRITICAL - has all vars)
│   ├── post-97510.css                   # Page-specific Elementor CSS (94KB)
│   ├── css/
│   │   └── styles.css                   # (empty, not needed — using Tailwind)
│   ├── fonts/                           # (empty — using Google Fonts Roboto)
│   ├── images/
│   │   ├── smart-id-logo-teal.png       # 1520×1120
│   │   ├── smart-id-logo-white-on-navy.png  # 2560×1600
│   │   ├── smart-id-logo-white-on-teal.png  # 2560×1600
│   │   ├── smart-id-logo-variants.svg   # All logo variants from brandbook
│   │   ├── brandbook_page1_logo.svg     # Brandbook p1 full SVG
│   │   ├── brandbook_page4_full.svg     # Brandbook p4 full SVG (logo variants)
│   │   ├── brandbook_page6_elements.svg # Brandbook p6 full SVG (patterns, elements)
│   │   ├── brandbook_pages/             # PNG exports of all 6 brandbook pages
│   │   └── extracted/                   # Raster images from brandbook
│   └── svg/
│       ├── logo.svg                     # White Smart-ID logo (240×186)
│       ├── logo-teal.svg                # Teal version
│       ├── logo-navy.svg                # Navy version
│       ├── device-binding.svg           # Feature icon
│       ├── qr.svg                       # Feature icon
│       ├── login.svg                    # Feature icon
│       ├── cryptography-01.svg          # Feature icon
│       ├── feature-a.svg through feature-g.svg  # Comparison icons
│       ├── ria_1.svg                    # Client logo
│       ├── rimi-2.svg                   # Client logo
│       ├── elenger_logo.svg             # Client logo
│       ├── seesam-insurance-logo.svg    # Client logo
│       ├── group-6.svg                  # Menu/FAQ icon
│       ├── menu-business.svg            # Business menu illustration
│       ├── online-support.svg           # Support icon
│       └── en.svg                       # English flag
```

---

## Implementation Rules

1. **Use Tailwind CSS** (per CLAUDE.md global instruction) via CDN
2. **Custom CSS variables** for brand colors matching Elementor kit
3. **Google Fonts: Roboto + Roboto Slab** (matches live site, NOT Gilroy)
4. **Pill buttons** — border-radius: 100px, navy bg, teal hover
5. **Section alternation** — white → mint (#F0FAFA) → white → light teal (#DDF0F0)
6. **Container max-width: 1140px** (matches live site)
7. **Heading color: #103A61** (navy) consistently
8. **Body text: #222222**
9. **All files on G: drive** (NEVER C:\Users\)
10. **English only**
11. **Contact: info@sk.ee** (generic SK sales)
12. **Adobe co-branding:** subtle — "Official Adobe Sign Cloud Signature Provider" badge, Adobe red accent sparingly

---

## NEXT STEPS (in order)

1. ~~Investigate Allekirjoitus pre-work~~ DONE
2. ~~Scan Smart-ID Plus page~~ DONE
3. ~~Extract logos~~ DONE
4. ~~Download SVG icons~~ DONE
5. ~~Font decision~~ DONE (Roboto + Roboto Slab via Google Fonts)
6. **Write this design system doc** ← DONE
7. **REBUILD index.html** — from scratch using this design system, pixel-accurate to Smart-ID style
   - Use real Smart-ID logo SVGs
   - Use downloaded feature SVG icons
   - Match the exact Elementor kit colors and typography
   - Proper section backgrounds matching live site pattern
   - Pill buttons with navy→teal hover
   - Responsive design matching breakpoints

---

*Smart-ID + Adobe Sign Landing Page Design System v1.0 — March 2026*
*Built from brandbook analysis + live site scraping + Elementor CSS extraction*
