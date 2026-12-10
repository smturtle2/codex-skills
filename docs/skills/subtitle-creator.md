# subtitle-creator

Create natural SRT or WebVTT subtitles from timed speech evidence.
New speech recognition and audio analysis each require an explicit request or authorization.

[All skills](../../README.md#skills) · [한국어](subtitle-creator.ko.md)

<a id="install"></a>

## Install

```text
Use $skill-installer to install skills/subtitle-creator from https://github.com/smturtle2/codex-skills.
```

## Requirements

The host must support subagents with an explicit model and reasoning effort. Semantic workers default to the latest Terra available through the host with reasoning effort `max`, selected when work is dispatched. The subtitle helper uses uv and Python 3.11 or later.

Supply an SRT or WebVTT track if available and include the media if the requested work requires it.
Use the requested target language, or the user's language if none is specified.
Requesting the source language produces same-language subtitles.
Requested speech recognition requires a usable local runtime and existing model data.
The agent uses operational GPU execution when supported and CPU otherwise, and reports an unavailable required capability.

## Examples

```text
Use $subtitle-creator to create a new subtitle file from {subtitle_path}.
Language: {target_language}
Output: {output_path}
```

Omit the language or output path to use its default.

```text
Use $subtitle-creator to transcribe the speech in {media_path} and create a subtitle file.
```

```text
Use $subtitle-creator to revise {subtitle_path} and listen to the audio in {media_path} to check and adjust subtitle synchronization.
```

## Subtitle production

The agent starts with existing timed text when available, including subtitle tracks and saved recognition results.
Attaching media or asking for subtitles does not by itself request speech recognition or audio analysis.
Initial transcription and additional recognition each stay within the scope the user explicitly authorized for speech recognition.
If there is neither timed text nor a previously accepted dialogue-free result and the user has not authorized speech recognition, the agent reports that it cannot create the subtitles and does not publish an empty track.

The main agent maintains shared terminology and tone, allocates coherent passages with neighboring context, and reviews the final result.
Terra workers compose the subtitles and identify uncertain passages.
They use the timed text and other evidence already available, and flag passages that need more evidence without automatically running additional recognition.

Source captions and recognition results are observations interpreted in the context of the surrounding dialogue.
The agent translates dialogue when needed.
Music, sound-effect, and situation annotations are removed while actual dialogue remains.
Source cues can be combined or split to fit the target language and speech rhythm.

Full recognition records the requested, completed, and pending ranges and their result files, so interrupted work can resume within the same authorized scope.
Processing every range does not establish that every spoken word was recognized.
An empty recognition result alone does not justify an empty subtitle track.

Timing can use existing cue times and timestamps already returned by a recognizer.
New direct listening, waveform analysis, voice activity detection, and speech alignment require explicit audio analysis authorization, even when speech recognition was requested.
Likewise, an audio analysis request does not by itself request transcription.
If the relationship between the subtitle and media clocks is not established, the agent uses the source subtitle clock and reports that synchronization was not verified.
Unresolved meaning and evidence limitations are reported separately from the delivered subtitle text.

## Working files

Working files default to the project-root-relative `.codex-skills/subtitle-creator/{run_id}/`. Use a unique directory for new work; a requested location takes precedence. Resume existing work at its original path, including runs created under the earlier skill name. Keep `/.codex-skills/` ignored in Git unless its contents are intentionally versioned.

The helper initializes shared source and work data from the available timed evidence. Read the saved source, work, recognition records, and decisions when continuing; retain completed passages and useful recovery data. Clean up only expendable intermediates created by the current run.

[Work data and helper commands](../../skills/subtitle-creator/references/work-data.md) · [Speech evidence](../../skills/subtitle-creator/references/audio-evidence.md)

## Output

A new SRT or WebVTT file with the authored subtitle text, line breaks, and times, plus resumable work data and a report of the actual saved path, processing coverage, recognition used, timing evidence reviewed, and remaining limitations. Save the final track separately from every input. When no output format is requested, use SRT for media-only input or the existing subtitle track's format.

Source formatting and positioning are retained as working reference; the helper publishes plain display text. Its structural, coverage, timing, and publication checks support the agent's content review. Translation quality and speech synchronization require evidence from the actual content and media.

[Read the agent instructions](../../skills/subtitle-creator/SKILL.md)
