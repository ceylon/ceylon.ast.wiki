ceylon.ast 1.3.1-SNAPSHOT

Changes from the previous version (1.3.0):

- Assignment operations can now have any `Expression`
  on the right-hand side, not just `AssigningExpression`s.
  This has always been supported by the typechecker,
  but `ceylon.ast` did not previously support it
  due to a misunderstanding of the specification.