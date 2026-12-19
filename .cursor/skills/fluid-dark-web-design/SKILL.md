---
name: fluid-dark-web-design
description: Guides clean, editorial portfolio and marketing UI with a dark-first palette inspired by Squarespace Adri Fluid (adri-fluid-demo.squarespace.com)—generous whitespace, serif display type, pill CTAs, rounded media, and restrained motion. Use when designing or implementing pages, sections, components, or styling in this portfolio project, or when the user mentions dark theme, fluid layout, or Adri-style web design.
disable-model-invocation: false
---

# Fluid dark web design (Adri-inspired)

Reference: [Adri Fluid demo](https://adri-fluid-demo.squarespace.com/). The original demo mixes warm neutrals and a navy stats band; **this project uses a dark-first translation** of the same editorial, minimal, portfolio rhythm—not a light-theme clone.

## When to apply

- New or updated **landing, portfolio, about, case study, contact** UI in this repo
- Choosing **colors, type, spacing, motion**, or **section structure**
- Reviewing UI for visual consistency

Pair with the workspace **Next.js + shadcn/ui** rule: implement with Tailwind and shadcn tokens; do not add a second UI kit.

## Design intent (non-negotiables)

1. **Editorial clarity** — One primary message per viewport; hierarchy does the work, not decoration.
2. **Soft dark, not OLED black** — Depth from layered surfaces and muted accents, not borders and shadows everywhere.
3. **Fluid calm** — Motion is slow, eased, and purposeful (scroll reveals, carousel, FAQ expand). No bounce, parallax overload, or busy gradients.
4. **Portfolio storytelling** — Hero → credibility (approach / stats) → work (case studies) → social proof → contact → FAQ → footer.

## Dark palette (map to shadcn CSS variables)

Use these as the default; tweak only with user approval.

| Role | Hex | shadcn / Tailwind mapping |
|------|-----|---------------------------|
| Page background | `#12141c` | `--background` |
| Elevated surface (cards, bands) | `#1a1d28` | `--card`, section `bg-card` |
| Muted section (hero wash) | `#2a2838` | custom `bg-muted-section` or `--muted` with low chroma |
| Primary text | `#eceae4` | `--foreground` |
| Secondary text | `#a8a6b0` | `--muted-foreground` |
| Ink accent (headings emphasis) | `#e8e6e0` | same as foreground; avoid pure white |
| Accent (CTA, highlights) | `#e8b5b1` | `--primary` (dusty rose; demo CTA family) |
| Accent on primary | `#1e2130` | `--primary-foreground` |
| Border / hairline | `#2e3140` | `--border` |
| Case-study card fills | `#6b6e4a`, `#3d4f5c`, `#4a3d52` | rotate per project; keep desaturated |

Original demo anchors (for mood only): ink `hsl(230 23% 15%)`, lavender wash `hsl(262 10% 78%)`, warm page `hsl(34 16% 91%)`.

## Typography

| Use | Style | Implementation |
|-----|--------|----------------|
| Display (H1–H2) | High-contrast **serif**, light weight, comfortable size | `font-serif`, `font-normal`, `tracking-normal`; prefer **Cormorant Garamond** or **Libre Baskerville** via `next/font` |
| Subheads (H3–H4) | Same serif family, smaller scale | Clear step between levels |
| Body, UI, labels | Clean **sans**, light–regular | **DM Sans** or **Inter**; `leading-relaxed`, `text-muted-foreground` for long copy |

Scale (mobile-first, clamp where helpful):

- Hero display: `text-4xl md:text-5xl lg:text-6xl`
- Section title: `text-3xl md:text-4xl`
- Body: `text-base md:text-lg`
- Eyebrow / meta: `text-sm uppercase tracking-wide text-muted-foreground`

## Layout and spacing

- **Max content width**: `max-w-6xl` or `max-w-7xl` centered; hero copy can be narrower (`max-w-2xl`).
- **Section padding**: `py-20 md:py-28 lg:py-32`; horizontal `px-6 md:px-8`.
- **Vertical rhythm**: `space-y-6` within blocks; `gap-12 md:gap-16` between major columns.
- **Alignment**: Mostly left-aligned copy; center only hero punch lines, stats, and single CTAs.
- **Navigation**: Minimal header — wordmark left, menu or few links right; sticky with subtle `backdrop-blur` and `bg-background/80`.

## Components and patterns

### Hero

- Large serif headline + one-line sans subhead.
- Portrait or key visual with **large radius** (`rounded-[2rem] md:rounded-[3rem]`) or full-width media block.
- Single primary pill CTA (`rounded-full`, generous horizontal padding).

### Approach / two-column copy

- Section title (serif) then stacked blocks: title (serif H4) + paragraph (sans, muted).

### Stats band (dark inset)

- Full-width `bg-[#161922]` or `bg-card` with **white serif numbers/titles** and sans subtitles.
- Optional line icons in simple circular frames; keep stroke thin (`stroke-1`).

### Case studies

- Section label centered (serif, large).
- Large cards: `rounded-3xl`, solid muted color fields, project name in serif on card; hover: slight scale `scale-[1.01]` and opacity, not heavy shadow.
- Link pattern: understated “View project” with arrow, not button chrome for every card.

### Testimonials

- Short quote in serif; attribution in sans, smaller, muted.

### Contact + FAQ

- FAQ: accordion (shadcn `Accordion`), one question open at a time; dividers only `border-border`.
- Form: minimal fields, labels visible, `rounded-lg` inputs on `bg-background`, primary submit as pill.

### Footer

- Wordmark, contact line, few links; plenty of top padding; no visual clutter.

## Motion

- Duration: `300–600ms`; easing: `ease-out` or `cubic-bezier(0.22, 1, 0.36, 1)`.
- Prefer `prefers-reduced-motion`: disable transforms, keep opacity instant.
- Carousels: snap optional; clear prev/next controls with aria labels.

## shadcn / Tailwind habits

- Set `className="dark"` on `<html>` and define tokens in `globals.css` using the palette table.
- Prefer semantic tokens (`bg-background`, `text-muted-foreground`, `border-border`) over raw hex in components.
- Buttons: default variant = pill primary accent; ghost for secondary nav actions.
- Images: `object-cover`, consistent radii; no harsh drop shadows.

## Quality checklist

Before finishing UI work, verify:

- [ ] Background is soft dark; text contrast ≥ WCAG AA on body and buttons
- [ ] Serif used only for headings/quotes; body remains sans
- [ ] Sections breathe (padding scale above)
- [ ] At most **one** strong accent color per viewport
- [ ] CTAs are pills or text links—not a mix of arbitrary button styles
- [ ] Motion respects `prefers-reduced-motion`
- [ ] Matches Adri-like **structure** without copying Squarespace assets or exact light-theme colors

## Anti-patterns

- Pure `#000` / `#fff` everywhere, neon gradients, glassmorphism stacks
- Competing display fonts or bold-heavy serif headlines
- Dense card grids with identical heavy shadows
- Stock “dashboard” sidebars on marketing pages unless user asks

## Additional resources

- Token copy-paste for `globals.css`: [tokens.md](tokens.md)