VERSION: 1.0
HASH: rebuild-1.0-a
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

CH | ZONE | ENGINE | FRAME | STATUS | WAITING ON
--- | --- | --- | --- | --- | ---
