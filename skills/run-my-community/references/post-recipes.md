# Post recipes and weekly rhythms

Contents
- Welcome post
- Starter posts for a new community
- Recurring post types
- Weekly rhythms by available time
- Checks before posting

Every post here is a shape, not copy. Write the real post with the write-like-a-person skill, in the host's voice, with details the host gave you. Never invent member stories, numbers, dates or events.

Posts are HTML (`<p>`, `<h3>`, `<strong>`, `<ul>`, links). Keep them short: a member should be able to read one on a phone without scrolling twice.

## Welcome post

The community comes with a pinned welcome post. Replace its text with `update-community-post`. It answers four things in this order:

1. Who this room is for, in one sentence.
2. What to do first: one action, usually "introduce yourself in [category]" with a prompt.
3. How the host shows up: what they post and how often, only what they will really keep up.
4. The few rules that matter, in plain words. Three at most.

Example (English, photography host):

> **Welcome. This is the room for people learning to shoot food with a phone.**
>
> Start in Introduce yourself: tell us what you cook and the one shot you can't get right yet.
>
> Every Monday I post one small assignment. Every Thursday I reply to the photos you share in Share your work.
>
> Two rules: be kind about other people's photos, and no selling in the feed.

Weak version, for contrast: "Welcome to our amazing community! We're so excited to have you on this journey. Feel free to explore and engage!" It says nothing about who, what to do or what happens next.

## Starter posts for a new community

Seed two or three before publishing, one per main category, so the first members find a room that is already open.

- **Introduce yourself.** The host goes first with their own short intro and the same prompt they ask of members.
- **A first question or assignment.** Small enough to answer in five minutes. "Post one photo of today's lunch, shot by a window."
- **A useful piece the host already has.** A checklist, a short tip, a link to a free lesson. Real material only.

## Recurring post types

| Type | What it is | Why it works |
|---|---|---|
| Weekly prompt | One question or small task, same day each week | Gives quiet members an easy reason to post |
| Show your work | A thread where members share results | Members learn from each other; the host replies once |
| Ask me anything | One thread, the host answers in a set window | Concentrates questions; easy to plan |
| Behind the scenes | What the host is working on now | Keeps the host present without teaching every time |
| Member spotlight | One member's work, with their permission | Rewards participation; ask the member first |
| Recap | What happened this week, linked to the best threads | Brings back people who missed it |

A member spotlight needs the member's permission. A recap only links to what really happened.

## Weekly rhythms by available time

Pick the one the host can keep for three months. Start smaller if unsure.

**About 30 minutes a week**
- One weekly prompt (Monday).
- One round of replies to the week's posts (Thursday).

**About 1 hour a week**
- Weekly prompt.
- Show your work thread.
- Replies twice a week.

**About 2 hours a week**
- Weekly prompt.
- Show your work thread.
- Ask me anything once a month, behind the scenes once a month.
- Short recap at the end of the week.
- Consider a moderator once the host can't read everything within a day.

The digest email (`defaultDigest` on the community, `digest` per member) already brings members back. A weekly digest plus one good post a week is enough to keep a small room alive.

## Checks before posting

- Is it in the right category (`categoryId` from `list-community-categories`)?
- Does it end with one question or one action?
- Is every fact real and confirmed by the host?
- No "/month", "subscription", "cancel anytime", "bundle" or payment-plan wording.
- At most one pinned post. Unpin the previous one with `update-community-post` and `pinned: false`.
- The person has seen the draft and said yes.
