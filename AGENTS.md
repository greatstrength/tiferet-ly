# AGENTS.md - tiferet-ly

## Project Overview

**tiferet-ly** is a [Tiferet](https://github.com/greatstrength/tiferet)-based wrapper around [PLY](https://github.com/dabeaz/ply) (Python Lex-Yacc). It lets a small language's vocabulary and grammar be declared rather than hand-wired into PLY's own code-shaped conventions, without changing what PLY itself is capable of recognizing.

- **Repository:** https://github.com/greatstrength/tiferet-ly
- **Branch:** `main` (trunk)
- **Package:** `tiferet_ly/`
- **Python:** >= 3.10 (matches the `tiferet` framework's own minimum)
- **Version:** `1.0.4` (`tiferet_ly.__version__`)
- **License:** MIT. Do not change it.
- **Dependencies:** `tiferet`, `pydantic>=2.6`, `ply>=3.11` (see `pyproject.toml`). Test extras: `pytest`, `PyYAML`.
- **Status:** Active, implemented package. The domain is declared, edited, translated, assembled, and read through the layers below. The checked-in calculator under `configs/` is a working example application.

## Start here

Read these before changing anything:

1. [docs/domain-vision.md](docs/domain-vision.md) - what tiferet-ly is for and the value it aims to provide, in plain language.
2. [docs/core-domain-distillation.md](docs/core-domain-distillation.md) - the domain analysis: vocabulary, behaviors, integrity rules, and boundaries. Everything in it describes the domain as it works on trunk today unless it is marked **intended**. Section numbers are stable, so cite them when you need a specific claim.
3. [docs/quick-start.md](docs/quick-start.md) - run the checked-in calculator end to end from the repository root.

## Architecture

```
tiferet_ly/
  assets/       Error id constants and shared constants (error, grammar, reader, translation)
  domain/       DomainObject models: Grammar, TokenRule (simple, complex, synthetic), ProductionRule (simple, complex), LayoutProfile, Lexeme, AstNode
  interfaces/   Service contracts: GrammarService, TokenService, ProductionService, LexerService, ParserService
  mappers/      Aggregates and config objects for each domain model, plus LexemeAggregate and AstNodeAggregate
  events/       DomainEvents: grammar, token, and production edits; LexText and ParseText; RenderResult
  repos/        Config-backed repositories for the three catalogues
  utils/        PLY-facing utilities: PlyReader, PlyLexer, PlyParser, RuleTranslator, GrammarRuleSelector, LayoutFilter, LexemeStream, ResultRenderer
configs/        The checked-in calculator example application (app, di, feature, cli, error, grammars, tokens, productions)
tests/          Unit tests by layer (assets, domain, events, mappers, repos, utils)
```

### Key concepts

- **Three catalogues.** A declared language is grammars, token rules, and productions. Rules are flat and each names the one grammar it belongs to. A grammar names its parents and its start symbol and carries its own optional skip characters and layout profile.
- **The pipeline.** Declare, translate, assemble, read. Translation turns each rule into the form PLY needs (`RuleTranslator`). Assembly selects a grammar's effective rule set (`GrammarRuleSelector`) and builds a lexer or parser (`PlyReader`, `PlyLexer`, `PlyParser`). Only the utilities import PLY. Domain, events, and mappers never do.
- **Reads.** `lex.default` reads text as lexemes, shaped by the grammar's layout profile when one is declared. `parse.default` reads text into a parsed result and renders it on request with `render_result`. A parse from an already-recognized lexeme stream exists at the parser service (`PlyParser.parse` with `lexemes`) and is not yet reachable through the declared features.
- **Edits.** Grammar, token, and production events add, read, list, rename, reassign, change, and remove entries, and keep the integrity rules in the distillation (Section 5.3). They are not yet registered in the container, the features, or the command line, so a user cannot reach them today. Offering them is **intended**.
- **Errors.** Failures are raised through the Tiferet error mechanism with an id constant from `tiferet_ly/assets/`, and the messages are declared in `configs/error.yml`.

### Run the tests

```bash
pip install -e ".[test]"
pytest
```

## Documentation conventions

Analysis and design are kept apart.

- **Core domain docs** (`docs/domain-vision.md`, `docs/core-domain-distillation.md`) are analysis. They describe the domain in domain language and never cite RFPs, TRDs, issues, pull requests, source files, framework classes, or the names of libraries. They mark each agreed but unbuilt behavior as **intended** and collect unsettled directions as open questions. They never use the literal terms black box, state machine, or clear box.
- **Design and process** (class names, file paths, the Tiferet framework's own vocabulary, RFP and TRD references) live in code, RFPs, TRDs, and this file, not in the core domain docs.
- **Plain ASCII only** in every Markdown file, commit message, and pull request title and body: no em dashes, en dashes, ellipsis characters, or Unicode arrows. Use a hyphen, `...`, and `->`.
- **One line per prose paragraph** in Markdown. Do not hard-wrap prose.
- **Code samples in docs** follow the Tiferet structured code style (below).

## Structured code style

Code follows the Tiferet artifact comment hierarchy and docstring conventions of the framework. The `tiferet-code-style` skill and its companions in the framework repository's `.agents/skills/` are the reference.

- `# *** <section>` is the top level: `imports`, `constants`, `models`, `interfaces`, `mappers`, `events`, `repos`, `utils`, `functions`.
- `# ** <category>: <name>` is the mid level: `core`, `infra`, `app` for imports; `model:`, `interface:`, `mapper:`, `event:`, `repo:`, `util:`, `function:`, `class:`, `constant:` for artifacts.
- `# * <component>` is the low level: `attribute:`, `init`, `method:`, with `(static)` appended for static methods.
- One empty line between each comment level and its first child, and RST docstrings with `:param`, `:type`, `:return:`, `:rtype:` on every method.

## Collaboration process

This repository follows the Tiferet framework's collaboration process, in [docs/collab/process.md](https://github.com/greatstrength/tiferet/blob/main/docs/collab/process.md) and its companions ([rfp.md](https://github.com/greatstrength/tiferet/blob/main/docs/collab/rfp.md), [main.md](https://github.com/greatstrength/tiferet/blob/main/docs/collab/main.md), [doc.md](https://github.com/greatstrength/tiferet/blob/main/docs/collab/doc.md)). Read the process page first. This repository does not carry its own copy of `docs/collab/` on trunk.

1. **Know which document authorizes your change.** Prototype work is an RFP on the long-lived prototype branch. Trunk reconstruction is a TRD that cites a catalog freeze. A small mechanical trunk fix is a hotfix TRD. A docs or skills change needs no issue and no TRD.
2. **Docs PRs.** Cut `docs-<lowercase-hyphenated-context>` from `main` and open a pull request to `main` titled `Docs - <Capitalized Semantic Title>`. Do not link an issue, add a milestone, or add a project-board item. Never use `Closes #N`.
3. **Follow the structured code style** above and the framework's `tiferet-code-*` skills.
4. **Keep functional changes and documentation or config changes in separate commits.**
5. **Attribute yourself in your own name, never another agent's.** An agent on a human's own account adds its own `Co-Authored-By:` trailer. An agent on a shared bot account such as `tif-ai` signs every PR body, issue, review, and comment with a final line `- <agent>@<platform> via <account>` and adds no trailer. See the process page, Attribution and Shared bot accounts.
6. **Open every PR with all acceptance-criteria boxes unchecked.** Only the reviewer checks one, as it verifies that item.
7. **Respect the agent guardrails.** No agent merges a pull request, pushes to `main` or the prototype branch, cuts a tag or release, bumps the version, mints a freeze, changes a milestone, or changes repository settings. Only the maintainer does those, aside from the QA Operator squash-merge the process page describes. When work seems to need one of them, stop and ask the maintainer.
8. **Publish a Collaboration Report** on the issue, not the PR, when trunk TRD work completes.
