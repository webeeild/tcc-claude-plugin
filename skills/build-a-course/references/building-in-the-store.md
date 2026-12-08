# Building the course in the store

The tool steps behind steps 4, 5 and 8 of the skill, with the fields each call takes and the traps to avoid.

## Contents
- Create the draft product
- Add the remaining lessons
- Fix order and edit lessons
- Attach images and files
- Publish lessons inside the draft
- Report template
- Publishing the product

## Create the draft product

1. `list-product-categories`, then pick a **subcategory** id (a child, not a parent).
2. Optional, and usually skipped: `list-product-templates` with `sells: ["courses"]`. Call it only when the creator has no structure and no approved outline. The `mini_course` draft is a small English shape whatever the store's language, and its sample copy is generic, so rewrite every line. If you used it, pass its id as `template`.
3. `create-product-draft` with:
   - `type: "course"`, `title` (up to 120 characters)
   - `price_cents`, or `free: true`
   - `category_id`
   - `description_html`: a short first version, up to 4000 characters, h3 headings, paragraphs and lists only. The full sales copy comes later through `update-product`.
   - `seo_title` (up to 60) and `seo_description` (up to 160), plain sentences with the main keyword
   - `sections`: up to 6 sections of up to 8 **text** lessons, each `{title, lessons: [{title, body_html}]}`, `body_html` up to 4000 characters

`create-product-draft` has no status field: the product is always a draft. Its sections and text lessons, though, come out already **published inside that draft**, and `get-course-outline` shows them with `complete: true`. Buyers still see nothing until the product itself is published. It only makes text lessons. Add a short text placeholder for a video, document or audio lesson only when the section would otherwise be empty; otherwise leave those lessons for the next step.

The draft tool can't carry these, so set them right after with `update-course-content`:
- `isFreePreview: true` on the one or two preview lessons.
- A section's `description` (one or two sentences on the stage).
- A section's `release`, only when the creator asked for a drip.

Keep the product id. The reply may give only the dashboard link to the product, ending in `/products/<id>`, with no id field: take the number after `/products/`, or call `list-products` with `search` set to the title. Then call `get-course-outline` with `product` to get section and lesson ids.

`get-course-outline` counts each text lesson as 60 seconds in `totalDuration`, while `get-product` may report 0 for the same course. Don't quote either as the course length; use the creator's video lengths.

If the create call fails or times out, call `list-products` and look for the title before trying again. Two drafts of the same course is the most common mistake here.

## Add the remaining lessons

`add-course-content` with `product`, `type`, `title`, and `section` (the section id). It appends to the end of the section. In a mixed course the text lessons are already there from the draft, so a video planned for slot 2 lands last. Add the lessons, then fix the order once per section (next part).

| `type` | What to send |
|---|---|
| `text` | `description` is the whole lesson in HTML, up to 65,000 characters. Use it for lessons longer than the 4000-character draft limit. |
| `video` | `provider: "youtube"` or `"vimeo"` with `providerUrl`, plus the lesson `description`. `duration` in seconds when the creator knows it. A video they will upload in the dashboard: `status: "draft"` and a `description`, then put it on the to-do list. |
| `embed` | `description` is the embed code (Loom, Google Slides, a form). It holds no separate text, so say what the embed is in the lesson title. |
| `document` / `audio` | `status: "draft"` and a `description`. Then attach the file with `attach-media-from-url` (slot `lesson.document` or `lesson.audio`, `record` = the lesson id) and publish the lesson with `set-course-content-status`. The tool's own description says these need a dashboard upload; the attach step works for a public link or base64 file. Files only on the creator's computer go on the to-do list. |
| `section` | No `section` argument: sections sit at the top level and never inside each other. A section's `description` is a one or two sentence line on the stage. `release` works on sections only: `{mode: "after_days", days: 7}` or `{mode: "on_date", date: "YYYY-MM-DD"}`. Use it only when the creator asks for a drip. |

Set `isFreePreview: true` on the one or two preview lessons.

## Fix order and edit lessons

- `reorder-course-content`: `ids` with every id of that level exactly once, `level` = the section id, or empty for the top level. After adding non-text lessons, call it once per section that changed, with the full id list in outline order. One call per section beats several moves. Then read `get-course-outline` to confirm the order.
- `move-course-content`: `content`, `position` (0 is first), optional `section`. Use it to move one lesson into another section.
- `update-course-content`: only the fields you pass change. Two traps:
  - `resources` replaces the whole list and files left out are deleted. Read the lesson with `get-course-content` first and send the full list back.
  - Changing `type` away from video, document or audio deletes the old file.

If any call fails partway, run `get-course-outline` before retrying so a lesson that did get added isn't added twice.

## Attach images and files

`attach-media-from-url` takes exactly one of `url` (public, no sign-in, no redirect) or `base64` (up to 10 MB, with `filename`). It is the only upload tool. Some tool descriptions point to `create-video-upload`, `upload-media` or a `lesson.pending_file` slot; none of them exist, so ignore those lines. Videos are YouTube or Vimeo links, or a dashboard upload.

| What | `slot` | `record` |
|---|---|---|
| Course cover and gallery, up to 5, first is the cover | `product.image` | product id |
| A lesson's PDF or worksheet | `lesson.document` | lesson id |
| A lesson's audio | `lesson.audio` | lesson id |
| An extra download on any lesson (starter file, template) | `lesson.resource` | lesson id |

Links to outside tools (a Notion page, a Figma file) go in `update-course-content` `resources` as `{kind: "link", title, url}`, after reading the current list.

Google Drive and Dropbox share pages usually fail. Ask for a direct file link, or list the file as a dashboard upload.

## Publish lessons inside the draft

Sections and text lessons from `create-product-draft` are already published. What still needs this step is a lesson added with `status: "draft"`, once its video, file or embed is in.

`set-course-content-status` with `ids` and `status: "published"`. It is all or nothing: one lesson without its content and nothing changes. The error names only the first failing lesson ("Add a video before publishing this lesson"), so with several draft videos you would find them one call at a time. Before calling, read `get-course-outline` and send only ids with `complete: true`. A lesson shows only when its section is published. The product itself stays a draft until `set-product-status`.

## Report template

```
Draft course created: "<title>" at 7900 cents (USD 79.00). Not published.
4 sections, 16 lessons. Free previews: "Start here", "Your first wash".
Ready: 11 lessons published inside the draft (text lessons are published as soon as they're created).
Still to do in the dashboard:
1. Upload the 5 videos for section 2 (titles below)
2. Upload the worksheet PDF for "Plan your first painting"
3. Add a cover image, or send me a public link and I'll attach it
Next: say "publish it" when you're ready, or I can write the filming scripts.
```

## Publishing the product

Only when the creator asks. Confirm once: "This puts the course on your store for sale at 7900 cents (USD 79.00). Go ahead?" Then `set-product-status` with `published`, or `unlisted` for sale by link only. Then `share-store-link` with `productId` (and `channel` if they said where they'll post), and give them the link and share links it returns.
