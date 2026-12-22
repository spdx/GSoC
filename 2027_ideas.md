# 2027 project ideas

## SPDX 3 validation rules and SARIF diagnostics

### Motivation

An SPDX 3 JSON-LD document can produce several validation errors from a single
bad reference or property. A CI log can show which checks failed, but tracing
those failures back to the affected object and the relevant spec rule can take
time. The [Sbom1 example][sbom1] is a concrete starting point. It used a string
for `software_sbomType`, which the schema expects to be an array.

### Project idea

Improve the rules behind [SPDX 3 validation][validation] and make failures
easier to act on. The first demo would define one constraint in the model or a
companion rules file and use `spec-parser` to generate a validation artifact
such as a SHACL shape. Valid and invalid examples would check that
`spdx3-validate` applies the rule as intended.

For JSON Schema and SHACL findings, `spdx3-validate` would report the rule ID,
the affected SPDX object or field, and a plain-language message. It would also
export the same findings as SARIF so CI and other tools can consume them.
The CLI and the existing SPDX online validator could display the same
diagnostics.

The validation and reporting pipeline would run in CI without a model. A
small local model could be evaluated later as an optional way to explain
findings, using the reported rule and relevant specification text.

### Expected outcomes

- An end-to-end example showing how a validation rule reaches the generated
  artifacts and is applied by `spdx3-validate`.
- Clear CLI diagnostics and SARIF reports with stable rule IDs and source
  locations when available.
- A CI pilot that consumes the SARIF output and shows developers where to start
  when validation fails.
- A demonstration of the same diagnostics in the SPDX online validator.

### Discussion

Feedback on the scope and where the tool could live is welcome in the
[project discussion][discussion].

[discussion]: https://github.com/spdx/GSoC/issues/19
[sbom1]: https://github.com/spdx/spdx-3-model/issues/1519
[validation]: https://github.com/spdx/spdx-3-model/blob/develop/serialization/jsonld/validation.md
