# Source File Basics

### File Names

* The name of a source file should reflect the primary entity found in that file, regardless of what type of entity it is. So a file containing a single type `MyType` is named `MyType.swift`
* A file containing a type MyType along with some top-level helper functions/types should also be named `MyType.swift` because the top-level helpers are not the primary entity.
* A file that adds a single extension to a type `MyType` that adds protocol conformance (to, say) `MyProtocol` is named `MyType+MyProtocol.swift`.
* A file that adds multiple extensions to a type `MyType` that add conformances, nested types, or other functionality to a type can be named more generally, as long as it is prefixed with `MyType+` (for example, (`MyType+Additions.swift`)
* A file containing related declarations that are not otherwise scoped under a common type or namespace (such as a collection of global mathematical functions) can be named descriptively; for example, Math.swift.

### File Encoding

* Source files are encoded in UTF-8.

### Special Escape Sequences

For any character that has a special escape sequence (\t, \n, \r, \", \', \\, and \0), that sequence should be used rather than its equivalent Unicode (e.g., \u{000a}) escape sequence.

### Invisible Characters and Modifiers

Invisible characters (ie. the zero width space, other control characters that *do not affect* the graphical representation of a string) should always be written as Unicode escape sequences for clarity.

Control characters, combining characters, and variation selectors that *do affect* the graphical representation of a string are not escaped when they are attached to a character or characters that they modify. If such a Unicode scalar is present in isolation or is otherwise not modifying another character in the same string, it is written as a Unicode escape sequence.

The strings below are well-formed because the umlauts and variation selectors associate with neighboring characters in the string. The second example is in fact composed of five Unicode scalars, but they are unescaped because the specific combination is rendered as a single character.

```
Should do:
let size = "Übergröße"
let shrug = "🤷🏿‍️"
```

In the example below, the umlaut and variation selector are in strings by themselves, so they are escaped.

```
Should do:
let diaeresis = "\u{0308}"
let skinToneType6 = "\u{1F3FF}"
```

If the umlaut were included in the string literally, it would combine with the preceding quotation mark, impairing readability. Likewise, while most systems may render a standalone skin tone modifier as a block graphic, the example below is still forbidden because it is a modifier that is not modifying a character in the same string.

```
Should not do:
let diaeresis = "̈"
let skinToneType6 = "🏿"
```