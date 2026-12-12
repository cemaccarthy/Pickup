# Pickup · v5.2

Write **guitar and piano sheet music**, with **tablature** under the staff in any tuning. Pickup is a sibling of codeABC, built on its skeleton: the same layout and 46 themes (Neuro-Chroma Light and Dark among them), 24 typefaces (monospaced, sans serif, rounded and serif, Comfortaa among them), the same settings, **PDF export**, and the same **GitHub sync with up to three repositories**. It's made to be added to the Home Screen on iPhone and iPad.

This is a testing version. You can link repositories, make and organise pieces, choose tunings, write music with the on-screen piano and export PDFs.

---


## New in v5.2
- **ten new themes**: five dark — **Deep Sea** (teal on blue-black), **Ember** (warm orange on charcoal), **Pine** (green on forest night), **Plum** (orchid on wine) and **Slate** (coral on cool grey) — and five light — **Peach**, **Sage**, **Glacier**, **Citrus** and **Stone**. Pick them in Settings → Look.

## New in v5.1
- **Slashed grace notes** (acciaccaturas): a **Slashed grace** button next to Grace note, or **⇧Q**. See *Articulations* below.

## New in v5.0
**Piano scores as well as guitar scores.**
- **Every new tune asks what it's for**: *Piano* or *Guitar*. Nothing is picked for you; tap one, then Create. The choice is saved in the tune's header as `%%writing-for piano` (or `guitar`). Tunes without the line are guitar scores, as every tune was before.
- **Piano and Guitar tabs** at the top of the tunes list: each shows only that kind of score, with how many there are. Pickup opens on the Guitar tab. Opening or creating a tune of the other kind switches the tab. The open tune has a PIANO or GUITAR label beside its title, and in the status bar.
- **Piano scores play on the grand piano from codeABC** (Salamander Grand, three velocity layers, in `piano/`), and the ♫ menu offers **only the keyboards**. Guitar scores offer only the guitars. Each kind remembers the sound you picked last.
- **Ten more keyboard sounds**: felt piano, honky-tonk piano, electric piano, suitcase e.piano (tremolo), FM electric piano, harpsichord, clavichord, drawbar organ, celesta and music box.
- **Pedal notation on piano scores**: **Pedal** (Ped.) and **Release** (✱) in the articulation bar, or Y and ⇧Y while notating. Each one marks only the next note. Playback holds notes while the pedal is down, on the instruments that have one.
- **Piano scores have two staves**, joined by a brace: the upper staff (right hand, treble clef) and the lower staff (left hand, bass clef). While notating, **Staff: Upper | Lower** picks the one you write on. Tapping a note on a staff picks it too, and the keyboard moves to that hand's usual octave. Each staff has its own voices 1–3. Both staves always have the same measures, time signatures, key signatures and bar lines: adding or removing measures changes both.
- **Clefs you can change**: tap a clef on a piano score to choose treble, bass, alto or tenor for that staff. The first clef sets how the staff starts. A clef later in the piece, or **Change clef** in a bar line's menu, changes it from that measure on, as a key signature change does. Notes keep their pitch; only how they're drawn changes. In the file: `V:RH clef=treble`, `V:LH clef=bass`, and `[K:clef=bass]` for a change.
- Piano scores have no tablature, tuning or fretboard, and the guitar-only marks (strokes, hammer-on, bend, palm mute…) are hidden.

## New in v4.0
**A tidier layout, with one look for every button.**
- **Top bar**, left to right: what you play (**Tuning · Guitar · TAB**), then what you do with this tune (**Export ⤓ · More ⋯**), then the app (**sounds · shortcuts · settings**), with a thin line between the groups.
- **Export** now lives in the top bar and opens one menu with every format: PDF, **.abc**, .midi, MusicXML and audio. The player keeps only the playback controls.
- **Score bar**: Score options and Styling sit together on the left; adding a measure at the end, removing the last one and adding or removing measures **inside** the piece are one **Measures** group on the right.
- **Notation bar** on iPad: two rows. **Notate · Voice · Octave ··· ⌫ · Undo**, then **note · rest · Insert rest · Tuplet · Chord · ♭ ♮ ♯ ··· Keyboard | Fretboard**.
- Every writing tool (Insert rest, Tuplet, Chord, the accidentals, delete and Undo) has the same raised, outlined style; a tool that's switched on fills with the theme's accent colour. The orange, purple and cyan buttons are gone.
- **iPhone on its side** now has its own layout: thin bars, the score in the middle, Score options and the player behind the ⌄ button (as upright), and while notating one row of writing tools above the keys, with Notate · Voice · Octave · Keys|Frets · Play · Undo along the bottom.

**Export as .abc** (⌘⇧A, or Export ⤓ → Export as .abc, or ⋯): saves the tune as a standard ABC file, exactly as Pickup keeps it, so it opens in codeABC and other ABC programs. Pickup's own `%%` lines (tuning, measures and so on) are ABC directives other programs simply skip. **Settings → Export all tunes as .abc** saves every tune in one ABC tune book, numbered X:1, X:2 and so on.

**Notes play themselves.** Tapping a note on the score, or moving to one with the arrow keys (← →, with or without Notate on), plays just that note (or chord), with no interface sound on top. Rests are silent.

**More varied sounds.** The interface sounds that were already there now vary with what you do, and never sound machine-identical twice in a row. Nothing that was silent makes a sound now (Play, the timeline, the tempo slider and the tune list's page turn are as before).

| Action | Sound |
|---|---|
| Buttons | A fingertip on a wooden desk, in three touches that take turns (pad, nail, knuckle) |
| Closing a panel or cancelling | A softer, lower tap |
| Opening a menu | A felt-tipped key and a flick of card |
| Switching something on / off | A small switch; the release springs up for on and settles lower for off |
| Confirmations | A ceramic tick, on one of three cups in turn |
| Choosing from a list (lengths, themes, instruments, tunings) | A fingernail on a small glass |
| Moving along the fretboard, transposing, the tempo buttons | A tiny woodblock |
| Turning to another side of a panel | A flick of card |
| Octave up / down | The big clock: a bright tick up, a dark tock down |
| Adding a measure, a tuplet, pasting | A woodblock and one marimba note |
| Making a new tune or folder | Two soft marimba notes |
| Exporting a file | Three marimba notes rising |
| Importing files | Two marimba notes falling, set down on wood |
| Removing a measure or a key / time change | A strip of paper torn off |
| Deleting a note, a slur, a dynamic | A pencil eraser |
| Inserting a rest | A felt-covered tap |
| Undo / redo | A swish of paper, back or forward |
| Opening the sidebar or the shortcuts | A small wooden drawer sliding out |
| Dropping a dragged tune | A soft thud |
| Deleting a tune or folder | Paper crumpled and dropped in a bin |
| Not possible here (the end of the music, the lowest octave, nothing to undo) | One muted knock |
| Something went wrong (an export failed) | Two muted knocks |

## One view
Pickup has no separate Write and Score pages. Each piece opens as its score, with tablature when **TAB** is on.

## Notate
**Play while notating** always starts at the cursor line. Pausing brings the playback straight back to that line, ready to play it again.

**Notate** is at the bottom left of the screen whenever a piece is open (or press **⌘E**). It's a filled button: pressing it sinks it in and brings up the piano below, and pressing it again raises it back out.

- **The piano** runs from C up to the next C. Each key plays its note and writes it at the cursor. Change the octave with the **octave stepper** (‹ ›) in the notation bar (or ⇧← ⇧→ on a keyboard).
- **Note length** (the first button above the keys) shows the length you've chosen; crotchet is the default. Its menu lists the semibreve, minim, crotchet, quaver, semiquaver, demisemiquaver and hemidemisemiquaver, each with its picture. **Make dotted** stays at the top of the menu while you scroll.
- **Rest length** works the same way for rests. **Insert rest** writes one at the cursor.
- **Tap the staff** to move the cursor, or use ← and → on a keyboard. The blinking line shows where the next note goes.
- **Chord** (the stacked-notes button next to Tuplet): while it's pressed in, each note you play is added to the note before the cursor as a chord. The chord keeps that note's length, whatever note length is selected. When it's not pressed, notes go in one after another. The Chord button is plain grey (light grey in light themes), and looks pressed in while it's on.
- **♭, ♮ and ♯** sit next to the Chord button. Press one and every note you write (letter keys or the piano's white keys) is flat, natural or sharp until you press it again. Natural writes the note natural whatever the key signature says. The small **𝄫** and **𝄪** toggles beneath them make it a double flat or double sharp. They let go when you leave Notate. Outside Notate, tap a note and then ♭, ♮ or ♯ to change that note (press again to go back to the key's own accidental).
- **Keyboard shortcuts while notating**:

  | Key | What it does |
  | --- | --- |
  | **A**–**G** | Writes that note in the key, in the piano's octave |
  | **Shift**+letter | Writes the note sharp |
  | **Tab** (held) + letter | Writes the note flat |
  | **Tab** (tapped on its own) | Chord on / off. It changes only when Tab is released, and only if no letter was played with it, so holding Tab for a flat never touches Chord |
  | **⌘Z** / **⌘⇧Z** | Undo / redo |
  | **Control** + **A**–**G** | Writes the note natural, whatever the key signature says |
  | **Control** + **Shift** + letter | Writes the note double sharp |
  | **Control** + **Tab** (held) + letter | Writes the note double flat |
  | **X** (held) + **1**–**3** | Switches to voice 1, 2 or 3. With notes selected, moves them to that voice |
  | **R** | Inserts a rest |
  | **1**–**7** | Note length: semibreve, minim, crotchet, quaver, semiquaver, demisemiquaver, hemidemisemiquaver |
  | **Shift**+number | Dotted note length |
  | **Z** (held) + number | Rest length |
  | **Z** (held) + **Shift**+number | Dotted rest length |
  | **←** / **→** | Move the cursor (they step over empty space and grace notes) |
  | **⇧←** / **⇧→** | Piano octave down / up, or moves along the fretboard (**⌘←** / **⌘→** also change octave) |

  Articulations have keys too. They work while notating, or outside Notate with a note selected:

  | Key | Articulation |
  | --- | --- |
  | **.** | Staccato |
  | **W** | Staccatissimo |
  | **T** | Tenuto |
  | **>** | Accent |
  | **M** | Marcato |
  | **U** | Fermata |
  | **[** | Downstroke |
  | **]** | Upstroke |
  | **H** | Hammer-on |
  | **P** | Pull-off |
  | **J** | Slide |
  | **S** | Slur: then tap the note it starts on and the one it ends on |
  | **N** | Bend |
  | **V** | Vibrato |
  | **O** | Harmonic |
  | **X** (tapped on its own) | Palm mute |
  | **L** | Let ring |
  | **Q** | Grace note |
  | **⇧Q** | Slashed grace note (acciaccatura) |
- **⌫** deletes the note or rest before the cursor. Inside a tuplet, or just after one, it deletes one note at a time: a rest takes the deleted note's place and the cursor stays in the tuplet, ready for a new note. Only an empty tuplet is removed.
- **Undo** (bottom right; **⌘Z**) takes back the last change to the piece, one step at a time. **⌘⇧Z** redoes it. Each piece keeps its own history while Pickup is open.
- **Voice 1, 2, 3** sit at the bottom of the screen, next to Notate, whenever a piece is open. The voice you're in is the one lit up. They choose which voice you're writing, all on the one staff. Switching voice keeps your place in the music. While notating, tapping another voice's note starts the voice you're writing there, so a second voice can come in anywhere. Tap the left half of that note (or before it) to start on its beat, or its right half to start just after it. Where voice 1 shares a measure with another voice, voice 1's stems always point up and the other voices' always point down. A measure with only voice 1 has normal stems, chosen by where the notes sit on the staff. Voices 2 and 3 always keep their stems down, even on their own. Slurs and ties in any voice can run from measure to measure and across line breaks. While notating, each voice's notes are drawn in its own colour from the theme. Outside Notate they're all the usual colour. Outside Notate, tapping a note in any voice selects it.
- **Moving notes to another voice.** Wrote something in the wrong voice? Select the notes (tap one; Shift-tap or press and hold to add more), then tap the voice they belong in, or hold **X** and press **1**–**3**.
  - The notes keep their place in time, and the voice they left keeps its timing with silent space where they were.
  - A note can't land on top of a note that's already in the other voice. Any that would are left where they are, and Pickup says how many.
  - The moved notes stay selected, and the voice buttons switch to show where they went. **Undo** puts everything back.
  - A slur that the move cuts in two is removed rather than left half-open.
- **Tuplet** (next to Insert rest) asks for the kind (duplet, triplet, quadruplet, quintuplet, sextuplet or septuplet), then the note length (minim down to hemidemisemiquaver). The tuplet goes in as rests, and the notes you play next fill it. Press Tuplet again to stop early.
  - **The cursor can sit inside a tuplet.** Tap one of its notes, or move into it with ← →. The next note you play replaces the note after the cursor and gets the tuplet's own note value. The note and rest length buttons turn blue and show that value while you're there, and the status bar says which note of the tuplet you're on.

## Keyboard or fretboard
- **Keyboard range**: while notating with the keyboard, a pair of short lines beside the cursor marks the lowest and highest notes the keyboard can write in its current octave, joined by a light bar in the theme's colour. They move when the octave changes.
- **Fretboard fingerings**: a note played on the fretboard keeps the string you played it on, and the tab shows that exact fret instead of the usual fingering. This works for chords too. Change the tuning and the tab falls back to the usual fingering; change back and your fingering returns.
- **Note names**: every fret on the fretboard shows its note, large, on a see-through tag.

**The octave stepper**, beside the voice buttons, shows which of the keyboard's five octaves you're writing in: five small bars light up to the current octave, and the keyboard's range (for example **C4**–C5) sits beneath them. Tap **‹** to go down an octave and **›** to go up; an arrow dims when there's no further to go. Every octave change sounds a big, quick tick, like a very large clock: brighter going up, darker going down. The stepper is for the keyboard only; the fretboard moves along the neck as before.

While notating, **Keyboard** and **Fretboard** sit at the right of the writing tools, just above the keys. The one you choose stays pressed in, and Pickup remembers it the next time you notate.

- **Keyboard** is the piano.
- **Fretboard** is a guitar neck in the piece's tuning, with the high e string at the top as in tab.
  - The column of note names before the nut plays the open strings. It stays in view while you move along the neck.
  - Tap where a string crosses a fret to write that note.
  - Swipe the neck to move along it. It moves smoothly and stops wherever you let go, even between frets.
  - The **‹** and **›** buttons move four frets at a time.
- Pickup decides which string each note is shown on in the tab, so a note you tap on one string can appear on another.

## Score options and measures
The bar under the top bar has **Score options**, **Add measure** and **Remove measure**.

- **Score options**: the title shown on the score (separate from the file name in the list), a **subtitle** (shown under the title), composer, arranger, tempo, key signature, time signature and pickup.
  - **Show tuning** turns this piece's tuning line on or off. It's saved in the piece (as `%%showtuning off`), so every score can be set differently.
  - The subtitle is the piece's second `T:` line.
  - **Key signature**: a full panel of large key signature pictures, with a **Sharps / Flats** toggle at the top. Each side runs from none up to 14, so keys with double sharps or double flats are included.
  - **Time signature**: 4/4, 3/4, 2/4, 2/2, 6/8, 9/8, 12/8 and 5/4. For **Your own**, type the top number (1–20) and the bottom number (1, 2, 4, 8 or 16).
  - **Pickup**: a full list, from none to a length just under a full bar, each with its note picture.
- **Swing**: a switch that plays quavers long–short.

## Bar lines
Tap a bar line on the score for its menu:

- **Change time signature**: from the next measure until the next change.
- **Change key signature**: pictures of every key signature, sharps or flats. The bar line becomes a double bar line.
  - Turn on **Choose where in the measure** and a ▼ appears at each note in the measure after the bar line. Tap one to change the key at that note.
  - If the measure already has a key change, the menu offers to remove it.
- **Bar line style**: single, double, dotted, final, repeat start, repeat end, repeat both ways, and jazz repeat start and end (the winged repeats of jazz charts). The last bar line of the piece can be final, an end repeat and so on.
  - A new key keeps every note's pitch. A new time signature or pickup lays the bars out again.
- **Add measure** and **Remove measure** work at the end of the piece. Removing a measure also removes anything written in it.
- **Add/Remove Internal Measures** works anywhere in the piece:
  1. Choose **Add** or **Remove**.
  2. Type how many measures. To remove, also choose **Left** or **Right**.
  3. Tap **Pick spot**. A ▼ appears above every bar line between measures.
  4. Tap a ▼. New empty measures go in at that bar line, or that many measures are removed from its left or right side.

  Notes written into an empty measure fill it up, so the music after it doesn't move.
- **Ending from measure n**: **None**, **1st** or **2nd**. A 1st ending puts a bracket marked 1 over the measure after the bar line; a 2nd ending marks the measure played instead on the way through again. Pickup adds the repeat-end bar before a 2nd ending, and a double bar after it so its bracket closes after one measure. Playback takes the 1st ending the first time and the 2nd the second time.

## Duplicate a tune
Make a copy of a whole piece to try ideas on without touching the original.

- **••• → Duplicate** (or **⌘D**) copies the open tune and opens the copy.
- To copy several, tap the select button in the list, pick the tunes, and tap the **Duplicate** button (the copy icon on iPhone).
- A copy is saved as “Name copy.abc”, and its title gets “(copy)”. It keeps the original's view settings and folder.

## Copy and paste measures
Outside Notate, tap a measure away from its notes (the tab is an easy place) to select it. It's shaded, and a pop-up shows **Copy** and **Paste**.

- Tap more measures to add them to the selection; the pop-up counts them and lists their numbers. Tap a selected measure again to take it out.
- **Copy** takes every voice of the selected measures, in order (dynamics, articulations and fingerings come too).
- **Paste** writes what you copied over the measures starting at the first selected one, in every voice. Pasting past the end adds measures.
- **⌘C** / **⌘V** do the same with a keyboard, and **Esc** clears the selection. Tapping a note selects the note instead.

## Styling: beams
The palette button, just left of Add/Remove Internal Measures in the score bar, opens the styling screen. Only the score, the list of pieces and the title stay on screen.

1. Choose **Join beams** or **Split beams**.
2. Tap a quaver (or shorter note).
3. Choose a direction: **Left**, **Right** or **Both**. Pickup joins or splits that note's beam on that side.

Two notes with a single rest between them (a quaver rest or shorter) can be joined too: the beam runs straight over the rest.

**← →** move the highlight to the note before or after. **Voice** (bottom left) chooses whose notes you're tapping; holding **X** and pressing **1**–**3** does the same. **Done** (bottom right), or **Return**, brings everything back.

## Dynamics, hairpins, slurs and ties
**Dynamics**, **Slur** and **Tie** sit next to Grace note at the start of the articulation bar.

- **Dynamics** opens a menu of **ppp pp p mp mf f ff fff**.
  - Outside Notate, tap a note, then a dynamic. Choose the same one again to take it off.
  - While notating, the dynamic goes on the next note you write. If you've tapped an earlier note, it goes on that note.
- **Where dynamics go**: every dynamic and hairpin, whichever voice it's written in, sits on one line between the staff and the tablature, just below the lowest note. Two that would touch get a second row, and the tab moves down to make room.
- **Dynamics and hairpins apply to every voice**: a dynamic, crescendo or diminuendo written in voice 1, 2 or 3 sets the loudness of all the voices from that point. One marking is enough: there's no need to write the same dynamic again in the other voices. Each voice keeps its own accents and beat emphasis on top. A hairpin swells or fades toward the next dynamic (or one big step if there isn't one). If two voices have a dynamic at the same moment, voice 1's wins.
- **Changing a dynamic**: tap it on the score (the *mf*, *ff* and so on) for a menu that changes it to another dynamic or deletes it.
- **Hairpins**: the Dynamics menu also has **Crescendo** (<) and **Diminuendo** (>). Press one, tap the note it starts on, then the note it ends on. **Cancel** or Esc stops.
- **Slur** works the same way: press it, tap the first note, then the last. The banner above the score says which step you're on: **1 · Tap the first note** (in the theme colour), then **2 · Now tap the last note** (in green).
- **Moving one**: tap a hairpin or a slur on the score. Its menu has **‹ ›** for the **Start** and **‹ ›** for the **End**, each moving one note at a time, plus **Remove**.
- **Tie**:
  - While notating, it ties the note before the cursor to a new note of the same pitch, in the chosen length. Press it again straight away to take the tie off.
  - Outside Notate, tap a note, then Tie, to tie it to the next note. That note must have the same pitch. Press Tie again to untie.
- **Playback**: dynamics set the loudness, hairpins swell and fade, and slurred notes are connected.
- In the music: `!mf!` and the other dynamics, `!<(!` … `!<)!` and `!>(!` … `!>)!` for hairpins, `(` … `)` for slurs, and `-` for a tie. Pickup marks the second tied note with `!pt!` so that two tied notes stay as written. abcjs never sees that mark.

## Instruments
The **instrument button** (♫, next to Tuning) picks the sound. The menu is grouped:

- **Acoustic guitars**: classical (nylon), steel-string, and a **12-string**. The 12-string uses the steel-string recordings with an octave string on the four low courses and a unison string on the top two.
- **Electric guitars**: clean, jazz, muted, overdrive and distortion.
- **Pedalboard guitars**: the electric recordings, each through its own chain of pedals:
  - **Chorus clean**: clean → chorus → soft echo
  - **Surf twang**: clean → tremolo → spring reverb
  - **Phaser funk**: clean → slow phaser
  - **Wah funk**: muted → rocking wah → light grit
  - **Echo lead**: overdrive → dotted-eighth echo → chorus
  - **Fuzz**: clean → vintage fuzz → tone
  - **Flanger rock**: overdrive → flanger
  - **Shoegaze wall**: distortion → chorus → long echo → huge reverb
  - **Ambient swells**: clean → volume-pedal swells → long echo → reverb
  - **Slapback**: hollow-body → light grit → rockabilly slapback
  - The pedals are built in the browser, so they play the same in the app and in WAV exports.

The tablature is six-string guitar tab for every sound. `%%instrument chorus-guitar`, `surf-guitar`, `phaser-guitar`, `wah-guitar`, `echo-guitar`, `fuzz-guitar`, `flanger-guitar`, `shoegaze-guitar`, `ambient-guitar`, `slapback-guitar` and `12-string-guitar` work in a piece.

## Neuro-Chroma themes
**Neuro-Chroma Light** and **Neuro-Chroma Dark** (Settings → General) are built from one red, one yellow and one blue.

- Every notehead is coloured by its pitch, reading the key signature, accidentals and ties: C red, C♯ red-orange, D orange, D♯ yellow-orange, E yellow, F light green, F♯ forest green, G cyan-blue, G♯ blue, A indigo, A♯ violet, B magenta-violet.
- The staff and everything else stay black (Light) or white (Dark).
- A selected or playing note keeps its pitch colour and gets a ring around it.
- PDFs keep the colours.

## Settings: View and reset
- **View → Between systems** spaces each staff-and-tab system from the next. It isn't shown on iPhone, where the piece is one long line.
- **View → Staff to tab** sets the distance between a staff and its own tablature.
- Text throughout Pickup is sized by each typeface's x-height, so typefaces with small lower-case letters (Comfortaa, Quicksand, the serifs) read as large as the rest.
- Both sliders go from 50% to 200% in steps of 5%. They apply on screen and in PDFs. **Back to 100%** resets them.
- **Score → Reset all settings** puts every setting back the way Pickup first came: theme, typeface, score, sound, spacing, PDF and notation. Your tunes and GitHub links are kept. The toast has **Undo**.

## Muting voices
**Mute 1 2 3** in the player silences any voice in playback, and in audio exports. Each button is underlined in its voice's colour.

## Articulations
**Grace note** is at the start of the bar. While notating, press it and the notes you play become grace notes before the next note. Outside Notate, tap a note and then Grace note to turn it into one. Tap a grace note and press it again to turn it back.

**Slashed grace** (⇧Q), next to it, works the same way but writes the quick kind with a slash through the stem, or through the beam when there are several (written `{/g}` in the music). Tap a grace note and press the other button to add or remove the slash.

The bar under the player has staccato, staccatissimo, tenuto, accent, marcato, fermata and trill (**I** on a keyboard). It also has these guitar ones: downstroke, upstroke, hammer-on, pull-off, slide, bend, vibrato, harmonic, palm mute and let ring.

- **While notating**, a pressed articulation stays down and goes on every note you enter. Leaving Notate lets them all up. Tapping an earlier note also lets them up, and anything you press after that goes on that note.
- **Outside Notate**, tap a note on the score, then tap an articulation to add it. Tap it again to take it off.
- **Tuplets**: each note of a tuplet is its own note. Tap one, move to it with ← →, or include it in a Shift selection, and articulations and dynamics go on that note alone.
- **Selecting notes outside Notate**:
  - **←** and **→** select the note before or after; playback moves there too.
  - Hold **Shift** and tap notes to select several, in the same voice. Shift-tapping a selected note takes it out.
  - **Shift + →** adds the next note to the right, again and again. **Shift + ←** does the same to the left of the first note you selected. Coming back the other way shrinks the selection.
  - An articulation or dynamic then goes on every selected note. If they all have it already, it comes off all of them.
- Accent and marcato replace each other, and so do downstroke and upstroke, and hammer-on and pull-off.
- **Playback**: every articulation is heard.
  - Staccato and staccatissimo are shorter, and tenuto is held.
  - Accent and marcato are louder, and a fermata holds the note.
  - Hammer-on and pull-off are softer and connected, with no pick attack.
  - A trill is drawn as *tr* above the note.
  - A slide comes up from a tone below, a bend rises a whole tone, and vibrato wavers.
  - A harmonic sounds an octave up and pure.
  - Palm mute is short and dark, and let ring rings on.
  - Downstroke is a little stronger and upstroke a little lighter.
- **Two voices on one staff**: the upper voice's articulations go above its stems and beams, and the lower voice's below its own, clear of the beam even where it slopes, so an accent never lands between a notehead and its beam.
- In voice 2, the guitar markings (H, P, P.M. and so on) go below the staff.

## Playback
**Playing alongside other audio** (Settings → Score → Sound, on by default): on iPhone and iPad, Pickup's sound mixes with a picture-in-picture video or music from another app instead of stopping it, or being stopped by it. While it's on, the ring/silent switch mutes Pickup; turn it off to have Pickup take over the audio and ignore the switch.

Chord symbols (such as "G" or "D7" above the staff) are shown but never played: playback is just the written notes.

## On iPhone
- The title, subtitle, composer and arranger are laid out to fit the screen: the composer and arranger at the right and the tuning at the left. If they'd touch, the tuning gets a little smaller or moves onto its own line below.
- The music is one continuous line of staff and tab. Each measure is as wide as the notes in it need (all the voices together), however long the piece is, so semiquavers and quavers get room to breathe and their fret numbers don't run into each other; a bar of minims stays short. Swipe left and right to move through it; there's no scroll bar under the score. The title stays put.
- **Score size** (Settings → Score) goes up to 300% on iPhone, instead of 160%, so the music can be made much larger.
- While music plays, the line glides along with it, keeping the playing note about a third of the way across. Turn this off with Settings → Score → Follow playback.
- While notating, the line scrolls to keep the cursor in sight.
- The menus fold away: only the title row and the articulation bar show until you tap the **⌄** button at the right of the title, which brings the other menus down (and tapping it again folds them away). The articulation bar always stays on screen.
- Every button shows its full name.
- The top bar has two rows: the title, then **Tuning**, **Guitar** and **TAB**.
- The score bar has **Score options** and **Styling** on its first row, and the **Measures** group (Add · Remove · Inside…) on the second.
- Swipe the articulation bar sideways to see the rest of the articulations.
- While you notate, the player and the score bar step aside so the music has more room.
- **Play / pause** is at the bottom of the screen, next to the voice buttons, whether or not you're notating. **Undo** is there too, as an arrow.
- Starting **voice 2 or 3** in an empty voice begins it at the start of the piece, so the first note lines up with beat one.
- **While notating**, the bar at the very bottom of the screen is **Notate · Voice · Play · Undo**, the same bar as outside Notate, so it never moves. The keys or fretboard sit just above it, and above them are two rows of writing tools:
  - note length · rest length · chord · ♭ ♮ ♯ · delete
  - octave stepper · Insert rest · Tuplet · **Keys | Frets**

  The status line steps aside while notating, and everything fits on every iPhone, the iPhone SE included.
- Writing in voice 2 or 3 where that voice has a gap (notes earlier and later, but nothing here) puts the note exactly where you tapped.
- **Press and hold** a note to add it to the selection (or take it out again). It's the touch version of Shift-tapping.

## Layout
Pickup puts four measures on a line. When the number of measures doesn't divide by four, it shares them out as evenly as it can, with the longer lines first: 5 measures become 3 + 2, 7 become 4 + 3, and 9 become 3 + 3 + 3. Every line runs the full width of the page, the last one too.

Pickup lays out the bars itself. A note that crosses a bar line is split and tied.

## Tuning
- **Choosing a tuning** plays its six open strings, lowest first, a quarter of a second apart, on the instrument you've picked.
- **At the top left** of the score, where a part's name usually goes, level with the composer, the score shows the tuning (for example "Tuning: Drop D (D A D G B E)") whenever it isn't standard, plus the capo if there is one. When a tuning's name is its notes, such as DADGAD, it shows just "Tuning: DADGAD". Turn it off for a piece with Score options → **Show tuning**. Settings → Score → **Show the sound on the score** adds the instrument there too. Both appear in PDFs.

The tablature uses full string spacing, and its fret numbers are as tall as the space between strings. The numbers are larger and easy to read, and the stacked numbers of a chord never touch.

Tap **Tuning** in the top bar (or press **⌘⇧T**). The ⓘ button lists the keyboard shortcuts.

- **Saved**: your favourite tunings. Tap one to use it, or tap its ★ to remove it.
- **Other tunings**: 27 tunings, including drop, open, lowered and alternative ones. Tap one to use it, or tap ☆ to add it to Saved.
- **Add custom tuning**: **Add tuning to favourites** sits at the top. Below it, six columns run from **string one** to **string six**. In each column, the top button opens a menu of the twelve notes from A to G♯, and the bottom button opens a menu of the octaves 1–5. Tap **Use this tuning** to apply it.

As on a guitar, string one is the highest (thinnest) string and string six is the lowest.

The chosen tuning is saved in the open piece as a `%%tuning` line, so it travels with the file to GitHub. New pieces also start in it. Saved tunings are kept on the device.

## Setting up GitHub
1. On github.com, create a **private** repository for your music, for example `my-guitar`.
2. Under **Settings → Developer settings → Personal access tokens → Fine-grained tokens**, generate a key. Give it access to only that repository, with **Contents** set to **Read and write**.
3. In Pickup, tap **link github repository**, paste the key and enter the repository as `owner/name`.

You can link up to three repositories, each with a name you choose. Pieces are `.abc` files, and folders in the repository are folders in the app. Pins, order and dates are kept in `.pickup.json`. Changes are committed automatically a few seconds after you make them. Pickup keeps its own settings and storage, separate from codeABC, even when both are hosted under the same GitHub Pages address.

## Install on iPhone / iPad
1. In this repository, open **Settings → Pages**, choose **Deploy from branch**, then `main` / root.
2. Open `https://<you>.github.io/Pickup/` in Safari.
3. Tap **Share → Add to Home Screen**.

## Files
| Path | What |
| --- | --- |
| `index.html` | The whole app |
| `sw.js`, `manifest.webmanifest` | Offline cache and install manifest |
| `icons/` | App icon (`icon.svg` is the source): the series' `❯` prompt and cursor, with a guitar pick |
| `vendor/` | abcjs, jsPDF, svg2pdf.js (and xml2abc / jQuery for MusicXML import) |
| `sounds/` | The seven guitar sounds (see `sounds/CREDITS.txt`) |

## Credits
- [abcjs](https://github.com/paulrosen/abcjs) by Paul Rosen and Gregory Dyke, MIT licence.
- Guitar samples from [tonejs-instruments](https://github.com/Makefully-Studios/tonejs-instruments) (MIT) and GeneralUser GS by S. Christian Collins (licence in `sounds/`).
- [jsPDF](https://github.com/parallax/jsPDF) and [svg2pdf.js](https://github.com/yWorks/svg2pdf.js), MIT licence.

## If it won't open
Pickup shows a **Loading Pickup…** screen from the very first moment instead of a blank page. If it takes longer than 5 seconds, a **Reload** link appears; if the app still hasn't started after 8 seconds, a screen explains what went wrong with **Reload** and **Start fresh** buttons. When you open it, Pickup waits at most 4 seconds for GitHub before using the copy saved on your device, so a slow connection no longer leaves the screen stuck; with no connection and no saved copy you get a **Retry** button.

If it still won't open, clear only these apps' saved data rather than everything: Settings → Apps → Safari → Advanced → Website Data, search for **github.io** and delete it. Your files are in GitHub, so only the offline copies and any changes not yet synced are lost.
