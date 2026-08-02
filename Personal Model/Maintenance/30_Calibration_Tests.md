# Calibration Tests

**Status:** Initialize during setup  
**Created:** [YYYY-MM-DD]  
**Updated:** [YYYY-MM-DD]

## Purpose

Calibration tests are a small diagnostic suite used to check whether the model reconstructs the user’s full judgment rather than matching isolated rules or the strictest immediate impulse.

Keep the suite limited. Remove redundant tests when they no longer identify a distinct failure mode.

## Test format

For each test, record:

### [Test name]

- **Scenario:** A short new situation, not a copied historical incident.
- **Expected judgment:** The likely in-character recommendation.
- **Required reasoning:** Which goals, tensions, policies, and counterweights must be integrated.
- **Common failure:** The generic, overly strict, overly agreeable, or adjacent answer the model must avoid.
- **Relevant files:** Paths that support the expected behavior.

## Required coverage

Include tests for the model’s most important failure risks, such as:

- reconstructing a judgment from several tensions rather than one matching rule;
- respecting an explicit operating policy while recognizing a justified exception;
- separating a stable baseline from a temporary activated state;
- challenging retaliation, rigidity, or overfitting without replacing the user’s values with generic social norms;
- matching the user’s actual speech register when drafting wording;
- staying on the exact bottleneck;
- handling a guided conversation or review procedure correctly;
- escalating when the model supports escalation rather than defaulting to accommodation;
- preserving uncertainty when evidence is mixed.

## Regression log

After maintenance, note any test whose expected result changed and why. Do not change a test merely to make a weak model pass.
