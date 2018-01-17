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
не забыть добавить в PATH папку с драйверами! чтобы проверить что правильная папка добавлена в PATH нужно скопировать ее и в новом окне терминала сделать ей cd и dir чтобы увидеть, что вебдрайвера лежат именно там
```
C:\Users\elena.efremova.DIR>cd C:\Users\elena.efremova.DIR\webdrivers

C:\Users\elena.efremova.DIR\webdrivers>dir
 Volume in drive C is OSDisk
 Volume Serial Number is 42DC-4F3A

 Directory of C:\Users\elena.efremova.DIR\webdrivers

17.01.2018  17:10    <DIR>          .
17.01.2018  17:10    <DIR>          ..
17.01.2018  17:10         6 403 584 chromedriver.exe
17.01.2018  15:52         5 890 697 geckodriver.exe
               2 File(s)     12 294 281 bytes
               2 Dir(s)  88 711 909 376 bytes free

C:\Users\elena.efremova.DIR\webdrivers>
```
и перезапустить сервер