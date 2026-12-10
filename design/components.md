# Components: HIBMAQ Starter sample (Monsoon Brew Café, fictional)

Stack: plain HTML + CSS + a little vanilla JS. No Tailwind (one-page Starter
site, cheapest hosting, no build step), so the Tailwind mapping is replaced by
`tokens.css` custom properties. Components use `var(--…)` only.

Sections (one page): S01 Header/Nav, S02 Hero, S03 About, S04 Menu overview,
S05 Visit/Contact, S06 Footer, plus floating WhatsApp.

```
Button
  variants  primary (accent), whatsapp, ghost (outline), on-dark ghost
  sizes     md 48px, sm 40px
  states    default, hover (accent-hover, lift 2px), active, focus-visible (3px ring accent, 3px offset)
  tokens    bg accent, text on-accent, radius pill, font sm/700
  a11y      <a> for links (WhatsApp, tel, maps), <button> for actions; icon has aria-hidden
  used on   S01, S02, S05, floating

Nav
  desktop   logo left, anchor links, "Order on WhatsApp" button right
  mobile    <760px: hamburger <button aria-expanded aria-controls>, panel slides down,
            closes on link click and Escape, focus returns to toggle
  states    scrolled (adds border + blur), active link (aria-current while section in view)
  used on   S01

Open-now chip
  states    open (success dot), closed (muted dot + next opening time)
  logic     live, from hours table, Asia/Kolkata time
  a11y      role="status" text, not colour only
  used on   S02, S05

Tabs (menu)
  parts     tablist of 3 tabs, 3 tabpanels
  states    selected (accent underline), hover, focus-visible
  keyboard  Left/Right/Home/End move and select, Tab goes into panel
  a11y      role=tab/tabpanel, aria-selected, aria-controls, hidden panels
  used on   S04

Menu item row
  parts     name, short note, dotted leader, price; optional "Popular" badge
  long text name wraps, price never wraps
  used on   S04

Feature card
  parts     line icon (own SVG, Lucide-style strokes), title, text
  states    hover lift (no motion if prefers-reduced-motion)
  used on   S03

Hours table
  parts     <table> day / time, today highlighted (bold + "Today" label)
  used on   S05

Floating WhatsApp
  56px circle, bottom-right, safe-area inset, hidden while hero CTA is visible
  a11y      aria-label "Chat on WhatsApp"
```

Motion: reveal on scroll (opacity + 24px), steam animation in hero art,
marquee strip. All disabled under `prefers-reduced-motion`.
