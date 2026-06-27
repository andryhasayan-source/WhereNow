<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0D0F14?style=for-the-badge" />
  <img src="https://img.shields.io/badge/python-3.10+-FFB020?style=for-the-badge" />
</p>

# WhereNow?

[English version](README.en.md)

Программа для Windows, которая определяет реальную точку выхода в интернет (IP, страна, город) и контролирует стабильность этой локации во время работы VPN или proxy-соединения.

![screenshot](screenshots/main.png)

## Что делает программа

- Определяет текущий IP, страну и город — независимо от типа подключения
- Отслеживает изменение локации в реальном времени
- Фиксирует моменты потери VPN-туннеля (когда трафик уходит через реальный IP)
- Подходит для проверки стабильности любых VPN/proxy-конфигураций

## Поддерживаемые типы подключений

- TUN/TAP полный туннель (WireGuard, OpenVPN, Amnezia, Outline, системный VPN)
- Системный HTTP/SOCKS прокси (реестр Windows)
- Proxy через переменные окружения (HTTP(S)_PROXY / ALL_PROXY)
- PAC / AutoConfigURL (best-effort)
- Локальные клиенты Xray/V2Ray/Clash/Mihomo/sing-box/Hiddify/Nekoray/Shadowsocks/Tor (автоскан портов)

## Особенности реализации

- Автообновление каждые 5 секунд, наблюдатель сети с реакцией за секунды на изменение конфигурации
- Консенсус-голосование по нескольким сервисам геолокации для исключения ложных срабатываний
- Двойное подтверждение перед сигналом о смене страны
- Защита от запуска нескольких копий
- Сохранение последнего положения окна между запусками

## Установка

1. [Releases](https://github.com/andryhasayan-source/WhereNow/releases) → скачать последнюю версию `WhereNow.exe`
2. Запустить — установка не требуется

Требования: Windows 10 / 11

## Что нового в текущей версии

- Дополнительные сервисы геолокации
- Защита от повторного запуска
- Запоминание положения окна

[Read the full article on Medium](https://medium.com/p/969aa3c051f7)

## Обратная связь

- 🌐 [shashevpro.ru](https://www.shashevpro.ru)
- 🛒 [kwork.ru/user/shashevpro](https://kwork.ru/user/shashevpro)
- ✉️ programmer@shashevpro.ru
- 💬 [vk.com/shashevpro](https://vk.com/shashevpro)

Баги и предложения — в [Issues](https://github.com/andryhasayan-source/WhereNow/issues).

## Лицензия

[MIT](LICENSE)
