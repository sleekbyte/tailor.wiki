![Tailor](https://cloud.githubusercontent.com/assets/1350704/9867389/18ae2e06-5b3b-11e5-9b37-72a3e9621b9c.png)

# Features
* [Rules](https://github.com/alykhank/tailor/wiki/Rules)
* [Automatic Xcode Integration](#automatic-xcode-integration)
* [Disable violations within Source Code](#disable-violations-within-source-code)
* [Colourized Output](#colourized-output)

### Automatic Xcode Integration
Tailor can be integrated with Xcode projects using the `--xcode` option.
```bash
tailor --xcode /path/to/demo.xcodeproj/
```

### Disable violations within Source Code
Violations on a specific line may be disabled with a **trailing** single-line comment.
```swift
import Foundation; // tailor:disable
```

### Colourized Output
Tailor uses the following colour schemes to format CLI output:

* **Dark theme** (enabled by default)
<img width="962" alt="dark-color" src="https://cloud.githubusercontent.com/assets/1791760/9807444/fde82de6-5870-11e5-9e20-05a9d736e136.png">
* **Light theme** (enabled via `--invert-color` option)
<img width="962" alt="light-color" src="https://cloud.githubusercontent.com/assets/1791760/9807312/129ce45e-586f-11e5-8e26-fe818af0ec09.png">
* **No colour theme** (enabled via `--no-color` option)
<img width="962" alt="no-color" src="https://cloud.githubusercontent.com/assets/1791760/9807318/261811d4-586f-11e5-9010-0e627431bbb9.png">

# Environment
* [Java version 8 update 45](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
* [Homebrew](http://brew.sh)
* [Gradle](https://gradle.org) (optional) 

# Developers
Please review the [guidelines for contributing](https://github.com/alykhank/tailor/blob/master/CONTRIBUTING.md) to this repository.

# External Tools and Libraries

### Development & Runtime
| Tool  | License |
| ------------- | ------------- |
| [ANTLR 4.5](https://theantlrguy.atlassian.net/wiki/display/ANTLR4/Home)  | [The BSD License](http://www.antlr.org/license.html) |
| [Apache Commons CLI](http://commons.apache.org/proper/commons-cli/) | [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0) |
| [Jansi](https://github.com/fusesource/jansi) | [Apache License, Version 2.0](https://github.com/fusesource/jansi/blob/master/license.txt) |
| [Xcodeproj](https://github.com/CocoaPods/Xcodeproj) | [MIT](https://github.com/CocoaPods/Xcodeproj/blob/master/LICENSE) |

### Development Only
| Tool  | License |
| ------------- | ------------- |
| [Gradle](https://gradle.org)  | [Apache License, Version 2.0](http://gradle.org/license/) |
| [Travis CI](https://travis-ci.org)| [Free for Open Source Projects] (https://travis-ci.com/plans) |
| [Mockito](http://mockito.org) | [MIT](https://code.google.com/p/mockito/wiki/License) |
| [JUnit](http://junit.org) | [Eclipse Public License 1.0](http://junit.org/license) |
| [Java Hamcrest](http://hamcrest.org/JavaHamcrest/) | [The BSD 3-Clause License](http://opensource.org/licenses/BSD-3-Clause) |
| [FindBugs](http://findbugs.sourceforge.net) | [GNU Lesser General Public License](http://findbugs.sourceforge.net/manual/license.html) |
| [Checkstyle](http://checkstyle.sourceforge.net) | [GNU Lesser General Public License](http://checkstyle.sourceforge.net/license.html) |
| [PMD](http://pmd.sourceforge.net) | [BSD-style](http://pmd.sourceforge.net/pmd-5.3.2/license.html) |
| [pre-commit](http://pre-commit.com) | [MIT](https://github.com/pre-commit/pre-commit/blob/master/LICENSE) |
| [Bundler](http://bundler.io) | [MIT](https://github.com/bundler/bundler/blob/master/LICENSE.md) |