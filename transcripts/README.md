# Transcripts

Raw session transcripts, kept for post-mortem of the GM guidance — i.e. for
asking *did the notes-and-planning instructions actually work*, not for play.

**Nothing in here is canon.** The authoritative files are in `notes/`. If a
transcript and a note disagree, the note wins; that's the whole point of the
notes existing.

## `session-2d645227.jsonl`

Claude Code session `2d645227-b027-5565-a7b0-d537bd5adce7`, copied verbatim from
the client's own transcript store. One JSON object per line.

Spans **2026-08-11** (character creation and session 1) through **2026-12-26**
(session 2, up to the cable splice at frame 170).

Line types seen in the file include `user`, `assistant`, `attachment`, `system`,
and internal routing/telemetry records (`api-request-route`, `data-flow-records`,
`call-started`). Filtering to `.type == "user"` and `.type == "assistant"` gets
the conversation and drops the plumbing:

```sh
jq -r 'select(.type == "user" or .type == "assistant")' transcripts/session-2d645227.jsonl
```

### Two caveats for anyone reading it

1. **The container was replaced partway through session 2**, between the shift
   scene and this commit. The conversation carried over; the first container's
   disk did not. The transcript is continuous regardless — it lives in the
   client's store, not the container.
2. **It contains session metadata as well as play** — environment blocks, tool
   calls, file contents, system reminders, and the account's email address in
   the client's own context blocks. Worth knowing before this branch goes
   anywhere public.
