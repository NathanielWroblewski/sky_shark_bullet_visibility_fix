Sky Shark Bullet Visibility Fix
===

This romhack for the USA NES release of Sky Shark aims to make the game more accessible by:
  - autofiring when the A button is depressed
  - improving enemy bullet visibility by making the bullets white instead of cycling through several colors
  - reducing enemy bullet flicker by prioritizing these sprites in rendering
  - marginally reducing the hitbox of the player's plane from 24x24 to 20x20
  
<img width="812" height="696" alt="Sky Shark bullet visibility fix" src="https://github.com/user-attachments/assets/8c4188f2-7836-4d72-92dc-45621872a0c3" />

MD5 check sum for the IPS file: `d7dbba2416c35b200a26c4b4441ec5b0`

Requirements
---

You will need a copy of the US release of the Sky Shark ROM.  This should be an `.nes` file
with a checksum of `57de95ec806465def894b6684a40d8fe`.

You will need a way to apply an `.ips` diff to the original `.nes` file.  At the time of writing,
Floating IPS (Flips) is the canonical cross-platform tool that will produce a new file rather than
mutating your existing ROM.

Alternatively, there are some browser based patchers available that do not require installation.

Usage
---

 - Download the `.ips` file from github.
 - Verify the MD5 checksum of the `.ips` file is `d7dbba2416c35b200a26c4b4441ec5b0`.
 - Back-up your original ROM.
 - Verify the original ROM's MD5 checksum is `57de95ec806465def894b6684a40d8fe`.
 - Apply the `.ips` patch to the cloned ROM.
 - Clearly name the patched ROM, e.g. `Sky Shark (USA) [Bullet visibility fix by NathanielWroblewski v1.0].nes`
 - Play the patched ROM on an emulator, an everdrive, a MiSTer, etc.

Autofire
---

Change the byte at `0x411B` from `5C` to `00` to remove the check requiring a new press of A.

Bullet color cycling speed
---

The byte at `0xD96F` is the number of frames per color minus one.  The original value `04` is 5 frames per color.  Can change to `0F` for 16 frames.

Bullet color wheel
---

There are 10 bytes starting at `0xD984`.

The original is `34 24 35 25 36 26 37 27 38 28`
For all white: `30 30 30 30 30 30 30 30 30 30`

Each value is two hex digits.  The first digit is brightness (`0` is darkest, `3` is palest).
The second value is hue:

`0` grey/white
`1` blue
`2` indigo
`3` violet
`4` magenta
`5` pink
`6` red
`7` orange
`8` yellow/olive
`9` yellow/green
`A` green
`B` sea green
`C` cyan

Avoid `0D` which can upset the video signal on some TVs.
Use `2D` for dark grey, `3D` for light grey, `0F` for black.

Enemy Bullet Sprite
---

Tile `$22` is the enemy bullet sprite.  It appears as a 32-byte sequence in eight places:
  - `0x20230`
  - `0x21230`
  - `0x22230`
  - `0x23230`
  - `0x24230`
  - `0x25230`
  - `0x26230`
  - `0x2F230`

A version of the sprite with a larger border is:

```
18 3C 66 C3 C3 C3 66 3C
00 00 18 3C 3C 3C 18 00
18 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
```

This is a 16-row sprite comprised of two 8x8 tiles.

Line 1 is the top tile (`$22`), low bits
Line 2 is the top tile, high bits
Line 3 is the bottom tile (`$23`), low bits
Line 4 is the bottom tile, high bits

To get a pixel's color number, take its bit from the low line and add twice its bit from the high line.
e.g. on row 4:

low   C3 = 1 1 0 0 0 0 1 1
high  3C = 0 0 1 1 1 1 0 0
color    = 1 1 2 2 2 2 1 1

Doing that for each row yields the following where `.` is transparent, `#` is a black border, and `o` is the colored center:
```
. . . # # . . .
. . # # # # . .
. # # o o # # .
# # o o o o # #
# # o o o o # #
# # o o o o # #
. # # o o # # .
. . # # # # . .
. . . # # . . .
. . . . . . . .
```

This ROMhack does not alter these sprites because:
  - reducing flickering improved enemy bullet visibility sufficiently
  - does not want to meaningfully alter the original gameplay beyond what is strictly necessary

Sprite sequencing to reduce enemy bullet flickering
---

The game builds a list of sprites in memory for every frame, and it copies them to the video chip.
Sprites earlier in the list have priority, and only 8 can appear on any scanline.

The original draw loop starts at `$D0F7` (file `0xD107`) in the bank that is always loaded.  That bank
has no room for a longer routine, so a 15-byte jump was added:

```
LDA $FF      ; which bank is loaded now?
PHA          ; remember it
LDA #$00
JSR $FFDB    ; switch to bank 0 (original routine)
JSR $AC70    ; new draw routine
PLA
JMP $FFDB    ; switch back and return
```

The new routine is 162 bytes at `$AC70` in bank 0 (file `0x2C80`), in what was blank `FF` padding.
The rest of the original loop remains in the ROM but is never run.

The new routine does two passes.  On the first pass, it walks entries `29` down to `21` and draws every
live one, filling slot 1 upward.  Slot 0 remains reserved for the status bar.

On the second pass, it draws the player's bullets and explosions from slot 15 downward, taking odd entries
on one frame and even entries on the next.  It stops when it meets the enemy bullets.  Every two frames,
it walks the list in the opposite direction, so overflow doesn't always drop the same bullets.

Unused slots between the two groups are moved off-screen.  A small helper keeps the original behavior
of tucking sprites behind the background at the screen edges.

With 15 slots to share, player bullets may now show every fourth frame instead of every other.

With the scanline limit, enemy bullets now take priority, so something else may drop out on a crowded line now.

The new routine took up to 1,700 cycles in a stress test, around 6% of a frame.  No added slowdown.

Hitbox reduction
---

In the check for enemy bullets, limits `F8` -> `FA` and `10` -> `0E` at the following file offsets:
  - `0x528C`
  - `0x5292`
  - `0x529F`
  - `0x52A5`

In the check for enemy contact, a helper is called and lower limits are raised by 4 at the following offsets:
  - `0x541D` -- `0x54EF`

No changes to the hazards check at `0x59E0` -- `0x59FD`

Two added helpers return the player's position plus 2 at `0x7F90` and `0x7F98`.  These are required
because the last two checks look up dynamic sizes.  One of those size tables also controls whether
the player shots hit, so the player position is shifted instead of editing it.
