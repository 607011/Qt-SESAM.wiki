# Build for Mac OS X

Prerequisites: Mac OS X, Xcode, [Qt 5.4](Build for Mac OS X)


## Ensuring pristine builds

In some cases `qmake` doesn't rebuild the Makefiles correctly after updating the repo with `git pull`. This may lead to compiler, linker and runtime errors. To prevent these please execute

```
make clean
find . -type f -name Makefile -exec rm {} \;
```

before proceeding with `qmake` (see below).

## Clone repository

```
git clone git://github.com/ola-ct/Qt-SESAM.git
```

## Build Qt-SESAM

```
cd Qt-SESAM
lrelease Qt-SESAM/Qt-SESAM.pro
qmake
make
```
