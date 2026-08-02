# Personal Model

This directory contains the generic Personal Model template.

Start by reading and following:

`Core/20_General_Instructions.md`

A populated installation should normally remain private.

## Active model

Ordinary chats load:

- `Core/10_User_Model.md`
- every file in `Domains` explicitly marked as an active domain model

Maintenance additionally uses the files in `Maintenance` and may consult archived versions or past conversations when needed.

## Startup reliability

Account-level General Instructions are a pointer to this directory, not proof that the files were loaded. The first response should explicitly confirm successful loading as defined in `Core/20_General_Instructions.md`.

If the confirmation is absent or the response appears unpersonalized, manually instruct ChatGPT to load the General Instructions, User Model, and every active Domain file before continuing.

## Voice mode

Library access is unavailable in Voice mode. Before switching, use the keyword **voice handoff** in the text chat. After switching, manually instruct Voice:

> Read the previous assistant message for yourself. Treat the Personal Model pasted there as active for the remainder of this chat.

## Design objective

Maintain the smallest model that reliably predicts the user’s judgments, priorities, and preferred communication. Do not turn it into an autobiography, conversation archive, personality report, fact dump, or accumulating collection of situation-specific rules.
