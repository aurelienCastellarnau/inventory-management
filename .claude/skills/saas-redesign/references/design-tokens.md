# Design tokens and component rules

Direction: an editorial corporate-tech look, modeled on the style of https://www.reply.com/en. Lots of white, dark ink, flat surfaces, small radii, confident headings and one vivid green used sparingly. Borrow the style only: don't copy that site's logo, imagery or proprietary typeface.

## Color

```css
:root {
  --ink: #151f27;          /* text, primary buttons, strong surfaces */
  --ink-2: #586674;        /* secondary text, labels */
  --ink-3: #8d99a5;        /* placeholders, disabled; not for body text */
  --line: #e4e8ec;         /* borders, dividers */
  --surface: #ffffff;      /* page, sidebar, cards */
  --surface-2: #f5f7f8;    /* hover, table headers, active nav */
  --accent: #00d54b;       /* approximate brand-style green */
  --line-strong: #c5ccd3;  /* hover and emphasized borders */
  --overlay: rgb(21 31 39 / 0.5);
  --success: #047857;  --success-tint: #d1fae5;
  --info: #2563eb;     --info-tint: #dbeafe;
  --warning: #b45309;  --warning-tint: #fef3c7;
  --danger: #dc2626;   --danger-tint: #fee2e2;
  --chart-extra: #7c3aed;  /* a fifth series, after ink and the status hues */
}
```

The accent is too light to read as text on white. Use it as a decorative marker or fill: the 3px bar on the active nav item, a highlighted chart series. Focus rings are `--ink`, because the accent is too faint on white to show focus. Neutral progress bars are `--ink` too, so they aren't mistaken for success. Put `--ink` on top of it when it is a background.

Muted text that must be read, such as chart axis labels or completed tasks, uses `--ink-2`. Primary buttons are `--ink` with white text. Status colors keep their meaning and stay distinct from the accent, so a green marker isn't read as "OK".

## Type

Use the app's existing font stack, or `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. If the user wants a closer match, propose an open geometric sans such as Figtree in the plan.

| Role | Size / weight | Notes |
|---|---|---|
| Page title | 32px / 600 | letter-spacing -0.01em |
| Section or card title | 18px / 600 | |
| Body, table cell | 14px / 400 | line-height 1.5 |
| Eyebrow label | 11px / 600 | uppercase, letter-spacing 0.08em, `--ink-2` |
| Stat value | 30px / 600 | `font-variant-numeric: tabular-nums` |

Use eyebrow labels for stat names, table headers and sidebar group names, with line-height 1.3 so wrapped labels stay compact. Small supporting text is 12px; don't introduce other sizes.

## Spacing and shape

Only these steps: 4, 8, 12, 16, 24, 32, 48px, as `--space-1` to `--space-7`.

- Page padding 32px; 16px below 1024px.
- Gap between cards 24px; padding inside cards 24px.
- Table cells 12px by 16px. Controls 40px high.
- Radius: 6px for controls and cards, 4px for badges, 10px for modals.
- Flat by default: a 1px `--line` border, no shadow. Shadows only on things that float (dropdowns, modals): `0 16px 32px rgb(0 0 0 / 0.12)`.

## Components

- **Sidebar item:** 40px high, 12px horizontal padding, `--ink-2`; hover `--surface-2`; active `--ink` text, `--surface-2` background, accent bar on the left.
- **Page header:** title, one line of `--ink-2` description if the page already has one (don't invent copy), actions aligned right.
- **Card:** header and body, no gradient, no colored top border.
- **Table:** eyebrow headers on `--surface-2`, 1px row dividers, right-align numbers.
- **Badge:** soft status tint with dark text of the same hue.
- **Stat tile:** eyebrow label above a large value; any status color goes on a small indicator, not the whole tile.
