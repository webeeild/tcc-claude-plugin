# Course outline: result, structure and lesson descriptions

## Contents
- Start from the student's result
- Build it backwards
- Sizing
- Naming sections and lessons
- Choosing lesson types
- Free previews and drip release
- Lesson descriptions the tools store
- Text lessons
- Small tasks that add up to the project
- Worked example
- Outline self-check

## Start from the student's result

Write one sentence before anything else: "By the end, a student can ___." It has to name something they make or do that someone else could see: "paint a finished A4 landscape", "send a client a priced proposal", "run a 30-minute sourdough schedule without a recipe". "Understand colour theory" is not a result, because nobody can check it.

That sentence does three jobs. It becomes the course title or subtitle, it decides what gets cut, and it becomes the student project (`student-project.md`). If the creator can't say it, ask: "What does a student show you at the end that they couldn't show you before?"

## Build it backwards

From the result, ask what the student must be able to do just before it, and before that, until you reach where a beginner starts. Each step back is a candidate section. Each skill inside a step is a candidate lesson.

Cut anything that doesn't move the student toward the result. Background, history and the creator's story go in one short "Start here" lesson or on the sales page, not in their own section.

Two habits from courses people finish:
- **Plan before building.** If students usually fail because they start making before they know what they want, the first real section is done on paper: a plan, a shot list, a menu, a page map. It produces something they carry into later sections.
- **Teach what lasts.** Where a tool changes often, teach why a step comes first and how to decide between two options, then show where the buttons are today. A course about where the buttons are goes stale fast.

Use the creator's answers from the interview: the mistake they see most often deserves its own lesson, and the question they get asked most is usually the best free preview.

## Sizing

| Course | Sections | Lessons | Total video |
|---|---|---|---|
| Mini course (one skill) | 1 to 3 | 4 to 10 | 30 to 90 minutes |
| Standard first course | 3 to 6 | 12 to 25 | 2 to 5 hours |
| Deep course | 5 to 8 | 25 to 40 | 5 to 10 hours |

- Video lessons run 3 to 12 minutes. Split longer recordings at natural breaks and name each part by what it covers.
- Pick the row first; it sets the number of sections. A mini course with 2 sections of 3 lessons is a normal shape.
- A section holds 3 to 8 lessons. One lesson alone merges with a neighbour; twelve should split.
- More than 40 lessons usually means two courses: a beginner course and a follow-on.
- `create-product-draft` takes up to 6 sections of 8 text lessons. Everything else is added with `add-course-content`.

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

Rules:
- Sentence case. No numbers in titles: the store numbers lessons itself. Use numbers like 2.3 only in scripts and to-do lists.
- A title states what happens. It doesn't command the viewer, tease, or turn on a clever contrast. "Seven things wrong with this page" is fine; "Watch it fail, then fix it with me" is bait.
- No "Ultimate", "Masterclass" or "Secrets" unless that is the creator's own brand.
- Under about 60 characters so they fit on a phone.
- The creator's words for things. If they call it a "sketchbook habit", so does the outline.

## Choosing lesson types

| The creator has | Lesson type | Notes |
|---|---|---|
| A video on YouTube or Vimeo | `video` with `provider` and `providerUrl` | An unlisted YouTube video can be watched by anyone with the link. For paid lessons, a dashboard upload keeps it inside the store. |
| A recording on their computer | `video`, `status: "draft"` | Uploaded in the dashboard. On the to-do list. |
| Notes, a written method, a checklist | `text` | The lesson is the HTML. |
| A PDF, worksheet or slide export | `document`, `status: "draft"`, then slot `lesson.document` | |
| A podcast episode or voice memo | `audio`, then slot `lesson.audio` | |
| A Loom, Google Slides deck or form | `embed`, `description` = the embed code | |
| Starter files or templates | `lesson.resource` files, or `resources` links | |

When nothing is recorded yet, write the full outline anyway, make each planned video a draft video lesson with its description, and hand the list over as a recording plan. Offer scripts (`lesson-scripts.md`).

## Free previews and drip release

- One or two lessons with `isFreePreview: true`: "Start here" plus the lesson with the single most useful idea. A preview should teach something real.
- Locked lessons still show their titles on the sales page, so titles sell the course.
- Drip release (`release` on a section) suits cohort-style courses or habits that need days between steps. Default to everything open at once.

## Lesson descriptions the tools store

Video, document and audio lessons get a `description` the student reads under the lesson. Write it as the outline is written, so the creator approves it with the outline and it goes straight into `add-course-content` or `update-course-content`.

A text lesson has no separate description: its `body_html` (or `description` when added later) is the whole lesson, written as in "Text lessons" below. An embed's `description` is the embed code.

Shape, about 40 to 100 words, in HTML:

```html
<p>[One or two sentences: the situation the student is in, or the question they are asking. Not the title again.]</p>
<p><strong>In this lesson:</strong></p>
<ul>
<li>[A concrete thing they do or see]</li>
<li>[Another]</li>
<li>[Optional third]</li>
</ul>
<p>[What they need, and the small task before the next lesson.]</p>
```

Rules:
- Open on the student's situation or question, never "In this lesson we will…".
- Bullets name things, not abilities: "Mix three skies from two blues", not "Master colour mixing".
- A number beats an adjective: "12 checks", "under 10 minutes".
- End with the task or the file to open, never a summary.
- Section descriptions are one or two sentences on what the stage gets the student to.

Example:
- Weak: "In this lesson we will explore the fundamentals of colour mixing."
- Better:
```html
<p>Your sky looked blue on the palette and grey on the paper. Here's why.</p>
<p><strong>In this lesson:</strong></p>
<ul>
<li>Mix three skies from the same two blues</li>
<li>See the moment the third one turns grey</li>
</ul>
<p>Have your palette and a scrap sheet ready. Paint one sky before the next lesson.</p>
```

## Text lessons

A text lesson is the whole lesson, so write it like one:
- Open with what the student will have done by the end.
- Short paragraphs, h2 and h3 for steps, a numbered list for anything done in order.
- One worked example with real numbers or a real piece of the creator's work.
- End with one small task. No recap paragraph.

Draft lessons in `create-product-draft` are capped at 4000 characters. For longer ones, put a short version in the draft and replace it with `update-course-content` `description` (up to 65,000), or add the lesson later with `add-course-content`.

## Small tasks that add up to the project

Each lesson ends with a small task. Plan them so the output of one is the input of a later one, and the last section asks the student to do the whole thing again on their own: that is the student project. Write the chain as one line under the outline, for example: "price sheet (2.3) → three packages (3.1) → package page (3.2) → priced quote (4.1) → project: quote a real client". If a task feeds nothing, cut it or point it at the project.

## Worked example

Input from the creator: "I teach freelance designers how to price their work. I have 6 YouTube videos and a pricing spreadsheet."

```
Price your design work without guessing
Result: a student sends a real client a priced, three-package quote.
For freelance designers who quote by feel and undercharge.
Suggested price: 4900 cents (USD 49.00). Tell me if you had a different number in mind.

1. Start here
   - What you'll send by the end (text, free preview)
2. Know your numbers
   - Work out your real hourly cost (video, YouTube #1)
     "You charge USD 40 an hour and still end the month short. We find the number your rate has to beat. Task: fill in row 1 of the price sheet."
   - Count the hours you never bill (video, YouTube #2)
   - Fill in the pricing sheet (document: your spreadsheet)
3. Build your packages
   - Turn hours into three packages (video, YouTube #3)
   - Name and describe each package (text)
   - Price a logo project, start to finish (video, YouTube #4, free preview)
4. Send the quote
   - Write a proposal clients can say yes to (video, YouTube #5)
   - Answer "can you do it cheaper?" (video, YouTube #6)
   - Your project: quote a real client (text, with the proposal template)

Task chain: price sheet → packages → package descriptions → proposal → project.
To record or send me: the pricing spreadsheet, a proposal template if you have one, a cover image.
Assumptions to check: the audience is beginners; the six videos stay on YouTube.
```

In the approved outline every lesson carries its full HTML description; the example shows one to keep it short.

## Outline self-check

- [ ] The result sentence names something a student makes or does that someone could see.
- [ ] The title names the result, not just the topic.
- [ ] Every section is a stage; every lesson starts with a verb or names a concrete thing.
- [ ] No section has one lesson or more than 8.
- [ ] Every lesson has a type, and every non-text lesson has its source or is on the to-do list.
- [ ] Every video, document and audio lesson has a description in the shape above, ending with a task. Text lessons have their full body.
- [ ] The tasks chain into the student project, which is the last lesson.
- [ ] One or two free previews, each teaching something real.
- [ ] Nothing claims a result, credential or number the creator didn't give.
- [ ] Assumptions are marked.
