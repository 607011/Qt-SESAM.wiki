# How to contribute

The Qt-SESAM team would be glad if you like to contribute to the code. To do so, please [fork](https://help.github.com/articles/fork-a-repo/) the repository, [create a clone](https://help.github.com/articles/cloning-a-repository/) of the forked repository on your local computer, add your code, test it thoroughly, check in your changes, then send us a [pull request](https://help.github.com/articles/using-pull-requests/) with the proposed changes.

## Coding guidelines

Please adhere to the following C++ code style to maintain consistency across all .h and .cpp files:
 
 - Use [Stroustrup's indentation style](https://en.wikipedia.org/wiki/Indent_style#Variant:_Stroustrup) with two (2) spaces per indent:
   * Put curly braces on _same_ line for `for`/`while`/`if`….
   * Put curly braces on _next_ line for function, `class` and `struct` definitions.
   * Do not indent braces further than the preceding line.
   * Do not use a "cuddled" `else`, i.e. an `else` on the same line after the closing curly brace of `if` block.
   * Enclose single-line blocks with curly braces, e.g. after `if` or `else`. Exception: A single-line block with only a `return` doesn't need to be enclosed with braces.
 - Use `void` to denote an empty argument list, e.g. `int generateUid(void)`.
 - Use [CamelCase](https://en.wikipedia.org/wiki/CamelCase) identifiers with first character in lowercase for variables (`thisIsAVariable`), in uppercase for classes and constants/enums (`MyClass`, `MyConstant`).
 - Don't use underscores in identifiers (`disallowed_name_or_method`, `_alsoUnwanted`).
 - Use private member variables managed by a `QScopedPointer` pointing to a separate class (see [Using Private Classes and D-Pointers](http://zchydem.enume.net/2010/01/19/qt-howto-private-classes-and-d-pointers/), concise example in [tcpclient.h](https://github.com/ola-ct/Qt-SESAM/blob/master/Qt-SESAM/tcpclient.h)/[tcpclient.cpp](https://github.com/ola-ct/Qt-SESAM/blob/master/Qt-SESAM/tcpclient.cpp)).
 - Omit [type hints in identifiers](https://en.wikipedia.org/wiki/Hungarian_notation) (e.g. `pszName` to identify a pointer to a zero-terminated string is not acceptable).
 - Bind `*` and `&` in types/declarations to identifier (e.g. `int *value = Q_NULLPTR`;) and right `const`/`volatile` (e.g. `int *const *value`;).
 - Use speaking identifiers.
 - Header files have to be suffixed by .h, C++ code files by .cpp.
 - Please implement all functionality in .cpp files, not in the header files.

## Licenses

Qt-SESAM is licensed under the [GNU General Public License v3](https://github.com/ola-ct/Qt-SESAM/blob/master/LICENSE) or later. So please take care not to use (third-party) code which doesn't comply to this license. 