<div align="center">

<img src="docs/logo.png" width="96" alt="Astrix VPN">

# Astrix VPN для Windows

**Быстрый и приватный настольный VPN для Windows: современные туннельные протоколы, аварийный выключатель WFP и встроенная блокировка рекламы и трекеров.**

[![Latest Release](https://img.shields.io/github/v/release/zikzee632-hash/AstrixVPN-Windows?label=latest%20release&color=orange)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/zikzee632-hash/AstrixVPN-Windows/total?label=downloads&color=blue)](../../releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078d4?logo=windows&logoColor=white)](#скачать-и-установить)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey)](#)

### [⬇️ Скачать установщик](../../releases/latest)

[English](README.md) · **Русский** · [中文](README.zh-CN.md)

</div>

<table align="center">
  <tr>
    <td align="center"><img src="docs/screens/home.png" alt="Главный экран" width="320"></td>
    <td align="center"><img src="docs/screens/protocol.png" alt="Протокол и DNS" width="320"></td>
    <td align="center"><img src="docs/screens/settings.png" alt="Настройки" width="320"></td>
  </tr>
</table>

---

## Что такое Astrix VPN?

Astrix VPN для Windows — это нативное настольное дополнение к мобильному приложению Astrix VPN, созданное на Kotlin Compose Desktop. Аккаунт общий, поэтому ваш тариф, устройства и использование будут с вами и на телефоне, и на ПК. Войдите с помощью одноразового кода из письма или одноразового **Login Code**, сгенерированного в мобильном приложении.

---

## Скачать и установить

Скачайте установщик из [последнего релиза](../../releases/latest):

| Файл | Для кого |
|---|---|
| `Astrix-VPN-Setup-<version>-x64.exe` | **Рекомендуется** — установщик для 64-битной Windows 10 или 11 |

> Файл `latest.yml` на странице Releases — это метаданные обновления, которые использует встроенный механизм обновлений приложения; вручную скачивать его не нужно.

Старые версии доступны на [странице Releases](../../releases), но для самых новых протоколов, исправлений и обновлений безопасности рекомендуется последний релиз.

### Установка

1. Скачайте **`Astrix-VPN-Setup-<version>-x64.exe`** из [последнего релиза](../../releases/latest).
2. Запустите установщик и один раз примите запрос прав администратора. Это нужно для фоновой службы туннельного помощника и адаптера Wintun.
3. Откройте **Astrix VPN**, войдите в аккаунт, выберите локацию (или оставьте **Auto**) и нажмите **Connect**.

**Требования:** Windows 10 или 11 (64-бит), права администратора для установки.

### Обновления

Astrix VPN обновляет сам себя через встроенный механизм обновлений GitHub Releases, с каналами Stable и Beta. Вы всегда можете проверить [последний релиз](../../releases/latest), чтобы увидеть самую новую версию и список изменений.

---

## Возможности

### Протоколы и DNS

- **Современные туннельные протоколы** — WireGuard (по умолчанию), HyperFlow, SecLink и OpenVPN (UDP / TCP).
- **6 режимов DNS** — Google DNS (по умолчанию), Cloudflare, Quad9, NextDNS, AdGuard и OpenDNS, а также автоматическое шифрование под управлением сервера.

### Подключение

- **Живая карта** — векторная и тайловая карта со стилями Classic и Hexanautic, а также выбором Auto / Best Location.
- **Kill switch и автопереподключение** — аварийный выключатель WFP блокирует трафик при обрыве туннеля, а приложение автоматически восстанавливает соединение.

### Защита

- **NetGuard** — блокировка рекламы, трекеров, криптомайнеров и вредоносного ПО на уровне аккаунта, со статистикой в реальном времени.
- **Безопасность на стороне сервера** — проверка секрета каждого устройства, серверное применение тарифа и тегов, проверки целостности во время выполнения и аватары, назначаемые сервером только для чтения.

### Интерфейс и удобство

- **Внешний вид Glass и Tinted** — темы Dark, Light и System, подобранные под палитру карты, сворачиваемая боковая панель и компактный режим Docked.
- **Интеграция с системным треем** — живой цветной индикатор статуса (зелёный / янтарный / красный), быстрое меню Connect/Disconnect, запуск с Windows и запуск свёрнутым.
- **Автоматические обновления** — встроенный механизм обновлений GitHub Releases с каналами Stable и Beta.

---

## Также доступно для Android

Пользуетесь Astrix VPN и на телефоне? Скачайте мобильное приложение [Astrix VPN для Android](https://github.com/zikzee632-hash/AstrixVPN) — аккаунт общий, поэтому ваш тариф и устройства будут с вами и на ПК, и на телефоне.

---

<div align="center">
<sub>© Astrix VPN</sub>
</div>
