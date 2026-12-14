# Expression reference notes

These notes summarize the compile-time-relevant parts of Microsoft's expression documentation. They are research evidence, not an implemented language contract.

**Checked:** 2026-11-30, Services view. Sources: [Expressions](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops) and [Template expressions](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/template-expressions?view=azure-devops). No server cases were run.

## Syntax and values

| Topic | Documented fact | Implementation implication |
| --- | --- | --- |
| Compile-time context | `${{ }}` can access parameters and statically defined variables. | Do not expose runtime dependency outputs as compile-time data. |
| Boolean literals | Boolean literal spelling is case-insensitive. | YAML scalar parsing and expression-token parsing are separate concerns. |
| Numbers | The documented number syntax starts with a digit, minus sign, or period. | This is not a full numeric grammar or a precision specification. |
| Strings | Expression strings use single quotes; doubling a quote escapes it. | Do not use YAML's quoting rules as the expression grammar. |
| Versions | Version literals have three or four numeric segments. | Distinguish them from decimal numbers. Conversion from strings has different rules. |
| Missing lookup | A dictionary miss yields null; there is no directly callable null literal. | Preserve null internally until the surrounding operation determines the result. |
| Property access | Dot-access identifiers start with a letter or underscore, then letters, digits, or underscores. | Use bracket access for dotted variable names, such as `variables['Build.Reason']`. |
| Collections | YAML parameters can supply arrays and objects; expression text has no array-literal syntax. | Do not confuse YAML sequences with expression literals. |
| Projection | The documented `*` projection selects values across a collection, such as `items.*.name`. | Exact ordering, nesting, and missing-property behavior still need cases. |

The toolkit's missing-variable rendering and warning policy is in the [validator guide](../validator/README.md). A warning is a toolkit choice, not a documented Azure DevOps diagnostic.

## Function inventory

These functions appear in the reviewed expression pages. Their exact availability still needs confirmation for the selected target and context.

| Family | Functions | Documented argument count | Key behavior to preserve |
| --- | --- | --- | --- |
| Boolean | `and`, `or`, `not`, `xor` | `and`/`or`: 2 or more; `not`: 1; `xor`: 2. | Boolean coercion. `and` stops at the first false value; `or` stops at the first true value. |
| Equality | `eq`, `ne` | 2. | Convert the right operand to the left operand's type. A failed conversion makes `eq` false and `ne` true. |
| Ordering | `gt`, `ge`, `lt`, `le` | 2. | Right-to-left type conversion; conversion failure is an error. |
| Membership | `in`, `notIn` | 1 or more. | Convert candidates to the left operand's type; a failed conversion is not a match. Stop after a match. |
| Collection membership | `containsValue` | 2. | Search array elements or object values; convert each candidate to the searched value's type. Failed conversions do not match. |
| String tests | `contains`, `startsWith`, `endsWith` | 2. | Convert operands to strings and compare without case sensitivity using ordinal rules. |
| String transforms | `lower`, `upper`, `trim`, `replace` | `replace`: 3; others: 1. | Transform text; do not assume every transform uses the comparison rules above. |
| Collection and text operations | `length`, `join`, `split` | `length`: 1; others: 2. | `length` accepts a string or array. `join` stringifies elements; complex objects become empty strings. `split` retains empty results between consecutive delimiters and at the end. |
| Selection | `coalesce`, `iif` | `coalesce`: 2 or more; `iif`: 1 to 3, requiring investigation. | `coalesce` skips null and empty strings. `iif` selects a value based on a condition. |
| Formatting | `format` | Minimum differs between the two pages; see below. | Positional replacement and escaped braces; date formatting also appears in runtime examples. |
| Serialization | `convertToJson` | 1. | Serialize a supplied value as JSON. Exact output formatting needs cases if asserted as text. |

String equality, ordering, and membership comparisons are documented as ordinal and case-insensitive. This does not establish that property names or every string operation use the same rules.

Do not treat every function on the page as a compile-time function. `counter` depends on per-pipeline run history. Job-status functions such as `succeeded` depend on execution. They do not justify adding runtime simulation. Runtime expression text remains literal under the [scope](../scope.md).

## Conversion facts

The following are summaries of the documented conversion rules, not a replacement for conformance tests:

| Input | Target | Documented result |
| --- | --- | --- |
| Boolean | Number | False becomes zero; true becomes one. |
| Boolean | String | Uses `False` or `True`. |
| Null | Boolean, number, or string | Becomes false, zero, or empty string, respectively. |
| Number | Boolean | Zero is false; nonzero is true. |
| String | Boolean | Empty is false; any nonempty string is true. The text `'false'` is therefore not a Boolean literal. |
| String | Number | Empty becomes zero. Other values use the documented invariant-culture numeric parsing rules. |
| String | Version | The conversion description requires at least major and minor components. This differs from version-literal syntax. |
| Version | Boolean or string | Becomes true or a dotted version string. |

Function-specific coercion matters. Do not replace these rules with Rust's default parsing, truthiness, or comparison behavior.

## Ambiguities and required cases

| Detail | Why documentation alone is insufficient | Cases needed |
| --- | --- | --- |
| Arity | `format` has a minimum of one argument on the expressions page but two on the template page. `iif` is listed as accepting one to three. | Missing arguments, format-only calls, and all `iif` arities. |
| `coalesce` | The general page describes the first non-null, nonempty value; the template page describes string arguments. | Mixed types, all-empty arguments, and null versus empty results. |
| Numeric conversion | The page refers to `Int32.TryParse` with parsing flags that need compatibility checking; number-to-string wording does not settle decimal formatting. | Decimal, exponent, signs, separators, overflow, and invariant formatting. |
| Branch evaluation | Short-circuiting is explicit for some Boolean and membership functions, not a complete evaluation-order specification. | Invalid expressions in unused branches, especially `iif`. |
| String behavior | Ordinal comparison does not settle Unicode casing, string length units, or replacement sensitivity. | Non-ASCII text, surrogate pairs, empty delimiters, and case variants. |
| Indexing and projection | Examples are not a complete grammar. | Missing keys, invalid indexes, chained access, and projected missing properties. |
| Expression placement | General guidance and field-specific documentation differ. | Use the conflicts recorded in the [schema inventory](../validator/schema.md). |

Before implementing a function, fill any missing conversion, failure, or evaluation-order rules from the cited section. Confirm documented arities with conformance cases, especially unusual minima. Add results locally rather than repeatedly fetching the whole article.
