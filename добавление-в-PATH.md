nightwatch был установлен успешно, но не запускался из cmd, ошибка: 
```
'nightwatch' is not recognized as an internal or external command, operable program or batch file.
```
npm install выдавал следующее:
```
npm WARN saveError ENOENT: no such file or directory, open 'C:\Users\elena.efremova.DIR\package.json'
npm WARN enoent ENOENT: no such file or directory, open 'C:\Users\elena.efremova.DIR\package.json'
npm WARN elena.efremova.DIR No description
npm WARN elena.efremova.DIR No repository field.
npm WARN elena.efremova.DIR No README data
npm WARN elena.efremova.DIR No license field.
```
отсюда мы делаем вывод, что папка не добавлена в path, поэтому добавляем ее
``` 
$ setx path "%path%;C:\Users\elena.efremova.DIR\AppData\Roaming\npm
```