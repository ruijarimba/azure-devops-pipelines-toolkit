# Pipeline schema inventory

This inventory identifies the schema information needed to design the compiler and validator. It is for contributors, not a promise of implemented validation.

**Status:** researched on 2026-11-30. Extraction and validation recommendations are Proposed. Structural validation depth remains Q-09 in [decisions.md](../decisions.md).

## What we need

We need three distinct references:

1. **Structure:** allowed YAML forms, properties, and value types.
2. **Compile-time semantics:** where expressions are allowed, how templates expand, and how parameters and variables bind.
3. **Conformance cases:** observed Azure DevOps results where documentation or schema data is insufficient.

A JSON Schema describes structure. It is not an executable specification of Azure DevOps template expansion.

## Sources and provenance

| Source | What it provides | Qualification |
| --- | --- | --- |
| [Microsoft Learn YAML schema index](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/?view=azure-pipelines) | Pipeline syntax families and links to property definitions. | The index explicitly separates task documentation from pipeline syntax. Pages contain product-version variants. |
| [VS Code extension schema at the inspected revision](https://github.com/microsoft/azure-pipelines-vscode/blob/9e40e814abd20917f273dd587497086f0476a563/service-schema.json) | Machine-readable definitions, alternatives, constraints, and descriptions. | Declares JSON Schema Draft 7 and includes editor-specific keywords and task-specific rules. |
| [Extension README at the same revision](https://github.com/microsoft/azure-pipelines-vscode/blob/9e40e814abd20917f273dd587497086f0476a563/README.md) | How the editor chooses its schema. | Describes the bundled schema as generic with in-box tasks, and supports organization-specific schemas. |
| [Template expressions](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/template-expressions?view=azure-devops) | Insertion, iteration, expression contexts, and sequence flattening. | Behavioral documentation, not structural schema data. |
| [Template parameters](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/template-parameters?view=azure-devops) | Parameter types, binding examples, and `templateContext`. | Contains restrictions not reliably captured by the editor schema. |
| [Conformance approach](../conformance.md) | How to confirm behavior against Azure DevOps. | No server conformance cases were run for this inventory. |

The inspected schema revision is `9e40e814abd20917f273dd587497086f0476a563`, dated 2025-09-25. It was the latest commit affecting that file returned by GitHub during this review. This identifies the research input; it does not select the toolkit's compatibility target.

The repository [license](https://github.com/microsoft/azure-pipelines-vscode/blob/main/LICENSE) is MIT. No upstream schema, task catalog, or documentation snapshot is vendored here. Before redistributing a snapshot, retain its applicable license notices and record its exact revision and checksum.

## Coverage inventory

These are extraction priorities, not delivery milestones. Definition names below refer to the inspected JSON schema; linked Learn pages describe the corresponding public syntax.

| Area | Information to extract | Reference | Proposed treatment |
| --- | --- | --- | --- |
| Pipeline roots | Alternatives rooted at `stages`, `jobs`, `steps`, or `extends`; shared root properties. | [pipeline](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/pipeline?view=azure-pipelines); `pipeline`, `pipelineBase`. | Needed to identify the entry-point shape. |
| Template roots | Parameter declarations and stage, job, step, or variable bodies. | `stagesTemplate`, `jobsTemplate`, `stepsTemplate`, `variablesTemplate`, `extendsTemplate`. | Needed for expansion, including standalone variables templates. |
| Template references | `template`, supplied `parameters`, and placement under each collection; `extends`. | [extends](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/extends?view=azure-pipelines), [steps.template](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/steps-template?view=azure-pipelines). | Needed for expansion; resolution rules live in [external templates](../external-templates.md). |
| Parameter declarations | `name`, `type`, `default`, `values`, `displayName`; pipeline versus template types. | `templateParameter`, `pipelineTemplateParameter`, and their type definitions. | Needed for binding. Verify missing values and type failures with small conformance cases. |
| Variables | Mapping and sequence forms; named values, group references, and template references. | [variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/variables?view=azure-pipelines); `variables`, `variable`, `variablesTemplate`. | Expand variable templates and bind static values. Do not fetch variable groups. |
| Stages | Identifier, jobs, dependencies, variables, and `templateContext`; template alternative. | [stages.stage](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/stages-stage?view=azure-pipelines); `stages`, `stage`. | Needed for expansion and assertions. Dependency graph checks remain Q-09. |
| Jobs | Regular, deployment, and template alternatives; identifiers, steps, dependencies, variables, and context. | [jobs.job](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-job?view=azure-pipelines); `jobs`, `job`. | Needed for expansion and assertions. |
| Deployment structure | Strategy alternatives and the nested lifecycle-hook step collections. | [jobs.deployment](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-deployment?view=azure-pipelines); `deploymentStrategy` and hook definitions. | Locate nested YAML for expansion and assertions. Do not simulate deployments, hooks, traffic, or environments. |
| Steps | Task and template forms; `script`, `bash`, `powershell`, `pwsh`, `checkout`, `download`, `downloadBuild`, `getPackage`, `publish`, and `reviewApp`. | [steps](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/steps?view=azure-pipelines); `steps`, `step`. | Preserve step forms without executing or rewriting them into tasks. |
| Common task-step properties | `task`, `inputs`, `env`, `name`, `displayName`, control options, and target. | [steps.task](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/steps-task?view=azure-pipelines); `taskBase`. | Keep task identifiers and inputs assertable without checking task existence or task-specific input validity. |
| Repository resources | Alias, type, name, ref, and endpoint; field-specific expression restrictions. | [resources.repositories.repository](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources-repositories-repository?view=azure-pipelines); `repositoryResource`. | Needed to connect template aliases to the resolver. No checkout, authentication, or authorization. |
| Other resources | Containers, pipelines, builds, packages, and webhooks, including their nested forms. | [resources](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/resources?view=azure-pipelines). | Inventory shapes and field-specific expression rules. Preserve runtime metadata; do not resolve artifacts or contact services. |
| Job configuration | Pool, demands, containers, services, workspace, uses, matrix, and parallel strategy forms. | `pool`, `jobContainer`, `jobServices`, `jobWorkspace`, `explicitResources`, `jobStrategy`. | Preserve configuration. Scheduling, agent matching, and strategy execution are not schema-validation features. |
| Triggers and runtime controls | `trigger`, `pr`, `schedules`, `condition`, timeouts, retries, locks, and checks. | YAML index and the corresponding property pages. | Retain as data. Do not validate runtime behavior or reject content because its evaluation is out of scope. |
| Shared types and legacy forms | Scalars, mappings, sequences, filters, identifiers, unions, deprecated `phases`, and editor-only forms. | Shared definitions in the JSON schema. | Reuse relevant shapes. Review legacy support and editor-only definitions before treating them as public syntax. |

This is a family-level inventory, not an exhaustive field-by-field specification. Property extraction must follow references into nested definitions rather than stopping at the root objects.

## Information to record per property

The proposed extraction record needs enough context to avoid turning an editor hint into a compiler rule:

| Attribute | Purpose |
| --- | --- |
| Property path and parent alternatives | Distinguish the same key used at pipeline, stage, job, or step level. |
| Source URL, revision or checked date, and definition pointer | Trace every claim to its source. |
| Applicable product version | Separate documentation variants without introducing runtime version profiles. |
| Shape and alternatives | Record scalar, sequence, mapping, references, and permitted combinations. |
| Required status and first-property requirement | Keep presence and YAML key ordering as separate constraints. |
| Allowed values, patterns, and additional-property policy | Identify candidate structural checks, not automatic enforcement. |
| Default and its source | Distinguish a documented server default from a schema annotation or an implementation proposal. |
| Expression placement and evaluation phase | Mark whether support is verified, conflicting, or unverified for that field. |
| Toolkit treatment | Expand, bind, preserve, or consider for structural validation under Q-09. |
| Evidence and remaining case | Link documentation evidence and the conformance case still needed. |

Do not treat an omitted schema constraint as permission, or a schema description as proof of server behavior.

## Findings and gaps

### The editor schema is not a drop-in validator

The inspected root selects a pipeline or an empty string. Separate template definitions exist, but the root does not select them as standalone entry points. Our compiler must [recognize the target's structural root](../compiler/README.md#entry-point-recognition) from its YAML rather than applying the pipeline schema root to every file. This does not require a separate type field in a test.

Definitions include keywords such as `firstProperty`, `ignoreCase`, and `deprecationMessage`. These are not standard Draft 7 validation keywords. A generic JSON Schema validator alone cannot enforce Azure Pipelines key-order rules.

The `boolean` definition models boolean spellings as strings. Other definitions also use string-shaped values where Learn documents a different scalar type. YAML parsing and scalar conversion therefore need explicit design and conformance coverage; validating a naive YAML-to-JSON conversion is not enough.

The `task` definition includes task-specific alternatives. Applying it unchanged would introduce task validation, contrary to [scope](../scope.md). We need the common task-step envelope, not its catalog.

### Schema and documentation disagree

The inspected `templateParameterType` includes `stringList`. Learn explicitly says `stringList` is not available in templates. It also contains types such as `container` and `legacyObject` that are not in the parameter type table reviewed here. These are discrepancies to investigate, not reasons to extend supported types.

The generic template-expression page broadly excludes repository resources. The repository resource page explicitly supports template expressions in `ref` for current Services and certain Server versions, but not `name`. Record the field-specific rule and confirm it for the selected target; do not derive one global expression-placement rule.

### Structure cannot settle compilation behavior

Schema data does not implement parameter binding, expression functions, variable scope, conditional insertion, iteration, flattening, template resolution, or normalization. Those belong in the [compiler design](../compiler/README.md) and require behavioral evidence.

Likewise, a dependency's string-or-sequence shape does not establish whether the named job exists or whether the graph is cyclic. Those are potential semantic checks under Q-09.

## Proposed next extraction

1. Select the compatibility target under Q-01 before treating version-specific properties as supported.
2. Extract root forms, template references, parameters, variables, and stage/job/step containers first.
3. Record field-specific expression rules and discrepancies alongside each relevant property.
4. Define the boundary between compilation requirements and optional structural checks under Q-09.
5. Add focused conformance cases for template roots, parameter restrictions, scalar handling, first-property rules, and expression placement.
6. Only then consider a pinned upstream snapshot under `reference/azure-pipelines/schema/`, outside documentation. Record provenance, license notices, checksum, and a maintainer-only update process.

Initial [expression](../reference/expressions.md), [variable](../reference/variables.md), and [template](../reference/templates.md) notes now cover adjacent platform facts. Exact function contracts, the complete predefined-variable list, and the property-level schema inventory still need work. No built-in task catalog is needed for the current scope.
