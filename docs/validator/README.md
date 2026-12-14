# Validator

**Design draft.** Validation answers one question: can the [compiler](../compiler/README.md) expand this pipeline or template with the files and inputs you supplied? You do not need to write assertions to ask that question.

## How to interpret a result

| Example | Planned result | What to do |
| --- | --- | --- |
| A template requires `region` and declares no default. The caller omits it. | Compilation error | Pass `region` under `parameters:`. |
| A parameter cannot be bound to its declared type or falls outside its allowed `values:`. | Compilation error | Check the template's parameter declaration. |
| The compiler needs `deploy.yml@shared` but cannot find it. | Compilation error | Check the path and local repository mapping. An explicit [test stub](../external-templates.md) checks the caller only. |
| `${{ variables.region }}` reads an undefined variable. | Warning; the missing value renders as empty text | Supply the value if the scenario needs it. An explicitly empty value does not trigger this warning. |
| A step refers to `$(region)` or a runtime expression. | No missing-variable warning | Leave the reference as written. Runtime substitution is outside the compiler's scope. |

Errors prevent a successful compile. Warnings let compilation finish. The proposed diagnostic format includes severity, message, file, line, and column. Treating warnings as errors in CI is also a proposal.

The testing draft proposes [stable diagnostic codes](../unit-testing/assertions.md#compilation-and-diagnostic-checks) for checking intended failures without matching message text. These names and the broader diagnostic taxonomy are not finalized.

## What a pass does not prove

Passing validation does not check task availability, permissions, or runtime conditions. It also does not tell you whether the result is the one you intended: a template can compile successfully and still omit a required deployment job. Use the [unit testing framework](../unit-testing/README.md) to express that expectation.

The extent of additional structural checks, such as detecting dependency cycles, is still [an open design question](../decisions.md). A local pass is not a guarantee of server acceptance.

See the [pipeline schema inventory](./schema.md) for official sources, required coverage, and gaps between editor schemas and compilation behavior.
