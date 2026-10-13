# Mate in 10 Minutes: Object Graph Grammars for Pharo

Most fuzzers generate bytes or strings. Pharo programs, however, work with **objects**: a `BlElement` with children that point back to their parent, a `Player` whose level must stay between 0 and 99, a model where some fields may be `nil` and others never are.

**Mate** is a small language and toolkit for describing those object graphs. From one description you can:

- **generate** valid objects, as many as you want, for testing and fuzzing;
- **guide** generation with feedback, so it explores the shapes that matter;
- **validate** existing objects against the description;
- **infer** a description from real objects or from your test suite;
- **visualize** how generation explored the grammar.

This guide walks through each use with small examples.

---

## 1. Installing

```smalltalk
Metacello new
    baseline: 'Mate';
    repository: 'github://FedeLoch/Mate:main';
    onConflictUseIncoming;
    load.
```

This loads the `Mate` package. The paper experiments, together with Moose and Ume, live in a separate group:

```smalltalk
Metacello new
    baseline: 'Mate';
    repository: 'github://FedeLoch/Mate:main';
    onConflictUseIncoming;
    load: 'experiments'.
```

---

## 2. Your first grammar

Suppose we have a small game model:

```smalltalk
Object << #Player
    slots: { #name . #characterClass . #level . #missingExperienceForNextLevel };
    package: 'MyGame'.
```

`characterClass` holds a `Warrior`, a `Rogue` or a `Mage`.

A Mate grammar says which classes each field may hold and which values are acceptable:

```smalltalk
Player -> {
  name: ByteString,
  characterClass: Warrior | Rogue | Mage,
  level: { type: SmallInteger, between: 0 and: 99 },
  missingExperienceForNextLevel: { type: SmallInteger, greaterThan: 0 }
}
```

Read it as: *a `Player` has a `name` that is a string, a `characterClass` that is one of three classes, a `level` from 0 to 99, and a strictly positive amount of missing experience.*

To use it, subclass `MateOGGrammar` and return the description from `defineObjectGraph`:

```smalltalk
MateOGGrammar << #PlayerGrammar
    package: 'MyGame'.

PlayerGrammar >> defineObjectGraph [
    ^ 'Player -> {
        name: ByteString,
