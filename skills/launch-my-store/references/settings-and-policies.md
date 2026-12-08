# Store settings and policies

Examples and checks for steps 4 and 7 of `launch-my-store`. Use `write-like-a-person` for the full writing rules; this file covers only the store-level lines.

## Subtitle

One line. Who it's for and what they get. No adjectives doing the work.

| Weak | Better |
|---|---|
| Unlock your creative potential | Watercolour lessons for people who think they can't paint |
| Premium digital resources for creators | Notion templates for freelancers who invoice by hand |
| Your journey to fitness starts here | 20-minute home workouts for new parents |
| Welcome to my store! | Arabic calligraphy courses, from your first letter to your name in thuluth |

## SEO title and description

- `metaTitle`, 70 characters or fewer: the store name plus the main thing sold. "Lina Hart: watercolour courses for beginners".
- `metaDescription`, 170 characters or fewer: one or two plain sentences. "Short video lessons that take you from your first wash to a finished landscape. Watch on your phone, at your own pace."
- No puffery, no keyword lists, no exclamation marks.

## Arabic store lines

When the store is in Arabic, write the subtitle and SEO lines in Arabic first, not as a translation of the English. Keep brand and app names in Latin script with no possessive suffix: «حسابي على انستقرام», never «انستقرامي». Use Western digits.

| Weak | Better |
|---|---|
| اكتشف عالم الخط العربي | دورات الخط العربي من أول حرف إلى اسمك بخط الثلث |
| حلول رقمية مبتكرة لصنّاع المحتوى | قوالب Notion للمستقلين: العملاء والفواتير في مكان واحد |

## Support email

Ask for it. Use the address the creator wants buyers to write to. Don't reuse the sign-in email unless they say so.

## Refund policy

The refund page is what buyers read when they hesitate. It should match what the creator will really do.

Checks before you show the draft:

1. It names one clear rule: a time window, a condition, or "no refunds" with the reason.
2. It says how to ask for a refund (the support email).
3. It doesn't promise anything the creator didn't agree to.
4. It matches any line on product pages, such as "14-day refund".
5. Each language version says the same thing.

Short honest examples:

- "Downloads can't be refunded once the files are opened. If a file is broken, email us and we'll send a working copy."
- "If the course isn't for you, email us within 14 days of buying and we'll refund you in full."

Claude drafts; the creator approves. Say it is not legal advice. Refunds themselves are processed by the creator in the dashboard. Claude can't issue one.

## Privacy and terms

Leave them on the template unless:

- the creator asks for a change,
- the store name or contact details in the template are wrong (fix the store settings first, then re-read the policy), or
- the creator collects something the template doesn't mention and tells you about it.

To put a page back on the template, call `update-store-policy` with `reset: true`.
