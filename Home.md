### 🚀Быстрый старт
**1. Cклонировать [репозиторий](https://github.com/kuriganovvv/FocusFlow) на свой компьютер.**
```bash
git clone https://github.com/kuriganovvv/FocusFlow.git
cd FocusFlow
```
**2.Если GitHub запросит аутентификацию:**
* Имя пользователя: ваш GitHub username
* Пароль: используйте [Personal Access Token](https://github.com/settings/tokens) (не пароль от аккаунта)

**3.После того как репозиторий скопирован, переходим в директорию проекта, устанавливаем gradle и вводим команды**
```
gradle build 
gradle run --console=plain
```
**ИЛИ ничего не устанавливаем и используем gradle wrapper(gradlew).**
```bash 
./gradlew run --console=plain
```

### Протокол разработки.
```bash
# 1. Обновляем master
git checkout master
git pull origin master

# 2. Создаём новую ветку ОТ MASTER
git checkout -b название_ветки

# 3. Проверяем где находимся
git branch  
# Пишем код...
# Проверяем...
# Делаем коммит,если написали класс,метод или решили баг,изменили код.
git add .
git commit -m "feat(tasks): добавил метод сохранения в БД"

# 4. Задача выполнена? -> готовим пулл-реквест
# Обновляем ветку с актуальным master.
git checkout master
git pull origin master
# Делаем rebase main.
git checkout название_ветки
git rebase master
# 2. Пушим ветку на сервер
git push origin название_ветки

# 3. Создаём Pull Request через GitHub
```
Если отклонили пулл-реквест.
```bash
# 1. Переключаемся на нашу ветку (если не в ней)
git checkout название_ветки

# 2. Вносим исправления в код
# 3. Коммитим исправления
git add .
git commit -m "fix: решил проблему ввода неактуальной даты для задачи."

# 4. Пушим исправления
git push origin название_ветки
# 5. Отмечаем меня в PR.
```
### Порядок офомрления PR.

> **Заметка:** 
> PR(пулл-реквест)- отправка написанного кода на проверку.

Исправления:
```md
@kuriganovvv Проверmь пожалуйста исправления!
Исправил все замечания:
-[X] Добавил проверку на ввод некорректной даты для задачи.
```
или есть вопросы:
```
@kuriganovvv Помоги пожалуйста разобраться!
Не понимаю как исправить этот момент:
- Ты написал про проверку даты.
- Не совсем понял что именно нужно изменить
- Можешь показать пример?
```

### Ссылки 
[Доска](https://miro.com/app/board/uXjVJ6Hl4NQ=/?share_link_id=118020561153) Miro


### **🚧 Планы на будущее**

- [ ] Сохранение данных в базу данных
- [ ] Интеграция с Google Calendar API
- [ ] Веб-интерфейс

![Java](https://img.shields.io/badge/Java-21+-orange)![Gradle](https://img.shields.io/badge/Gradle-8.4-green)


