---
name: write-like-a-person
description: Writes and edits text that buyers, members or visitors of a The Creators Company store will read, in English or Arabic, so it sounds like the creator and not like AI. Use for product and course pages, titles, lesson names, FAQs, buttons, SEO fields, taglines, about pages, articles, community posts, review replies, emails, captions and policies, and when text sounds generic, salesy or robotic or needs rewriting or translating. Wording only: building products, SEO audits, launches, design and community moderation belong to the other TCC skills, which hand their wording here.
---

# Write like a person

This skill decides how store text sounds. The other TCC skills decide what to build and hand their wording here;
write it with these rules, then go back to that skill's steps.

The tools belong to The Creators Company connector. If they are missing, tell the person to connect it on the
plugin's page (or under Connectors), and offer to draft in chat meanwhile.

## What good looks like

Good store copy names the thing, the buyer, the size and the price, then stops.

Leave good text alone. If the creator's line already passes the tell-check and says what is sold, keep it and say
so. A rewrite has to add a fact, not just change the wording.

- Before: "Unlock your creative potential with our comprehensive watercolour masterclass."
- After: "Paint loose, bright landscapes in 6 weeks. 18 short lessons, from your first wash to a finished A4 painting."

## The habits that fix most of it

1. **State the fact and stop.** Cut any half-sentence that explains why the first half matters.
2. **Use plain verbs.** "Is" and "has", not "serves as" or "boasts". "Use", not "leverage".
3. **Break the stock shapes** by rebuilding the sentence, not swapping a synonym: padded lists of three, "it's not X,
   it's Y", participle tails ("..., ensuring"), upbeat closers and recaps.
4. **Sound like the creator.** Their words, their sentence length, their way of talking to buyers.

## References

| File | When to read it |
|---|---|
| `references/voice.md` | Before the first draft for a creator: finding and keeping their voice |
| `references/banned-patterns.md` | Before a long piece and before the self-check, with before-and-after pairs |
| `references/copy-by-type.md` | Rules for each kind of text, and the tool that saves it |
| `references/arabic.md` | Before any Arabic, even one button |

## Workflow

1. **Find the store.** If unclear, call `list-stores` and ask; pass `store` in every later call, and never pick a
   store because a name in the data suggests it. `get-store-settings` gives `defaultLocale`, name, subtitle and
   `multiLanguageEnabled` (true when the store shows two languages). Write each language on its own. Store and
   product text fields hold one language only: see the end of `references/copy-by-type.md`.
2. **Read the creator's words** (`get-product`, `get-course-outline`, `list-reviews`, `get-store-policy`, and
   `list-communities` then `list-community-posts` with that `community`), ask for two or three things they wrote
   themselves, and build the voice card in `references/voice.md`. Their voice wins, except for banned words and
   invented facts.
3. **Collect the facts:** what it is and how big, who it is for and not for, what the buyer can do after, the price
   (cents from `get-product`: 4900 is USD 49.00), real proof, what happens after paying. Decide wording and tone
   yourself; ask when a fact is missing, with your best guess attached. Never fill a gap with a plausible number.
   - If `get-product` shows a `salesPrice` (the crossed-out "was" price), ask whether the product really sold at
     it. If not, suggest removing it (`salesPrice` 0) and change nothing until the person says yes.
   - Lesson durations from `get-course-outline` are in seconds (720 is 12 minutes). A lesson with no duration has
     no known length yet: ask the creator rather than guess.
   - Placeholder or test text in the store («وصف الكورس هنا», "Lorem ipsum", a keyboard mash, a title with
     "test" or «تجريبي») is not a voice sample or a fact. Replace it with real facts, or ask for them.
4. **Draft** with the rules for that type in `references/copy-by-type.md`.
5. **Run the self-check below** and fix each hit by rewriting the sentence. Run it again.
6. **Show the draft, get a yes, then save** only the fields that changed, with the tool listed in
   `references/copy-by-type.md`.

## Limits that shape the words

- **Everything on a TCC store is a one-time payment.** No "per month", "cancel anytime", "3 payments of", bundles or
  upsells. A community is pay once to join, or free.
- **Copy never changes a price by itself.** Before a new price, a compare-at ("was") price or a discount of 50% or
  more, say exactly what changes ("4900 cents, USD 49.00") and wait for a yes. A compare-at price is honest only if
  the product really sold at it. Setting up a discount belongs to `sell-a-product` or `plan-a-launch`, not here.
- **No invented proof.** No testimonial, review, rating, student count, result, scarcity or countdown the creator
  has not confirmed. With no proof yet, show a free preview lesson or a sample page instead.
- **Claude cannot move money.** Promise nothing beyond the store's refund policy.
- **Design text stays a draft** until the person publishes the theme in the dashboard.
- **Deletes are not writing.** They need the person's confirmation in a form, or happen in the dashboard.

## Final self-check (the tell-check)

A no means rewrite, then run the list again.

1. Does the first sentence say what it is, who it is for or what it costs, with no wind-up?
2. Is every number, result, review, quote and credential real, from a tool or the person?
3. Is the price shown as the buyer sees it? Did any price change or discount of 50% or more get a yes?
4. Does it sound like the creator's samples: same person, address, sentence length and words?
5. Zero banned words, and none of the shapes, puffery, vague attributions or chatbot openers and closers in
   `references/banned-patterns.md`?
6. No line that would still sound good on a poster without its evidence?
7. No subscription, instalment, bundle or upsell wording, and no placeholders or template text left, in English
   or Arabic?
8. Sentence case, little bold, at most one em dash per section, no emoji in headings or buttons?
9. One call-to-action wording across the page, and lists only for parallel items?
10. Does every email, link or contact the copy repeats or points to look right? If one looks broken (a misspelled
    domain, a dead link), tell the person. Don't copy it silently.
11. For Arabic: did it pass the self-check at the end of `references/arabic.md`?

Then show the draft, and say plainly what still needs a fact from the person.
