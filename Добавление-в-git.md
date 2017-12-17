Добавим в git репозитрий папку C:\Users\lena\example
создаем git-репозиторий в папке локально:
```
C:\Users\lena\example>git init
Initialized empty Git repository in C:/Users/lena/example/.git/
```
смотрим текущий статус репозитория локально:
```
C:\Users\lena\example>git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        nightwatch
        nightwatch.json
        reports/
        test.js

nothing added to commit but untracked files present (use "git add" to track)
```
untracked files - это файлы, не добавленные в репозиторий
добавляем необходимые файлы в репозиторий:
```
C:\Users\lena\example>git add nightwatch.json test.js
```
проверяем статус репозитория снова
```
C:\Users\lena\example>git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   nightwatch.json
        new file:   test.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        nightwatch
        reports/
```
файлы (nightwatch.json, test.js) добавлены, делаем commit(точку сохранения)
```
C:\Users\lena\example>git commit -m "3 tests passed 1 failed"
[master (root-commit) 35545b9] 3 tests passed 1 failed
 2 files changed, 65 insertions(+)
 create mode 100644 nightwatch.json
 create mode 100644 test.js
``` 
и проверяем
```
C:\Users\lena\example>git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        nightwatch
        reports/

nothing added to commit but untracked files present (use "git add" to track)
```
теперь загрузим наш репозиторий на сайт github, для этого создаем репозиторий [на сайте](https://github.com/new) через браузер. 
[создали](https://github.com/MiraLeno4ka/nightwatch-example)
свяжем локальный репозиторий с тем, что мы создали на github:
```
C:\Users\lena\example>git remote add origin https://github.com/MiraLeno4ka/night
watch-example.git
``` 
если она ничего не возвращает - все хорошо) 
отправим локальные commitы на удаленный репозиторий github
```
C:\Users\lena\example>git push -u origin master
Counting objects: 4, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 896 bytes | 896.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0)
To https://github.com/MiraLeno4ka/nightwatch-example.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```
проверяем статус локального репозитория 
```
C:\Users\lena\example>git status
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        nightwatch
        reports/

nothing added to commit but untracked files present (use "git add" to track)
```
эта строчка
```
Your branch is up to date with 'origin/master'.
``` 
означает что локальный репозиторий синхронизирован с удаленным.