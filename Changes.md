ceylon.ast 1.3.0

Changes from the previous version (1.2.2):

- Support for repository types (aka namespaces) has been added.
  `ModuleImport` gained a new optional parameter `repositoryType`
  of type `RepositoryType?` (a new alias for `LIdentifier`).
  See 4aa9051.
- The type of `KeySubscript.key` has been widened from `AddingExpression`
  to `Expression`. Only `SpanOperation` and `MeasureOperation` are not
  permitted as children.
  See #118.
- The type of `ExtensionOrConstruction.qualifier` has been widened
  from `BaseType|PackageQualifier|Super?` to `SimpleType|PackageQualifier|Super?`,
  and the type of `Extension.qualifier` has been widened
  from `PackageQualifier|Super?` to `PackageQualifier|Super|SimpleType?`.
  See #117.
- The `Identifier` conversion from RedHat AST to ceylon.ast did not accept
  identifiers with no token. As the typechecker sometimes adds such
  identifiers to the AST (desugaring), they are now supported.
  See #114, #115.
- New build targets `test-tap`, `test-jvm-tap` and `test-js-tap` can be
  used to obtain Test Anything Protocol reports for the tests
  (written to files `test-jvm.tap` and `test-js.tap`).
- The RedHat AST gained a new node type `ParExpression` for grouped expressions
  (instead of just an `Expression` with start and end token),
  so `ceylon.ast.redhat` learned to convert to/from this new type.
  See ceylon/ceylon#6247, 593d167.
- The size of the `ceylon.ast.redhat` CAR file has been drastically reduced.
  See a2fd9d8.