# Core Domain Distillation - Tiferet Ly

**Status:** Draft - **Domain:** Declared Small Languages
**Companion:** docs/domain-vision.md

## 1. Purpose of this document

The vision statement says what this domain is for. This document says how the domain works: its vocabulary, its behaviors, the rules those behaviors keep, and how the parts relate to each other and to the engine underneath. It is written for the people who know the domain: language designers, the experts who decide what a small language should accept, and the people who edit a language after it exists. Read it before you propose a change to how languages are declared, edited, assembled, or read.

Sections of this document are numbered so that other documents can cite a specific claim by its number. This document never cites those other documents back.

Some parts of the domain may be settled in analysis before they are in place. Parts marked **intended** describe how the domain should work, as agreed, and are not yet fully in place. Every behavior here describes the domain as it works today on trunk unless it is marked **intended**. The agreements marked intended are: catalogue editing, with its integrity rules, as something a user can do by running a feature or a command (5.2 and 5.3); complex token rules matching in the order they were declared (5.5); default whitespace skipping for a grammar that declares no skip characters (5.5); indentation counted in whole levels, with a positive level width and a tab counting as one level width (5.7); parsing a recognized lexeme stream through the feature that reads a language for a user (5.8); writing a grammar's own skip characters and layout profile, and reading one grammar on its own (5.2); adding a synthetic token rule by an edit (5.2); and a recognition failure that carries only the character no word rule recognizes, and a place for a sentence that ends too soon (5.6). The directions that remain unsettled are collected in 8.3 and Section 10 as open questions, not as agreements.

## 2. The core domain, restated precisely

The core domain is **turning a declared small language, made of its vocabulary, its sentence structure, and the dialects that build on one another, into a working reader for text written in that language, by translating the declaration into the exact form the underlying Lex/Yacc engine requires, and keeping that declaration sound as it is edited**.

The engine already does the hard work of recognizing words and sentence patterns. It insists on being told the rules in a particular, code-shaped way. This domain sits in front of that convention: a declarer states a language once, and the domain is responsible for producing whatever the engine actually needs, correctly, every time.

It has one shape:

> **Declare** -> **Translate** -> **Assemble** -> **Read**

with **Edit** keeping the declaration sound alongside it, and **Render** turning a finished result into readable text when asked.

The domain has four axes of variation:

1. **Rule complexity** - whether a single word or sentence rule is pure declaration, a pattern and nothing else, or carries a small piece of executable logic alongside its pattern. This axis applies independently on the lexical side and on the syntactic side, and only to a rule that carries a pattern at all. A synthetic token rule has no pattern and sits outside this axis entirely.
2. **Lexical versus syntactic** - whether a rule governs how raw characters are grouped into words, or how a sequence of already-recognized words is accepted as a valid sentence. The two sides share the complexity axis but not the engine's own conventions, and not the same relationship to order (Section 4).
3. **Declared language** - which specific small language is being described in any one use. The domain must stay indifferent to this axis. Nothing about translation, assembly, reading, or rendering may assume a particular language's vocabulary, grammar, or result shape.
4. **Grammar composition** - whether a rule belongs to one grammar or is reached through another grammar that extends it, and, when more than one contributes a same-named word rule, which contribution wins. Rules stay flat and tagged with the one grammar they belong to. Composition is a filter over those catalogues, never a nesting of rules inside grammars.

Everything else, such as translating a rule, assembling a reader, reading text, shaping a stream, and reporting a failure, is the same job whatever the complexity, side, language, or composition.

## 3. Ubiquitous language

**Engine** - the established Lex/Yacc facility that does the actual word recognition and sentence recognition. It is not part of this domain. It is treated as infrastructure whose conventions cannot be renegotiated.

**Declared language** - the three catalogues taken together: grammars, token rules, and productions. This is what a declarer writes. It is the input to the Declare step, and it is meaningful only as a whole.

**Catalogue** - one ordered collection of declared entries: the grammar catalogue, the token rule catalogue, or the production catalogue. The order entries were declared in is kept and is meaningful.

**Grammar** - a named composition node for one declared language or dialect: an identity, an ordered list of parent grammars it extends, the start symbol a reader begins from, and two optional facts about itself: its skip characters and its layout profile. A grammar does not contain its rules. Each rule names the one grammar it belongs to.

**Start symbol** - the name of the production a reader begins from for a grammar.

**Skip characters** - the literal characters a reader passes over, as themselves, before it tries any rule. They are declared as one string, and each character in it is skipped. They are a fact a grammar carries about itself and are not composed across parents.

**Default whitespace skipping** - **intended:** the skip characters a reader uses when a grammar declares none: space, tab, carriage return, and line feed.

**Token rule** - a declaration of how one kind of word is recognized: a name, and either a pattern, a pattern plus an action, or, for a synthetic token rule, nothing else. It is distinct from the recognized instance itself, which is a lexeme. A token rule is identified by its name together with the grammar it belongs to.

**Simple token rule** - a token rule whose declaration is a pattern and nothing else.

**Complex token rule** - a token rule whose declaration pairs a pattern with an action that runs whenever the rule matches.

**Synthetic token rule** - a token rule that is only a name. It has no pattern and no action. It names a kind of word the engine never matches, so that a layout filter can label an injected lexeme with it and a production can recognize it.

**Production** - a declaration of how a sequence of words and other productions forms a larger sentence: a name, a specification of the pattern, and, for a complex production, an action. A production is identified by its name, its grammar, and its specification together.

**Alternative** - one production among several that share a name. A repeated production name is an alternative, not a duplicate definition and not a kind of result.

**Simple production** - a production whose declaration is a specification and nothing else. It is valid only when its specification names exactly one part on its right-hand side, and its result is a pass-through of that part.

**Complex production** - a production whose declaration pairs a specification with an action.

**Action** - a small block of executable logic supplied by the declarer that runs when a rule matches. It builds a number, a list, a tree node, or whatever else the language wants. It is part of the declaration and is compiled when the rule is translated.

**Action shorthand** - a short declared spelling, written inside an action, that names a factory without importing it. The default spelling names the generic tree node, to build a node from children or to build a leaf from a value. A language may add spellings that name its own factories.

**Feature** - a named reading path a user runs, the declared way of reading a language: a named sequence of steps that gathers the catalogues and reads text as lexemes, or reads text as a parsed result. Today a user reads a language by running one of these.

**Rewrite table** - the mapping that makes action shorthand work: each entry is a declared spelling and the factory it becomes. The domain ships one default entry. A language extends the table and does not add a fourth catalogue.

**Lexeme** - one recognized word: the name of the token rule that recognized it, a payload, and a source span made of a line and a position. The payload is the matched text, a value an action assigned, or absent for a lexeme the reader added on its own. A lexeme is not a token rule.

**Lexeme stream** - an ordered list of lexemes. It is what a lexeme-only read returns and what a parse from recognized words consumes.

**Reader** - the assembled, ready-to-use pair of a word recognizer and a sentence recognizer for one grammar's effective rule set. It is built fresh for every read and nothing from one read is kept for the next.

**Effective rule set** - the token rules and productions in force for one grammar: those declared by the grammar itself and by every grammar it extends, after composition has been resolved.

**Grammar composition** - the relationship among grammars. A grammar may extend one or more parents. Walking the parents in declared order, recording each grammar the first time it is reached, and treating the target grammar as most precedent, yields one ancestry. Between two unrelated parents, the later-declared one wins ties. A word rule the target declares itself overrides a same-named word rule an ancestor declared. A parent that is not declared contributes nothing when reading.

**Layout profile** - an optional, grammar-own declaration of how a stream of recognized words should be shaped: which word names introduce a block, which pair up as opening and closing delimiters, which names a line break, which two synthetic names are given to injected indent and dedent lexemes, the width one indentation level spans, and whether a line break is dropped while a delimiter is open. It is data, not a variant of the domain. One filter runs for every language, shaped only by what a grammar's own profile names.

**Level** - one step of indentation. **Intended:** a level is a column divided by the profile's width, rounded down.

**Layout filter** - the stateless reshaping of a lexeme stream by a layout profile. It never re-matches text and never consults the engine again.

**Generic tree node** - an optional node a language may put in a result: a kind the language chooses, child nodes, an optional value, and the same source span a lexeme carries. It is not one type per production name, because production names are alternatives and not kinds.

**Rendering** - turning a finished result into readable text, on request.

**Integrity rule** - a rule an edit must keep: no duplicate identities, no missing parent, no loop of parents, no unresolved start symbol, and no removal of a grammar that is still in use.

**Recognition failure** - a failure to read text: a lexical failure when no word rule recognizes a character, or a parse failure when the recognized words do not fit the sentence patterns. A lexical failure names the grammar, the line and position of the character, and the text from that character to the end of the input. A parse failure names the grammar, and the place where reading stopped when there is a word in hand. **Intended:** a lexical failure carries the single character that was not recognized, and a parse failure at the end of the input names a place too.

**Documentation-carried pattern** - the engine's governing convention: it does not read a rule's pattern from an argument or a value, it reads it from the documentation text attached to the function that represents the rule. A rule the engine cannot find a pattern for is silently skipped and not rejected. Translation exists, first, to satisfy this convention on a declarer's behalf.

## 4. What the domain reads and operates on

**The declared language.** The three catalogues are the domain's primary input. Within the rule catalogues, a given entry is simple, complex, or, for a token rule only, synthetic. A production is only ever simple or complex. Rules are flat: the order of a catalogue is the order its entries were declared, and a rule's grammar membership is a tag on the rule, not a container the grammar holds.

**The questions.** An edit is a catalogue, an identity, and a change. A read of text is a grammar and a piece of text. A read of a lexeme stream is a grammar and an already-recognized list. A rendering is a finished result and a request for text.

Two engine-imposed conventions give this input its leverage, and any way of declaring a language has to respect them rather than paper over them.

**The token catalogue must be complete before a reader is assembled.** The engine validates every word rule it finds against a single, fully populated list of every word name the language uses. A grammar is therefore only meaningful as a whole, including whatever its parents contribute. Assembling a reader from a partial declaration is not a smaller version of the same behavior. It is an unsupported one. A synthetic token rule satisfies this requirement by name alone: it never has a pattern the engine could match, only a place on the list that a production is allowed to name.

**Rule order carries meaning on the lexical side that it does not carry on the syntactic side.** The engine matches word rules that carry logic in the order in which it finds them, and sorts pattern-only word rules by longest pattern first, so a declaration has to control that order. Quietly reordering a complex word rule relative to a simple one would change what the reader accepts, silently. A synthetic token rule is exempt, because the engine never attempts to match it, so its position is inert. Productions carry no equivalent ordering constraint from the engine itself. Their disambiguation, when a language needs it, is a separate concern, precedence and associativity, which this domain leaves absent rather than stubbed. Composition of grammars is a filter over already-ordered catalogues and never a re-sort.

At read time the domain also operates on the raw text, or the lexeme stream, supplied to the reader. It produces whatever structured result the declaration's own actions choose to build. There is no required shape: a number, a list, a structure the language owns, or a generic tree node are all legitimate. A result that did not ask to be a tree is not wrapped as one.

## 5. The behaviors

### 5.1 Declaring a language

*Turn a declared language into validated entries ready for translation.*

A declarer states the three catalogues. Each token rule is simple, complex, or synthetic according to what it states. Each production is simple or complex. A grammar states its identity, its ordered parents, its start symbol, and, if it wants them, its skip characters and its layout profile. A grammar is checked only for its own shape. Whether its parents exist, whether they form a loop, and whether its start symbol names a production all require the catalogues together, so they belong to the edits that change a grammar (5.3) and not to a grammar taken alone. A layout profile requires its indent and dedent names. Its level width has a default of four.

The declaration is kept in a stored form that preserves the order of every catalogue, and it is read back whole.

**Agnostic or variable:** agnostic along the declared-language axis, since accepting any language's vocabulary and grammar is the point. Variable only in how strictly a particular way of writing a declaration is validated.

### 5.2 Editing the catalogues

*Changing a declared language one entry at a time.*

**Intended:** a user can edit the catalogues one entry at a time, under the integrity rules in 5.3. The rules this section and 5.3 describe are agreed. Today the logic for these edits exists and keeps those rules, but none of it is offered to a user: the features a user can run are reading text as lexemes and reading it as a parsed result, and the only other thing a user can do with a language is declare its catalogues whole. Listing the catalogues is used inside those two reads and is not offered on its own either. Each paragraph below states what an edit does and which rule it keeps, so that what a user is given has one agreed meaning.

**Reading.** Every grammar, every token rule, and every production can be listed in declared order, with no filtering and no collapsing of names. One token rule can be read by name and grammar, and a pair that is not there is a failure and not an empty answer. Every alternative of one production name in one grammar can be read together. Today the logic lists every grammar but cannot read one on its own. **Intended:** one grammar can be read on its own by its identity.

**Grammars.** A grammar can be added with an identity, a start symbol, and parents. Its start symbol can be replaced. Its parent list can be replaced whole. It can be removed. Each edit leaves the grammar's other facts as they were. Today a grammar's skip characters and layout profile can be declared with the catalogue but cannot be written by an edit. **Intended:** skip characters and a layout profile can be given when a grammar is added, and each can be set or cleared on an existing grammar by its own edit that leaves the start symbol, the parents, and the other fact unchanged. Setting a layout profile replaces the whole profile. Because these facts belong to the grammar alone, no check against the other catalogues is needed.

**Token rules.** A token rule can be added, simple or complex according to whether an action is stated. It can be renamed within its grammar, reassigned to another grammar, given a new pattern, given a new action if it is complex, and removed. A simple rule has no action to replace, so replacing one is refused. The new pattern is stored as text and is not checked as a pattern until the rule is translated. Removing a rule that is not there is not a failure. Today a synthetic token rule can be declared with the catalogue but cannot be added by an edit. **Intended:** a token rule that states neither a pattern nor an action is added as a synthetic token rule. A synthetic token rule cannot gain a pattern in place. **Intended:** giving it one is refused as a specific failure of the domain. Today, giving a synthetic rule a pattern fails with an unlabeled error that is not a domain failure. The way to give a synthetic rule a pattern is to remove it and add it again.

**Productions.** A production alternative can be added, simple or complex, and the same name may be added again in the same grammar when its specification differs. An alternative can be given a new specification, given a new action if it is complex, renamed, reassigned to another grammar, and removed. Removing an alternative that is not there is a failure. Changing the specification or the action does not ask whether a grammar's start symbol still resolves. Renaming, reassigning, and removing do (5.3).

No edit changes the kind of a rule. A simple rule does not become a complex rule, and a synthetic rule does not become a simple rule, by editing.

**Agnostic or variable:** agnostic. The edits are the same for every language. The entries they act on differ for each.

### 5.3 Keeping the catalogues honest

*The integrity rules every edit keeps.*

**Intended:** these rules are agreed for every edit a user can make. Today the logic that carries out an edit keeps them, and no user can reach that logic yet (5.2).

- **No duplicate identities.** A grammar identity is unique. A token rule name is unique within its grammar, though the same name may appear in different grammars. A production alternative is unique by name, grammar, and specification. Renaming or reassigning a rule onto an identity that is already taken is refused. Renaming or reassigning a rule onto its own current identity is not a duplicate.
- **No missing parent.** Every parent a grammar lists must be a declared grammar, both when the grammar is added and when its parents are replaced.
- **No loop of parents.** A grammar's parents may not lead back to the grammar itself, directly or through other grammars. The check considers the candidate parent list, not the parents currently stored.
- **No unresolved start symbol.** A grammar's start symbol must name a production in its effective rule set, own or inherited, when the grammar is added, when its start symbol is replaced, and when its parents are replaced. Productions that already name a grammar that is about to be added count toward resolving its start symbol.
- **No removal that unseats a start symbol.** Renaming, reassigning, or removing a production alternative must leave every declared grammar's start symbol still resolving, including the start symbols of dialects that inherit the production. A failed check leaves the catalogue untouched.
- **No removal of a grammar still in use.** A grammar cannot be removed while another grammar lists it as a parent or while any token rule or production still belongs to it. Removing a grammar that is not there is not a failure.

Today a rule may name a grammar that is not declared, so a language can be declared rules first and grammar last. Today removing or renaming a token rule is not checked against the productions that name it, and a language that is left without a word its productions need is found when a reader is assembled, not when the edit is made. Both are collected as open questions in 8.3.

**Agnostic or variable:** agnostic. The rules are the same for every language.

### 5.4 Translating a declared rule

*Turn one declared rule into the literal form the engine's conventions require.*

A simple token rule is close to an identity: its pattern becomes the value the engine expects directly. A complex token rule, and any production, becomes a callable whose documentation text carries the declared pattern or specification and whose body runs the declared action. A pattern that is not a valid pattern is refused when a complex token rule is translated, and the failure names the rule. Before an action is compiled, action shorthand in it is rewritten from the rewrite table, longer spellings first, and the named factories are made available, so a declaration can name a tree node or its own types without importing them. An action that cannot be compiled is refused and the failure names the rule. A simple production is turned into a pass-through of its single part and is never wrapped as a tree. A simple production whose specification does not name exactly one part is refused, and the failure names the rule. A synthetic token rule is translated to nothing at all: no value and no callable, only the bare name it already contributed to the list of word names.

This is the step where a declarer's intent becomes something that satisfies a third-party convention, and the step most exposed to the engine's own constraints from Section 4.

**Agnostic or variable:** this is where the rule-complexity axis lives, including a synthetic token rule's exemption from it. Translation must stay agnostic to the ordering constraint of the lexical side, to which language declared the rule, and to which factories that language named.

### 5.5 Assembling a reader

*Turn a complete set of translated rules into a reader for one grammar.*

First the effective rule set is resolved. The target grammar's ancestry is walked from the most fundamental parent to the target grammar itself, the flat catalogues are filtered to those grammars, and, on the lexical side, a same-named word rule contributed by a less precedent grammar is dropped. Productions that share a name are alternatives, and all of them survive. A parent that is not declared contributes nothing. Selection keeps the declared order of each catalogue and never re-sorts it.

Then completeness is satisfied, with the full list of word names, synthetic names included, and the translated rules are handed to the engine. The engine stays behind a boundary this domain owns, so nothing above assembly depends on it directly. Assembling a reader for a grammar that is not declared fails before anything is built. A failure of the engine to accept a rule is reported with the grammar and the cause.

A grammar's own facts are not part of the ancestry walk. Its start symbol, its skip characters, and its layout profile are read directly off the target grammar, and a dialect that wants its parent's skip characters or layout profile repeats them. Skip characters are installed once, as given, beside the translated rules. A layout profile is not installed into the engine at all, because it configures the filter that runs after the engine has finished (5.7).

**Skip characters today.** A grammar that declares skip characters has exactly those characters passed over before any rule is tried. A grammar that declares none passes over nothing, so a language whose text contains spaces must declare a rule for whitespace, typically a complex token rule whose action returns nothing so that the word is dropped. **Intended:** a grammar that declares no skip characters passes over spaces, tabs, carriage returns, and line feeds by default. A grammar that declares skip characters replaces the default entirely, so declaring an empty string skips nothing. A language that treats line breaks as words must declare its own skip characters without the line break, because a character that is skipped is never offered to a word rule.

**Order of word rules today.** The engine decides the order in which it tries word rules that carry logic. The order a declarer wrote them in is not guaranteed to be that order. A language whose complex word rules overlap, such as one rule for a short word and another for a longer word that begins with it, can read differently from how it was declared. **Intended:** complex token rules match in the order they were declared, as selected for the grammar, whatever order the engine would have chosen. Pattern-only rules are unchanged and are still sorted by the engine, longest pattern first.

**Agnostic or variable:** agnostic along the declared-language and rule-complexity axes, because by this step every rule already looks like a plain engine-shaped function or value. Variable along the composition axis, because which rules are in the set is a property of the target grammar and its parents.

### 5.6 Reading text

*Run a reader against a piece of text and hand back a structured result.*

Reading has two shapes. A parse-driven read runs the assembled sentence recognizer over the assembled word recognizer, beginning at the grammar's start symbol. The result is whatever the declaration's own actions constructed along the way, in any shape, or a recognition failure. A lexeme-only read runs the word recognizer to the end of the text and hands back the recognized lexemes directly, with no sentence recognizer and no declared sentence action involved at all.

Each lexeme carries the name of the rule that recognized it, a payload, and a line and a position. The payload is not coerced: it is the matched text, unless an action assigned a different value, such as a number. A line is counted only as a rule's action counts it, so a language that needs lines, as a layout profile does, declares a line-break word whose action advances the line count (8.3).

A lexeme-only read gains one step when the grammar declared a layout profile, described in 5.7. A parse-driven read from text does not pass through the layout filter. Today a language read through a layout profile is therefore read in two steps: shape the words first, then parse the shaped lexemes (5.8).

A recognition failure names the grammar. Today, for a character no word rule recognizes, it also carries the line and position of that character and the text from that character to the end of the input. For a sentence that does not fit, it carries the word in hand, with its line and position, but a failure at the end of the input names only the grammar and no place. **Intended:** a lexical failure carries the single character that was not recognized, and a parse failure at the end of the input names a place too. An action that fails while it runs is reported with the grammar and, when it can be told, the rule whose action failed, and keeps the original cause. A grammar that is not declared fails before anything is read.

**Agnostic or variable:** agnostic to all four axes. Reading text looks identical no matter which language was declared, how its rules were shaped, or which grammars were composed.

### 5.7 Shaping a lexeme stream by layout

*Give a stream of recognized words the block structure its grammar's profile describes.*

The layout filter walks the lexeme stream once, in order, and reshapes it using only what the grammar's profile names. It tracks how many delimiters are open at each point of the walk: an opening delimiter name deepens it, a closing delimiter name lowers it and never below zero, and a name listed as both is an opening. While a delimiter is open, a line break is dropped from the output when the profile asks for it, which is the default. A block-introducing name arms a pending block. For the first lexeme of each new line that is not itself a line break and is not a closing delimiter, and only while no delimiter is open (an opening delimiter counts as open for its own line), the filter compares that lexeme's column with the column it last tracked and injects indent or dedent lexemes ahead of it. An injected lexeme carries the line and position of the lexeme it precedes and an absent payload. At the end of the stream it injects the dedents for the levels still open, attributed to the last lexeme, or to line one, position zero, if the stream is empty. A profile declared on an empty read is still applied. The filter never re-matches text and never consults the engine again. It reads the original text only to measure columns. A grammar with no layout profile is read exactly as it would be without a filter.

An indent is authorized only by a pending block-introducing name: an unauthorized deeper column does not open a level. A lower column always injects dedents and leaves a pending block as it was.

**Today.** The column of a lexeme counts every character as one, a tab included. A deeper column after a block-introducing name injects exactly one indent, however much deeper it is. A shallower column injects one dedent for each whole level width of difference. The count of indents and the count of dedents are therefore not guaranteed to balance. For example, a block indented by two levels at once opens with one indent and closes with two dedents, a block indented by a tab opens with one indent and never closes, and a block indented by less than one level width opens and never closes. The level width has a default of four and is not required to be positive.

**Intended:** indentation is counted in whole levels. A level is the column divided by the level width, rounded down, and the level width is a positive whole number. A literal tab counts as one level width when a column is measured, and every other character counts as one. Entering one or more levels injects one indent for each level entered. Leaving one or more levels, including levels still open when the stream ends, injects one dedent for each level left. A column change that does not cross a level boundary injects nothing, and a block opened by less than one level width does not open a level. Counts therefore balance: every indent is closed by a dedent.

**Agnostic or variable:** agnostic. One filter runs for every language. Variable only in what each grammar's own profile names, which already-recognized names stand for blocks, delimiters, and line breaks, and the width of a level.

### 5.8 Reading a recognized lexeme stream

*Parse words that have already been recognized, without reading text again.*

A parse can be driven from a lexeme stream in place of text. Exactly one of the two must be supplied. Giving both, or neither, is refused as invalid input, and the failure says which. When a stream is supplied, no word recognizer is built or run and no layout filter is applied: the stream is parsed exactly as given, so a stream that was shaped by the layout filter, or built by hand, parses as it stands. The word names the sentence recognizer accepts are the names of the grammar's effective word rules, synthetic names included, so a stream may carry injected indent and dedent lexemes that no pattern could match. Lexeme payloads are passed on without coercion. The same start symbol, the same actions, the same result, and the same failures are reported as for a parse of text. A lexeme whose name no production can use is a parse failure that names its line and position.

Today a lexeme stream can be parsed only by a program that drives the reader directly. The features a user runs are the way a declared language is normally read, and today the feature that parses accepts text for a parse and not a lexeme stream: a parse asked for with a lexeme stream and no text fails because the text is missing. **Intended:** that feature accepts text or a lexeme stream, exactly one. Today both features also accept an optional table of additions to the action shorthand, which are merged over the default rewrite table and used when the rules are translated.

**Agnostic or variable:** agnostic. Parsing from lexemes looks identical for every language. What varies is which lexemes a grammar's rules can accept.

### 5.9 Rendering a result

*Turn a finished result into readable text, on request.*

Rendering is a flag on a read and not a second read. When it is off or absent, the result is returned as the very same value it was. When it is on, a result that is already text is returned unchanged, a generic tree node draws itself, and every other value, including a tree that belongs to the language, uses its ordinary text form and is never walked. A generic tree node draws as an indented outline: its kind on a line, its value, if present, on the following line, and each child beneath it, in order, one level deeper. Line positions are not shown. Rendering a result and rendering the same result again give the same text. Rendering changes nothing and stores nothing.

**Agnostic or variable:** agnostic to the language. Variable only in whether a result is a generic tree node, which a language chooses when its actions build one.

### 5.10 Failures that say what happened

*Every refusal or failure is reported as what it is.*

The domain reports a failure of its own kind for each cause, and keeps the original cause beside it where there is one.

- **For a catalogue edit, intended as something a user can reach:** the entry already exists, the entry was not found, a grammar was not found, a parent was not found, the parents would loop, the start symbol does not resolve, a grammar is still in use, and an action is not supported for a simple rule. **Intended:** a pattern is not supported for a synthetic rule.
- **For translation:** the pattern is not valid, and the action could not be compiled. Both name the rule.
- **For assembly:** the reader could not be built, and the failure names the grammar and the cause.
- **For reading:** a lexical failure, a parse failure, an action that failed while it ran, and a parse that was given both or neither of text and lexemes.

A problem with the declaration is never mistaken for a problem with the text being read, and a problem is never swallowed.

**Agnostic or variable:** agnostic. The kinds of failure are the same for every language.

## 6. How the behaviors compose

Declare, translate, and assemble run once per target grammar and produce a reusable reader. Read then runs once per piece of text or lexeme stream, arbitrarily many times, without repeating declaration or translation. Edit changes the catalogues those steps start from, and renders nothing and reads nothing.

```mermaid
flowchart LR
    DECL([Declared language]) --> D[Declare]
    ED[Edit the catalogues] --> DECL
    D --> T[Translate each rule]
    T --> A[Assemble for one grammar]
    A --> R([Reader])
    R --> LEX[Read lexemes]
    LEX --> SH[Shape by layout]
    SH --> PS[Parse from lexemes]
    R --> PT[Parse text]
    PS --> OUT([Result or failure])
    PT --> OUT
    OUT --> REN[Render on request]
```

- **Declare and edit.** The catalogues are declared whole and then changed one entry at a time, always under the integrity rules.
- **Translate and assemble.** Each selected rule is translated by complexity, then a reader is assembled for one grammar from its effective rule set.
- **Read.** A parse of text reads once and returns a result. A lexeme-only read returns words, shaped by the grammar's layout profile when one is declared.
- **Read from words.** Shaped words, or any recognized stream, are parsed without reading text again.
- **Render.** A finished result is drawn as text only when asked.

Composition, which rules are in force, happens at assembly and not at declaration and not at translation. Translation is handed an already-selected, already-ordered list and has no opinion on how the list was chosen. Reading has no opinion on what the actions built. Rendering has no opinion on how the result was read.

## 7. Relationships and cross-boundary rules

### 7.1 Containment

A declared language holds three catalogues. A grammar does not own its rules. A rule names its grammar. A grammar names its parents and its start symbol and carries its own facts. That independence is what makes composition a filter and not a walk through containers, and it keeps the complexity axis from being entangled with the composition axis.

### 7.2 What attaches to a grammar

The start symbol, the skip characters, and the layout profile attach to the grammar itself. They are scalar facts the grammar carries about itself, not rules the grammar contains. They are read once at assembly for the start symbol and the skip characters, and once per lexeme-only read for the layout profile. They are never filtered or composed the way a rule catalogue is. A dialect that wants its parent's skip characters or layout profile repeats them.

### 7.3 Rules that keep references honest

- A grammar's parents must be declared grammars, and may not loop back to it.
- A grammar's start symbol must name a production in its effective rule set.
- A grammar still named by another grammar's parents, or by any rule, cannot be removed.
- A production alternative cannot be removed, renamed, or moved if doing so leaves a declared grammar's start symbol unresolved.
- A reader can be assembled only for a declared grammar, and only from a complete set of word names.
- A layout profile names word names that already exist or are synthetic. It does not itself create them.
- A parse from a lexeme stream can use only the word names the grammar's effective word rules provide.

### 7.4 What does not cross a boundary

The engine's conventions do not cross into the declaration. A declarer never writes the engine's own naming, documentation-text, or ordering conventions, and the domain never asks the engine to recognize more than it already can. What a language's words and sentences mean does not cross either. The meaning of a result, and what should be done with it, belongs to whoever consumes it.

Action shorthand is a rewrite applied to a fragment of action source before the fragment is compiled. It is not a second language and it is not resolved at read time.

## 8. The agnostic core and the variable edge

### 8.1 Built once

- The shape of the journey: declare, translate, assemble, read, with edit and render alongside.
- The integrity rules for editing.
- Reading text against an already-assembled reader, and parsing from a recognized lexeme stream.
- Reader assembly, once rules have been translated.
- The rule-complexity branch in translation, as a mechanism: simple, complex, and synthetic token rules are always translated by the same three paths, the synthetic path being a deliberate no-op beyond registering a name.
- The rewrite-table mechanism: one mapping, applied the same way for every language.
- The optional generic tree node, as a type, and the rendering of a result.
- The layout filter, when a grammar declares a profile: one stateless transform, applied the same way for every language.

### 8.2 Varies per language

- The token rule and production catalogues: which words and sentence patterns exist at all.
- Which individual rules are simple, complex, or synthetic, and what a complex rule's action actually does.
- Which grammars exist, which parents each extends, and which start symbol a reader begins from.
- Whether any grammar declares skip characters or a layout profile, which already-recognized names a profile points at as block, delimiter, or line-break names, and the width of a level.
- Whatever structured result a language's actions choose to build. There is no required shape. A language that owns a tree names its own factories as extra rows of the rewrite table.
- Which rewrite-table rows a language adds beyond the default.

### 8.3 Entanglements, honestly stated

- **Lexical order is real for the engine and easy to lose in a declaration.** A stored declaration has no inherent order guarantee the way a hand-written sequence of functions does. Treating the catalogues as ordered lists, and treating composition as a filter and not a re-sort, is the mitigation. Today the order of complex word rules is still the engine's, not the declared one (5.5), and the failure mode is a misread word, not a translation error. The intended declared order closes this.
- **A rule's action is executable logic supplied by the declarer.** The boundary between declaring a language and bringing in arbitrary code is thin by construction. That is a property of the domain and not a defect to fix. Failures must name the rule, and they must not pretend the action was data.
- **Action shorthand is a token rewrite, not a language.** A spelling is replaced in the action source before compilation, and a string that happens to contain the same characters is rewritten too. Growing a parser for actions would entangle what a language's actions mean with the translation that must stay language-agnostic.
- **Skipped characters never reach a word rule.** A language that wants line breaks as words, as most layout-sensitive languages do, must declare skip characters of its own that leave the line break out. Under the intended default whitespace skipping, forgetting this silently removes the line breaks the layout profile depends on.
- **Layout depends on lines being counted.** The engine does not count lines on its own. The line of a lexeme advances only when a line-break word's action advances it, and the layout filter compares line counts to find the start of a new line. If the line breaks are skipped, or the line-break word does not advance the count, every lexeme stays on line one and nothing is injected. If there is no line-break word and line breaks are not skipped, reading stops at the first line break with a lexical failure. Layout therefore needs a line-break word that advances the line count, and skip characters that leave the line break alone.
- **Layout and parsing are separate steps.** The layout filter runs on a lexeme-only read. A parse of text does not run it, so a layout-sensitive language is read by shaping words first and parsing them second.
- **Open: rules that name grammars that are not declared.** Today a rule may be added to, or moved to, a grammar that is not declared, so a language can be built rules first. Whether the edits should require the grammar to exist is not settled.
- **Open: word rules that productions still need.** Today a word rule can be removed or renamed even when productions name it, and the gap is found only when a reader is assembled. Whether the edit should refuse is not settled.
- **Open: the kind of a rule is fixed by its edits.** Changing a simple rule into a complex rule, or a synthetic rule into a simple rule, takes a removal and a new addition. Whether an in-place change of kind is wanted is not settled.

## 9. Boundaries

### 9.1 Inside the domain

- Declaring a language's vocabulary, grammar, and composition as three ordered catalogues.
- Editing grammars, token rules, and productions one entry at a time, as intended for users: adding, reading, listing, renaming, reassigning to another grammar, changing a pattern, specification, or action, and removing, under the integrity rules.
- Translating each declared rule into the engine's required shape, including compiling an action and rewriting any shorthand it contains.
- Selecting a grammar's effective rule set and assembling a working reader.
- Reading text as lexemes or as a parsed result, with recognition failures that name where reading stopped.
- Shaping a recognized lexeme stream by a grammar's own layout profile.
- Parsing from a recognized lexeme stream.
- Rendering a result as text on request, and offering, without requiring, a generic tree node a language may build.
- Skip characters a grammar declares.
- With the agreed refinements marked **intended**: catalogue editing and its integrity rules offered to users; complex token rules matching in declared order; default whitespace skipping; indentation counted in whole levels; parsing a lexeme stream through the feature a user runs; writing a grammar's skip characters and layout profile and reading one grammar on its own; adding a synthetic token rule by an edit; and recognition failures that carry only the unrecognized character and a place for a sentence that ends too soon.

### 9.2 Outside the domain

- **What a language's words and sentences mean, and what should be done with a result** - owned entirely by whoever authors the declaration and consumes the output. A language that already has a tree keeps that tree.
- **The engine's own recognition behavior** - owned by the engine. This domain translates and assembles. It does not reimplement or alter what the engine can recognize.
- **Precedence and associativity** - absent on purpose. A language that needs them is a different question for the domain, not a quiet addition.
- **A general-purpose language for actions** - not part of the domain. An action is ordinary executable logic supplied by the declarer.
- **Application composition unrelated to reading a language** - owned by the framework this component is built on, which this domain does not extend.

## 10. Where this leads

The directions that have been settled are marked **intended** where they are described: catalogue editing and its integrity rules offered to users (5.2 and 5.3); complex token rules matching in declared order and default whitespace skipping (5.5); indentation counted in whole levels (5.7); parsing a lexeme stream through the feature a user runs (5.8); writing a grammar's skip characters and layout profile and reading one grammar (5.2); and adding a synthetic token rule by an edit (5.2). The items below are directions the analysis implies. None of them is agreed.

1. **Rules and grammars that do not exist yet** - whether an edit should require the grammar a rule names to be declared, or keep allowing a language to be built rules first (5.2, 5.3). Proposal: keep allowing rules first, since adding a token rule or a production does not check today that its grammar is declared.
2. **Word rules that productions still need** - whether removing or renaming a word rule should be refused while a production in the same effective rule set names it, or left to be found when a reader is assembled (5.3). Proposal: defer this until a user-facing editing surface exists, and until "names" is defined across alternatives and dialects.
3. **Changing the kind of a rule in place** - whether a simple rule may become a complex rule, or a synthetic rule a simple one, without removing and adding it again (5.2). Proposal: keep kind change absent, so a change of kind stays a removal and an addition.
4. **Layout and parsing from text** - whether a parse of text should use a grammar's layout profile on its own, or whether the two steps should stay separate and be joined only through a lexeme stream (5.6, 5.7, 5.8). Proposal: keep lexing and parsing as two separate steps.
5. **The drawing of a leaf** - whether a generic tree node's value is shown on its own line beneath its kind, as it is today, or on the same line as its kind (5.9). Proposal: keep today's drawing, with the value on its own line beneath the kind.
6. **Precedence and associativity** - left absent until a declared language genuinely cannot be expressed without them. Adding them later is additive. Stubbing them now would pretend the domain has an opinion it does not. Proposal: precedence and associativity stay absent.
