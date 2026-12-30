---
name: codex-imagegen
description: >-
  Generate or edit images by delegating to Codex through T3 Code. Use when the
  user invokes /codex-imagegen, explicitly asks to use codex-imagegen or Codex
  for images, approved a plan that includes image generation, or when a
  repository workflow designates Codex for image generation.
---

# Generate Images With Codex

Delegate the request to Codex. Codex selects the tools and the method. Pass what the user needs, not how to do it.

## Delegate

1. Collect the request from the conversation. Ask the user only when missing information prevents a useful result.
2. Call the T3 Code tool `delegate_task`. T3 Code tools can load late, so search for the tool once before you report it absent.
   - `title`: `Codex image: <SHORT_NAME>`
   - `target`: `{"providerInstanceId": "codex", "model": "gpt-6.2-sol", "options": {"reasoningEffort": "high"}}`. Change the model or effort only when the user asks.
   - `mode`: `async`
   - `task`: the brief below
3. Give the user the child thread link and end the turn if no other work remains. T3 Code wakes this thread when Codex finishes. Do not poll.

Do not call `orchestrator_capabilities` only to confirm the model. If you need to check, use `search: "gpt-6.2-sol"`.

## Brief

Codex does not see this conversation. Include each item that applies:

- **Request:** what to make or edit, in the user's own words. Add context only when Codex cannot make a useful image without it.
- **Requirements:** only the constraints that the user or the project sets, such as size, format, transparency, or exact text.
- **Inputs:** absolute paths of the images to edit and of the necessary reference images.
- **Output:** an absolute destination path. Default: `output/imagegen/` in the current workspace.

**Keep the request short.** A long request replaces the design of the user with a new one.

- **To edit or continue an approved image:** the image is the design. Send only this image. Say in two to four sentences what changes, and end with "Keep everything else in the picture exactly the same". Tell Codex to give this text to the generator word for word.
- **For a new image:** describe one idea, and only the points that the user named.
- Do not describe an existing design again. Do not add corrections, style rules, or lists of forbidden things that the user did not ask for.

End the brief with this text:

> Choose the best method yourself. Do the work yourself, without subagents. Do not overwrite existing files unless the request says so. Do not change project code or Git state. Look at each final image before you finish. Report the absolute path of each final file, the method that you used, and any requirement that you did not meet. If you cannot produce the result, report the exact cause.

## Finish

1. Read the result with `task_status`.
2. Confirm that each file exists, and look at each image.
3. Report the paths, the method, and any unmet requirement. If the job failed, report the cause. Do not switch the provider or the model, and do not start a new job, unless the user asks.
