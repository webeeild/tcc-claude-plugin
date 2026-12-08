---
name: build-a-course
description: Turns a topic, notes or a rough outline into a draft online course on The Creators Company store, built backwards from the student's result. Writes the outline with lesson descriptions, sections and lessons in order, filming scripts, a student project, a suggested price in cents and a list of what the creator still has to record or upload. Use when the user wants to create or outline a course, plan modules and lessons, write lesson scripts or a curriculum, turn a workshop or YouTube series into a paid course, or add lessons to an existing course.
---

# Build a course

Take a creator from "I want to teach X" to a draft course in their store: outline, lessons, scripts, a student project, a price and sales copy. Everything stays a draft until the creator says to publish.

Every tool named here belongs to The Creators Company connector. If those tools are missing, tell the person to connect it (the plugin's page under Connectors) and stop.

Hand off instead of repeating rules: `write-like-a-person` for every sentence a student or buyer reads; `sell-a-product` for the sales page and objections; `plan-a-launch` for the launch, its offer and any launch discount; `design-a-storefront` for the page layout (its edits stay drafts until the creator publishes the theme); `run-my-community` for a community classroom.

## Ground rules

- **Money is in cents.** 7900 is USD 79.00. Always say both.
- **Ask before any price change.** Before `update-product` with `price` or `salesPrice`, say the old and new amounts and wait for a yes. The price on a new draft is part of the approved outline.
- **Discounts of 50% or more need a yes first.**
- **Deletes go through the confirmation form.** If `delete-course-content` is refused, say what you meant to delete and point to the dashboard. Prefer setting a lesson to draft; buyers lose deleted lessons.
- **Claude can't upload videos.** Video lessons take a YouTube or Vimeo link; uploads happen in the dashboard.
- **Never invent** student counts, results, ratings, testimonials, credentials or stories. A script with a gap says so.
- **One-time payments only.** Never "per month", "payment plan" or "bundle".
- **A refusal is final.** A question about which store, or a request for confirmation, is not a refusal: ask, then call again.

## Workflow

```
- [ ] 1. Pick the store
- [ ] 2. Interview the creator
- [ ] 3. Outline with lesson descriptions, get a yes
- [ ] 4. Create the draft and add lessons
- [ ] 5. Attach files and images
- [ ] 6. Scripts and student project (when wanted)
- [ ] 7. Sales copy
- [ ] 8. Check and report
- [ ] 9. Publish only when asked
```

### 1. Pick the store

`list-stores` when there are several or you aren't sure. Skip `available: false` and say why; `read_only: true` can't take products. Pass `store` on every call. For an existing course: `list-products`, then `get-course-outline` before any change.

### 2. Interview the creator

One message, only what you can't work out:
1. Who is it for, and where do they start?
2. What can a student do at the end? One result someone could see.
3. What exists already: videos, links, slides, PDFs, notes?
4. A price in mind?
5. The mistake students make most, and the question they ask most.

Keep their answers in their words. If they give only a topic, outline from it and mark every assumption.

### 3. Outline with lesson descriptions

Read `references/course-outline.md`. Build backwards from the result: the last lesson is the student project, each section a stage, each lesson one idea or task. Size it from the table in `references/course-outline.md`: a mini course has 1 to 3 sections, a standard course 3 to 6. Sections hold 3 to 8 lessons, videos run 3 to 12 minutes.

Each lesson carries what the tools store: title, type, free preview or not. Video, document and audio lessons get a `description` in HTML (the student's situation, what they do, the small task at the end). A text lesson has no separate description: its `body_html` is the whole lesson. Show the outline with the suggested price (`references/pricing.md`) and what the creator must record or upload. Wait for a yes.

### 4. Create the draft and add lessons

Follow `references/building-in-the-store.md`. In short:

1. `list-product-categories`. Skip `list-product-templates` when the outline is approved; use it only when the creator has no structure at all.
2. `create-product-draft` with `type: "course"`, the price and up to 6 sections of 8 text lessons. Its sections and text lessons arrive already published inside the draft product. Students still see nothing until the product is published.
3. The reply may hold only the dashboard link. Take the product id from the end of that link (`.../products/<id>`), or from `list-products` with `search` set to the title.
4. `get-course-outline` for the section and lesson ids.
5. `update-course-content` for what the draft tool can't carry: `isFreePreview` on the preview lessons, each section's `description`, and `release` if the creator asked for a drip.
6. `add-course-content` for each video, embed, document and audio lesson, with its `description`. It appends to the end of the section, so these land after the text lessons.
7. `reorder-course-content` once per section that got new lessons, with every id of that section in outline order. Then read `get-course-outline` to confirm.

After a failed call, read the outline before retrying.

### 5. Attach files and images

`attach-media-from-url`, public link or base64 up to 10 MB: `product.image` (up to 5, first is the cover), `lesson.document`, `lesson.audio`, `lesson.resource`. A document or audio lesson is added as a draft first, then its file goes to `lesson.document` or `lesson.audio` with the lesson id as `record`, then the lesson is published with `set-course-content-status`. Some tool descriptions mention `create-video-upload`, `upload-media` or a `lesson.pending_file` slot: those don't exist here, so use `attach-media-from-url`. Files only on the creator's computer go on the to-do list.

### 6. Scripts and student project

Offer once the outline is approved:
- **Filming scripts** per video lesson: `references/lesson-scripts.md`. Hook in the first 15 seconds, one idea, a small task at the end. Only the publish description goes into the store.
- **The student project**: `references/student-project.md`. A brief that proves the result, stored as the last lesson with starter files.

For long courses, write one section, get the style approved, then continue.

### 7. Sales copy

The course already exists, so follow `sell-a-product`'s branch for an existing product: use the page order in its `references/sales-page.md`, saved with `update-product` (`description`, `seoTitle` up to 70, `seoDescription` up to 170). Refund terms come from `get-store-policy` with `type: "refund"` and `locale` (`en` or `ar`, the course language). Show it before saving unless told to go ahead.

### 8. Check and report

`get-course-outline` again: order, previews, lessons without content. Lessons from `create-product-draft` are already published. Lessons added as drafts get published with `set-course-content-status` once their video or file is in. It is all or nothing and its error names only the first failing lesson, so send only ids that show `complete: true` in the outline. Reread every title and description against `write-like-a-person`. Report with the template in `references/building-in-the-store.md`, ending with one next step.

### 9. Publish only when asked

Confirm once with the price, then `set-product-status` with `published` (or `unlisted` for sale by link), then `share-store-link` with `productId`.

## Editing an existing course

Start with `get-course-outline`; never rebuild to change part of it. Retire lessons by setting them to draft. Before changing the price of a course that is selling, say both prices and wait; existing buyers are not affected.
