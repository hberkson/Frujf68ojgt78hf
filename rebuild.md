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

TABLE — form fixed, copied from raw and never from the blob page. The header row
and the separator carry no outer pipe; data rows carry a leading and a trailing
pipe. One chapter per row, seven cells, never a cell left blank. A note block
sits below the table behind one blank line or it is read as a row.

| CH | PERFORMER | ZONE | ENGINE | FRAME | STATUS | WAITING ON |
| --- | --- | --- | --- | --- | --- | --- |
| CH-ORG-01 | VALERIE | 7.8 arch, 7.7 oversensitivity, 7.7 exhaustion, 7.7 gratitude, closer | Wan 3.0 I2V | arch start frame from the loop source, remainder from the set | BLOCKED | the retouch of #1 |
| CH-KATIE-00 | KATIE | frame set, no chapter | firered, stills | SET | BLOCKED | the chest composite — left cut W-01 |

W-01 — KATIE — CH-KATIE-00 — LEFT CHEST PATCH CUT

Source 6, 1532x2048. Target 3, 880x1176.
Breast outline on 6, left: outer x=40, inner x=600, superior y=470, inferior y=890. Areola x 150-245, y 655-745, dead.

CUT BOX ON 6: x 0 to 680, y 410 to 950. Size 680x540.
Outer margin is short at 40 px because the frame edge is there. Feather that edge at 5 px and the other three at 8 px.

SCALE 0.17. Output 116x92. Resample Lanczos, no sharpening, 16-bit.
Patch breast centre inside the box, unscaled: 320 from left, 270 from top. Scaled: 54.4 from left, 45.9 from top.
Place the box top-left on 3 at x=309, y=232.

LANDED BREAST: 95 wide x 71 tall, against the carrier's own 90 x 75. That is the closest the two forms get without distorting either; the patch breast is 560x420 and the carrier's is 90x75.
Margins at final, all four on chest wall: outer 9, inner 17, top 8, bottom 9.

AREOLA FIELD IS DEAD. Do not clean it, do not grade it, do not try to seat it. It is covered by 7 and nothing here is judged on it.

OUT: KATIE-06ChestPatch-L-170.png

CHECK: landed width 95 against the 293 third, pass. All four margins positive. Underboob join on the crease line y=315, not above it. No band edges carried.
