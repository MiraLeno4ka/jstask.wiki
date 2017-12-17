
создаем файл test.js
```
C:\Users\lena>md example

C:\Users\lena>cd example

C:\Users\lena\example>echo 1 >> test.js

C:\Users\lena\example>dir
 Том в устройстве C не имеет метки.
 Серийный номер тома: 6C81-6880

 Содержимое папки C:\Users\lena\example

16.12.2017  23:16    <DIR>          .
16.12.2017  23:16    <DIR>          ..
16.12.2017  23:16                 4 test.js
               1 файлов              4 байт
               2 папок  58 154 086 400 байт свободно
```

и вставляем туда код с [сайтa](http://nightwatchjs.org/)
```
module.exports = {
  'Demo test Google' : function (client) {
    client
      .url('http://www.google.com')
      .waitForElementVisible('body', 1000)
      .assert.title('Google')
      .assert.visible('input[type=text]')
      .setValue('input[type=text]', 'rembrandt van rijn')
      .waitForElementVisible('button[name=btnG]', 1000)
      .click('button[name=btnG]')
      .pause(1000)
      .assert.containsText('ol#rso li:first-child',
        'Rembrandt - Wikipedia')
      .end();
  }
};
```
запускаем тест в папке 
```
C:\Users\lena\example
```
команда запуска теста:
```
nightwatch -t test.js
```
выводит:
```
C:\Users\lena\example>nightwatch -t test.js
Error: ENOENT: no such file or directory, scandir 'C:\Users\lena\example\example
s\pages'
    at Object.fs.readdirSync (fs.js:904:18)
    at loadPageObjects (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatc
h\lib\core\api.js:426:24)
    at Object.module.exports.load (C:\Users\lena\AppData\Roaming\npm\node_module
s\nightwatch\lib\core\api.js:554:7)
    at new Nightwatch (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch
\lib\index.js:42:18)
    at Object.exports.client (C:\Users\lena\AppData\Roaming\npm\node_modules\nig
htwatch\lib\index.js:528:10)
    at ClientManager.init (C:\Users\lena\AppData\Roaming\npm\node_modules\nightw
atch\lib\runner\clientmanager.js:16:34)
    at TestSuite.setupClient (C:\Users\lena\AppData\Roaming\npm\node_modules\nig
htwatch\lib\runner\testsuite.js:46:15)
    at new TestSuite (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\
lib\runner\testsuite.js:29:8)
    at Runner.runTestModule (C:\Users\lena\AppData\Roaming\npm\node_modules\nigh
twatch\lib\runner\run.js:78:48)
    at runNextModule (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\
lib\runner\run.js:240:28)

There was an error while starting the test runner:

TypeError: Cannot read property 'api' of undefined
    at ClientManager.api (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwa
tch\lib\runner\clientmanager.js:165:26)
    at TestSuite.setupClient (C:\Users\lena\AppData\Roaming\npm\node_modules\nig
htwatch\lib\runner\testsuite.js:47:15)
    at new TestSuite (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\
lib\runner\testsuite.js:29:8)
    at Runner.runTestModule (C:\Users\lena\AppData\Roaming\npm\node_modules\nigh
twatch\lib\runner\run.js:78:48)
    at runNextModule (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\
lib\runner\run.js:240:28)
    at C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\lib\runner\run.
js:285:9
    at C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\node_modules\q\
q.js:1229:26
    at _fulfilled (C:\Users\lena\AppData\Roaming\npm\node_modules\nightwatch\nod
e_modules\q\q.js:834:54)
    at self.promiseDispatch.done (C:\Users\lena\AppData\Roaming\npm\node_modules
\nightwatch\node_modules\q\q.js:863:30)
    at Promise.promise.promiseDispatch (C:\Users\lena\AppData\Roaming\npm\node_m
odules\nightwatch\node_modules\q\q.js:796:13)
```
это провал!

запускаем selenium-server
```
 java -jar selenium-server-standalone-3.8.1.jar
```
добавляем в папку example файл конфигурации nightwatch.json (чтобы nw знал к какому порту обращаться для взаимодействия с сервером selenium-server-standalone, сервер выполняет команды переданные nw, например, открыть браузер, кликнуть по картинке и тп, в файле конфигурации указано еще много доп информации)
```
{
  "src_folders" : ["tests"],
  "output_folder" : "reports",
  "custom_commands_path" : "",
  "custom_assertions_path" : "",
  "page_objects_path" : "",
  "globals_path" : "",

  "selenium" : {
    "start_process" : false,
    "server_path" : "",
    "log_path" : "",
    "port" : 4444,
    "cli_args" : {
      "webdriver.chrome.driver" : "",
      "webdriver.gecko.driver" : "",
      "webdriver.edge.driver" : ""
    }
  },

  "test_settings" : {
    "default" : {
      "launch_url" : "http://localhost",
      "selenium_port"  : 4444,
      "selenium_host"  : "localhost",
      "silent": true,
      "screenshots" : {
        "enabled" : false,
        "path" : ""
      },
      "desiredCapabilities": {
        "browserName": "firefox",
        "marionette": true
      }
    },

    "chrome" : {
      "desiredCapabilities": {
        "browserName": "chrome"
      }
    },

    "edge" : {
      "desiredCapabilities": {
        "browserName": "MicrosoftEdge"
      }
    }
  }
}
```
запускаем тесты еще раз
```
C:\Users\lena\example>nightwatch -t test.js

[Test] Test Suite
=====================

Running:  Demo test Google

Error retrieving a new session from the selenium server

Connection refused! Is selenium server started?
{ value:
   { message: 'Unable to create new service: GeckoDriverService\nBuild info: ver
sion: \'3.8.1\', revision: \'6e95a6684b\', time: \'2017-12-01T19:05:32.194Z\'\nS
ystem info: host: \'YPA\', ip: \'192.168.48.1\', os.name: \'Windows 8\', os.arch
: \'x86\', os.version: \'6.2\', java.version: \'1.8.0_151\'\nDriver info: driver
.version: unknown',
     error: 'session not created' },
  status: 33 }
```
уже лучше
эта ошибка 
```
Connection refused! Is selenium server started?
```
означает, что на порте 4444 selenium-server не слушает, будем разбираться, кажется, мы неправильно запустили selenium-server.
проверим кто-нибудь занял порт 4444
```
$ netstat -na | findstr 4444
  TCP    0.0.0.0:4444           0.0.0.0:0              LISTENING
  TCP    [::]:4444              [::]:0                 LISTENING
```
да, порт прослушивается какой-то программой

после перезагрузки компа команда
```
$ netstat -na | findstr 4444
```
ничего не выводит, значит порт свободен

запускаем сервер 
```

C:\Users\lena>cd selenium-server

C:\Users\lena\selenium-server>java -jar selenium-server-standalone-3.8.1.jar
10:47:22.123 INFO - Selenium build info: version: '3.8.1', revision: '6e95a6684b
```
сервер запустился
```
...
2017-12-17 10:47:23.004:INFO:osjs.Server:main: Started @1278ms
10:47:23.005 INFO - Selenium Server is up and running
```
селениум-сервер не завершает свою работу, это означает, что сервер работает в постоянном режиме, прослушивает порт и ждет команд и будет работать до закрытия cmd.
открываем новую cmd запускаем тесты, та же ошибка
```
Error retrieving a new session from the selenium server

Connection refused! Is selenium server started?
{ value:
   { message: 'Unable to create new service: GeckoDriverService\nBuild info: version: \'3.8.1\', revision: \'6e95a6684b\', time: \'2017-12-01T19:05:32.194Z\'\nSystem info: host: \'YPA\', ip: \'192.168.48.1\', os.name: \'Windows 8\', os.arch: \'x86\', os.version: \'6.2\', java.version: \'1.8.0_151\'\nDriver info: driver.version: unknown',
     error: 'session not created' },
  status: 33 }
```

Скачаем [отсюда](https://github.com/mozilla/geckodriver/releases) web-driver для firefox [windows 64-bit](https://github.com/mozilla/geckodriver/releases/download/v0.19.1/geckodriver-v0.19.1-win64.zip) (веб-драйвер - это такая программа, с помощью которой селиниум-сервер управляет конкретным браузером, для хром свой веб-драйвер, для firefox - свой)
Распаковываем архив, устанавливаем веб-драйвер
```
C:\Users\lena\example>echo %PATH%
C:\Python37\Scripts\;C:\Python37\;C:\Program Files (x86)\Common Files\Intel\Shar
ed Libraries\redist\intel64\compiler;C:\ProgramData\Oracle\Java\javapath;C:\Wind
ows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowe
rShell\v1.0\;C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\Manageme
ntStudio\;C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\;C:\Program
 Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files (x86)\Microsoft SQL
 Server\110\DTS\Binn\;C:\Program Files (x86)\Skype\Phone\;C:\Program Files\nodej
s\;C:\ProgramData\chocolatey\bin;C:\Program Files\Git\cmd;C:\Users\lena\AppData\
Local\Programs\Git\cmd;C:\Users\lena\AppData\Roaming\npm

C:\Users\lena\example>cd ..

C:\Users\lena>md webdrivers

C:\Users\lena>cd webdrivers

C:\Users\lena\webdrivers>copy C:\Users\lena\Downloads\geckodriver-v0.19.1-win64\
geckodriver.exe .
Скопировано файлов:         1.

C:\Users\lena\webdrivers>dir
 Том в устройстве C не имеет метки.
 Серийный номер тома: 6C81-6880

 Содержимое папки C:\Users\lena\webdrivers

17.12.2017  11:25    <DIR>          .
17.12.2017  11:25    <DIR>          ..
17.12.2017  11:17         5 890 697 geckodriver.exe
               1 файлов      5 890 697 байт
               2 папок  58 582 437 888 байт свободно
```
так мы добавили папку C:\Users\lena\webdrivers в path
```
C:\Users\lena\webdrivers>setx path "%path%;C:\Users\lena\webdrivers"

Успех. Указанное значение сохранено.
```
проверяем есть ли эта папка в path
```
C:\Users\lena>echo %PATH%
C:\Python37\Scripts\;C:\Python37\;C:\Program Files (x86)\Common Files\Intel\Shar
ed Libraries\redist\intel64\compiler;C:\ProgramData\Oracle\Java\javapath;C:\Wind
ows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowe
rShell\v1.0\;C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\Manageme
ntStudio\;C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\;C:\Program
 Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files (x86)\Microsoft SQL
 Server\110\DTS\Binn\;C:\Program Files (x86)\Skype\Phone\;C:\Program Files\nodej
s\;C:\ProgramData\chocolatey\bin;C:\Program Files\Git\cmd;C:\Python37\Scripts\;C
:\Python37\;C:\Program Files (x86)\Common Files\Intel\Shared Libraries\redist\in
tel64\compiler;C:\ProgramData\Oracle\Java\javapath;C:\Windows\system32;C:\Window
s;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Progra
m Files (x86)\Microsoft SQL Server\110\Tools\Binn\ManagementStudio\;C:\Program F
iles (x86)\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files\Microsoft SQL S
erver\110\Tools\Binn\;C:\Program Files (x86)\Microsoft SQL Server\110\DTS\Binn\;
C:\Program Files (x86)\Skype\Phone\;C:\Program Files\nodejs\;C:\ProgramData\choc
olatey\bin;C:\Program Files\Git\cmd;C:\Users\lena\AppData\Local\Programs\Git\cmd
;C:\Users\lena\AppData\Roaming\npm;C:\Users\lena\webdrivers
```
остановим наш селениум-сервер ctrl+c, запускаем в новом окне, чтобы он увидел обновленный path с gechodriver, т.к. в предыдущем окне в path веб-драйвер не появляется. 
Path администратора не обновился, поэтому делаем setx для администратора, и в новом окне проверяем, что у админа установлен правильный path 
```
C:\Windows\system32>echo %PATH%
C:\Python37\Scripts\;C:\Python37\;C:\Program Files (x86)\Common Files\Intel\Shar
ed Libraries\redist\intel64\compiler;C:\ProgramData\Oracle\Java\javapath;C:\Wind
ows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowe
rShell\v1.0\;C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\Manageme
ntStudio\;C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\;C:\Program
 Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files (x86)\Microsoft SQL
 Server\110\DTS\Binn\;C:\Program Files (x86)\Skype\Phone\;C:\Program Files\nodej
s\;C:\ProgramData\chocolatey\bin;C:\Program Files\Git\cmd;C:\Python27;C:\Users\l
ena\webdrivers
```
и запускаем селениум-сервер еще раз, запускаем тесты
```
C:\Users\lena\example>nightwatch -t test.js

[Test] Test Suite
=====================

Running:  Demo test Google
 √ Element <body> was visible after 65 milliseconds.
 √ Testing if the page title equals "Google".
 √ Testing if element <input[type=text]> is visible.
 ? Timed out while waiting for element <button[name=btnG]> to be visible for 100
0 milliseconds.  - expected "visible" but got: "not visible"
    at Object.Demo test Google (C:\Users\lena\example\test.js:9:8)
    at _combinedTickCallback (internal/process/next_tick.js:131:7)


FAILED:  1 assertions failed and 3 passed (8.311s)

 _________________________________________________

 TEST FAILURE:  1 assertions failed, 3 passed. (8.421s)

 ? test

   - Demo test Google (8.311s)
   Timed out while waiting for element <button[name=btnG]> to be visible for 100
0 milliseconds.  - expected "visible" but got: "not visible"
       at Object.Demo test Google (C:\Users\lena\example\test.js:9:8)
       at _combinedTickCallback (internal/process/next_tick.js:131:7)
```
тест запустился, браузер firefox открывался, но сами тесты failed.
перед тем, как менять код теста, добавим его в репозиторий git.
