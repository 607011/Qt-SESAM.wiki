# Build for Linux

## Prerequisites/General remarks

 * Qt ≥ 5.3 including the modules "concurrent", "network" and "test"
 * C++ compiler that supports C++11, e.g. GCC C++ ≥ 4.6

## Xubuntu 14.10

(Any other recent Ubuntu should also work.)

On your console execute the following commands:

 1. To install missing packages:

  ```
  sudo apt-get install qt5-default qttools5-dev-tools g++
  ```

  Optionally: ```sudo apt-get install qtcreator```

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
  lrelease Qt-SESAM/Qt-SESAM.pro
  ```

 5. To build

  ```
  qmake
  make
  make check
  ```

Alternatively to step 5, you may open the .pro file in newly the created directory "Qt-SESAM", accept the proposed Qt project configuration, and press F5 to compile and run in debug mode.


## openSUSE Tumbleweed / Fedora

Install needed Qt5 libraries and tools:

```
sudo zypper install libqt5-qtbase-common-devel \
  libqt5-qttools-devel \
  libQt5Concurrent-devel \
  libQt5Network-devel \
  libQt5Test-devel 
```

Clone repository:

```
git clone git://github.com/ola-ct/Qt-SESAM.git
```

Build Qt-SESAM:

```
cd Qt-SESAM
lrelease Qt-SESAM/Qt-SESAM.pro
make clean
find . -type f -name Makefile -exec rm {} \;
qmake-qt5
make
```

Optionally install Qt Creator:

```
sudo zypper install qt-creator
```