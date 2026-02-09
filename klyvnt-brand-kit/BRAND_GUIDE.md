# KLYVNT Advisors — Brand Kit & Design System

> Paste this into every new Lovable project as your FIRST prompt to ensure consistent branding across all KLYVNT landing pages and tools.

---

## Brand Identity

- **Company:** KLYVNT Advisors
- **Founder:** Jeremy Davila
- **Tagline:** Finance, Engineered for Velocity.
- **ICP:** MSP founders and service business owners ($1-5M revenue)
- **Tone:** Direct, technical, confident. No fluff. Speak like a CFO who's been in the trenches, not a marketer.

---

## Design System: "Architectural Neon"

### Color Palette (HSL values for CSS variables)

```
--background: 0 0% 4%          /* Near-black */
--foreground: 0 0% 95%         /* Off-white */
--card: 0 0% 8%                /* Dark card bg */
--card-foreground: 0 0% 95%

--primary: 64 100% 50%         /* Neon yellow-green (#E6FF00) */
--primary-foreground: 0 0% 4%  /* Dark text on primary */

--secondary: 0 0% 15%          /* Dark grey */
--secondary-foreground: 0 0% 95%

--muted: 0 0% 35%
--muted-foreground: 0 0% 75%

--accent: 180 100% 50%         /* Neon cyan (#00FFFF) */
--accent-foreground: 0 0% 4%

--destructive: 0 84.2% 60.2%   /* Red for warnings/red flags */
--destructive-foreground: 0 0% 95%

--border: 0 0% 22%
--input: 0 0% 15%
--ring: 64 100% 50%
--radius: 0.25rem
```

### Neon Glow Effects
```css
--glow-primary: 0 0 20px hsl(64 100% 50% / 0.5), 0 0 40px hsl(64 100% 50% / 0.3);
--glow-accent: 0 0 20px hsl(180 100% 50% / 0.5), 0 0 40px hsl(180 100% 50% / 0.3);
--gradient-neon: linear-gradient(135deg, hsl(64 100% 50%), hsl(180 100% 50%));
```

### Typography
- **Headings:** `'Syne', 'Bahnschrift', 'Eurostile Extended', 'Arial Black', sans-serif`
  - Weight: 600, uppercase, letter-spacing: 0.05em
- **Body:** `'DM Sans', 'Segoe UI', 'Inter', system-ui, -apple-system, sans-serif`

### Utility Classes (always include in index.css)
```css
.neon-glow-primary { text-shadow: var(--glow-primary); }
.neon-glow-accent { text-shadow: var(--glow-accent); }
.neon-border-primary { border-color: hsl(var(--primary)); box-shadow: var(--glow-primary); }
.neon-border-accent { border-color: hsl(var(--accent)); box-shadow: var(--glow-accent); }
.gradient-neon { background: var(--gradient-neon); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
```

---

## Design Patterns

### Background Patterns
- Use a subtle grid pattern overlay on hero sections:
```tsx
<div className="absolute inset-0 opacity-10" style={{
  backgroundImage: `
    linear-gradient(hsl(var(--primary) / 0.3) 1px, transparent 1px),
    linear-gradient(90deg, hsl(var(--primary) / 0.3) 1px, transparent 1px)
  `,
  backgroundSize: '60px 60px'
}} />
```

### Card Style
- `bg-card border border-border rounded-lg` (or `rounded-sm` for sharper architectural feel)
- On hover: `hover:border-primary/30`
- Decorative corner accents on featured cards:
```tsx
<div className="absolute top-0 left-0 w-20 h-20 border-t-2 border-l-2 border-primary opacity-50" />
```

### CTA Buttons
- Primary: `bg-primary text-primary-foreground` with `boxShadow: '0 0 30px hsl(var(--primary) / 0.4)'`
- Secondary/outline: `border-2 border-primary text-primary hover:bg-primary hover:text-primary-foreground`
- Accent: `bg-accent text-accent-foreground hover:bg-accent/90`

### Section Spacing
- Sections: `py-12 sm:py-16` or `py-12 sm:py-20` for major sections
- Container: `container mx-auto px-4 sm:px-6 lg:px-8`
- Max widths: `max-w-3xl` for text-heavy, `max-w-6xl` for multi-column

### Heading Treatment
- Always use `style={{ fontFamily: "'Syne', sans-serif" }}` on headings
- Primary headings: `text-primary neon-glow-primary`
- Secondary headings: `text-foreground`
- Section headings: typically `text-3xl sm:text-4xl md:text-5xl font-bold`

---

## Shared Components

### KLYVNT Footer
Every page should include a footer with:
- KLYVNT ADVISORS wordmark in primary color with neon glow
- Tagline: "Finance, Engineered for Velocity."
- Links: Privacy Policy, Book a Call, LinkedIn (MSP Weekly newsletter)
- Copyright line
- Bottom accent gradient line

### KLYVNT Sticky Header
Show after scrolling 300px:
- Left: KLYVNT wordmark in primary
- Right: Page-specific CTA button with primary glow

### Founder Section
When featuring Jeremy:
- Circular headshot with `border-2 border-primary` and primary glow shadow
- Name: "Jeremy Davila"
- Title varies by context (Principal, Founder, etc.)
- Direct contact: j@klyvnt.com | (210) 410-1798

---

## Supabase Configuration
- Project ID: `zahedelqctgpurifgqao`
- All landing pages share the same Supabase project
- Lead tables: `leads` (AR/referral), `dd_leads` (due diligence)
- Edge function: `submit-lead` (handles email via Resend + DB insert)

## Calendly Links
- Architecture Call (general): `https://calendly.com/beaconcfoadvisors/klyvnt-architecture_call`
- DD Discovery Call: `https://calendly.com/beaconcfoadvisors/klyvnt-dd`
- Customize Calendly embed colors: `background_color=1e1e1e&text_color=ffffff&primary_color=e6ff00`

---

## Prompt Template for New Lovable Projects

When starting a new KLYVNT landing page in Lovable, use this prompt structure:

```
I'm building a landing page for KLYVNT Advisors. Use the following design system:

[Paste the Color Palette and Typography sections above]

Design requirements:
- Dark mode only (near-black background)
- Neon yellow-green (#E6FF00) as primary, cyan (#00FFFF) as accent
- Architectural/grid pattern backgrounds on hero sections
- Syne font for headings (uppercase, bold, letter-spaced)
- DM Sans for body text
- Neon glow effects on primary headings and CTA buttons
- Sharp corners (rounded-sm) or minimal rounding (rounded-lg max)
- Include the KLYVNT footer and sticky header patterns

The page purpose is: [DESCRIBE YOUR PAGE]

[Paste the relevant component code or content]
```
