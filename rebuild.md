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

CH | PERFORMER | ZONE | ENGINE | FRAME | STATUS | WAITING ON
--- | --- | --- | --- | --- | --- | ---
| CH-ORG-01 | VALERIE | 7.8 arch, 7.7 oversensitivity, 7.7 exhaustion, 7.7 gratitude, closer | Wan 3.0 I2V | arch start frame from the loop source, remainder from the set | BLOCKED | the retouch of #1 | VALERIE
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

| CH | PERFORMER | ZONE | ENGINE | FRAME | STATUS | WAITING ON |
| --- | --- | --- | --- | --- | --- | --- |
| CH-ORG-01 | VALERIE | 7.8 arch, 7.7 oversensitivity, 7.7 exhaustion, 7.7 gratitude, closer | Wan 3.0 I2V | arch start frame from the loop source, remainder from the set | BLOCKED | the retouch of #1 |
| CH-KATIE-00 | KATIE | frame set, no chapter | firered, stills | SET | BLOCKED | the chest composite — left cut W-01 |

W-01 — KATIE — CH-KATIE-00 — LEFT CHEST PATCH CUT

Source 6, 1328x1770. Target 3, 880x1176.
Breast outline on 6, left: outer x=30, inner x=395, superior y=560, inferior y=815.

CUT BOX ON 6: x 0 to 435, y 520 to 855. Size 435x335.
Outer margin is short at 30 px because the frame edge is there. Blend the outer edge tight against the carrier's own outer breast line and keep that feather at 5 px, not 8.

SCALE 0.29. Output 126x97. Resample Lanczos, no sharpening, 16-bit.
Patch breast centre inside the box, unscaled: 212.5 from left, 167.5 from top. Scaled: 61.6 from left, 48.6 from top.
Place the box top-left on 3 at x=301, y=229.

LANDED BREAST: 107 wide x 74 tall, against the carrier's own 90 x 75.
Margins at final, all four on chest wall: outer 17, inner 19, top 11, bottom 11.
Feather 8 px inner, top and bottom; 5 px outer.

AREOLA FIELD IS DEAD. Do not clean it, do not grade it, do not try to seat it. It is covered by 7 and nothing here is judged on it.

OUT: KATIE-06ChestPatch-L-029.png

CHECK: landed width 107 against the 293 third, pass. All four margins positive. Underboob join on the crease line y=315, not above it. No band edges carried.
