ceylon.ast 1.3.2-SNAPSHOT

Changes from the previous version (1.3.1):

- Module descriptors have received an update.
  A new node type, `ModuleSpecifier`, has been added,
  representing the specification grammar rule of the same name.
  A `ModuleDescriptor` and a `ModuleImport` can each have one
  (replacing a `ModuleImport`’s `repositoryType` member).
  The `RepositoryType` has been renamed to just `Repository`
  to match the specification
  (which did not exist when `RepositoryType` was added),
  and aliases `Artifact`, `ModuleName` and `Module` have been added.
  See #128, #129 and #133.
- `Assertion` now has a `StringLiteral|StringTemplate? message`
  instead of `Annotations annotations`, defaulting to `null`.
  See #131.
- An incorrect example in the `MemberMeta` documentation
  has been removed.
  See #130.