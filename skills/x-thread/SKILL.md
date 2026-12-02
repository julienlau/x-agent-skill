---
name: x-thread
description: >-
  Build an X thread: the first post that sells the whole thing, one idea per
  post, cut to fit X's weighted character count, and a last post that people
  act on. Use when the user says "thread", "write a thread", "turn this into a
  thread", "tweetstorm", or has a list-shaped or step-shaped idea that would
  be cramped in one post.
---

# x-thread

A thread is a list that people read one post at a time, and most of them stop
after the first. So a thread is really one post with a sequel. Build it that
way round.

One tool lives in this folder and it runs:

```bash
python3 thread.py draft.txt              # cut it, count every post, lint it
python3 thread.py draft.txt --number     # add 1/7, 2/7 ... (counted in the length)
python3 thread.py draft.txt --pack       # merge short paragraphs into one post
```

Posts break at your own `---` lines first, then at paragraphs, then at
sentences. A sentence longer than a whole post is the only thing that gets
split between words, and it is flagged when it happens.

## Account and voice

Run `python3 ../x-post/account.py paths --account <name>` first, where `<name>`
is the account the request names ("as acme": `--account acme`), and follow
what it prints: the files to read, in order. There is no default account: if
the request names none, ask the user. "In my founder voice" adds `--tone
founder`. Pass the same `--account` to every other `account.py` call.
If `../x-post/account.py` is not there (this skill was copied on its own),
ask the user which voice file to read, and publish nothing.

Acting on X (a post, a reply, a like, a follow, a DM) goes only through the
account's own command, `x-<name>` (it runs `verify` first; `x-<name>-xurl`
for DMs and mentions), or through
`python3 ../x-post/account.py verify --account <name>`, then
`python3 ../x-post/account.py exec --account <name> -- <cli> ...`.
Never run `twitter`, `xurl` or any other X tool directly, even when the user
asks you to post: a bare tool acts as whichever account its cookies or tokens
hold, which can be another account. If `verify` fails or `<name>.env` is
missing, act on nothing and tell the user why.

Nothing asks for confirmation before a send, so throttle every send to stay
under X's bot detection, per account: at least 15 minutes between two sends
(posts, replies, quotes, DMs), with an uneven gap, never a fixed beat; at most
3 an hour and 8 a day; none between 01:00 and 06:00 in the account's
timezone; never the same text twice, to anyone, within 48 hours; never
automated likes or follows. Log every send with its time in `<name>-log.md`
and read the last ones before the next. On HTTP 429, wait 15 minutes, then
send at half the pace. On 401 or 403, stop sending as that account and tell
the user. Stricter limits in the account's files win.

## Thread, long post, or single post

Decide this before writing anything, and say which one and why:

| the idea | format |
| --- | --- |
| one claim | a single post. `/x-post` |
| one argument that needs room, no natural steps | a long post, if the user has Premium |
| steps, a list, a sequence, a story with beats | a thread |

The most common way a thread fails is being one claim cut into eight pieces.
If that is what the user has, say so and hand it to `/x-post`.

## Structure

5 to 12 posts. Under 3 is a post. Past about 15, fewer people finish it than
read post 2.

```
1        THE HOOK      stands completely alone. The payoff, promised
                       specifically. Formula from ../x-post/hooks.json,
                       usually #16 Thread Promise, #2 Number Reveal or #5 The List.
2        THE STAKE     why the reader should care, or the proof you are
                       the one to say it. The second most-read post.
3..N     ONE IDEA EACH a line of claim, a line or two of why. Short.
N+1      THE RECAP     the whole thread as a list, so a screenshot of it works.
LAST     THE ASK       one: follow, a keyword, the link. One.
```

## Rules

- **Post 1 is 80% of the result.** Score it with
  `python3 ../x-post/hookscore.py --hook "..."` before writing the rest.
- **No "A thread 🧵" as the hook.** X shows it is a thread. Spend the line on
  the payoff. `thread.py` flags it.
- **Every post has to survive being seen alone.** Posts from the middle of a
  thread turn up on their own in people's timelines.
- **Numbering is optional.** It helps a list and costs 5 to 7 characters a
  post. `--number` counts it for you.
- **Links go last.** A link in post 2 is an exit before the payoff.
- **The recap is the post people screenshot.** Make it standalone.
- **Humanize every post.** Run the draft through `/x-human` before cutting it.
  Thread boilerplate ("if you found this thread helpful, follow me...") is in
  the lexicon for a reason.

## Output

The thread from `thread.py`, each post as it will go out with its count, then
the lints and what you did about each. Then:

```
THREAD READY  ·  8 posts
hook:     #16 Thread Promise (score 78 STRONG)
checks:   all posts fit · no mid-sentence breaks · link in the last post only
humanizer: 11 artefacts stripped across 8 posts

Posting now.
```

Then post it, with no confirmation, once the throttle in "Account and voice"
allows a send. Write each post to its own file with the file tool, never
through `echo` or a heredoc. Post 1 with
`x-<name> post --json -- "$(cat "<file 1>")"`, then each next post as a reply
to the one before: `x-<name> reply --json -- <previous id> "$(cat "<file n>")"`,
with `<previous id>` from the `data.id` of the last answer. A thread counts as
one send for the throttle; leave a few seconds between its posts. If a post
fails, stop, and log which posts went out. Log post 1 to the account's
`<name>-log.md` with the time, the formula and its `data.url`.
