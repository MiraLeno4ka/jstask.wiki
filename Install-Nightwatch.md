Install Node.js and then:

$ = писать код в cmd.exe

```$ git clone https://github.com/nightwatchjs/nightwatch.git```- клонирование nw с сервера

```$ cd nightwatch``` - переход в папку nw

```$ npm install``` - установка nw с помощью npm, который самостоятельно устанавливает пакеты (которые перечислены в файле packege.json в папке nw), от которых зависит nw 

у node.js package (nw) есть 2 состояния: **development** - используется во время разработки
```
"devDependencies": {
    "chai": "^3.2.0",
    "coveralls": "latest",
    "grunt": "~0.4.4",
    "grunt-complexity": "^0.1.7",
    "grunt-contrib-jshint": "~0.10.0",
    "grunt-jsonlint": "~1.0.4",
    "grunt-npm-release": "latest",
    "jscoverage": "latest",
    "jshint": "~2.4.4",
    "jsonlint": "~1.6.0",
    "mocha": "^2.3.4",
    "mocha-lcov-reporter": "^1.2.0",
    "mock-spawn": "^0.2.1",
    "mockery": "~1.4.0",
    "nock": "~0.45.0",
    "xml2json": "^0.11.0"
  },
```
и **prodaction** - во время работы node.js приложения на production-сервере
```
"dependencies": {
    "chai-nightwatch": "~0.1.x",
    "ejs": "2.5.7",
    "lodash.clone": "3.0.3",
    "lodash.defaultsdeep": "4.3.2",
    "minimatch": "3.0.3",
    "mkpath": "1.0.0",
    "mocha-nightwatch": "3.2.2",
    "optimist": "0.6.1",
    "proxy-agent": "2.0.0",
    "q": "1.4.1"
  },
```