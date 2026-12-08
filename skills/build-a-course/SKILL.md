---
name: build-a-course
description: Turns a topic, notes or a rough outline into a draft online course on The Creators Company store, with an outcome-first outline, sections and lessons in order, lesson text, a suggested price in cents, sales copy and a list of the videos and files the creator still has to upload. Use when the user wants to create a course, make a course from my notes, outline a course, plan modules and lessons, write a curriculum or lesson plan, turn a workshop or YouTube series into a paid course, add lessons to an existing course, or asks what to charge for a course.
---

# Build a course

This skill takes a creator from "I want to teach X" to a draft course in their store: outline, product, sections, lessons, price and sales copy. Everything stays a draft until the creator says to publish.

All tools named here belong to The Creators Company connector. If those tools are not available, tell the person to connect The Creators Company connector (on the plugin's page under Connectors, or in their Claude settings) and stop. Don't pretend to create anything.

Related skills, used instead of repeating their rules here:
- `write-like-a-person` for every line of sales copy, lesson text and FAQ.
- `sell-a-product` for launch pricing, discounts and sharing once the course exists.
- `design-a-storefront` for the course sales page layout and the store look.
- `launch-my-store` when the store itself is not set up yet.
- `run-my-community` when the course belongs in a community classroom.
- `weekly-store-check-in` for how the course sells after launch.

## Ground rules

- **Money is in cents.** 7900 is USD 79.00. Always say both: "7900 cents (USD 79.00)".
- **Ask before any price change.** Before `update-product` with a new `price` or `salesPrice` on an existing product, say the old and new amounts and wait for a yes. Setting the price on a brand-new draft is part of the plan the creator already approved in step 3.
- **Discounts of 50% or more need a yes first.** Discounts are created in the dashboard. See `sell-a-product`.
- **Deleting a lesson or section** (`delete-course-content`) goes through a confirmation form. If the app can't show one, the call is refused and nothing runs: tell the person what you meant to delete and that they can do it in the dashboard. Buyers lose access to deleted lessons, so prefer setting a lesson to draft.
- **Claude cannot upload videos.** Video lessons take a YouTube or Vimeo link. Video uploads to the store's own player happen in the dashboard.
- **Never invent.** No student counts, results, ratings, testimonials or credentials the creator did not give you. On a TCC store a course is a one-time payment: never write "per month", "payment plan", "3 payments of" or "bundle".
- **A refusal is final.** Tell the person and don't retry the same call. An answer asking which store, or asking for confirmation, is not a refusal: ask the person, then call again.

## Workflow

Copy this checklist and tick it off as you go:

```
- [ ] 1. Pick the store and check permissions
- [ ] 2. Interview the creator (only what's missing)
- [ ] 3. Write the outline and get a yes
- [ ] 4. Create the draft product
- [ ] 5. Add the remaining lessons in order
- [ ] 6. Attach images and files
- [ ] 7. Write the sales copy
- [ ] 8. Check the course and report what's left
- [ ] 9. Publish only when asked
```

### 1. Pick the store

- If the person has more than one store or you are not sure which one, call `list-stores`. Use a store only when the person names it or there is just one. Never choose one because a name in the data suggests it.
- Skip any store with `available: false`, and tell the person why. A store with `read_only: true` can't take new products.
- Pass the store's name or address as `store` on every later call.
- If the course already exists, call `list-products` (filter by type if needed) and then `get-course-outline` with `product` before changing anything.

### 2. Interview the creator

Ask only for what you can't work out from what they gave you. Group the questions in one message. The four that matter most:

1. **Who is it for, and where are they starting from?** ("Total beginners who have never held a brush" is useful. "Anyone interested in art" is not.)
2. **What can a student do at the end?** One concrete result. This becomes the headline and the last section.
3. **What exists already?** Recorded videos, YouTube or Vimeo links, slides, PDFs, worksheets, notes. This decides lesson types.
4. **Price in mind?** If none, you will suggest one in step 3.

Decide on your own: section and lesson names, lesson order, which lessons are free previews, lesson types for material that already exists, the SEO title and description. Ask the creator about: anything factual about them (years of experience, results, credentials), the price, the refund policy if they have none set, and anything you would otherwise have to guess.

If they give only a topic and want you to go ahead, write a first outline from the topic and mark every assumption in it so they can correct you.

### 3. Write the outline and get a yes

Read `references/course-outline.md` before writing the outline. It covers sizing, naming, lesson types and examples.

What good looks like:
- The course is built backwards from the end result. Each section is a stage on the way there, and each lesson is one task or idea a student can finish in one sitting.
- 3 to 6 sections, 3 to 8 lessons each. A first course of 12 to 25 lessons is plenty. If the outline runs past 40 lessons, suggest splitting it into two products.
- Video lessons of 3 to 12 minutes. A 40-minute recording becomes three or four lessons.
- Lesson titles say what the student does: "Mix a sky that doesn't go muddy", not "Lesson 3: Colour theory".
- One or two free preview lessons: the first lesson, or the one with the best single idea.

Common mistakes to catch:
- A long "Introduction" section with welcome, about me and course overview as three lessons. Merge them into one short "Start here" lesson.
- Sections named after topics ("Theory", "Tools") instead of stages ("Your first wash").
- Every lesson the same length on paper while the real material is uneven.
- A last section that just "wraps up". End on the student making the final thing.

Show the outline as a plain list: section titles, lesson titles, the lesson type of each, which ones are free previews, and the suggested price in cents and currency. Add one line on what the creator must record or upload. Wait for a yes or edits before creating anything.

For pricing, read `references/pricing.md`.

### 4. Create the draft product

1. Call `list-product-categories` and pick a **subcategory** id (a child, not a parent).
2. Optionally call `list-product-templates` with `sells: ["courses"]` and use the `mini_course` draft as a starting shape. Its sample copy is generic: rewrite every line. If you used it, pass `template`.
3. Call `create-product-draft` with:
   - `type: "course"`, `title` (up to 120 characters),
   - `price_cents` (or `free: true`),
   - `category_id`,
   - `description_html`: a short first version, up to 4000 characters, with h3 headings, paragraphs and lists only. The full sales copy comes in step 7.
   - `seo_title` (up to 60 characters) and `seo_description` (up to 160 characters), plain sentences with the main keyword,
   - `sections`: up to 6 sections of up to 8 **text** lessons, each `{title, lessons: [{title, body_html}]}`, with `body_html` up to 4000 characters.

`create-product-draft` has no status field: the product is always a draft. It only makes text lessons. For a video, document or audio lesson, add a short text placeholder here only if the outline has nothing else in that section; otherwise leave those lessons for step 5.

Keep the product id from the result. Call `get-course-outline` with `product` to get the section and lesson ids.

### 5. Add the remaining lessons in order

Use `add-course-content` with `product`, `type`, `title`, and `section` (the section id) for each lesson that wasn't in the draft. It appends to the end of the section, so add lessons in their final order.

By type:
- `text`: `description` is the full lesson in HTML (up to 65,000 characters). Use this for lessons longer than the 4000-character draft limit.
- `video`: `provider: "youtube"` or `"vimeo"` with `providerUrl`. Set `duration` in seconds when the creator tells you. For a video they will upload in the dashboard, add it with `status: "draft"` and a `description`, and put it on the to-do list.
- `embed`: `description` is the embed code (a Loom, Google Slides or Typeform embed, for example).
- `document` or `audio`: add with `status: "draft"`, then attach the file in step 6.
- `section`: a new section at the top level (no `section` argument). Sections never go inside sections. `release` works on sections only: `{mode: "after_days", days: 7}` or `{mode: "on_date", date: "YYYY-MM-DD"}` for a drip schedule. Use it only when the creator asks for one.
- `isFreePreview: true` on the one or two preview lessons.

Write a `description` for every video, document and audio lesson too: two or three sentences on what the student does in it and what they need. Lesson-description patterns are in `references/course-outline.md`.

To fix order later, use `move-course-content` (`content`, `position` from 0, optional `section`) or `reorder-course-content` (`ids` with every id of that level once, `level` = the section id or empty for the top). To change a lesson, use `update-course-content`: only the fields you pass change. Two traps:
- `resources` replaces the whole list, and files left out are deleted. Read the lesson with `get-course-content` first and send the full list back.
- Changing `type` away from video, document or audio deletes the old file.

If a call fails partway, run `get-course-outline` before retrying, so a lesson that did get added is not added twice.

### 6. Attach images and files

`attach-media-from-url` takes a public link (no sign-in, no redirect) or base64 up to 10 MB:
- Course cover and gallery: `slot: "product.image"`, `record` = product id. Up to 5; the first is the cover.
- A lesson's PDF or worksheet: `slot: "lesson.document"`, `record` = lesson id.
- A lesson's audio: `slot: "lesson.audio"`, `record` = lesson id.
- An extra download on any lesson: `slot: "lesson.resource"`, `record` = lesson id.

Links to outside tools (a Notion page, a Figma file) go in `update-course-content` `resources` as `{kind: "link", title, url}`.

If the creator has the file only on their computer and can't share a link, list it as a dashboard upload.

### 7. Write the sales copy

Follow `write-like-a-person` for every line. The product description is HTML, set with `update-product` (`product`, `description`, `seoTitle` up to 70, `seoDescription` up to 170). Order:

1. The problem as the buyer would describe it, in one or two sentences.
2. What the course is: number of lessons, total time, format.
3. What they will be able to do: three to six outcomes, each starting with a verb.
4. Who it is for, and who it is not for.
5. What happens after buying: access, device, how lessons unlock.
6. A short FAQ (time needed, level, access, refunds). Take the refund answer from `get-store-policy` with `type: "refund"` and the store's `locale`. Don't make one up.

The course sales page layout belongs to `design-a-storefront`. The outline element on that page reads the course directly, so good lesson titles do double duty as sales copy.

Show the copy to the creator before saving it, unless they asked you to go ahead.

### 8. Check the course and report

1. Call `get-course-outline` again. Check the order, the free previews, and which lessons lack content.
2. Publish the sections and lessons that are ready with `set-course-content-status` (`ids`, `status: "published"`). It is all or nothing: if one lesson lacks its content, nothing changes. Leave unfinished lessons out of the list. A lesson shows only when its section is published.
3. Reread every title and description against `write-like-a-person`. Fix sentences, not single words.
4. Report to the creator in this shape:

```
Draft course created: "<title>" at 7900 cents (USD 79.00). Not published.
4 sections, 16 lessons. Free previews: "Start here", "Your first wash".
Ready: 11 lessons published inside the draft.
Still to do in the dashboard:
- Upload the 5 videos for lessons 2.1–2.5 (titles listed below)
- Upload the worksheet PDF for "Plan your first painting"
- Add a cover image (or send me a public link and I'll attach it)
Next: say "publish it" when you're ready, or ask me to work on the sales page.
```

### 9. Publish only when asked

When the creator says to publish, confirm once ("This puts the course on your store for sale at 7900 cents, USD 79.00. Go ahead?"), then call `set-product-status` with `status: "published"` (or `"unlisted"` for sale by link only). After that, call `share-store-link` with `productId` and give them the link and the share links it returns. Launch plans, discount codes and posts belong to `sell-a-product`.

## Editing an existing course

- Always start with `get-course-outline`. Never rebuild a course to change part of it.
- To retire a lesson students might still use, set it to draft with `set-course-content-status` rather than deleting it.
- A new title on the product keeps its address (slug).
- Before changing the price of a course that is already selling, say the old and new price in cents and currency and wait for a yes. Mention that existing buyers are not affected.
