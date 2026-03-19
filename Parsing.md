Mate's parser takes an **existing object** and produces a **derivation tree** that represents how that object conforms to the grammar. Parsing is the inverse of fuzzing: instead of generating a random object from the grammar, it decomposes an existing object into its grammar-aligned structure.

## Basic Usage

```smalltalk
grammar := MatePersonGrammar new.
person := MatePerson new age: (MateAge new value: 42).

derivation := grammar parse: person.
derivation instance.        "=> the same person object"
derivation declaration type. "=> MatePerson"
```

The parser produces a `MateOGInstanceNode` for the `Person`, with child edges for each field:

```
  MateOGInstanceNode (MatePerson)
     └── 'age' → MateOGInstanceNode (MateAge)
                    └── 'value' → MateOGBuiltInNode (SmallInteger, 42)
```

## Parsing Process

The `MateParser` is a `MateGrammarVisitor` that implements the same visitor interface as the generator, but instead of creating objects, it **reads** them:

### Entry Point (`parse:`)

```smalltalk
grammar parse: anObject
```

1. Wraps the object in a `MateParsingContext` (which tracks the current object being parsed)
2. Looks up the declaration for the object's class
3. Dispatches to `visit:from:constraint:` on that declaration

### Instance Declarations (`visitInstanceDeclaration:from:`)

For a composite type like `Player`:

1. **Validate** that the object is an instance of the declared type
2. Create a child context for each instance variable
3. For each declared field, extract the field value via `instVarNamed:` from the actual object
4. Recursively parse each field value against its declared type
5. Add each parsed result as an edge on the derivation node

```smalltalk
"For each field declaration:"
specificContext := childContext copy.
specificContext object: (instance instVarNamed: instVarDecl name).
edge := instVarDecl visit: self from: specificContext constraint: nil.
node addEdge: edge at: instVarDecl name.
```

### Instance Variable Declarations (`visitInstVarDecl:from:`)

For a field like `characterClass: Warrior | Rogue | Mage`:

1. Get the actual value from the context
2. **Validate** that the value's class is accepted by the declaration: if the type is a union, check that the class is one of the union's options; otherwise, it checks an exact type match
3. Look up the value's class in the grammar and parse it recursively

### Array Declarations (`visitArrayDecl:from:`)

For an array field:

1. **Validate** that the value is a collection
2. **Validate** that the collection's size falls within the declared bounds (`minSize` to `maxSize`)
3. Parse each element against the declared element type

### OneOf Declarations (`visitOneOfDecl:from:`)

For a oneOf field:

1. **Validate** that the value is one of the declared options (e.g., `#top`, `#right`, `#left`, `#bottom`)
2. Return a `MateOGBuiltInNode` wrapping the value

### Built-in Declarations (`visitBuiltinDeclaration:from:constraint:`)

For leaf types:

1. **Validate** that the value is an instance of the declared built-in type (via `isKindOf:`)
2. Return a `MateOGBuiltInNode` wrapping the value

### Reference Declarations (`visitInstRefDecl:from:`)

For back-references:

1. If the value is `nil`, return a nil node (references may be absent)
2. Otherwise, **validate** that the value is an instance of the declared reference type
3. Return a node wrapping the reference (without recursing into it, to avoid infinite loops)

## Parsing Context

The `MateParsingContext` extends `MateContext` with an `object` field that holds the current object being parsed. As the parser descends into fields, it creates new contexts with the field value as the current object:

```smalltalk
"Navigate into a field:"
specificContext := childContext copy.
specificContext object: (instance instVarNamed: fieldName).
```

## Example: Parsing a Player

```smalltalk
grammar := MatePlayerGrammar new.
player := Player new
  name: 'Aragorn';
  characterClass: Warrior new;
  level: 42;
  missingExperienceForNextLevel: 100.

derivation := grammar parse: player.
```

The resulting derivation tree:

```
MateOGInstanceNode (Player, player)
├── 'name' → MateOGBuiltInNode (ByteString, 'Aragorn')
├── 'characterClass' → MateOGInstanceNode (Warrior, aWarrior)
├── 'level' → MateOGBuiltInNode (SmallInteger, 42)
└── 'missingExperienceForNextLevel' → MateOGBuiltInNode (SmallInteger, 100)
```

## Round-Trip: Generate → Parse

A key property of Mate is that **parsing a generated object always succeeds** and produces a derivation tree whose instance is the original object:

```smalltalk
grammar := MatePersonGrammar new.
person := grammar gen: MatePerson.

derivation := grammar parse: person.
derivation instance = person. "=> true"
```

This round-trip property is verified by the `MateParserTest` subclasses (e.g., `PersonParserTest >> testGivenAGeneratedPersonItCanGiveTheGrammarDerivation`).
