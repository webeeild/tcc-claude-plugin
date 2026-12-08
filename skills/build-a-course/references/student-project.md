# The student project

The project is where a student proves the course's result to themselves. It is the last lesson, it reuses the small tasks from earlier lessons, and it is judged by checks the student can run alone. A course with a good project gets finished more often and earns better reviews, because the student leaves holding something they made.

Write the brief per `write-like-a-person`, in the course language.

## Contents
- What the project must do
- Choosing the project
- The brief, section by section
- Storing it in the store
- Worked example
- Project check

## What the project must do

- **Prove the result sentence.** If the course promises "send a client a priced, three-package quote", the project is sending one. Not a quiz, not a reflection essay.
- **Reuse the earlier tasks.** The price sheet from 2.3, the packages from 3.1. The student never starts from nothing.
- **Fit in a few hours.** A mini course: under an hour. A standard course: one to three sittings.
- **Have checks, not a model answer.** The student judges their work by tests they run, not by whether it looks like the creator's.

## Choosing the project

Ask the creator: "What would you want a student to show you at the end?" Then pick one of three forms:

| Form | When | Example |
|---|---|---|
| Real work | The student has a real case | Quote a real client; paint the view from your window |
| Practice scenario | Real work isn't possible yet | A made-up café that needs a menu; a sample client with a brief |
| Personal version | The course changes the student's own life or habit | Your own 30-day sourdough schedule |

A practice scenario is fiction and says so: a named café or client the student works for, with enough detail to make decisions. Never present it as a real customer or a real result. Real work is the better proof; offer the scenario as the fallback.

## The brief, section by section

Keep it to one page for a mini course, two for a larger one. Use these sections in this order:

1. **What you'll make.** One or two sentences naming the finished thing, and the result it proves.
2. **The situation.** For real work: who the student is making it for, and how to pick them. For a scenario: the client, their business, what they need and by when, and one line in the client's own words ("I need people to see the prices before they walk in"). Every number in a scenario is clearly part of the scenario.
3. **What you start with.** The earlier tasks and files this uses, by lesson: "your price sheet (2.3)", "your three packages (3.1)". Starter files attached to this lesson.
4. **What to hand in.** The exact pieces: "one PDF quote with three packages and a cover email". Counts, formats, sizes.
5. **The limits.** What they may not do or use. Limits make the project test the skills: "no hourly rate anywhere on the quote", "two colours only".
6. **Steps.** Short numbered steps, each pointing back to the lesson that teaches it. A student who gets stuck knows where to look.
7. **Check your work.** Four to eight checks the student runs alone, each answerable with yes or no in under a minute: "Read the quote aloud: does each package say what the client gets, before the price?" These are the course's tests in one place; reuse the ones lessons already taught.
8. **Share it.** Only what exists: if the store has a community, where to post it (use `run-my-community` to set up a category for projects). If the creator gives feedback, how and when, only as they confirm. Otherwise leave this out.
9. **What's yours to decide.** One line: the requirements are fixed, the style and choices are theirs. The creator's example is a reference, not a template to copy.

Things a brief never contains: a promised result ("you'll land your first client"), a grade or certificate that doesn't exist, feedback the creator hasn't agreed to give, or a fake student's finished project shown as real.

## Storing it in the store

- Add it as the last lesson of the last section: `add-course-content` with `type: "text"`, a title that names the thing ("Your project: quote a real client"), and the brief as `description` HTML (h2 or h3 per brief section, numbered lists for steps, a list for checks).
- Attach starter files and a blank template with `attach-media-from-url`, slot `lesson.resource`, record = the lesson id. A worked example from the creator goes the same way, labelled as their example.
- If the checks also exist as a printable checklist, attach it as a resource too; students keep it.
- A video walkthrough of the brief is optional: add a short `video` lesson just before it, and script it with `lesson-scripts.md`.
- Don't make the project a free preview. Do mention it on the sales page ("You finish by sending a real quote") because it tells the buyer what they'll have.

## Worked example

For the pricing course in `course-outline.md`:

```html
<h3>What you'll make</h3>
<p>A three-package quote for a real client, sent with a short cover email. It's the proof you can price without guessing.</p>
<h3>The situation</h3>
<p>Pick a client you're talking to now, or one from the last six months you'd quote differently today. No client yet? Use the practice brief attached below: a made-up bakery that needs a logo and a menu, and wants "something nice, not too expensive".</p>
<h3>What you start with</h3>
<ul>
<li>Your floor price from the price sheet (lesson 2.1)</li>
<li>Your three packages and their descriptions (lessons 3.1 and 3.2)</li>
<li>The proposal template attached to this lesson</li>
</ul>
<h3>What to hand in</h3>
<p>One PDF quote, one page, three packages. One cover email of five sentences or fewer.</p>
<h3>The limits</h3>
<ul>
<li>No hourly rate anywhere on the quote.</li>
<li>No package below your floor price.</li>
</ul>
<h3>Steps</h3>
<ol>
<li>Write the client's problem in one sentence, in their words (lesson 4.1).</li>
<li>Fit your three packages to it. Change names and contents, not your floor (lesson 3.1).</li>
<li>Fill in the template and export a PDF.</li>
<li>Write the cover email.</li>
</ol>
<h3>Check your work</h3>
<ul>
<li>Is every package above your floor price?</li>
<li>Does each package say what the client gets before it says the price?</li>
<li>Could the client pick one without asking you a question?</li>
<li>Read the email aloud. Is it five sentences or fewer?</li>
</ul>
<h3>What's yours to decide</h3>
<p>The packages, the names and the look are yours. The quote attached as my example is there to compare, not to copy.</p>
```

## Project check

- [ ] It proves the result sentence of the course.
- [ ] It reuses at least two earlier tasks, named by lesson.
- [ ] Hand-in pieces have counts and formats.
- [ ] Checks are yes-or-no and can be run alone.
- [ ] Any scenario is clearly fictional; nothing promises an outcome, grade or feedback that doesn't exist.
- [ ] It is the last lesson, with starter files attached as resources.
