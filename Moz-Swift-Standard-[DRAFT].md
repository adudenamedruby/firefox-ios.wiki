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

```swift
// This string is well-formed because the umlauts and variation selectors associate 
// with neighboring characters in the string.
✅ let size = "Übergröße"

// This example is in fact composed of five Unicode scalars, but they are unescaped
// because the specific combination is rendered as a single character.
✅ let shrug = "🤷🏿‍️"

// Here, the umlaut and variation selector are in strings by themselves, so they
// are escaped.
✅ let diaeresis = "\u{0308}"
✅ let skinToneType6 = "\u{1F3FF}"

// If the umlaut were included in the string literally, it would combine with the
// preceding quotation mark, impairing readability.
⛔ let diaeresis = "̈"

// While most systems may render a standalone skin tone modifier as a block graphic,
// the example below is still forbidden because it is a modifier that is not 
// modifying a character in the same string.
⛔ let skinToneType6 = "🏿"
```

### String Literals

* Unicode escape sequences (\u{????}) and literal code points (for example, Ü) outside the 7-bit ASCII range are never mixed in the same string.
* More specifically, string literals are either:
  * composed of a combination of Unicode code points written literally and/or single character escape sequences (such as \t, but not \u{????}), or
  * composed of 7-bit ASCII with any number of Unicode escape sequences and/or other escape sequences.

```swift
// This example is correct because `\n` is allowed to be present among 
// other Unicode code points.
✅ let size = "Übergröße\n"

//The following example is allowed because it follows the rules above, 
// but it is not preferred because the text is harder to read and understand 
// compared to the string above.
✅ let size = "\u{00DC}bergr\u{00F6}\u{00DF}e\n"

//This example is forbidden because it mixes code points outside the 7-bit ASCII range in both literal form and in escaped form.
⛔ let size = "Übergr\u{00F6}\u{00DF}e\n"
```

## Source File Structure

### File Comments

* Comments describing the contents of a source file are optional. 
* Top level file comments are discouraged for files that contain only a single abstraction (such as a class declaration) — in those cases, the documentation comment on the abstraction itself should be sufficient (and sufficiently clear) and a file comment is only present if it provides additional useful information.
* File comments are allowed for files that contain multiple abstractions in order to document that grouping as a whole.

### Import Statements

* A source file imports exactly the top-level modules that it needs; nothing more and nothing less.
* If a source file uses definitions from both UIKit and Foundation, it imports both explicitly; it does not rely on the fact that some Apple frameworks transitively import others as an implementation detail.
* Imports of whole modules are preferred to imports of individual declarations or submodules.
  * There is no automated tooling to resolve/organize imports.
  * Existing automated tooling (such as Xcode’s migrator) are less likely to work well on code that imports individual members because they are considered corner cases.
  * The prevailing style in Swift (based on official examples and community code) is to import entire modules.
* Imports of individual declarations are permitted when importing the whole module would otherwise pollute the global namespace with top-level definitions (such as C interfaces). Use your best judgment in these situations.
* Imports of submodules are permitted if the submodule exports functionality that is not available when importing the top-level module. For example, `UIKit.UIGestureRecognizerSubclass` must be imported explicitly to expose the methods that allow client code to subclass `UIGestureRecognizer` — those are not visible by importing UIKit alone.
* Import statements are not line-wrapped.
* Import statements are the first non-comment tokens in a source file. They are grouped in the following fashion, with the imports in each group ordered lexicographically and with exactly one blank line between each group:
  1. Module/submodule imports not under test
  2. Individual declaration imports (class, enum, func, struct, var)
  3. Modules imported with @testable (only present in test sources)

```swift
import CoreLocation
import MyThirdPartyModule
import SpriteKit
import UIKit

import func Darwin.C.isatty

@testable import MyModuleUnderTest
```

### Type, Variable, and Function Declarations

* In general, most source files should contain only one top-level type, especially when the type declaration is large. Exceptions are allowed when it makes sense to include multiple related types in a single file. For example,
  * A class and its delegate protocol may be defined in the same file.
  * A type and its *small* related helper types may be defined in the same file. This can be useful when using `fileprivate` to restrict certain functionality of the type and/or its helpers to only that file and not the rest of the module.
* The order of types, variables, and functions in a source file, and the order of the members of those types, can have a great effect on readability. However, there is no single correct recipe for how to do it; different files and different types may order their contents in different ways. What is important is that each file and type uses **some logical order,** which its maintainer could explain if asked. For example, new methods are not just habitually added to the end of the type, as that would yield “chronological by date added” ordering, which is not, for the purposes of reading code, a logical ordering.
* When deciding on the logical order of members, it is helpful for readers and future writers to use `// MARK:` comments to provide descriptions for that grouping. These comments are also interpreted by Xcode and provide bookmarks in the source window’s navigation bar. (Likewise, `// MARK: - `, written with a hyphen before the description, causes Xcode to insert a divider before the menu item.)

```swift
class MovieRatingViewController: UIViewController {

  // MARK: - View controller lifecycle methods

  override func viewDidLoad() {
    // ...
  }

  override func viewWillAppear(_ animated: Bool) {
    // ...
  }

  // MARK: - Movie rating manipulation methods

  @objc private func ratingStarWasTapped(_ sender: UIButton?) {
    // ...
  }
}
```
* A suggested ordering would look like:
  1. UI Elements
  2. Properties
  3. Initializers
  4. View lifecycle
  5. Methods
  6. Helper Functions

### Overloaded Declarations

* When a type has multiple initializers or subscripts, or a file/type has multiple functions with the same base name (though perhaps with different argument labels), *and* when these overloads appear in the same type or extension scope, they appear sequentially with no other code in between.

### Type Extensions

* Extensions can be used to organize functionality of a type across multiple "units." As with member order, the organizational structure/grouping you choose can have a great effect on readability; you must use some logical organizational structure that you could explain to a reviewer if asked.
* Types inheriting from some protocols (such as `UITableViewDataSource`) whose functionality can logically be defined in the same file, should have these blocks of code in an extension for easier navigation, readability, and separation of responsibility.

## General Formatting

### Column Limit

* Swift code has a column limit of 100 characters. Except as noted below, any line that would exceed this limit must be line-wrapped as described in Line-Wrapping.

Exceptions:
1. Lines where obeying the column limit is not possible without breaking a meaningful unit of text that should not be broken (for example, a long URL in a comment).
2. `import` statements.
3. Code generated by another tool.

### Braces

* In general, braces follow Kernighan and Ritchie (K&R) style for non-empty blocks with exceptions for Swift-specific constructs and rules:
  * There is no line break before the opening brace ({), unless required by application of the rules in Line-Wrapping.
  * There is a line break after the opening brace ({), except
    * in closures, where the signature of the closure is placed on the same line as the curly brace, if it fits, and a line break follows the `in` keyword.
    * where it may be omitted as described in One Statement Per Line.
    * empty blocks may be written as `{ }`.
  * There is no line break before the closing brace (}).
  * There is a line break after the closing brace (}), if and only if that brace terminates a statement or the body of a declaration. For example, an else block is written `} else {` with both braces on the same line.

### Semicolons

* Semicolons (;) are not used, either to terminate or separate statements. In other words, the only location where a semicolon may appear is inside a string literal or a comment.
```swift
    func printSum(_ a: Int, _ b: Int) {
✅      let sum = a + b
⛔      let sum = a + b;
✅      print(sum)
⛔      print(sum);
    }
```

### One Statement Per Line

* There is at most one statement per line, and each statement is followed by a line break, except when the line ends with a block that also contains zero or one statements.

```swift
guard let value = value else { return 0 }

defer { file.close() }

switch someEnum {
case .first: return 5
case .second: return 10
case .third: return 20
}

let squares = numbers.map { $0 * $0 }

var someProperty: Int {
  get { return otherObject.property }
  set { otherObject.property = newValue }
}

var someProperty: Int { return otherObject.somethingElse() }

required init?(coder aDecoder: NSCoder) { fatalError("no coder") }
```

* Wrapping the body of a single-statement block onto its own line is always allowed. Exercise best judgment when deciding whether to place a conditional statement and its body on the same line. For example, single line conditionals work well for early-return and basic cleanup tasks, but less so when the body contains a function call with significant logic. *When in doubt, write it as a multi-line statement.*

### Line Wrapping

Line-wrapping is the activity of dividing code into multiple lines that might otherwise legally occupy a single line.

For the purposes of Mozilla Swift style, many declarations (such as type declarations and function declarations) and other expressions (like function calls) can be partitioned into breakable units that are separated by unbreakable delimiting token sequences.

As an example, consider the following complex function declaration, which needs to be line-wrapped:

```swift
public func index<Elements: Collection, Element>(of element: Element, in collection: Elements) -> Elements.Index? where Elements.Element == Element, Element: Equatable {
  // ...
}
```

This declaration is split as follows (scroll horizontally if necessary to see the full example). Unbreakable token sequences are indicated in orange; breakable sequences are indicated in blue.

1: `public func index<` 2: `Elements: Collection, Element` 3: `>(` 4: `of element: Element, in collection: Elements` 5: `) ->` 6: `Elements.Index?` 7: `where` 8: `Elements.Element == Element, Element: Equatable` {...

1. The unbreakable token sequence up through the open angle bracket (<) that begins the generic argument list.
2. The breakable list of generic arguments.
3. The unbreakable token sequence (>() that separates the generic arguments from the formal arguments.
4. The breakable comma-delimited list of formal arguments.
5. The unbreakable token-sequence from the closing parenthesis ()) up through the arrow (->) that precedes the return type.
6. The breakable return type.
7. The unbreakable where keyword that begins the generic constraints list.
8. The breakable comma-delimited list of generic constraints.

Using these concepts, the cardinal rules of Mozilla Swift style for line-wrapping are:

1. If the entire declaration, statement, or expression fits on one line, then do that.
2. Comma-delimited lists are only laid out in one direction: horizontally or vertically. In other words, all elements must fit on the same line, or each element must be on its own line. A horizontally-oriented list does not contain any line breaks, even before the first element or after the last element. Except in control flow statements, a vertically-oriented list contains a line break before the first element and after each element.
3. A continuation line starting with an unbreakable token sequence is indented at the same level as the original line.
4. A continuation line that is part of a vertically-oriented comma-delimited list is indented exactly +2 from the original line.
5. When an open curly brace ({) follows a line-wrapped declaration or expression, it is on the same line as the final continuation line unless that line is indented at +2 from the original line. In that case, the brace is placed on its own line, to avoid the continuation lines from blending visually with the body of the subsequent block.

```swift
✅
    public func index<Elements: Collection, Element>(
      of element: Element,
      in collection: Elements
    ) -> Elements.Index?
    where
      Elements.Element == Element,
      Element: Equatable
    {  // GOOD.
      for current in elements {
        // ...
      }
    }

⛔    public func index<Elements: Collection, Element>(
⛔      of element: Element,
⛔      in collection: Elements
⛔    ) -> Elements.Index?
⛔    where
⛔      Elements.Element == Element,
⛔      Element: Equatable {  // AVOID.
⛔      for current in elements {
⛔        // ...
⛔      }
⛔    }
```

For declarations that contain a where clause followed by generic constraints, additional rules apply:

1. If the generic constraint list exceeds the column limit when placed on the same line as the return type, then a line break is first inserted before the where keyword and the where keyword is indented at the same level as the original line.
2. If the generic constraint list still exceeds the column limit after inserting the line break above, then the constraint list is oriented vertically with a line break after the where keyword and a line break after the final constraint.

Concrete examples of this are shown in the relevant subsections below.

This line-wrapping style ensures that the different parts of a declaration are *quickly and easily identifiable to the reader* by using indentation and line breaks, while also preserving the same indentation level for those parts throughout the file. Specifically, it prevents the zig-zag effect that would be present if the arguments are indented based on opening parentheses, as is common in other languages:

```swift
⛔
public func index<Elements: Collection, Element>(of element: Element,  // AVOID.
                                                 in collection: Elements) -> Elements.Index?
    where Elements.Element == Element, Element: Equatable {
  doSomething()
}
```

#### Function Declarations

`modifiers func name(` `formal arguments` `)` {

`modifiers func name(` `formal arguments` `) ->` `result` {

`modifiers func name<` `generic arguments` `>(` `formal arguments` `) throws ->` `result` {

`modifiers func name<` `generic arguments` `>(` `formal arguments` `) throws ->` `result` `where` `generic constraints` {

Applying the rules above from left to right gives us the following line-wrapping:

```swift
✅
public func index<Elements: Collection, Element>(
  of element: Element,
  in collection: Elements
) -> Elements.Index? where Elements.Element == Element, Element: Equatable {
  for current in elements {
    // ...
  }
}
```

Function declarations in protocols that are terminated with a closing parenthesis ()) may place the parenthesis on the same line as the final argument or on its own line.

```swift
✅
public protocol ContrivedExampleDelegate {
  func contrivedExample(
    _ contrivedExample: ContrivedExample,
    willDoSomethingTo someValue: SomeValue)
}
```

If types are complex and/or deeply nested, individual elements in the arguments/constraints lists and/or the return type may also need to be wrapped. In these rare cases, the same line-wrapping rules apply to those parts as apply to the declaration itself.

```swift
✅
public func performanceTrackingIndex<Elements: Collection, Element>(
  of element: Element,
  in collection: Elements
) -> (
  Element.Index?,
  PerformanceTrackingIndexStatistics.Timings,
  PerformanceTrackingIndexStatistics.SpaceUsed
) {
  // ...
}
```

However, typealiases or some other means are often a better way to simplify complex declarations whenever possible.

#### Type and Extension Declarations

The examples below apply equally to class, struct, enum, extension, and protocol (with the obvious exception that all but the first do not have superclasses in their inheritance list, but they are otherwise structurally similar).

`modifiers class Name` {

`modifiers class Name:` `superclass and protocols` {

`modifiers class Name<` `generic arguments` `>:` `superclass and protocols` {

`modifiers class Name<` `generic arguments` `>:` `superclass and protocols` `where` `generic constraints` {

```swift
✅
class MyClass:
  MySuperclass,
  MyProtocol,
  SomeoneElsesProtocol,
  SomeFrameworkProtocol
{
  // ...
}

class MyContainer<Element>:
  MyContainerSuperclass,
  MyContainerProtocol,
  SomeoneElsesContainerProtocol,
  SomeFrameworkContainerProtocol
{
  // ...
}

class MyContainer<BaseCollection>:
  MyContainerSuperclass,
  MyContainerProtocol,
  SomeoneElsesContainerProtocol,
  SomeFrameworkContainerProtocol
where BaseCollection: Collection {
  // ...
}

class MyContainer<BaseCollection>:
  MyContainerSuperclass,
  MyContainerProtocol,
  SomeoneElsesContainerProtocol,
  SomeFrameworkContainerProtocol
where
  BaseCollection: Collection,
  BaseCollection.Element: Equatable,
  BaseCollection.Element: SomeOtherProtocolOnlyUsedToForceLineWrapping
{
  // ...
}
```

#### Function Calls

When a function call is line-wrapped, each argument is written on its own line, indented +2 from the original line.

As with function declarations, if the function call terminates its enclosing statement and ends with a closing parenthesis ()) (that is, it has no trailing closure), then the parenthesis may be placed either on the same line as the final argument or on its own line.

```swift
✅
let index = index(
  of: veryLongElementVariableName,
  in: aCollectionOfElementsThatAlsoHappensToHaveALongName)

let index = index(
  of: veryLongElementVariableName,
  in: aCollectionOfElementsThatAlsoHappensToHaveALongName
)
```

If the function call ends with a trailing closure and the closure’s signature must be wrapped, then place it on its own line and wrap the argument list in parentheses to distinguish it from the body of the closure below it.

```swift
✅
someAsynchronousAction.execute(withDelay: howManySeconds, context: actionContext) {
  (context, completion) in
  doSomething(withContext: context)
  completion()
}
```

#### Control Flow Statements

When a control flow statement (such as `if`, `guard`, `while`, or `for`) is wrapped, the first continuation line is indented to the same position as the token following the control flow keyword. Additional continuation lines are indented at that same position if they are syntactically parallel elements, or in +2 increments from that position if they are syntactically nested.

The open brace ({) preceding the body of the control flow statement can either be placed on the same line as the last continuation line or on the next line, at the same indentation level as the beginning of the statement. 


```swift
✅
if aBooleanValueReturnedByAVeryLongOptionalThing() &&
   aDifferentBooleanValueReturnedByAVeryLongOptionalThing() &&
   yetAnotherBooleanValueThatContributesToTheWrapping() {
  doSomething()
}

if aBooleanValueReturnedByAVeryLongOptionalThing() &&
   aDifferentBooleanValueReturnedByAVeryLongOptionalThing() &&
   yetAnotherBooleanValueThatContributesToTheWrapping()
{
  doSomething()
}

if let value = aValueReturnedByAVeryLongOptionalThing(),
   let value2 = aDifferentValueReturnedByAVeryLongOptionalThing() {
  doSomething()
}

if let value = aValueReturnedByAVeryLongOptionalThing(),
   let value2 = aDifferentValueReturnedByAVeryLongOptionalThingThatForcesTheBraceToBeWrapped()
{
  doSomething()
}

for element in collection
    where element.happensToHaveAVeryLongPropertyNameThatYouNeedToCheck {
  doSomething()
}

// For guard statements, the `else {` must be kept together, either on the same line 
// or on the next line. If the else is a single line of code, it is preferable to 
// keep it in one line. If the else block contains multiple lines of code, these
// should be broken up.
guard let value = aValueReturnedByAVeryLongOptionalThing() else { return }

guard let value = aValueReturnedByAVeryLongOptionalThing(),
      let value2 = aDifferentValueReturnedByAVeryLongOptionalThing()
else { doSomething() }

guard let value = aValueReturnedByAVeryLongOptionalThing(),
      aBooleanValueReturnedByAnotherThing(using: value)
else {
    doSomething()
    doSomethingElse()
    return
}
```

#### Other Expressions

When line-wrapping other expressions that are not function calls (as described above), the second line (the one immediately following the first break) is indented exactly +2 from the original line.

When there are multiple continuation lines, indentation may be varied in increments of +2 as needed. In general, two continuation lines use the same indentation level if and only if they begin with syntactically parallel elements. However, if there are many continuation lines caused by long wrapped expressions, consider splitting them into multiple statements using temporary variables when possible.

```swift
✅   let result = anExpression + thatIsMadeUpOf * aLargeNumber +
✅     ofTerms / andTherefore % mustBeWrapped + (
✅       andWeWill - keepMakingItLonger * soThatWeHave / aContrivedExample)

⛔   let result = anExpression + thatIsMadeUpOf * aLargeNumber +
⛔       ofTerms / andTherefore % mustBeWrapped + (
⛔           andWeWill - keepMakingItLonger * soThatWeHave / aContrivedExample)
```
#### Horizontal Whitespace

> Terminology note: In this section, horizontal whitespace refers to interior space. These rules are never interpreted as requiring or forbidding additional space at the start of a line.

Beyond where required by the language or other style rules, and apart from literals and comments, a single Unicode space also appears in the following places only:

1. Separating any reserved word starting a conditional or switch statement (such as if, guard, while, or switch) from the expression that follows it if that expression starts with an open parenthesis (().

```swift
✅      if (x == 0 && y == 0) || z == 0 {
✅          // ...
✅      }

⛔      if(x == 0 && y == 0) || z == 0 {
⛔          // ...
⛔      }
```

2. Before any closing curly brace (}) that follows code on the same line, before any open curly brace ({), and after any open curly brace ({) that is followed by code on the same line.

```swift
✅      let nonNegativeCubes = numbers.map { $0 * $0 * $0 }.filter { $0 >= 0 }

⛔      let nonNegativeCubes = numbers.map { $0 * $0 * $0 } .filter { $0 >= 0 }
⛔      let nonNegativeCubes = numbers.map{$0 * $0 * $0}.filter{$0 >= 0}
```
3. *On both sides* of any binary or ternary operator, including the “operator-like” symbols described below, with exceptions noted at the end:

```swift
        // The = sign used in assignment, initialization of variables/properties,
        // and default arguments in functions.
✅      var x = 5

✅      func sum(_ numbers: [Int], initialValue: Int = 0) {
✅          // ...
✅      }

⛔      var x=5

⛔      func sum(_ numbers: [Int], initialValue: Int=0) {
⛔          // ...
⛔      }

        // The ampersand (&) in a protocol composition type.
✅      func sayHappyBirthday(to person: NameProviding & AgeProviding) {
✅          // ...
✅      }

⛔      func sayHappyBirthday(to person: NameProviding&AgeProviding) {
⛔          // ...
⛔      }

        // The operator symbol in a function declaring/implementing that operator.
✅      static func == (lhs: MyType, rhs: MyType) -> Bool {
✅          // ...
✅      }

⛔      static func ==(lhs: MyType, rhs: MyType) -> Bool {
⛔          // ...
⛔      }

        // The arrow (->) preceding the return type of a function.
✅      func sum(_ numbers: [Int]) -> Int {
✅          // ...
✅      }

⛔      func sum(_ numbers: [Int])->Int {
⛔          // ...
⛔      }

        // Exception: There is no space on either side of the dot (.) used to
        // reference value and type members.
✅      let width = view.bounds.width

⛔      let width = view . bounds . width

        // Exception: There is no space on either side of the ..< or ... operators 
        // used in range expressions.
✅      for number in 1...5 {
✅          // ...
✅      }

✅      let substring = string[index..<string.endIndex]

⛔      for number in 1 ... 5 {
⛔          // ...
⛔      }

⛔      let substring = string[index ..< string.endIndex]
```

4. After, but not before, the comma (,) in parameter lists and in tuple/array/dictionary literals.
```swift
✅    let numbers = [1, 2, 3]

⛔    let numbers = [1,2,3]
⛔    let numbers = [1 ,2 ,3]
⛔    let numbers = [1 , 2 , 3]
```

5. After, but not before, the colon (:) in

```swift
        // Superclass/protocol conformance lists and generic constraints.
✅      struct HashTable: Collection {
✅          // ...
✅      }

✅      struct AnyEquatable<Wrapped: Equatable>: Equatable {
✅          // ...
✅      }

⛔      struct HashTable : Collection {
⛔          // ...
⛔      }

⛔      struct AnyEquatable<Wrapped : Equatable> : Equatable {
⛔          // ...
⛔      }

        // Function argument labels and tuple element labels.
✅      let tuple: (x: Int, y: Int)

✅      func sum(_ numbers: [Int]) {
✅          // ...
✅      }

⛔      let tuple: (x:Int, y:Int)
⛔      let tuple: (x : Int, y : Int)

⛔      func sum(_ numbers:[Int]) {
⛔          // ...
⛔      }

⛔      func sum(_ numbers : [Int]) {
⛔          // ...
⛔      }

        // Variable/property declarations with explicit types.
✅      let number: Int = 5

⛔      let number:Int = 5
⛔      let number : Int = 5

        // Shorthand dictionary type names.
✅      var nameAgeMap: [String: Int] = []

⛔      var nameAgeMap: [String:Int] = []
⛔      var nameAgeMap: [String : Int] = []

        // Dictionary literals.
✅      let nameAgeMap = ["Ed": 40, "Timmy": 9]

⛔      let nameAgeMap = ["Ed":40, "Timmy":9]
⛔      let nameAgeMap = ["Ed" : 40, "Timmy" : 9]
```

6. At least two spaces before and exactly one space after the double slash (//) that begins an end-of-line comment.

```swift
✅    let initialFactor = 2  // Warm up the modulator.

⛔    let initialFactor = 2 //    Warm up the modulator.
```

7. Outside, but not inside, the brackets of an array or dictionary literals and the parentheses of a tuple literal.

```swift
✅    let numbers = [1, 2, 3]

⛔    let numbers = [ 1, 2, 3 ]
```

#### Horizontal Alignment

> Terminology note: Horizontal alignment is the practice of adding a variable number of additional spaces in your code with the goal of making certain tokens appear directly below certain other tokens on previous lines.

Horizontal alignment is forbidden except when writing obviously tabular data where omitting the alignment would be harmful to readability. In other cases (for example, lining up the types of stored property declarations in a struct or class), horizontal alignment is an invitation for maintenance problems if a new member is introduced that requires every other member to be realigned.

```swift
✅    struct DataPoint {
✅        var value: Int
✅        var primaryColor: UIColor
✅    }

⛔  struct DataPoint {
⛔      var value:        Int
⛔      var primaryColor: UIColor
⛔  }
```

#### Vertical Whitespace

A single blank line appears in the following locations:

1. Between consecutive members of a type: properties, initializers, methods, enum cases, and nested types, except that:
   1. A blank line is optional between two consecutive stored properties or two enum cases whose declarations fit entirely on a single line. Such blank lines can be used to create logical groupings of these declarations.
   2. A blank line is optional between two extremely closely related properties that do not otherwise meet the criterion above; for example, a private stored property and a related public computed property.
2. Only as needed between statements to organize code into logical subsections.
3. Optionally before the first member or after the last member of a type (neither is encouraged nor discouraged).
4. Anywhere explicitly required by other sections of this document.

*Multiple* blank lines are permitted, but never required (nor encouraged). If you do use multiple consecutive blank lines, do so consistently throughout your code base.

#### Parentheses

Parentheses are not used around the top-most expression that follows an if, guard, while, or switch keyword.

```swift
✅  if x == 0 {
✅    print("x is zero")
✅  }

✅  if (x == 0 || y == 1) && z == 2 {
✅    print("...")
✅  }

⛔  if (x == 0) {
⛔        print("x is zero")
⛔  }

⛔  if ((x == 0 || y == 1) && z == 2) {
⛔      print("...")
⛔  }
```

Optional grouping parentheses are omitted only when the author and the reviewer agree that there is no reasonable chance that the code will be misinterpreted without them, nor that they would have made the code easier to read. It is not reasonable to assume that every reader has the entire Swift operator precedence table memorized.

# Acknowledgements

Inspiration for v1.0 of this document has come from various Swift style guides, including:
- [Ray Wenderlich Swift Style Guide](https://github.com/raywenderlich/swift-style-guide)
- [Google Swift Style Guide](https://google.github.io/swift/)
- [Air BnB Swift Style Guide](https://github.com/airbnb/swift)