<p align="center"><img src="assets/banner.svg" alt="Баннер ADB / scrcpy Orchestrator" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">ADB / scrcpy Orchestrator</h1>

<p align="center">Минимальный пример на .NET: автопереподключающиеся беспроводные сессии ADB для нескольких устройств и размещение зеркал scrcpy в сетке.</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square" alt="Платформа: Android">
  <img src="https://img.shields.io/badge/.NET-C%23-512BD4?style=flat-square" alt=".NET / C#">
  <img src="https://img.shields.io/badge/scrcpy-multi--device-blue?style=flat-square" alt="scrcpy для нескольких устройств">
  <a href="https://github.com/FoxCoderGit/adb-scrcpy-orchestrator/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/adb-scrcpy-orchestrator?style=flat-square" alt="Звёзды на GitHub"></a>
</p>

<p align="center">
  <a href="#-предпросмотр-без-устройств">Предпросмотр (пробный запуск)</a> ·
  <a href="#-запуск-со-своими-устройствами">Запуск с устройствами</a> ·
  <a href="https://github.com/Genymobile/scrcpy">scrcpy</a> ·
  <a href="https://developer.android.com/tools/releases/platform-tools">Android Platform Tools</a>
</p>

Небольшой пример на .NET: мониторинг нескольких устройств Android/VR, переподключение сессий ADB по TCP/IP и размещение окон scrcpy в сетке.

Здесь опубликован подход к реализации, разработанный в VrFoxVideo, как новый минимальный автономный пример. Он **не** содержит частное клубное приложение, инвентарь устройств, каталог игр, установщик или скрипты управления драйверами.

## ✨ Основные возможности

| Возможность | Как работает |
| --- | --- |
| 🔍 Обнаружение устройств | Разбирает `adb devices -l`, различая устройства online, offline и unauthorized |
| 🔁 Автопереподключение | Переподключает только настроенные конечные точки TCP/IP, с ограниченным числом попыток |
| 🪟 Зеркалирование в сетке | Один собственный процесс scrcpy на каждое устройство online; позиции окон выводятся из настраиваемой сетки через оконные параметры scrcpy |
| ♻️ Самовосстановление | Перезапуск завершившихся зеркал с экспоненциальной задержкой; команды ADB ограничены таймаутами |
| 🛡️ Безопасная работа с процессами | Аргументы передаются через `ProcessStartInfo.ArgumentList`, а не интерполяцией команд оболочки; никогда не перезапускает глобальный сервер ADB и не останавливает чужие процессы scrcpy |
| 🧪 Пробный запуск | Печатает план команд, никогда не вызывая ADB или scrcpy |

```mermaid
flowchart LR
    A["adb devices -l"] --> B{Состояние устройства}
    B -->|online| C[Запустить собственное зеркало scrcpy]
    B -->|offline, настроенный TCP/IP| D[Переподключиться с ограниченным числом попыток]
    B -->|unauthorized| E[Пропустить]
    D --> A
    C --> F[Разместить окно в сетке]
    F -->|зеркало завершилось| G[Перезапустить с экспоненциальной задержкой]
    G --> C
```

## 👀 Предпросмотр без устройств

Установите .NET SDK 8+:

```sh
dotnet build
dotnet run -- --config config.example.json --dry-run
```

Пробный запуск только печатает план команд. Он никогда не вызывает ADB или scrcpy.

## ▶️ Запуск со своими устройствами

Установите [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) и [scrcpy](https://github.com/Genymobile/scrcpy). Добавьте каталоги их исполняемых файлов в PATH или укажите абсолютные пути к исполняемым файлам в частной копии JSON-конфига. Авторизуйте/сопрягите устройства сами, затем замените примеры серийных номеров:

```sh
dotnet run -- --config config.json
```

- Мониторить можно и USB-серийные номера, и серийные номера вида `IP:PORT`.
- Конечные точки TCP/IP должны быть уже включены и авторизованы; эта программа не обходит сопряжение и не включает отладку. Используйте доверенную сеть.
- Ctrl+C останавливает процессы scrcpy, запущенные этим экземпляром.
- `--once` выполняет одну сверку, а затем останавливает эти собственные процессы; используйте для диагностики подключения, а не для постоянного просмотра.

## 🧭 Подход

1. Разобрать `adb devices -l` и различить устройства online, offline и unauthorized.
2. Переподключать только настроенные конечные точки TCP/IP, с ограниченным числом попыток.
3. Запускать один собственный процесс scrcpy на каждое устройство online.
4. Выводить позиции окон из настраиваемой сетки через оконные параметры scrcpy.
5. Перезапускать завершившиеся зеркала с экспоненциальной задержкой; ограничивать команды ADB таймаутами.

Размещение окон зависит от операционной системы/оконного менеджера и версии scrcpy; на некоторых рабочих столах Wayland явное размещение не поддерживается.

## ✅ Офлайн-проверка

```sh
dotnet run --project tests/Orchestrator.Checks.csproj
```

Эти проверки покрывают разбор, позиции сетки и ошибки конфигурации. Описанная выше команда пробного запуска без процессов тоже проверена. Живое поведение с несколькими гарнитурами требует тестирования на вашем собственном оборудовании.

---

Русский: минимальный пример реализации из VrFoxVideo — ADB-переподключение, контроль процессов scrcpy и размещение окон, без публикации личного проекта.

## Другие проекты FoxCoderGit

- [assetstudio-android](https://github.com/FoxCoderGit/assetstudio-android) — экспериментальный порт AssetStudio на .NET для Android для экспорта ассетов Unity на устройстве.
- [epk3-emoji-pack](https://github.com/FoxCoderGit/epk3-emoji-pack) — компактный формат паков emoji 64×64 с оптимизатором на Python и декодером на Java для Android.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — просмотр файлов APK/XAPK/APKM/ZIP локально в браузере, без загрузки на сервер.
- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — неофициальный клиент Telegram для Android с плагинами на Python.
