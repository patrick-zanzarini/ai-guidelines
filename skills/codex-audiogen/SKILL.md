---
name: codex-audiogen
description: >-
  Generate or edit audio (sound effects, music, ambience, speech) by delegating
  to Codex through T3 Code. Use only when the user invokes /codex-audiogen,
  explicitly asks to use codex-audiogen or Codex for audio, or approved a plan
  that includes audio generation.
---

# Generate Audio With Codex

Delegate the request to Codex. Codex selects the tools and the method. Pass what the user needs, not how to do it.

## Delegate

1. Collect the request from the conversation. Ask the user only when missing information prevents a useful result.
2. Call the T3 Code tool `delegate_task`. T3 Code tools can load late, so search for the tool once before you report it absent.
   - `title`: `Codex audio: <SHORT_NAME>`
   - `target`: `{"providerInstanceId": "codex", "model": "gpt-6.3-astra", "options": {"reasoningEffort": "medium"}}`. Change the model or effort only when the user asks.
   - `mode`: `async`
   - `task`: the brief below
3. Give the user the child thread link and end the turn if no other work remains. T3 Code wakes this thread when Codex finishes. Do not poll.
4. For later changes, start a new job with the file paths and the needed facts. Do not send more work to a finished job, because Codex then processes its full history again.

Do not call `orchestrator_capabilities` only to confirm the model. Its default list omits `gpt-6.3-astra`. If you need to check, use `search: "gpt-6.3-astra"`.

## Brief

Codex does not see this conversation. Include each item that applies:

- **Request:** what to make or edit, in the user's own words, plus relevant context such as the purpose, mood, and where the audio will be used.
- **Requirements:** only the constraints that the user or the project sets, such as duration, format, sample rate, loudness, seamless looping, or the exact script.
- **Inputs:** absolute paths of reference audio and audio to edit.
- **Output:** an absolute destination path. Default: `output/audiogen/` in the current workspace.

End the brief with this text:

> Choose the best method yourself. Do the work yourself, without subagents. Do not overwrite existing files unless the request says so. Do not change project code or Git state. Check the duration, format, and levels of each final file before you finish. Audio that you play stays in your context, and too much of it causes repeated compaction. Compare takes with measurements first. Then play one mono, low-bitrate clip of up to 15 seconds from each final file. For a loop, play the seam. Do not play the same audio again. After an edit, play only the changed part. Never print audio data as text. If you cannot listen, say so. Report the absolute path of each final file, the method that you used, and any requirement that you did not meet. If you cannot produce the result, report the exact cause.

## Finish

1. Read the result with `task_status`.
2. Confirm that each file exists, is not silent, and has the correct duration and format. Use `ffprobe` and `ffmpeg` when they are available. Tell the user whether Codex listened to the audio.
3. Report the paths, the method, and any unmet requirement. If the job failed, report the cause. Do not switch the provider or the model, and do not start a new job, unless the user asks.
