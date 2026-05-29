# Huejar - Brand Design System
**Version 1.0 · May 2025**

> Brand guidelines, simplified.

---

## Contents

1. [Brand identity and logo](#1-brand-identity--logo)
2. [Voice and tone](#2-voice--tone)
3. [Typography](#3-typography)
4. [Colour philosophy](#4-colour-philosophy)
5. [Colour palette](#5-colour-palette)
6. [Ink tint ramp](#6-ink-tint-ramp)
7. [Approved gradients](#7-approved-gradients)
8. [Office theme](#8-office-theme)
9. [Three design systems](#9-three-design-systems)
10. [Format rules](#10-format-rules)
11. [Dos and don'ts](#11-dos--donts)
12. [Quick reference](#12-quick-reference)

---

## 1. Brand identity and logo

### Product positioning
Huejar is the fastest, easiest, most affordable way for clients to share their brand identity - colours, fonts, logos, and usage rules - with their teams, partners, and vendors.

### The mark
The Huejar mark is a jar containing five vertically stacked colour bars (Magenta, Ember, Amber, Sky, Iris). It is a direct visual expression of the product: structured colour identity, contained and ready to share. The wordmark uses a custom letterform; the j carries a dot element referencing the jar handle.

### Logo variants

| Variant | File | Use |
|---|---|---|
| Full lockup · on light | `Huejar-Full-OnLight.svg` | Default - use wherever space allows |
| Full lockup · on dark | `Huejar-Full-OnDark.svg` | On Ink backgrounds and photography |
| Wordmark only · on light | `Huejar-Wordmark-OnLight.svg` | When the icon mark appears separately nearby |
| Wordmark only · on dark | `Huejar-Wordmark-OnDark.svg` | On Ink backgrounds |
| Icon mark · on light | `Huejar-Icon-OnLight.svg` | Favicons, app icons, avatars, sub-120px contexts |
| Icon mark · on dark | `Huejar-Icon-OnDark.svg` | Dark context icons |
| Icon mark · mono black | `Huejar-Icon-Mono-Black.svg` | Single-colour print, embossing |
| Icon mark · mono white | `Huejar-Icon-Mono-White.svg` | Reversed single-colour, photography overlays |

### Minimum sizes
- Full lockup: 200px wide minimum
- Icon mark: 32px wide minimum
- Wordmark: 120px wide minimum

### Clearspace
Maintain clear space equal to at least **1× the height of the jar mark** on all four sides of the logo in any usage.

### Logo rules
**Do:**
- Always use the supplied SVG files
- Use the full lockup when width permits (≥ 200px)
- Use the icon mark when width is below 200px
- Apply on White (#FFFFFF), Mist (#F4F5F7), or Ink (#0F172A) backgrounds only
- Use the mono white variant on photographic or gradient backgrounds

**Don't:**
- Recreate, redraw, or retype the wordmark or letterforms
- Change the colour of the bar stack within the jar mark
- Rotate, skew, stretch, or distort any part of the mark
- Apply drop shadows, glows, or gradient overlays
- Place on busy or coloured backgrounds without the approved mono variant
- Use below the minimum widths above

---

## 2. Voice and tone

Huejar speaks like a smart colleague - confident, clear, and human. Never like a press release. Never like a chatbot.

### Core principles

**Clear.** Say what you mean. Lead with the most important idea. If you have to explain what a word means, don't use it.

**Confident.** Don't hedge. State things plainly. Trust that the reader is intelligent.

**Human.** Write for a person, not an audience. Use contractions. Avoid passive voice.

**Direct.** Every sentence should either inform or advance. If it does neither, cut it.

### Voice in practice

| Write this | Not this |
|---|---|
| "Add your logo. We'll do the rest." | "Upload your visual identity assets to our platform." |
| "Your brand, always on." | "We help ensure brand guidelines can potentially be accessed more easily." |
| "Something went wrong. Let's try that again." | "An error has been encountered. Please retry your submission." |
| "Two minutes to set up. A lifetime to share." | "Onboarding is quick and the platform is designed for long-term utility." |

---

## 3. Typography

### Typeface

**Poppins** - used across all weights for display, headings, body, and labels.
Available free via Google Fonts.

### Type styles

| Style | Weight | Use |
|---|---|---|
| Heading | Bold 700 | Page titles, section headers, hero text |
| Subheading | SemiBold 600 | Card titles, subsections, supporting headers |
| Body | Regular 400 | All running text and descriptions |
| Label | Medium 500 - uppercase, tracked | Tags, captions, metadata, eyebrows |


## 4. Colour philosophy

The 60-30-10 rule governs every Huejar layout:

| Proportion | Colours | Role |
|---|---|---|
| **60%** | Ink + White | Foundation: text, backgrounds, structural chrome |
| **30%** | Ink tints | Depth: mists, borders, dividers, hover states |
| **10%** | Accent colours | Emphasis: CTAs, data vis, highlights, the jar mark |

**The jar mark is the only place all 8 accent colours appear simultaneously.** In all other contexts, choose one accent and use it consistently within a piece or context.

---

## 5. Colour palette

### Anchors

| Name | Hex | RGB | CMYK | OKLCH | Role |
|---|---|---|---|---|---|
| Ink | `#0F172A` | 15, 23, 42 | 64 45 0 84 | 12% −0.01 264 | Primary text, dark backgrounds |
| White | `#FFFFFF` | 255, 255, 255 | 0 0 0 0 | 100% 0 0 | Primary background, reversed text |

### Off-white mist

`#F4F5F7` - The unified secondary mist colour. Used for slide backgrounds (Office Light2 slot), card fills, and page secondary areas. Derived from Ink at ~95% toward white, so it carries the same cool undertone as the rest of the grey ramp. Replaces both the old Mist (#F8F9FB) and Light2 (#F1F3F7) values.

### Accent palette

| Name | Hex | RGB | CMYK | OKLCH | Accent slot |
|---|---|---|---|---|---|
| Magenta | `#E93D82` | 233, 61, 130 | 0 74 44 9 | 58% 0.21 354 | Primary accent - CTAs, highlights |
| Ember | `#F76B15` | 247, 107, 21 | 0 57 91 3 | 65% 0.20 42 | Data series 1, warm highlights |
| Amber | `#F5A524` | 245, 165, 36 | 0 33 85 4 | 74% 0.17 72 | Data series 2, warning states |
| Fern | `#15A36B` | 21, 163, 107 | 87 0 34 36 | 62% 0.14 162 | Success states, data series 3 |
| Sky | `#0EA5E9` | 14, 165, 233 | 94 29 0 9 | 67% 0.16 221 | Links, info states, data series 4 |
| Iris | `#8B5CF6` | 139, 92, 246 | 43 63 0 4 | 58% 0.21 292 | Creative accents, data series 5 |
| Navy | `#1E3A8A` | 30, 58, 138 | 78 58 0 46 | 32% 0.10 267 | Secondary dark, document headings |
| Plum | `#9D174D` | 157, 23, 77 | 0 85 51 38 | 38% 0.17 354 | Reserved - use sparingly |

---

## 6. Ink tint ramp

All neutral grey values are derived from Ink as opacity steps on a white ground. This keeps the palette warm-dark and coherent - greys never go muddy.

| Token | Hex | Opacity basis | Role |
|---|---|---|---|
| `ink` | `#0F172A` | 100% | Primary text, icon fill |
| `ink-90` | `#1a2540` | ~90% | Deep mists |
| `ink-80` | `#253352` | ~80% | Dark card backgrounds |
| `ink-70` | `#334166` | ~70% | Muted dark text |
| `ink-60` | `#4a5a80` | ~60% | Secondary text, descriptions |
| `ink-40` | `#7a8faa` | ~40% | Placeholder, captions, disabled |
| `ink-20` | `#b0bfcc` | ~20% | Decorative dividers, subtle icons |
| `ink-10` | `#d8e0e8` | ~10% | Borders, input outlines |
| `ink-05` | `#edf0f4` | ~5% | Tag fills, hover backgrounds |
| `mist` | `#F4F5F7` | - | Page background, card fill |

---

## 7. Approved gradients

Three brand gradients are approved. Use **one per asset maximum**. Never apply to body text.

### Midnight Arc
```
linear-gradient(135deg, #0F172A 0%, #1E3A8A 60%, #8B5CF6 100%)
```
**Use:** Dark hero sections, presentation title slides, email header bands.

### Spectrum Warm
```
linear-gradient(135deg, #E93D82 0%, #F76B15 50%, #F5A524 100%)
```
**Use:** Social covers, campaign accent graphics, the jar mark as a standalone decorative element.

### Spectrum Cool
```
linear-gradient(135deg, #0EA5E9 0%, #8B5CF6 50%, #E93D82 100%)
```
**Use:** Social covers, feature highlight graphics, presentation divider slides.

---

## 8. Office theme

Apply `Huejar-Office-Theme.xml` to all PowerPoint and Word files. **Never override theme colour slots with custom hex values on individual elements.** The theme is the single source of truth.

| Slot | Brand name | Hex | Usage |
|---|---|---|---|
| Dark 1 | Ink | `#0F172A` | Primary text, dark backgrounds |
| Light 1 | White | `#FFFFFF` | Primary background, reversed text |
| Dark 2 | Navy | `#1E3A8A` | Secondary dark mists, callouts |
| Light 2 | Mist | `#F4F5F7` | Slide backgrounds, section fills (unified with mist colour) |
| Accent 1 | Magenta | `#E93D82` | Primary accent, CTAs |
| Accent 2 | Amber | `#F5A524` | Data series 1, warm accents |
| Accent 3 | Fern | `#15A36B` | Success states, data series 2 |
| Accent 4 | Sky | `#0EA5E9` | Links, info states, data series 3 |
| Accent 5 | Iris | `#8B5CF6` | Data series 4, creative accents |
| Accent 6 | Plum | `#9D174D` | Data series 5, deep accents |
| Hyperlink | Sky | `#0EA5E9` | All hyperlinks |
| Followed link | Iris | `#8B5CF6` | Visited hyperlinks |

---

## 9. Three design systems

Huejar operates across three distinct design contexts. Each has separate rules, but all draw from the same brand foundation.

---

### System 1 - Brand and marketing
**Contexts:** Website, campaign assets, social, email, presentations, sales collateral.

The full Huejar brand expression. Use Poppins boldly for display typography. Use the complete palette with the 60-30-10 rule. Dark hero sections are the default opening treatment.

**Key rules:**
- Typography: Poppins (all display/headings) + Poppins (all body/UI)
- Default mist treatment: Ink background with White text for hero; White background with Ink text for content
- Primary CTA colour: Magenta
- Imagery: high-contrast product screenshots only - no illustration, no stock photography
- Gradients: hero and social use only, one per asset
- Voice: confident, clear, human - see Section 2

---

### System 2 - Admin UI
**Contexts:** Internal Huejar staff tools; client operational/admin staff interfaces.

Monochrome-first with a single swappable accent colour. Modelled on clean, functional admin UI (reference: untitledui.com). The accent colour is the **only element that varies per client deployment** - everything else stays in the Ink/White/tint palette.

**Key rules:**
- Typography: Poppins for page titles and section headings; Poppins for all body, labels, and UI elements
- Mist: White backgrounds, Mist (#F4F5F7) for secondary areas
- Borders: ink-10 (#d8e0e8)
- Default accent: Magenta (#E93D82) - replaced by each client's primary brand colour
- Accent colour applies to: primary buttons, active states, focus rings, selection highlights
- All other elements - nav, cards, forms, tables, icons - use Ink tints only
- Semantic colours: Error = Magenta · Success = Fern · Warning = Amber · Info = Sky
- Min touch target: 44×44px mobile, 32×32px desktop
- No Huejar brand accent colours used as decorative elements in admin UI

**Type scale in UI:**

| Element | Font | Size | Weight | Colour |
|---|---|---|---|---|
| Page title | Poppins | 20–24px | 700 | Ink |
| Section heading | Poppins | 16px | 600 | Ink |
| Body / default | Poppins | 14px | 400 | Ink |
| Secondary text | Poppins | 14px | 400 | ink-60 |
| Label (uppercase) | Poppins | 11px | 500 | ink-40 |
| Caption | Poppins | 12px | 400 | ink-40 |

---

### System 3 - Client output
**Contexts:** End-user-facing brand portals; the pages a client's visitors, partners, and staff see.

A deliberately neutral structural shell. Huejar interface chrome is reduced to near-invisible greys so the client's brand - their colours, their fonts, their logo - takes full visual ownership of the page. **Huejar is invisible here by design.**

**Key rules:**
- All interface chrome uses only ink tints 05–20: `#edf0f4`, `#d8e0e8`, `#b0bfcc`
- No Huejar brand accent colours (Magenta, Ember, Amber, Fern, Sky, Iris) appear anywhere in this UI
- Navigation, cards, borders, backgrounds: neutral grey only
- Content areas (hero blocks, colour swatches, typography specimens): driven entirely by client brand data
- The client's primary colour populates any accent or highlight elements
- The client's fonts load and override all type rendering within content panels
- Font stack fallback (while client fonts load): system-ui, -apple-system, sans-serif

---

## 10. Format rules

### Web / marketing site
- Poppins for all display headings; Poppins for all body text
- Base font size 16px, minimum line-height 1.6
- Default page opener: Ink background, White text hero section
- Max content width 1200px; padding 48px desktop / 24px mobile
- One gradient per page, hero use only
- Product screenshots only - no illustration, no stock photography
- Semantic link colour: Sky (#0EA5E9)

### PowerPoint
- Apply `Huejar-Office-Theme.xml` - never custom hex values on individual elements
- Title slides: Ink background, Poppins headline in White
- Content slides: Mist (#F4F5F7) background
- Choose one accent per deck - don't mix Magenta and Ember in the same presentation
- Data charts: use Accent 1–5 in sequence
- Huejar wordmark in slide footer, Ink-40 or White depending on background

### Word / documents
- Apply `Huejar.dotx` template
- Body text: Poppins 11pt, Ink, line-height 1.5
- H1: Poppins 22pt · H2: Poppins 16pt · H3: Poppins 13pt
- Heading colour: Navy only
- No fill on body paragraphs
- Huejar wordmark in page header, right-aligned

### Email
- Max width 600px, white background only
- Web-safe fallback stack: Georgia > Times for display; -apple-system > Helvetica for body
- CTA buttons: Magenta fill, White text, 6px border-radius, 48px tall minimum
- Footer: Huejar icon mark 32px, ink-40 text
- No background images - too unreliable across clients
- Email signature: Name · Role · huejar.com - no gradients, no images

### Social
- Formats: 1080×1080 (square) and 1080×1920 (story/reel)
- Spectrum gradients permitted - one per asset
- Huejar icon mark in corner at ≥ 64px, 80% opacity
- Poppins ExtraBold for any headline text
- Max two accent colours per asset - not the full palette
- Max 12 words of text per image

### Product UI (Admin)
- System 2 rules apply in full - see Section 9
- Error: Magenta · Success: Fern · Warning: Amber · Info: Sky
- Minimum touch target: 44×44px mobile, 32×32px desktop

---

## 11. Dos and don'ts

### Do
- Use Ink as the default text colour - never ad-hoc grey values
- Lead with clarity in all communications - simplification is the product promise
- Let Poppins carry visual weight at display sizes; it needs no decoration
- Apply the Office theme XML as the single source of truth in all Office documents
- Choose one accent colour per piece and commit to it
- Use high-contrast product screenshots as the primary imagery type
- Maintain 1× mark height clearspace around the logo at all times
- Apply the Ink tint ramp consistently: ink-60 secondary text, ink-40 captions, ink-10 borders

### Don't
- Use the full 8-colour palette simultaneously - the jar mark is the only exception
- Apply gradients to text - readable type always; gradients are for mists and graphics only
- Use Huejar accent colours in the client output UI - that visual space belongs to the client
- Set Poppins below 11px (legibility breaks down)
- Use illustration - Huejar's visual language is product-screenshot-led
- Place the logo on coloured or photographic backgrounds without the approved mono white variant
- Mix multiple gradients on a single asset - one maximum per piece
- Use off-brand neutral values - all greys must come from the Ink tint ramp

---

## 12. Quick reference

| Element | Value | Notes |
|---|---|---|
| Primary colour | `#0F172A` Ink | Default text, dark backgrounds, structural chrome |
| Primary accent | `#E93D82` Magenta | CTAs, highlights, primary interactive states |
| Background | `#FFFFFF` White | Primary canvas |
| Secondary mist | `#F4F5F7` | Cards, secondary page areas |
| Display typeface | Poppins ExtraBold 800 | Google Fonts - free |
| Body typeface | Poppins 300 / 400 / 500 | Google Fonts - free |
| Logo minimum (full) | 200px wide | Below this, use icon mark |
| Logo minimum (icon) | 32px wide | Favicons, app icons |
| Clearspace | 1× mark height all sides | Non-negotiable |
| Gradient - hero/dark | Midnight Arc | `#0F172A → #1E3A8A → #8B5CF6` |
| Gradient - warm | Spectrum Warm | `#E93D82 → #F76B15 → #F5A524` |
| Gradient - cool | Spectrum Cool | `#0EA5E9 → #8B5CF6 → #E93D82` |
| Office theme | `Huejar-Office-Theme.xml` | Single source of truth for all Office files |
| Photoshop swatches | `Huejar.aco` | Edit → Presets → Preset Manager |
| Adobe swatches | `Huejar.ase` | Illustrator, InDesign, Photoshop |
| Admin UI accent | One colour per client | Default Magenta; swapped per client |
| Client output chrome | Ink-05 to ink-20 only | No Huejar accents in client portal UI |
| Social formats | 1080×1080 · 1080×1920 | One gradient, max 12 words |
| Email max width | 600px | White background only |
| Error colour | `#E93D82` Magenta | Semantic - all products |
| Success colour | `#15A36B` Fern | Semantic - all products |
| Warning colour | `#F5A524` Amber | Semantic - all products |
| Info colour | `#0EA5E9` Sky | Semantic - all products |

---

*Huejar Brand Design System · v1.0 · For internal and partner use only*  
*Questions: escalate to brand owner before making exceptions.*
