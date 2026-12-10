# Audio Evidence

Use only the procedure allowed by [Authorize New Audio Work](../SKILL.md#authorize-new-audio-work).
The main agent coordinates audio work and supplies observations to the workers that need them.

## Transcribe Speech

Start with the session's exposed tools, the calling project's environment, and any provided runtime information.
Identify a local speech runtime with an executable interface and existing model data, then consult its own usage and device support.
Confirm that it can read the supplied media or an extract produced by an available media tool.

Use supported GPU execution when the selected runtime and model can operate on that device.
Use CPU when GPU execution is unavailable or fails for an identified backend or resource reason.
Retain useful completed results when changing the execution device, and record the actual runtime, model, device, and any fallback used.

Report any unavailable recognition capability with the affected media range.
Continue work supported by existing evidence and retain unresolved acquisition ranges or material interpretation decisions until they have been addressed.

Establish the requested media range and the portion authorized for recognition before processing.
Retain the native result files, completed ranges, and any failed or pending ranges.
Resume authorized unprocessed portions using the retained results.
A whole-file call can supply one completed range if the whole file is in scope.

For follow-up recognition, collect unclear original-time intervals with their source cue IDs, competing readings, and relevant context.
Combine overlapping requests and include enough surrounding speech to recognize complete phrases within scope.
Reuse the loaded runtime where supported and coordinate requests to avoid competing model loads.

Use the tool's interval support or extract the required audio.
Retain the start offset of any extracted clip.
If the recognizer returns clip-relative times, add the clip start offset to put them on the original-media clock.
Check the runtime's timestamp convention before converting.

Normalize initial observations according to [Subtitle Work Data](work-data.md), including its procedure for empty recognition results.
Retain follow-up results separately from the initial source.
Provide relevant observations and any documented confidence or timing information to the responsible worker.
Judge disagreements using surrounding dialogue, speaker intent, terminology, and available evidence.
Revisit earlier terminology decisions when stronger evidence changes an interpretation.
Record accepted corrections and remaining uncertainty in the work notes.

## Analyze Audio

Choose the method that addresses the user's requested review.

- Direct review of the matching media can assess a reading against the speech or check onset, cutoff, turn changes, and viewing rhythm.
- Speech alignment maps available text to the media timeline.
- Voice activity and waveforms locate speech or pauses.
  Identify which utterance belongs to a proposed cue before using those boundaries.

When refining subtitle timing, account for natural segmentation and the time needed to read the translation.
Recheck affected passage joins and distinguish deliberate simultaneous speech from accidental overlap.
Use available scene context to avoid revealing information too early.

Record the method, observations, and time ranges actually reviewed.
Distinguish confirmed speech synchronization from estimated timing or structural checks.
