# Roadmap

## v0.1

(unordered)

 * Transferring data from C++ to Qit (action .collect())
 * Test refactoring (needs previous point)
 * Function definition in files
 * New types
   * Mapping
   * Algebraic type
      * Generator for algebraic types
   * Sequence
   * Powerset
   * Enum
 * Derived type - singleton
 * Transformations
    * Filter
    * flatMap
    * reduce
 * System generations (Axioms + Rules)
 * Examples:
   * Rubik dice
   * MU https://en.wikipedia.org/wiki/MU_puzzle
   * Equivalence level for pushdown systems (yeah!)
   * Grammers (??)
 * Type checking: Throw an error for following situations:

```python
    p = Product("p")
    q = Product("p")
    # Error: Same name

    f = Function.takes(p).returns(Int())
    Range(10).map(f)
    # Error: Incomatible types
```

## v0.2

 * Shared memory paralelization