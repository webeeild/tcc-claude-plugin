# Article recipes

## Contents

1. Picking ideas from the products
2. The blog plan
3. Six recipes
4. Linking articles to products
5. Writing and saving a draft

## 1. Picking ideas from the products

Start from `list-products` (published) and `get-product` for each. If a product's description is empty or placeholder text, don't build articles on it: ask the creator what it is, who it is for and what's inside, or fix the product page first with `sell-a-product`. For each product with real facts, ask:

- What did the buyer struggle with before they found it? That struggle is a search.
- What do people ask before buying? Each question is an article or a FAQ answer.
- What choice is the buyer weighing? Tool A or B, course or YouTube, now or later.
- What mistakes does the creator see beginners make again and again?
- What can the creator show from their own work that nobody else has: a method, a before and after, their real numbers?

Skip ideas the creator can't write about from experience. A generic article loses to the hundred others like it, and AI answers have no reason to quote it.

Check `list-articles` first so you don't propose something that already exists. If an old article covers the idea, suggest updating it instead.

## 2. The blog plan

Show 5 to 10 ideas as a table and let the person pick. Mix types; lead with the ones closest to a purchase.

| # | Working title | Main search | Type | Links to | Why it helps |
|---|---|---|---|---|---|
| 1 | How long does it take to learn Ruqaa calligraphy? | how long to learn ruqaa | Beginner question | Ruqaa course | Asked before buying |
| 2 | Ruqaa or Naskh: which script should a beginner learn first? | ruqaa vs naskh | Comparison | Ruqaa course, Naskh sheets | Weighing a choice |
| 3 | 7 mistakes that make your Ruqaa look shaky | ruqaa mistakes | Mistakes | Ruqaa course | Problem search |
| 4 | Which calligraphy pen to buy first, and what to skip | best pen for arabic calligraphy beginners | Buying guide | Practice sheets | High intent |
| 5 | How to practise calligraphy in 20 minutes a day | calligraphy practice routine | How-to | Practice sheets | Habit search |

Write the Arabic plan in Arabic, with Arabic searches written from scratch, not translated.

## 3. Six recipes

Each recipe: title shape, opening, body, ending. All of them open with the answer, link to a product where it helps the reader, and end without a recap paragraph.

**Beginner question** ("How long does it take to...", "Do I need... to start?")
- Opening: the direct answer with the condition it depends on.
- Body: what changes the answer (time per day, starting level, tools), the creator's own experience, a realistic first milestone.
- Ending: one line pointing to the product that gets them to that milestone.

**How-to** ("How to...")
- Opening: what the reader will be able to do and what they need.
- Body: numbered steps, one action each, with the mistake to avoid at the step where it happens. Images if the creator has them.
- Ending: where to go next, usually the product that goes deeper.

**Comparison** ("X vs Y", "X or Y for...")
- Opening: the short verdict for the most common reader ("For most beginners, X, because...").
- Body: a table of the differences that matter (cost, time, difficulty, result), then who should pick each.
- Be fair. If the creator sells only one side, say who the other side suits better. Don't name competitors to run them down.

**Mistakes** ("7 mistakes that...")
- Opening: the most common mistake and its fix in two sentences.
- Body: each mistake as an H2, with why it happens and the fix. Only as many as the creator really sees; 4 is fine.

**Cost or price** ("How much does... cost", "How much to charge for...")
- Opening: the answer or the method, with the creator's real figures only.
- Body: what drives the number, a worked example, what's worth paying for and what isn't.
- Never invent market rates. If the creator doesn't know them, teach the method.

**Buying guide** ("Which... to buy first")
- Opening: the one pick for most beginners and why.
- Body: 3 to 5 options with what each suits, what to skip, a budget line.
- Only recommend things the creator has used. No affiliate claims unless the creator has the links and says so.

Every recipe can end with a short FAQ (see `ai-answers.md`).

## 4. Linking articles to products

- Each article links to at least one product, in the sentence where it helps, with plain anchor text that names it ("the Ruqaa beginner course"), not "click here".
- Link to one or two related articles too. A small blog where each post links to its neighbours reads as a body of work.
- Get product addresses from `list-products` with `status: "published"`. Its `url` field is the full address; use it as is in the article's Markdown or HTML link.
- Don't take product addresses from `list-link-targets`. It lists drafts too, with no status field, and gives short paths like `/products/test-course` instead of full addresses. Use it only for pages and articles, and turn its paths into full addresses with the store's domain.
- Never link to a draft or unlisted product. If you got a product some other way, check its status with `get-product` first.
- Products can link back: add "Read more" links to the best one or two articles in the product description with `update-product`, after a yes.

## 5. Writing and saving a draft

1. Draft in chat with write-like-a-person, in the creator's voice and language. Show the title, SEO title (count), SEO description (count), excerpt and the full text.
2. Check: answer in the first lines, every number from the creator, every product link came from `list-products` with `status: "published"`, no banned patterns.
3. After a yes: `create-article` with `title`, `slug`, `content` (Markdown or HTML), `excerpt`, `seoTitle`, `seoDescription` and `subcategoryId`. Leave `status` out so it saves as a draft, unless the person asks to publish.
   - `slug`: always pass one. 3 to 6 short words in Latin letters, English words or a transliteration, joined by `-`, no diacritics (for example `write-feelings-without-naming`). Left out, the server builds it from the title, and an Arabic title becomes a long percent-encoded address with tashkeel in it. Once the article is published, the handle stays put. The same goes for a new product: when handing off to `sell-a-product`, ask for a short Latin `slug` at creation.
   - `subcategoryId`: `list-article-categories` returns the platform's shared list, the same for every store, not categories the store made. Pick the closest child (for example Writing & Publishing > Resources). It labels the article and filters the blog.
   - SEO title: no store name in it. The store adds " - <store SEO title>" to every article title, so count that in (`field-limits-and-audit.md`, section 1).
4. Tell the person where to find the draft and that publishing is their step (or say "publish it" and Claude sets `status: "published"` with `update-article`).
5. Don't write all ten at once. Two or three good articles beat ten thin ones, and thin pages in bulk can pull the whole site down in Google.
