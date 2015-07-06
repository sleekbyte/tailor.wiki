**Welcome to the tailor wiki!**

## Features
* Rules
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
  * [Restrict redundant parentheses](https://github.com/alykhank/tailor/issues/72)
  * [Enforce naming convention for global and local constants](https://github.com/alykhank/tailor/issues/12)
  * [Flag semicolon terminated statements](https://github.com/alykhank/tailor/issues/10)
  * [Flag "k" prefixed constants](https://github.com/alykhank/tailor/issues/11)
  * [Restrict number of lines per file and method](https://github.com/alykhank/tailor/issues/14)
  * [List import statements on separate lines](https://github.com/alykhank/tailor/issues/66)
  * [Ensure that swift source files end with a newline character](https://github.com/alykhank/tailor/issues/67)

## Environment

* [Java version 8 update 45](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
* [Homebrew](http://brew.sh)
* [Gradle 2.4](https://gradle.org) (optional) 

## Developers

* Please check the [Contribution Guidelines](https://github.com/alykhank/tailor/blob/master/CONTRIBUTING.md)

## External Resources
| Tool  | License |
| ------------- | ------------- |
| [ANTLR 4.5](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Home)  | [The BSD License](http://www.antlr.org/license.html)  |
| [Gradle](https://gradle.org)  | [Apache License, Version 2.0](http://gradle.org/license/) |
| [Travis CI](https://travis-ci.org)| [Free for Open Source Projects] (https://travis-ci.com/plans) |
| [Mockito](http://mockito.org) | [MIT](https://code.google.com/p/mockito/wiki/License) |
| [JUnit](http://junit.org) | [Eclipse Public License 1.0](http://junit.org/license) |
| [Java Hamcrest](http://hamcrest.org/JavaHamcrest/) | [The BSD 3-Clause License](http://opensource.org/licenses/BSD-3-Clause) |
| [FindBugs](http://findbugs.sourceforge.net) | [GNU Lesser General Public License](http://findbugs.sourceforge.net/manual/license.html) | 
| [Checkstyle](http://checkstyle.sourceforge.net) | [GNU Lesser General Public License](http://checkstyle.sourceforge.net/license.html)|
| [PMD](http://pmd.sourceforge.net) | [BSD-style](http://pmd.sourceforge.net/pmd-5.3.2/license.html)|

## Contact
team@sleekbyte.com