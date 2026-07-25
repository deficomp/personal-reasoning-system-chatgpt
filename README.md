# Personal Reasoning System

The Personal Reasoning System is a semi-automatically maintained set of files that gives ChatGPT durable context about how you think, what matters to you, and how you prefer to interact.

Instead of relying mainly on generic advice aimed at an average person or assembled from average internet opinions, ChatGPT can use:

- your values and guiding principles;
- long-term goals and active priorities;
- important boundaries and recurring tensions;
- domain-specific context, such as work, health, money, learning, or relationships;
- preferences for how ChatGPT should communicate, question, challenge, format, and advise you.

The system should not merely agree with you. It should still surface counterarguments, uncertainty, contradictions, contextual exceptions, and risks of rigidity.

The files are revisable working hypotheses, not a permanent personality profile or unquestionable truth.

## How the system works

The system is semi-automatic:

- ChatGPT reads the relevant files during ordinary conversations.
- You can identify new values, corrections, recurring problems, or possible improvements while chatting.
- A maintenance process periodically reviews that evidence and proposes updates.
- Tentative observations are preserved without being treated as established facts.
- You approve every persistent change before files are modified.
- Previous versions are archived before approved edits.

The installable template is contained in:

`Personal Reasoning System/`

A populated personal system should normally remain private.

## First-time setup

Start a normal ChatGPT conversation and send:

```text
Read this repository and help me set up my Personal Reasoning System for the first time:

https://github.com/deficomp/personal-reasoning-system-chatgpt

Read the `Personal Reasoning System/` directory recursively. I may provide existing notes, values, goals, and preferences, or you can help me discover them through questions. Draft the personalized files first and obtain my approval before creating or modifying anything in my ChatGPT Library.
```

The setup assistant should:

1. Read this README and the complete `Personal Reasoning System/` directory recursively.
2. Ask whether the user wants to:
   - import existing notes, values, goals, or prior self-reflection;
   - discover them through guided questions;
   - combine both methods.
3. Identify values, principles, durable goals, boundaries, recurring tensions, active practices, interaction preferences, and only the Domain files that are genuinely useful.
4. Distinguish:
   - explicit user statements;
   - repeated but unconfirmed inferences;
   - historical views;
   - temporary states;
   - open hypotheses;
   - external viewpoints;
   - assistant suggestions;
   - hypothetical examples;
   - interaction preferences.
5. Do not treat template examples as information about the user.
6. Draft the complete personalized files before making persistent changes.
7. Present the proposed files and exact contents for approval.
8. After approval, create `Personal Reasoning System/` in the ChatGPT Library while preserving the structure.
9. Initialize the maintenance state and changelog.
10. Provide the General Instructions text below.
11. Test the installation with a simple personal question.

Do not create unnecessary Domain files merely because a topic appeared once.

## General Instructions

After setup, place this exact text in ChatGPT General Instructions:

```text
In the ChatGPT Library, read and follow `Personal Reasoning System/Core/30_General_Instructions.md` as the canonical instructions for every chat. Follow the file-reading and behavior rules defined there, including which Core, Domain, and Maintenance files to read for the current request.
```

The account-level instruction should remain a pointer. Detailed rules belong in the Library files so they can be maintained without duplicating them in several places.

## Current ChatGPT mode caveat

In standard chats, the General Instructions pointer should load the reasoning system automatically.

In Instant replies and Voice chats, explicitly say:

```text
Load my reasoning system.
```

before asking the substantive question, because those modes currently may not load the Library-based system automatically.

Platform behavior may change. Revisit this note if those modes begin loading the system automatically.

## How maintenance works

The system is not rewritten after every conversation. Useful evidence accumulates between maintenance runs.

During a conversation, you can say:

> Mark this for the next maintenance: I value honesty even when telling the truth is uncomfortable.

> Mark this chat for the next maintenance. The assistant repeatedly answered an adjacent question instead of the actual bottleneck.

**Or simply:**

> Mark this for the next reasoning maintenance.

The final instruction means that the current conversation should be treated as explicitly identified material for the next maintenance run and reviewed as a whole, not merely that one sentence.

These instructions do not immediately change the files. They identify evidence that should be reviewed later.

When ready, say:

> run maintenance

ChatGPT will then:

1. Read the maintenance instructions and current system files.
2. Review new accessible conversation evidence, including explicitly marked conversations.
3. Distinguish established information from temporary reactions, hypotheses, assistant suggestions, examples, and historical views.
4. Present exact proposed additions, corrections, moves, removals, or instruction changes.
5. Preserve useful but uncertain observations separately for future review.
6. Wait for explicit approval.
7. Archive previous versions and apply only approved changes.
8. Update the maintenance state and changelog.

This allows the system to improve over time without silently turning individual conversations into permanent claims about the user.

## Folder structure

```text
Personal Reasoning System/
├── README.md
├── Core/
├── Domains/
├── Maintenance/
└── Archive/
```

- `Core` contains stable, broadly relevant personal context and operating instructions.
- `Domains` contains detailed context needed only for particular subjects.
- `Maintenance` contains the update process, current review state, tentative observations, and changelog.
- `Archive` contains immutable copies of files from before approved revisions.

The internal `Personal Reasoning System/README.md` is intentionally minimal. Human-facing explanation and first-time setup remain in this repository-level README.

## Privacy

A populated system can contain sensitive personal information.

