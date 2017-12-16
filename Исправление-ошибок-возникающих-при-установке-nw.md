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
возвращает метонахождения:
```
C:\Python37\python.exe
``` 
и устанавливаем:
```
setx PYTHON "C:\Python37\python.exe"
```
проверяем установилась ли переменная: **открываем новую консоль** и:
```
C:\Users\lena>echo %PYTHON%
C:\Python37\python.exe
``` 
при npm install осталась та же ошибка, наверно, нужен Python 2.7
установили Python 2.7 с помощью команды 
```
choco install python --version 2.7.2
```
но при вызове команды вызывается другая версия (3), заходим в папку, где установлена версия 2.7,
```
cd C:\PYTHON27
```
печатаем что в ней есть
```
dir
```
понимаем, что полный путь к версии 2.7 
```
C:\PYTHON27\python.exe
``` 
вносим его в переменную окружения python:
```
setx PYTHON "C:\Python27\python.exe"
```
больше ошибок с Pythonom нет, теперь другие ошибки...
```
C:\Users\lena\nightwatch\node_modules\node-expat\build\deps\libexpat\expat.vcxp
roj(20,3): error MSB4019: импортированный проект "C:\Microsoft.Cpp.Default.prop
s" не обнаружен. Проверьте путь в объявлении <Import> и наличие файла на диске.
gyp ERR! build error
gyp ERR! stack Error: `C:\Windows\Microsoft.NET\Framework\v4.0.30319\msbuild.exe
` failed with exit code: 1
gyp ERR! stack     at ChildProcess.onExit (C:\Program Files\nodejs\node_modules\
npm\node_modules\node-gyp\lib\build.js:258:23)
gyp ERR! stack     at emitTwo (events.js:126:13)
gyp ERR! stack     at ChildProcess.emit (events.js:214:7)
gyp ERR! stack     at Process.ChildProcess._handle.onexit (internal/child_proces
s.js:198:12)
gyp ERR! System Windows_NT 6.2.9200
gyp ERR! command "C:\\Program Files\\nodejs\\node.exe" "C:\\Program Files\\nodej
s\\node_modules\\npm\\node_modules\\node-gyp\\bin\\node-gyp.js" "rebuild"
gyp ERR! cwd C:\Users\lena\nightwatch\node_modules\node-expat
gyp ERR! node -v v8.9.3
gyp ERR! node-gyp -v v3.6.2
gyp ERR! not ok
npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! node-expat@2.3.16 install: `node-gyp rebuild`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the node-expat@2.3.16 install script.
npm ERR! This is probably not a problem with npm. There is likely additional log
ging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\lena\AppData\Roaming\npm-cache\_logs\2017-12-16T19_51_40_4
31Z-debug.log
```
попробуем установить [по-другому](https://github.com/nightwatchjs/nightwatch/wiki/Windows-Quick-Start)
```
Under C:\dev create a new folder called nightwatch.
Got to Start > Run > and type 'cmd' to get a console window.
Type npm install nightwatch and note the location and structure of the install.
```
создаем папку
```
C:\Users\lena\nightwatch>cd C:\

C:\>md dev

C:\>cd dev

C:\dev>
```
В итоге установили [вот так](http://doc.artofweb.ru/doc/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0_%D0%B8_%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5_NightWatchjs):
```
C:\dev\nightwatch>npm install nightwatch -g
C:\Users\lena\AppData\Roaming\npm\nightwatch -> C:\Users\lena\AppData\Roaming\np
m\node_modules\nightwatch\bin\nightwatch
+ nightwatch@0.9.19
added 111 packages in 7.271s
```
проверяем, что он установлен
```
C:\dev\nightwatch>nightwatch

There was an error while starting the test runner:

Error: Cannot read source folder: C:\dev\nightwatch\examples\tests
    at C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\lib\runner\run.
js:203:21
    at C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\lib\runner\walk
.js:97:18
    at FSReqWrap.oncomplete (fs.js:152:21)
```
ЭТО УСПЕХ!