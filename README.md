<div align="center">

# Codex Backup & Restore

**Your projects. Your conversations. Your next PC.**

![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge)
![Target: Codex](https://img.shields.io/badge/Target-Codex-18181B?style=for-the-badge)
![Automation: BAT](https://img.shields.io/badge/Automation-BAT-475569?style=for-the-badge)
![Archive: ZIP](https://img.shields.io/badge/Archive-ZIP-0F766E?style=for-the-badge)

### Перенос рабочего окружения Codex между компьютерами

Резервное копирование локальных проектов и истории чатов с восстановлением структуры и привязок на другом Windows-ПК.

</div>

---

## ⚡ Что решает проект

При смене компьютера недостаточно просто скопировать папки с кодом: важно сохранить историю работы и связи между чатами и проектами. Codex Backup & Restore автоматизирует этот перенос и позволяет выбрать новые пути к проектам при восстановлении.

| Возможность | Описание |
| :--- | :--- |
| 📦 Резервное копирование | Создание ZIP-архива локальных проектов и доступной истории чатов |
| 🔗 Связи | Сохранение привязок чатов к проектам |
| 🖥️ Миграция | Восстановление на другом Windows-ПК с выбором папки назначения |
| 🛡️ Защита истории | Проверка архива и отдельная резервная копия существующей истории перед её заменой с подтверждением |
| ⚙️ Автоматизация | Запуск через BAT-файлы без ручного переноса отдельных записей |

## 🚀 Как это работает

```text
Codex-Backup.bat
       |
       v
  Codex Backups/
       └── <timestamp>/
           ├── Codex-Backup.zip
           └── Codex-Restore.bat
                       |
                       v
             Новый Windows-ПК
                       |
                       v
             Проекты + чаты + привязки
```

**На исходном ПК:** запустить `Codex-Backup.bat`. Скрипт создаёт новую папку с архивом и инструментом восстановления.

**На новом ПК:** перенести оба файла в одну папку, войти в тот же аккаунт Codex, полностью закрыть приложение, запустить `Codex-Restore.bat` и выбрать папку для проектов.

## 🧪 Результаты контрольного восстановления

По результатам тестирования, зафиксированным в журнале разработки от 2 декабря 2026 года:

<div align="center">

| **3** | **15** | **Windows** |
| :---: | :---: | :---: |
| проекта | чатов с сохранёнными привязками | тестовый профиль с другими путями |

</div>

**Ограничения:** инструмент работает с доступными локальными данными. У шести старых архивных чатов в исходных данных сохранились только метаданные. Восстановление отсутствующего содержимого не гарантируется. Совместимость с другими версиями Codex отдельно не подтверждена.

> [!IMPORTANT]
> Архив может содержать конфиденциальную историю и исходный код. Храните его в защищённом месте и не публикуйте вместе с проектом.

## 📌 Статус проекта

Рабочий локальный прототип. Эта публикация описывает функциональность и результаты разработки; исходные BAT-файлы и пользовательские архивы здесь не размещены.

<div align="center">

**Arsenyu1 · Automation / Developer Tools · 2026**

</div>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Arsenyu1/Arsenyu1/output/snake-dark.svg?v=2025-08-27-01">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Arsenyu1/Arsenyu1/output/snake.svg?v=2025-08-27-01">
  <img alt="github contribution snake" src="https://raw.githubusercontent.com/Arsenyu1/Arsenyu1/output/snake.svg?v=2025-08-27-01">
</picture>
