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
