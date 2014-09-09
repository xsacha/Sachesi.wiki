You can build this on any platform that **supports Qt 5.2 or higher**.
Note: To workaround the SpinBox bug in Qt5.2, please uncomment the lines in the SpinBox of VersionUpdate.qml. Or, use Qt5.3+.

Known working platforms: Windows, Linux, OSX, BSD, Blackberry 10, Android and iOS.

Known working architectures: x86 and ARM on all platforms.

If you want to use Qt4.8 - Qt 5.2 instead, please checkout v1.4.0.

Below are instructions for the primary platforms:

## Linux (Ubuntu 14.04)
1. sudo apt-get install qt5-qmake qtdeclarative5-settings-plugin qtdeclarative5-controls-plugin qtdeclarative5-dialogs-plugin qtdeclarative5-quicklayouts-plugin qtdeclarative5-window-plugin
2. In the same directory as Sachesi.pro: qmake && make -j4
3. ./Sachesi

## Windows

You can compile this project with either MinGW or MSVC (2010, 2012 and 2013 have been tested).

1. Either install the latest Qt with MinGW from qt-project.org or install Qt and Visual Studio.
2. Install OpenSSL to C:\OpenSSL. For MinGW, I use: www.wittfella.com/openssl and for MSVC, I use: http://www.npcglib.org/~stathis/blog/precompiled-openssl/
3. Open Sachesi.pro in QtCreator.
4. Adjust the hardcoded paths set in QML.qrc to point to your qml files.
5. Run

## OSX
1. Install the latest XCode.
2. Install the latest Qt from qt-project.org.
3. Install 'brew'.
4. Install libusb from brew.
5. You should be able to open Sachesi.pro in QtCreator and run it.