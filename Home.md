Welcome to the Qt-SESAM wiki!

# Build for Linux

(Works with Xubuntu 14.10, Qt 5.4, GCC 4.9.1)

```
$ apt-get install qtcreator qt5-dev qttools5-dev-tools g++ libcrypto++-dev
$ git clone git@github.com:ola-ct/Qt-SESAM.git
$ cd Qt-SESAM
$ lrelease ctSESAM.pro
```

Open .pro file in newly created directory "Qt-SESAM" with Qt Creator.

Accept proposed Qt project configuration.

Press F5 to compile and run in debug mode.