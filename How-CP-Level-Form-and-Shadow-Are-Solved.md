## Level

Because CP, max HP and the three IVs over-determine each other, every row is
checked before it is written: if no level in the game's range produces the
CP *and* the HP that were read, the scan misread something and the row is
flagged as a warning instead of quietly landing in your CSV.

## Forms

The caption gives the base species and nothing else: a Galarian Corsola says
*"This **Corsola** was caught on…"* just like an ordinary one, and species
the game only has forms of (Oricorio, Lycanroc, Morpeko) used to be dropped
entirely. So the form is *solved for* the same way the level is — by asking
which form has a level that produces the CP and the max HP that were read.
Usually exactly one does: a Corsola with 101 HP and 13/10/15 is Galarian at
level 20, and an ordinary one is nothing at all.

When two forms are stat-for-stat identical the type badges under the HP text
break the tie — that is the only thing separating Oricorio's four dance
forms, which differ solely by type. And when even that cannot (Morpeko's two
forms; a Galarian Stunfisk, whose *"GROUND"* badge Vision reads without the
*"STEEL"* one beside it) the row is written as the form Pokemon GO stores by
default **and says so in a warning**, so those are the rows worth a glance.

## Shadow

No text on the appraisal screen says it. The caption gives the base species
with no "Shadow" in front of it, the name above the stats is your own
nickname, and the purple flames are a picture rather than a word. Pokemon GO
writes it down on the detail page *behind* the panel — the `PURIFY` button
and the `SHADOW BONUS` note under the moves — and those frames have no bars
and no caption to read either. The scan picks the marker off them anyway and
ties it back to a Pokemon by the CP and max HP still on screen, so swiping
with the panel shut once per Pokemon still works.

It is no longer necessary, though, because the panel does not quite cover the
page behind it. Two things show above its top edge:

- **The action button.** A shadow Pokemon's page has `PURIFY` above `POWER
  UP`; an ordinary one has only `POWER UP`. Either way the topmost of the two
  lands a few pixels above the panel — pink for `PURIFY`, green for `POWER
  UP`. There is no legible text left at that size, so it is read as colour,
  and always as a *difference* from the bare veil just above it rather than
  as an absolute (the panel's cream wash varies from card to card). This is
  the Pokemon's own page stating the fact, so it is never overruled. It
  answers for roughly two Pokemon in three; on the rest the page happens to
  be scrolled far enough that the buttons sit under the panel.
- **The aura.** For those, the purple smoke around the Pokemon decides.
  None of what makes the aura obvious to a person survives on its own — GO's
  backgrounds cycle through purple, navy and tan, half of them are dark, and
  several are animated — but the aura is *local*: on an ordinary card the
  background beside the Pokemon's feet matches the background under the CP
  text, and the aura darkens it and pushes it blue in only one of those two
  places. Measured against the 257 Pokemon in the test recordings whose
  button *could* be read, and which therefore have an answer that does not
  come from the aura, the rule gets all 26 shadows and none of the 231
  ordinary Pokemon — including a violet Sableye on near-black and a Hisuian
  Braviary lit magenta from behind. Of the 136 it then answered for on its
  own, one had to be corrected by hand, and the rule was tightened until it
  got that one too.

The scan says which of the two answered for how many, and names the ones the
aura called shadow: that half is a strong resemblance rather than a stated
fact, and it is the half worth a second look.
