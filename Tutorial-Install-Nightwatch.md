*  Install [choco](https://chocolatey.org/install) like administrator in cmd:
```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
* Install git
```
$ choco install git.install
```
* Download [node.js](http://nodejs.org/) and then upgrade it
```
$ npm install npm -g
```
* Install Nightwatch in new folder  

create folder
```
$ md nightwatch
```
install Nightwatch in this folder
```
$ npm install nightwatch -g
```
* In folder **nightwatch\node_modules\nightwatch** create a file called nightwatch.js  
Add the following line and save the file; ```require('nightwatch/bin/runner.js');```
* Download latest version [Selenium-server](http://selenium-release.storage.googleapis.com/index.html) in new folder and rename the file to ```sel-serv.jar```
* Create new folder **tests** and file inside it **test.js**
```
$ md tests  
$ cd tests  
$ echo 1 >> test.js
```
copy text from this [site](http://nightwatchjs.org/) in this file 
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
create in **tests** folder configuration-file ```nightwatch.json```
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
* Create new folder **webdrivers**  
Download [web-driver](https://github.com/mozilla/geckodriver/releases) for firefox  
Copy webdriver in folder
```
$ copy (path to file)\geckodriver.exe
```  
Add folder to the PATH
```
$ setx path "%path%;(path to file)\webdrivers"
```
check the folder in PATH
```
$ echo %PATH%
```
* Start the server like administrator in cmd 
```
$ java -jar sel-serv.jar
```
* In other cmd start the test in **tests** folder
```
$ nightwatch -t test.js
```

