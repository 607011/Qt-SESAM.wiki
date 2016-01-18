# How to contribute

The Qt-SESAM team would be glad if you like to contribute to the code. To do so, please [fork](https://help.github.com/articles/fork-a-repo/) the repository, [create a clone](https://help.github.com/articles/cloning-a-repository/) of the forked repository on your local computer, add your code, test it thoroughly, check in your changes, then send us a [pull request](https://help.github.com/articles/using-pull-requests/) with the proposed changes.

## Coding guidelines

Please adhere to the following C++ code style:
 
 - 2 spaces per indent
 - braces on same line for `for`/`while`/`if`...
 - braces on next line for function and class definitions
 - camelcase identifiers with first character in lowercase for variables (`thisIsAVariable`), in uppercase for classes and constants (`MyClass`, `MyConstant`)
 - no underscores in identifiers (`disallowed_variable_name`, `_also_unwanted`)
 - private member variables managed by a `QScopedPointer` pointing to a separate class (see [Using Private Classes and D-Pointers](http://zchydem.enume.net/2010/01/19/qt-howto-private-classes-and-d-pointers/), concise example in [tcpclient.h](https://github.com/ola-ct/Qt-SESAM/blob/master/Qt-SESAM/tcpclient.h)/[tcpclient.cpp](https://github.com/ola-ct/Qt-SESAM/blob/master/Qt-SESAM/tcpclient.cpp))
 - no type hints in identifiers (e.g. `pszName` to identify a pointer to a zero-terminated string is not acceptable)
