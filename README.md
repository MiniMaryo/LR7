# Лабораторная работа 7

## Работа с элементом управления BindingNavigator

Выполнил: Кунёв Антон

### Описание работы

В этой лабораторной работе сделано Windows Forms приложение на C# для работы с базой данных `DB_Users`.
Данные загружаются через Entity Framework, а управление записями выполняется с помощью элемента `BindingNavigator`.

### Что реализовано

- подключение к базе данных `DB_Users`;
- работа с таблицами `Users` и `Roles`;
- вывод пользователей в `DataGridView`;
- вывод текущей записи в отдельных полях;
- выбор роли пользователя через `ComboBox`;
- добавление новой записи через `BindingNavigator`;
- удаление записи через `BindingNavigator`;
- сохранение изменений в базу данных.

### Структура проекта

- `LabWork7.slnx` - файл решения Visual Studio;
- `LabWork7_Kunev_Anton` - основной проект Windows Forms;
- `DB_Users.sql` - скрипт для создания базы данных;
- `ModelEF` - классы Entity Framework для таблиц `Users` и `Roles`;
- `Form1` - основная форма с `BindingNavigator`, полями пользователя и таблицей.

### Как запустить

1. Открыть SQL Server Management Studio.
2. Подключиться к серверу, например `localhost\SQLEXPRESS`.
3. Выполнить скрипт `DB_Users.sql`.
4. Открыть `LabWork7.slnx` в Visual Studio.
5. Проверить строку подключения в файле `LabWork7_Kunev_Anton/App.config`.
   По умолчанию используется:

```xml
data source=localhost\SQLEXPRESS;initial catalog=DB_Users;integrated security=True
```

6. Если Visual Studio попросит, восстановить NuGet-пакеты.
7. Запустить проект.

### Примечание

Если база создана на другом экземпляре SQL Server, нужно заменить `data source` в `App.config` на своё имя сервера.
