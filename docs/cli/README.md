# Command-line interface

The planned CLI gives pipeline authors one offline executable for working with local YAML files. **Design only:** there is no binary to install yet. The executable name, commands, flags, and exit codes are not settled.

| From the terminal, I want to… | Planned result |
| --- | --- |
| Inspect a template with a particular set of parameters | See the [compiler’s expanded YAML](../compiler/README.md) without running a job. |
| Check whether a pipeline compiles | See [validation errors and warnings](../validator/README.md) without writing assertions. |
| Check that a template change preserves the expected jobs | Run [unit tests](../unit-testing/README.md) and see which expectation failed. |

For templates from another repository, the CLI needs access to [locally supplied template files or an explicit test stub](../external-templates.md). It does not need an Azure DevOps login to compile local files.
