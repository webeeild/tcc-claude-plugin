# Announcement recipes

Shapes for each channel. Write the actual words with write-like-a-person and run its self-check. Every piece needs five things: the product's name, what's inside (with a count), the price, when the offer ends, and the link (from `share-store-link`, or the `url` field of `get-product` when that tool returns no URL).

Examples below use a made-up course, "Watercolour basics": 18 lessons, USD 49.00, USD 39.00 until 14 December.

## Instagram caption (main launch post)

Shape:

1. First line: the problem or the moment the buyer recognises. It shows before "more", so it has to work alone.
2. Two or three lines on what the product is and what's inside.
3. Who it's for, in one line.
4. Price, deadline, and how to get the link (bio link, or "comment PAINT" if AutoDM is set up).

Good:

> You buy the paints, watch three videos, and the paper still buckles and the colours go muddy.
>
> Watercolour basics is 18 short lessons, from your first wash to a finished A4 landscape. Each one is under 12 minutes, and you paint along.
>
> For people who've never had a lesson.
>
> USD 49. This week it's USD 39, until Sunday 14 Dec, 23:59 Riyadh time. Comment PAINT and I'll send you the link.

Bad:

> 🎨✨ IT'S HERE!!! ✨🎨 Unlock your creative potential with my game-changing watercolour masterclass! Hundreds of students are already transforming their art. Limited time only, don't miss out! 🔥 Link in bio!

Why it's bad: no contents, no price, no date, an invented student count, and "limited time" that means nothing.

If AutoDM is on, the keyword in the caption must match the automation's keyword exactly.

Arabic, same course (written as its own text, not translated):

> تشترون الألوان وتشاهدون ثلاثة مقاطع، ثم تتجعّد الورقة وتتعكّر الألوان.
>
> دورة «أساسيات الألوان المائية» 18 درسًا قصيرًا، من أول طبقة لون إلى منظر طبيعي كامل على ورقة A4. لا يزيد أي درس على 12 دقيقة، وترسمون معي خطوة بخطوة.
>
> لمن لم يأخذ درسًا في الرسم من قبل.
>
> سعرها 49 دولارًا، وهذا الأسبوع 39 دولارًا حتى الأحد 14 ديسمبر الساعة 11:59 مساءً بتوقيت الرياض. اكتبوا «رابط» في التعليقات وأرسل لكم الرابط.

## Story frames (3 to 5)

One idea per frame, few words, big text. A typical set:

1. The problem, as a question with a poll sticker: "Does your paper buckle when you paint?"
2. A real screenshot or 5-second clip from inside the product.
3. What's inside, as a short list: "18 lessons. Paint along. A4 landscape by the end."
4. The offer: "USD 39 until Sunday 23:59. Then USD 49."
5. A link sticker with the product link.

Bad frame: "Something BIG is coming 👀" for three days. Say what it is.

## WhatsApp message

For contacts and groups who know the person. Short, like a message to a friend, one link, no formatting tricks.

Good:

> Hi, the watercolour course I mentioned is out. 18 short lessons for complete beginners, you paint along from the first one. It's USD 39 until Sunday night, then USD 49.
> [link]
> If you know someone who's been meaning to start, feel free to pass it on.

Bad:

> 🚨🚨 LAUNCH ALERT 🚨🚨 *MY NEW COURSE IS LIVE* Click NOW before it's too late!!! 👇👇👇

Arabic:

> السلام عليكم، دورة الألوان المائية التي حدّثتكم عنها نزلت اليوم. 18 درسًا قصيرًا لمن يبدأ من الصفر، وترسمون معي من الدرس الأول. سعرها 39 دولارًا حتى ليلة الأحد، ثم 49 دولارًا.
> [الرابط]
> وإن كان عندكم من ينوي البدء منذ مدة، أرسلوها له.

Send it to people one by one or to a group they joined for this topic. Don't add people to a broadcast list they didn't ask for.

## Email

TCC has no broadcast email tool. Say so, and give the person a ready email to send from the tool they use for their list.

Shape:

- Subject: plain and specific, under 50 characters. "The watercolour course is out" beats "You won't believe this".
- Preview line: the offer and date.
- Body: a short opening about the problem, what's inside, who it's for, price and deadline, one link. Under 150 words.
- Sign-off with the person's name.

Good:

> Subject: The watercolour course is out
> Preview: USD 39 until Sunday, then USD 49
>
> Hi,
>
> A lot of you told me the hard part isn't the painting, it's knowing what to do when the colours go muddy. That's what this course is for.
>
> Watercolour basics is 18 lessons, each under 12 minutes. You paint along, and by the last one you'll have a finished A4 landscape.
>
> It's USD 39 until Sunday 14 December at 23:59 Riyadh time. After that it's USD 49.
>
> [See the course]
>
> [Your name]

Only write "a lot of you told me" if they did. Otherwise start with the problem.

The last-day email: one short reminder, sent once. "The USD 39 price ends tonight at 23:59" and the link. No "FINAL HOURS" in capitals.

## Community post

For a community the person runs on TCC. Members already trust them, so sell less and explain more. Post with `create-community-post` after the person approves the text, in the category meant for announcements.

Good:

> **Title:** The beginner course is ready
>
> Some of you asked for a slower start than the monthly challenges. I recorded 18 short lessons, from the first wash to a finished landscape. Members get it for USD 39 until Sunday. I'll be in the comments all week if you have questions before buying.

Bad: pasting the Instagram caption with its hashtags and emoji into the community.

## AutoDM message

The DM someone gets after commenting the keyword. Keep it within the limits `get-automation-form-options` returns.

Good:

> Here's the course: 18 lessons, USD 39 until Sunday night. Button below.
> Button: See the course

Bad: a three-paragraph DM that repeats the caption.

## Arabic notes

Read `skills/write-like-a-person/references/arabic.md` before writing any of these in Arabic. The points that come up most in launch posts:

- **Prices:** the number, then the currency in words: 39 دولارًا، 149 ريالًا. Not $39. Use the store's currency.
- **Times:** «الساعة 11:59 مساءً بتوقيت الرياض», not 23:59. Gregorian month names. Western digits only.
- **Address:** posts to followers and groups read naturally in the plural (اكتبوا، أرسلوها). Pick one form per piece and keep it; match what the store already uses.
- **AutoDM keyword:** one common word such as «رابط». The caption, the stories and the automation must spell it exactly the same, with no diacritics or extra letters.
- **The default AutoDM text** on a new automation is emoji-heavy. Replace it with a plain DM like the one above, in Arabic: «هذا رابط الدورة: 18 درسًا، بسعر 39 دولارًا حتى ليلة الأحد.» Button: «صفحة الدورة».
