VERSION: 1.5
HASH: reg-1.5-a
REGISTER — Heather project. One sequence for all performers; a performer is named in an entry only where the finding is specific to one.
Numeric order, never renumbered, never skipped. Sort on the STATUS field.
STATUS INDEX
  DEFECT: F-09 F-10 F-19 F-20 F-25 F-26 F-61 F-62 F-63 F-64 F-65 F-67 F-68 F-69 F-70 F-71 F-72 F-73 F-74 F-75 F-76 F-77 F-78 F-79 F-80 F-81 F-84 F-85 F-86 F-87 F-88 F-89 F-90 F-91 F-92 F-93 F-94 F-95 F-96
  ADVISORY: F-21
  PROPOSAL: F-11 F-12
CLOSED: F-01 F-02 F-03 F-04 F-05 F-06 F-14 F-18 F-22 F-23 F-24 F-27 F-66 F-82 F-83 F-97 F-98 F-99 F-100 F-101
  DEAD: F-07 F-08 F-13 F-15 F-16 F-17 F-28 F-29 F-30 F-31 F-32 F-33 F-34 F-35 F-36 F-37 F-38 F-39 F-40 F-41 F-42 F-43 F-44 F-45 F-46 F-47 F-48 F-49 F-50 F-51 F-52 F-53 F-54 F-55 F-56 F-57 F-58 F-59 F-60
Dead numbers keep their slot and are never reused.
RECONSTRUCTED entries may not be quoted verbatim until re-confirmed.

F-01 — DEFECT — CLOSED (content). previous.md was empty at 1.1 and no outgoing version was held. previous.md has carried the outgoing slot since 1.3; as of this revision it holds 1.4-c, with 1.3 at previous2.md. Corrected at 1.2.
F-02 — DEFECT — CLOSED (1.1 repair). current.md truncated at two thirds of Craft, §2–§5A absent.
F-03 — DEFECT — CLOSED (1.1 repair). Craft §11 tail truncated in the same write. Inferred from the 1.1 log.
F-04 — DEFECT — CLOSED (1.3 write). The token-driven in-chat write page never landed a write.
F-05 — DEFECT — CLOSED (1.3 write). Long code blocks truncate on copy.
F-06 — DEFECT — CLOSED (1.3 write). No verify step existed, so a write was assumed landed without a fetch.
F-07 — DEAD — REFERENCED-NOT-RECORDED.
F-08 — DEAD — REFERENCED-NOT-RECORDED.
F-09 — DEFECT — OPEN — RECONSTRUCTED — not verbatim. Intake chest line reads 34C and is obsolete against the set.
F-10 — DEFECT — OPEN — RECONSTRUCTED — not verbatim. Face block must be written from a rendered frame, not the photograph.
F-11 — PROPOSAL — OPEN — RECONSTRUCTED — not verbatim. Collapse the Craft/Process pair to a single file.
F-12 — PROPOSAL — OPEN — RECONSTRUCTED — not verbatim. previous.md is redundant against the version log.
F-13 — DEAD — REFERENCED-NOT-RECORDED.
F-14 — DEFECT — CLOSED (Wan confirmed). Engine lane unproven; closed at 15/18 with declared drift and mitigations, Seedance excluded at admission.
F-15 — DEAD — REFERENCED-NOT-RECORDED.
F-16 — DEAD — REFERENCED-NOT-RECORDED.
F-17 — DEAD — REFERENCED-NOT-RECORDED.
F-18 — DEFECT — CLOSED (1.4-b). §0A. File created as current.mf; documented URL 404s. A rename exists in the UI though not via API, so a wrong extension is correctable rather than permanent.
F-19 — DEFECT — OPEN. Part-joint blank lines lost; Part D header indented. Source fix: a transfer block never splits a part joint; the joint is carried whole inside one block, and every block boundary sits on a blank line. Cites F-25 and F-26.
F-20 — DEFECT — OPEN. Process §4 log indentation inconsistent between halves. The Craft log sets its newest entry off with a blank line and the Process log runs its entries together; the 1.4-c paste also dropped one leading space from three log entries, repaired in the same revision. Closes when both halves use one blank-line structure and one indent.
F-21 — ADVISORY — OPEN. Lines too long to read on a phone; held for the next edition.
F-22 — DEFECT — CLOSED (1.4-b). §0A. A raw fetch served a stale cached copy three times, once across a cache-buster, so a blank line that existed read as missing and was twice reported absent. The blob page confirmed it with line numbers. Rule: content checks on raw, structure checks on the blob page, whitespace checks on the compare patch. The blob is a complete replacement for the structure check, not a workaround, and raw still serves content. Base64 and rendered markdown both fail on whitespace; the compare patch is the only instrument that shows it. The document legs landed at 1.4-c; register and document now carry the same three.
F-23 — DEFECT — CLOSED (1.4-b). 1B, A3. Cross-reference to §7.7, a section that never existed, cited from both 1B and A3. Number retired; the tone text sits verbatim at A3 and 1B points at it.
F-24 — DEFECT — CLOSED (1.4-b). 1B. 1B's reference count contradicted the five mandatory slots in 1A. Ruled per-shot and settled; 1A and the four-label rule unchanged.
F-25 — DEFECT — OPEN. 7.3/7.4 joint. The blank-line count at the joint does not survive the paste: lost in one instance, gained in another. One class, both directions. Cites F-19; the source fix is F-19's.
F-26 — DEFECT — OPEN. Whitespace at four locations: 7.3/7.4 joint, STATUS INDEX, EOF, log block. Pre-existing since 1.0, not a 1.1 regression; a fresh log-block instance occurred at 1.4-c and was repaired in the same revision. NOT an occurrence of the F-19 class — a different defect at the same seam. The separator line at the joint holds two spaces rather than being empty; the file ends on two trailing spaces with no final newline; the index rows carry a two-space indent from which the ADVISORY row rags; and the log entries carry the same indent, which a whole-line replacement drops most readily. Closes when the separator line is empty and the file ends on one newline. Cites F-19 and F-25 for location only.
F-27 — DEFECT — CLOSED (1.4-b). A3. A3 stated tone as an absolute only, which under-lights a reference, and omitted the relationship clause. Rewritten at 1.4-b.
F-28 — DEAD — REFERENCED-NOT-RECORDED.
F-29 — DEAD — REFERENCED-NOT-RECORDED.
F-30 — DEAD — REFERENCED-NOT-RECORDED.
F-31 — DEAD — REFERENCED-NOT-RECORDED.
F-32 — DEAD — REFERENCED-NOT-RECORDED.
F-33 — DEAD — REFERENCED-NOT-RECORDED.
F-34 — DEAD — REFERENCED-NOT-RECORDED.
F-35 — DEAD — REFERENCED-NOT-RECORDED.
F-36 — DEAD — REFERENCED-NOT-RECORDED.
F-37 — DEAD — REFERENCED-NOT-RECORDED.
F-38 — DEAD — REFERENCED-NOT-RECORDED.
F-39 — DEAD — REFERENCED-NOT-RECORDED.
F-40 — DEAD — REFERENCED-NOT-RECORDED.
F-41 — DEAD — REFERENCED-NOT-RECORDED.
F-42 — DEAD — REFERENCED-NOT-RECORDED.
F-43 — DEAD — REFERENCED-NOT-RECORDED.
F-44 — DEAD — REFERENCED-NOT-RECORDED.
F-45 — DEAD — REFERENCED-NOT-RECORDED.
F-46 — DEAD — REFERENCED-NOT-RECORDED.
F-47 — DEAD — REFERENCED-NOT-RECORDED.
F-48 — DEAD — REFERENCED-NOT-RECORDED.
F-49 — DEAD — REFERENCED-NOT-RECORDED.
F-50 — DEAD — REFERENCED-NOT-RECORDED.
F-51 — DEAD — REFERENCED-NOT-RECORDED.
F-52 — DEAD — REFERENCED-NOT-RECORDED.
F-53 — DEAD — REFERENCED-NOT-RECORDED.
F-54 — DEAD — REFERENCED-NOT-RECORDED.
F-55 — DEAD — REFERENCED-NOT-RECORDED.
F-56 — DEAD — REFERENCED-NOT-RECORDED.
F-57 — DEAD — REFERENCED-NOT-RECORDED.
F-58 — DEAD — REFERENCED-NOT-RECORDED.
F-59 — DEAD — REFERENCED-NOT-RECORDED.
F-60 — DEAD — REFERENCED-NOT-RECORDED.
F-61 — DEFECT — OPEN. Pointer B6 — adhesion stated to skin and tongue alike, rebound forbidden.
F-62 — DEFECT — OPEN. Pointer B5 — cord thinned to pencil lead, bursts under a second, slit dry between.
F-63 — DEFECT — OPEN. Pointer 7.4 — camera at his pubic bone, vulva presented at the open, entrance named against the navel.
F-64 — DEFECT — OPEN. Pointer 7.5 — base buried in his pubic hair, his hip and thigh in the bottom corner.
F-65 — DEFECT — OPEN. Pointer 7.5 — corner origin restated every pass, never rebuilt from centre.
F-66 — DEFECT — CLOSED — already covered. Pointer 1C.
F-67 — DEFECT — OPEN. Pointer 3 — vertical written into the framing, not declared as a ratio.
F-68 — DEFECT — OPEN. Pointer 3 — sound continuous and level, silence forbidden at every point.
F-69 — DEFECT — OPEN. Pointer 0 — whole file read before every build, statement after the prompt.
F-70 — DEFECT — OPEN. Pointer 7.4 — full travel stated, glans clear at the top, hips vertical.
F-71 — DEFECT — OPEN. Pointer 2 — seam cut on a velocity reversal, never mid-travel.
F-72 — DEFECT — OPEN. Pointer 10 — interlude closes a join; bridge is fallback only.
F-73 — DEFECT — OPEN. Pointer 10 — a light change at a join is graded, not rebuilt.
F-74 — DEFECT — OPEN. Pointer 9 — accepted is not rendering; the send stays unconfirmed until it happens.
F-75 — DEFECT — OPEN. Pointer 7.5 — open on the action already running, no frame-lock hold.
F-76 — DEFECT — OPEN. Pointer B1 — one bead origin, named, with the spurt arriving over it.
F-77 — DEFECT — OPEN. Pointer 1.0 — frame saved the moment it is needed, its role written to the ledger.
F-78 — DEFECT — OPEN. Pointer 0 — an unlabelled attachment is read as the last thing requested and stated back.
F-79 — DEFECT — OPEN. Pointer 0 — one set at a time, comment before the next.
F-80 — DEFECT — OPEN. Pointer 0 — no spend without an explicit go; a comment is not one.
F-81 — DEFECT — OPEN. Pointer 0 — the read statement sits after the prompt, unasked.
F-82 — DEFECT — CLOSED — already covered. Pointer 1.0.
F-83 — DEFECT — CLOSED — already covered. Pointer 1B.
F-84 — DEFECT — OPEN. Pointer 3 — findings routed to the chief as self-contained drafts, unnumbered.
F-85 — DEFECT — OPEN. Pointer m-01-valerie.md, piercings — carried as a fault, navel bar or small earrings allowed, no clusters, nothing facial.
F-86 — DEFECT — OPEN. Pointer 0 — production and construction are separate chats; a frozen performer stays frozen.
F-87 — DEFECT — OPEN. Pointer 1A — parts built and judged separately, then assembled.
F-88 — DEFECT — OPEN. Pointer 3 — target named anatomically, with the side of frame and its extent.
F-89 — DEFECT — OPEN. Pointer 1.0 — salvage text pasted apart from images so the files can go.
F-90 — DEFECT — OPEN. Pointer 0 — spent media deleted once the frames are grabbed and the text saved.
F-91 — DEFECT — OPEN. Pointer 9 — a redo is a new draw; judge the prompt, not the delta.
F-92 — DEFECT — OPEN. Pointer 9 — build short and join; a long single shot is not a stress test.
F-93 — DEFECT — OPEN. Pointer 7.3 — open already joined and roll into the mount, never stage the join.
F-94 — DEFECT — OPEN. Pointer 7 — light fixed in writing before the build, identical across the set.
F-95 — DEFECT — OPEN. Pointer 7 — one standing set, reused and recorded, never re-invented.
F-96 — DEFECT — OPEN. Pointer 0 — warn before compaction, land everything, move chat, archive the old.
F-97 — DEFECT — CLOSED (1.3 repair). COVERAGE falsified by the 1.2 rebuild: dead count stated as six against thirty-nine, and "Everything below F-09 is second-hand" against 69 landed entries. Rewritten at 1.3.
F-98 — DEFECT — CLOSED (1.4 repair). The 1.3 COVERAGE replacement left the original terminal period in place behind the new line's own, doubling it at the foot. Corrected at 1.4.
F-99 — DEFECT — CLOSED (1.4-d). §8. The empty-mouth line read "or to prevent it reading as coming out of her" — subject lost, clause ungrammatical. Rewritten to "so the load does not read as coming out of her mouth."
F-100 — DEFECT — CLOSED (1.4-d). §11, both halves. The Appendix C addition and its 1.0 pointer landed without a log line, and the header hash stayed at 1.4-c across three amendments. Class: a change made without its own record. Logs amended and hash bumped to 1.4-d.
F-101 — DEFECT — CLOSED (1.1-b). m-01 1.1 pass: the file had no header, freeze record or slot table, the paste then dropped the whole tail from ANATOMY down, and the register went unwritten in the same pass. All three closed together — header, FREEZE and SLOTS added at 1.1-b, and the register written in the same pass. Tail reconstructed at 1.5; not verbatim.
F-102 truncated created-performer gate — closed
F-103 bare LIKENESS and RETROACTIVITY headings — closed
F-104 stale 1.4 part headers and PAIRED WITH — closed
F-105 truncated F-101 entry citing a nonexistent 1.1-b — closed
F-106 SILENT-VOCAL
F-107 7.4 arch frame
F-108 §7.7 aftermath
F-109 6.5 closer air
F-110 §7.8 arch sequence
F-111 Valerie VOICE
F-112 fixed closer
F-113 EOF truncation at the bad delete — closed
F-114 log order in the Process log — closed
F-115 frozen frame contradicts the spec on tattoos, barbells, hair colour — open
F-116 set structure inside the model spec — open

COVERAGE. Thirty-nine numbers are dead in production — F-07 F-08 F-13 F-15 F-16 F-17 and F-28 to F-60 — and four are reconstructions. F-01 to F-08 are second-hand. The register held no store file until 1.2 and was recoverable only from a production chat session summary; it is a store file now, and it is quoted rather than a chat. F-09 to F-12 are re-confirmed or re-worded by the chief before any verbatim quote. Corrected at F-97.
