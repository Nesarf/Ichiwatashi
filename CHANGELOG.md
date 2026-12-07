# Changelog

Version boundaries are the git tags; the date after each version is the tag's creation date. Every entry
below is traceable to a commit message — where a release carried more work than a list can hold, the
entries are grouped by subject and say so.

## Unreleased

### Changed

- **The CI matrix stops claiming platforms it cannot run.** Python 3.9 is gone from the ubuntu cell
  (the runner no longer offers it) and macOS is gone entirely — its jobs were cancelled three runs in a
  row, so a green matrix would have been a statement about nothing.
- **`pixelate` is documented in the README**, which the 0.4.x releases never did. A command that exists
  and is undescribed reads as unsupported.

### Added

- **`MAP.md`: the engineering map.** The next person can read the shape of the repository instead of
  reconstructing it, and each entry carries the measured size of what it maps.

## v0.4.1 — 2026-10-24

### Changed

- **`--edges` is refused at the command line rather than deleted.** The implementation and its tests
  stay, because the flag was withdrawn before it was finished, not because the code was wrong. A caller
  who passes it now learns that it is off instead of getting a silently different picture.

## v0.4.0 — 2026-10-24

### Added

- **`pixelate`: downsampling by majority, a palette cut, and the rim between areas.** Two options decide
  whether a face survives the reduction: `--colours` and `--sample`.
  - `--sample mode|darkest|contrast` decides what a block of pixels becomes — the modal colour, the
    darkest one, or the highest-contrast one. Which of the three is right is a property of the drawing,
    so it is the caller's call and not a default worth hiding.
  - `--colours 0` means no palette cut, so a run can downsample alone and be compared against a run
    that does both.

## v0.3.2 — 2026-10-22

### Fixed

- **The unused-entry hint no longer fires on drawings made only of parts.** Where the tool cannot know
  which entries are in use, it now says nothing instead of guessing — the hint had been reporting the
  absence of evidence as evidence.

## v0.3.1 — 2026-10-22

### Added

- **Hints while drawing, and an inventory of parts.** Both had been described before they existed; this
  is the release where a script can ask what a drawing is made of while it is being made.
- **`shade` is reachable from a script**, rather than only from the command line.

## v0.3.0 — 2026-10-22

### Added

- **Six construction verbs, and the record of what each one refuses.** `mirror` (draw one half, let the
  tool place the other), `part` (one body, several expressions, instead of four drawings that drift
  apart), layers (the same drawing in passes, composed on the way out), region verbs (copy a rectangle
  elsewhere, flip one in place), `mask` (a rectangle every later write has to land inside), and `unit`
  (1 unit is N pixels, and positions snap to it).
- **The sample-data charter, written before a single image was collected.** What may be stored, and why,
  is easier to hold to when it is decided before there is anything to be tempted by.

## v0.2.0 — 2026-10-21

### Added

- **`profile`: where a sprite sits between the two measured generations.** The judge had two reference
  tables and no way to say which one a given drawing belonged to.
- **The artifact tests itself before it is published.** A wheel that builds, passes `twine check` and
  installs can still be missing the thing it needs at run time, which is what the next entry under
  v0.1.0 records.

## v0.1.1 — 2026-10-21

### Fixed

- **The artifact's own claims are true now.** Released one day after v0.1.0 because the packaged build
  asserted things about itself that did not hold.
- **One version string is read without a parser**, because the matrix runs Python 3.9 and the obvious
  library for the job is newer than that floor.

## v0.1.0 — 2026-10-21

The first release, and by far the largest: 100 commits, so the entries below are grouped by subject
rather than listed one commit each. Every number in them was measured before it was written down.

### Added

- **The judge, before any generator.** A generate-judge-refine loop needs something that can say
  whether an image is good before it needs something that can make one, and pointing the first version
  at a sprite known to be good falsified two of its own assumptions immediately. What shipped:
  anti-aliasing as a silhouette measurement (interior detail does not move it, a band on the edge does),
  outline split into variation and predictability (`0` of 160 real sprites raise a note), `pixel_scale`
  carrying its phase, confidence and periodicity class (a measured run-count floor plus two rules took
  59 false positives on 300 real sprites to zero, while upscales are still detected after 20 bad pixels),
  `shade` taking its band from distance to the boundary (perpendicular spread 2.59 to 0.71 on a slope,
  all four sides banded), and palette roles judged by the fill-to-outline relation rather than by
  position — the positional criterion found no outline at all on 16 of 20 real sprites.
  - **`highlight` was measured and the answer is that it cannot be verified.** Seven criteria from loose
    to sharp span two orders of magnitude, and the plausible middle has no ground truth to check
    against. It is recorded under a name that says what it is, instead of being tuned until it agreed
    with the sample.
  - **The intensity sign test does not measure anti-aliasing on pixel art**: it is silent on a
    one-unit stair and fires on plus-or-minus-one rounding residue, because it looks for local extrema
    and an anti-aliased edge is a monotone slope.
  - The colour metrics are verified against the values the formulas' authors published, and the sampler's
    default metric is the one that passed that check.

- **The corpus, as executable gates.** 160 TH155 sprites admitted, every gate proven to refuse, and the
  scope written down as a machine-readable field after the first figure titled `CORPUS SOURCES` was
  found to be measuring manifest rows. Two of three sources have no rows by design, and now say so.
  - **Reference buckets by generation.** Judging the 160 TH155 sprites with the TH123 table flagged 50
    of them; with their own table, 5. `palette_size` is deliberately absent from the TH155 bucket
    because it is not a property of those drawings.

- **The shared 5x7 font, as an asset this repository owns.** A source in `assets/`, a command that emits
  a sibling's bitmap format, and a check that names what is missing instead of reporting that it parsed.
  - Letters including 26 lowercase, digits, punctuation and space cover an English UI. The lowercase
    letters, the apostrophe and the hash were the last of them, and `--check` reported each gap before
    it was filled — the gap was found by the check rather than noticed by eye.
  - **The hash collided with the comment marker**, and the tab decides between them — a glyph whose first
    character is `#` is a glyph only when a tab follows it.
  - The probe against the font Volcano already ships reproduces 59 of 60 glyphs byte for byte; the one
    that does not is a defect the type refuses.

- **The panel: one definition, three renderers, and a pixel check that reads it back.** `panel.json`
  carries layout, roles, colours and characters keyed alike plus a checksum over canonical JSON, because
  the four tools are not one language — investigating the remaining sides found Volcano is PowerShell and
  Node, so embedding cannot be an import.
  - The outermost frame is drawn by this project too: the system title bar is removed, and dragging plus
    the close mark are reimplemented from the same layout.
  - **Body text got its own ink role.** Measured before the change: all three renderers drew report text
    in `title_text`, so changing the title bar's colour restyled every report and nothing anywhere said
    the body was borrowing. Readers prefer `content_text` and fall back to the bar's ink, so an embedder
    can pick up a re-export on its own schedule.
  - **Two readers now have to draw the same picture, not merely embed the same data.** Both `panel_window.py`
    copies are separate on purpose, and that is the one thing that can drift while every tree's own suite
    stays green. The check compares two products — the character rows and the pixels — because a case-folding
    defect once lived in both copies and neither tree's tests could see it.
  - Input is modelled rather than handled ad hoc: keys become actions and actions move a focus ring, so a
    whole keystroke transcript is assertable without a display.

- **Construction primitives and history.** Undo and redo, so a shape script can step back over its own
  earlier steps instead of being re-run. Snapshots rather than diffs, because the acceptance test is pixel
  identity. A panel became one history entry, which exposed that the large tier had been exhausting the
  undo history — `draw` never opened a shape while `rect` always had.

- **A release path, and the incomplete artifact it caught.** The first wheel had eleven modules and no
  assets, so an installed copy could not find its own font while build, `twine check` and install all
  succeeded. The assets moved inside the package and `FONT_PATH` stopped depending on the working
  directory; both are asserted now.

### Fixed

- **A citation that did not exist was removed.** `Niu and Zhao` was invented; the measurement lineage is
  recorded with the real sources, and the gap that made it tempting is written down as a gap.
- **`sample()` counted the transparent ground as `#000000`.** On a real sheet that made transparency the
  most frequent entry in a palette the sprite does not contain. The palette command now names which
  parameter limited the count.
- **`shade()` fixed vertical thickness rather than perpendicular thickness**, so on a slope it sawtoothed
  between `depth` and `depth/sqrt(2)` while a rectangle was exact.
- **The two GIF losses are not equally acceptable**, so `--allow-loss` was split: flattened alpha destroys
  information while quantisation is a loss of degree, and a caller who accepted the second and not the
  first had no way to say so.
- **The CI cli job had been red since the scope gate landed**, running a 16 px sample through a judge that
  refuses anything below 24 px and treating the refusal as a failure. Both sides are asserted now, and the
  refusal side is the one worth keeping.
- **The export side could not write an RGBA palette at all** — it raised `TypeError`, and nothing called it
  in a test until grid import needed it.
- **`frames` was broken on every directory it accepted**, found while building the second drift measure.
