# Personal Model for ChatGPT

The Personal Model is a compact, revisable set of files that gives ChatGPT durable context about how a user thinks, what matters to them, and how they prefer to interact.

It can contain:

- values and long-term goals;
- stable reasoning tendencies and recurring tensions;
- boundaries, commitments, and current operating policies;
- domain-specific context with durable decision value;
- preferences for communication, questioning, challenge, formatting, and advice.

The model should not merely agree with the user. It should still surface factual corrections, counterarguments, uncertainty, contradictions, contextual exceptions, and risks of rigidity.

The files are working hypotheses, not a permanent personality profile or unquestionable truth.

## Architecture

```text
Personal Model/
├── README.md
├── Core/
│   ├── 10_User_Model.md
│   └── 20_General_Instructions.md
├── Domains/
│   └── README.md
├── Maintenance/
│   ├── 10_Maintenance_Instructions.md
│   ├── 20_State_and_Candidates.md
│   └── 30_Calibration_Tests.md
└── Archive/
    └── README.md
```

- `Core/10_User_Model.md` is the integrated generative model of the user.
- `Core/20_General_Instructions.md` defines how ChatGPT loads and applies the model.
- `Domains/` contains only durable context that is genuinely specific to a subject.
- `Maintenance/` contains the update procedure, current state, tentative observations, changelog, and calibration tests.
- `Archive/` contains immutable copies of files from before approved revisions.

Maintain the smallest model that reliably reconstructs the user’s likely judgment in new situations. Do not turn it into an autobiography, conversation archive, fact dump, or accumulating collection of situation-specific rules.

## First-time setup

Start a normal text conversation in ChatGPT and send:

```text
Read this repository and help me set up my Personal Model for the first time:

https://github.com/deficomp/personal-reasoning-system-chatgpt

Read the repository README and the complete `Personal Model/` directory recursively. I may provide existing notes, values, goals, preferences, or prior self-reflection, or you can help me discover them through questions. Draft the personalized files first and obtain my approval before creating or modifying anything in my ChatGPT Library.
```

The setup should:

1. Read this README and the complete `Personal Model/` directory recursively.
2. Ask whether to import existing material, use guided questions, or combine both methods.
3. Build one compact integrated user model rather than an autobiography or fact dump.
4. Create only Domain files with durable decision value.
5. Distinguish commitments, policies, repeated inferences, temporary states, historical views, open hypotheses, assistant suggestions, and hypothetical examples.
6. Treat template placeholders and examples as instructions, not facts about the user.
7. Draft the personalized files before making persistent changes.
8. Present the proposed paths and exact contents for approval.
9. After approval, create `Personal Model/` in the ChatGPT Library while preserving the structure.
10. Initialize maintenance state and calibration tests.
11. Provide the account-level General Instructions pointer below.
12. Test the installation with a personal judgment question.

## Account-level General Instructions

Place this text in ChatGPT General Instructions:

```text
In the ChatGPT Library, read and follow Personal Model/Core/20_General_Instructions.md as the canonical instructions for every chat. Before answering the first user message, load every file that those instructions require. If any required file cannot be loaded, state that accurately instead of claiming successful loading.
```

Keep the account-level instruction as a pointer. Detailed operating rules belong in the Library files so they can be maintained in one place.

## Loading reliability

General Instructions express the intended startup behavior, but their presence is not proof that a particular model or ChatGPT surface actually opened the Library files. Faster models may be less reliable at following the loading procedure.

The active `Core/20_General_Instructions.md` therefore requires an explicit successful-load confirmation in the first response. If that confirmation is absent, or the response appears not to use the model, send:

```text
Load and read Personal Model/Core/20_General_Instructions.md, Personal Model/Core/10_User_Model.md, and every active file in Personal Model/Domains. State accurately whether each required file was loaded, then follow the complete active Personal Model for this chat.
```

If Library access is unavailable, attach or paste the active files into the conversation instead.

## Voice-mode handoff

Voice mode cannot access the Library. Copy the active model into the text-chat context before switching.

### Before switching to Voice

In the current text chat, send:

```text
voice handoff
```

The assistant should then:

1. Read `Core/20_General_Instructions.md`, `Core/10_User_Model.md`, and every active file in `Domains`.
2. Paste a self-contained copy of the complete active model directly into the chat.
3. Precede it with an instruction that the Voice assistant must treat the pasted text as the active Personal Model for the remainder of the chat.
4. Exclude Maintenance files, candidates, calibration tests, and Archive files.
5. Avoid summarizing or shortening unless explicitly asked for a compact handoff.
6. Confirm completion only after the complete model has been pasted.

Do not switch to Voice until that handoff message is complete.

### Required manual step after switching

After switching to Voice, make this the first spoken instruction:

```text
Read the previous assistant message for yourself. Treat the Personal Model pasted there as active for the remainder of this chat.
```

Use the full wording. A vague request to “read the previous message” can be interpreted as a request to repeat or summarize it rather than use it as operating context.

## Maintenance

The model is not rewritten after every conversation. Useful evidence accumulates between maintenance runs.

During a conversation, the user can mark evidence for later review:

```text
Mark this for the next model maintenance.
```

When ready, the user says:

```text
run maintenance
```

Maintenance should:

1. Read the maintenance instructions, complete active model, current state, and calibration tests.
2. Review accessible new evidence, especially explicitly marked conversations and direct corrections.
3. Distinguish established information from temporary reactions, hypotheses, examples, and assistant suggestions.
4. Prefer compression, correction, movement, or deletion over indefinite accumulation.
5. Present exact proposed operations, paths, wording, structure, and reasons.
6. Wait for explicit approval.
7. Archive previous versions and apply only approved changes.
8. Update state, candidates, changelog, and calibration tests.

## Privacy

A populated model can contain sensitive personal information. Keep personalized files private unless deliberately choosing otherwise. This repository should contain only the generic template.
