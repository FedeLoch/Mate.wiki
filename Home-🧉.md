# Welcome to the Mate Wiki! 🧉

Mate is a powerful tool for defining object structures and generating synthetic object graphs in Pharo. Whether you are building complex domain models, testing system resilience with fuzzed data, or exploring linguistic representations of software, Mate provides the foundation you need.

## Getting Started

```Smalltalk
Metacello new
    baseline: 'Mate';
    repository: 'github://FedeLoch/Mate:main';
    onConflictUseIncoming;
    load.
```

If you're new to Mate, start [here](https://github.com/FedeLoch/Mate/wiki/Mate-Language).

## Core Documentation

Explore the technical details of how Mate works:
- **[How Mate Works](https://github.com/FedeLoch/Mate/wiki/How-Mate-Works)**: Deep dive into the generator, parser, and derivation trees.
- **[Derivation Model](https://github.com/FedeLoch/Mate/wiki/Derivation-Model)**: Understanding how objects are derived and instantiated.
- **[Fuzzing](https://github.com/FedeLoch/Mate/wiki/Fuzzing)**: How Mate learns to generate "better" objects over time.

## Examples

See Mate in action with examples:
- **[Grammar Examples](https://github.com/FedeLoch/Mate/wiki/Grammar-Examples)**: From simple Person objects to complex Bloc layouts.

## Advanced Features

- **[Object Graph Type Validation](https://github.com/FedeLoch/Mate/wiki/Object-Graph-Type-Validation)**
- **[Dynamic Grammar Generation](https://github.com/FedeLoch/Mate/wiki/Dynamic-Grammar-generation-by-Test-Suites)**

---

> [!TIP]
> Need help? Feel free to open an issue or contribute to the project on [GitHub](https://github.com/FedeLoch/Mate).
