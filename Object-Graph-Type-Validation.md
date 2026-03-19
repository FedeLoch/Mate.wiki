Mate performs **structural type validation** of object graphs against a grammar. Validation is embedded into the parsing process: when the parser encounters a mismatch between an object's actual structure and the grammar's expected structure, it raises an error with a descriptive message.

## How Validation Works

Validation is not a separate operation — it is a by-product of **parsing**. When you call `grammar parse: anObject`, the parser walks the object graph and checks every type, field, array size, and literal value against the grammar. If the object conforms, you get a derivation tree back. If not, an error is raised.

```smalltalk
grammar := MatePersonGrammar new.

"Valid object → succeeds"
person := MatePerson new age: (MateAge new value: 42).
grammar parse: person. "=> MateOGInstanceNode"

"Invalid object → raises error"
grammar parse: Player new. "=> Error: 'Expected instance of MatePerson but got Player'"
```

## Validation Rules

The parser enforces the following rules at each level of the object graph:

### 1. Type Matching

For every instance declaration, the parser checks that the object is an instance of the expected class:

```smalltalk
(instance isKindOf: decl type) ifFalse: [
  self error: 'Expected instance of ', decl type name, ' but got ', instance class name.
]
```

**Example:**

```smalltalk
grammar := MatePersonGrammar new.
grammar parse: 42. "=> Error: No declaration found for SmallInteger"
grammar parse: Player new. "=> Error: Expected instance of MatePerson but got Player"
```

### 2. Union Type Validation

For fields with union types (e.g., `Warrior | Rogue | Mage`), the parser checks that the value's class is one of the accepted types using `acceptType:`:

```smalltalk
(instVarDecl acceptType: type) ifFalse: [
  self error: 'Expected an instance of ', instVarDecl types asString, 
    ' in field ', instVarDecl name, ' but it was ', type name
]
```

**Example:**

```smalltalk
"Valid: characterClass is a Warrior"
player := Player new characterClass: Warrior new. "=> OK"

"Invalid: characterClass is a Player (not in the union)"
player := Player new characterClass: Player new. 
grammar parse: player. "=> Error: Expected an instance of {Warrior, Rogue, Mage} in field characterClass but it was Player"
```

### 3. Array Size Validation

For array fields, the parser checks both that the value is a collection and that it is within the declared size bounds:

```smalltalk
(array isCollection) ifFalse: [ 
  self error: 'Expected collection in field ', decl name, ' but got ', array class name 
].

(decl acceptSize: array size) ifFalse: [
  self error: 'Array size ', array size asString, 
    ' not between ', decl minSize asString, ' and ', decl maxSize asString.
]
```

**Example:** For `{ type: [ BlElement ], sizeBetween: 0 and: 10 }`, an array of 11 elements would fail validation.

### 4. OneOf Validation

For oneOf fields, the parser checks that the value is one of the declared options:

```smalltalk
(decl acceptOption: instance) ifFalse: [
  self error: 'Expected one option of ', decl options asString, ' but got ', instance asString.
]
```

**Example:** For `{ oneOf: { #top . #right . #left . #bottom } }`, passing `#diagonal` would fail.

### 5. Built-in Type Validation

For built-in types, the parser checks `isKindOf:`:

```smalltalk
(instance isKindOf: decl type) ifFalse: [
  self error: 'Expected instance of ', decl type name, ' but got ', instance class name.
]
```

**Example:** If a field expects `SmallInteger` but receives a `ByteString`, validation fails.

### 6. Reference Validation

For reference fields (`{ refType: BlElement }`), the parser checks that the value is either `nil` (references may be unset) or an instance of the declared type:

```smalltalk
instance ifNil: [ ^ self nilNode: decl from: context ].
(instance isKindOf: decl type) ifFalse: [
  self error: 'Expected reference to ', decl type name, ' but got ', instance class name.
]
```

## Validation Summary Table

| Aspect | Declaration Type | What is Checked |
|---|---|---|
| Class type | `MateInstDecl` | `instance isKindOf: declaredType` |
| Union membership | `MateInstVarDecl` (with `MateOptionalType`) | Value's class is one of the union options |
| Array size | `MateInstArrayVarDecl` | `minSize <= size <= maxSize` |
| Array element types | `MateInstArrayVarDecl` | Each element parsed against `elementType` |
| Literal options | `MateInstOneOfVarDecl` | Value is in the declared option set |
| Built-in types | `MateBuiltInDecl` | `instance isKindOf: builtInType` |
| References | `MateInstRefVarDecl` | `nil` or `isKindOf: refType` |

## Validation as a Testing Strategy

Mate's validation can be used as a lightweight structural contract checker. By parsing an object against a grammar, you verify that:

1. The object has the expected class hierarchy
2. All fields contain values of the declared types
3. Collections respect their size constraints
4. Enum-like fields contain only valid options
5. Reference fields point to objects of the correct type (or are nil)

This makes Mate useful beyond fuzzing — it can serve as a **type validation layer** for runtime structural checks on object graphs.
