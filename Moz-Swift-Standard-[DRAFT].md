# Source File Basics
### File Names

* The name of a source file should reflect the primary entity found in that file, regardless of what type of entity it is. So a file containing a single type `MyType` is named `MyType.swift`
* A file containing a type MyType along with some top-level helper functions/types should also be named `MyType.swift` because the top-level helpers are not the primary entity.
* A file that adds a single extension to a type `MyType` that adds protocol conformance (to, say) `MyProtocol` is named `MyType+MyProtocol.swift`.
* A file that adds multiple extensions to a type `MyType` that add conformances, nested types, or other functionality to a type can be named more generally, as long as it is prefixed with `MyType+` (for example, (`MyType+Additions.swift`)
* A file containing related declarations that are not otherwise scoped under a common type or namespace (such as a collection of global mathematical functions) can be named descriptively; for example, Math.swift.

### File Encoding

* Source files are encoded in UTF-8.