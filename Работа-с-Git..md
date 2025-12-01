### *GitHub Desktop*
Используйте [GitHub Desktop](https://central.github.com/deployments/desktop/desktop/latest/win32), он удобнее и быстрее и никаких команд!!!

*1. В разделе issue выбираем создать ветку.*
<img width="1133" height="661" alt="image" src="https://github.com/user-attachments/assets/b2a94708-1e98-4989-9af7-136728ed797a" />
2.Выбираем ветку-источник и не забываем указать чтобы ветка открылась в GitHub Desktop.
<img width="664" height="374" alt="image" src="https://github.com/user-attachments/assets/2ef4d420-abac-42d7-84a7-ddb83ee84081" />

3. После загрузки нажимаем открыть в vscode, а после работы просто указываем имя коммита и описание.
<img width="957" height="768" alt="image" src="https://github.com/user-attachments/assets/7c67a5f2-3431-42f9-a6cf-4fa5f733fc2d" />
4. Также после коммита, программа сама предложит обновить удаленный репозиторий(push)и сделать пулл-реквест.

### Рабочий процесс
Клонирование репозитория:
```bash
git clone https://github.com/username/repository.git
git clone https://github.com/username/repository.git my-folder
```
Обновить локальную копию:
```bash
git checkout master
git pull origin master
```
Создать новую ветку для задачи:
```bash
git checkout -b feature/task-name
```
Посмотреть где я и что изменилось:
```bash
git status                   # текущее состояние
git branch                   # список веток
git log --oneline            # история коммитов
git diff                     # неподготовленные изменения
```
Индексация изменений:
```bash
git add filename.java        # конкретный файл
git add src/                 # папку
git add .                    # все изменения
git add -A                   # все изменения включая удалённые
```
Создание коммитов:
```bash
git commit -m "описание"
git commit -m "feat(tasks): add task class"
git commit -m "fix(tasks): add data check input"
```
Правила коммитов:
```bash
feat:     # новая функциональность
fix:      # исправление бага
docs:     # документация
style:    # форматирование, пробелы
refactor: # рефакторинг без изменения функционала
test:     # тесты
chore:    # вспомогательные задачи
```
Отправить ветку в удалённый репозиторий:
```bash
git push origin название_ветки
```
Обновить существующую ветку:
```bash
git push origin название_векти
```
Принудительная отправка (после rebase):
```bash
git push origin название_ветки --force-with-lease
```
Обновить ветку с удалённого репозитория:
```bash
git pull origin branch-name
```
Взять изменения из master в свою ветку:
```bash
git checkout название_ветки
git fetch origin
git rebase origin/master
```
Если конфликты при rebase:
```bash
# Решаем конфликты вручную в файлах
git add .                    # после решения
git rebase --continue        # продолжить rebase
git rebase --abort           # отменить rebase
```
### Управление ветками
Переключение между ветками:
```bash
git checkout название_ветки
git switch название_ветки      # новый способ
```
Список веток:
```bash
git branch                  # локальные
git branch -r               # удалённые  
git branch -a               # все
```
Удаление веток:
```bash
git branch -d название_ветки    # локальная (если слита)
git branch -D название_ветки    # принудительно
git push origin --delete название_ветки  # удалённая
```
##№ ПРОСМОТР ИСТОРИИ
Посмотреть коммиты:
```bash
git log                      # подробно
git log --oneline           # кратко
git log --graph             # с графом веток
git log -p                  # с изменениями в коде
```

### Проблемы
Ты накосячил в файле, но ещё не делал git add
```bash
# 1. Вернуть ОДИН файл к исходному состоянию
git checkout -- TaskService.java
# 2. Новый способ (Git 2.23+)
git restore TaskService.java
# 3. Вернуть ВСЕ неподготовленные изменения (ОПАСНО!)
git checkout -- .
# или
git restore .
```
Ты накосячил и сделал git add, но ещё не закоммитил
```bash
# 1. Убрать ОДИН файл из staged (останутся изменения)
git reset TaskService.java
# 2. Убрать ВСЕ файлы из staged (изменения останутся)
git reset
# 3. Новый способ для одного файла
git restore --staged TaskService.java
# 4. Новый способ для всех файлов  
git restore --staged .
```
Ты накосячил и сделал коммит, но не пушил:
```bash
git reset --soft HEAD~1        # отменить коммит, сохранить изменения
git reset --hard HEAD~1        # полностью удалить коммит и изменения
```
Ты накосячил везде, где только можно:
```bash
bash
# 1. Убираю ВСЁ из индекса(git add)
git reset
# 2. Отменяю ВСЕ неподготовленные изменения (откат всех файлов)
git restore .
# 3. Проверяю что всё чисто 
git status
```