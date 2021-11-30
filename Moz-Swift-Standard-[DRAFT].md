# Overview 

This document outlines the guidelines that Mozilla follows for Swift based development. It is a living document, and will change over time. One thing to point out before diving into the particulars: it should be understood that you should never make your code less readable simply out of fear that some programs might not handle the code correctly. If that should happen, the underlying assumption should be that those programs are faulty and must be updated.

**It is our understanding that in software development, code is read more that it is written, and therefore, a style-guide's mission is to ensure and increase the readability and the clarity of written code.**

# Mozilla Swift Style Guide

## Source File Basics

### File Names

* The name of a source file should reflect the primary entity found in that file, regardless of what type of entity it is. So a file containing a single type `MyType` is named `MyType.swift`
* A file containing a type MyType along with some top-level helper functions/types should also be named `MyType.swift` because the top-level helpers are not the primary entity.
* A file that adds a single extension to a type `MyType` that adds protocol conformance (to, say) `MyProtocol` is named `MyType+MyProtocol.swift`.
* A file that adds multiple extensions to a type `MyType` that add conformances, nested types, or other functionality to a type can be named more generally, as long as it is prefixed with `MyType+` (for example, (`MyType+Additions.swift`)
* A file containing related declarations that are not otherwise scoped under a common type or namespace (such as a collection of global mathematical functions) can be named descriptively; for example, Math.swift.

### File Encoding

* Source files are encoded in UTF-8.

### Special Escape Sequences

* For any character that has a special escape sequence (\t, \n, \r, \", \', \\, and \0), that sequence should be used rather than its equivalent Unicode (e.g., \u{000a}) escape sequence.

### Invisible Characters and Modifiers

* Invisible characters (ie. the zero width space, other control characters that **do not affect** the graphical representation of a string) should always be written as Unicode escape sequences for clarity.
* Control characters, combining characters, and variation selectors that **do affect** the graphical representation of a string are not escaped when they are attached to a character or characters that they modify. If such a Unicode scalar is present in isolation or is otherwise not modifying another character in the same string, it is written as a Unicode escape sequence.
* The strings below are well-formed because the umlauts and variation selectors associate with neighboring characters in the string. The second example is in fact composed of five Unicode scalars, but they are unescaped because the specific combination is rendered as a single character.

```swift
✅ let size = "Übergröße"
✅ let shrug = "🤷🏿‍️"
```

In the example below, the umlaut and variation selector are in strings by themselves, so they are escaped.

```swift 
✅ let diaeresis = "\u{0308}"
✅ let skinToneType6 = "\u{1F3FF}"
```

If the umlaut were included in the string literally, it would combine with the preceding quotation mark, impairing readability. Likewise, while most systems may render a standalone skin tone modifier as a block graphic, the example below is still forbidden because it is a modifier that is not modifying a character in the same string.


```swift
⛔ let diaeresis = "̈"
⛔ let skinToneType6 = "🏿"
```

### String Literals

Unicode escape sequences (\u{????}) and literal code points (for example, Ü) outside the 7-bit ASCII range are never mixed in the same string.

More specifically, string literals are either:

* composed of a combination of Unicode code points written literally and/or single character escape sequences (such as \t, but not \u{????}), or
* composed of 7-bit ASCII with any number of Unicode escape sequences and/or other escape sequences.

The following example is correct because \n is allowed to be present among other Unicode code points.

```swift
✅ let size = "Übergröße\n"
```

The following example is allowed because it follows the rules above, but it is not preferred because the text is harder to read and understand compared to the string above.

```swift
✅ let size = "\u{00DC}bergr\u{00F6}\u{00DF}e\n"
```

The example below is forbidden because it mixes code points outside the 7-bit ASCII range in both literal form and in escaped form.

```swift
⛔ let size = "Übergr\u{00F6}\u{00DF}e\n"
```

## Source File Structure

### File Comments

Comments describing the contents of a source file are optional. They are discouraged for files that contain only a single abstraction (such as a class declaration) — in those cases, the documentation comment on the abstraction itself should be sufficient (and sufficiently clear) and a file comment is only present if it provides additional useful information. File comments are allowed for files that contain multiple abstractions in order to document that grouping as a whole.

### Import Statements

* A source file imports exactly the top-level modules that it needs; nothing more and nothing less.
* If a source file uses definitions from both UIKit and Foundation, it imports both explicitly; it does not rely on the fact that some Apple frameworks transitively import others as an implementation detail.

* Imports of whole modules are preferred to imports of individual declarations or submodules.
  * There is no automated tooling to resolve/organize imports.
  * Existing automated tooling (such as Xcode’s migrator) are less likely to work well on code that imports individual members because they are considered corner cases.
  * The prevailing style in Swift (based on official examples and community code) is to import entire modules.

Imports of individual declarations are permitted when importing the whole module would otherwise pollute the global namespace with top-level definitions (such as C interfaces). Use your best judgment in these situations.

Imports of submodules are permitted if the submodule exports functionality that is not available when importing the top-level module. For example, UIKit.UIGestureRecognizerSubclass must be imported explicitly to expose the methods that allow client code to subclass UIGestureRecognizer—those are not visible by importing UIKit alone.

Import statements are not line-wrapped.

Import statements are the first non-comment tokens in a source file. They are grouped in the following fashion, with the imports in each group ordered lexicographically and with exactly one blank line between each group:

    Module/submodule imports not under test
    Individual declaration imports (class, enum, func, struct, var)
    Modules imported with @testable (only present in test sources)

import CoreLocation
import MyThirdPartyModule
import SpriteKit
import UIKit

import func Darwin.C.isatty

@testable import MyModuleUnderTest



# Acknowledgements

Inspiration for v1.0 of this document has come from various Swift style guides, including:
- [Ray Wenderlich Swift Style Guide](https://github.com/raywenderlich/swift-style-guide)
- [Google Swift Style Guide](https://google.github.io/swift/)
- [Air BnB Swift Style Guide](https://github.com/airbnb/swift)