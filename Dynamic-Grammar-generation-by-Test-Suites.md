One of Mate's most powerful capabilities is the ability to **derive a grammar automatically from existing objects**. Instead of writing a grammar definition by hand, you can provide Mate with a concrete object instance, and it will infer the structural grammar that describes that object and its entire reachable graph.

## Motivation

Writing grammars manually is precise but can be tedious for complex systems with many interconnected types. Consider a domain model with dozens of classes, each with multiple typed fields — maintaining the grammar definition in sync with the evolving code becomes a maintenance burden.

Dynamic grammar generation solves this by **introspecting actual objects** to discover their structure:

- What class is this object?
- What instance variables does it have?
- What are the runtime types of those variables?
- If a variable holds a collection, what types are its elements?
- If a variable holds a composite object, what is its structure recursively?

## How It Works

### From a Single Object

Given a concrete object, Mate can infer the grammar by introspecting its class and instance variable values:

```smalltalk
person := MatePerson new age: (MateAge new value: 42).
```

From this single object, Mate can infer:

```
MatePerson -> { age: MateAge }
MateAge -> { value: SmallInteger }
```

The inference process works recursively:

1. **Start with the root object** — inspect its class (`MatePerson`) and its instance variables
2. **For each instance variable** — determine the field name (`age`) and the runtime type of the value (`MateAge`)
3. **If the value is a composite object** — recurse into it, creating a new type declaration for its class
4. **If the value is a built-in type** — use the built-in declaration (e.g., `SmallInteger`, `ByteString`)
5. **If the value is a collection** — infer the element type from the collection's contents and create an array declaration

### Handling Multiple Objects

When multiple objects of the same type are available, Mate can build a richer grammar by observing the **union of structures** across all instances:

```smalltalk
player1 := Player new characterClass: Warrior new.
player2 := Player new characterClass: Rogue new.
player3 := Player new characterClass: Mage new.
```

From these three objects, Mate can infer that `characterClass` accepts multiple types:

```
Player -> {
  characterClass: Warrior | Rogue | Mage
}
```

A single object would only reveal one option (e.g., `characterClass: Warrior`). Multiple objects allow Mate to discover the **full set of alternatives** through union type inference.

### Union Type Discovery

The key insight is that the same field may hold different types across different instances. By collecting all observed types for each field, Mate constructs union types:

| Instance | Field | Observed Type |
|---|---|---|
| player1 | characterClass | Warrior |
| player2 | characterClass | Rogue |
| player3 | characterClass | Mage |
| | **Inferred** | **Warrior \| Rogue \| Mage** |

### Collection Analysis

For array fields, Mate inspects the collection elements:

```smalltalk
element := BlElement new.
element children: (BlChildrenArray new array: { BlElement new. BlElement new }).
```

From this, Mate infers:
- The field holds a collection
- The element type is `BlElement`  
- The observed size provides initial bounds

Multiple objects with varying collection sizes help refine the size constraints.

### Constraint Inference

While dynamic grammar generation can identify types and structures, **numeric constraints** (like `between: 0 and: 99` or `greaterThan: 0`) cannot be reliably inferred from a finite set of objects. These constraints typically need to be added manually or through statistical analysis of the observed value distributions.

## Limitations

Dynamic grammar generation from objects has several important limitations:

1. **Incomplete union coverage** — If a union type has 5 possible options but the input objects only exercise 3, the inferred grammar will be incomplete
2. **No constraint inference** — Numeric bounds and validation rules cannot be determined from examples alone
3. **Self-references are not detected** — Cyclic relationships (like `parent` references) require domain knowledge to identify
4. **Single-path bias** — A field that always holds the same type across all inputs will be inferred as a simple type, even if it could accept alternatives
5. **Reference vs. ownership ambiguity** — The inference cannot distinguish between a field that *owns* an object vs. one that *references* a shared object

## Relationship to Other Mate Operations

Dynamic grammar generation connects to the other Mate operations as follows:

```
Objects → [Grammar Generation] → Grammar → [Fuzzing] → New Objects
                                         → [Parsing] → Derivation Trees
                                         → [Validation] → Pass/Fail
```

Once a grammar is inferred from existing objects, it can be used for:
- **Fuzzing** — generating new, structurally valid instances
- **Parsing** — decomposing objects into derivation trees
- **Validation** — checking that new objects conform to the discovered structure
- **Writing** — serializing the grammar to the Mate language format (via `MateWriter`)
