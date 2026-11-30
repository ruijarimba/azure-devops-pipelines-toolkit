---
description: "Writing rules for Markdown files"
applyTo: "**/*.md"
---

# Documentation writing rules

These rules apply to every Markdown file in this repository, including the agent instruction files. Readers include people who are not native English speakers, and AI agents. Clarity comes before elegance.

This file covers how to write. When to update documentation, and where each fact lives, is covered in [AGENTS.md](../../AGENTS.md).

## Language

- Use common words. Write "use", not "utilize".
- Keep sentences short. Aim for 25 words or fewer, with one idea per sentence.
- Use active voice. Write "the compiler reports an error", not "an error is reported".
- Address the reader as "you" when you give instructions.
- Leave out idioms, slang and culture-specific references. They translate badly.
- Leave out filler such as "in order to", "please note" and "it is worth noting", and intensifiers such as "very", "simply" and "obviously".
- Hedge only when you are uncertain, and then say what is uncertain.
- Use American spelling throughout the repository, including examples and agent instructions. Preserve exact product names and identifiers.
- Use one term per concept. Take it from [docs/glossary.md](../../docs/glossary.md) and do not vary it for style.
- Spell out an acronym the first time it appears on a page, unless [docs/glossary.md](../../docs/glossary.md) defines it.

## Structure

- Start with one `#` heading that names the document's purpose.
- Follow it with one or two sentences that say what the document contains and who it is for.
- Put the most important information first.
- Keep the root README focused on the audience, availability, and questions each component answers. Link directly to each component guide; keep design details in the documentation index.
- Write headings in sentence case. Do not skip levels, and do not go deeper than `###`. A fourth level means the document should be split.
- Do not put links in headings.
- Use a numbered list only when order matters. Keep list items parallel, and nest at most two levels.
- Use a table for data with two or more attributes per row. Keep cells short.
- Keep a paragraph to five sentences or fewer.

## Formatting

- Use backticks for file names, paths, commands and literal values. Do not use them for emphasis.
- Use fenced code blocks with a language identifier.
- Do not hard-wrap prose. Keep each paragraph on one source line, because renderers and diffs handle that better than manual line breaks.
- Do not use emoji. They render inconsistently and carry no meaning a word cannot.
- Do not use raw HTML unless Markdown cannot express what is needed.
- Use a Mermaid diagram when a flow or structure is hard to follow as text. Prefer a top-down layout.

## Links

- Use relative links between files in this repository, so they work offline and in forks.
- Write link text that says where the link goes. A file name or path is good link text for a file in this repository. "Here" and "click here" are not.
- Check that every link target exists.

## Examples

- Show an example early, and say what it shows.
- Use invented names only. This repository is public.
- Mark any syntax that is not settled as "illustrative".

## Before you finish

- All Markdown files, including agent instructions, must pass the repository Markdown lint check. See [AGENTS.md](../../AGENTS.md) for the command.
- Fix lint findings rather than disabling rules per file. The repository disables line-length checking because prose is not hard-wrapped.
- Check local link targets and heading fragments separately; linting alone does not verify that links resolve.
- Does the first sentence state the main idea?
- Can any sentence be shorter?
- If you renamed something, did you search for the old name?
- Do all links resolve?

The style guides behind these rules are listed in [docs/engineering-standards.md](../../docs/engineering-standards.md).
