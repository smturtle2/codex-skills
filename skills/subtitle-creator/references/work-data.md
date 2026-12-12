# Subtitle Work Data

The helper uses UTF-8 JSON and integer milliseconds.
Establish the relationship between subtitle, clip, and original-media clocks before applying media times.

Replace brace placeholders with values from the current run, using arrays for collections.

## Prepare Timed Evidence

For an existing subtitle track, use `inspect`.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" inspect \
  --input "{subtitle_path}" --workdir "{run_dir}"
```

Use `--encoding {encoding}` to override the default `utf-8-sig`.
Omitting `--workdir` prints the parsed source snapshot without creating a workspace.

For video or audio without a subtitle track, save the observed dialogue, timing, and progress in an evidence file.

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
| `segments` | `{"start_ms": {start_ms}, "end_ms": {end_ms}, "text": "{spoken_text}"}` |

Paths are absolute or relative to the evidence file's directory.
At preparation time, `media_path` must point to the local media file and each `result_path` to the file containing that range's observations.
If you recorded the observations directly in `evidence.json`, use `"result_path": "evidence.json"` for those ranges.
Order segments by start time on the original media timeline, adding the clip's start offset to clip-relative times.

Record the intervals actually reviewed in `completed_ranges` and any unresolved intervals in `pending_ranges`.
Resume in the same evidence file, preserving completed observations.
Overlapping completed ranges count once toward coverage.
Gaps and pending ranges block initialization.
Full coverage alone cannot establish that every spoken word was captured.

If `segments` is empty, verify that the requested range contains no relevant dialogue and record the basis for that conclusion in `empty_review`.
If you cannot confirm it, leave the result unresolved and do not publish an empty track.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" prepare \
  --evidence "{evidence_path}" --workdir "{run_dir}"
```

`prepare` reports `evidence_ready`, range coverage, and any `errors`, `blockers`, or `missing_ranges`.
It writes no workspace while coverage is incomplete.
Exit `0` means the initial evidence is ready, `1` means the evidence is invalid or incomplete, and `2` means it could not be read or the command could not be completed.
Omitting `--workdir` checks and describes the evidence without initializing work.

Both `inspect` and a successful `prepare` create `source.json` and `work.json` in the selected run directory, preserving existing evidence and notes.
If either work file already exists, resume the saved state in place.

## Source and Work Files

New `source.json` snapshots have `version: 2`, source `path`, `format`, and `encoding` under `source`, a `cues` list, a `metadata` list, and `inputs` listing protected absolute input paths. Each cue has an ID, `start_ms`, `end_ms`, and `text`, with an optional original `identifier` or timing `settings`. IDs use `s{index}` with a one-based observation index independently of original subtitle identifiers.

Subtitle imports use format `srt` or `vtt`.
Media observations use `timed-evidence` with the evidence JSON as `source.path`.
The `inputs` list protects that file, the media, and any separate observation files.
The `recognition` field preserves `media_path`, `requested_range`, `completed_ranges`, `pending_ranges`, and any `empty_review`.
Keep later observations separate from this snapshot.
Saved snapshots remain usable for publication even when the original media or observation files are no longer present.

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
For `timed-evidence`, keep output within the requested media range.
Each output cue has nonempty display text, no blank lines within the cue, and an end time greater than its nonnegative start time.
An annotation-only source can yield an empty track when every source ID is explicitly omitted.
Media confirmed to contain no relevant speech can enter the same workflow with no source cues.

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

`check` reports `valid` for structurally usable data, `complete` for source coverage with a target language and no pending decisions, and `export_ready` for the combined conditions.
For `timed-evidence`, it also checks the saved range coverage and output times against the requested range.
Inspect `errors`, `blockers`, `warnings`, `unprocessed_ids`, and any `recognition` report to identify remaining work.
An exit code of `0` means ready, `1` means invalid or incomplete, and `2` means the input could not be read or the command could not be completed.

Measurements include counts, per-cue characters, line lengths, reading speed, and overlapping times. Character counts are Unicode code points including spaces and punctuation, excluding line breaks; the reported rate is that count divided by the cue duration. Use these to review the affected content under the selected delivery requirements. Each overlap record identifies an earlier cue still active at the current cue's start; overlaps can represent simultaneous speech, so assess them in context. Source correspondence checks cannot establish preservation of meaning.

When the actual media duration is known and the output is on that media timeline, pass `--media-duration-ms {media_duration_ms}` to `check` and `export` to check that boundary.
The last source cue is not a media-duration measurement.

`export` writes a complete UTF-8 SRT or WebVTT file and returns its actual `saved_path` with check information. Choose the requested format, using the subtitle input format or SRT for media-only input when none was specified. Keep the destination separate from every input and the run data. An existing destination requires `--overwrite`, used only with replacement permission. `check --output` compares the published cue text, including its literal-text encoding, and times with the current work data; export again after revisions.
