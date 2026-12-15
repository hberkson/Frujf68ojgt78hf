VERSION: 1.11
HASH: reg-1.11-a
REGISTER — Heather project. One sequence for all performers; a performer is named in an entry only where the finding is specific to one.
Numeric order, never renumbered, never skipped. Sort on the STATUS field.
STATUS INDEX
 DEFECT: F-09 F-10 F-19 F-20 F-25 F-26 F-61 F-62 F-63 F-64 F-65 F-67 F-68 F-69 F-70 F-71 F-72 F-73 F-74 F-75 F-76 F-77 F-78 F-79 F-80 F-81 F-84 F-85 F-86 F-87 F-88 F-89 F-90 F-91 F-92 F-93 F-94 F-95 F-96 F-115 F-116 F-117 F-118 F-119 F-120 F-121 F-122 F-123 F-124 F-125 F-126 F-127 F-128 F-129 F-130 F-134 F-153 F-154 F-155 F-156 F-157 F-158 F-160 F-161 F-162 F-163 F-164 F-165 F-166 F-168 F-169 F-170 F-171 F-172 F-173 F-174 F-175 F-176 F-177 F-178 F-179 F-180 F-181 F-182 F-183 F-184 F-185
  ADVISORY: F-21
  PROPOSAL: F-11 F-12

  CLOSED: F-01 F-02 F-03 F-04 F-05 F-06 F-14 F-18 F-22 F-23 F-24 F-27 F-66 F-82 F-83 F-97 F-98 F-99 F-100 F-101 F-102 F-103 F-104 F-105 F-106 F-107 F-108 F-109 F-110 F-111 F-112 F-113 F-114 F-131 F-133 F-135 F-136 F-137 F-138 F-139 F-140 F-141 F-142 F-143 F-144 F-145 F-146 F-147 F-148 F-149 F-150 F-151 F-152 F-159 F-167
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
F-80 — DEFECT — OPEN. Pointer 0 — no spend without an explicit go; a comment is not one. Occurrence 2026-12-13: five consecutive fires in the Katie rebuild with no go.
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
F-101 — DEFECT — CLOSED (1.3). m-01 1.1 pass: the file had no header, freeze record or slot table, the paste then dropped the whole tail from ANATOMY down, and the register went unwritten in the same pass. All three closed together — header, FREEZE and SLOTS added at 1.3, and the register written in the same pass. Tail reconstructed at 1.5; not verbatim.
F-102 — DEFECT — CLOSED (1.5-b). 1A PASS/FAIL GATE. The created-performer gate was truncated mid-sentence at "judged at full size against the written", so the clause governing created performers had no predicate. Restored with the on-spec gate and the single-miss rule.
F-103 — DEFECT — CLOSED (1.5-b). 1A. LIKENESS and RETROACTIVITY stood as bare headings with no body, so the heading pointed at nothing. Both bodies restored.
F-104 — DEFECT — CLOSED (1.5-b). Part A–D banners and both PAIRED WITH lines. The banners still read "CRAFT — 1.4 — PART x of D" at 1.5-a, and the pair lines survived the collapse of the pair. All six corrected.
F-105 — DEFECT — CLOSED (1.5). Register, F-101. The entry was truncated mid-sentence and cited a version, 1.1-b, that never existed. Tail written, citation moved to the version the fix actually landed at.
F-106 — DEFECT — CLOSED (1.5-a). 6.1. SILENT-VOCAL: a beat carrying a non-verbal vocal takes no line and is marked at the beat sheet, with the mid-clip "Oh God" as the canonical instance and a stated duration floor.
F-107 — DEFECT — CLOSED (1.5-a). 7.4. ARCH FRAME: the orgasm arch gets its own wider frame with a ceiling band and its own start frame, and the arch is stated to stay inside it.
F-108 — DEFECT — CLOSED (1.5-a). 7.7. AFTERMATH: sequence fixed, camera locked and wide, full weight down, four segments, no action performed.
F-109 — DEFECT — CLOSED (1.5-a). 6.5. CLOSER AIR: three seconds of SILENT-VOCAL air behind a closer; a segment may not end on the closer's own cut.
F-110 — DEFECT — CLOSED (1.5-a). 7.8. ORGASM ARCH as its own beat sequence: three beats, spine-only motion, hips seated, one vocal across the sequence.
F-111 — DEFECT — CLOSED (1.3). m-01 PHYSICAL. The spec carried no voice, so register was left to the writer each chapter and the moan and scream behaviour drifted. VOICE written: low for the frame, light smoker's grain, consonants soft, moans starting low and staying low, the scream held 3s or longer and breaking to breath rather than tapering.
F-112 — DEFECT — CLOSED (1.3). m-01 READS AS. No fixed close existed, so the closer was improvised per chapter and the name's single use drifted. CLOSER — FIXED written: "Now it's your turn, Howard," low and unhurried on the last half-second, eyes to camera, and no other line in the scene using his name.
F-113 — DEFECT — CLOSED (1.5-b). EOF. A bad delete at 1.5-a took the file's tail — 6.1 SILENT-VOCAL, 6.5 CLOSER AIR, 7.7, 7.8 and the 1.5 log entry — leaving the file 504 lines against 564. Restored whole at 1.5-b.
F-114 — DEFECT — CLOSED. Process §4. A log entry landed out of order against the sequence, so the log read as though a later change preceded an earlier one. Closed by reordering. Version UNVERIFIED.
F-115 — DEFECT — OPEN. m-01 PHYSICAL. The frozen frame #1 contradicts the spec on three counts: tattoos, nipple barbells, hair colour. Tattoos ruled tolerated for this performer on the ground that production outranks them, with the general rule restored in craft; barbells ruled a failure, carried as a build negative and the frame marked accepted-with-fault; hair colour still open — copper against "never ginger" is the frame's own reading to settle. Not closed by the retouch of #1 until this entry says so.
F-116 — DEFECT — OPEN. m-01 GENERATION PLAN, step 3 the seam. Set structure sits inside the model spec: the canonical set, its expressions and its anatomy states are written as plan steps rather than as a reusable template, so a second model would duplicate all of it. Splits to a template file at the second model; step 3 is where the cut runs.

F-117 — DEFECT — OPEN. C7. CANNOT ASSESS has no rule and is being read as a pass — a marks row cleared on a frame with both forearms and both nipples out of frame, a tattoo passed on a frame that could not show it. CANNOT ASSESS is not a pass: the row fails, and the frame is re-cropped to include the mark or the mark assessed on a frame that shows it.
F-118 — DEFECT — OPEN. 2A step 8. Nothing reconciles a mark arriving inside the accepted frame; found after material exists, the only options left are a full retouch or an inconsistency. At freeze every visible mark in the frame is retouched out before the set is built, or written into the spec at that moment.
F-119 — DEFECT — OPEN. A4. "Edit models redraw, they do not part it" is scoped to the vulva, yet every edit pass on #1 has moved the jaw, the eye size and the nose. A4 generalises with the vulva kept as its instance; a frozen face is retouched for surface only and identity is re-checked at full size after any edit.
F-120 — DEFECT — OPEN. 1A #1. "Nothing below the collarbones" is unenforceable as a generation instruction; five consecutive failures across two engines resolved to chest in frame. The line becomes a post-crop at the clavicle, cut named.
F-121 — DEFECT — OPEN. 2A step 4. "Seed-lock it" has no meaning for a candidate grabbed from a run. Where the candidate is a grab, the stored frame plus the start and end frames are the lock, and the run is deleted only after all three are saved.
F-122 — DEFECT — OPEN. 1A. Nothing requires the five slots to carry one face, so a set assembled from five different women passes as complete. Face-consistency check at assembly, #1 arbiter.
F-123 — DEFECT — OPEN. 1A #3. "Areolae small and pink" has no measure, so a large puffy areola passes on colour alone. Relative mark: areola against nipple, areola against breast width.
F-124 — DEFECT — OPEN. 1A #3. Collarbone-to-underboob is stated and unenforced; a frame running chin to navel passes and carries the mouth into a slot that must not carry the face. The crop is a failure condition, not a note.
F-125 — DEFECT — OPEN. 1A #4. The slot names limb length and nothing else; two candidates disagreeing on hips, stance and thigh mass have no arbiter. Proportion and stance both carry marks, and stance breaks a tie.
F-126 — DEFECT — OPEN. 1A #2. "30-45 degrees" has no failure mark at either end; a near-profile at eighty and a near-frontal at fifteen both pass as three-quarter. Outside 25-50 the frame fails the slot.
F-127 — DEFECT — OPEN. 1A/1B. Where a face reference and a body reference disagree on skin tone, nothing says which wins, so the body reference wins by default and drags a pale-cool face warm. The face reference owns tone; the body reference owns build only and its tone is discounted.
F-128 — DEFECT — OPEN. 1A #5. Labia length without character lets two irreconcilable frames both pass — smooth and thin against frilly and corrugated. Character is named in the intake and the performer spec names which is canonical.
Amended at 1.11: Katie's character is named canonical — long, soft and softly frilled, per the standing frame — and the spec is the source, so the smooth-and-thin reading no longer passes on her.
F-129 — DEFECT — OPEN. 1A. The cock is a fixed asset in every chapter with no slot, no framing, no count and no rule against a second source carrying it. His asset takes a slot: side profile, dorsal, head close-up, on the set's ground and light.
F-130 — DEFECT — OPEN. 1A. No hands are described and no slot carries them, though the load test needs a hand and the hand rule depends on one. A hand frame is a load-test fixture.
F-131 — DEFECT — CLOSED (1.8). B3, B7, §8. B3 fixes a cone and B7 a thread with neither carrying a proportion, and §8 wants strands tapering downward while the fluid reference tapers upward. B3 gains a cone proportion against her face width, B7 a thread proportion against the landed mass, and §8's taper is corrected to B1 so it runs along the flight rather than down.
F-132 — DEFECT — CLOSED (sop 1.2). sop §8. Register entries are one long line and truncate on paste, three times in one session. One entry per pass, broken at the sentence, and the last three words of the final line checked before commit. Landed at sop 1.2: the rule at §8, the EDIT ADDRESS list at §2.
F-133 — DEFECT — CLOSED (1.8). Rebuild list. Craft calls the list the source of truth and has the assistant maintain it, but no file exists, so it lives in chat and dies with the chat. The list becomes a store file, rebuild.md, cited from craft 0 and 2B. Landed: rebuild.md created, cited at 0, 0B, 0A, 1A and 2B, with the 2B line carrying the duty to enter a pass before it runs.
F-134 — DEFECT — OPEN. m-01, F-115. The retouch of #1 cannot close F-115 on its own; the entry says so. m-01 1.4 carries the tattoo tolerance, the forearm marks as a pass criterion, the hair settled to the frame's reading, and #1 accepted-with-fault. F-115 closes against m-01 1.4 by citation, not against the retouch.
F-135 — DEFECT — CLOSED (sop 1.3). sop §2.
No rule said how the chief and a production run reach each other, so handoffs assumed recall across separate chats.
Agents cannot talk; the user is the bus, and every message names sender and recipient in its first line.
State lives in the store files, and a fact not written to a file is re-asked.
Landed at sop 1.3, §2.
F-136 — DEFECT — CLOSED (sop 1.3). sop §2.
Nothing required an instruction to name its performer, so a block could be pasted into the wrong file and read as valid.
Every instruction names its performer in the first line; one that names none is bounced before its block is read.
Landed at sop 1.3, §2.
F-137 — DEFECT — CLOSED (sop 1.3). sop §2.
A handoff omitted the store, so the incoming chief had to ask for a body a link would have served.
Every handoff of chief duties carries repo, branch and the link for each file in play, under one heading; without it the handoff is bounced.
Landed at sop 1.3, §2.
F-138 — DEFECT — CLOSED (sop 1.3). sop §3.
A number sent from production was treated as usable, though numbers drift against the file between the send and the apply.
A producer supplies the anchor and the chief takes the number from the live blame page at apply time; a number is a convenience and is re-taken.
Landed at sop 1.3, §3.
F-139 — DEFECT — CLOSED (sop 1.3). sop §5.
Production output existed only in chat, so compaction took unlanded items with it.
Output lands in a scratch file first, one item per block, verbatim, and stays until placed; a scratch file carries no VERSION or HASH and is never cited.
Landed at sop 1.3, §5.
F-140 — DEFECT — CLOSED (m-02 1.4). m-02 SLOTS.
A framing row could say a breast was square to the lens and nothing else, so the verdict was unfalsifiable.
Two frames were failed as square that stood at thirty and thirty-five degrees, areolae elliptical and half-turned away.
The areola's shape is the check — circular is square, ellipse is turned — and the degrees are written down.
Rule landed at m-02 1.1.
Re-judged at full size, neither verdict held as written: the near breast was square on one and turned on the other, and both were inside the band.
02L fills #2 and 02R is held as #3's carrier. The areola's shape and the degrees are written before any fail is called.
Closed against the re-judge, not against the rule alone.
F-141 — DEFECT — CLOSED (m-02 1.1). m-02 PHYSICAL.
Hips were carried as "shapely", which measures nothing.
Width holds at 1.46 head heights, the outer curve carried through the trochanter with a break at the waist, so the line is a curve and not a straight fall.
Shapely is that curve; thicc is any width past 1.46.
Landed at m-02 1.1.
F-142 — DEFECT — CLOSED (m-02 1.1). m-02 SLOTS.
Nothing said what 5b and 5a each take, so acceptance was a matter of whoever judged.
5b takes the standing frame with the near breast irrelevant; 5a takes the held-open end of a run and the interior is its whole job, the mons permitted to go.
Fingers hold to the end with no release.
Landed at m-02 1.1.
F-143 — DEFECT — CLOSED (m-02 1.1). m-02 ANATOMY, NEVER.
Regrowth was accepted from the 5b source but nothing recorded it, and the NEVER list still forbade the stubble shadow the accepted frame carries.
Acceptance is written at ANATOMY and the NEVER list reads patchy stubble only.
Landed at m-02 1.1.
Amended at 1.11: the even-stipple promise is dropped at ANATOMY and the frame's own stubble, patchiness included, is the spec. The NEVER list still reads patchy stubble only.
F-144 — DEFECT — CLOSED (m-02 1.1). m-02 PHYSICAL.
The spec contradicted the likeness on tone and freckling, 35 read sparse against 39's dense, and moles were forbidden on a body that carries them.
Cool base holds; the warm flush is hers and is carried in the frame, not graded out.
Freckles are dense on face and chest and thin to single dots on the arms, and the moles are left alone.
NEVER drops moles and reads tan skin or an all-over warm cast.
Landed at m-02 1.1.
F-145 — DEFECT — CLOSED (m-02 1.1). m-02 GENERATION PLAN.
The 45 was built in one pass, which overshoots the angle and stalls the projection together.
Stage one is the angle alone with nipples frozen, corrected ten degrees per pass off the best frame; stage two is projection alone off the chosen frame.
The carrier pass is named, near breast edge-on with its nipple clear of the silhouette.
Landed at m-02 1.1, step 5.
F-146 — DEFECT — CLOSED (m-02 1.1). m-02 GENERATION PLAN.
1080 was reached by upscaling, which invents what it lacks exactly at the labial edge and the seam.
1080 is a rebuild: draft at 720, and on a passing beat regenerate the start frame from the set and repeat at 1080.
Upscaling serves inspection only, never the archive.
Landed at m-02 1.1, step 6.
F-147 — DEFECT — CLOSED (m-02 1.1). m-02 SLOTS.
Nothing stated that a vulva frame carries across models, so the practice read as accidental and each new pale model would render the hard thing again.
Reuse is already the practice — katie and valerie carry the same standing vulva frame — and a frame is rendered anew only where the anatomy differs, small inner labia being what forces it.
Reuse copies the frame into the model's own reference set, so the copy is hers to retouch and no other model moves.
The rule is written as reuse by default where length, character and tone band match; a different band or character takes a pair of its own.
It arrived written against a #5 parent that does not exist, so 5a and 5b were named in the rows to give it an address.
Landed at m-02 1.1.
F-148 — DEFECT — CLOSED (m-02 1.2). m-02 SLOTS, ANATOMY.
BREAST-01 carried "size and shape spec" with nothing behind it; the backing text existed only in ANATOMY and the row did not reach it.
The row now points at the base and shape paragraph and the set width.
Landed at m-02 1.2.
F-149 — DEFECT — CLOSED (m-02 1.2). m-02 SLOTS, ANATOMY.
BREAST-02 carried "profile and projection" with nothing behind it, and the nipple-length lock was unreachable from the row.
The row now points at the profile paragraph and the length lock.
Landed at m-02 1.2.
F-150 — DEFECT — CLOSED (m-02 1.2). m-02 header, SLOTS, GENERATION PLAN.
The BREAST-01 and BREAST-02 pointer edits landed without the 1.2 bump, so the header still read 1.1 and F-148 and F-149 cited a version that did not exist.
Both rows also pointed at lines that did not carry their claims — 71 is the regrowth acceptance and 73 the base and shape; 77 is set width and the length lock is 79.
Step 2 of the plan still listed 5b, BREAST-01 and BREAST-02 as to build after all three had landed.
Header bumped to 1.2, the three rows repointed to 73, 75, 77 and 79, and step 2 cut to 2, 3, 4.
Landed at m-02 1.2; class F-100.
F-151 — DEFECT — CLOSED (m-02 1.2). m-02 SLOTS.
F-140 named two failed frames and the store held no identity for either, so the re-judge had nothing to point at.
The frames are Katie-Chest-02R-Primary, the #2 candidate, and Katie-Chest-02L-Reference, its back reference.
Landed at m-02 1.2.
F-152 — DEFECT — CLOSED (m-02 1.2). m-02 SLOTS.
5a carried two faults, warmth and wispy hair, with no decision recorded on either.
Both are accepted as the frame stands — no retouch, no re-render — and the light stubble shadow on the mons is accepted with them.
The shadow already sits inside F-143 and the ANATOMY paragraph that makes the 5b frame the spec, so no sheet change follows.
F-153 — DEFECT — OPEN. m-02 ANATOMY.
The vulva paragraph was written from a standing-front view no engine could parse, and two of its clauses said detach: "hanging past the outer lips and down between the thighs" pushes the lips into air, and "gathering into small soft folds rather than tapering clean" gave them no termination. "One small pale nub" became a ball on the end.
Rewritten structurally: an almond with a boundary at each end, the hood above and the posterior edge at the perineum, the lips inside those boundaries and terminating on the posterior edge, the jut at the top, the down-and-forward axis with the canal running back behind the pubic bone, width in millimetres.
Landed at m-02 1.2.
F-154 — DEFECT — OPEN. m-02 ANATOMY.
Projection was a band nothing met, so every body frame failed on it and passes were spent chasing a length no engine gives.
Projection is carried as an accepted fault and no frame fails on it. The band reads a fifth to a third, and the areola takes the ceiling at a third of breast width so the engine cannot trade one for the other.
Landed at m-02 1.2.
F-155 — DEFECT — OPEN. m-02 PHYSICAL.
Hips were held at 1.46 head heights, which cannot be counted off a jaw crop, so the number measured nothing and the engine built boyish hips.
The check moves to the shoulder in the frame: hips about seven-eighths of shoulder width, widest at the pubis and carried through the trochanter, thigh tapering below, no hollow and no second flare. A double hip is a fail.
Landed at m-02 1.2.
F-156 — DEFECT — OPEN. m-02 NEVER, PHYSICAL.
NEVER forbade an all-over warm cast and platinum or white hair, both of which the accepted set carries: the flush reaches the throat and chest by spec, and the braids go paper white at the platinum end.
NEVER now reads tan skin and paper-white hair. The colouring rule takes the range from pale platinum through soft and deeper gold, and dense freckles below the chest becomes sparse dots on the abdomen.
Landed at m-02 1.2.
F-157 — DEFECT — OPEN. m-02 PHYSICAL, PASS CRITERIA.
Eye colour read dark brown to near-black against a frozen frame that is grey-blue, and eye colour is a pass criterion, so every later frame would have failed on it.
Line rewritten to grey-blue off the frame, under the FREEZE clause that the spec moves where the frame disagrees.
Landed at m-02 1.2.
F-158 — DEFECT — OPEN. m-02 SLOTS.
The same frames carry two names — Katie-Chest-02R-Primary in the handoff and BREAST-02 in SLOTS — so a block was issued against a row that does not exist and the writer could not find the spot.
One name per frame across every file, and the row names the frame as the handoff does.
Landed at m-02 1.2.
F-159 — DEFECT — CLOSED (craft 1.9). craft 1C.
The F-135 paragraph landed twice, verbatim, at 1C, so the second copy read as a second finding and the entry counted twice against the file.
The second copy is cut at craft 1.9 and logged there.
Closed at craft 1.9.
F-160 — DEFECT — OPEN. Composite, both engines.
A body-wide edit seals the vulva. The signature is fixed and arrives whole: the seam seals to a slit, then fills to a puffy mound, and the inner tissue is gone. Both composite attempts did it.
The base holds the vulva, so the base is intact and the composites died. The vulva is restored at its own frame and returned at composite, and grooming waits until after the restore or it seals a third time.
Landed at craft 1.9 and m-02 1.4.
F-161 — DEFECT — OPEN. Chest, both engines.
At 880 wide the chest is about eighty pixels and a body-wide edit rebuilds it rather than transferring into it — round and high, with a shelf crease. qwen and firered did it identically, so it is scale and not model.
Both composites then overshot the areolae to half the breast width; the ceiling is a third, equal both sides, and the pair came back asymmetric both times.
The chest patch is generated at its own frame at its own scale and scaled at composite, form only, off the original and never off an edit.
Landed at craft 1.9 and m-02 1.4.
F-162 — DEFECT — OPEN. m-02 SLOTS.
The standing vulva frame is logged as the vulva source and it is a close-up with the lips closed and no fingers, so it is neither 5a nor 5b and it carries no position.
The gap is written here rather than papered: 5b still has no standing frame of its own, and the frame's lack of position is carried until one exists.
Landed at m-02 1.4.
F-163 — DEFECT — OPEN. Appendix AA1, AA4. Pale skin.
Pale skin is a prior in both still engines and lands warm, flushed or glossy. No wording holds it: ten fires at a chest moved the areola from 0.40 to 0.45 and back to 0.21 while the specular survived every one, and the flush survived a direct instruction to pull it back.
The reference is the patch for pale skin; the flush and the gloss go to grade.
Landed at craft 1.9, AA1 and AA4.
F-164 — DEFECT — OPEN. Appendix AA1, AA2. Breast form.
Full round breast form is a prior. Told fuller, the breasts come back swollen and domed; told smaller, flat and deflated. Neither reads as weight.
A reference that carries the form is the patch and is not restated. Given her own chest and told to restate it, the engine built a different one — unequal, lower, ringed in red.
Landed at craft 1.9, AA1 and AA2.
F-165 — DEFECT — OPEN. Appendix AA1, AA6. Standing vulva.
The standing vulva is a prior on every project: it comes back sealed to a slit, filled to a mound, or stubbed, and the failure arrives whole. Description holds a compact closed vulva and nothing longer.
The frame is built once from the best reference at its own scale and the frame becomes the spec; it is never described into existence.
Landed at craft 1.9, AA1 and AA6.
F-166 — DEFECT — OPEN. Appendix AA4. Ring and gloss.
Both engines draw a ring round any areola and put a specular on any pale surface. At composite scale the ring reads as a sticker and the sheen as plastic, and both are what makes a chain drift.
Neither is fixed by wording. The ring goes by transfer, or is blurred and desaturated at grade; the sheen is matted at grade.
Landed at craft 1.9, AA4.
F-167 — DEFECT — CLOSED (m-02 1.4, same revision). m-02 tail.
The 1.4 paste truncated mid-PHYSICAL at "Fine brown freckles, dense across the nose, cheeks" — 54 lines and 5.16 KB against 121 and 12.6 KB — taking the rest of PHYSICAL, ANATOMY, WARDROBE, NEVER, READS AS, GENERATION PLAN and PASS CRITERIA. The SLOTS half landed intact, so the loss read as a whole file to anyone who did not count lines.
Repaired whole in the same revision and read back at 134 lines and 13.4 KB. Class F-101 and F-113.
Outstanding in the same file: two blank lines stand before PASS CRITERIA.
Closed at m-02 1.4.
F-168 — DEFECT — OPEN. AA8. Standing vulva orientation.
Both engines refuse the aft seam being out of sight in a standing frame, so they swing the vulva round to face the lens; every standing pass returns face-on, the seam vertical at the camera, the almond hanging. Nine passes, and the axis was described on every one of them.
The axis is not what fails, the seam is. It is fixed by handing the orientation as a picture, forbidding the rotation by name, and naming the occlusion — high and tucked, the lower end foreshortened and lost between the closed thighs.
Landed at craft 1.9, AA8 and m-02 1.4.
F-169 — DEFECT — OPEN. AA9. Order of work.
Every body-wide pass rebuilds the chest, without exception. Nine observed, and both composites were burned by the next body pass — the chest twice and the vulva three times.
Order is forced: all body-wide work first, then the chest, then the vulva, then grade. A chest or vulva done early is wasted.
Landed at craft 1.9, AA9.
F-170 — DEFECT — OPEN. Appendix C rows, AA3. Nipple length.
Nipple length read from a frontal returns short on both master and candidate; two frames were judged short that the rotated crop shows long and cylindrical, and the human eye reads the same frames correctly. The frontal under-reads and the engine does not.
Nipple length is judged on a profile or a rotated frame only, never a frontal; where none exists the row is CANNOT ASSESS, not FAIL.
Pointered to C7 and AA3.
F-171 — DEFECT — OPEN. craft 2B, AA3. Engine output cap.
firered returns 880×1176 whatever it is fed — a 4K input and an 880 input both came back 880×1176. 4K cannot come from the model, so the carrier and every patch are upscaled individually and every join is made in the editor. A model placement is never the composite.
Landed at craft 1.10, 2B.
F-172 — DEFECT — OPEN. craft AA8, register F-168. Orientation does not survive a placement.
A placement fire over the vulva rotates it forward even with the orientation handed over as a picture: the tucked fold came back presented, the outer lip pads receded and the labia hung central. The same fire rebuilt the chest and re-rendered the whole body. Orientation survives only in a cut-and-place.
Extends F-168. Landed at craft 1.10, AA8.
F-173 — DEFECT — OPEN. craft 2B, Appendix C. A look-test is not a carrier.
A fire run only to see a feature at body scale rebuilds the body and cannot be chained from. The frame is marked a test and discarded, and the feature is judged on it only.
Landed at craft 1.10, 2B.
F-174 — DEFECT — OPEN. craft AA7. Size is a scale operation, not a wording one.
Breast size failed five consecutive fires, two of them with the frame handed as its own second reference. Size is not got from wording; the patch is cut breast-only and scaled per side at composite.
Landed at craft 1.10, AA7.
F-175 — DEFECT — OPEN. craft 2B. A breast-only patch is scalable, a band is not.
Scaling a full-width band shrinks the ribcage and the shoulders with it, and the join lines stop meeting the carrier at the clavicle and the underboob. The patch is cut to the breast alone, scaled per side, and four edges are blended.
Landed at craft 1.10, 2B.
F-176 — DEFECT — OPEN. craft AA3. A self-reference does not stop a rebuild.
Handing the frame as its own second reference, to hold form while one element changes, was tested twice. The breast was rebuilt both times and the areola field changed with it.
Landed at craft 1.10, AA3.
F-177 — DEFECT — OPEN. craft 1B, AA2. A form reference carries its own scale.
The whole master handed as a form reference inflated the breasts to suit a chest crop, because it carried its whole-body scale along with its shape. A chest crop handed instead held both. Hand the crop, never the body.
Landed at craft 1.10, 1B.
F-178 — DEFECT — OPEN. Appendix C, AA5. Plate faults are judged at composite scale.
The plate is never seen at its own size; it lands at about forty per cent. Faults that do not survive the downscale are not fired on. Only form is unfixable at grade, so form is the only plate fault worth a fire.
Landed at craft 1.10, AA5.
F-179 — DEFECT — OPEN. craft AA4, AA5. "Even" airbrushes grain.
An evenness instruction smooths the surface unless grain is named separately and given a source to match. Two fires returned plastic skin against a "matte, real pores" instruction before the grain was given the belly as its reference.
Landed at craft 1.10, AA4.
F-180 — DEFECT — OPEN. craft AA5, AA8. The seating shadow is a composite step.
A patch's own mons shadow does not survive placement, so nothing seats the vulva and it reads as a light patch laid on. A soft shadow is laid under the mons lip at composite, and on a pale body the labia go down in tone, not up.
Landed at craft 1.10, AA5.
F-181 — DEFECT — OPEN. craft AA4, Appendix C. The transfer lays its own halo.
Clearing an engine's areola ring by transfer does not leave a clean edge: the transfer lays a drawn brown outline of its own outside the areola, and at composite scale it reads as a second ring sitting further out than the first. The transfer bought the soft edge and the colour and cost the outline, and held neither size nor tone.
The edge is cleaned at grade on the scaled patch, never before and never by a second transfer. The areola comes off the reference ceiling fresh, with no corrected baseline to work from.
Landed at craft 1.10, AA4.
F-182 — DEFECT — OPEN. rebuild.md TABLE, structure check. The rendered blob page adds a leading and a trailing pipe to the header row and the separator, which the file does not carry, so a form read off the blob page returns a shape the file does not have and a correct file reads as wrong. It bites only where a block carries a form rule, and the TABLE block is the only one. Rule: the blob page is an instrument for line presence and order, not for pipe form; pipe form is read on the compare patch.
F-183 — DEFECT — OPEN. F-22 recurrence, 2026-12-14. Raw served a stale rebuild.md twice, once across a cache-buster, and the stale copy was read as current. F-22 closed with content served on raw; this recurrence is on another file and shows the cache-buster is not a control. Rule: where the branch may lag, read the head commit by SHA, and a stale read is confirmed against the commit rather than the URL.
F-184 — DEFECT — OPEN. AA4, F-181. A transfer sized to the existing areola tints the disc and leaves the fault outside it: the dead field a patch carries is larger than the areola that replaces it, and a spike lies outside the disc altogether. Rule: the transfer is sized to over-cover the whole dead field, not to match the disc, and the edge is cleaned at grade on the scaled patch, never by a second transfer.
F-185 — DEFECT — OPEN. craft §11, store edits generally. A whole-line replacement pasted across a span can land as an insertion: the first line is overwritten and the remainder of the span survives, so the new line sits above the old tail and the paragraph reads twice. It happened twice in one sitting on the same log entry, and the repair pass doubled it again. F-159 is the same doubling class, closed against a single instance. Rule: a replacement covering more than one line is read back across the whole span before anything follows.

COVERAGE. Thirty-nine numbers are dead in production — F-07 F-08 F-13 F-15 F-16 F-17 and F-28 to F-60 — and five are reconstructions, F-101's tail among them. F-01 to F-08 are second-hand. The register held no store file until 1.2 and was recoverable only from a production chat session summary; it is a store file now, and it is quoted rather than a chat. F-09 to F-12 are re-confirmed or re-worded by the chief before any verbatim quote. The hole from F-101 to F-116 was closed at 1.5; F-102 to F-114 were each read back from a commit before entry, and F-115 and F-116 stand open. Corrected at F-97.
