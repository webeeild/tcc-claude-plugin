# Moderation decisions

Use this when working through `list-community-reports` or when the person asks about a specific post, comment or member. Read the whole thread with `list-community-comments` before deciding. A single reply can look rude out of context and fair inside it.

## Decision table

| What you see | Action on the content | Action on the member | Ask the person first? |
|---|---|---|---|
| Spam: unrelated links, selling something, copied text across posts | Hide it | `banned` | No, if it is clearly a spam account (new, no other activity). Yes otherwise |
| A link to a scam, phishing page or download from an unknown site | Hide it | `banned` | No. Tell the person straight after |
| Insults, slurs, harassment of another member | Hide it | `muted` the first time; `banned` if it repeats | Yes for a ban |
| Threats, self-harm, someone's private details (phone, address) posted without consent | Hide it now | `muted` until the person decides | Hide first, then tell the person straight away |
| Off-topic or in the wrong category | Leave it, or move it with `update-community-post` and a new `categoryId` | None | No |
| Heated but civil disagreement | Leave it. Lock the thread (`locked: true`) only if it keeps escalating | None | No for leaving it; yes for locking |
| Self-promotion by a regular member | Leave it, unless the host has a rule against it | None | Ask what the rule is if none is stated |
| Flagged by the banned-words filter, but harmless in context | Leave it, or restore with `status: published` if already hidden | None | No |
| A complaint about the host, the course or a refund | Leave it. Tell the person; it needs their answer, not removal | None | Yes, always |

Hiding a public complaint looks worse than answering it. A calm reply from the host does more for trust than a silent removal.

## Tools

- Hide or restore a comment: `set-community-comment-status` with `community`, `comment`, `status` (`hidden` or `published`).
- Hide, restore, move or lock a post: `update-community-post` with `community`, `post` and `status`, `categoryId` or `locked`.
- Mute, ban or restore a member: `update-community-member` with `community`, `member`, `status` (`muted`, `banned` or `active`).
- Points earned by spam: `adjust-community-member-points` with a negative `delta`, after hiding the content.

Deleting posts, comments or reports is not possible over the connector. Hiding removes the content from members' view, which is enough. Closing a report happens in the dashboard.

## Paid communities

A ban in a paid community takes away access the member paid for. Always ask before banning a paying member who isn't a spam account, and mention that any refund is the person's decision in the dashboard. Claude can't issue one.

## Reporting back

Keep it short and factual:

> 3 open reports. I hid one comment with a phishing link and banned the account (joined today, no other posts). I left two alone: both are a disagreement about brush brands, civil, and the thread has calmed down. The reports stay open until you close them in the dashboard.

Use member names only where the person needs them to act.
