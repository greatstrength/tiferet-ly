# tiferet-ly
A Lex/Yacc Wrapper built with Tiferet

## Overview
tiferet-ly lets you describe a small language - its words and the sentence patterns it accepts - as a declared list instead of hand-written code. Hand tiferet-ly that declaration and get back a working reader for text written in that language, built on Python's well-established Lex/Yacc engine ([PLY](https://github.com/dabeaz/ply)). Adding a new keyword or sentence pattern becomes an edit to the declaration rather than a new function buried in a growing file, and the pieces around it can be tested without invoking the real parsing engine at all.

## How it works
A language is declared in three catalogues: grammars (a language or dialect, the dialects it extends, and the sentence pattern it starts from), token rules (how each kind of word is recognized), and productions (how words combine into sentences). From those catalogues tiferet-ly translates each rule into the form PLY requires, assembles a reader for one grammar, and reads text written in that language, either as recognized words (lexemes) or as a parsed result. A parsed result can be rendered as readable text on request, and it is intended that the catalogues can be edited one entry at a time with their integrity kept.

## Documentation
- [Quick-Start](docs/quick-start.md) - run the checked-in calculator from the repository root.
- [Domain Vision Statement](docs/domain-vision.md) - what tiferet-ly is for and the value it aims to provide.
- [Core Domain Distillation](docs/core-domain-distillation.md) - the domain's vocabulary, behaviors, and rules, with what works today kept apart from what is intended.
- [AGENTS.md](AGENTS.md) - orientation for contributors and AI agents working in this repository.

## License
MIT. See [LICENSE](LICENSE).
