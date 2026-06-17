# Model Card Template for European Open-Weight Releases

> Template for [Limes Labs](https://limeslabs.eu). Adapt for each model release.

This model card documents what is known, what is claimed, what has been evaluated, and what remains uncertain. It is not legal advice and does not by itself establish AI Act, GDPR, procurement, security, or sectoral compliance.

## 1. Model Overview

| Field | Value |
| --- | --- |
| Model name | |
| Version / checkpoint | |
| Release date | |
| Releasing organization | |
| Contact / maintainer | |
| Model type | e.g. base causal LM, instruction-tuned LM, embedding model |
| Parameters | |
| Context length | |
| Tokenizer | |
| Modalities | e.g. text only |
| Weights available | yes / partial / gated / no |
| License | |
| License notes | |
| Source repository | |
| Model weights URL | |
| Model card date | |

## 2. Intended Use

### Primary intended uses

-

### Target users

- Researchers:
- Developers:
- Public institutions:
- Enterprises:
- Civil-society or educational users:

### Out-of-scope uses

-

### Use requiring additional review

List uses that may require domain expert review, legal review, safety review, security review, human oversight, or additional evaluation before deployment.

-

## 3. Release Strategy

| Artifact | Status | Location | Notes |
| --- | --- | --- | --- |
| Base weights | planned / released / gated / unavailable | | |
| Instruction-tuned weights | planned / released / gated / unavailable | | |
| Tokenizer | planned / released / unavailable | | |
| Training code | planned / released / unavailable | | |
| Evaluation code | planned / released / unavailable | | |
| Dataset documentation | planned / released / unavailable | | |

Describe any staged release, gating, acceptable-use terms, responsible disclosure period, or deprecation plan.

## 4. Languages and Localization

| Language | ISO | Training data presence | Evaluated (EuroBench) | Notes |
| --- | --- | --- | --- | --- |
| Italian | it | unknown / yes / no | not_run / planned / completed | |
| French | fr | unknown / yes / no | not_run / planned / completed | |
| German | de | unknown / yes / no | not_run / planned / completed | |
| Spanish | es | unknown / yes / no | not_run / planned / completed | |
| Polish | pl | unknown / yes / no | not_run / planned / completed | |
| Other | | | | |

Describe known strengths, gaps, dialect limitations, minority-language considerations, and whether safety behavior has been evaluated outside English.

## 5. Training Data and Provenance

### Pretraining data

- Data sources:
- Collection dates:
- Data licensing / permissions:
- Data filtering:
- Deduplication:
- Known exclusions:
- Known geographic or language skews:
- Documentation links:

### Fine-tuning and alignment data

- Instruction data:
- Preference data:
- Synthetic data:
- Human annotation process:
- Annotator guidance:
- Data quality checks:

### Personal data and sensitive data handling

- Known personal data sources:
- PII detection or filtering:
- Data subject request process, if any:
- Retention or deletion policy for release artifacts:
- Residual uncertainty:

## 6. Evaluation Summary

Separate publisher-run evaluations, third-party evaluations, and Limes evaluations.

| Evaluation | Runner | Date | Version | Link | Notes |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

### EuroBench results

Link reproducible EuroBench runs here. If no run exists, write `not run`.

- EuroBench status: not_run / planned / in_progress / completed / blocked
- Results link:
- Harness version:
- Dataset versions:
- Hardware / inference configuration:
- Known comparability limits:

### Limes Constitution review

Document any rubric-based review against the [Limes Constitution](https://github.com/Limes-Labs/limes-constitution). If no review exists, write `not reviewed`.

- Review status:
- Rubric version:
- Review link:
- Notes:

### Known failure modes

-

## 7. Safety, Refusals, and Misuse Considerations

### Safety policy

- Refusal policy:
- Supported safety categories:
- Unsupported or unevaluated safety categories:
- Human oversight assumptions:

### Red-team and adversarial testing

- Tests performed:
- Main findings:
- Unresolved issues:
- Links:

### Misuse considerations

Describe credible misuse risks, especially for cyber, biological, chemical, weapons, surveillance, fraud, privacy invasion, discrimination, or public-sector decision support.

-

### Bias and representational harms

- Known biases:
- Languages or communities under-tested:
- Mitigations:
- Residual risk:

## 8. AI Act, GDPR, and Institutional Considerations

This section records release-team analysis and evidence. It is not a legal compliance determination.

### AI Act considerations

- Intended provider / deployer roles:
- Known or expected use contexts:
- Potential high-risk use interactions:
- Transparency information supplied to downstream deployers:
- Human oversight assumptions:
- Logging / traceability support:
- Post-market monitoring or issue reporting path:
- Residual uncertainty:

### GDPR and privacy considerations

- Personal data in training data:
- Lawful-basis assumptions, if documented:
- PII filtering or minimization:
- Memorization testing:
- Data subject request route, if applicable:
- Deployment privacy notes:
- Residual uncertainty:

### Procurement, security, and institutional deployment

- Security review status:
- Dependency and supply-chain notes:
- Hosting recommendations:
- On-prem / EU-region compatibility:
- Accessibility or public-service considerations:
- Required local policy review before use:

## 9. Compute and Environmental Notes

| Item | Value | Notes |
| --- | --- | --- |
| Training hardware | | |
| Training duration | | |
| Estimated energy use | | |
| Estimated emissions | | |
| Inference hardware tested | | |
| Quantization tested | | |

If exact figures are unavailable, say so and describe what would be needed to estimate them.

## 10. Deployment Guidance

- Minimum tested hardware:
- Recommended inference stack:
- Quantization notes:
- Latency / throughput notes:
- Memory requirements:
- Offline or air-gapped deployment:
- Monitoring:
- Rollback / deprecation:

## 11. Known Limitations

Be explicit about what the model cannot do reliably.

-

## 12. Citation, Attribution, and Contact

- Core contributors:
- Funding:
- Acknowledgements:
- Citation:
- Contact for issues:
- Security or safety disclosure contact:

## 13. Changelog

| Date | Change |
| --- | --- |
| | Initial model card draft |

*This template is published by Limes Labs for open European AI work. Suggestions welcome via issue.*
