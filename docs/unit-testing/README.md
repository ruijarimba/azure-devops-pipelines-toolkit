# Unit testing framework

A pipeline unit test checks what a pipeline or template becomes after compilation, without running its scripts or tasks. You write the inputs and describe the result you expect.

**Compilation** expands reusable template files and evaluates `${{ }}` expressions to produce the result being checked.

**Design draft:** nothing runs yet. Every test keyword and helper below is Proposed and illustrative, not an available feature.

## Hello, world

A **step** is one operation in a pipeline. A **steps template** is a reusable YAML file containing steps.

Create a steps template named `hello.yml`:

```yaml
steps:
- script: echo "Hello, world!"
  name: SayHello
```

Next to it, create `hello.tests.yml`:

```yaml
tests:
- test: Includes the greeting step
  template: hello.yml
  expect:
    steps:
    - name: SayHello
      script: echo "Hello, world!"
```

This proposed test says:

1. Read `hello.yml` next to the test file.
2. Recognize its `steps` section and compile it.
3. Check that the result contains a step named `SayHello` with the expected script text.

The test would pass for this template. Renaming the step or changing its script would make it fail. **The script is never executed.** Extra steps are allowed by this expectation; add a count assertion when their number matters.

No installation or test command exists yet. The [CLI](../cli/README.md) will eventually provide a way to run tests.

## A few useful terms

| Term | Meaning |
| --- | --- |
| Pipeline | The complete definition of the work, often split into stages. |
| Stage | A group of jobs, such as Build or Deploy. |
| Job | A group of steps. A deployment job is a specialized job. |
| Parameter | An input declared by a template, such as a Boolean switch to include a publish step. |
| Variable | A named string read by pipeline expressions. Tests supply any compile-time values their scenario needs. |
| Expected result | What you want compilation to produce, not what happened during a pipeline run. |

## Start with compilation alone

You do not need assertions to check that a template compiles:

```yaml
tests:
- test: Greeting template compiles
  template: hello.yml
```

There is no `kind` field. The compiler recognizes the target's structure from its YAML, including any optional `parameters` declaration.

Missing required input or an unresolved template makes this test fail. Warnings are reported but do not fail it by default.

## Add a precise check

To require exactly one step, add `assert` to the first test:

```yaml
  assert:
  - eq(length(result.steps), 1)
```

This is a fragment to place beside `expect`, not a separate test file. `result.steps` means the compiled steps. `length` counts them, and `eq` checks that the count equals one.

An **assertion** is a check that must be true. Use pipeline-shaped YAML under `expect` for ordinary structure and property checks. Use expressions under `assert` for counts, negative checks, and string searches.

## What you can test

| Question | Proposed approach |
| --- | --- |
| Does it compile? | A test with no additional checks. |
| Does a stage, job, or step exist? | Describe it under `expect`. |
| Is something absent, or present a specific number of times? | Count a collection or selected items under `assert`. |
| Does a property exist or have the right value? | Use `expect` or the explicit property-presence helper. |
| Does text contain a value? | Use an expression such as `contains`. |
| Does one stage or job depend on another? | Check its direct `dependsOn` list. |
| Does invalid input cause the intended compilation error? | Declare the expected diagnostic code. |

Tests can target a whole pipeline or a variables, stages, jobs, or steps template. A variables template can be checked for its expanded values too. Runtime conditions and variables remain text. A pass means the local result meets the test, not that Azure DevOps will accept or successfully run it.

## Read next

| Document | What it explains |
| --- | --- |
| [Test file](./test-file.md) | Every proposed field, YAML-based entry-point recognition, path rule, and test lifecycle. |
| [Assertions](./assertions.md) | Matching rules, expression helpers, expected errors, and failure reporting. |
| [Examples](./examples.md) | Complete files for parameterized templates, pipelines, warnings, and expected failures. |
| [Decisions](../decisions.md) | What is Decided, Proposed, or still Open. |

## How we are designing this

This is **specification-first, consumer-first design**: start with the files a user writes, agree on what each example means, and only then implement the compiler and test runner.

The examples are proposed acceptance cases for that future implementation: each one describes a behavior the implementation must eventually prove. They have not been executed. The [test-file review gates](./test-file.md#review-gates) identify unresolved contracts that must be settled first.
