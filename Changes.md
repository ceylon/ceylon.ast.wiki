ceylon.ast 1.3.1-SNAPSHOT

Changes from the previous version (1.3.0):

- `ceylon.ast`’s goal has shifted:
  `ceylon.ast` now aims to support all programs accepted by the typechecker,
  including ones that are not covered by the specification.
  See #123.
- Imports no longer distinguish by case:
  `ImportAlias` and `ImportElement` are now concrete classes,
  their former `-Type-` and `-FunctionValue-` subclasses
  have been merged into the superclasses and removed.
  See #122.
- Tuple literal cases are now supported:
  A `MatchCase`’s `expressions` may now contain `Tuple`s.
  See #125.
- Nested imports are now supported:
  `Body` now has a member `Import[] imports`
  analogous to the one in `AnyCompilationUnits`.
  In the subclass constructors, it defaults to `[]`.
  See #126.
- Assignment operations can now have any `Expression`
  on the right-hand side, not just `AssigningExpression`s.
  This has always been supported by the typechecker,
  but `ceylon.ast` did not previously support it
  due to a misunderstanding of the specification.
  See #121.