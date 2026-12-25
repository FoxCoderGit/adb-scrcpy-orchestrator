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
    D -->
