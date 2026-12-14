# Assertion specification

An assertion checks one property of a compiled result. This document proposes the complete initial assertion surface and explains how failures behave.

**Status:** Proposed and illustrative. These are toolkit contracts, not statements about Azure DevOps's own test features. Read the [test-file specification](./test-file.md) for inputs and result shapes.

## Assertion catalog

| Check | User-facing form | Passes when |
| --- | --- | --- |
| Compilation succeeds | Omit `expectCompilation`, or set its outcome to `success`. | The compiler reports no errors. |
| Compilation fails as intended | `expectCompilation` with outcome `failure` and error codes. | Compilation fails with exactly those error-code occurrences. |
| Warnings match | Set `expectCompilation.warnings`. | Exactly those warning-code occurrences are reported. |
| A node exists | Describe it under `expect`. | One unambiguous node matches it. |
| A node is absent | `eq(length(select(collection, key, value)), 0)` | No item has that direct property value. |
| Collection count | `eq(length(collection), expectedCount)` | The direct collection has that many items. |
| Matching-item count | Apply `length` to `select(...)`. | Exactly that many items match, including repeated tasks. |
| A property exists | `hasKey(mapping, key)` | The direct key is present, even if its value is empty or null. |
| A property is absent | `not(hasKey(mapping, key))` | The direct key is absent. |
| A value equals an expectation | Write the value under `expect`. | Values match under the typed matching rules below. |
| An expanded variable has the expected value | Use `expect.variables`, preserving the target's mapping or sequence form. | The expanded declaration matches the expected data, without reading runtime values. |
| Text contains a string | `contains(actualText, expectedText)` | The Azure-style string containment check is true. |
| A direct dependency exists | `containsValue(node.dependsOn, 'Build')` | The normalized direct dependency list contains the name. |
| Direct dependencies match exactly | Write `dependsOn` under `expect`. | The entire dependency sequence matches in order. |

These are different ways to express a small set of checks, not separate compiler passes. There is no task-availability, task-input-schema, runtime-condition, or authorization assertion.

## Pipeline-shaped expectations

```yaml
expect:
  jobs:
  - job: Package
    dependsOn: [Build]
    steps:
    - name: Publish
      inputs:
        artifact: package
```

This partial pattern requires a job named `Package`, its exact dependency list, and a named step whose `inputs.artifact` is `package`. Extra jobs, steps, and mapping properties are allowed.

### Value rules

| Expected value | Proposed matching rule |
| --- | --- |
| Mapping | Every expected key must exist and its value must match. Additional actual keys are allowed. |
| String, Boolean, number, or null | Compare by value and type. Strings are case-sensitive; no variable substitution or expression coercion occurs. |
| Structural sequence under `stages`, `jobs`, or `steps` | Match the listed items using the selection rules below. Extra actual items and different actual order are allowed. |
| Empty structural sequence | Require an empty actual collection. Thus `expect.steps: []` means no steps, not an empty subset. |
| Any other sequence | Require equal length, equal order, and recursively exact values, including mapping entries within that sequence. |

A structural sequence means a stage/job/step container in the compiled model, not an arbitrary parameter or task input coincidentally named `steps`. `dependsOn` is an ordinary sequence for matching purposes.

Every expected key is required. Missing does not equal `null`, `''`, `[]`, or `{}`. An expected empty mapping checks that a mapping exists, not that it has no entries.

Numeric YAML spellings with the same numeric value are equivalent; a numeric value is never equal to a quoted string or Boolean. Detailed numeric precision remains part of the parser/expression review.

There is no whole-object exact mode in this initial draft. Combine a structural expectation with a count when extra nodes must be forbidden.

### Selecting list items

| Expected item | How to select from its direct parent collection |
| --- | --- |
| Stage with `stage` | Match that exact stage identifier. |
| Regular job with `job` | Match that exact job identifier. |
| Deployment job with `deployment` | Match that exact deployment identifier and kind. It is not a regular job with the same text name. |
| Step with `name` | Match that exact step name. No fallback to `displayName`, task, or position. |
| Item without one of those identity keys | Find candidates matching all supplied properties under the value rules. |

Identity and property matching here are case-sensitive. Every expected item must select exactly one actual item, and different expected items cannot reuse the same actual item.

Zero candidates fails the check. Multiple candidates also fail it as ambiguous; the runner never chooses the first one. Once an identity selects an item, its remaining expected properties must match.

An empty mapping is not a valid structural list-item pattern. An item containing both `job` and `deployment` is invalid. Uniqueness is scoped to the direct parent; a job with the same name in another stage is unrelated.

For example, `- task: ExamplePublish@1` is convenient if only one step matches. If it matches two, give the steps names or use an explicit count assertion.

To check order, use explicit positional expressions such as `eq(result.steps[0].name, 'Compile')`. A partial pattern's source order does not assert execution order.

## Expression assertions

```yaml
assert:
- eq(length(result.steps), 2)
- eq(length(select(result.steps, 'name', 'Publish')), 0)
- hasKey(find(result.steps, 'name', 'Compile'), 'env')
```

Each item is an expression string without `${{ }}` wrappers. YAML quotation marks are optional when YAML permits plain text. A YAML Boolean such as `- true` is not an expression string.

Expressions have one data root: `result`. They can use literals, property/index access, nested calls, and the functions listed here. They cannot read files, environment variables, run status, clocks, or network state. The test's `parameters` and `variables` are compiler inputs, not additional assertion contexts.

| Functions | Contract |
| --- | --- |
| `eq`, `ne`, `gt`, `ge`, `lt`, `le` | Azure-style scalar comparisons and coercion. |
| `and`, `or`, `not` | Azure-style Boolean operations, including documented short-circuiting. |
| `length` | Length of a string or direct sequence. |
| `contains`, `startsWith`, `endsWith` | Azure-style text comparisons. |
| `containsValue` | Azure-style sequence-element or mapping-value membership. |
| `select`, `find`, `hasKey` | The three toolkit-only helpers specified below. |

This is the initial assertion-function list, not the full pipeline expression language. Unknown functions are assertion errors. The compiler's broader expression support is a separate contract.

The relevant borrowed rules are summarized in the [expression reference](../reference/expressions.md). In particular, `eq`, `contains`, and `containsValue` use case-insensitive string comparison and may coerce values. **Use `expect` for strict typed, case-sensitive equality.** Do not assume the two mechanisms have identical comparison behavior.

The final expression result must be Boolean. False is an assertion failure. A non-Boolean value, invalid function call, missing required lookup, or invalid index is an assertion error, not a successful check.

### Toolkit-only helpers

These helpers are additions for testing. They are not Azure Pipelines functions.

| Helper | Proposed contract |
| --- | --- |
| `select(collection, key, value)` | Return every mapping in a sequence whose direct `key` equals `value` using strict typed, case-sensitive equality. Preserve order. Zero matches returns `[]`. |
| `find(collection, key, value)` | Apply the same selection, but require exactly one match. Zero or multiple matches is an assertion error. |
| `hasKey(mapping, key)` | Return whether the direct key is present. Empty and null values still count as present. |

`key` must be a nonempty string, not a path expression. `select` and `find` require a sequence of mappings; a missing key on an item means that item does not match, including when the searched value is null. Matching mapping or sequence values uses recursive exact equality, not partial patterns.

`hasKey` requires a mapping. Passing null, a sequence, or a scalar is an assertion error. Helper key lookup is case-sensitive and treats periods literally. For nested properties, select the containing mapping first.

To inspect an optional property, guard the lookup with `and`. For example:

```yaml
assert:
- and(hasKey(find(result.steps, 'name', 'Compile'), 'inputs'), hasKey(find(result.steps, 'name', 'Compile').inputs, 'configuration'))
```

Unprotected access to a missing property is an assertion error in this test context. This deliberately differs from the compiler's missing-variable behavior and prevents misspelled assertion paths from silently becoming empty values.

## Compilation and diagnostic checks

Diagnostic codes are toolkit identifiers, not Azure DevOps error codes. This draft proposes only the following initial names:

| Code | Severity | Meaning |
| --- | --- | --- |
| `missing-required-parameter` | Error | A declared required parameter has no supplied value or usable default. |
| `invalid-parameter-value` | Error | A supplied parameter fails its declared type or allowed-values constraint. |
| `template-not-found` | Error | The compiler cannot resolve an included template through the supplied resolver. |
| `undefined-variable` | Warning | An unsupplied compile-time variable is read and rendered empty. |

This is not a complete compiler diagnostic taxonomy. Other codes must be specified before tests rely on them. Empty string defaults are not automatically missing values.

Code-only checks establish diagnostic categories and counts, not which parameter or source node caused each occurrence. A source-specific diagnostic selector is not part of this initial draft.

Outcome and diagnostic-list matching follow the [test-file rules](./test-file.md#compilation-expectations). Error codes avoid brittle matching against human-readable message text. Additional diagnostic fields and warning-occurrence deduplication remain review work.

## Reporting failures

Reports must distinguish invalid test definitions, unexpected compilation outcomes, failed matches, ambiguous selections, and expression-evaluation errors. Report unevaluated checks explicitly.

Each failed check should identify its test-file location, result path, failure category, and relevant target source location when available. Types and counts can explain a mismatch without dumping pipeline data.

Illustrative failure:

```text
hello.tests.yml:12: assertion failed
  path: result.steps
  expected count: 2
  actual count: 1
```

String values, parameter values, variable values, and full pipeline fragments are not printed by default. Displayed input-derived labels and paths follow the [output-safety rules](../security.md). A richer safe-diff format is not specified here.

## Acceptance cases for matching

These are requirements for future tests, not claims that a runner exists.

| Given | Check | Required result |
| --- | --- | --- |
| One matching named step and one unrelated step | One-step partial expectation | Pass. |
| Two identical unnamed task steps | A one-item task pattern | Fail as ambiguous. |
| Two identical task steps | Matching-item count equals two | Pass. |
| One actual item | Two expected patterns that both select it | Fail; no item reuse. |
| A missing property | Expected null value | Fail. |
| A present property with null value | `hasKey` on that property | True. |
| An actual string `Release` | Expected scalar string `release` | Fail under `expect`; Azure-style `eq` returns true. |
| No matching named step | `find` used to inspect it | Assertion error. |
| No matching named step | Selected-item count equals zero | Pass. |
| One matching compilation error plus one unrelated error | Expect only the first code | Fail. |
| A malformed test definition | Expect compilation failure | Runner failure, never a passing negative test. |
