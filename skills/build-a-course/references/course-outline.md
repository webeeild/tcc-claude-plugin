# Course outline: sizing, naming and lesson text

## Contents
- Build it backwards
- Sizing
- Naming sections and lessons
- Choosing lesson types
- Free previews and drip release
- Lesson descriptions
- Text lessons
- Worked example
- Outline self-check

## Build it backwards

Start from the one thing a student can do at the end ("paint a finished A4 landscape", "send a client a priced proposal"). Then ask what they must be able to do just before that, and before that, until you reach where a beginner starts. Each step back is a candidate section. Each skill inside a step is a candidate lesson.

Cut anything that doesn't move the student toward the end result. Background, history and the creator's story go in one short "Start here" lesson or on the sales page, not in their own section.

## Sizing

| Course | Sections | Lessons | Total video |
|---|---|---|---|
| Mini course (one skill) | 1 to 3 | 4 to 10 | 30 to 90 minutes |
| Standard first course | 3 to 6 | 12 to 25 | 2 to 5 hours |
| Deep course | 5 to 8 | 25 to 40 | 5 to 10 hours |

- Video lessons run 3 to 12 minutes. Split longer recordings at natural breaks and name each part by what it covers.
- A section holds 3 to 8 lessons. A section of one lesson should merge with a neighbour. A section of 12 should split.
- More than 40 lessons usually means two courses. Suggest a beginner course and a follow-on.
- `create-product-draft` takes up to 6 sections of 8 text lessons. Anything beyond that, or any video, document or audio lesson, is added afterwards with `add-course-content`.

## Naming sections and lessons

Sections are stages the student moves through. Lessons are tasks or single ideas, phrased as what the student does.

| Weak | Better |
|---|---|
| Module 1: Introduction | Start here |
| Theory | Why washes go muddy |
| Lesson 3: Colour theory | Mix a sky that doesn't go muddy |
| Tools and materials | Buy three brushes and stop there |
| Advanced techniques | Layer a second wash without lifting the first |
| Conclusion | Paint your finished landscape |
| Pricing strategies | Price your first commission without guessing |

Rules:
- Sentence case. No numbering in titles: the store numbers lessons itself.
- No "Ultimate", "Masterclass" or "Secrets" unless that is the creator's own brand.
- Keep lesson titles under about 60 characters so they fit on a phone.
- Use the creator's words for things. If they call it a "sketchbook habit", so does the outline.

## Choosing lesson types

| The creator has | Lesson type | Notes |
|---|---|---|
| A video on YouTube or Vimeo | `video` with `provider` and `providerUrl` | Tell them an unlisted YouTube video can be watched by anyone with the link. For paid lessons, an upload in the dashboard keeps it inside the store. |
| A recording on their computer | `video`, `status: "draft"` | They upload it in the dashboard. List it in the report. |
| Notes, a written method, a checklist | `text` | The lesson is the HTML. |
| A PDF, worksheet or slide export | `document`, `status: "draft"`, then `attach-media-from-url` slot `lesson.document` | Base64 up to 10 MB, larger by public link. |
| A podcast episode or voice memo | `audio`, then slot `lesson.audio` | |
| A Loom, Google Slides deck or form | `embed`, `description` = the embed code | |
| Extra templates for a lesson | `lesson.resource` files or `resources` links on any lesson | |

When the creator has nothing recorded yet, write the full outline anyway, make each planned video a draft video lesson with its description, and give them the list as a recording plan.

## Free previews and drip release

- Mark one or two lessons `isFreePreview: true`. Good picks: "Start here" plus the lesson with the single most useful idea. A preview should teach something real; a trailer is not enough.
- Locked lessons still show their titles on the sales page, so titles sell the course.
- Drip release (`release` on a section) suits cohort-style courses or habits that need time between steps. Default to everything open at once unless the creator asks. Free previews are always open.

## Lesson descriptions

Every video, document and audio lesson gets a `description` of two or three sentences:
1. What the student does or sees in this lesson.
2. What they need (materials, a file, a previous lesson).
3. Optional: what to do right after.

Examples:
- Weak: "In this lesson we will delve into the fundamentals of colour mixing."
- Better: "Mix three skies from the same two blues and see why the third one goes grey. Have your palette and a scrap sheet ready. Paint one sky before moving on."
- Weak: "Download this valuable resource to enhance your learning."
- Better: "A one-page checklist of the 12 things to check before you send a proposal. Print it or keep it open next to your draft."

## Text lessons

A text lesson is the whole lesson, so write it like one:
- Open with what the student will have done by the end.
- Short paragraphs, h2 and h3 for steps, a numbered list for anything done in order.
- One worked example with real numbers or a real piece of work.
- End with a single task: "Before the next lesson, write your three package names."
- No recap paragraph at the end.

Draft lessons in `create-product-draft` are capped at 4000 characters. For longer ones, put a short version in the draft and replace it with `update-course-content` `description` (up to 65,000 characters), or add the lesson later with `add-course-content`.

## Worked example

Input from the creator: "I teach freelance designers how to price their work. I have 6 YouTube videos and a pricing spreadsheet."

Outline shown for approval:

```
Price your design work with confidence
For freelance designers who quote by feel and undercharge.
Suggested price: 4900 cents (USD 49.00). Tell me if you had a different number in mind.

1. Start here
   - What you'll have by the end (text, free preview)
2. Know your numbers
   - Work out your real hourly cost (video, YouTube #1)
   - Count the hours you never bill (video, YouTube #2)
   - Fill in the pricing sheet (document: your spreadsheet)
3. Build your packages
   - Turn hours into three packages (video, YouTube #3)
   - Name and describe each package (text)
   - Price a logo project, start to finish (video, YouTube #4, free preview)
4. Send the quote
   - Write a proposal clients can say yes to (video, YouTube #5)
   - Answer "can you do it cheaper?" (video, YouTube #6)
   - Your proposal checklist (text)

To upload or send me: the pricing spreadsheet (a public link or the file), a cover image.
Assumptions to check: the audience is beginners; the six videos stay on YouTube.
```

## Outline self-check

Before showing the outline, check:
- [ ] The course title names the result, not just the topic.
- [ ] Every section is a stage; every lesson starts with a verb or names a concrete thing.
- [ ] No section has one lesson or more than 8.
- [ ] Every lesson has a type, and every non-text lesson has its source or is on the to-do list.
- [ ] One or two free previews, each teaching something real.
- [ ] Nothing in the outline claims a result, credential or number the creator did not give.
- [ ] Assumptions are marked.
