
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

* [Restrict redundant parentheses](https://github.com/alykhank/tailor/issues/72)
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

	- `for`
	- `while`
	- `repeat while`
	- `if`
	- `switch`
	- `guard`
	- exception handling constructs
	- `throw`
	- `catch`
	- collections
	- `array items`
	- `dictionary items`
	- `initializer`

* [Enforce naming convention for global and local constants](https://github.com/alykhank/tailor/issues/12)
* [Flag semicolon terminated statements](https://github.com/alykhank/tailor/issues/10)
* [Flag "k" prefixed constants](https://github.com/alykhank/tailor/issues/11)
* [Restrict number of lines per file and method](https://github.com/alykhank/tailor/issues/14)
* [List import statements on separate lines](https://github.com/alykhank/tailor/issues/66)
* [Ensure that swift source files end with a newline character](https://github.com/alykhank/tailor/issues/67)