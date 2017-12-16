после запуска npm install получили ошибку:
```
gyp ERR! stack Error: Can't find Python executable "python", you can set the PYTHON env variable.
```
 => необходимо поставить python (от имени администратора):
```
choco install python --pre
```
после установки pythona проверяем, что он установлен: набираем python в cmd (нужно открыть новую cmd), выход из pythona 
```
exit()
```
теперь после запуска возникает ошибка:
```
gyp ERR! stack Error: Can't find Python executable "C:\Python37\python.EXE", you can set the PYTHON env variable.
``` 
=> npm install ищет python по этому пути C:\Python37\python.EXE, но не находит, нужно положить в переменную окружения (environment variable) PYTHON верный путь к Python. В начале посмотрим что лежит в переменной PYTHON сейчас, для этого набираем:
```
C:\Users\lena\nightwatch>echo %PYTHON%
%PYTHON%
```
%PYTHON% - windows возвращает саму переменную = ее нет, 
узнаем где лежит программа python:
```
C:\Users\lena\nightwatch>where.exe python
```
возвраает метонахождения:
```
C:\Python37\python.exe
``` 
проверяем установилась ли переменная: **открываем новую консоль** и:
```
C:\Users\lena>echo %PYTHON%
C:\Python37\python.exe
``` 
УСПЕХ!

