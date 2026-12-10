# Subtitle Work Data

Read before acquiring timed evidence, briefing a composition worker, or editing a run. The helper uses UTF-8 JSON and integer milliseconds. Establish the relationship between subtitle, clip, and original-media clocks before authoring media-based evidence or output.

Brace placeholders represent values from the current work. The data templates describe record shapes; construct values with their actual types and serialize them as JSON. Times are integer milliseconds, and collection placeholders represent arrays with the actual number of entries.

## Prepare Timed Evidence

Existing subtitle tracks already supply timed observations:

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" inspect \
  --input "{subtitle_path}" --workdir "{run_dir}"
```

Use `--encoding {encoding}` when the subtitle needs a different encoding; the default is `utf-8-sig`. Omitting `--workdir` prints its parsed source snapshot without creating a workspace.

To initialize from recognition rather than a subtitle track, keep the native outputs and normalize the observed segments and processing receipt in an evidence file.
This import does not perform recognition.

```text
{
  "version": 1,
  "media_path": "{media_path}",
  "requested_range": {"start_ms": {requested_start_ms}, "end_ms": {requested_end_ms}},
  "completed_ranges": {completed_ranges},
  "pending_ranges": {pending_ranges},
  "segments": {segments}
}
```

| Collection | Entry shape |
| --- | --- |
| `completed_ranges` | `{"start_ms": {start_ms}, "end_ms": {end_ms}, "result_path": "{result_path}"}` |
| `pending_ranges` | `{"start_ms": {start_ms}, "end_ms": {end_ms}, "reason": "{reason}"}` |
| `segments` | `{"start_ms": {start_ms}, "end_ms": {end_ms}, "text": "{recognized_text}"}` |

Paths are absolute or relative to the evidence file's directory. `media_path` and each native `result_path` must name an existing file when preparing the source. Use actual recognition results and preserve their original files. Segment times use the original media clock; add clip offsets when the runtime returns clip-relative times.

Record the actual requested range and completed recognition ranges, with any unresolved ranges in `pending_ranges`. Retain successful results and resume incomplete acquisition in this evidence file. Overlapping completed ranges are combined for coverage; gaps and pending ranges keep the initial evidence incomplete. A completed processing range does not establish that every spoken word was recognized.

If `segments` is empty, add a nonempty `empty_review` explanation only if evidence available under [Authorize New Audio Work](../SKILL.md#authorize-new-audio-work) supports a dialogue-free result.
If that evidence is insufficient, leave the result unresolved and do not publish an empty track.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" prepare \
  --evidence "{evidence_path}" --workdir "{run_dir}"
```

`prepare` reports `evidence_ready`, recognition coverage, and any `errors`, `blockers`, or `missing_ranges`. It writes no workspace while acquisition is incomplete. Exit `0` means the initial evidence is ready, `1` means the evidence is invalid or incomplete, and `2` means it could not be read or the command could not be completed. Omitting `--workdir` checks and describes the evidence without initializing work.

Both `inspect` and ready `prepare` use the same initializer to create `source.json` and `work.json` in the selected run directory. Acquisition files and working notes can already be there; initialization preserves them and requires that neither `source.json` nor `work.json` exists. Resume saved state when either work file is already present. Composition continues through the same work contract below.

## Source and Work Files

New `source.json` snapshots have `version: 2`, source `path`, `format`, and `encoding` under `source`, a `cues` list, a `metadata` list, and `inputs` listing protected absolute input paths. Each cue has an ID, `start_ms`, `end_ms`, and `text`, with an optional original `identifier` or timing `settings`. IDs use `s{index}` with a one-based observation index independently of original subtitle identifiers.

Subtitle imports use format `srt` or `vtt`. Recognition imports use `timed-evidence`; their `source.path` names the evidence JSON, and `inputs` includes that file, the media, and the native result files. The `recognition` receipt preserves `media_path`, `requested_range`, `completed_ranges`, `pending_ranges`, and any `empty_review`. Once initial evidence is prepared, keep this snapshot as the common source reference; subsequent recognition supplies separate observations for the affected passages. Saved snapshots can be used without requiring the external media and native results to remain present for text publication.

Source text retains markup and inline timestamps, which may carry speaker and timing context. Header, style, region, and comment metadata are archived for reference. WebVTT timestamp mapping can change the relation between the subtitle clock and the media clock. The translated output is a plain display-text subtitle track; compose target text and line breaks accordingly. The writer encodes literal `&`, `<`, and `>` as character references so text is not interpreted as cue markup. Keep the source snapshot as the common reference when resuming or combining worker results.

`work.json` starts with an empty target language and empty collections. Set `target_language` to the selected language and author the results in this shape:

```text
{
  "version": 1,
  "target_language": "{target_language}",
  "groups": {groups},
  "omitted": {omitted},
  "pending": {pending},
  "notes": {notes}
}
```

| Collection | Entry shape |
| --- | --- |
| `groups` | `{"source_ids": {source_ids}, "cues": {cues}}` |
| `source_ids` | `"{source_id}"` |
| `cues` | `{"start_ms": {start_ms}, "end_ms": {end_ms}, "text": "{subtitle_text}"}` |
| `omitted` | `{"source_ids": {source_ids}, "reason": "{reason}"}` |
| `pending` | `{"source_ids": {source_ids}, "reason": "{reason}"}` |
| `notes` | `"{note}"` |

One group relates source cues to authored output cues, allowing sentences to be merged or split. Each `source_ids` array must be nonempty and contain IDs from `source.json`; each group's `cues` array must also be nonempty. A source ID belongs exactly once across `groups` and `omitted`. Removing a sound annotation from a cue that also contains translated dialogue leaves that cue in its translated group. A group may carry an optional `note`.

Write groups and their output cues in delivery order, with nondecreasing start times.
When the correspondence to the media timeline is established, use that timeline for the output.
Otherwise use the source subtitle timeline and do not claim media synchronization was verified.
Recognition-derived output stays within its requested range on the media timeline.
Each output cue has nonempty display text, no blank lines within the cue, and an end time greater than its nonnegative start time.
An annotation-only source can yield an empty track when every source ID is explicitly omitted.
Reviewed recognition with no relevant speech can enter the same work path with no source cues.

Use `pending` for material decisions awaiting resolution. An entry may include `start_ms` and `end_ms` to identify a review range on the original media timeline. Pending entries can reference already drafted or unassigned cues and block export. After resolving a decision, update its translation and remove the pending entry. Record an accepted interpretation and important remaining evidence limitations in `notes`; keep them separate from delivered text.

## Worker Results and Resume

Brief a worker with the owned source IDs and their observed text and times, adjacent context, target language, shared terminology and tone decisions, existing observations, and relevant delivery specifications.
Have it return `groups`, `omitted`, `pending`, and `notes` for its owned range.
The main agent merges those results into `work.json`, resolves passage joins, and updates shared decisions.

Preserve completed results when obtaining new evidence or repairing a passage. Resume by reading `source.json`, `work.json`, working notes, and the current check result in the same run directory. Existing version-1 source and work snapshots remain usable in their original locations, including earlier skill workspaces. Initialization creates new work; continuing an existing run uses its saved files without recreating or relocating them.

## Check and Publish

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" check --workdir "{run_dir}"
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" export \
  --workdir "{run_dir}" --output "{output_path}"
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" check \
  --workdir "{run_dir}" --output "{output_path}"
```

`check` reports `valid` for structurally usable data, `complete` for source coverage with a target language and no pending decisions, and `export_ready` for the combined conditions. Recognition-derived work also rechecks its saved acquisition receipt and requested range. Inspect `errors`, `blockers`, `warnings`, `unprocessed_ids`, and recognition coverage to identify remaining work. An exit code of `0` means ready, `1` means invalid or incomplete, and `2` means the input could not be read or the command could not be completed.

Measurements include counts, per-cue characters, line lengths, reading speed, and overlapping times. Character counts are Unicode code points including spaces and punctuation, excluding line breaks; the reported rate is that count divided by the cue duration. Use these to review the affected content under the selected delivery requirements. Each overlap record identifies an earlier cue still active at the current cue's start; overlaps can represent simultaneous speech, so assess them in context. Source correspondence checks cannot establish preservation of meaning.

When the actual media duration is known and the output is on that media timeline, pass `--media-duration-ms {media_duration_ms}` to `check` and `export` to check that boundary.
The last source cue is not a media-duration measurement.

`export` writes a complete UTF-8 SRT or WebVTT file and returns its actual `saved_path` with check information. Choose the requested format, using the subtitle input format or SRT for media-only input when none was specified. Keep the destination separate from every input and the run data. An existing destination requires `--overwrite`, used only with replacement permission. `check --output` compares the published cue text, including its literal-text encoding, and times with the current work data; export again after revisions.
