```cmd
set PATH=F:\apps\qt\4.8\lib;%PATH%
call "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x86
python setup.py build --qmake=F:\apps\qt\4.8\bin\qmake.exe
pause
```
