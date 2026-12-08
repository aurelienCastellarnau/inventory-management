---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS interface with a left vertical navigation sidebar, a consistent spacing system and a polished, editorial corporate-tech look. Use this whenever the user asks to redesign, restyle, modernize or polish a Vue app, move navigation from a top bar to a sidebar, make spacing or styling consistent across views, or make the app "look professional", even if they don't use the word "redesign". Not for fixing a single styling bug or adding a new feature.
---

# SaaS redesign for Vue 3

Turn an existing Vue 3 app into a calm, confident SaaS interface: navigation in a left sidebar, one spacing scale, one set of tokens, and the same components looking the same on every page.

This is a visual change. Users must be able to do everything they could do before, so leave data loading, API calls, computed logic and routes alone. Template and layout edits that serve the new design (right-aligning numbers, restacking a grid that no longer fits) are in scope. If you notice bugs, list them in your report and don't fix them here; mixing fixes into a restyle makes both hard to review.

Read `references/design-tokens.md` before planning. It holds the colors, type, spacing and component rules.

## 1. Audit

Read the project's own instructions (CLAUDE.md or similar) first and follow them, including any rule about which agent edits `.vue` files. Then find:

- The app shell: where the header, navigation and `router-view` live.
- Everything in the top bar. Besides links there are often language switchers, profile menus, notifications and search. Each needs a new home.
- Global bars under the header, such as filters.
- Where styles live: global CSS, scoped blocks, inline styles, hardcoded hex values (search for `#` in `.vue` files, including SVG `fill` and `stroke`).
- Fixed or sticky elements, dropdowns and modals, which are what a layout change usually breaks.
- Translations. Longer languages must fit in the sidebar.

Start the app and take a full-page screenshot of every route at a 1440px viewport before changing anything. These are the baseline for comparison.

## 2. Plan, then wait

Show the user a short plan and wait for approval before editing. If nobody can answer (an unattended run), save the plan to a file, take the conservative option on open questions and say so in the report.

- Layout sketch: what goes in the sidebar, what stays above the content.
- Where each top-bar item moves.
- Files to change.
- Anything that needs their decision, such as adding a web font or an icon library. Don't add dependencies without approval.

## 3. Apply

Work in this order, so each step builds on a working app:

1. **Tokens.** Define CSS custom properties once, globally. Everything later refers to them. If the app already has a palette for statuses, keep its meaning.
2. **Shell.** Build the sidebar as its own component (for example `AppSidebar.vue`) driven by a single array of navigation items, so adding a page means adding one entry. Mark the active route with `router-link`'s active class, not path comparisons in the template.
3. **Shared components.** Restyle cards, tables, badges, buttons, form controls, stat tiles and modals globally.
4. **Views.** Remove per-view overrides and hardcoded values that duplicate the tokens. This is where consistency is won; a new shell around old pages doesn't look redesigned. Include local font sizes: snap them to the type roles. If you replace values with a script, review every page afterwards, because the nearest token is often the wrong one (muted text can end up unreadably light).

### Reclaim the lost width

The sidebar and roomier padding take 250px or more from the content, and this is where most breakage comes from. Look for grids with large minimums such as `minmax(450px, ...)`, side-by-side columns holding tables, fixed column widths, and rows of five or more stat tiles. Stack or reflow them, and keep IDs, amounts and short labels from wrapping.

### Sidebar behavior

- 248px wide, full height, fixed; content scrolls beside it. Offset the content with a margin or grid column so nothing hides underneath.
- Top: product name. Middle: navigation. Bottom: language switcher and profile.
- Dropdowns anchored at the bottom must open upward, or they leave the screen.
- Below 1024px, collapse it behind a menu button as an overlay that closes on navigation and on Escape.
- Use `<aside>` and `<nav>` landmarks, visible focus styles and `aria-current="page"` (router-link sets it).
- Icons are optional. If used, make them inline SVG in one consistent stroke style. No emojis.

Global filters belong in a slim bar at the top of the content area, not in the sidebar: they act on the page content, and the sidebar is for moving between pages.

## 4. Verify

Build the project, then take the same full-page screenshots again, plus some at 800px wide. Run browser steps one at a time, since parallel calls act on the same page and arrive out of order. Where you can, script the checks and return only the results, because full page snapshots of data tables are very large. Check:

- No horizontal page scroll, nothing hidden behind the sidebar or filter bar.
- At 1440px no table or card clips its content (`scrollWidth > clientWidth`). A page can pass the scroll check while amounts are hidden inside a scrolling card.
- Every navigation link, dropdown, modal and filter still works.
- Switch to the longest language and visit every route.
- No new console errors compared with the baseline.
- Text contrast is readable, especially anything near the accent color.

Fix what you find, then re-check and retake any screenshot the fix made stale.

## 5. Report

Give the user before and after screenshots, the files changed, what moved where, and any bugs noticed but left alone.
