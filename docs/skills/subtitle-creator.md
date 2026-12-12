# subtitle-creator

Create or refine natural SRT or WebVTT subtitles from video, audio, or an existing subtitle track.

[All skills](../../README.md#skills) · [한국어](subtitle-creator.ko.md)

<a id="install"></a>

## Install

```text
Use $skill-installer to install skills/subtitle-creator from https://github.com/smturtle2/codex-skills.
```

## Requirements

The host must support choosing a model and reasoning effort for subagents.
By default, subtitle workers use the latest Terra model available when the work is assigned, with reasoning effort `max`.
The subtitle helper uses uv and Python 3.11 or later.

Provide a local video or audio file, an SRT or WebVTT track, or both.
To check synchronization, include the matching media.
Specify the target language or request subtitles in the original language.
If you omit the language, the agent uses your language.

## Examples

```text
Use $subtitle-creator to create subtitles for {media_path} in {target_language} and save them to {output_path}.
```

```text
Use $subtitle-creator to translate {subtitle_path} into {target_language}.
```

```text
Use $subtitle-creator to refine {subtitle_path} and sync it with {media_path}.
```

## Subtitle production

The main agent starts with existing subtitles or saved dialogue and timestamps when available.
Otherwise, it records the dialogue and its timing across the requested portion of the media.
If no dialogue is found, the agent reviews the recording before accepting an empty track.

The main agent sets shared terminology and tone, assigns passages with surrounding context, and reviews the combined result.
Workers translate as needed and flag unclear passages for review.
They keep spoken dialogue, remove descriptions of music, sound effects, and actions, and split or combine cues to fit the language and speech rhythm.

When working from subtitles alone, the agent uses the original cue times as a reference.
If it cannot verify how the subtitle timeline matches the media, it keeps the subtitle timeline and reports that synchronization is unverified.

## Working files

Each new run uses a unique ID in `.codex-skills/subtitle-creator/{run_id}/` at the project root unless you specify another location.
Resume existing work in its original directory, including runs created under the earlier skill name.
Keep `/.codex-skills/` ignored in Git unless you intend to version its contents.

The agent saves the source, timing observations, decisions, and completed passages.
For media, it tracks requested, completed, and pending intervals so interrupted work can resume.
Covering every interval does not guarantee that every word was captured.
Only disposable files created during the current run are removed.

[Work data and helper commands](../../skills/subtitle-creator/references/work-data.md)

## Output

The agent saves a separate subtitle file with the final text, line breaks, and timing.
By default, it keeps the input subtitle format or uses SRT when working from media alone.
Source formatting and positioning remain available for reference in the working files.

The helper checks source coverage, timing, and whether the saved file matches the reviewed subtitles.
The agent reports the saved paths, coverage, types of annotations removed, passages checked against the media, and remaining uncertainties separately from the subtitle text.

[Read the agent instructions](../../skills/subtitle-creator/SKILL.md)
