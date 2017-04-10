### Naming
* [ [upper-camel-case]](#upper-camel-case) UpperCamelCase naming
* [ [lower-camel-case]](#lower-camel-case) lowerCamelCase naming
* [ [constant-naming]](#constant-naming) Constant naming
* [ [constant-k-prefix]](#constant-k-prefix) Flag "k-prefixed" constants

### Whitespace
* [ [arrow-whitespace]](#arrow-whitespace) Flag arrows that are not space delimited
* [ [angle-bracket-whitespace]](#angle-bracket-whitespace) Check whitespace in and around angular brackets
* [ [colon-whitespace]](#colon-whitespace) Flag incorrect whitespace around colons
* [ [comma-whitespace]](#comma-whitespace) Flag commas that are not left associated
* [ [operator-whitespace]](#operator-whitespace) Flag operators that are not space delimited (only in operator declarations)
* [ [leading-whitespace]](#leading-whitespace) Flag leading whitespace in a file
* [ [parentheses-whitespace]](#parentheses-whitespace) Check whitespace in and around parenthesis
* [ [terminating-newline]](#terminating-newline) Single newline at end of source file
* [ [trailing-whitespace]](#trailing-whitespace) Flag trailing whitespace
* [ [comment-whitespace]](#comment-whitespace) Comment whitespace checks
* [ [function-whitespace]](#function-whitespace) Blank lines around functions

### Length
* Restrict number of lines per file and construct body
  * [ [max-class-length]](#max-class-length)
  * [ [max-closure-length]](#max-closure-length)
  * [ [max-file-length]](#max-file-length)
  * [ [max-function-length]](#max-function-length)
  * [ [max-struct-length]](#max-struct-length)
* Restrict number of characters per line and construct name
  * [ [max-line-length]](#max-line-length)
  * [ [max-name-length]](#max-name-length)
  * [ [min-name-length]](#min-name-length)

### Others
* [ [redundant-parentheses]](#redundant-parentheses) Flag redundant parentheses
* [ [brace-style]](#brace-style) One true brace style
* [ [forced-type-cast]](#forced-type-cast) Flag force casts
* [ [multiple-imports]](#multiple-imports) One import per line
* [ [terminating-semicolon]](#terminating-semicolon) Flag semicolon terminated statements
* [ [todo-syntax]](#todo-syntax) Verify TODO syntax
* [ [redundant-optional-binding]](#redundant-optional-binding) Flag redundant `let`/`var` bindings in optional binding lists
* [ [trailing-closure]](#trailing-closure) Closures that are the last argument of a function should be passed using 'trailing closure' syntax.

**Total: 31**

***

### [upper-camel-case](https://github.com/sleekbyte/tailor/issues/8)
[`class`](#class-names), [`enum`](#enumeration-types), [`struct`](#struct-names), and [`protocol`](#protocol-names) names should follow *UpperCamelCase* naming convention : several words are joined together, and the first letter of every word is capitalized.

#### Class names

*Preferred*

```swift
class SomeClass {
	// class definition goes here
}

class SomeClass : SomeSuperClass {
	// class definition goes here
}
```

*Not Preferred*

```swift
class invalidClassName {
	// class definition goes here
}

class inval1dCla$$Name : SomeSuperClass {
	// class definition goes here
}
```

#### Enumeration types

*Preferred*

```swift
enum SomeEnumeration {
	// enumeration definition goes here
}
```

*Not Preferred*

```swift
enum S0me_Enumer4t!on {
	// enumeration definition goes here
}
```

#### Struct names

*Preferred*

```swift
struct SomeStructure {
	// structure definition goes here
}
```

*Not Preferred*

```swift
struct Some-Structure {
	// structure definition goes here
}
```

#### Protocol names

*Preferred*

```swift
protocol SomeProtocol {
	// protocol definition goes here
}
```

*Not Preferred*

```swift
protocol someprotocol {
	// protocol definition goes here
}
```

***

### [lower-camel-case](https://github.com/sleekbyte/tailor/issues/9)
[`method`](#method-and-selector-names), [`var`](#variable-names), and [`enum value`](#enumeration-values) names should follow *lowerCamelCase* naming convention: first letter of the entire word is lowercase, but subsequent first letters are uppercase.
#### Method and selector names

*Preferred*
```swift
func someMethod() {
	// method definition goes here
}
```

*Not Preferred*

```swift
func some-method() {
	// method definition goes here
}
```

#### Variable names

*Preferred*

```swift
var someVariable = someValue
```

*Not Preferred*

```swift
var Some_Var1able = someValue
```

#### Enumeration values

*Preferred*

```swift
enum CompassPoint {
	case north
	case south
	case east
	case west
}
```

*Not Preferred*

```swift
enum CompassPoint {
	case N0rth
	case Sou-th
	case East
	case WEST
}
```

***

### [constant-naming](https://github.com/sleekbyte/tailor/issues/12)
Global constants should follow either *UpperCamelCase* or *lowerCamelCase* naming conventions. Local constants should follow *lowerCamelCase* naming conventions.

*Preferred*

```swift
let MaxHeight = 42
let maxHeight = 42
```

*Not Preferred*

```swift
let max_height = 42
```

***

### [constant-k-prefix](https://github.com/sleekbyte/tailor/issues/11)
Flag "k-prefixed" constants.

*Preferred*

```swift
let maxHeight = 42
let MaxHeight = 42
```

*Not Preferred*

```swift
let kMaxHeight = 42
```

***

### [arrow-whitespace](https://github.com/sleekbyte/tailor/issues/89)

Prefer a single space before and after '->'.

#### Function and Closure declarations

*Preferred*

```swift
func onePlusTwo() -> Int {
  return 1 + 2
}

names.map() {
  (name) -> Int in
  return 1
}
```

*Not Preferred*

```swift
func onePlusTwo()->Int {
  return 1 + 2
}

names.map() {
  (name)  ->  Int in
  return 1
}

class SomeClass: SomeSuperClass{
}
```

#### Subscript declarations

*Preferred*

```swift
struct TimesTable {
    let multiplier: Int

    subscript(index: Int) -> Int {
        return multiplier * index
    }
}
```

*Not Preferred*

```swift
struct TimesTable {
    let multiplier: Int

    subscript(index: Int)-> Int {
        return multiplier * index
    }
}

struct SomeStruct : SomeParentStruct   {
}
```

#### Function Types

*Preferred*

```swift
func something() -> (Int, Int) -> (Int) {
  // do something
}
```

*Not Preferred*

```swift
func something() -> (Int, Int)-> (Int) {
  // do something
}

func something() -> (Int, Int)  -> (Int){
  // do something
}
```

***

### [angle-bracket-whitespace](https://github.com/sleekbyte/tailor/issues/87)

There should be no whitespace immediately before/after an opening chevron `<` and before the closing chevron `>`.

 
#### Generics

*Preferred*

```swift
func simpleMax<T: Comparable>(x: T, _ y: T) -> T {
    if x < y {
        return y
    }
    return x
}
```

*Not Preferred*

```swift
func simpleMax < T: Comparable >(x: T, _ y: T) -> T {
    if x < y {
        return y
    }
    return x
}
```

#### Requirement list

*Preferred*

```swift
func allItemsMatch<
    C1: Container, C2: Container
    where C1.ItemType == C2.ItemType, C1.ItemType: Equatable>
    (someContainer: C1, _ anotherContainer: C2) -> Bool {}
```

*Not Preferred*

```swift
func allItemsMatch <
    C1: Container, C2: Container
    where C1.ItemType == C2.ItemType, C1.ItemType: Equatable >
    (someContainer: C1, _ anotherContainer: C2) -> Bool {}
```

#### Operator Declarations

An exception to this rule is made for operator declarations. The opening angle bracket (if used) in an operator declaration must have a single space preceding it.

*Preferred*

```swift
func ++< <T where T: Comparable>(op1: T, op2: T) -> Bool {
}
```

*Not Preferred*

```swift
func ++<<T where T: Comparable>(op1: T, op2: T) -> Bool {
}
```

***

### [colon-whitespace](https://github.com/sleekbyte/tailor/issues/89)

There should be no whitespace preceding the colon, exactly one whitespace after the colon for:
* [`var`](#variable-declarations), [`class`](#class-struct-protocol-and-extension-declarations), [`struct`](#class-struct-protocol-and-extension-declarations), [`protocol`](#class-struct-protocol-and-extension-declarations), [`extension`](#class-struct-protocol-and-extension-declarations), [`func`](#function-declarations), and [`tuple`](#tuple-declarations) declarations
* [`dict`](#dictionary-literals-and-types) literals and types
* [`case`](#case-statements) statements

However, for [conditional expressions](#conditional-expressions) there should be a single whitespace before and after the colon.
#### Variable declarations

*Preferred*

```swift
var x: Int = 2
```

*Not Preferred*

```swift
var x : Int
var y:   String
```
#### Dictionary literals and types

*Preferred*

```swift
var x = [ 'key1': 1, 'key2': 2 ]
var y: [ Int: String ]
```

*Not Preferred*

```swift
var x = [ 'key1' : 1, 'key2':  3]
var y: [ Int :    String ]
```

#### Case statements

*Preferred*

```swift
switch character {
case "a": doSomething(a);
default: alert();
}
```

*Not Preferred*

```swift
switch character {
case "a" : doSomething(a);
default:     alert();
}
```

#### Class, Struct, Protocol, and Extension declarations

*Preferred*

```swift
class ClassName: BaseClass {
}

struct StructName: BaseStruct {
}

protocol ProtocolName: AnotherProtocol {
}

extension TypeName: ProtocolName {
}
```

*Not Preferred*

```swift
class ClassName : BaseClass {
}

struct StructName:  BaseStruct {
}

protocol ProtocolName:AnotherProtocol {
}

extension TypeName : ProtocolName {
}
```

#### Tuple declarations

*Preferred*

```swift
var y = (key: 1, value: 2)
```

*Not Preferred*

```swift
var y = (key:1, value : 2)
```

#### Function declarations

*Preferred*

```swift
func someFunction<T: SomeClass, U: SomeProtocol>(someT: T, someU: U) {
}
```

*Not Preferred*

```swift
func someFunction<T : SomeClass, U:SomeProtocol>(someT: T, someU: U) {
}
```

#### Conditional expressions

*Preferred*

```swift
var x = condition ? a : b
```

*Not Preferred*

```swift
var x = condition ? a: b
var x = condition ? a   : b
```

***

### [comma-whitespace](https://github.com/sleekbyte/tailor/issues/89)

Prefer no spaces before and exactly one space after a comma (',') in the following structures:

* Generics
* Type Inheritance Clauses
* Condition Clauses
* Availability Arguments
* Generic Argument Lists
* Pattern Initializer Lists
* Parameter Lists
* Enum Case Lists
* Tuple Pattern Lists
* Tuple Type Lists
* Expression Lists
* Array Literal Items
* Dictionary Literal Items
* Capture List Items
* Paranthesized Expressions
* Identifier Lists
* Switch Case Item Lists

*Preferred*

```swift
func someFunction<T: SomeClass, U: SomeProtocol>(someT: T, someU: U) {
    // function body goes here
}

func someFunction<T: SomeClass, U: SomeProtocol,
	V: AnotherClass>(someT: T, someU: U) {
    // function body goes here
}

class Bicycle: Vehicle, TwoWheeler {
    var hasBasket = false
}

if x < 2, var y = val {
    println(x + y)
}

if let roomCount = john.residence?.numberOfRooms, roomCountTwo = john.residence?.numberOfRooms {
    println("John's residence has \(roomCount) room(s).")
}

if #available(iOS 9, OSX 10.10, *) {
    // Use iOS 9 APIs on iOS, and use OS X v10.10 APIs on OS X
}

struct Dictionary<Key: Hashable, Value>: CollectionType {}

let numX = 2, func_y = { x in println(x) }

func initialize(x: Int, y: Int, z: Int) {}

enum Planet {
    case Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune
}

enum ASCIIControlCharacter: Character {
    case Tab = "\t", LineFeed = "\n"
    case CarriageReturn = "\r"
}

var (x, y): (Int, Int)

for (i = 0, j = n - 1; i < n && j >= 0; i++, j--) {
  println(mat[i][j])
}

shoppingList += ["Chocolate Spread", "Cheese", "Butter"]

var airports: [String: String] = ["YYZ": "Toronto Pearson", "DUB": "Dublin"]

lazy var someClosure: Void -> String = {
    [unowned self, weak delegate = self.delegate!] in
    // closure body goes here
}

var arr = [ (1, 2, 3), (3, 4, 5) ]

reversed = names.sort( { s1, s2 in s1 > s2 } )

switch character {
case "a", "e", "i", "o", "u", " ": continue
default: puzzleOutput.append(character)
}
```

*Not Preferred*

```swift
func someFunction<T: SomeClass,U: SomeProtocol>(someT: T, someU: U) {
    // function body goes here
}

func someFunction<T: SomeClass , U: SomeProtocol>(someT: T, someU: U) {
    // function body goes here
}

class Bicycle: Vehicle,  TwoWheeler {
    var hasBasket = false
}

if x < 2 , var y = val {
    println(x + y)
}

if let roomCount = john.residence?.numberOfRooms,roomCountTwo = john.residence?.numberOfRooms {
    println("John's residence has \(roomCount) room(s).")
}

if #available(iOS 9, OSX 10.10,*) {
    // Use iOS 9 APIs on iOS, and use OS X v10.10 APIs on OS X
}

struct Dictionary<Key: Hashable,   Value>: CollectionType {}

let numX = 2 , func_y = { x in println(x) }

func initialize(x: Int,y: Int,z: Int) {}

enum Planet {
    case Mercury,Venus, Earth, Mars,  Jupiter, Saturn, Uranus, Neptune
}

enum ASCIIControlCharacter: Character {
    case Tab = "\t" , LineFeed = "\n"
    case CarriageReturn = "\r"
}

var (x,y): (Int , Int)

for (i = 0,j = n - 1; i < n && j >= 0; i++,j--) {
  println(mat[i][j])
}

shoppingList += ["Chocolate Spread" , "Cheese",  "Butter"]

var airports: [String: String] = ["YYZ": "Toronto Pearson","DUB": "Dublin"]

lazy var someClosure: Void -> String = {
    [unowned self , weak delegate = self.delegate!] in
    // closure body goes here
}

var arr = [ (1,2, 3), (3 , 4, 5) ]

reversed = names.sort( { s1,s2 in s1 > s2 } )

switch character {
case "a" , "e",  "i","o", "u", " ": continue
default: puzzleOutput.append(character)
}
```

***

### [operator-whitespace](https://github.com/sleekbyte/tailor/issues/89)

Prefer single space around operator in operator declarations.

*Preferred*

```swift
infix operator -+* { precedence 70 associativity right }
```

*Not Preferred*

```swift
infix operator-+* { precedence 70 associativity right }

infix operator -+*  { precedence 70 associativity right }

infix operator -+*{ precedence 70 associativity right }

infix operator  -+* { precedence 70 associativity right }
```

***

### [leading-whitespace](https://github.com/sleekbyte/tailor/issues/115)
Verify that source files begin with a non-whitespace character.

*Preferred*

```swift
1 import Foundation
```

*Not Preferred*

```swift
1 ¬
2 import Foundation
```
```swift
1 ••import Foundation
```

***

### [terminating-newline](https://github.com/sleekbyte/tailor/issues/122)
Verify that source files terminate with exactly one `\n` character. This ensures that the last line of the file is valid according to the [POSIX standard](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap03.html#tag_03_206). Also see [No Newline at End of File](https://robots.thoughtbot.com/no-newline-at-end-of-file) for more information.

Swift source files should terminate with exactly 1 `\n` character, not 0 nor more than 1.

*Preferred*

```swift
let myConstant = 42¬
<EOF>
```

*Not Preferred*

```swift
let myConstant = 42<EOF>
```
```swift
let myConstant = 42¬
¬
¬
<EOF>
```

***

### [parentheses-whitespace](https://github.com/sleekbyte/tailor/issues/87)
There should be no whitespace immediately before/after an opening parenthesis `(` and before the closing parenthesis `)`.

#### Functions

*Preferred*

```swift
func sum(a: Int, b: Int) -> Int {
  return a + b;
}

print("Hello, World!")
```

*Not Preferred*

```swift
func sum ( a: Int, b: Int ) -> Int {
  return a + b;
}

print( "Hello, World!" )
```

#### Tuples

*Preferred*

```swift
let tuple = (5, 2)
```

*Not Preferred*

```swift
let tuple = ( 5, 2 )
```

#### Conditionals

*Preferred*

```swift
if (someCondition) {
  ...
}
```

*Not Preferred*

```swift
if ( someCondition ) {
  ...
}
```

#### Initializers

*Preferred*

```swift
class SomeClass {
  init() {
  }
}
```

*Not Preferred*

```swift
class SomeClass {
  init ( ) {
  }
}
```

***

### [trailing-whitespace](https://github.com/sleekbyte/tailor/issues/113)
Flag whitespace after the last non-whitespace character on each line until the newline.

*Preferred*

```swift
let number = 42¬
```

*Not Preferred*

```swift
let number = 42••¬
```

***

### [comment-whitespace](https://github.com/sleekbyte/tailor/issues/89)

Prefer _at least one_ whitespace character after a comment opening symbol (`//`, `///`, `/*`, or `/**`) and _at least one_ whitespace character before a comment closing symbol (`*/`).

*Preferred*

```swift
// This is a comment

/// This is a documentation comment

/* This is a
multi-line comment */

/* This is a
multi-line comment
*/

/** This is a 
documentation multi-line
comment
*/
```

*Not Preferred*

```swift
//This is a comment

///This is a documentation comment

/*This is a
multi-line comment*/

/**This is a multi-line
documentation comment */
```

***

### [function-whitespace](https://github.com/sleekbyte/tailor/issues/89)

Every function and method declaration should have _one_ blank line before and after itself. An exception to this rule are functions that are declared at the start of a file (only need one blank line after their declaration) or at the end of a file (only need one blank line before their declaration). Comments immediately before a function declaration (no blank lines between them and the function) are considered to be part of the declaration.

*Preferred*

```swift
func function1() {
  var text = 1
  var text = 2
}

function1()

// a comment
func function2() {
  // something goes here
}

struct SomeStruct {

  func function3() {
    // something goes here
  }

  func function4() {
    // something else goes here
  };

}

func function5() {
  // something goes here
}
```

*Not Preferred*

```swift
func function1() {
  var text = 1
  var text = 2
}
function1()
// a comment
func function2() {
  // something goes here
}

struct SomeStruct {
  func function3() {
    // something goes here
  }

  func function4() {
    // something else goes here
  };
}
func function5() {
  // something goes here
}
```

***

### [max-class-length](https://github.com/sleekbyte/tailor/issues/14)
Enforce a line limit on the lengths of class bodies.
```bash
tailor [--max-class-length <x>]
```

For example, limiting classes to 2 lines would trigger a violation for the following 3 line class:
```swift
1 class ThreeLineClass {
2     // This class spans from lines 1-4.
3
4 }
```

***

### [max-closure-length](https://github.com/sleekbyte/tailor/issues/14)
Enforce a line limit on the lengths of closure bodies.
```bash
tailor [--max-closure-length <x>]
```

For example, limiting closures to 2 lines would trigger a violation for the following 3 line closure:
```swift
1 reversed = names.sort({ (s1: String, s2: String) -> Bool in
2     // This closure spans from lines 1-4.
3     return s1 > s2
4 })
```

***

### [max-file-length](https://github.com/sleekbyte/tailor/issues/14)
Enforce a line limit on the length of each file.
```bash
tailor [--max-file-length <x>]
```

For example, limiting files to 2 lines would trigger a violation for the following 3 line file:
```swift
1 let myHello = "Hello,"
2 let myWorld = " world!"
3 println(myHello + myWorld)
```

***

### [max-function-length](https://github.com/sleekbyte/tailor/issues/14)
Enforce a line limit on the lengths of function bodies.
```bash
tailor [--max-function-length <x>]
```

For example, limiting functions to 2 lines would trigger a violation for the following 3 line function:
```swift
1 func helloWorld() {
2     // This function spans from lines 1-4.
3     println("Hello, world!")
4 }
```

***

### [max-struct-length](https://github.com/sleekbyte/tailor/issues/14)
Enforce a line limit on the lengths of struct bodies.
```bash
tailor [--max-struct-length <x>]
```

For example, limiting structs to 2 lines would trigger a violation for the following 3 line struct:
```swift
1 struct ThreeLineStruct {
2     // This struct spans from lines 1-4.
3
4 }
```

***

### [max-line-length](https://github.com/sleekbyte/tailor/issues/13)
Enforce a character limit on the length of each line.
```bash
tailor [-l <x>|--max-line-length <x>]
```

For example, limiting lines to 10 characters would trigger a violation for the following 14 character line:
```swift
let hello = 42
```

***

### [max-name-length](https://github.com/sleekbyte/tailor/issues/13)
Enforce a character limit on the maximum length of each construct name for classes, enums, enumcases, structs, protocols, elements, functions, labels, setters, typealiases, types, variables, and constants.

```bash
tailor [--max-name-length <x>]
```

For example, limiting names to 10 characters would trigger a violation for the following 12 character constant name:
```swift
let my12CharName = 42
```

***

### [min-name-length](https://github.com/sleekbyte/tailor/issues/90)
Enforce a character limit on the minimum length of each construct name for classes, enums, enumcases, structs, protocols, elements, functions, labels, setters, typealiases, types, variables, and constants.

```bash
tailor [--min-name-length <x>]
```

For example, limiting names to at least 3 characters would trigger a violation for the following single character constant name:
```swift
let a = 42
```

***

### [redundant-parentheses](https://github.com/sleekbyte/tailor/issues/72)
[Control flow constructs](#control-flow-constructs) (`if`, `else if`, `switch`, `for`, `while`, `repeat-while`, and `guard` statements), [Exception handling constructs](#exception-handling-constructs) (`throw`, and `do/catch` statements), and [Initializers](#initializers) (`array`, `dictionary`, `initializer patterns`) should not be enclosed in parentheses.

Additionally, method calls with no parameters and a trailing closure should not have empty parentheses following the method name.

#### Control flow constructs

- if, else if statement

*Preferred*

```swift
if SomeCondition {

} else if SomeOtherCondition {
}
```

*Not Preferred*

```swift
if (SomeCondition) {

} else if (SomeOtherCondition) {
}
```

- switch statement

*Preferred*

```swift
switch SomeData {
	default:
		break
}
```

*Not Preferred*

```swift
switch (SomeData) {
	default:
		break
}
```

- for loop

*Preferred*

```swift
for var i = 0; i < 10; i+=1 {

}
```

*Not Preferred*

```swift
for (var i = 0; i < 10; i+=1) {

}
```

- while loop

*Preferred*

```swift
while SomeCondition {

}
```

*Not Preferred*

```swift
while (SomeCondition) {

}
```

- repeat-while loop

*Preferred*

```swift
repeat {

} while SomeCondition
```

*Not Preferred*

```swift
repeat {

} while (SomeCondition)
```

- guard clause

*Preferred*

```swift
guard true else {   }
```

*Not Preferred*

```swift
guard (true) else {   }
```

#### Exception handling constructs
- do/catch statement

*Preferred*

```swift
do  {

} catch SomeException {

}
```

*Not Preferred*

```swift
do  {

} catch (SomeException) {

}
```

- throw statement

*Preferred*

```swift
throw SomeException
```

*Not Preferred*

```swift
throw (SomeException)
```

#### Initializers

- array items

*Preferred*

```swift
var shoppingList: [String] = ["Eggs", "Milk"]
```

*Not Preferred*

```swift
var shoppingList: [String] = [("Eggs"), ("Milk")]
```

- dictionary items

*Preferred*

```swift
var airports: [String: String] = ["YYZ": "Toronto Pearson", "DUB": "Dublin"]
```

*Not Preferred*

```swift
var airports: [String: String] = [("YYZ"): ("Toronto Pearson"), ("DUB"): ("Dublin")]
```

- initializer patterns

*Preferred*

```swift
var x: Int = 2
var y: String = "Sleekbyte"
var x = 2
```

*Not Preferred*

```swift
var x: Int = (2)
var y: String = ("Sleekbyte")
var x = (2)
```

#### Method calls

*Preferred*

```swift
items.map {
  item in item.transform()
}
```

*Not Preferred*

```swift
items.map() {
  item in item.transform()
}
```

***

### [brace-style](https://github.com/sleekbyte/tailor/issues/86)
Definitions of
- [`class`](#classes)
- [`struct`](#structs)
- [`function`](#functions)
- [Control flow constructs](#control-flow-constructs) (`if`, `else if`, `else`, `switch`, `for`, `while`, `repeat-while`)
- [`init`](#initializers)
- [`protocol`](#protocols)
- [`enum`](#enums)
- [`closure`](#closures)
- [Getters and Setters](#getters-and-setters) (`set`, `get`)
- [`extension`](#extensions)

should follow the [One True Brace Style (1TBS)](https://en.wikipedia.org/wiki/Indent_style#Variant:_1TBS):
each construct has its opening brace one the same line along with the same indentation level as its header, the statements within the braces are indented, and the closing brace at the end is on the same indentation level as the header of the function at a line of its own. Braces are not omitted for a control statement with only a single statement in its scope. Every opening brace must also have one space preceding it.

#### Classes

*Preferred*

```swift
class SomeClass {
}

class SomeClass: SomeSuperClass {
}
```

*Not Preferred*

```swift
class SomeClass
{
}

class SomeClass: SomeSuperClass{
}
```

#### Structs

*Preferred*

```swift
struct SomeStruct {
}

struct SomeStruct : SomeParentStruct {
}
```

*Not Preferred*

```swift
struct SomeStruct
{
}

struct SomeStruct : SomeParentStruct  {
}
```

#### Functions

*Preferred*

```swift
func someMethod() {
}

func someOtherFunction () -> () {
}
```

*Not Preferred*

```swift
func someMethod()
{
}

func someOtherFunction () -> ()
{
}
```

#### Control flow constructs

- if, else if, and else statement

*Preferred*

```swift
if SomeCondition {

} else if someOtherCondition {
} else {
}
```

*Not Preferred*

```swift
if SomeCondition
{

}
else if someOtherCondition
{
}
else
{
}
```

- switch statement

*Preferred*

```swift
switch SomeData {
	default:
		break
}
```

*Not Preferred*

```swift
switch SomeData
{
	default:
		break
}
```

- for loop

*Preferred*

```swift
for var i = 0; i < 10; i+=1 {

}
```

*Not Preferred*

```swift
for var i = 0; i < 10; i+=1
{

}
```

- while loop

*Preferred*

```swift
while SomeCondition {

}
```

*Not Preferred*

```swift
while SomeCondition
{

}
```

- repeat-while loop

*Preferred*

```swift
repeat {

} while SomeCondition
```

*Not Preferred*

```swift
repeat
{

} while SomeCondition
```

#### Initializers

*Preferred*

```swift
init(someParameter:Double, someOtherParameter:Double) {
   self.someMember = someParameter
   self.someOtherMember = someOtherParameter
}
```

*Not Preferred*

```swift
init(someParameter:Double, someOtherParameter:Double)
{
   self.someMember = someParameter
   self.someOtherMember = someOtherParameter
}
```

#### Protocols

*Preferred*

```swift
protocol SomeProtocol {

}

protocol SomeOtherProtocol : X {

}
```

*Not Preferred*

```swift
protocol SomeProtocol
{

}

protocol SomeOtherProtocol : X
{
}

```

#### Enums

*Preferred*

```swift
enum SomeEnum {
    case A, B, C, D
}

enum SomeEnum {
    case A
    case B
    case C
    case D
}

enum SomeEnum: Int {
    case A, B, C = 5, D
}
```

*Not Preferred*

```swift
enum SomeEnum
{
    case A, B, C, D
}

enum SomeEnum
{
    case A
    case B
    case C
    case D
}

enum SomeEnum: Int
{
    case A, B, C = 5, D
}
```

#### Closures

*Preferred*

```swift
func someFunction () -> () {
// closure
}
```

*Not Preferred*

```swift
func someFunction () -> ()
{
// closure
}
```

#### Setters and Getters

- set

*Preferred*

```swift
set {
    oldValue = newValue / 2
}
```

*Not Preferred*

```swift
set
{
    oldValue = newValue / 2
}
```

- get

*Preferred*

```swift
get {
    return value * 2
}
```

*Not Preferred*

```swift
get
{
    return value * 2
}
```

#### Extensions

*Preferred*

```swift
extension someExtension {
}
```

*Not Preferred*

```swift
extension someExtension
{
}
```

***

### [forced-type-cast](https://github.com/sleekbyte/tailor/issues/114)
Avoid using the forced form of the type cast operator (`as!`) because Swift is not able to determine at compile time if the type conversion will succeed.  In the event of an unsuccessful conversion, a runtime error will be triggered. The conditional form of the type cast operator (`as?`) is safer and should be used when possible.

*Preferred*

```swift
if let movie = item as? Movie {
    print("Movie: '\(movie.name)', dir. \(movie.director)")
}
```

*Not Preferred*

```swift
let movie = item as! Movie
print("Movie: '\(movie.name)', dir. \(movie.director)")
```

***

### [multiple-imports](https://github.com/sleekbyte/tailor/issues/66)
Multiple `import` statements should not be defined on a single line.

*Preferred*

```swift
import Foundation
import Cocoa
```

*Not Preferred*

```swift
import Foundation; import Cocoa
```

***

### [terminating-semicolon](https://github.com/sleekbyte/tailor/issues/10)

Swift does not require a semicolon after each statement in your code unless you wish to combine multiple statements on a single line. Do not write multiple statements on a single line separated with semicolons.

#### Imports

*Preferred*

```swift
import Foundation
```

*Not Preferred*

```swift
import Foundation;
```


#### Enums and enum cases

*Preferred*

```swift
enum CompassPoint {
	case North
	case South
	case East
	case West
}
```


*Not Preferred*

```swift
enum CompassPoint {
	case North;
	case South;
	case East;
	case West;
};
```

#### Protocols

*Preferred*

```swift
protocol SomeProtocol {
	var SomeMethod: String { get }
	func SomeMethod()
	func SomeMethod(f: Int)
	func SomeMethod(bar: String, baz: Double)
}
```

*Not Preferred*

```swift
protocol SomeProtocol {
	var SomeMethod: String { get };
	func SomeMethod();
	func SomeMethod(f: Int);
	func SomeMethod(bar: String, baz: Double);
};
```

#### Extensions

*Preferred*

```swift
extension SomeType {

}
```

*Not Preferred*

```swift
extension SomeType {

};
```

#### Structs

*Preferred*

```swift
struct DemoStruct {
        var x: String // variables
}
```

*Not Preferred*

```swift
struct DemoStruct {
        var x: String // variables
};
```

#### Classes

*Preferred*

```swift
class SomeClass {
	let b = 2 // constants
}
```

*Not Preferred*

```swift
class SomeClass {
	let b = 2 // constants
};
```

#### Loops

*Preferred*

```swift
// while loop
while true {

}

// for loop
for ; ; {
}

// repeat while
repeat {

} while true
```

*Not Preferred*

```swift
// while loop
while true {

};

// for loop
for ; ; {
};

// repeat while
repeat {

} while true;
```

***

### [todo-syntax](https://github.com/sleekbyte/tailor/issues/68)
TODO comments should be defined separately using non-nested single line comments. They should adhere to the `<TODO: description>` or `<TODO(developer-name): description>` syntax. Empty TODO comments will be flagged.

*Preferred*

```swift
// TODO: <insert mandatory todo comment>
// TODO(dev-name): <insert mandatory todo comment>
```

*Not Preferred*

```swift
// TODO:

/// TODO: Documentation comments should not have TODOs

//// TODO: Nested comments should not have TODOs

// //TODO: Nested comments should not have TODOs

// TODO: Nested comments should not have TODOs // some comment

//// TODO: Nested comments should not have TODOs
```

***

### [redundant-optional-binding](https://github.com/sleekbyte/tailor/issues/289)

Optional binding lists should not have consecutive `var`/`let` bindings.  All constants must be preceded by at most one `let` binding.  All variables must be preceded by only one `var` binding.

*Preferred*

```swift
if var a = a, b = b, c = c where c != 0 {
    print("(a + b) / c = \((a + b) / c)")     // (a + b) / c = 5
}

if let a = a, b = b, var c = c where c != 0 {
    print("(a + b) / c = \((a + b) / c)")     // (a + b) / c = 5
}
```

*Not Preferred*

```swift
if var a = a, var b = b, var c = c where c != 0 {
    print("(a + b) / c = \((a + b) / c)")     // (a + b) / c = 5
}

if let a = a, let b = b, var c = c where c != 0 {
    print("(a + b) / c = \((a + b) / c)")     // (a + b) / c = 5
}
```

***

### [trailing-closure](https://github.com/sleekbyte/tailor/issues/307)

Closures that are the last argument of a function should be passed into the function using [trailing closure](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Closures.html#//apple_ref/doc/uid/TP40014097-CH11-ID94) syntax.

*Preferred*

```swift
reversed = names.sort { s1, s2 in return s1 > s2 }
```

*Not Preferred*

```swift
reversed = names.sort({ s1, s2 in return s1 > s2 })
```