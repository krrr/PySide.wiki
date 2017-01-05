###links
https://bugreports.qt.io/browse/PYSIDE
https://code.qt.io/cgit/pyside/pyside.git/log/
https://code.qt.io/cgit/pyside/pyside-setup.git/log/
https://www.archlinux.org/packages/community-testing/i686/python2-pyside/

```cmd
set PATH=F:\apps\qt\4.8\lib;%PATH%
call "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x86
python setup.py build --qmake=F:\apps\qt\4.8\bin\qmake.exe
pause
```

### bugs
```python
>>> class A(QObject): pass
>>> A.a = 1
>>> A.a
1
>>> A.a = 2
>>> A.a
1

>>> MSG.__getattribute__ == QObject.__getattribute__
False
>>> MSG.__getattribute__ == object.__getattribute__
True
```

### examples
```
broken:
examples\tools\qtdemo\
examples\hyperui\hyperuilib
svg icons
QAbstractItemView.viewOptions().font
self.view.selectionModel().selectionChanged.connect(self.updateActions)

intresting:
mandelbrot
pixelator
```