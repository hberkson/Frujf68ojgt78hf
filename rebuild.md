VERSION: 1.1
HASH: rebuild-1.1-a
REBUILD LIST — every chapter built, what it was built from, and what it is waiting on.
The assistant maintains this file; the user does not write it.
BOUNDARY: production reads craft.md and this file. The chief reads sop-chief.md.
A chapter not on this list is untracked and treated as unbuilt.

STATUS — one per chapter, no blanks: DRAFT, REBUILT, BLOCKED.
Chapters in number order, never renumbered, never skipped. A chapter takes its line at creation and keeps it.
ENGINE — as named in craft 1A. An override to an excluded engine carries the reason and the trigger, (a) or (b).
FRAME — SET, SET REBUILT or LAST FRAME.
A chapter on a superseded set is flagged and re-checked, not assumed.
A 1080 pass is entered on the line before it runs, not after — craft 2B.

A line may be opened before its chapter exists. CH-KATIE-00 is the frame set, not a chapter: it takes its line at the set, keeps it, and no chapter number is issued until the set is whole.

CH	PERFORMER	ZONE	ENGINE	FRAME	STATUS	WAITING ON
CH-ORG-01	VALERIE	7.8 arch, 7.7 oversensitivity, 7.7 exhaustion, 7.7 gratitude, closer	Wan 3.0 I2V	arch start frame from the loop source, remainder from the set	BLOCKED	the retouch of #1
CH-KATIE-00	KATIE	frame set, no chapter	qwen / firered, stills	SET	BLOCKED	the chest patch
