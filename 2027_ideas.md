# 2027 project ideas

## AI-assisted diagnostics for SPDX 3

### Motivation

An SPDX 3 JSON-LD document can produce several validation errors from a single
bad reference or property. A CI log can show which checks failed, but tracing
those failures back to the affected object and the relevant spec rule can take
time. The [Sbom1 example][sbom1] is a concrete starting point. It used a string
for `software_sbomType`, which the schema expects to be an array.

### Project idea

Build a tool that uses the existing [SPDX 3 validators][validation] to explain
JSON Schema and SHACL failures. It would point to the affected field or object,
group errors with a shared cause, and link to the relevant rule for the SPDX
version being checked. The first version would target SPDX 3.0.1.

A deterministic rule could suggest wrapping a valid scalar value in an array
when the schema requires one. For cases like several errors caused by a broken
reference, a language model could use the validator output and relevant spec
text to explain the likely cause. When the document lacks information needed
for a fix, the tool would ask for that information.

The tool would show suggested changes as a reviewable diff and rerun
validation on the candidate document. The CI integration would report the
result for the author to review.

### Expected outcomes

- A local CLI that reports the affected JSON field or SPDX object, the
  relevant spec rule, and a suggested fix when the input supports one.
- A pilot in one SPDX CI workflow that shows developers where to start when
  validation fails.
- A benchmark of known failures and fixes that compares rules-only and
  AI-assisted diagnostics by root-cause accuracy, repair success, and
  unrelated edits.

### Discussion

Feedback on the scope and where the tool could live is welcome in the
[project discussion][discussion].

[discussion]: https://github.com/spdx/GSoC/issues/19
[sbom1]: https://github.com/spdx/spdx-3-model/issues/1519
[validation]: https://github.com/spdx/spdx-3-model/blob/develop/serialization/jsonld/validation.md
