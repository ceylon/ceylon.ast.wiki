ceylon.ast 1.2.1

Changes from the previous version (1.2.0):

- Support for value constructors, forgotten in 1.2.0, was added.
  The node type previously called `ConstructorDefinition` was renamed to `CallableConstructorDefinition`
  (and its `ceylon.ast.create` function accordingly),
  and a new type `ValueConstructorDefinition` (including a `ceylon.ast.create` function),
  as well as a new supertype `ConstructorDefinition`, were added.
  See #102.

- When adding conditional, let, and object expressions for 1.2.0,
  I did not realize that they could also appear within operations:
  
  > The expression ... is parsed with precedence just higher than the `||` operator,
  > and just lower than the `then` and `else` operators, that is,
  > between the layers 3 and 4 defined in §6.8.1 Operator precedence.
  
  To rectify this, a new precedence alias `StructureExpression` has been inserted
  between `ThenElseExpression` and `DisjoiningExpression`.
  This also required that `BinaryOperation` and `Operation` were slightly relaxed,
  now allowing any `Expression` as children rather than just `ValueExpression`s.
  See #104.

- `switch` cases can contain certain expressions that, grammatically, are qualified expressions:
  
      switch (thing)
      case (package.someObject) {}
      case (SomeClass.valueConstructor) {}
  
  This was not previously supported in `ceylon.ast`;
  to fix this, a `MatchCase` may now also contain `QualifiedExpression`s.
  See #103.


- There are now two sets of methods to access a node’s additional information:
  `get`, `put`, and `remove` offer more type information,
  while `getObject`, `set`, and `delete` can be slightly faster.
  (`set` already existed; `getObject` and `delete` are new.)
  For those that use additional information *very* extensively
  and absolutely need it to perform the best possible,
  there is also a new, untyped field `data` that can be directly set or gotten.
  Don’t use it.
  See #108.

- `Visitor` no longer satisfies `WideningTransformer<Anything>`;
  instead, it’s an independent, unparameterized interface.
  This was done for performance reason.
  This should have no effect on your code, unless you actually utilized this (mostly theoretical) connection.
  See #109.

- Various bugfixes and minor changes.
  See #105, #106, #107, #110.