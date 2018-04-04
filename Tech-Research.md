Tech research for the application


## Python

### Programming mistake 1
Using a local var for objects that we want to remain after the end of the method

https://stackoverflow.com/questions/24090239/qwidget-window-disappears

> you need to store object of newly created window in a member variable, other wise as soon as the method finishes with the execution, local variables will be destroyed by the Python Garbage Collector.

## Qt

* http://doc.qt.io/qt-5/desktop-integration.html
* http://doc.qt.io/qt-5/qerrormessage.html
* QToolTip
  * Tool tips (balloon help) for any widget
* QWhatsThis
  * Simple description of any widget, i.e. answering the question "What's This?
* http://doc.qt.io/qt-5/stylesheet-reference.html
  * ~~http://doc.qt.io/qt-5/qstyle.html~~ - we probably don't want to change this as the default is that the style best suited for the platform is chosen. (But we can use QStyleSheet)
* Tracking user inactivity: https://stackoverflow.com/questions/21901394/qt-track-when-a-user-has-been-idle-from-the-computer

### QGraphicsTextItem

https://stackoverflow.com/questions/37736412/set-qgraphicstextitem-text-contents-of-exact-height-and-width?rq=1

https://stackoverflow.com/questions/47824717/qgraphicstextitem-increasing-size-equally-in-both-directions-left-and-right/

### Showing the systray (or other) menu programmatically

This is possible to use but does not look nice in the GUI:
```
self.tray_icon.contextMenu().popup(QtGui.QCursor.pos())
self.tray_icon.show()
```

### Notifications

https://wiki.archlinux.org/index.php/Desktop_notifications

### Audio

http://doc.qt.io/qt-5/audiooverview.html

Alternatives:

Class | Volume? | Problems
---|---|---
QSound | No | Some (wav) files gives a static noise
QSoundEffect | Yes | Some (wav) files gives a short static noise and then the application crashes with "SIGSEGV"
QMediaPlayer | Yes | No sound, are we using it the right way?

QMediaPlayer:

    media = QtMultimedia.QMediaContent(QtCore.QUrl.fromLocalFile(audio_path_str))
    media_player = QtMultimedia.QMediaPlayer(self)
    media_player.setMedia(media)
    media_player.play()

QSound:

    QtMultimedia.QSound.play(audio_path_str)



## PyQt

* Signals: http://pyqt.sourceforge.net/Docs/PyQt5/signals_slots.html#PyQt5.QtCore.pyqtSignal

### Using Python's SQLite module or using Qt's SQLite ORM

We have decided to use Python's SQLite module rather than Qt's system for a couple of reasons:
* Python's SQLite module was recommended by people in the pyqt@freenode IRC chat room (in most cases, unless dealing with longer lists)
* Python's SQLite module has better documentation, Qt's SQLite documentation lacks examples
* Qt's SQLite is a bit difficult to understand
* Python is often the reason that people are interested in our project and people are more likely to be interested in working with code that is closer to Python than to Qt

### Example PyQt projects

* **https://github.com/altendky/graham**
* https://github.com/search?l=Python&q=stars%3A%3E1&s=stars&type=Repositories
* https://github.com/altendky/st

## Building and Packaging

Different alternatives for building and packaging

https://blog.ionelmc.ro/2014/05/25/python-packaging/

### PyInstaller

[PyInstaller](http://www.pyinstaller.org/) can be used to build executable files

You have to be using the platform that you are building the executables for

### py2exe

http://www.py2exe.org/

### cx_freeze

https://anthony-tuininga.github.io/cx_Freeze/

### AppImage

Maybe not the best solution:

> Due to the way Python imports work and due to the way Python packages are installed on Debian and Ubuntu, it is not trivial to create working AppDirs from them.

https://github.com/probonopd/AppImages/tree/master/recipes

https://github.com/AppImage/AppImageKit/wiki/Creating-AppImages

## Documentation

Switching to RST? http://docs.python-guide.org/en/latest/writing/documentation/

## Automated testing

https://www.slant.co/versus/9148/9149/~unittest_vs_pytest

https://stackoverflow.com/questions/1616228/pyqt-gui-testing

Testing debian packages built with Travis: http://travis.debian.net/

http://luisquintanilla.me/2018/02/18/testing-deploying-python-projects-travisci/

### unittest

At the time of writing we are using unittest rather than pytest. The reasons for this choice:
* unittest is included in the standard library for Python
  * this means that extra dependencies does not have to be added which makes the build process easier

https://www.pythonsheets.com/notes/python-tests.html

#### unittest.mock

https://docs.python.org/3/library/unittest.mock.html

### pytest


## CI

https://github.com/codecov/example-python

https://github.com/audreyr/how-to/blob/master/python/use_coverage_with_unittest.rst


## Branches

https://softwareengineering.stackexchange.com/questions/133156/when-using-git-is-using-the-master-branch-for-active-development-advisable

https://softwareengineering.stackexchange.com/questions/312022/the-trend-of-the-develop-branch-going-away

