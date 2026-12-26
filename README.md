# Funkinfinity

**A procedural funk song generator. One HTML file, nothing recorded, and never the same song twice unless you ask for it by number.**

### ▶ [funkinfinity.com](https://funkinfinity.com/)

Open the page and touch it anywhere. A song starts. When it ends the page spins another, and it keeps doing that for as long as you leave it open. It is laid out for a phone and works the same with a mouse and a keyboard.

A funk band and a room full of machines are playing the same song at the same time. You hear one of them at a time, and the song keeps cutting between them: a bar of the band, a bar of the machines, one beat of one dropped into the other's sentence. What was sounding on the record that gets cut simply stops, and the holes that fall out are part of the music.

Every sound is made on the spot from plain waves and noise with the Web Audio API. There are no samples, no libraries, no build step, no accounts, and the page sends nothing anywhere. Download for offline use here or on public facing site by simply saving the webpage.

## Tickets

Every song comes from a **ticket**: a number (there are about 4.3 billion) and three knobs. A ticket is always the same song, on every machine, every time. Its number sits under its name, and **LINK** copies an address that brings that exact song back.

## Two records

Each ticket is pressed twice.

| | The band's record | The machines' record |
|---|---|---|
| **Groove** | power-chord guitar and scratches, a drum kit, bass | synth stabs and ticks, a drum machine, squelch bass |
| **Players** | piano, picker, violin, bass guitar, organ, xylophone, flute, harpsichord | e-piano, acid line, sax, wub bass, poly synth, chip, clarinet, pluck |
| **Its own** | the ticket's own beat, all the way | a two-bar build and a drop with a kick on every beat |

The two are the same song note for note, always at the same place in it. **BAND** and **MACHINE** cut from one to the other where the song stands. **SWAP DRUMS** and **SWAP BASS** trade the drummers and the bass between them, so the band can play over the drum machine (and get its build and its drop) while the machines play over the kit. The small print on the two buttons, r97x and r98, is the revision each record came from.

## A song

A song is 36 bars.

- **A way in**, four bars, one of twelve: the drums or the guitar first with the groove piling on after, a naked riff, a drum call, a fanfare, a fuse, a stack, a seed, a swell, a growl, a found sound (a bell, a clock, a siren), or one of the band in disguise.
- **Two verses**, sixteen bars each. A verse is a set piece, who plays and when, and a ticket takes two different ones from a pot of twenty-six: THE DUEL, ROUND THE ROOM, FOOD FIGHT, SLOW DANCE, PILE ON, BOGARTING, SHOWDOWN and the rest. On the machines' record the first verse is the groove and the second is the drop.
- **The fade** takes the second verse's last four bars. On the bar line where it ends, the next ticket starts.

## FUNK and BEAT

Two dials decide what a song does with its two records. Both run from 0 to 0.99.

**FUNK** is how much a song cuts between the records by itself.

| FUNK | |
|---|---|
| 0 | The song picks one record and stays on it. |
| 0.25 | It is that record's song, and the other is heard from once or twice. |
| 0.5 | Still one record's song, but at the places that matter, the drop first of all, the two trade. |
| 0.75 | One record is home and keeps coming back. Most of the song helps itself to the other. |
| 0.99 | They trade nearly all the way through. |

The dial stops at 0.99. Funk = 1 is something you approach.

Every song also has a **shape**, named beside the dial, that says where the trading goes. The dial fills the shape in.

- **front door** trades on the way in, leaves the four bars before the drop alone, and trades quick when the drop lands
- **switch** builds the trading up to the drop and then hands the drop to the other record
- **stairs** adds a little every phrase
- **slide** comes in trading and settles
- **seams** puts the other record at the end of each phrase, the way a drummer fills
- **turns** goes by whole phrases, turn about
- **talk** cuts where the players hand the floor over, so one record calls and the other answers
- **free hand** cuts wherever the most is going on

**BEAT** is how often a song changes its selection of SWAP DRUMS and SWAP BASS. There are four selections, and a change never comes sooner than four bars after the last.

| BEAT | |
|---|---|
| 0 | The song picks one of the four and keeps it. |
| 0.5 | Half and half: one selection up to the drop, another from the drop on. |
| 0.75 | Four sections. |
| 0.99 | A new selection every four bars. |

When a change at the drop brings the drum machine in, it arrives two bars early and plays the build, so the drop lands.

Each dial has an **AUTO** button, on when the page opens. On AUTO every song takes its own place on that dial, anywhere on it, and about one song in ten is a 0. Move a dial and it stays where you put it for every song. Tap AUTO to hand it back.

## Controls

| | |
|---|---|
| **The record** | Tap to stop. Tap again to start the song from the top. |
| **SPIN** | A new ticket. |
| **BAND**, **MACHINE** | Cut to that record now. In a song that is cutting for itself, the record you tap is the song's home from there on. |
| **SWAP DRUMS**, **SWAP BASS** | Turn that swap over for the rest of the song. The next song has its own. With AUTOPLAY off they stay where you put them. |
| **FUNK**, **BEAT**, **AUTO** | The two dials, above. |
| **MENU** | Everything below. |
| **AUTOPLAY** | On: songs, one after another. Off: the ticket's four bars go round and round and the band is yours to play. |
| **MELODY** | With AUTOPLAY off, brings the players in over the groove. |
| **SIDE A** to **D** | Which pair is playing: piano and picker, violin and bass guitar, organ and xylophone, flute and harpsichord (or their machines). |
| **A**, **B**, **A+B**, **A×B** | Hold one of the four parts: the first player, the second, call and repeat, or the two together. |
| **SWING**, **SPICE**, **DIRT** | The groove's knobs. Nudging one morphs the groove instead of re-rolling it. SPIN throws all three somewhere new. |
| **KEEP** | Keeps the ticket in a list for this visit. |
| **LINK** | Copies a link to this exact song. |
| **WAV** | Saves the groove's four bars as a seamless loop. |
| **SHOW SOURCE** | The whole program, in the page. |

| Key | |
|---|---|
| Space | MELODY |
| 1 to 4 | Hold a part |
| F | Next side |
| A | AUTOPLAY |
| R | The other record |
| D, B | Swap drums, swap bass |
| U, T | FUNK AUTO, BEAT AUTO |

## Reading the page

**The record** is the four bars coming to the needle. One turn is four bars, and the line under the needle is now. From the label out, the rings are the drums, the bass, the riff and the players, each player with a colour and a mark of its own. The label is black while the band's record is on and white while the machines' is.

**The strip over FUNK** is the whole song from left to right: black where the band's record has it, white where the machines' has. **The strip over BEAT** has two lanes, drums over bass, each black where it is swapped. Both have a notch at every phrase and a line where the song is.

The long sleeve notes at the bottom of the page go through all of it: every ring, every way in, every set piece, every player's book of riffs.

## Things to try

1. Leave both dials on AUTO and let it run.
2. Set FUNK to 0 and play BAND and MACHINE yourself, on the beat. This is how the FUNK dial was found.
3. FUNK 0.99, BEAT 0.99.
4. FUNK 0, BEAT 0.5: one record all the way, and a new drummer or a new bass at the drop.
5. MENU, AUTOPLAY off, MELODY on. Step through the sides with F and hold parts with 1 to 4.
6. Find one you like, KEEP it, and LINK it to somebody.

## Links

| Part | |
|---|---|
| `s` | The ticket's number. |
| `b` | Bars. Always 4. |
| `k` | PUNCH, SWING, SPICE, DIRT, each 0 to 100. BARS and PUNCH are locked: the page sets them itself. |
| `x` | Where the song starts, as three digits: the record (0 band, 1 machine), drums swapped, bass swapped. Left out while the ticket is deciding those for itself. |
| `f` | FUNK in hundredths. Only there when the dial is not on AUTO. |
| `bt` | BEAT in hundredths. Only there when the dial is not on AUTO. |

Leave off `x`, `f` and `bt` and the ticket decides all of that for itself.

## Under the hood

- **One file.** About 890 KB and 10,600 lines, nearly all of it plain JavaScript, commented throughout, with no dependencies. SHOW SOURCE prints it in the page.
- **A ticket is a pure function.** The seed fixes a random field, and the knobs are thresholds over it. That is why a ticket is repeatable and why turning a knob bends a groove instead of replacing it.
- **The groove** is four bars in which every 16th is a chord burst, a scratch, or air, over the ticket's own drum line and bass line.
- **The players** are dealt their lines from written books of riffs, rolls, licks and endings, in an order that belongs to the ticket.
- **Two sound engines** run side by side into one desk, the band's and the machines'. Both are always at the same place in the song, so a cut is only a matter of who is handed the next note.
- **The song's course** is planned before it plays: which record, whose drums and whose bass, for every 16th of its 576. FUNK's cuts come from twenty-three written figures (last word, bar for bar, beat for beat, three-three-two, on the clave and so on) laid out by the song's shape. BEAT's sections fall on four-bar lines.
- **A cut** is a short crossfade placed just ahead of the beat, made by the scheduler exactly as a tap on a button makes one.

## How it got here

The revision numbers skip. They were jumped on purpose whenever the work changed direction.

- **r1** was a slot machine for victory sounds: pull the lever, get two and a half seconds of arpeggio. The ticket, the knobs, KEEP, WAV and LINK all start there. It is in this repo.
- **r6**, Funkarpeggio, turned the same machine into a funk groove generator.
- **r10 to r56** put players over the groove: a picker, then a grand piano, then violin and bass guitar, organ and xylophone, flute and harpsichord.
- **r58 to r79** made songs of it: AUTOPLAY, the set pieces, the endings, the ways in.
- **r97** drew the song as a record.
- **r98** pressed the same songs with nobody in the band, and gave them a build and a drop.
- **8191** put both records on one turntable, to be cut by hand.
- **r99** had the song do the cutting, and called how much FUNK.
- **r101** added BEAT and gave every song a shape.

The tool still calls itself FUNKARPEGGIO and counts its revisions in a line called genarpeggio. Funkinfinity is the name it goes out under.

r101 is the finished instrument. Anything past it would be a different project.

## Who made it

Scott Leonard credits Claude, Anthropic AI model, as the author of this work.  Concept was developed with Opus 4.6 Max and developed with Fable 5.1 and 5.2.

## License

Public domain, under [The Unlicense](LICENSE). Copy it, change it, host it, sell it. No permission needed and no credit required.
