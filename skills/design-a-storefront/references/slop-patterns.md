# Slop patterns to avoid

Contents:
- Surfaces and colour
- Layout
- Cards, icons and decoration
- Type
- Proof and imagery
- Motion
- Old page-builder habits to drop
- Quick self-check

These are the patterns that make a store look generated rather than designed. Each row says what to do instead. `review-design` catches some of them (fixed colours, placeholders, missing alt text, too many sections, one-item lists). The rest you catch by looking at `preview-design` screenshots.

## Surfaces and colour

| Avoid | Do instead |
|---|---|
| Purple-to-blue or purple-to-pink gradients, aurora or mesh blobs, floating orbs, glowing halos | One anchor hue from the creator's brand or work. Neutrals tinted toward it. Flat surfaces. Depth from real photos |
| Gradient text on headings | Solid ink. Emphasis through weight or size |
| Accent colour on everything | Accent on the primary button, links, focus and one highlight only |
| Pure `#000` text on pure `#fff` | The scheme's tinted near-black and paper-white |
| Grey text on a coloured background | The scheme's muted foreground, tinted from the background hue |
| Hex values typed into an element's style | `@color.*` tokens, so dark mode and later rebrands keep working |
| Every section on the same background | Two or three schemes alternated (`polish-design` does this), with one wide image-led section for rhythm |

## Layout

| Avoid | Do instead |
|---|---|
| A full-screen centred hero with one sentence and one big button | A hero as tall as its content: a specific headline, a one-sentence subhead, the price or the next step, a real image. Weight it left or right |
| Everything centred, section after section | Left-aligned text for reading. Break the symmetry at least once. Centre only short statements |
| Identical padding on every section | Tight groups, generous separation, more space above a heading than below. Mix `@space` tokens |
| Text running the full content width | A readable measure (45 to 75 characters). Let images go wide instead |
| More than about 10 sections | Merge or cut. Each section must move the visitor toward the one action or remove a doubt |
| A hand-built "products" grid with typed titles and prices | The store's live product and repeater elements, so titles and prices stay correct |
| One giant block that holds the whole page | Separate sections built from elements, so each can be edited, moved and checked |

## Cards, icons and decoration

| Avoid | Do instead |
|---|---|
| Three equal cards, each with an icon, a heading and two lines | A plain list of what's inside, a curriculum, an image beside text, or cards of mixed sizes |
| Icon tiles on every benefit | Most benefit lists need no icons. If icons, one set, one stroke weight |
| Emoji used as icons or in headings | Real icons or none |
| A card inside a card | One containment layer |
| A thick coloured left border on cards | A hairline all around, or no border |
| An eyebrow or kicker label above every heading | The heading alone. It carries its own weight |
| "01 / 02 / 03" section numbers | Numbers only for real steps, such as modules in order |
| Wave dividers, blobs, glows, sparkles | Plain section edges. One decorative treatment per page at most |
| A redrawn browser or phone frame around a screenshot | The real screenshot with a hairline border at most |

## Type

| Avoid | Do instead |
|---|---|
| Three display faces, or a script face for body | Two families at most: a display face and a body face. One family at two weights also works |
| One default sans (Inter, Roboto, Open Sans, system UI) for everything | A body face that reads well plus a display face with character |
| Italic emphasis words inside headlines | Upright headlines. Emphasis through weight or colour |
| Headlines over 10 words at giant size | 7 words or fewer, 50 characters or fewer. Long headlines get smaller type |
| A dozen font sizes on one page | About five sizes on a ratio near 1.25 |
| Title Case Headings And Buttons | Sentence case everywhere |
| Two-line buttons | Shorter labels. Buttons stay on one line at every width |
| Calligraphic Arabic faces for body or buttons | Vazirmatn, Noto Sans Arabic, IBM Plex Sans Arabic, Cairo or Alexandria |
| Letter-spaced or uppercase-styled Arabic | Normal spacing, taller line height (about 1.8 for body) |

## Proof and imagery

| Avoid | Do instead |
|---|---|
| Invented testimonials, "10,000+ students", "4.9 stars", fake logos, "as seen in" | Reviews from `list-reviews`, numbers the person gives you, or no proof section at all |
| A stats row with no data | Leave it out |
| Stock clichés: laptop on a desk, handshake, smiling person in a headset, sunrise, glossy AI illustrations | The creator's own face, hands, workspace, finished work and real product screenshots |
| A placeholder image left in a preset | Replace it or remove the element before reporting |
| Images with no alt text | Alt text that says what is in the picture |
| A text-only page | A real image in the hero and at least one more section |

## Motion

| Avoid | Do instead |
|---|---|
| Every section fading up on scroll | One entrance moment at most, with `@ease.out` |
| Bouncy or elastic easing, hover-scale on every card | Soft, short motion (`@dur.fast` or `@dur.base`). Content is simply there |
| Auto-rotating carousels | Manual swipe rows |
| Parallax and pinned sections on a sales page | Save scroll effects for one moment on a showcase page, if any |

## Old page-builder habits to drop

Some advice from older page builders is now wrong on this system:
- "Give every section an eyebrow and a title." Rejected: no eyebrows.
- "Add wave dividers and blobs for personality." Rejected: plain edges and real photos.
- "Always show three or more testimonials and a stats row." Only when they are real.
- "Use the HTML block for one-off pieces." Compose them from elements and tokens instead.

## Quick self-check

Before reporting, look at the desktop and mobile screenshots and answer:
1. Could this page belong to any other creator? If yes, it needs their photos, their words and their colour.
2. Is there any number, quote or logo you did not get from the person or from `list-reviews`? Remove it.
3. Is there more than one accent-coloured element competing with the main button?
4. Is any section there only because the preset had it?
5. Does every heading stand without a label above it?
6. On a phone, is the price and the buy button visible without hunting?
