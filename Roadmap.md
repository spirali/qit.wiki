# Roadmap

## v0.1

(unordered)

 * <del>Transferring data from C++ to Qit (action .collect())</del> DONE
 * <del>Test refactoring (needs previous point)</del> DONE
 * <del>Function definition in files</del> DONE
 * <del>Range(from, to, step)</del> DONE
 * <del>Replace rand()%x with std::uniform_int_distribution</del> DONE
 * <del>Iterator in iterators</del> DONE
 * <del>Generator from function</del> DONE
 * Context for extern functions
 * qint - unified integer type
 * iterate(show_progress=True)
 * New types
   * Mapping
      * <del>Iterator</del> DONE
      * Generator
      * Size
   * IMapping
   * <del>Algebraic type</del> DONE
      * Generator for algebraic types
   * <del>Sequence</del> DONE
   * Powerset
   * <del>Enum</del> DONE
 * <del>values</del> DONE
 * Transformations
    * <del>filter</del> DONE
    * flatMap
    * <del>reduce</del> DONE
    * drop
    * takeWhile
    * dropWhile
 * <del>System generators (Axioms + Rules)</del> DONE
 * Examples:
   * Rubik dice
   * MU https://en.wikipedia.org/wiki/MU_puzzle
   * Equivalence level for pushdown systems (yeah!)
   * Grammers (??)
   * Parity games

## v0.2
 * Stabilize and document Python API
 * Error handling
 * Richer "System" interface
 * Command line interface
 * Automatic C++ compiler detection
 * Type checking: Throw an error for following situations:
 * Readable repr() for types

```python
    p = Product("p")
    q = Product("p")
    # Error: Same name

    f = Function.takes(p).returns(Int())
    Range(10).map(f)
    # Error: Incompatible types
```

## v0.3
 * Shared memory parallel run
 * Migrate .travis.yml from legacy infrastructure
 * Test more compilers than just g++-4.9 in Travis CL
