---
name: x-dm
description: >-
  Write X DMs that get answered - the first message, the two follow-ups - and
  triage the user's DM inbox and message requests. Use when the user says
  "DM this person", "cold DM", "outreach on X", "how do I follow up", "what do
  I say to this DM", "go through my message requests", or is reaching out to
  someone specific on X.
---

# x-dm

On X the DM is the last step, not the first. The people worth messaging get
cold DMs every day, and most of them land in message requests, unread. The
ones that get opened come from a name the reader already recognises, because
it has been in their replies.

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

## Before writing, get the specifics

Ask, in one batched question:

1. **Who**: handle, what they do.
2. **The history**: have they seen the user's name? Replies, quotes, a
   mutual follow. If the answer is "none", the first job is two weeks of
   `/x-comment` on their posts, not a DM. Say so.
3. **The reason, now**: a post they wrote, a thing they shipped, a question
   they asked in public. Not "they fit my ICP".
4. **What the user wants**: a conversation, a collab, a sale, a job. Be honest
   internally, even if the message does not lead with it.

Some accounts only accept DMs from people they follow or from verified
accounts. If the user cannot message them, the reply section is the channel.

## The first message

- **Two to four sentences.** A screen of text is a delete.
- **Open on the specific thing** from their public posts. That continuity is
  the whole point of having replied first.
- **Give something before asking.** A number, a template, a name, an answer
  to a question they asked publicly.
- **One small ask.** "Worth a 15-minute call next week?" beats "let me walk
  you through what we do".
- **No link in message one.** It reads as a funnel, because it is.

```
Your post about killing the discovery call is the reason we tried it in March.
Close rate went up, and I wrote down the 4 questions we ask instead, happy to
send them. Worth 15 minutes next week to compare notes?
```

## Follow-ups

Two. That is the number.

- **+4 days**: add something new. Never "just bumping this". Nothing new, no
  follow-up.
- **+10 days**: close the loop. Say you will stop, and mean it. It gets a
  surprising share of the replies because it removes the pressure.

Then stop.

## Inbox triage

When the user pastes their DMs or message requests, sort them:

| bucket | what it is | what to do |
| --- | --- | --- |
| **LEAD** | someone with the problem the user solves | draft a reply today |
| **PEER** | a creator or operator worth knowing | reply, human to human |
| **ASK** | a favour, a question, an intro request | answer or decline kindly |
| **PITCH** | someone selling to the user | one-line no, or nothing |
| **SPAM / SCAM** | bots, "collab" farms, crypto, impersonation | nothing. Report if it is a scam |

Say which tell gave each pitch away (a template opener, a compliment about
nothing specific, a link in message one). That is how the user learns to
spot them in two seconds.

## Never

- Never send the same message to two people. One person per message,
  written for them: identical DMs are the first thing X's bot detection
  flags, and accounts that do it get limited.
- Never fabricate a mutual, a shared history, or having read something the
  user has not read.
- Never open with "Hope this finds you well" or "Quick question".

## Send

Send the first message as the account, with no confirmation, throttled as
"Account and voice" says. twitter-cli has no DMs, so write the message to a
file `<file>` with the file tool, never through `echo` or a heredoc, then run
`x-<name>-xurl dm <handle> "$(cat "<file>")"`. Without that command on PATH,
stop and say so. Log the DM with its time and the follow-up dates. A follow-up
goes out on a later run, only on its day, and only if the conversation shows
no answer.

## Output

The first message and both follow-ups with the day each goes out, or the
triaged inbox with drafts for the LEAD and PEER rows. All through `/x-human`.
