## Level

CP, max HP, and the three IVs all constrain each other, so every row gets
checked before it's written: if no level in the game's range produces both
the CP and the HP that were read, something got misread, and the row gets
flagged as a warning instead of going in quietly.

## Forms

The caption only gives the base species: a Galarian Corsola says *"This
**Corsola** was caught on…"* just like a normal one, and Pokemon whose only
existence is as a form (Oricorio, Lycanroc, Morpeko) used to get dropped
entirely. So the form gets worked out the same way the level does — by
checking which form has a level that produces the CP and max HP that were
read. Usually only one does: a Corsola with 101 HP and 13/10/15 is Galarian
at level 20, and an ordinary one isn't anything at that combination at all.

When two forms have identical stats, the type badges under the HP text
break the tie — that's the only thing that tells Oricorio's four dance
forms apart, since they differ only by type. And when even that doesn't
work (Morpeko's two forms; a Galarian Stunfisk, where Vision reads the
*"GROUND"* badge but not the *"STEEL"* one next to it), the row gets
written as whichever form Pokemon GO defaults to, **with a warning noting
it** — so those rows are worth a second look.

## Shadow

Nothing on the appraisal screen says it outright. The caption gives the
base species with no "Shadow" in front of it, the name above the stats is
your own nickname, and the purple flames are just a picture, not text.
Pokemon GO actually states it on the detail page *behind* the panel — the
`PURIFY` button and the `SHADOW BONUS` note under the moves — but those
frames don't have the bars or caption either. The scan pulls the marker off
those frames anyway and ties it back to a Pokemon using the CP and max HP
still on screen, so swiping through with the panel closed still works.

Turns out that's not even necessary most of the time, though, because the
panel doesn't quite cover the page behind it. Two things poke out above its
top edge:

- **The action button.** A shadow Pokemon's page has `PURIFY` above `POWER
  UP`; a normal one just has `POWER UP`. Either way, the topmost button
  sticks out a few pixels above the panel — pink for `PURIFY`, green for
  `POWER UP`. There's no legible text left at that size, so it's read as
  color, and always compared against the bare veil just above it rather
  than as an absolute color (the panel's cream tint varies card to card).
  Since this comes straight from the Pokemon's own page, it's never
  overruled by anything else. It answers for roughly two Pokemon out of
  three; on the rest, the page happens to be scrolled far enough that the
  buttons sit under the panel.
- **The aura.** For those remaining ones, the purple smoke around the
  Pokemon decides it instead. Most of what makes the aura obvious to a
  person doesn't hold up on its own — GO's backgrounds cycle through
  purple, navy, and tan, half of them are dark, and some are animated — but
  the aura is *local*: on a normal card, the background beside the
  Pokemon's feet matches the background under the CP text, and the aura
  darkens and blues one of those two spots but not the other. Checked
  against the 257 Pokemon in the test recordings whose button could be
  read (so there's an answer to compare against that doesn't come from the
  aura itself), this rule gets all 26 shadows right and doesn't mistake any
  of the 231 ordinary ones — including a violet Sableye on a near-black
  background and a Hisuian Braviary lit magenta from behind. Of the 136
  Pokemon it had to answer for on its own (no button visible), one was
  wrong at first and got fixed by hand, then the rule was tightened until
  it got that one right too.

The scan reports which of the two methods answered for how many Pokemon,
and names the ones the aura called shadow — that's the half worth
double-checking, since it's a strong guess rather than something the game
stated directly.
