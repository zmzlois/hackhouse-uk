# Hackhouse London — Landing Page

A landing page for Hackhouse London: hackathons + private dinners for elite
builders and investors in London. Deploys to Cloudflare Pages.

Contact: `contact@hackhouse.uk`. Hackathon link: `https://luma.com/035ubxn3`.

## stack

- static `index.html` with Tailwind play CDN.
- self-hosted-via-Google-Fonts: **Inter** + **Geist Mono** (paid Berkeley
  Mono substitute — Geist Mono is the closest free face).
- `og.html` rendered to `og.png` (1200×630) via Chrome headless.
- mobile-first; one `sm:` (640px) breakpoint, optionally `lg:`.
- ships to Cloudflare Pages as plain static.

## sections

- nav (wordmark + section links)
- hero (eyebrow, h1, sub, two CTAs)
- hackathon (numbered `/ 01 — Build`, copy, luma CTA)
- private dinners (numbered `/ 02 — Convene`, copy, "by invitation" rule)
- footer (copyright, contact, luma)

---

# Design reference — code.storage

We're borrowing the *personality* of [code.storage](https://code.storage)
(by Pierre Computer Company) and pairing it with a Vercel-style grid
background. Below is what their design actually does, distilled from their
shipped HTML + CSS (`root-BdPN9t9O.css`).

## the headline insight

**code.storage's body font is monospace, not sans.** Their `body` is set to
Berkeley Mono at 12px/20px. Inter is loaded but barely used. This is the
single biggest reason the site feels like a terminal, not a saas page.
Everything — paragraphs, headings, buttons, prices, footer — renders in
mono. The all-caps display canvases are mono. The pricing tables are mono.
Even when they want emphasis (bold, italic, links) they stay mono and just
change weight or color.

If you only learn one thing from code.storage, learn that.

## the second-headline insight: rendered markdown source

Their headings literally prepend the markdown prefix as a `::before`
pseudo-element, in a faded color:

```css
h1::before { content: "# ";   color: var(--color-fg3); }
h2::before { content: "## ";  color: var(--color-fg3); }
h3::before { content: "### "; color: var(--color-fg3); }
strong::before, strong::after { content: "**"; color: var(--color-fg3); }
code::before,   code::after   { content: "`";  color: var(--color-fg3); }
pre.fence::before, pre.fence::after { content: "```"; }
ul li::before { content: "*"; }                /* asterisk bullets */
ol li { list-style-type: "—"; }                 /* em-dash bullets */
```

The result: a rendered page that looks like you're staring at the markdown
source it was built from. It's the most distinctive single design decision
on the site and it costs ~10 lines of CSS.

## color system

Dark theme is the marketing default.

- `<meta name="theme-color">` dark = `#131316` (near-black, warm-tinted).
- raw palette is a 13-color rainbow at one anchor each, then **11 shades
  derived per color via `color-mix()`** — `050`/`100`/.../`950`. They
  don't hand-pick shades; they generate them:
  ```css
  --color-red500: var(--color-red);
  --color-red600: color-mix(in srgb, black 15%, var(--color-red));
  --color-red100: color-mix(in srgb, white 80%, var(--color-red));
  ```
- semantic tokens swap on `[data-theme=dark]`:
  - bg: `--color-bg` / `--color-bg0/1/2/3` (progressively lighter fills)
  - fg: `--color-fg` / `--color-fg1/2/3/4` (progressively fainter text)
  - borders: `--color-border5/8/10/15` (border at 5/8/10/15% alpha of fg)
- wide gamut: `@supports (color: color(display-p3 ...))` falls back to P3
  on capable displays — colors are noticeably more saturated on modern Macs.
- selection: default = `hsl(from var(--ui-theme-primary-bg) h s l / 20%)`
  (subtle brand tint). Marketing override = yellow `#ffff00` on `#000`.
- accent palette (used very sparingly on the marketing site, mostly mono):
  - blue `#008df4`, cyan `#08c0ef`, mint `#00cab1`, teal `#00c4d0`
  - green `#0dbe4e`, yellow `#feca00`, orange `#fe8c2c`
  - red `#ff3240`, pink `#fc2b73`, purple `#c635e4`, indigo `#7b43f8`
  - brown `#b27f5c`, gray `#8e8e95`
- hover bgs are very dark neutrals — `#282828`, `#222`.

## typography

- two-font system, both variable woff2, self-hosted:
  - **Berkeley Mono** (variable 100–900) — the entire body and most UI.
  - **Inter** (variable 100–900) — loaded but rarely used. Reserved for
    blog-post markdown content and dense data tables.
- base body type: **12px / 20px line-height**. Terminal-sized; tight.
- display copy is the same mono face, just much bigger, all-caps, with
  manual `<br>` line breaks for rhythm ("EACH STORED BLOB IS BACKED / BY A
  GIT REPOSITORY"). Tight tracking, tight leading.
- bolding = `font-weight: 700` on the mono face (no separate display font).
- code blocks use highlight.js with GitHub colors (`#0d1117` bg in dark).
- `font-feature-settings: var(--font-feature-settings-code)` lets them
  toggle ligatures per-context.
- `text-wrap: balance` applied to all headings — the browser balances line
  lengths automatically; we don't need to hand-tune `<br>` placement.
- `overflow-wrap: break-word` on p + h1–h6 prevents horizontal overflow
  from long words.

### for hackhouse

- Berkeley Mono is paid → we use **Geist Mono** (Vercel's, free on Google
  Fonts). It's the closest free face to Berkeley — narrow proportions,
  sharp terminals.
- We should *strongly consider* mono-everywhere like code.storage rather
  than mono-display + sans-body. The Inter-for-body choice we currently
  ship reads "premium saas," not "terminal." Open question to revisit.
- If we stay with Inter for body, apply OT features: `cv11` (single-storey
  a), `ss01`, `ss03`, `font-optical-sizing: auto`, grayscale smoothing —
  that's how code.storage's rare Inter content looks crisp.

## layout

- single column, section-based vertical rhythm. lots of negative space.
- content max-width caps around 832px (`pre code.hljs { max-width: 832px }`
  at >=1024px). Body paragraph max-width about 700px.
- borders are 1px solid `--color-border10` (10% white on dark bg) —
  visible but quiet.
- border-radius scale `--radius-1..5` = 4/6/9/12/16px. **All small.** Cards
  are 9–12px max. Anything bigger (16/20/22/24/32/40/48/64/80) is in raw
  utility classes for chips, avatars, and orbs — never for content cards.
- there are layout grids (`grid-template-columns: 180px 1fr auto`, etc.)
  but the marketing page uses simple flex column blocks for almost
  everything.

## reset details worth stealing

These are quiet wins that contribute to the "this is software, not a
webpage" feel:

```css
*, *::before, *::after {
  border-style: solid;
  border-width: 0;            /* off by default; set width:1px to enable */
  border-color: var(--global-color-border, currentcolor);
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scrollbar-gutter: stable;   /* reserve scrollbar space — no layout shift */
  overscroll-behavior: none;  /* kill the rubber-band bounce on Mac */
  text-rendering: optimizelegibility;
  text-size-adjust: 100%;
}

h1, h2, h3, h4, h5, h6 {
  text-wrap: balance;
  font-size: inherit;         /* size comes from utility classes, not tag */
  font-weight: inherit;
}

p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

ul li { list-style-type: "*"; }     /* asterisk bullets */
ol li { list-style-type: "—"; }      /* em-dash bullets */
```

`scrollbar-gutter: stable` is exactly the fix for our mobile clipping
issue from earlier — when content gets a scrollbar, the viewport doesn't
shrink. Add this to `<html>`.

## shadows

The `--ui-shadow-md` / `--ui-shadow-lg` recipes stack many low-alpha
shadows at progressively-offset blurs:

```css
--ui-shadow-lg:
  0 0 0 1px #00000014,                   /* hairline ring */
  inset 0 0 0 1px var(--color-bg),       /* inner highlight */
  .25px 2px 4px var(--ui-shadow-color),
  .5px  3px 6px var(--ui-shadow-color),
  .75px 4px 8px var(--ui-shadow-color),
  1px   6px 12px var(--ui-shadow-color),
  1.25px 8px 16px var(--ui-shadow-color),
  1.5px 12px 24px #00000020;
```

Soft realistic falloff, not a single CSS blur. We don't need anything this
fancy on the landing page (which has no popovers), but the pattern is
worth knowing.

## ornaments + decorative SVGs

- **hero reticle** (the radar/sniper sight): 318×318 SVG, two concentric
  dashed circles (`stroke-dasharray="2 2"` at r=158 and r=95), filled
  center disc at r=37, and a thin `+` cross cut OUT of the disc using the
  `--color-bg` color for the cutout rects. Sized at `width:318px;
  top:160px; left:50%; margin-left:-159px`.
- **dashed borders are inline-SVG**, not CSS:
  ```css
  --borderDashedURL: url("data:image/svg+xml,<svg ...
    stroke='%23363639' stroke-width='2' stroke-dasharray='0.5, 4'
    stroke-linecap='square'/>");
  ```
  CSS `border-style: dashed` looks ragged; SVG borders give exact control
  over dash length, gap, offset, and play nicely with rounded corners.
- **checkbox tick + select chevron** are inline SVG `data:` URLs as bg
  images, not icon fonts.
- **ASCII ornaments** between sections: `~*~`, `–––`, inline `~` and `>>`
  as bullets/arrows.
- **block character `█`** used as a brand decoration next to "PIERRE
  COMPUTER COMPANY".

## structural personality moves

These are the "marketing voice" tricks layered on top of the design system:

- **bracketed nav and CTAs**: `[ SCHEDULE DEMO / LOG IN ] [ CHANGELOG ]
  [ DOCS ]`. Square brackets literally rendered as part of the link text.
  No filled buttons. The brackets *are* the button.
- **brand-as-stack**: `PIERRE COMPUTER COMPANY █ / CODE STORAGE / 2026`
  as three lines top-left instead of a horizontal wordmark. The year is
  part of the identity.
- **ASCII inline with copy**: top banner reads `~ WE RAISED $23M LED BY
  CRV + O1A … LEARN MORE >>`. Body opens with `~*~ © Code Storage by the
  Pierre Computer Company, Inc. ~*~`. `>>` instead of arrows.
- **single emoji on final CTA**: `REACH OUT TO BOOK A DEMONSTRATION 🤝`.
  Otherwise zero emoji on the whole page. Confident.
- **body H2s are sentence case, not all caps**: "Performance & Scale",
  "Reliability & Uptime", "Cost", "About". The all-caps treatment is
  reserved for the giant hero canvases. Don't all-caps the body.
- **pipe-separated footer**: `Docs | Status | Support | Pricing | Log in
  | Terms | Privacy`. Literal pipes.
- **flash keyframes for the announcement bar**: `flashColors` cycles
  red/yellow/black at 200ms; `flash` blinks opacity. Old-CRT feel.

## interaction

- transitions are short (`.15s`–`.3s`, ease-out). no springy easing.
- card hover trick: each card animates an inner element's `height` to a
  *different* target on hover — `90px`, `180px`, `150px`, `190px`. Same
  pattern repeated with different values makes the cards feel
  individually mechanical, not stamped from a template:
  ```css
  .card-a:hover > div:nth-child(2) { height: 90px;  }
  .card-b:hover > div:nth-child(2) { height: 180px; }
  .card-c:hover > div:nth-child(2) { height: 150px; }
  .card-d:hover > div:nth-child(2) { height: 190px; }
  ```
- aggressive flash: on hover, a small element inside the CTA card runs
  `animation: .2s infinite flashColors` cycling red/yellow/black. Loud,
  on purpose.
- underlines use `text-decoration-thickness: 1px`, `text-underline-offset:
  2–4px`, color at 25% of fg. Quiet underlines that don't shout.

## ambient motion

- multiple **three.js canvases** running ambient WebGL animations as
  decorative backgrounds. The hero, the "store" panel, the "TV" panel,
  and the API/GitHub-sync panels each have their own canvas.
- a `breathe` keyframe (`opacity .4↔.8, scale .7↔.8` over 3s) for the
  small glow orbs.

We're explicitly **dropping** three.js canvases — overkill for a one-pager
and bad for Cloudflare Pages cold-start perception. A single static or
CSS-animated SVG ornament will carry the weight instead.

---

# what we take, what we drop, what we add

| | code.storage | hackhouse |
|---|---|---|
| body font | Berkeley Mono 12/20 | Geist Mono (open Q: 14/22?) |
| display font | same mono | same Geist Mono, all-caps |
| display tracking | tight neg | `-0.045em` ish |
| heading line-break | manual `<br>` | manual `<br>` + `text-wrap: balance` |
| bg | `#131316` | `#0a0a0a` |
| accent | 13-color rainbow | mostly mono, maybe one accent |
| nav style | `[ BRACKETS ]` | switch to brackets |
| brand mark | 3-line stack | switch to 3-line stack |
| ornaments | dashed-circle reticle + ASCII | both |
| markdown source feel | `h1::before { "# " }` etc | **try this** |
| selection color | yellow flash | yellow flash |
| three.js canvases | yes | **no** (drop) |
| grid background | none (svg ornaments only) | **vercel-style faint grid** (add) |
| final CTA emoji | 🤝 | maybe 🍷 or 🛠️ |
| scrollbar-gutter | stable | stable (add) |
| overscroll-behavior | none | none (add) |
| border default | width 0 + style solid | adopt |
| `text-wrap: balance` | on headings | on headings (add) |

# open questions

- **mono everywhere, or keep Inter for body?** code.storage goes
  mono-everywhere. We currently use Inter for prose. Mono-everywhere is
  more distinctive but reads as denser/colder. Inter-for-body is more
  readable but closer to generic saas. Worth a side-by-side.
- **markdown-source pseudo-elements** — strongest single move we could
  borrow. Could try on h1/h2 only as a softer adoption.
- **`scrollbar-gutter: stable`** — adopt now; fixes the mobile clipping
  we saw in headless screenshots.
- **bracketed nav** — strong but maximalist. Could try and dial back if
  it feels too on-the-nose.
