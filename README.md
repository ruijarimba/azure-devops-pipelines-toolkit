# Azure DevOps Pipelines Toolkit

Check what a change to an Azure Pipelines YAML template would produce without queuing a run. The toolkit is designed for pipeline authors who want to expand templates, diagnose compilation errors, and test the resulting stages, jobs, and steps offline.

**Status: design only.** There is no CLI or library to install yet. The component guides describe planned behavior, not released features.

## What would you like to check?

| Your question | Component guide |
| --- | --- |
| Which jobs does my template generate for these parameters? | [Compiler: expand a pipeline or template](./docs/compiler/README.md) |
| Did I leave out a required parameter or reference a missing template? | [Validator: understand errors and warnings](./docs/validator/README.md) |
| After I change a shared template, does `Deploy` still depend on `Build`? | [Unit testing framework: assert on the expanded structure](./docs/unit-testing/README.md) |
| How would I run these checks locally from a terminal? | [Command-line interface: planned workflows](./docs/cli/README.md) |

You can design a test around a whole pipeline or a variables, stages, jobs, or steps template. For example, a test could supply `publish: false` and check that the publish step is **absent**. That is different from checking whether an existing step's `condition:` would skip it at runtime.

## What offline validation means

The planned inputs are YAML files, parameter values, and any compile-time variable values your scenario needs. For a template in another repository, the compiler needs a local copy. If you cannot read that repository, a test stub could check the call without testing the real template. See [external template options and their limits](./docs/external-templates.md).

A successful compile would **not** mean Azure DevOps will accept or run the pipeline. The toolkit will not run scripts, resolve runtime variables, look up tasks, or authorize service connections. See the [full scope](./docs/scope.md).

[Documentation index](./docs/README.md) · [Contributing](./CONTRIBUTING.md) · [MIT license](./LICENSE)

This is an unofficial community project, not affiliated with or endorsed by Microsoft.
