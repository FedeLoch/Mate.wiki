Mate's fuzzing engine generates random, **grammar-conforming** object graphs. Given a grammar and a root type, the `MateGenerator` traverses the type declarations and produces a valid object instance, respecting all type constraints, array bounds, union choices, and self-referential relationships.

## Basic Usage

```smalltalk
grammar := MatePlayerGrammar new.
player := grammar gen: Player.

player name.            "=> 'xyz123' (random ByteString)"
player characterClass.  "=> a Warrior (randomly chosen from Warrior | Rogue | Mage)"
player level.           "=> 47 (random SmallInteger between 0 and 99)"
```

Under the hood, `grammar gen: Player` delegates to `MateGenerator >> gen:type`, which:

1. Looks up the `MateInstDecl` for `Player` in the grammar
2. Calls `visit:from:constraint:` on that declaration, dispatching to the generator
3. The generator recursively visits each field declaration, building the derivation tree and the object graph simultaneously

## Generation Process

The generator implements the visitor methods as follows:

### Instance Declarations (`visitInstanceDeclaration:from:`)

For a composite type like `Player`:

1. Create a new context (incrementing depth, tracking the path)
2. Create a `MateOGInstanceNode` for this type
3. For each instance variable declaration, recursively visit it to produce a child derivation node
4. Add each child as an edge on the node
5. Instantiate the actual Pharo object by setting its instance variables from the edges
6. Process self-references (if any) to wire up cyclic relationships

### Instance Variable Declarations (`visitInstVarDecl:from:`)

For a field like `characterClass: Warrior | Rogue | Mage`:

1. If the type is a union (`MateOptionalType`), choose one option using `chooseOneTypeFrom:` (which uses UCT-based selection with reward history)
2. Look up the chosen type's declaration in the grammar
3. Recursively visit that declaration to produce the value

### Array Declarations (`visitArrayDecl:from:`)

For a field like `array: { type: [ BlElement ], sizeBetween: 0 and: 10 }`:

1. Check if the derivation depth exceeds `maxDerivationHeight` — if so, produce an empty array (size 0) to terminate recursion
2. Otherwise, pick a random size within the declared bounds
3. Generate that many elements of the declared element type
4. Collect results into an array

### OneOf Declarations (`visitOneOfDecl:from:`)

For a field like `orientation: { oneOf: { #top . #right . #left . #bottom } }`:

1. Select one option from the fixed set using UCT-based selection
2. Return the chosen literal value (symbol, etc.)

### Built-in Declarations (`visitBuiltinDeclaration:from:constraint:`)

For leaf types like `SmallInteger`, `ByteString`, `Boolean`:

1. Delegate to the corresponding built-in generator (e.g., `MateSmallIntegerGenerator`)
2. If there is a constraint (e.g., `between: 0 and: 99`), pass it to the generator
3. The generator produces a random value within the constraint bounds

### Reference Declarations (`visitInstRefDecl:from:`)

For back-references like `parent: { refType: BlElement }`:

1. Create a node with a `nil` instance — the actual reference is wired up later by the parent's self-reference mechanism

## Depth Control

To prevent infinite recursion in recursive grammars (e.g., `BlElement` → `BlChildrenArray` → `BlElement` → ...), the generator tracks the derivation depth via `MateContext >> level`. When `level >= maxDerivationHeight` (default: 12), arrays are generated with size 0, effectively terminating the recursion.

```smalltalk
generator := grammar generator.
generator maxDerivationHeight: 5.  "Limit tree depth"
```

## Self-References

Self-references handle cyclic object graphs. For example, in the Bloc grammar, each `BlElement` has a `parent` field that should point back to its containing element:

```smalltalk
BlElement -> {
  children: BlChildrenArray,
  parent: { refType: BlElement },
  selfReferences: { children.array[ .parent ] }
}
```

After generating all fields, the generator walks each self-reference path:
- `children` → navigate to the `children` field
- `.array` → navigate to the `array` field  
- `[ .parent ]` → for each element in the array, set its `parent` field to the current `BlElement` instance

This ensures the generated object graph has proper cyclic relationships.

## Reward-Guided Generation

After generating and evaluating an object graph, you can feed the result back to the grammar to influence future generations:

```smalltalk
grammar := MatePlayerGrammar new.
derivation := grammar generator gen: Player from: MateContext new.
player := derivation instance.

"Evaluate the quality of the generated player"
quality := evaluatePlayer(player).

"Back-propagate the feedback"
grammar backpropagate: derivation improvement: quality.

"Future generations will favor choices that led to high-quality players"
nextPlayer := grammar gen: Player.
```

This feedback loop implements a Monte Carlo Tree Search (MCTS)-inspired strategy where:
- Each grammar production rule (union type choice, oneOf selection) maintains visit counts and accumulated rewards
- The UCT formula balances exploration of new options with exploitation of known-good ones
- Over many iterations, the generator converges toward producing higher-quality object graphs according to the given metric
