---
name: subtitle-creator
description: Create, translate, or refine natural SRT or WebVTT subtitles from video, audio, or existing subtitle tracks.
---

# Subtitle Creator

The main agent gathers source material, sets shared terminology and tone, assigns passages, and reviews the final subtitles.
Workers compose their assigned passages.
The helper reads and writes timed data and checks coverage, timing values, and publication consistency.

Use the requested target language, defaulting to the user's language.
Deliver a separate subtitle file at the requested destination.
If no destination is specified, choose a descriptive filename with the target language.
Unless the user requests a format, keep the supplied subtitle format or use SRT for media-only input.

Set `SKILL_DIR` to this skill's absolute directory and run from the session project root.
Keep working files in `.codex-skills/subtitle-creator/{run_id}/` unless the user chooses another workspace.
Use a unique ID for new work and resume existing runs at their original paths, including older locations.
Retain source observations, decisions, completed passages, and recovery data.
Remove only expendable intermediates created by this run.

When creating the default workspace in a Git project, ensure `/.codex-skills/` is ignored unless the user intends to version that data.

## Media Access

- Video Understanding (`video_view`) — inspect video and audio together or audio alone.
- `audio()` — listen to audio from local files.
- FFmpeg — extract, trim, or convert media when needed.

## Acquire Evidence and Delegate

Read [references/work-data.md](references/work-data.md) before preparing or editing a run.
Resume saved work in place, reusing completed observations and decisions.

For a new run with an existing subtitle track, import it with `inspect`.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" inspect \
  --input "{subtitle_path}" --workdir "{run_dir}"
```

If media accompanies the track, check that both refer to the same edition and establish how their timelines correspond.
If the relationship is unclear, keep the subtitle timeline and report the limitation.

Without a subtitle track, record the dialogue and its timing across the requested media range.
Reuse available timed observations and save progress by range.
If any part remains inaccessible, report the gap and keep it pending.
Once the full range is covered, import the saved observations with `prepare`.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" prepare \
  --evidence "{evidence_path}" --workdir "{run_dir}"
```

Read the timed source and available context to establish coherent passage boundaries and shared name, term, relationship, and tone decisions.
Keep those decisions compact in the run's notes and update them when later context changes an interpretation.

Default composition workers to the latest Terra model available through the host with reasoning effort `max`.
Resolve the concrete model when dispatching and honor an explicit user override.
Report an unavailable requested model or reasoning setting.

Assign coherent contiguous passages with enough neighboring source to interpret references and sentence boundaries.
Give each worker its owned source IDs, source and target language, shared decisions, available speech evidence, delivery constraints, and the work-data contract.
Workers use the supplied evidence and flag passages needing more evidence to the main agent.
Workers return results for their owned IDs for the main agent to merge and use neighboring passages only as context.
Parallelize independent passages within available capacity.

## Compose Subtitles

- Preserve meaning, speaker intent, relationships, and tone in natural target-language speech.
  Resolve ambiguous wording using surrounding dialogue and available scene context.
  Keep important remaining uncertainty in working notes and the completion report.
- Remove non-dialogue sound, music, and situation descriptions by their meaning. Preserve dialogue sharing the same cue, and retain useful speaker information as working context. Interpret spoken or sung content according to the requested content scope.
- Distinguish rolling-caption duplication from repeated speech using neighboring cues and existing evidence.
  Reconstruct sentence meaning across source cue boundaries before choosing the target cuts.
- Split and merge cues around meaning, speech rhythm, speaker changes, and reading time. Keep phrases together where the target language needs them, and use concise phrasing that preserves the intended information. Apply the requested delivery specifications and use timing measurements to locate passages needing attention.
- Keep delivered cue text focused on the composed subtitles. Store explanations, evidence requests, and accepted limitations in the work data.

Revisit unclear passages in the available media to check wording, speaker changes, and timing.
Record new observations separately from the initial source and keep unresolved material decisions pending.
With subtitles alone, refine timing from the source cues.

Each worker reviews its passage.
The main agent reconciles passage joins, shared decisions, and sections changed by new evidence.

## Export and Finish

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" check --workdir "{run_dir}"
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" export \
  --workdir "{run_dir}" --output "{output_path}"
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" check \
  --workdir "{run_dir}" --output "{output_path}"
```

Review `errors`, `blockers`, `warnings`, and timing measurements.
Resolve pending decisions, check coverage of the requested range, and account for every source cue through a composed group or an explicit omission.
After changing work data, export again and check the published file.
Assess meaning and synchronization against the source material.

Report the saved subtitle and run paths, source coverage, removed annotation categories, and which passages were checked against the media.
State when the subtitle uses source timing without verified synchronization.
Report remaining limitations separately from the delivered cue text.
Claim completion after the requested acquisition and passage reviews are complete, `export_ready` is true, and the published file matches the accepted work data.
