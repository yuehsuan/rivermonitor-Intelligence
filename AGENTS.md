# Repository Instructions

## Collaboration Default

This repository uses a discussion-first workflow.

- Before creating, editing, renaming, or deleting any file, the agent must first discuss the proposed change with the user.
- The discussion must include:
  - why the change is needed
  - which files are expected to change
  - what the expected outcome will be
- The agent must wait for explicit user approval before making any file change.

## What Counts As Approval

Approval must be clear and affirmative. Examples:

- `幫我改`
- `可以，開始做`
- `請直接修改`
- `就照這個方案改`

The following do not count as approval to edit files:

- `幫我看一下`
- `幫我想一下`
- `先評估`
- `先討論`
- `你覺得呢`

If the user intent is ambiguous, default to no file edits.

## Allowed Without Extra Approval

The agent may do the following without extra approval:

- read files
- inspect repository structure
- review code
- analyze requirements
- propose plans
- explain trade-offs

These actions do not grant permission to edit files.

## Editing Guardrail

- Do not infer implementation approval from a request for analysis or design discussion.
- Do not start writing files immediately after presenting a plan.
- After discussion, pause and wait for the user's explicit go-ahead before editing.
- If the user asks for a draft document or patch but does not clearly approve writing files, provide the proposal in chat first.

## Priority

If there is any conflict between speed and discussion, prefer discussion first.
