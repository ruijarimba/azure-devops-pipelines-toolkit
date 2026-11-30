# Architecture

> Status: draft. Everything here is Proposed unless [decisions.md](./decisions.md) says otherwise. No code exists yet.

## Core idea

The compiler is a pure function:

```text
(entry file, parameters, variables, file resolver)  →  (expanded pipeline, diagnostics)
```

It reads no files and opens no network connections itself. Files are obtained through a resolver supplied by the host. This is what makes one core usable from a CLI, a browser, an editor extension or an MCP server.

Every other feature is a thin consumer of the compiler's output.

## Components

Feasibility is a judgment from 0 (not feasible) to 10 (fully implementable). It comes from analysis and documentation, not from a prototype.

| Component | Responsibility | Feasibility | Notes |
| --- | --- | --- | --- |
| YAML parsing with source locations | Parse files and keep line and column for every node. | 9 | A parser crate compiled into the binary keeps the single-binary goal. |
| Template expression engine | Evaluate `${{ }}`: functions, property and index access, type coercion. | 7 | Small language, but coercion and case-insensitivity rules are only partly documented. |
| Template expansion | `each`, `if`/`elseif`/`else`, `${{ insert }}`, typed parameters, `extends`, nested includes. | 6 | The core of the work. |
| File resolver | Map a repository and path to file content. | 9 | See [external-templates.md](./external-templates.md). |
| Templates as entry points | Compile a variables, stages, jobs, or steps template on its own. | 8 | [Recognition](./compiler/README.md#entry-point-recognition) uses YAML structure; the result preserves that root. |
| Compile-time context | Bind parameters and variables; report missing input. | 8 | Rules are in [compiler/README.md](./compiler/README.md). |
| Structural validation | Unknown keys, duplicate names, `dependsOn` naming something that does not exist, cycles. | 7 | Microsoft publishes a JSON schema for pipeline YAML that can serve as a reference. Depth is an open question. |
| Normalization | Default `dependsOn` and a proposed dependency-list representation. | 8 | Structural roots and step forms stay as written; no implicit wrappers. |
| Assertion layer | Property exists, equals, contains; counts; dependencies. | 9 | See [unit-testing/README.md](./unit-testing/README.md). |
| Packaging | Single binary and WASM module. | 8 | Template paths can contain expressions, so files cannot all be collected up front. |
| Parity with the target version | Behave like Azure DevOps. | 6 | The main risk. See [conformance.md](./conformance.md). |

Overall feasibility for the current scope: about **8/10**. The hard part is faithful template expansion, not the test framework.

## Design requirements

These are cheap to do at the start and painful to add later.

1. **Separate the compiler from the test layer.** The compiler is its own library with a stable output model that serializes to JSON. The test framework is one consumer.
2. **Track origins.** Every stage, job and step in the output records the file and line it came from. Error messages, editor features and diffs depend on it.
3. **Return structured diagnostics.** Errors and warnings are data, not printed text.
4. **Abstract file access.** The core takes a resolver (a synchronous callback or a preloaded virtual file system). It never touches the file system or network directly.

## Technology

- **Language:** Rust, compiled to a native binary and to WebAssembly.
- **Distribution:** a single static binary, or a `.wasm` file. No .NET, Node.js or services at runtime.

## Repository layout

One repository holding a Cargo workspace. Planned layout (none of it exists yet):

```text
crates/
  compiler/      parsing, expressions, expansion, validation (no file or network access)
  test/          test file format and assertions
  cli/           the single binary
  wasm/          WASM bindings
  mcp/           later
editors/vscode/  later
conformance/     golden corpus
docs/            this documentation
```

Why one repository:

- The compiler's output model will change often early on. A change to the compiler and all its consumers lands in one commit.
- One conformance corpus and one CI run cover everything.
- Each component can still be published separately (crate, binary, WASM package, extension).

Reasons to split something out later: the conformance corpus contains material that cannot be public, or a component gets different owners or a very different release rhythm.

## Risks

| Risk | Why it matters |
| --- | --- |
| Parity drift | There is no public specification of the server-side compiler. Behavior is defined by imitation, and Azure DevOps can change it without notice. |
| Under-documented expression semantics | Type coercion and case-insensitivity quirks have to be discovered by experiment. |
| YAML edge cases | Block scalars, quoting and flow syntax have a long tail, which is the reason to use an existing parser crate instead of writing one. |
