# Template and parameter reference notes

These notes record expansion details that a structural schema cannot supply. They complement the [compiler design](../compiler/README.md), rather than defining additional features.

**Checked:** 2026-11-30, Services view. Sources: [Templates](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/templates?view=azure-devops), [Template expressions](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/template-expressions?view=azure-devops), and [Template parameters](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/template-parameters?view=azure-devops). No server cases were run.

## Parameter binding

| Topic | Documented fact | Case still needed |
| --- | --- | --- |
| Declarations | Parameter declarations include a name and a data type; defaults use literal values. | Omitted fields, duplicate names, and undeclared arguments. |
| Type checking | Passing an incompatible value can fail compilation. | Exact accepted coercions for each parameter type. |
| Allowed values | Declarations can restrict values. | Comparison and coercion rules, including invalid defaults. |
| Structured values | Object and pipeline-element parameter types carry YAML structures, not only text. | Inserting a whole structured value versus embedding it in a string. |
| Template context | `templateContext` can carry extra data with job, deployment, and stage list parameters. | Nested context visibility and missing properties. |
| Empty defaults | The expression page distinguishes empty string defaults accepted by the editor from the Run Pipeline pane requiring input. | Keep UI-required input separate from compiler parameter binding. |

The supported type inventory is in the [compiler guide](../compiler/README.md). The editor schema's conflicting `stringList` allowance is recorded in the [schema inventory](../validator/schema.md).

## Expansion operations

| Operation | Documented behavior | Important distinction |
| --- | --- | --- |
| Includes and extends | Includes insert reusable content; extends defines the structure a pipeline builds on. | Neither operation executes the resulting pipeline. |
| Sequence insertion | Inserting an array into an array flattens the inserted array. | Ordinary object parameters must retain their data shape outside insertion contexts. |
| Mapping insertion | `${{ insert }}` adds entries from a mapping. | Key-collision behavior and insertion order need cases. |
| Conditional insertion | Template `if`, `elseif`, and `else` can select sequence or mapping content. | This is different from evaluating runtime `condition:` text. |
| Iteration | `each` can iterate sequences or mappings. Mapping examples expose `key` and `value`. | Ordering, nested loops, and invalid input types need cases. |
| Escaping | A string expression can produce text containing literal `${{`. | Expanded text must not be blindly reparsed until no expression delimiters remain. |
| Variable templates | A variable include defines variables and may accept parameters. | A variable include is not an arbitrary steps template. |
| External content | Template expansion uses template files; including a template does not by itself make its repository's scripts available to a running pipeline. | Local file resolution must not simulate checkout or copy script files into the output. |

Repository-relative paths, `@self`, aliases, and local sources are covered by the [compiler](../compiler/README.md) and [external template](../external-templates.md) guides. The documented expansion limits and the decision about enforcing them also remain in the compiler guide.

## Cases needed before implementation

- Resolve nested includes relative to the correct repository and including file.
- Distinguish an expression yielding a collection from text interpolation.
- Bind parameters before expanding the template body, including templates selected by expressions.
- Check whether unselected branches are loaded, bound, or validated before they are discarded.
- Check duplicate keys introduced by mapping insertion, loops, or conditionals.
- Determine source locations for inserted nodes without losing the template and caller origins.
- Confirm nested sequence flattening and empty insertion behavior.
- Confirm expression placement per field, including repository `ref`, rather than treating the general expression page as an unrestricted rule.

The exact parsing and expansion phase order is not established by these examples. Tests against Azure DevOps are still needed before treating a phase ordering as compatible.
