
* [UpperCamelCase naming](https://github.com/alykhank/tailor/issues/8)

	- class names
	```swift
	class SomeClass {
		// class definition goes here
	}

	class SomeClass : SomeSuperClass {
		// class definition goes here


	}
	```
	- enumeration types
	```swift
	enum SomeEnumeration {
		// enumeration definition goes here
	}
	```

	- enumeration values
	```swift
	enum CompassPoint {
		case North
			case South
			case East
			case West
	}
	```

	- struct names
	```swift
	struct SomeStructure {
		// structure definition goes here
	}
	```

	- protocol names
	```swift
	protocol SomeProtocol {
		// protocol definition goes here
	}
	```
* [Enforce lowerCamelCase naming](https://github.com/alykhank/tailor/issues/9)
	- method and selector names
	```swift
	func someMethod() {
			// method definition goes here
	}
	```
	- variable names
	```swift
	var someVariable = someValue
	```

* [Flag redundant parentheses](https://github.com/alykhank/tailor/issues/72)
	- control flow constructs
	```swift
	if (x == 2) {
		
	}

	else if (x == 1) {

	}

	switch (x) {
		default:
			break
	}
	```

	- for loop
	```swift
	for (var i = 0; i < 10; i+=1) {

	}
	```

	- while loop
	```swift
	while (SomeCondition) {

	}
	```

	- repeat-while loop
	```swift
	repeat {

	} while (SomeCondition)
	```

	- if statement
	```swift
	if (SomeCondition) {

	}
	```

	- switch statement
	```swift
	switch (SomeData) {
		default:
			break
	}
	```

	- guard clause
	```swift
	guard (true) else {  }
	```

	- exception handling constructs
	```swift
	do  {

	} catch (SomeException) {

	}
	```

	- throw statement
	```swift
	throw (SomeException)
	```

	- array items
	```swift
	var shoppingList: [String] = [("Eggs"), ("Milk")]
	```
	- dictionary items
	```swift
	var airports: [String: String] = [("YYZ"): ("Toronto Pearson"), ("DUB"): ("Dublin")]
	```

	- initializer patterns
	```swift
	var x: Int = (2)
	var y: String = ("Sleekbyte")
	var x = (2)
	```

* [Enforce naming convention for global and local constants](https://github.com/alykhank/tailor/issues/12)
	* [Flag semicolon terminated statements](https://github.com/alykhank/tailor/issues/10)
	```swift
	// imports
	import Foundation;

	// enums
	enum CompassPoint {
		case North; // enum cases
		case South;
		case East;
		case West;

	};

	// protocols
	protocol SomeProtocol {
		var fullName: String { get  }; // functions
		func demo();
		func dummy(f: Int);
		func foo(bar: String, baz: Double);

	};

	// extensions
	extension SomeType {
		// new functionality to add to SomeType goes here
	};

	// structs
	struct DemoStruct {
		var x: String; // variables

		func SomeFunc() {
			// while loop
			while true
			{

			};

			// for loop
			for ; ; {


			};

			// repeat while
			repeat {


			} while true;

		};

	};

	// Classes
	class SomeClass {
		let b = 2; // constants
	};
	```
* [Flag "k" prefixed constants](https://github.com/alykhank/tailor/issues/11)
* [Restrict number of lines per file and method](https://github.com/alykhank/tailor/issues/14)
* [List import statements on separate lines](https://github.com/alykhank/tailor/issues/66)
* [Ensure that swift source files end with a newline character](https://github.com/alykhank/tailor/issues/67)