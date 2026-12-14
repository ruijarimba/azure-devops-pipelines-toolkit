# Unit testing examples

These complete examples show the proposed files a user would write. Start with [Hello, world](./README.md#hello-world), then use the [test-file](./test-file.md) and [assertion](./assertions.md) specifications for exact rules.

**Status:** Proposed and illustrative. The examples have not been run; the toolkit has no implementation yet. File paths below describe files you would create, not existing repository fixtures.

## Turn a step on and off

Place these two files next to each other.

`publish.yml`:

```yaml
parameters:
- name: publish
  type: boolean
  default: false

steps:
- script: echo Build
  name: Compile
- ${{ if eq(parameters.publish, true) }}:
  - script: echo Publish
    name: Publish
```

`publish.tests.yml`:

```yaml
tests:
- test: Publishing is off by default
  template: publish.yml
  expect:
    steps:
    - name: Compile
  assert:
  - eq(length(select(result.steps, 'name', 'Publish')), 0)
  - eq(length(result.steps), 1)

- test: Publishing can be enabled
  template: publish.yml
  parameters:
    publish: true
  expect:
    steps:
    - name: Publish
      script: echo Publish
  assert:
  - eq(length(result.steps), 2)
```

Both tests should pass. The first uses the declared default; the second supplies a Boolean value. Neither executes the script.

## Test a whole pipeline and its dependencies

`pipeline.yml`:

```yaml
stages:
- stage: Build
  jobs:
  - job: Package
    steps:
    - script: echo Package
      name: Compile
- stage: Deploy
  dependsOn: Build
  jobs:
  - job: Release
    steps:
    - script: echo Deploy
      name: DeployPackage
```

`pipeline.tests.yml`:

```yaml
tests:
- test: Deploy directly depends on Build
  template: pipeline.yml
  expect:
    stages:
    - stage: Deploy
      dependsOn: [Build]
      jobs:
      - job: Release
        steps:
        - name: DeployPackage
  assert:
  - eq(length(result.stages), 2)
  - containsValue(find(result.stages, 'stage', 'Deploy').dependsOn, 'Build')
```

The scalar dependency in the pipeline becomes a sequence in the proposed assertion result. The exact expectation forbids additional direct dependencies. The expression demonstrates a membership check when additional dependencies would be acceptable.

## Test stage and job templates directly

Use the smallest entry point that answers your question. These files need no wrapper pipeline.

`build-jobs.yml`:

```yaml
jobs:
- job: Build
  steps:
  - script: echo Build
```

`build-stages.yml`:

```yaml
stages:
- stage: Build
  jobs:
  - template: build-jobs.yml
```

`build.tests.yml`:

```yaml
tests:
- test: Jobs template exposes Build
  template: build-jobs.yml
  expect:
    jobs:
    - job: Build
  assert:
  - eq(length(result.jobs), 1)

- test: Stages template includes the jobs template
  template: build-stages.yml
  expect:
    stages:
    - stage: Build
      jobs:
      - job: Build
```

## Supply compile-time variables and inspect runtime text

`branch.yml`:

```yaml
steps:
- script: echo "${{ variables['Build.Reason'] }}"
  name: ShowReason
- script: echo "$(Build.SourceBranch)"
  name: ShowBranch
  condition: succeeded()
```

`branch.tests.yml`:

```yaml
tests:
- test: Uses the supplied reason but leaves runtime text alone
  template: branch.yml
  variables:
    Build.Reason: Manual
  expect:
    steps:
    - name: ShowReason
      script: echo "Manual"
    - name: ShowBranch
      script: echo "$(Build.SourceBranch)"
      condition: succeeded()
  assert:
  - contains(find(result.steps, 'name', 'ShowBranch').script, '$(Build.SourceBranch)')
```

`condition` is compared as text, not evaluated. No value is required for the macro because runtime references are not expanded.

## Expect a compilation error

`required-region.yml`:

```yaml
parameters:
- name: region
  type: string

steps:
- script: echo "${{ parameters.region }}"
```

`required-region.tests.yml`:

```yaml
tests:
- test: Region must be supplied
  template: required-region.yml
  expectCompilation:
    outcome: failure
    errors:
    - code: missing-required-parameter

- test: Region can be supplied
  template: required-region.yml
  parameters:
    region: west
```

Both tests should pass: the first requires the particular compilation failure, while the second requires success. An unrelated failure must not make the first test pass.

## Distinguish missing and explicitly empty variables

`label.yml`:

```yaml
steps:
- script: echo "label=${{ variables.label }}"
  name: ShowLabel
```

`label.tests.yml`:

```yaml
tests:
- test: An unsupplied label warns
  template: label.yml
  expectCompilation:
    outcome: success
    warnings:
    - code: undefined-variable
  expect:
    steps:
    - name: ShowLabel
      script: echo "label="

- test: An explicitly empty label does not warn
  template: label.yml
  variables:
    label: ""
  expectCompilation:
    outcome: success
    warnings: []
  expect:
    steps:
    - name: ShowLabel
      script: echo "label="
```

The rendered scripts are identical, but the diagnostic expectations distinguish the inputs. These tests express the toolkit's chosen missing-variable policy.

## Test a variables template directly

`release-variables.yml`:

```yaml
parameters:
- name: artifactName
  type: string
  default: package

variables:
  artifact: ${{ parameters.artifactName }}
  configuration: Release
```

`release-variables.tests.yml`:

```yaml
tests:
- test: Uses the default artifact name
  template: release-variables.yml
  expect:
    variables:
      artifact: package
      configuration: Release

- test: Accepts a different artifact name
  template: release-variables.yml
  parameters:
    artifactName: bundle
  expect:
    variables:
      artifact: bundle
```

The compiler recognizes `variables` as the body without a separate type field. The optional parameter declaration does not change that recognition. No wrapper pipeline is needed.
