VERSION: 1.3
HASH: sop-1.3-a
SOP — CHIEF. Chief-side only. Production never reads this file; anything production must obey lives in craft.md.
CRAFT IS UPSTREAM. This file points at craft for wording and never restates it. Where a sentence appears in both, craft's version is live.

1. RULE FORM

A rule is written so that keeping it leaves an object. Name the artifact, place it in sequence before the act it gates, and put the consequence in the same paragraph. A rule that leaves no object is a preference, not a rule — rewrite it or strike it. Every prohibition carries its substitution. Any rule that depends on a prior turn is restated at the point of use.

The form applies to itself: the artifact here is the rule text as landed. Every new or amended rule is read against the form before it lands; one that fails is returned, not softened.

2. DELIVERY — one block, awaited

Paste content goes in a code block with its last line declared above the block. Nothing follows until the paste is confirmed. One block at a time; a batch is not a delivery.

A block arriving without its declaration is bounced and re-sent, not read.

Contiguous lines are delivered as one block replacing the range. Where two changes sit apart, re-pasting unchanged text between them to make one range is cheaper than two deliveries.

Agents cannot talk to each other. The user is the bus: every message between the chief and a production run passes through the user, and names sender and recipient in its first line. State lives in the store files — a fact not written to a file is re-asked, not recalled.

Every instruction names its performer in the first line. An instruction that names none is bounced before its block is read; the same block pasted into the wrong performer's file is the failure the naming prevents.

Every handoff of chief duties carries the store — repo, branch, and the link for each file in play, under one heading. A handoff without the store is bounced before its blocks are read; the incoming chief fetches what it needs and requests a paste only where a link fails. Links are read-through under 4 — the header in the file is still the identity.

EDIT ADDRESS — every instruction to change a file opens with a labelled list, one field per line, in this order: File, Location, Begins, Above, Below, Blank. File is the path. Location is the line number and whether the edit replaces that line or sits after it. Begins is the first words of the target line. Above and Below are the first words of the lines either side, or NONE at a file edge. Blank is one of ABOVE, BELOW, BOTH or NEITHER, and it is the blank-line statement. The anchor words lead and the number follows; where the two disagree the anchor wins and the number is re-taken. An instruction missing a field, or carrying the list out of order, is bounced before the block is read, and the file is not touched.

3. POSITION AND INSTRUMENTS

Position comes from the blame page, which is never cached. Content comes from the blob page or the contents API, never from raw. Whitespace comes from the compare patch — the only instrument that shows it; base64, raw and rendered markdown all drop or add it. A line count comes from the blob page header, never from a count in chat.

Line numbers are never estimated and never carried forward across a commit.

A producer supplies the anchor, never the number: it quotes the line it means, and the chief takes the number from the live blame page at apply time. A number sent from production is a convenience and is re-taken; an anchor without a number is complete.

4. PIN RULE

A version is pinned by pasting it whole into the chat. The pin is the pasted copy, not a file name and not a URL.

A pinned version does not move. A new version is a new pin; the old one is superseded, not edited.

Diff runs on every pin change: the outgoing version against the incoming, reporting dropped, replaced, orphaned, broke-by-reference, garbled, relocated, notation, and anything missed. Nothing is accepted until the diff is clean and the findings are numbered.

If a version is sourced from a URL rather than a paste, the URL is read-through and mutable — fetch it, quote the version string and hash at the top of the file, compare to the pin, and report a mismatch before use. The header inside the file is the identity; a fixed filename is mutable.

A file that carries a version rotates its prev slot on every bump. The prev slot rotates with the bump, byte for byte, before the new version lands.

A version moves only when production work lands. Additions that change nothing production does — register entries, subject notes — do not bump it, and the header stays where it is.

5. WRITE PATH

Paste is the write path. No automated write exists and no in-chat page has landed one. Write in blocks short enough to survive copy, each ending on a checkable line.

Capture before apply. Production output lands in a scratch file first, one item per block, verbatim, and stays there until the items are placed. A scratch file carries no VERSION and no HASH and is never cited as a source; it is debris once its items are landed.

6. VERIFY LANDED

A paste is a claim; the commit is the fact. Nothing is verified on a paste — fetch the committed file and read it back before anything follows.

Fetch the file and confirm version and hash before the next job. Never brief the next version on an unverified baseline.

A fetch that returns the file counts as landed — blob page, contents API or raw alike. Structure is confirmed on the blob page, whitespace on the compare patch.

A commit is verified, not assumed. The verification is the artifact.

7. FILE EXTENSION

Store files may carry .md or .mf. Try both. A 404 on one extension is not a missing file.

The header inside the file is the identity. A rename exists in the UI, so a wrong extension is correctable rather than permanent.

8. REGISTER

The register is a store file, register.md. It is quoted, never a chat and never memory.

One sequence for all performers. Numeric order, never renumbered, never skipped. Dead numbers keep their slot and are never reused. Sort on the STATUS field.

Every entry carries ID, version, section, what is wrong, status. No prose entries. One entry per pass. An entry is broken at the sentence, one sentence to a line, never left as one long line. Before the commit, read the last three words of the final line back against the block; a mismatch is returned and the entry re-sent.

RECONSTRUCTED entries may not be quoted verbatim until re-confirmed.

Arithmetic comes from the register, never from a running count in chat: the next free number is the highest number plus one, and the count is the length of the number set. Where arithmetic and the register disagree, request a commit rather than guess.

Known failure classes to watch for on every read:

- A rule that contradicts another rule.
- A cross-reference that does not resolve.
- A reinstated 1080 line re-clipped because the floor was dropped with it.
- A gate applied to the wrong thing.
- A record marked reconstructed and later quoted as verbatim.
- A reference slot added to 1A and left out of the intake, the pre-flight or the prompt rules.

9. REBUILD LIST

The assistant maintains it. The user does not. It is the running record of every chapter built, what it was built from, and what it is waiting on.

Each chapter gets a line at creation: chapter number, zone, engine used, whether the frame came from the set or a last-frame chain, and status — draft, rebuilt or blocked.

A chapter built on an overridden engine carries the override, the reason and which trigger (craft 1A). A chapter built on a superseded reference set is flagged and re-checked, not assumed.

The list is the source of truth for what still needs a 1080 pass. A chapter not on the list is not tracked and is treated as unbuilt.

10. BOUNCE

A message missing any gate-block line is returned unread, with the line named. The bounce is the enforcement; quality is not judged on a message that fails presence.

Two bounces in a row and the gate has lapsed: the whole of craft.md is re-read from the top before anything else, and the lapse is logged.

11. VERSION LOG

1.3 — channel and capture: agents cannot talk, the user is the bus, state in the files at 2 — S1. Performer named in the first line, unnamed instruction bounced, at 2 — S2. The store travels with the handoff at 2 — S3. The anchor is the producer's and the number the chief's at 3 — S4. Capture into a scratch file before apply, never cited, at 5 — S5. No other change.

1.2 — delivery and register: the EDIT ADDRESS list at 2, naming file, line, anchor, neighbours and blank-line state before every edit. At 8, one entry per pass, a sentence to a line, and the last three words read back before commit — F-132. No other change.

1.1 — delivery and versioning: the paste-is-a-claim rule at 6, contiguous ranges as one block at 2, the no-bump-for-additions rule at 4. No other change.

1.0 — first cut. Chief SOP created off the 1.7 split. Carries RULE FORM, DELIVERY, the instruments, the pin rule, write path, verify landed, file extension, the register rules, the rebuild list and the bounce. Pairs with craft 1.7. Pair-pin retired: craft and this file now move independently.


