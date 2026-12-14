# External templates

> Status: draft. Reading external templates from local disk is Decided. The mechanisms below are Proposed.

A pipeline can use templates from other repositories. It declares each one under `resources.repositories` with an alias, then refers to files as `path/to/template.yml@alias`.

The compiler cannot expand such a template without its content, so the files must be reachable locally. This document covers where they come from.

## Principle

The compiler asks a **resolver** for "this path, in this repository". It does not know or care how the files got there. Several sources can sit behind the resolver.

## How a pipeline declares a repository

| Template location | Declaration | Who can usually read it |
| --- | --- | --- |
| Same project | `type: git`, `name: Repo` | Developers and the pipeline. |
| Another project, same organization | `type: git`, `name: Project/Repo` | The pipeline, once granted access. Developers only if they have rights on that project. |
| Another Azure DevOps organization | `name: Project/Repo` plus `endpoint:` naming a service connection | The service connection. Developers are often not members of that organization. |
| GitHub, GitHub Enterprise, Bitbucket | `type: github` (or similar), `name: Owner/Repo`, plus `endpoint:` | The service connection, unless the repository is public. |

Things that follow from this:

- **The YAML does not say which organization or host.** For endpoint-based resources that lives in the service connection, which the tool cannot see. The tool's own configuration has to supply the location.
- **Service connections stay out of scope.** They are protected server-side resources. The tool never uses one; it only needs to know where the files for that resource are.
- **Aliases are local to a pipeline.** Two pipelines may use different aliases for the same repository, so the tool should identify a repository by type and name, not by alias.
- **`ref` defaults to `refs/heads/main`** and may itself contain a template expression.

## Sources

| Source | How it works | Best for |
| --- | --- | --- |
| Directory mapping | Configuration maps a repository to a local folder. | Developers with local clones. CI runs where the pipeline already checks the template repository out. |
| Stub | A test replaces an external template with a stand-in. | Unit-testing a pipeline without the real template, or when the template is not readable. |
| Bundle | The template files are packed into one archive that can be copied or published. | Air-gapped environments, and developers without repository access. Only YAML files are needed, so bundles are small. |
| Fetch-and-lock cache | A separate command downloads each declared repository into a local cache and records the exact commit in a lockfile. | Reproducible day-to-day use where the developer has access. |

Proposed order of work: **directory mapping and stubs first**, because neither needs network code. Bundles and fetching come later. Whatever is added, the compiler itself never touches the network.

Proposed lookup priority: a stub wins over a directory mapping, which wins over a cache. That lets a test or a developer override one repository without touching the rest.

A directory mapping could look like this (illustrative only; the file name and keys are not decided):

```yaml
repositories:
- type: git
  name: SharedProject/pipeline-templates   # as written in resources.repositories
  path: ../pipeline-templates              # local folder holding the files
```

## When developers cannot read the template repository

Developers may lack permission to check out the template repository, especially when it is in another project or organization. A fetch command does not help, since it would use the same credentials that a manual clone does.

| Approach | Developer needs | Offline | Fidelity |
| --- | --- | --- | --- |
| Stubs at the template boundary | Nothing | Yes | Verifies the pipeline up to the template call, not what the template produces. |
| Signature-only stubs | Stubs published by the template owners | Yes | Also verifies the call: parameter names, types, defaults and allowed values. |
| Bundle published by the template owners | Access to wherever the bundle is published | Yes | Full. |
| Run the tests in CI | Nothing locally | No | Full. |

- **Unavailable template without a stub is an error.** This follows the missing-input rule in [validator/README.md](./validator/README.md).
- **Signature-only stubs** keep a template's parameter declarations and strip its body. Owners can generate them from the real templates, so no implementation is exposed and drift is lower than with hand-written stubs.
- **Bundles need the owners' agreement**, since they distribute content that repository permissions currently withhold.
- **CI is the dependable path for full fidelity.** A `checkout:` of the repository resource makes the agent fetch it using the service connection. The files land on disk, a directory mapping points at them, and the tool handles no credentials.

A sensible combination: signature stubs for fast local tests, the full compile in CI, and a bundle where the owners agree.

## Caveats

- **Wrong version on disk.** With a plain directory mapping the local folder may be at a different commit than the `ref` the pipeline declares, so tests can pass against the wrong template version. A lockfile addresses this.
- **Stub drift.** A stub can diverge from the real template. Keep at least one test that compiles against the real files.
- **Fetching across organizations and hosts** needs separate credentials for each, which is a reason to defer it.

## Unverified idea

The Azure DevOps Preview API (see [conformance.md](./conformance.md)) expands templates on the server and returns the final YAML, so local assertions could run against that output where local files are unavailable. Whether this works depends on whose access to the template repository the server checks. That has not been tested, it needs network access, and it only covers whole pipelines.
