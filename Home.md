### links
* https://bugreports.qt.io/browse/PYSIDE
* https://code.qt.io/cgit/pyside/pyside.git/log/
* https://code.qt.io/cgit/pyside/pyside-setup.git/log/


```cmd
set PATH=F:\apps\qt\4.8\lib;%PATH%
call "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x86
python setup.py build --qmake=F:\apps\qt\4.8\bin\qmake.exe
pause
```

### bugs
...

### examples
```
broken:
richtext/textobject: multi inherit, interface
itemviews/chart: `QAbstractItemView.viewOptions().font`
editabletreemodel: `self.view.selectionModel().selectionChanged.connect(self.updateActions)`

intresting:
hyperui
mandelbrot
pixelator
```