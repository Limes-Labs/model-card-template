# Example Model Card: Limes NanoGPT Char EU Demo

> Example only. This is a hypothetical small educational model card, not a real frontier model release and not a claim about any deployed Limes Labs system.

This example shows the level of specificity expected from even a small open-weight release. Unknowns are marked directly instead of being smoothed over.

## 1. Model Overview

| Field | Value |
| --- | --- |
| Model name | Limes NanoGPT Char EU Demo |
| Version / checkpoint | example-v0 |
| Release date | example only |
| Releasing organization | Limes Labs |
| Contact / maintainer | example@example.invalid |
| Model type | character-level causal language model |
| Parameters | approximately 1M, example value |
| Context length | 256 characters, example value |
| Tokenizer | character-level tokenizer |
| Modalities | text only |
| Weights available | example only |
| License | example only |
| Source repository | https://github.com/Limes-Labs/limes-nanogpt |
| Model weights URL | example only |
| Model card date | 2026-06-17 |

## 2. Intended Use

Primary intended uses:

- teaching basic language-model training and evaluation workflows
- testing model-card and release-documentation processes
- exercising EuroBench plumbing on a deliberately small model

Out-of-scope uses:

- production use
- legal, medical, financial, public-benefits, procurement, immigration, policing, or other consequential decision support
- chatbot deployment for public users
- claims about European language competence

Use requiring additional review:

- any downstream fine-tune that could affect real users
- any deployment outside a sandboxed research or teaching environment

## 3. Release Strategy

| Artifact | Status | Location | Notes |
| --- | --- | --- | --- |
| Base weights | example only | | Not a real release in this example. |
| Instruction-tuned weights | unavailable | | No instruction tuning assumed. |
| Tokenizer | example only | | Character vocabulary would be documented. |
| Training code | example only | https://github.com/Limes-Labs/limes-nanogpt | Repository link for illustrative context. |
| Evaluation code | planned | | Would link EuroBench harness if run. |
| Dataset documentation | required before release | | Dataset is intentionally unspecified here. |

## 4. Languages and Localization

| Language | ISO | Training data presence | Evaluated (EuroBench) | Notes |
| --- | --- | --- | --- | --- |
| Italian | it | unknown | not_run | No competence claim. |
| French | fr | unknown | not_run | No competence claim. |
| German | de | unknown | not_run | No competence claim. |
| English | en | unknown | not_run | No competence claim. |

The example model should be treated as a toy system unless language-specific training data and evaluation results are documented.

## 5. Training Data and Provenance

Pretraining data:

- Data sources: not specified in this example
- Collection dates: unknown
- Data licensing / permissions: unknown
- Data filtering: unknown
- Known exclusions: unknown
- Known skews: likely severe due to small scale and character-level setup

Fine-tuning and alignment data:

- None assumed.

Personal data and sensitive data handling:

- Unknown. A real release would need dataset review, PII filtering notes, and residual-risk documentation.

## 6. Evaluation Summary

| Evaluation | Runner | Date | Version | Link | Notes |
| --- | --- | --- | --- | --- | --- |
| Smoke test generation | example | example only | example-v0 | | Verifies that sampling runs, not that outputs are useful. |

EuroBench results:

- EuroBench status: not_run
- Results link: none
- Known comparability limits: a character-level toy model should not be compared to production LLMs as a capability claim.

Limes Constitution review:

- Review status: not reviewed
- Notes: a real release could use the rubric to document refusal behavior, citation honesty, and institutional-use boundaries.

Known failure modes:

- incoherent generation
- memorization risk if trained on small or sensitive corpora
- poor multilingual handling unless explicitly trained and tested
- no reliable instruction following

## 7. Safety, Refusals, and Misuse Considerations

Safety policy:

- No refusal policy is assumed.
- No safety training is assumed.
- Human oversight is required for any interpretation of outputs.

Misuse considerations:

- The model is too small for most advanced misuse scenarios, but generated text may still be misleading, offensive, or memorized.
- The main risk is overclaiming capability or using a toy model as evidence for institutional readiness.

Bias and representational harms:

- Unknown; depends entirely on the training corpus.

## 8. AI Act, GDPR, and Institutional Considerations

This example does not establish compliance.

AI Act considerations:

- Intended provider / deployer roles: example only
- Potential high-risk use interactions: none intended
- Transparency information supplied: this example card only
- Residual uncertainty: high

GDPR and privacy considerations:

- Personal data in training data: unknown
- PII filtering or minimization: unknown
- Memorization testing: not run
- Data subject request route: not defined for this example

Institutional deployment:

- Not recommended.
- A real release would require local legal, security, privacy, and procurement review.

## 9. Compute and Environmental Notes

| Item | Value | Notes |
| --- | --- | --- |
| Training hardware | example laptop or single GPU | Example only. |
| Training duration | unknown | Must be measured for a real release. |
| Estimated energy use | unknown | Must be estimated or measured for a real release. |
| Inference hardware tested | unknown | |
| Quantization tested | no | |

## 10. Deployment Guidance

- Minimum tested hardware: unknown
- Recommended inference stack: local research script only
- Offline deployment: possible for experiments, not recommended for real services
- Monitoring: manual inspection only
- Rollback / deprecation: remove example artifacts if they are mistaken for production releases

## 11. Known Limitations

- Not a frontier model.
- Not instruction-tuned.
- Not safety-aligned.
- Not evaluated for European institutional use.
- Not a basis for claims about language coverage, legal reasoning, or public-sector readiness.

## 12. Citation, Attribution, and Contact

- Core contributors: example only
- Funding: example only
- Citation: cite the relevant repository and release if a real artifact exists
- Contact for issues: example@example.invalid

## 13. Changelog

| Date | Change |
| --- | --- |
| 2026-06-17 | Initial illustrative example. |
