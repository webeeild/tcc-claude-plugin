# Getting cited in AI answers

## Contents

1. How AI answers pick sources
2. What buyers type
3. Answer-first writing
4. FAQ sections
5. Before and after
6. Off the store: where AI looks
7. Checking whether it worked

## 1. How AI answers pick sources

Google AI Overviews build on Google's normal ranking, so good SEO is the base. ChatGPT, Claude and Perplexity run their own web searches and quote a few passages from the pages they find. What they quote tends to be:

- a short passage that answers the question on its own, without the paragraphs around it;
- specific: names, counts, lengths, prices, steps;
- from a page whose title and headings match the question;
- consistent with what other sites say about the same creator or product.

Write for the person first. The same page should read well to a human and be easy to quote. Don't write a second version "for AI" and don't chop the page into fragments. Stuffing keywords hurts in both places.

The store already allows search and AI crawlers in its `robots.txt` and publishes structured data for products, courses and articles. There is no setting to change.

## 2. What buyers type

Build a list of 5 to 15 searches per product before writing. Ask the creator, or work from reviews (`list-reviews`) and the product description.

- **The problem, not the product.** "my sourdough is too dense", "how to stop procrastinating on my thesis", not "Sourdough Masterclass".
- **The outcome.** "paint watercolour landscapes", "pass the IELTS speaking test".
- **Questions.** how, how much, how long, which, is it worth, can I.
- **Comparisons.** "X vs Y", "X or Y for beginners", "free vs paid".
- **Who they are.** "for beginners", "for teachers", "for small cafés".
- **Arabic is its own list.** Arabic buyers often search in Arabic with different wording, and sometimes mix in English tool names. «تعلم الخط العربي من الصفر», «كم سعر جلسة تصوير», «شرح Lightroom بالعربي». Don't translate the English list; write a new one from how that buyer talks. Gulf and Egyptian buyers may phrase the same need differently; the Arabic rules in write-like-a-person decide the register for the page itself.

Pick one main search per page. Put it, in natural words, in the SEO title, the first lines and one heading. Related searches go in headings and the FAQ.

The tools show no search volumes. Google's autocomplete, "People also ask" and, later, Search Console's queries report are the free checks the creator can run.

## 3. Answer-first writing

The first two or three sentences of a product description or article should work as a quoted answer:

1. Say what it is or answer the question in the first sentence.
2. Add the specifics in the second: count, length, level, format, result.
3. Then the rest of the page in the creator's voice.

Under each H2 heading, the first sentence answers the heading. Keep those opening passages to roughly 40 to 60 words.

Use numbers the creator really has: lessons, hours of video, pages, templates, years teaching, students taught (only if the creator gives the figure), a price. Never make one up, round one up or guess.

Tables help for comparisons and for "what's inside". Numbered lists help for steps.

## 4. FAQ sections

Add a FAQ to a product description or article when buyers ask the same things.

- Source the questions from reviews, messages, comments and the creator. Do not invent questions nobody asks.
- Phrase each question the way a buyer would type it.
- Answer in the first sentence, then add one or two sentences of detail.
- 3 to 6 questions is enough. Refunds, access length, level, device, language, what's not included are the usual ones.
- Refund and access answers must match the store's policies (`get-store-policy`). If unsure, ask.
- HTML: `<h2>Questions</h2>`, then `<h3>` per question and `<p>` per answer.

The store doesn't mark FAQs up as FAQ structured data, so the value is in the text itself being clear.

## 5. Before and after

**Product description opening**

Before:
> Welcome to the course that will change the way you see watercolour forever! Join me on this journey.

After:
> Loose Landscapes is an online watercolour course for beginners: 18 short video lessons that take you from your first wash to a finished A4 landscape. You need three paints, one brush and about 20 minutes a day.

The second can be quoted as-is in an answer to "beginner watercolour landscape course online".

**Article opening**

Before:
> Pricing is one of the most challenging aspects every photographer faces in today's competitive market.

After:
> Price your first weddings from two numbers: what a wedding costs you in money and hours, and what photographers near you with a similar portfolio charge. Work it out in four steps: costs, hours, local range, then the package.

If the creator has real figures from their own work, add them. Otherwise keep the method and leave the figures out.

**FAQ answer**

Before:
> Absolutely! Our course is perfect for everyone, regardless of skill level!

After:
> Yes, if you have never painted. Lesson 1 covers paper, brushes and how much water to use. If you already paint loosely, start at lesson 7.

**Arabic opening**

Before:
> «في عالم اليوم المتسارع، أصبح تعلم الخط العربي ضرورة لا غنى عنها لكل من يسعى إلى التميز.»

After:
> «دورة الرقعة للمبتدئين: 14 درسًا قصيرًا تكتب بعدها اسمك وجملًا كاملة بخط الرقعة. تحتاج قلمًا عريضًا ودفترًا مسطّرًا ونصف ساعة يوميًا.»

## 6. Off the store: where AI looks

AI answers lean on what other sites say about a creator. None of this happens through the tools; suggest what fits the creator, and Claude can draft the text with write-like-a-person.

- **YouTube.** A video that answers one buyer question, with the question as its title, a clean transcript (fix the auto captions so names are spelled right), chapters named after sub-questions, a description that restates the answer in text and links to the product.
- **Guest posts and podcasts.** Episodes and show notes get indexed and quoted. A creator who explains their method on someone else's show earns mentions the store can't.
- **Forums and communities.** Honest, useful answers on Reddit, Quora or niche forums, with a link only where it helps. No fake accounts, no planted reviews.
- **Social profiles.** The same name, topic and store link everywhere. Set the store's social links with `update-store-settings` (`socialLinks`) so the store and the profiles point at each other.
- **Being listed.** Roundups and directories in the creator's niche.

## 7. Checking whether it worked

- Ask ChatGPT, Perplexity and Google the 5 to 10 main searches once a month and note whether the store or the creator is mentioned, and which page.
- Search Console's Performance report shows the Google searches that bring visitors. There is no separate report for AI Overviews.
- `list-articles` sorted by `views_count` shows which articles get read.
- Expect weeks to months, not days. Say so, and don't promise rankings.
