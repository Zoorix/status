---
name: Zoorix Status
description: The public status page for Zoorix's Shopify apps, dressed in zoorix.com's identity over Upptime's fixed markup.
colors:
  ground: "#ffffff"
  rail: "#f6f8fb"
  ink: "#000a26"
  text: "#373d4e"
  muted: "#5d6478"
  rule: "#e3e6ee"
  rule-strong: "#c9cfdc"
  control: "#131111"
  on-control: "#ffffff"
  up: "#008060"
  up-soft: "#d5ede4"
  down: "#ef3742"
  down-text: "#c11f2c"
  down-soft: "#fde4e6"
  degraded: "#f5a524"
  degraded-text: "#9a5b00"
  degraded-soft: "#fdf0d9"
  ground-dark: "#0a1023"
  rail-dark: "#0f1831"
  ink-dark: "#f3f5fa"
  text-dark: "#c4cadb"
  muted-dark: "#929ab0"
  rule-dark: "#1e2945"
  rule-strong-dark: "#34405f"
  up-dark: "#3ddc97"
  up-soft-dark: "rgba(61, 220, 151, 0.16)"
  down-dark: "#ff5c66"
  down-text-dark: "#ff8a92"
  down-soft-dark: "rgba(255, 92, 102, 0.14)"
  degraded-dark: "#fbbf24"
  degraded-text-dark: "#fcd06a"
  degraded-soft-dark: "rgba(251, 191, 36, 0.14)"
typography:
  display:
    fontFamily: "Ubuntu, Helvetica Neue, sans-serif"
    fontSize: "clamp(40px, 4.2vw, 56px)"
    fontWeight: 700
    lineHeight: 1.03
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Ubuntu, Helvetica Neue, sans-serif"
    fontSize: "36px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Ubuntu, Helvetica Neue, sans-serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  group-label:
    fontFamily: "Ubuntu, Helvetica Neue, sans-serif"
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.01em"
  figure:
    fontFamily: "Ubuntu, Helvetica Neue, sans-serif"
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.2
  body:
    fontFamily: "Mulish, Helvetica Neue, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
    fontFeature: "tnum"
  data:
    fontFamily: "Mulish, Helvetica Neue, sans-serif"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: 1.3
    fontFeature: "tnum"
  label:
    fontFamily: "Mulish, Helvetica Neue, sans-serif"
    fontSize: "14px"
    fontWeight: 700
  caption:
    fontFamily: "Mulish, Helvetica Neue, sans-serif"
    fontSize: "12px"
    fontWeight: 600
  badge:
    fontFamily: "Mulish, Helvetica Neue, sans-serif"
    fontSize: "11px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "0.06em"
rounded:
  badge: "4px"
  segment: "5px"
  tile: "6px"
  group: "8px"
  card: "10px"
  dot: "50%"
spacing:
  xs: "4px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  gutter: "40px"
  section: "56px"
  break: "72px"
components:
  segment-control:
    backgroundColor: "{colors.ground}"
    rounded: "{rounded.group}"
    padding: "3px"
  segment-option:
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.segment}"
    padding: "6px 14px"
  segment-option-selected:
    backgroundColor: "{colors.control}"
    textColor: "{colors.on-control}"
  service-row:
    textColor: "{colors.text}"
    padding: "16px 12px"
  service-row-hover:
    backgroundColor: "{colors.rail}"
  incident-card-down:
    backgroundColor: "{colors.down-soft}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: "16px 18px"
  incident-card-degraded:
    backgroundColor: "{colors.degraded-soft}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: "16px 18px"
  badge-down:
    backgroundColor: "{colors.down-soft}"
    textColor: "{colors.down-text}"
    typography: "{typography.badge}"
    rounded: "{rounded.badge}"
    padding: "4px 7px"
  badge-degraded:
    backgroundColor: "{colors.degraded-soft}"
    textColor: "{colors.degraded-text}"
    typography: "{typography.badge}"
    rounded: "{rounded.badge}"
    padding: "4px 7px"
  nav-link:
    textColor: "{colors.text}"
    padding: "24px 0"
  nav-link-current:
    textColor: "{colors.ink}"
  logo-tile:
    backgroundColor: "#ffffff"
    rounded: "{rounded.tile}"
    padding: "4px"
    size: "28px"
---

# Design System: Zoorix Status

## Overview

**Creative North Star: "The Pinned Verdict"**

The page exists to answer one question, "is it Zoorix?", and the system is built so that answer is the largest, calmest thing on screen. On desktop a cool left rail holds the intro and the verdict, a large Ubuntu statement under a breathing status dot, pinned while services and history scroll beside it on white. In an outage the same rail carries the active incident cards in red, and the statement changes colour. Everything else is quiet: hairline-ruled rows, navy ink, tabular figures, state colour used only where state is being reported.

The identity is borrowed whole from zoorix.com: Ubuntu 700 tracked tight for display, Mulish for reading, navy ink rather than black text, near-black controls, Shopify green for up. Dark mode follows the system setting and remaps the same token roles onto Zoorix navy; it is not a separate palette.

The system lives entirely in `.upptimerc.yml` (`status-website.css`, `links`, `logoUrl`, `favicon`, root `i18n`). Upptime's Svelte markup is fixed and regenerated by CI, so every rule is a `--z-*` custom property or a selector over Upptime's own elements, and several visual decisions are coupled to config order and wording (see Do's and Don'ts).

**Key Characteristics:**
- One verdict, pinned in a rail, at display size; everything else steps down to it.
- Ruled rows, not cards, for the service list and incident history.
- State colour (up, down, degraded) appears only on dots, sparklines, badges and outage surfaces.
- Navy ink for headings and figures; near-black for the one interactive control.
- Light and dark from one set of roles, switched by `prefers-color-scheme`.

## Colors

A white-and-navy ground with a single cool rail tint, where colour is reserved for reporting state.

### Primary
- **Zoorix Navy Ink** (ink): headings, the verdict statement, service names, figures, focus rings, the current-nav underline and text selection. It replaces black as the "strongest" text colour throughout.
- **Control Black** (control, with on-control): the selected option of the period segmented control. It is the only filled interactive surface on the page. In dark mode it inverts to near-white on navy.

### Secondary (state)
- **Shopify Green** (up, up-soft): the verdict dot and its sonar ring, the row status dot and its halo, and the sparkline fill on healthy services; also Upptime's up tag. Lifts to mint (up-dark) in dark mode.
- **Zoorix Red** (down, down-text, down-soft): outage dot, active incident card border and wash, the outage verdict statement (down-text), the row "Down" badge and the red sparkline. `down` is the graphic red; `down-text` is the darker shade used wherever red carries text.
- **Signal Amber** (degraded, degraded-text, degraded-soft): the same roles as red for degraded service. `degraded-text` (a brown-amber) carries all amber text.

### Neutral
- **White Ground** (ground): page, nav and right-column background.
- **Cool Rail** (rail): the desktop verdict rail, row hover wash and Upptime's change banner.
- **Slate Text** (text): body copy, row text, footer links.
- **Muted Slate** (muted): secondary metadata: figure captions, unselected segments, date headings, incident timestamps, footer.
- **Hairline** (rule): row rules, nav border, card borders, the rail edge line.
- **Strong Hairline** (rule-strong): scrollbar thumb and the hollow ring on past-incident rows.

### Named Rules
**The State-Only Colour Rule.** Green, red and amber appear only where a service's state is being reported. Nothing decorative is ever tinted with a state colour.

**The Text-Shade Rule.** Each state colour has a graphic shade and a text shade. Any state-coloured text (badges, outage verdict, tags) uses the `-text` shade, never the graphic one.

**The Same-Roles Dark Rule.** Dark mode reassigns the existing `--z-*` roles inside one `prefers-color-scheme: dark` block. New tokens are added in both modes or not at all.

## Typography

**Display Font:** Ubuntu 500/700 (with Helvetica Neue, sans-serif)
**Body Font:** Mulish 400/600/700/800 (with Helvetica Neue, sans-serif)

**Character:** Ubuntu's rounded geometric bold, tracked tight, carries zoorix.com's voice for statements and figures; Mulish keeps rows and metadata soft and legible. All numbers are tabular.

### Hierarchy
- **Display** (Ubuntu 700, clamp(40px, 4.2vw, 56px), 1.03, -0.035em): the verdict only, all-clear or outage. One per page.
- **Headline** (Ubuntu 700, 36px, 1.1, -0.03em): subpage titles (service history, incident report).
- **Title** (Ubuntu 700, 26px, 1.15, -0.02em): intro title and "Live status"; "Past incidents" at 24px.
- **Figure** (Ubuntu 700, 24px, 1.2): the summary stats on subpages.
- **Group label** (Ubuntu 500, 15px, 1, -0.01em): service group names above the rows.
- **Body** (Mulish 400, 16px, 1.55): intro lead (max 34ch) and running text.
- **Data** (Mulish 700, 16px, 1.3, navy): uptime and response figures in rows; service names at the same size.
- **Label** (Mulish 700, 14–15px): nav links (15px), segmented options and incident links (14px), date headings (13px, muted).
- **Caption** (Mulish 600, 12px, muted): the unit under each figure ("uptime", "avg response").
- **Badge** (Mulish 800, 11–12px, 0.06em, uppercase): state badges and Upptime tags only.

### Named Rules
**The One Display Rule.** Display size belongs to the verdict. No other element reaches above 36px.

**The Uppercase-Is-State Rule.** Uppercase tracked text is reserved for state badges ("Down", "Degraded", Upptime's tags). Headings and group labels stay sentence case.

## Layout

A 1200px container with 40px side padding (20px under 720px). The nav is a 72px flex bar: mark and name left, links right with 28px gaps.

**Desktop (1024px and up) is the verdict rail.** The body background draws a cool rail from the left edge to `max(420px, 50% - 180px)` with a 1px hairline edge, and white beyond. Inside the container the intro header, the verdict and any active-incidents section float left at a 340px rail width; the verdict (or incidents) is `position: sticky; top: 40px`. The "Live status" heading, segmented control, service rows and past incidents sit to the right with a left margin of rail width plus two 40px gaps. The footer is aligned to that right column.

**Below 1024px** the rail stacks above the list in source order. **Under 720px** service rows reflow to name / uptime / response on one line with the sparkline full-width beneath (28px tall), and the segmented control drops below its heading.

**Subpages** (no live-status section) use a single 760px column with 48px top padding.

Vertical rhythm steps 4 / 12 / 16 / 24 / 40 / 56 / 72px: 40px separates rail blocks, 56px opens service groups and the right column, 72px precedes "Past incidents" and the footer.

## Elevation & Depth

Flat. There are no shadows anywhere. Depth comes from the tonal rail behind the verdict, hairline rules between rows, and soft state washes on incident cards. The only motion is the sonar ring on the verdict dot (an outline expanding 0 to 12px and fading over 2.8s, `cubic-bezier(0.16, 1, 0.3, 1)`, infinite), in the state colour; it is removed under `prefers-reduced-motion`.

### Named Rules
**The No-Shadow Rule.** Surfaces never cast shadows. Separation is a 1px hairline or a tonal wash.

**The One Pulse Rule.** Only the verdict dot moves. Row dots and badges are static.

## Shapes

Round where something is a status, softly squared where something is a container. Status dots are circles (14px verdict, 10px row with a 4px soft halo, 8px hollow ring for past incidents). Badges and focus rings take 4px corners; segmented options 5px inside an 8px group; the logo tile and focused rows 6px; incident and subpage cards 10px. Rows themselves are unrounded, ruled top and bottom.

## Components

### Verdict
The signature. A 14px state dot with a sonar outline, 22px above a display-size statement in navy. In the all-clear state Upptime's banner is visually emptied (`font-size: 0`, transparent) and the statement is drawn by `article.up::after` with an empty alt, so it reads once to assistive tech through Upptime's own text. In an outage the statement is Upptime's "active incidents" heading restyled at display size in `down-text` (or `degraded-text` when every active incident is degraded), with the dot following the same colour.

### Active incident cards
- **Corner Style:** 10px.
- **Background:** down-soft (or degraded-soft) wash, 1px border in the graphic state colour.
- **Internal Padding:** 16px 18px; stacked 12px apart.
- **Content:** 17px title, 14px timestamp, a bold underlined navy link to the report.

### Segmented control (period)
- **Shape:** 8px group with a 1px hairline and 3px inner padding; 5px options, 2px apart.
- **Default:** Mulish 700 14px, muted. **Hover:** navy text.
- **Selected:** control-black fill, white text (inverted in dark mode), 0.2s background/colour transition.
- **Focus:** 2px navy outline, 2px offset, on the label (the native radio is stretched transparent over it).

### Service rows
- **Grid:** name, uptime (92px), response (112px), sparkline (144px), 20px column gap; 16px 12px padding; hairline top rule, closing rule on the last row of each group.
- **Name:** a 10px state dot with a 4px soft halo, then the service name in navy 16px bold; underline on hover.
- **Figures:** right-aligned navy Data with a muted 12px Caption unit.
- **Sparkline:** Upptime's graph PNG used as a CSS mask over a vertical gradient from the soft to the full state colour, 36px tall.
- **Hover:** rail wash. **Focus:** the whole row takes a 2px navy inset outline with 6px corners.
- **Down / Degraded:** the dot, halo and sparkline switch colour and an uppercase Badge follows the name.

### Service groups
Group labels in Ubuntu 500 15px navy sit 10px above the first row of each group, which opens with 56px of space (44px for the first). Groups today: Storefront widgets (rows 1–4), Zoorix apps (5–8), Upstream (9).

### Past incident rows
Ruled rows (14px 12px) with an 8px hollow ring in rule-strong, a 15px bold title, a 14px muted resolution line indented 20px, and a 14px bold link that turns navy and underlines on row hover. Grouped under 13px bold muted date headings.

### Navigation
Mulish 700 15px in slate text, 24px vertical padding, a 2px bottom border that is transparent at rest and navy on the current page; hover turns text navy. The mark sits on a 28px white tile (4px padding, 6px corners) beside "Zoorix Status" in Ubuntu 700 18px.

## Do's and Don'ts

### Do:
- **Do** express every new colour, font or measure as a `--z-*` custom property in `:root`, and give it a dark value in the `prefers-color-scheme: dark` block in the same edit.
- **Do** keep the all-clear text drawn by `article.up::after` identical to `i18n.allSystemsOperational`; change both together.
- **Do** keep the outage verdict as `i18n.activeIncidents`; it is Upptime's own heading, restyled.
- **Do** update the service-group `nth-child` selectors (currently rows 1, 5 and 9, plus the closing rules on 4 and 8) whenever a monitor in `sites` is added, removed or reordered.
- **Do** build sparklines by masking Upptime's graph PNG and filling it in the state colour; never show the raw PNG.
- **Do** keep the logo on its white tile in both modes; this is a deliberate choice by the owner, not an oversight in dark mode.
- **Do** use the `-text` shade for any state-coloured text and keep uppercase tracked type for state badges only.
- **Do** keep the sonar pulse behind `prefers-reduced-motion: reduce`.

### Don't:
- **Don't** add shadows; separation is hairlines and tonal washes.
- **Don't** wrap service rows or past incidents in bordered cards; cards are for active incidents and subpage panels only.
- **Don't** tint anything with green, red or amber that is not reporting a state.
- **Don't** set any other element at display size; the verdict is the only one.
- **Don't** hand-edit generated files (README, history, graphs, the built site); every design change goes through `.upptimerc.yml`.
