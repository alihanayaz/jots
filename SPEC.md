# JOTS v1.0

**Just Obvious Text Signals**

JOTS is a small set of plain-text signals for notes, typed in Markdown or written by hand. A signal records the weight of a statement, the confidence in it, an open action, or a comment on it.

JOTS only marks statements. Capturing, storing, organizing, linking and reviewing notes are out of scope.

Version 1.0, 2026-12-30. The sections Signals and Rules define JOTS, and a change to them gets a new version number. The other sections are informative.

## Objectives

- The same signals with the same meanings on a screen and on paper.
- Fast enough for notes taken live, precise enough for notes taken with time.
- Practical in languages that use the Latin alphabet.
- Readable as raw text.
- Harmless in Markdown viewers. No plugin is needed.
- Easy to find: with one search per signal in files, by eye on paper.

## Signals

| Type | Signal | Meaning |
|---|---|---|
| Weight | `!!` | Important |
| Weight | `!!!` | Very important |
| Confidence | `??` | Doubtful: the whole statement |
| Confidence | `(?)` or `(? source)` | Doubtful: the word or phrase before it |
| Confidence | `??+`, `(?+)` or `(?+ source)` | Checked, confirmed |
| Confidence | `??-`, `(?-)` or `(?- source)` | Checked, refuted |
| Confidence | `(+)` or `(+ reason)` | Support |
| Confidence | `(-)` or `(- reason)` | Objection |
| Action | `;;` | To research |
| Action | `;;+` | Researched |
| Comment | `(: text)` | Comment by the note-taker |

A statement is a sentence or a list item. Without a signal it is neutral: recorded, not judged. Code is not a statement, so nothing in it is a signal.

`(+)` and `(-)` are arguments for and against a statement. `??+` and `??-` are the results of a check.

Other forms, such as `???`, `;;-` and `(!)`, are not signals.

## Rules

1. **Spacing.** A space or a line break separates a signal from the text around it. Punctuation touches the word, a signal does not, as in `What is time? ;;`. Only after a closing bracket may punctuation follow directly, as in `Pythagoras (?), or his students`.
2. **Position.** Signals without brackets go at the end of the statement. Bracketed signals go right after the word, phrase or statement they refer to.
3. **Bracketed text.** Text in a bracketed signal starts after a space. It is required after `(:` and optional in the others. It stays within one paragraph. It may contain parentheses, such as `(1919)` or a Markdown link, if every one of them is closed.
4. **Combining.** Signals can be combined. The recommended order is weight, confidence, action, comment: `!! ?? ;; (: text)`. Order does not change the meaning.
5. **Closing.** A doubt or a `;;` is closed by adding the result, not by deleting or crossing out the signal: `??` becomes `??+` or `??-`, `(? source)` becomes `(?+ source)` or `(?- source)`, and `;;` becomes `;;+`.

| Correct | Incorrect |
|---|---|
| `Atlantis existed. ??` | `Atlantis existed ??.` |
| `Atlantis existed ??` | `Atlantis existed??` |
| `(- no evidence)` | `(-no evidence)` |
| `(: ask again)` | `(:)` |

## Examples

The notes follow the order of the Signals table. The last two show how signals combine.

```markdown
- Anaximander saw the Earth as floating free in space !! (: Popper admired this idea)
- _The starry heavens above me and the moral law within me_ !!! (: Kant, 1788)
- Thales gave the first mathematical proof ?? (: none of his writings survive)
- Socrates said _I know that I know nothing_ (? wording)
- Democritus taught that the world is made of atoms ??+ (: Aristotle reports it)
- Xenophanes (?+ fragment 34) held that human knowledge is only guesswork
- All swans are white ??- (: black swans live in Australia)
- _Survival of the fittest_ means that the strongest (?- the best adapted) survive
- Science began with the search for the _arche_ (+ natural causes replaced myths)
- Everything can be doubted (- the doubt itself cannot)
- Why did Greek philosophy begin in Miletus? ;;
- Who coined the word _biosphere_? ;;+ (: Eduard Suess, 1875)
- Newton explained how bodies attract each other, but not why (: _hypotheses non fingo_)
- _Apeiron_ means infinite (? or indefinite) ;;
- All things are one !! ?? ;; (: Heraclitus (fragment 50))
```

## Design Notes

**Why `(?)`.** A question mark in parentheses is already a common mark for a doubtful word.

**Why not `(!)`.** Its meaning differs between languages: irony in some, emphasis in others. Weight is therefore never bracketed.

**Why `;;` and not `>>`.** When a line is wrapped, `>>` can land at the start of the next line, where Markdown turns it into a blockquote. `;;` is safe there, and it is on the first symbol page of the iOS keyboard.

**Why comments are bracketed.** A closing bracket keeps the end of a comment visible after wrapping.

**Why signals are closed, not deleted.** Adding `+` or `-` works the same with a keyboard and a pen, and it keeps a trace of what has been checked.

**Why there is no signal for tasks.** `;;` marks something to find out, not something to do. For tasks, Markdown already has the checkbox `- [ ]`, which can also be drawn by hand.
