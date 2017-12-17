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
файлы (nightwatch.json, test.js) добавлены