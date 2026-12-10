---
name: subtitle-creator
description: Create or refine natural SRT and WebVTT subtitles from existing tracks or timed speech evidence. Run speech recognition or audio analysis only when the user explicitly requests or authorizes that operation.
---

# Subtitle Creator

Build subtitles from timed speech evidence through contextual interpretation, translation where needed, annotation cleanup, segmentation, timing refinement, and review. The main agent owns evidence acquisition, shared context, terminology, tone, work allocation, and final acceptance. Workers compose their assigned passages; the helper reads and writes timed data and checks coverage, timing values, and publication consistency.

Use the requested target language, defaulting to the user's language.
Deliver a separate subtitle file at the requested destination.
If no destination is specified, choose a descriptive filename with the target language, preserving a supplied subtitle format or using SRT for media-only input.

Set `SKILL_DIR` to this skill's absolute directory and run from the session project root. Keep working files in `.codex-skills/subtitle-creator/{run_id}/` unless the user chooses another workspace. Use a unique ID for new work and resume existing runs at their original paths, including older locations. Retain native recognition results, decisions, completed passages, and recovery data; remove only expendable intermediates created by this run.

When creating the default workspace in a Git project, ensure `/.codex-skills/` is ignored unless the user intends to version that data.

## Authorize New Audio Work

Before acquiring evidence, decide separately whether the user has explicitly requested or authorized each operation.
Run an operation only within its authorized scope.

- Speech recognition (STT) includes initial transcription and targeted re-recognition, with any clip extraction needed for recognition and the segment or word times the recognizer returns.
- Audio analysis includes direct listening to interpret or synchronize subtitles, speech alignment, voice activity detection, and waveform analysis.

Neither operation authorizes the other.
A media attachment, a general subtitle request, or a request to refine cue timing does not by itself authorize either operation.
Reuse supplied or saved text, timestamps, and observations without reprocessing the audio.
On resume, use prior explicit authorization only where it still applies to the same work and range.
Do not infer authorization from saved evidence.

## Acquire Evidence and Delegate

Read [references/work-data.md](references/work-data.md) before preparing or editing a run.
Reuse existing timed text or previously accepted dialogue-free recognition evidence, including saved work when resuming.
Import an existing subtitle track with `inspect`.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" inspect \
  --input "{subtitle_path}" --workdir "{run_dir}"
```

If neither form of evidence is available and STT is not authorized, perform any explicitly requested audio analysis that can proceed without a subtitle track.
Report that subtitle creation lacks timed text and stop without initializing subtitle work or publishing a substitute track.

If initial recognition is authorized and needed, follow [Transcribe Speech](references/audio-evidence.md#transcribe-speech) for the requested media range within the authorized scope.
If authorization covers only part of the requested range, retain those observations without treating the full range as complete.
Prepare complete initial evidence using the same work-data contract.

```bash
uv run --script "$SKILL_DIR/scripts/subtitle_io.py" prepare \
  --evidence "{evidence_path}" --workdir "{run_dir}"
```

When both media and a subtitle track are supplied, use existing evidence or authorized audio work to establish their edition and clock relationship.
If their relationship remains unverified, keep the subtitle track's time base and report the limitation.

Read the timed source and available context to establish coherent passage boundaries and shared name, term, relationship, and tone decisions.
Keep those decisions compact in the run's notes and update them when later context changes an interpretation.

Default composition workers to the latest Terra model available through the host, with reasoning effort `max`; resolve the concrete model when dispatching and honor an explicit user override. Report an unavailable requested model or reasoning setting.

Assign coherent contiguous passages with enough neighboring source to interpret references and sentence boundaries.
Give each worker its owned source IDs, source and target language, shared decisions, available speech evidence, delivery constraints, and the work-data contract.
Workers use the supplied evidence and flag passages needing more evidence to the main agent.
Workers return results for their owned IDs for the main agent to merge and use neighboring passages only as context.
Parallelize independent passages within available capacity.

## Compose Subtitles

- Preserve meaning, speaker intent, relationships, and tone in natural target-language speech.
  Treat subtitle tracks and recognition results as fallible observations and interpret them using surrounding dialogue and existing evidence.
  Keep important remaining uncertainty in working notes and the completion report.
- Remove non-dialogue sound, music, and situation descriptions by their meaning. Preserve dialogue sharing the same cue, and retain useful speaker information as working context. Interpret spoken or sung content according to the requested content scope.
- Distinguish rolling-caption duplication from repeated speech using neighboring cues and existing evidence.
  Reconstruct sentence meaning across source cue boundaries before choosing the target cuts.
- Split and merge cues around meaning, speech rhythm, speaker changes, and reading time. Keep phrases together where the target language needs them, and use concise phrasing that preserves the intended information. Apply the requested delivery specifications and use timing measurements to locate passages needing attention.
- Keep delivered cue text focused on the composed subtitles. Store explanations, evidence requests, and accepted limitations in the work data.

If STT is authorized, follow [Transcribe Speech](references/audio-evidence.md#transcribe-speech) for requested transcription that has not been completed or unclear intervals within the authorized scope.
Keep new observations separate from the initial source and continue independent composition while resolving passages.
If audio analysis is authorized, follow [Analyze Audio](references/audio-evidence.md#analyze-audio) for the requested review.
Otherwise refine segmentation and timing from existing cues and timestamps without claiming audio-based synchronization was verified.
If existing and authorized evidence does not resolve a material decision, leave it pending.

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

Review `errors`, `blockers`, `warnings`, and timing measurements. Resolve pending decisions, reconcile requested recognition coverage, and account for every source cue through a composed group or an explicit omission. After changing work data, export again and check the published file. Structural checks establish processing coverage, correspondence, and file consistency; meaning and synchronization require content and media evidence.

Report the actual saved subtitle and run paths, source coverage, removed annotation categories, and any recognition or audio analysis performed, including its scope and evidence.
State when the subtitle uses source timing without verified synchronization.
Report remaining limitations separately from the delivered cue text.
Claim completion after the requested acquisition and passage reviews are complete, `export_ready` is true, and the published file matches the accepted work data.
