```cmd
set PATH=F:\apps\qt\4.8\lib;%PATH%
call "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x86
python setup.py build --qmake=F:\apps\qt\4.8\bin\qmake.exe
pause
```

### bugs
```
>>> class A(QObject): pass
>>> A.a = 1
>>> A.a
1
>>> A.a = 2
>>> A.a
1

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