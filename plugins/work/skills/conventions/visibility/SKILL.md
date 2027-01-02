---
name: visibility
description: Use when starting, continuing or wrapping up a piece of work, when the user starts another one, or when preparing a stand-up status or an end-of-day sweep, to keep work visible to the team and finish what is started.
metadata:
  covers-moments: [plan, report]
  covers-phrases: ["stand-up", "standup", "end of day", "end-of-day", "status update", "what's in progress", "what am i working on"]
  loads-on: {say: Write my stand-up}
  not-on: {say: Write the export}
---

# Work visibility

Owns keeping work visible to the team and finishing what is started. Every message follows `work:ask`.

- Before work expected to take longer than about a day, and before writing code, draft a short plan message to the lead or the colleague who owns the area, with `work:ask-person`.
- Offer to open a draft pull request on the first day, even as a skeleton, for a change to the employer's repository that needs no design or whose design `work:designs` says is accepted. Open none for work awaiting a decision, or where `work:personal-tooling` says to open none.
- Offer a one-line daily status for stand-up or chat: what the user is doing and what is unclear.
- Keep at most two pieces of work in progress, one large, longer than about a day, and one small. Work is in progress from its first commit until its pull request or item is merged or closed, including while it is blocked or waits for review; read it from the user's open pull requests and tracker items. When the user starts work that would break the limit, say so once and ask which to finish or drop.
- Offer an end-of-day sweep: list every pull request and tracker item the user owns, and say for each whether it is moving, blocked (on whom), waiting for review, not started, done or dropped, with the reason. A dropped item is finished once it is closed.
- Raise an undecided behaviour, wording or scope with its owner as `work:ask-the-team` says, and a short note to a named person as `work:ask-person` says.

## Check

Check that a plan was drafted before code on work longer than a day, a draft pull request was offered where one applies, no work beyond the limit is in progress unflagged, and, where the user took the sweep, every owned pull request and item has a stated outcome.
