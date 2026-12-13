# Domain Vision Statement - Tiferet Ly

**Status:** Draft - **Domain:** Declared Small Languages
**Companion:** docs/core-domain-distillation.md

## The bet: a small language's rules should be declared, not hand-wired into code

Most tools that read a made-up language, such as a configuration format, a command syntax, or a tiny scripting dialect, are built by hand. A programmer writes one function for every word the language recognizes and one function for every sentence pattern it accepts, scattered across a file that only grows as the language grows. The rules of the language and the code that enforces them become the same thing, so changing what the language accepts means finding and editing code that already works. Nobody can say, without reading all of it, what the language actually allows.

This domain takes the opposite bet. A small language is described as data: the words it is built from, the patterns those words may form, and the dialects that build on one another. A small, well-tested piece of machinery turns that description into a working reader. The reading itself is not reinvented. It rests on an established Lex/Yacc engine that already recognizes words and sentence patterns reliably, and this domain lets that engine's rules be declared instead of hand-written the way the engine normally expects.

## What this domain makes real

**A small language is declared once, in three catalogues, and read on demand.** The three catalogues are grammars, token rules, and productions. A grammar names a language or one of its dialects, the dialects it builds on, and the sentence pattern a reader starts from. A token rule says how one kind of word is recognized. A production says how words and other sentences combine into a larger sentence. From those three catalogues a reader is assembled for any one grammar, and text written in that language is read either as a stream of recognized words, called lexemes, or as a parsed result of whatever shape the language chooses. A parsed result can be drawn as readable text when asked. Today a user declares the catalogues whole and reads text. It is **intended** that the catalogues can also be read, listed, and edited one entry at a time, and that the edits keep the language sound. A few further refinements are marked **intended** below.

## What we get for it

### Add a word or a sentence pattern without touching what already works

Because a language's rules live in catalogues rather than in a growing file of functions, adding a keyword or a new way of writing a sentence is a change to a catalogue and not a new function inserted into shared code. Today a user changes a catalogue by editing the declaration as a whole. It is **intended** that a user can also add, rename, move, or remove one entry on its own, without touching the entries that came before.

### One place that says, exactly, what a language accepts

Every word and every sentence pattern is catalogued the same way, so the question "what is this language allowed to contain" is answered by the catalogue itself. Nothing has to be reconstructed by reading a module of similarly named functions.

### Dialects that build on dialects

A grammar may extend one or more other grammars. A dialect declares only what is new or different, and reads as the whole of its ancestors plus itself. When a dialect declares a word its ancestor also declares, its own word wins. Sentence patterns that share a name are alternatives, so a dialect can add a new way to write a sentence without removing the old one. The rules stay flat and each one names the single grammar it belongs to, so composing dialects never means nesting one language's rules inside another's.

### Complexity stays where it is earned

Most words and sentence patterns are simple to recognize and need no special handling, so a simple rule stays a one-line declaration. Some need a small piece of logic that runs when they match, such as turning matched text into a number or building a piece of the result, so a complex rule carries that logic beside its pattern. And some words are not in the text at all. They are structural signals a reader adds on its own, such as where a block begins or ends, so a synthetic token rule is only a name, with no pattern, that a sentence pattern is allowed to use. Each of the three kinds is kept apart, so a rule never carries weight that only another kind needs.

### Structure from layout, when a language wants it

Some languages mark blocks by indentation or by delimiters rather than by words. A grammar may declare a layout profile: which words open a block, which words pair up as opening and closing delimiters, which word is a line break, and what to call the indent and dedent words a reader adds. A single generic filter reshapes the recognized words accordingly, adding indents and dedents as the indentation changes and dropping line breaks inside open delimiters. It never re-reads the text. A grammar with no layout profile reads exactly as it would without the filter. Today a block of any depth opens with one indent and levels are counted loosely from the column. It is **intended** that indentation be counted in whole levels, one indent for every level entered and one dedent for every level left, with a tab counting as one level width.

### Whitespace without ceremony

A grammar may declare the literal characters a reader passes over before it tries any rule. Today a grammar that declares none skips nothing, so a language must declare its own whitespace rule to read text with spaces in it. It is **intended** that a grammar that declares no skip characters skip spaces, tabs, carriage returns, and line breaks by default, so the common case needs no whitespace rule at all, while a grammar that declares its own skip characters keeps full control.

### A tree is available, never required

Some languages want the reader to hand back a tree of recognized sentences. Some want a number or a list. The domain offers one small, generic tree node a declaration can name with a short spelling. A language that already has its own tree keeps it, and a language that wants no tree never mentions one. When a result is asked for as readable text, a generic tree draws itself as an indented outline, a plain text is returned as it is, and anything else uses its ordinary text form.

### Reading words, reading sentences, or reading sentences from words

Text can be read as lexemes only: the words recognized, each with the line and position where it was found, and with a layout profile applied when the grammar declared one. Text can be read as a parsed result in one pass. And a stream of already-recognized lexemes, such as one produced by a layout filter or built by hand, can be parsed directly with no second reading of the text. Today the third way is available only to a program that drives the reader directly. It is **intended** that the feature a user runs to parse accept either text or a lexeme stream, exactly one, so a layout-sensitive language can be read by shaping words first and parsing them second.

### Editing a language safely

The catalogues are meant to be edited, not only authored once. Today the logic for editing exists and keeps the rules below, but no user can reach it. It is **intended** that a user can edit a language entry by entry, and these edits and their rules are agreed. A grammar may be added, given a new start, given new parents, or removed. A rule may be added, renamed, moved to another grammar, given a new pattern, specification, or action, or removed. The edits keep the language honest: no two entries share an identity, a grammar's parents must exist and may not form a loop, a grammar's start must name a sentence pattern it can actually reach, and a grammar that is still in use cannot be removed. Even that editing logic does not yet write a grammar's skip characters or layout profile, fetch a grammar on its own, or add a synthetic token rule. It is **intended** that all three be possible.

### Failures that say where

A word that no rule recognizes, a sentence that does not fit, a rule the engine rejects, an action that fails while it runs, and an edit that would break the language are each reported as what they are, with the grammar, the rule, and the line and position where they happened.

## The core of the work

Every language read through this domain goes through the same journey:

> **Declare** the words, sentence patterns, and dialects as data -> **translate** each declared rule into the exact form the engine requires -> **assemble** a reader for one grammar -> **read** text and hand back a structured result, drawn as text when asked.

The translation is the one piece of real engineering at the center. The engine expects its rules written in a particular, sometimes unforgiving, way, and the person declaring a language should never have to know those conventions by heart. The domain holds that knowledge on their behalf and produces exactly what the engine expects, every time. So the shape underneath everything is **one translator, any declared language**: the machinery is built once, and what varies from one use to the next is only what has been declared to it. Editing sits beside that journey. It changes the catalogues the journey starts from and never changes the journey.

## What it deliberately does not do

It does not invent a new way of matching words or sentence patterns, and it does not change what the underlying engine is capable of recognizing. It exposes that engine's own rules as something declared instead of hand-written. It does not compete with or replace the engine.

It does not decide what a recognized sentence means, and it does not require the result to be a tree. It offers a generic tree for languages that want one and do not already have their own. It does not wrap a result that did not ask to be a tree, and it does not take over the tree of a language that already owns one. Whatever should be done with a result once it is produced belongs to whoever declared the language and consumes the output.

It has no opinion about which language is being declared. Whether the language is a tiny command syntax, a data format, or a dialect built for a single one-off tool is a decision made entirely by whoever writes the declaration. It does not carry a general-purpose language of its own for the logic inside a rule: a rule's action is ordinary executable logic that the declarer supplies, and the short spellings that name a tree node are a convenience for naming, not a second language. And it does not settle which reading of an ambiguous sentence pattern is the right one, because it carries no precedence or associativity of its own. A language is expected to be layered so that its sentence patterns are not ambiguous, and if a language ever genuinely cannot be, that would be a new direction for the domain and not a quiet addition.
