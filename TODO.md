# BoothCue — plan and backlog

BoothCue is a JUCE plugin (VST3 only, macOS first) that shows a singer, on a
second screen, the lyrics and where we are in the song while tracking in
Ableton Live. This file is the plan; nothing here is built unless it is listed
under "Done".

## Done

- **`.als` parser** — `Source/AlsParser.{h,cpp}`, plain C++ + zlib, streaming.
  Finds the MIDI track named `parts` (case-insensitive; fallback: 2nd track)
  and returns its arrangement clips as sections (name, start, end in beats).
  Tested by `als-check` on synthetic sets; matches ALSmuse on them
  (`tools/alsmuse_crosscheck.py`). **Not yet run on a real Live set.**
- **Song model** — `Source/Song.{h,cpp}`: sections + lyric blocks -> cues,
  current / next line, count-in, bar/beat readout, tap / nudge / clear.
- **Lyric import** — `Source/LyricImport.{h,cpp}`: `[Header]` text -> blocks,
  text round trip, taps kept when the text is edited.
- **Transport hand-off** — `Source/Transport.h`: `TransportState`,
  `SharedTransport` (audio thread -> message thread, lock-free), `LoopCounter`.
- **Plugin scaffold** (step 1) — `juce_add_plugin(BoothCue)`: JUCE 8.0.15,
  VST3 + Standalone (no AU), harmeq identity (`Joris Klingen`,
  `com.jorisklingen.boothcue`, `Jokl` / `Bcue`), audio effect, no parameters.
  `PluginProcessor` passes audio through untouched and, also when bypassed,
  copies the playhead into `SharedTransport` with the loop-pass count. The
  editor is a temporary transport readout for checking a build in Live.
  The core is a static library `boothcue-core`; `-DBOOTHCUE_BUILD_PLUGIN=OFF`
  builds only the core and its checks.
  Verified on Linux: builds without warnings, pluginval strictness 10 passes.
  CI (`.github/workflows/ci.yml`) builds and tests on Linux only: the plugin
  (all tests under Xvfb + openbox, pluginval at strictness 10) and the core
  (+ the ALSmuse cross-check). The macOS job was dropped (it never got a
  runner); the Mac build and Live are tested locally by Joris.
- **Singer display** (step 2) — `Source/Prompter.{h,cpp}` (plain C++:
  `DisplaySettings` with the four show toggles, `buildScene`, tested in
  `song-check`), `PrompterPainter` (draws a scene), `PrompterView` (30 Hz,
  repaints only when what is shown changes; `F` / double-click = full screen,
  `Esc` leaves it, `T` / space call `onTap` for step 5) and `DisplayWindow`
  (top-level window owned by the processor, so it survives the editor
  closing; titled with the track name when the host gives it).
  Shows: timeline with sections, current section, playhead and loop
  bracket; section, "next: X in N bars", bar.beat, PLAY / REC / STOP and
  "PASS n"; current line large and the next line grey; the count-in as
  "2 bars", "1 bar", then a huge 4-3-2-1. Lyrics off shows the section huge
  (for players). Chords / bass-note toggles are stored but draw nothing yet.
  The editor has "Open singer display", the four toggles and a text-size
  slider. Display settings are not saved yet (step 6).
  `prompter-render` writes a PNG contact sheet of scenes;
  `plugin-smoke` drives the real processor (pass-through, playhead, display
  window, editor, state).
- **Linking the set** (step 3) — `Source/SetWatcher.{h,cpp}`: a background
  thread polls the linked file (size + modification time, once a second) and
  re-parses once a change has held still for one poll, so every save in Live
  is picked up and a half-written file isn't read. A failed read or a
  missing file is reported; the last good structure stays on screen. The
  processor's 10 Hz timer applies the reports. Editor: "Link set...",
  "Reload", "Unlink" and a status line (sections and track, read time,
  fallback to the 2nd track, missing / damaged file).
  The plugin state now holds the set's path and the last structure read
  (`<Set path track fallback><Section name start end/>...</Set>`), so the
  display works on a machine without the file and relinks when it's back.
  get/setStateInformation work on a snapshot under a lock;
  setStateInformation off the message thread is applied by the timer.
- **Editor** (step 4) — two columns, resizable. Left: the Live set (link,
  reload, unlink, status), the singer display (open / hide, the four toggles,
  text size, count-in: off / last bar only / 1, 2 or 4 bars first, and the
  rest length that makes a line an "entry"), and the transport readout.
  Right: the lyrics as text (paste, or "Load file..." for .txt) with Apply /
  Revert, and the line list: each block with the sections it is sung in
  (or why it isn't linked), each line with its start as bar.beat.16th
  (tapped in yellow, "~" = evenly spread), a note naming sections without
  lyrics, and the line being sung highlighted and scrolled into view.
  Applying edited text keeps the timing of every unchanged line (lines pair
  up by text, in order). Lyrics and their timings are saved with the set.
- **Timing the lyrics** (step 5):
  - *A good first guess*: untimed lines are spread over their section and
    snapped to the song's bar grid (bars, else half bars, else quarter bars;
    the grid follows the host's time signature), so most lines start on a
    bar line before anything is tapped.
  - *Tap-along*: Tap in the editor, or T / space in the singer display
    (Backspace = undo there), stamps the marked line (the list's selection,
    a yellow triangle) at the playhead and moves on. The playhead is taken
    at the moment of the tap (extrapolated from the last audio block, loop
    aware), minus a latency correction (0-200 ms), snapped to 16ths / 8ths
    if chosen. The cursor follows the playhead into another block, and a
    block finished in an earlier section (the 1st chorus) starts over in the
    next. Taps that would be out of order un-time their neighbours.
  - *Fixing*: nudge the selected line a quarter beat earlier / later, clear
    one line or all, and one level of undo for each of those.
  - Feedback: the last tap's result next to "Lines" in the editor, and for
    1.5 s along the bottom of the singer display (small, for whoever taps).
  - Core logic (`tapAt`, `positionAt`, `tapPosition`, `formatPosition`, the
    grid spread) is plain C++, tested in `song-check`; the processor side in
    `plugin-smoke`.
- **Lyric import for real pasted text** — tested on Bovenburen songs from the
  band's Google Doc (`tests/fixtures/lyrics`): headers without brackets
  (`verse 1`, `pre`, `Refrein:`, `Brug: first line`, `Refrein x2`), Dutch /
  short section names linking to the parts track (Refrein = Chorus, Brug =
  Bridge, Couplet = Verse, Pre = Pre-Chorus), a bare header used before =
  "this part again", a stanza repeating a part's opening without its header
  gets that header (a chorus written out again), `x 2` lines, pickups
  `(Hij is)` joined to the next line, chord-chart lines set aside (kept in
  the import report for the chord work), a title line skipped, non-breaking
  spaces and `()` placeholders cleaned. The editor says what the import did
  (orange when there are no section headers, as in Parijs / Nedertown).
  Words in parentheses are drawn dimmer on the singer display.
  Known limit: stanzas without a header join the part above them (De langste
  rij's first verses land in the Refrein); the line list shows it, a header
  fixes it.
- **Everything saved with the set** (step 6) — besides the set, the structure
  and the lyrics with their timings: the display settings (four toggles,
  text size, count-in, rest length), the tap settings (snap, latency), the
  singer display's open / closed state, position and size, and full screen,
  and the plugin window's size. A display saved on a monitor that isn't
  connected comes back on a screen that is (JUCE's window restore). An older
  state without these parts gives the defaults. Full screen restore is not
  testable under Xvfb; check it on the Mac.
- **Chords** — `Source/Chords.{h,cpp}` (detector, plain C++), `SetChords`
  (a parsed set -> detector input), notes read from the set's MIDI clips in
  `AlsParser` (loops unrolled, start / end markers, deactivated clips and
  notes skipped, muted tracks and Drum Racks marked). Track roles from the
  name (bass / vocal-melody / drums-helpers ignored) or from the notes
  (polyphony, register, steps vs leaps). Embellishment filtering on note
  starts with tolerance; passing notes decided in two passes against the
  chord; suspensions that resolve while the chord holds; ring-on up to the
  bar line; bass as a prior; key estimate and spelling; Viterbi smoothing.
  `chord-check` plays the Bovenburen charts as synthetic MIDI (block,
  arpeggio, passing / grace notes, walking bass, slash chords, melody on
  top, suspensions; also humanised): 90-100% per beat. Detection runs on
  the watcher thread after each save; the display shows previous / current
  / next chord with "in N beats", the bass note on its own (toggle), and a
  "?" on unsure chords; lyrics off = chords fill the screen (keys / guitar).
  The editor says which tracks the chords and bass come from and the key.
  Detected chords are saved with the set. **Not yet checked on a real set.**
- **Display, three zoom levels** (after trying it on a 10" iPad): the whole
  song (overview with the locator), a ticker of ~16 bars around the playhead
  (a quarter behind, the rest ahead) with the chords at their changes, the
  current one highlighted in yellow, bass notes under them, faint bar lines,
  marks where lyric lines start and the host loop, and now (the lyrics; with
  lyrics off: the chords now / next, big). Song parts are colour-coded in the
  overview and as the ticker's backgrounds: intro yellow, verse blue, chorus
  red, pre-chorus magenta, bridge purple, outro orange, others grey
  (`sectionKind`, Dutch names included). Lyrics are fitted "one line first":
  ordinary lines (~45 characters) stay on one line on a 10" iPad
  (1180x820 / 1024x768, checked by `prompter-render`), only long ones wrap.
- Tests: `ctest` runs `als-parser`, `chord-detect`, `song-logic`, `prompter-render`,
  `set-watcher` and `plugin-smoke` (the last three only with the plugin
  build; `plugin-smoke` needs a desktop session).

## v1 — still to build, in this order

Conventions: flashroll / hitnotedmx layout and style (`Source/`, `tools/`,
`installer/install.command`, `CLAUDE.md`, `STATUS.md`), harmeq's plugin
identity and CI. Namespace `boothcue`. The core (`AlsParser`, `Song`,
`LyricImport`, `Transport.h`) stays free of JUCE.

1. ~~Plugin scaffold~~ — done, see "Done" above.
2. ~~Display~~ — done, see "Done" above.
3. ~~Linking the set~~ — done, see "Done" above.
4. ~~Editor~~ — done, see "Done" above (tap controls come with step 5).
5. ~~Tap-along~~ — done, see "Done" above.
6. ~~State~~ — done, see "Done" above.
7. ~~Docs and release~~ — done: `README.md` (user guide with screenshots in
   `docs/`), `CLAUDE.md` (conventions, invariants, build, release),
   `STATUS.md` (layers, verified, changelog), `installer/install.command`
   (installs the VST3 + app next to it, harmeq style; CI builds no Mac
   package, so a release folder is made on the Mac).
8. **Real-set check** — started with "papa naar de club 3.3" (10 MB, read +
   chords in 0.5 s): sections identical to ALSmuse; choruses detected as
   Bbm | Bbm | Ab | Ab | Eb7 | Eb7 | Bbm | Bbm (key Bb minor). It showed: too
   much flicker between same-root variants (fixed: a same-root change costs
   extra), part names like "intro v2" (fixed), unnamed chorus clips (name
   them in Live), five clips all named "verse" of two lengths (lyrics link by
   count; naming decides), and two bass tracks that disagree ("modo bass 2"
   plays E under B-flat minor in verses 2 and 3: intended or not? -> a
   per-track choice of chord / bass sources in the editor, chord step 2).
   Tools: `als-check --chords <set.als> [bar beats] [lyrics.txt]` (tracks,
   roles, chords per bar under the sections, lyric linking) and
   `prompter-render --set <set.als> [lyrics.txt] <out.png> [beat ...]` (the
   real display at iPad size). The set itself is not committed (private, 10 MB).
   Follow-up: the "E" came from MODO BASS sound-selector notes (MIDI 25 / 28 /
   31, held long); notes below MIDI 33 ("A0" in Live's names) are now left
   out of chord and bass detection (ChordSettings::lowestPitch), before the
   track roles are decided. The verses now read Bbm | Ab | Eb | Bbm.
   The set was edited by hand (both Parts tracks: the detached alternative
   intro removed, every part named by its clip colour: 17 intro, 22 verse,
   26 pre, 14 chorus, 7 bridge); all its sections now link to the lyrics.
- **BoothCue's own lyrics and chords database** (decided: BoothCue reads the
  `.als` for structure and detection, and never writes it). Both are text,
  for editing, import and export, and are saved with the plugin state:
  - Chords tab: the chords as a chart (`Source/ChordChart.*`): a `[part]`
    block per song part in order, `|...|` per bar, chords split evenly in a
    bar, `.` = one more beat, `-` = no chord, empty bar = goes on, `%`,
    `||: :||`, `(alt)`, `x2`; and the band's chart lines (`Verse/Chorus: ...`)
    filling every part of those kinds. Load / Save / Apply / Revert / Undo.
    The chords follow detection after every save until a chart is applied or
    loaded; then they are kept ("Use detected" goes back). The import says
    what it filled and what it couldn't read.
  - Lyrics tab: Load / Save / Apply / Revert; Save writes the timings as
    `@bar.beat.16th` before every tapped line, Load reads them back.
  - `als-check --chart <set.als>` prints a set's detected chords as a chart.
  - Chords as MIDI (`Source/ChordMidi.*`): "Drag MIDI" in the Chords tab
    drags a .mid into Live (drop at bar 1) to use as a chord track: per chord
    a close voicing around middle C + the bass note in octave 2, the chord
    name as a text event, tempo and time signature; clicking it saves the
    .mid. Dropping a .mid on the plugin window imports its chords: by the
    chord-name text events when it has them (BoothCue's own export comes
    back exactly), otherwise detected from its notes. Other drops: .txt =
    the open tab's text (chart / lyrics), .als = link that set.
    `prompter-render --midi <set.als> <out.mid>` writes the same file.
    Dragging out of a plugin window is a host / OS feature: to check in Live
    on the Mac (it does nothing on Linux).
- **Live's clip colours** — each part is drawn in its clip's colour from the
  set (Live's 70-colour palette, by the index the clip stores), so the
  display matches Live; parts without a clip colour fall back to the colour
  by kind. Saved with the state.

### Display toggles

`DisplaySettings` carries four independent "show" toggles, all persisted:
**song part**, **lyrics**, **chords**, **bass note**. The first two belong to
v1; the last two are wired when chords land (below). With lyrics off and chords
on, the same window serves a keyboard or guitar player.

## Chords (previous / current / next)

Status: detection, reading notes from the set, the display and saving are
built (see "Done"); still open below: choosing the source tracks in the
editor (chord step 2 is by track name only so far), manual chords (step 4),
transpose / capo, and a check on real sets.


Goal: the display also shows the previous, current and next chord, so it works
for keyboard and guitar tracking. Ideally BoothCue reads the MIDI in the linked
set, detects the chords and their timing, and shows them alongside the lyrics.

1. **Read the notes** — extend `AlsParser` to return, per MIDI track, its
   arrangement clips *with notes*:
   - `MidiClip/Notes/KeyTracks/KeyTrack`: pitch in `MidiKey@Value`, notes in
     `Notes/MidiNoteEvent` (`Time`, `Duration`, `IsEnabled`), times relative
     to the clip's content.
   - Map to song time with the clip's `Time`, `CurrentStart`, `CurrentEnd`
     and `Loop/{LoopStart, LoopEnd, StartRelative, LoopOn}`; looped clips
     repeat their content until `CurrentEnd`.
   - Skip muted tracks (`DeviceChain/Mixer/Speaker/Manual`) and deactivated
     clips. Keep the streaming design: notes are collected only for the
     tracks that are asked for.
   - The parser currently stops at the `parts` track; with chords on it has
     to read to `</Tracks>`.
2. **Pick the source tracks** — editor setting: "Chords from: auto / these
   tracks". Auto = MIDI tracks whose notes overlap in threes or more for a
   good part of the song, leaving out the `parts` and `length` helpers and
   drum tracks (a `DrumGroupDevice` in the device chain). "Bass from" works
   the same way and defaults to the lowest-playing monophonic track; without
   one, the bass note is the lowest note of the chord tracks.
3. **Detect** — new plain-C++ module `Chords.{h,cpp}` with a `chord-check`
   CTest. Keys parts hide the harmony in embellishments (passing and
   neighbour notes, grace notes, trills, runs, arpeggios), so the detector
   filters and weighs notes before it matches anything, leans on the bass,
   and smooths over time instead of judging each beat on its own.

   **a. Separate the bass.** The bass line is its own input: the bass track
   from chord step 2 ("Bass from") if there is one, otherwise the lowest sounding note of the
   chord tracks, followed per beat. Short low notes that move by step between
   two longer ones (walking-bass passing notes) are skipped for this. The
   bass is the strongest single clue to the root.

   **b. Filter embellishments** before weighing (each rule a named setting
   with a test of its own):
   - *Short off-beat notes*: shorter than a 16th (at the song's tempo) and
     not starting on a beat → dropped: grace notes, trills, fast runs.
   - *Passing and neighbour notes*: a short note that moves by step (1 or 2
     semitones) between two longer notes, on a weak part of the beat → dropped.
   - *Appoggiaturas and suspensions*: a note on the beat that resolves by
     step down (or up) within a beat to a note that fits the chord → its
     weight moves to the resolution note. This keeps a 4–3 suspension from
     reading as sus4, unless it never resolves (then it IS sus4).
   - *Repeated and arpeggiated notes*: every note in a slice counts for the
     whole slice it sounds in, plus a short carry-over (as if the sustain
     pedal were down), so a broken chord adds up to the chord. Live clip
     envelopes for CC64 (sustain) extend notes where present; how Live
     stores them still needs checking on a real set.
   - *Melody on top*: a run of single high notes on a keys track (above the
     chord voicing, mostly stepwise) counts as melody and weighs little.

   **c. Weigh what's left** per beat slice, per pitch class:
   duration inside the slice × metric weight (bar downbeat > other beats >
   off-beats) × register weight (bass register > middle > notes above ~C6)
   × track weight (chord / pad tracks full, guitar full, lead or vocal-melody
   tracks low or out; tracks that look monophonic and high are treated as
   melody automatically) × velocity (gently: 0.75 .. 1).

   **d. Match with the bass as a prior.** Score each candidate (root ×
   quality: maj, min, dim, aug, sus2, sus4, 7, maj7, m7, m7b5, dim7, 6, m6,
   add9, plus "power chord" root + 5th) against the weights:
   - reward the weight on chord tones, with the root and 3rd counting most
     and the 5th least (allowed to be missing);
   - penalise heavy weight on notes outside the chord;
   - add a bonus when the bass note is the root, and a smaller one when it
     is the 3rd or 5th (inversions → slash chords such as C/E);
   - with only bass + one other note, prefer the simplest chord that fits
     the key over exotic ones;
   - on a tie, the simpler chord and the one in the song's key win.

   **e. Smooth over time** with Viterbi over the beat slices: each slice's
   candidate scores, plus a cost for changing chord that is lower on a bar
   or half-bar line than mid-bar (harmonic rhythm), and a minimum chord
   length of one beat. This stops a single passing chord-tone flicker from
   becoming a chord change, and lets a strong bass move on a downbeat win.

   **f. Key and spelling.** Estimate the key per section with pitch-class
   profiles (Krumhansl-style) over the filtered weights; a diatonic chord
   gets a small bonus in (d), and roots are spelled from the key (Bb, not
   A#, in F). A `KeySignature` / scale stored in the set, if present, wins.

   **g. Confidence.** Each detected chord keeps its winning margin. Low
   confidence shows as the chord name with a "?" (or keeps the previous
   chord); the editor lists low-confidence spots so they can be corrected
   with manual chords (chord step 4).

   **h. Test it against known answers.** `chord-check` fixtures are short
   MIDI note lists with hand-labelled chords per beat: the same
   progression played as plain block chords, inverted, arpeggiated, with
   passing notes and grace notes, with suspensions that resolve and that
   don't, with a melody on top, with a walking bass. The check reports
   accuracy per fixture and fails below a threshold; a `--explain` dump
   prints per-beat weights and the top three candidates, for tuning on
   real sets. Real songs of Joris's with known chords become fixtures as
   soon as there are some.

   Result: `ChordTrack` = sorted `{ start, end, root, quality, bass, confidence }`.
4. **Manual chords** — detection will be wrong sometimes, and audio-only
   songs have nothing to detect. The lyric import already sets chord-chart
   lines aside (`LyricImportReport::chordCharts`) in the band's own notation,
   which this step should read: `Verse/Chorus: ||: Am | | |Dm E(7b13) :||`
   (an empty bar = the chord goes on, `-` = no chord, `||: :||` repeats,
   `(Bb)` / `(Csus4)` = alternatives, slash chords `C/G`, `Db/Ab`, labels
   naming one or more sections). The charts in `tests/fixtures/lyrics` are
   also ground truth for the detector once matching MIDI exists. The lyric text takes chord lines per section,
   e.g. `| Am | F | C G |`, one bar per cell, which override detection for
   that section. Stored in the plugin state like the lyrics.
5. **Show** — `Song` gets `chordAt` / `previousChord` / `nextChord`; the
   display gets a chord row: previous (small, dim), current (large), next
   (medium) with the bars/beats until the change, and the bass note under the
   current chord when "bass note" is on. A transpose / capo setting shifts
   what is shown for guitar.
6. **Limits to state up front** — audio tracks are not analysed (no audio
   chord detection in this plan); arpeggios and sparse voicings need the
   half-bar slice setting; tempo and time-signature changes inside a song are
   still not handled.

## Song folder (done)

*Link song...* links a song's folder of the band's songbook
(`../bovenburen_manager`): `lyrics.txt` and `chords.txt` are read at every
poll (once a second; taken when two reads agree) and applied as Apply would,
with the starts from `timings.txt` and from the current state laid over the
text (`keepStarts`). Taps, nudges and clears write `timings.txt`. The two
text files are never written. Open: showing in the Lyrics / Chords tabs that
the text follows the folder (editing it there is overwritten by the next change
in the songbook), and sending the playhead to phones (the plan's step 4).

## Later

- **Timings from the set** (a proposal, accepted per section, then tapped /
  nudged where needed): phrase starts from a melody / topline MIDI track (a
  note after a rest), from the starts of phrase-cut guide-vocal audio clips,
  or from arrangement locators. Joris: "maybe later".

- Time-signature changes inside a song.
- Windows build (needs a zlib for the parser; JUCE's can be used there).
- Out of scope for now: pitch display, meters, producer notes / talkback,
  comp sheet.
