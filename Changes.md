ceylon.ast 1.3.1-SNAPSHOT

Changes from the previous version (1.3.0):

- `ceylon.ast`’s goal has shifted:
  `ceylon.ast` now aims to support all programs accepted by the typechecker,
  including ones that are not covered by the specification.
  See #123.
- Assignment operations can now have any `Expression`
  on the right-hand side, not just `AssigningExpression`s.
  This has always been supported by the typechecker,
  but `ceylon.ast` did not previously support it
  due to a misunderstanding of the specification.
  See #121.