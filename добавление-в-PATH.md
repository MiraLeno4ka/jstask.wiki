nightwatch был установлен успешно, но не запускался из cmd, ошибка: 
```
'nightwatch' is not recognized as an internal or external command, operable program or batch file.
```
npm install nightwatch -g выдавал следующее:
```
C:\Users\elena.efremova.DIR\AppData\Roaming\npm\nightwatch -> C:\Users\elena.efremova.DIR\AppData\Roaming\npm\node_modules\nightwatch\bin\nightwatch
+ nightwatch@0.9.19
updated 1 package in 7.727s
```
но раз команда nightwatch не работает, то [отсюда](https://stackoverflow.com/questions/9587665/nodejs-cannot-find-installed-module-on-windows/9588052#9588052) мы делаем вывод, что папка не добавлена в path, поэтому добавляем ее
``` 
$ setx path "%path%;C:\Users\elena.efremova.DIR\AppData\Roaming\npm
```
не забыть добавить в PATH папку с драйверами! и перезапустить сервер