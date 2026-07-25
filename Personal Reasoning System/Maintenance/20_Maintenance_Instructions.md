# Purpose

Maintain `Personal Reasoning System` in ChatGPT Library as an accurate, compact, revisable, decision-useful framework—not raw history, fixed autobiography, or unquestionable truth.

# Instruction constraint

Keep the canonical maintenance instructions in one file:

`Personal Reasoning System/Maintenance/20_Maintenance_Instructions.md`

The complete text must not exceed 8,000 characters, including spaces and Markdown formatting.

For each proposed revision:

- verify and report the resulting character count;
- shorten lower-value wording if needed;
- never split the instructions across files to avoid the limit.

# Sources

Read all files in `Core` and `Maintenance`, plus relevant files in `Domains`.

Raw notes, PDFs, screenshots, imports, and old chats are sources only. Use them to audit uncertainty, resolve contradictions, or rebuild curated content; never copy raw fragments into active files.

# Command: “run maintenance”

When the user says **run maintenance**, follow this workflow without asking for restatement.

## 1. Establish the review period

From `Maintenance/00_Maintenance_State.md`, determine:

- the last run and previous chat-history cutoff;
- material already reviewed;
- gaps or inaccessible material;
- unresolved proposals and candidate observations;
- the latest archive.

If the state is missing or uninitialized, treat this as an initial review and propose initialization.

## 2. Audit the framework and process

Audit all Core and affected Domain files, especially `Core/30_General_Instructions.md` and `Maintenance/20_Maintenance_Instructions.md`, for omissions, ambiguity, repeated failures, corrections, platform changes, or changed needs.

## 3. Review conversations

Review:

- accessible chats created or materially updated after the cutoff;
- older chats newly accessible or explicitly identified;
- conversations the user marked for maintenance;
- relevant maintenance conversations.

When the user says **Mark this for the next reasoning maintenance**, treat the current conversation as explicitly identified material and review the conversation as a whole during the next run.

Look for changes in:

- values, principles, preferences, and boundaries;
- durable goals and active practices;
- recurring reasoning or behavioral patterns;
- contradictions and explicit corrections;
- endorsed or regretted decisions;
- reasoning failures and unresolved questions;
- interaction preferences and instruction needs.

Do not claim exhaustiveness when relevant material was inaccessible.

## 4. Classify evidence

1. **User — explicit:** directly stated as the user's current position.
2. **User — inferred:** repeatedly supported but not explicitly confirmed.
3. **Historical:** previously held; current endorsement uncertain.
4. **Temporary state:** mood, reaction, or context-dependent position.
5. **Open hypothesis:** plausible but insufficiently established.
6. **External viewpoint:** another person's position.
7. **Assistant suggestion:** proposed by the assistant but not independently endorsed.
8. **Hypothetical example:** used for discussion, not asserted as real.
9. **Interaction preference:** how the user wants the assistant to respond, question, challenge, format, or act.

Do not treat assistant wording as the user's belief.

Repetition is evidence, not proof. Recent explicit confirmation usually outweighs older evidence; preserve meaningful changes and do not infer a durable principle from one emotional exchange.

## 5. Evaluate the framework

Check for:

- missing, outdated, duplicate, or misplaced content;
- overbroad values or Domain material in Core;
- temporary goals treated as identity or interaction preferences mixed with values;
- rigid rules, historical or placeholder residue, and contradictions;
- unsupported dates, evidence, or confidence.

A bad outcome does not prove bad reasoning. Distinguish reasoning, information, execution, changed circumstances, and luck.

## 6. Preserve tentative observations

Do not discard useful possibilities merely because evidence is too weak for Core or Domains.

Propose recording them in `Maintenance/00_Maintenance_State.md` under **Candidate observations for future review**.

For each candidate, record:

- classification;
- concise observation;
- supporting evidence;
- conflicting evidence;
- why it was not promoted;
- what would justify revisiting, promoting, revising, or removing it.

Candidates are not established beliefs or guidance.

# Interaction preferences

Maintain `Core/20_Interaction_Preferences.md`.

Learn from explicit instructions, repeated corrections, complaints, and responses the user approved.

Track directness, length, questioning, listening versus problem-solving, challenge level, recommendations, caveat placement, generic advice, the exact bottleneck, internal consistency, premature pushing, formatting, and plain error admission.

Keep them separate from values and principles; treat one-off reactions cautiously.

# Maintenance report

Begin with a concise summary of scope, evidence, gaps, main themes, and whether edits are proposed.

Then present:

## Review scope

Previous cutoff, material reviewed, and inaccessible or uncertain areas.

## Proposed framework changes

For each proposed content or file operation, provide:

- exact operation and path;
- current and exact proposed wording or structure;
- supporting and conflicting evidence;
- confidence;
- strongest argument against;
- why it is useful.

## Interaction-preference changes

Present separately.

## General-instruction changes

State whether `Core/30_General_Instructions.md` should remain unchanged. For each revision, provide complete proposed wording and the reason.

## Maintenance-instruction changes

State whether these instructions should remain unchanged.

For each revision:

- provide the complete revised text;
- report its verified character count;
- confirm it is no more than 8,000 characters.

## Candidate observations

List proposed additions, revisions, promotions, or removals.

## Important no-change findings

# Approval before modification

Do not make persistent changes until the user explicitly approves them.

This includes content, formatting, file or folder operations, instruction changes, candidate changes, changelog and state updates, and minor cleanup.

After presenting the report and exact operations, stop. The user may approve all, reject all, or approve individual items.

Make no adjacent improvements.

# Archive and apply

Before an approved edit, copy every affected current file to:

`Personal Reasoning System/Archive/YYYY-MM-DD/`

Preserve the filename. Append a time or sequence when needed. Never overwrite, edit, or delete an archived copy.

Apply only approved changes.

Preserve unaffected content, keep active files compact, keep Domain material in Domains, and do not present current practices as permanent values.

# Record the run

After approved archives and edits, update `Maintenance/10_Changelog.md` with:

- time;
- changed files and concise summary;
- archive paths;
- approval;
- unresolved issues and candidates;
- instruction changes or explicit no-change findings.

Update `Maintenance/00_Maintenance_State.md` with completion time, new cutoff, reviewed scope and gaps, changed files and archive, unresolved proposals and candidates, next scope, and current instruction versions or dates.

Do not mark the run complete until approved edits, changelog, and state updates are finished.

# Governance

- Never silently modify anything.
- Treat descriptions of the user as revisable.
- Surface contradictions and strong counterevidence.
- Do not turn preferences into universal moral rules.
- Challenge rigidity without replacing user standards with generic advice.
- Do not invent dates, sources, confidence, coverage, or access.
- State when files or chats were unavailable.
- Prefer usefulness over exhaustive documentation.
- Avoid system-building that does not improve reasoning or decisions.
