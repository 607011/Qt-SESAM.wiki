# Qt SESAM

c't SESAM Password Manager (Qt version)

**Download current version: [2.0.1-ALPHA3](https://github.com/ola-ct/Qt-SESAM/releases/tag/v2.0.1-ALPHA3)**

# Build for Windows

Prerequisites: Windows 7 or later, Visual Studio C++ Express/Community Edition 2010 or later, Qt 5.4 or later.

In Qt console window do the following:

 1. To clone the repository (beforehand `cd` to a directory of your choice to store the cloned repository):

  ```
  git clone git://github.com/ola-ct/Qt-SESAM.git
  ```

 2. To enter project directory:

  ```
  cd Qt-SESAM
  ```

 4. To update the language files (currently only for German)
 
  ```
  lrelease ctSESAM.pro
  ```

With Qt Creator you can now open the .pro file in newly the created directory "Qt-SESAM".

Accept the proposed Qt project configuration.

Press F5 to compile and run in debug mode.


# Build for Linux

(Works with Xubuntu 14.10, Qt 5.4, GCC 4.9.1)

On your console execute the following commands:

 1. To install missing packages:

  ```
  sudo apt-get install qtcreator qt5-default qttools5-dev-tools g++ libcrypto++-dev
  ```

 2. To clone the repository (beforehand `cd` to a directory of your choice to store the cloned repository):

  ```
  git clone git://github.com/ola-ct/Qt-SESAM.git
  ```

 3. To enter project directory:

  ```
  cd Qt-SESAM
  ```

 4. To update the language files (currently only for German)
 
  ```
  lrelease ctSESAM.pro
  ```

With Qt Creator you can now open the .pro file in newly the created directory "Qt-SESAM".

Accept the proposed Qt project configuration.

Press F5 to compile and run in debug mode.