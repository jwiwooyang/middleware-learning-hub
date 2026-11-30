# Design

Design notes for the Middleware Learning Hub. The look follows the Kestrine landing page template: calm, editorial, one sans-serif, one accent colour.

## Principles

- **One typeface.** Inter at every size. Large headings use a light weight (330 to 360) with tight letter spacing. Small labels use weight 500 with open tracking.
- **One accent.** Teal, used for links, numbers, ticks and the active lesson. Everything else is neutral.
- **Quiet structure.** Thin rules and generous space separate sections. Cards are used only where an item needs to stand apart.
- **Motion with purpose.** Only the hero diagram moves. It stops when the system asks for reduced motion.

## Colour tokens

Defined as CSS variables at the top of `index.html`. Dark values apply through `prefers-color-scheme` and the theme toggle (`data-theme`).

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--bg` | `#f8f7f4` | `#0c0d0e` | Page background |
| `--paper` | `#ffffff` | `#101112` | Cards, tables, quiz options |
| `--text` | `#171717` | `#ededea` | Main text |
| `--muted` | `#5f5f5c` | `#a3a39f` | Secondary text |
| `--rule` | `#e4e2dc` | `#26272a` | Borders and dividers |
| `--accent` | `#0f7a6b` | `#3fdec9` | Accent colour |
| `--accent-soft` | `#e3f4f1` | `#0f2a26` | Correct-answer fill |
| `--bad` | `#d02533` | `#fb3748` | Wrong-answer border |
| `--well` | `#f1f4f0` | `#121615` | Tinted panel behind the diagram |

## Type scale

Major third (1.25) from 16px: 12, 14, 16, 20, 25, 31, then fluid sizes for section titles (`--t-4xl`, up to 58px) and the hero (`--t-hero`, up to 84px).

## Spacing

8, 16, 24, 40, 64 and 104px (`--s1` to `--s6`). Side gutter is `clamp(16px, 4vw, 40px)`.

## Layout

| Area | Pattern |
| --- | --- |
| Header | Sticky, blurred background, logo, section links, theme toggle, call to action |
| Hero | 12-column grid: headline across 8 columns, intro and buttons across 4 |
| Diagram | Producer, broker queue and two consumers on a tinted panel |
| Stats | Three figures divided by vertical rules |
| Lessons | Sticky lesson list on the left (4/12), lesson and quiz on the right (8/12) |
| Slides | One large card with the Canva link, beside a numbered topic list |
| Activities and report | Ruled rows: key, title, description, button |

## Responsive behaviour

- Under 900px the hero and lesson layouts stack to one column and the lesson list stops being sticky.
- Under 640px the section links move to a scrollable row below the logo and the stats stack.
- Tables scroll sideways inside their own container. The page itself never scrolls sideways.

## Accessibility

- Visible focus ring on every interactive element.
- Quiz feedback uses text ("Correct", "Not quite") as well as colour.
- The diagram has a text description. Lesson content updates in an `aria-live` region.
- Reduced motion turns the diagram animation off.
- Buttons are at least 44px tall, except the compact header button (38px).

## Credits

Visual direction is based on the free Kestrine template (MIT licensed code). The hub does not use the template's illustrations.
