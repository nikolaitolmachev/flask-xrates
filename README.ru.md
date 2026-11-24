[English](README.md) | Русский

<h1 align="center">Flask XRates</h1>

<p align="center">
  Веб-приложение на Flask для сбора курсов валют из внешних API с веб-интерфейсом и доступом к данным в форматах JSON и XML.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?style=flat-square&logo=python&logoColor=white" alt="Python"> 
  <img src="https://img.shields.io/badge/Flask-3.1-black?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://github.com/nikolaitolmachev/flask-xrates/actions/workflows/tests.yml/badge.svg" alt="Tests">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

<p align="center">
  <img src="assets/demo.gif" alt="Демонстрация Flask XRates" width="820">
</p>

<p align="center">
  <sub>
    Демонстрация работы: обзор веб-интерфейса, обновление курсов валют, редактирование курса и просмотр данных в форматах JSON и XML.
  </sub>
</p>


## Возможности

- 🌐 Веб-интерфейс для просмотра и управления курсами валют
- 🌍 Получение курсов валют из внешних API
- 🔄 Автоматическое обновление данных в фоновом режиме с помощью APScheduler
- 📡 Доступ к данным через API в форматах JSON и XML
- 💾 Хранение данных в SQLite с использованием Peewee ORM
- 📝 Логирование запросов к API и ошибок
- 🧪 Модульные и интеграционные тесты
- 🏗️ Архитектура на основе фабрики приложений Flask (Application Factory)


## Используемые технологии

| Категория             | Технология |
|-----------------------|------------|
| Язык программирования | Python 3.12 |
| Серверная часть       | Flask 3 |
| ORM                   | Peewee |
| База данных           | SQLite |
| Планировщик задач     | APScheduler |
| HTTP-клиент           | Requests |
| Шаблонизатор          | Jinja2 |
| Обработка XML         | xmltodict |
| Тестирование          | unittest |
| Логирование           | logging |


## Архитектура

```text
               Внешние API
         ┌─────────────────────┐
         │    НБРБ │ BitPay    │
         └─────────┬───────────┘
                   │
                   ▼
           Слой работы с API
                   │
                   ▼
           Слой бизнес-логики
                   │
         ┌─────────┴─────────┐
         ▼                   ▼
     БД SQLite           Логирование
         │
         ▼
  HTML • JSON • XML
```

## Скриншоты

<table align="center" style="border: none;">
  <tr>
    <td align="center" style="padding: 0 10px;"><img src="assets/dashboard.jpg" alt="Веб-интерфейс"></td>
    <td align="center" style="padding: 0 10px;"><img src="assets/edit.jpg" alt="Редактирование курса валют"></td>
    <td align="center" style="padding: 0 10px;"><img src="assets/logs.jpg" alt="Журнал событий"></td>
  </tr>
  <tr>
    <td align="center"><b>Веб-интерфейс</b></td>
    <td align="center"><b>Редактирование курса валют</b></td>
    <td align="center"><b>Журнал событий</b></td>
  </tr>
</table>


## Маршруты приложения

| Маршрут                | Описание                                                                  |
|------------------------|---------------------------------------------------------------------------|
| `/`                    | Веб-интерфейс                                                             |
| `/api/xrates/json`      | Получение данных в формате JSON                                           |
| `/api/xrates/xml`       | Получение данных в формате XML                                            |
| `/update/all`          | Обновление всех курсов валют                                              |
| `/update/<from>/<to>`   | Обновление курса отдельной валютной пары                                  |
| `/edit/<from>/<to>`     | Редактирование курса отдельной валютной пары **(доступ ограничен по IP)** |
| `/logs`                | Журнал событий приложения **(доступ ограничен по IP)**                    |


## Установка и запуск

### Клонирование репозитория

```bash
git clone https://github.com/nikolaitolmachev/flask-xrates.git
cd flask-xrates
```

### Создание виртуального окружения

```bash
python -m venv .venv
```

Linux/macOS
```bash
source .venv/bin/activate
```

Windows
```powershell
.venv\Scripts\activate
```

### Установка зависимостей

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Запуск приложения

```bash
python runserver.py
```
Откройте http://127.0.0.1:5000 в браузере.

### Запуск планировщика задач

Откройте отдельный терминал, перейдите в каталог проекта, активируйте виртуальное окружение и выполните команду:

```bash
python -m app.tasks
```

### Запуск тестов

```bash
python -m unittest tests.tests -v
```


## Планы развития

- Контейнеризация приложения с помощью Docker
- Хранение истории изменения курсов валют
- Визуализация динамики курсов валют
- Поддержка дополнительных источников курсов валют
- Настройка интервалов автоматического обновления


## Лицензия

Проект распространяется по лицензии MIT. Подробнее — в файле [LICENSE](LICENSE).