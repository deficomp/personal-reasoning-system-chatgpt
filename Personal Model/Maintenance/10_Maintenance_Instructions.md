# Maintenance Instructions

**Status:** Canonical maintenance procedure  
**Created:** [YYYY-MM-DD]  
**Updated:** [YYYY-MM-DD]

## Trigger

Run this procedure only when the user explicitly says **run maintenance** or clearly requests a persistent model revision.

## 1. Load the maintenance context

Read:

- `Core/10_User_Model.md`
- `Core/20_General_Instructions.md`
- every active file in `Domains`
- `Maintenance/20_State_and_Candidates.md`
- `Maintenance/30_Calibration_Tests.md`
- `README.md`

Consult archived versions, prior systems, marked conversations, or broader chat history only when needed to evaluate uncertainty, regression, contradiction, or provenance.

## 2. Gather evidence

Prioritize:

1. direct user corrections;
2. explicitly approved decisions and wording;
3. repeated cross-domain evidence;
4. repeated domain-specific evidence;
5. failures on calibration tests;
6. explicitly marked conversations;
7. tentative inferences supported by more than one incident.

Do not promote assistant suggestions, hypothetical examples, temporary moods, one-off reactions, or external opinions into user facts without evidence.

## 3. Classify each proposed item

Use one of these classes:

- explicit current commitment;
- current operating policy;
- stable fact or preference;
- repeated inferred tendency;
- historical view;
- temporary state;
- open hypothesis;
- assistant challenge or external viewpoint;
- rejected or superseded material.

Preserve uncertainty and counterevidence.

## 4. Protect model quality

The model must remain generative, compact, and revisable.

Before adding anything, ask:

- Does this improve prediction in future situations?
- Is it already implied by a stronger existing statement?
- Does it belong in Core, a Domain, Candidates, or nowhere?
- Can an old rule be compressed, generalized, moved, or deleted instead?
- Is a recent incident being overfit into a permanent rule?
- Is one master explanation being used for everything?

Prefer correction, compression, movement, or deletion over accumulation.

## 5. Propose exact changes

Before any persistent edit, provide:

- exact operation: create, replace, edit, move, archive, or delete;
- affected path;
- exact new wording or complete replacement structure;
- reason and supporting evidence;
- material counterevidence or uncertainty;
- any calibration test affected;
- archive path for every modified active file.

Do not apply changes until the user explicitly approves them.

## 6. Apply approved changes

After approval:

1. archive the current version of each modified active file under a dated `Archive/YYYY-MM-DD/` path;
2. apply only the approved edits;
3. preserve unaffected wording;
4. update dates and status fields;
5. update `Maintenance/20_State_and_Candidates.md` with the run record, evidence cutoff, promoted or rejected candidates, and archive paths;
6. update `Maintenance/30_Calibration_Tests.md` when the change should alter expected behavior;
7. verify that all cross-references and startup-loading instructions remain correct.

## 7. Final verification

Check that:

- the complete active model can be loaded from the documented paths;
- the startup confirmation is used only after successful loading;
- active Domain files are clearly marked;
- no private content was copied into a public template;
- no persistent change was made without approval;
- the model became more predictive rather than merely longer.
